---
title: "标准信号不排队：阻塞期间连发 10 个 SIGUSR1 只送达 1 次 —— 靠「再发一次就强退」做优雅停机，两次落进阻塞窗口就只剩一次"
description: "内核给标准信号只留一个 pending 位：阻塞期间连发 10 个 SIGUSR1，解除阻塞后只送达 1 次。把「第二发强退」建在这个计数上，两次落进同一个阻塞窗口就永远不会触发。三组对照实验、五处阻塞窗口、三层兜底方案。"
date: 2026-12-26 16:47:30
category: 系统编程
tags: ["Linux", "信号", "并发", "系统编程"]
read_time: 14
slug: standard-signals-do-not-queue
---

## 结论先给：两个 SIGUSR1，可能只算一个

**标准信号不排队。** 信号被阻塞期间，同一个标准信号产生多少次，内核只在一个 bit 上记一笔；解除阻塞后只投递一次。把「第一发优雅停机、第二发强退」建在这个计数上，等于把强退开关交给一个可能永远不响的铃。

读这篇需要：写过 C 的进程代码，知道信号处理函数（handler）是什么，知道 `kill` 能干什么。实验在一台 Linux 机器上跑，命令与输出照抄可复现；没有跑过的部分会明确写「推演」。

### 1.1 环境

```bash
$ uname -srm
Linux 7.0.0-1021-oracle aarch64
$ gcc --version | head -1
gcc (Ubuntu 13.3.0-6ubuntu2~24.04.2) 13.3.0
```

### 1.2 这篇的边界

只讨论 Linux 上的 POSIX 信号，不涉及 Windows 的 console control handler，也不涉及 `SIGSEGV` 这类同步故障信号——它们由硬件异常产生，不是本篇说的「发两次」。`SIGKILL` 与 `SIGSTOP` 单独说，因为二者不能捕获、不能阻塞。

---

## 三组对照实验：A / B / C 放进同一张表

### 2.1 探针：一个 pending 位与一个送达计数

A 组与 B 组共用同一段代码，只换信号编号：阻塞它，连发 10 次，读一次 `sigpending()`，解除阻塞，数 handler 进了几次。

```c
static volatile sig_atomic_t delivered = 0;

static void handler(int sig) {
    (void)sig;
    delivered++;
    busy_wait_ms(300);          /* 模拟 handler 里做清理 */
}

static int run_block(int sig) {
    sigset_t block, old, pend;
    install(sig, 0);            /* sigaction，sa_flags = 0 */
    sigemptyset(&block);
    sigaddset(&block, sig);
    sigprocmask(SIG_BLOCK, &block, &old);
    for (int i = 0; i < 10; i++) kill(getpid(), sig);
    sigpending(&pend);
    printf("pending bit=%d\n", sigismember(&pend, sig));
    sigprocmask(SIG_SETMASK, &old, NULL);
    busy_wait_ms(300);
    return delivered;
}
```

C 组与 D 组考察 handler 运行期间的窗口。单线程里 handler 不返回，主线程就没法发信号，所以发送方放到子进程：父进程先给自己发第一发进入 handler，子进程 50ms 后开始每 20ms 发一个，共 10 个。

```c
static int run_handler(int sig, int nodefer) {
    pid_t parent = getpid();
    install(sig, nodefer ? SA_NODEFER : 0);
    pid_t child = fork();              /* 子进程在 handler 运行期间连发 */
    if (child == 0) {
        busy_wait_ms(50);
        for (int i = 0; i < 10; i++) { kill(parent, sig); busy_wait_ms(20); }
        _exit(0);
    }
    kill(getpid(), sig);               /* 第一发：进入 handler，忙等 300ms */
    waitpid(child, NULL, 0);
    busy_wait_ms(800);
    return delivered;
}
```

`busy_wait_ms` 用 `clock_gettime(CLOCK_MONOTONIC)` 自旋，避免在 handler 里调用非异步信号安全的睡眠函数。

### 2.2 对照总表

| 组 | 做法 | 信号编号 | 发送次数 | 实际送达 | 关键观察 |
|:---|:---|:---|:---|:---|:---|
| A | `SIG_BLOCK` 屏蔽后连发 10 次，再解除 | SIGUSR1（10） | 10 | 1 | `sigpending` bit=1；`ShdPnd` 只有 bit 9 |
| B | 同 A，换成实时信号 | SIGRTMIN（34） | 10 | 10 | pending 位同样只有 1 个，队列里却有 10 个 |
| C | handler 忙等 300ms，期间另一进程连发 10 次，默认 flag | SIGUSR1（10） | 1 + 10 | 2 | 第 2 次是合并后的唯一一次补送 |
| D | C 加 `SA_NODEFER` | SIGUSR1（10） | 1 + 10 | 11 | 10 次嵌套进入，属于重入，不是排队 |
| E | 同时屏蔽 SIGTERM 与 SIGQUIT，各发 3 次 | 15 与 3 | 3 + 3 | 2 | 两个不同编号各有自己的 pending 位 |

五组跑出来的原样输出：

```text
$ gcc -O1 -Wall -o sigprobe sigprobe.c
$ ./sigprobe block_std
SIGRTMIN=34 SIGRTMAX=64
[A] signal=10, sent 10x while blocked; sigpending bit=1
  [A] SigPnd:	0000000000000000
  [A] ShdPnd:	0000000000000200
[A] delivered=1
$ ./sigprobe block_rt
SIGRTMIN=34 SIGRTMAX=64
[B] signal=34, sent 10x while blocked; sigpending bit=1
  [B] SigPnd:	0000000000000000
  [B] ShdPnd:	0000000200000000
[B] delivered=10
$ ./sigprobe handler_std
SIGRTMIN=34 SIGRTMAX=64
[C] SA_NODEFER=0 delivered=2
$ ./sigprobe handler_nodefer
SIGRTMIN=34 SIGRTMAX=64
[D] SA_NODEFER=1 delivered=11
$ ./sigprobe block_two
SIGRTMIN=34 SIGRTMAX=64
[E] sent 3x SIGTERM + 3x SIGQUIT while blocked; pending bits: SIGTERM=1 SIGQUIT=1
  [E] SigPnd:	0000000000000000
  [E] ShdPnd:	0000000000004004
[E] delivered=2
```

### 2.3 读表：同一个 bit，不同的命运

A 与 B 的 `sigpending()` 都只回答 bit=1，`ShdPnd` 也都只有一个位被置上：SIGUSR1 是 bit 9，`1 << 9 = 0x200`；SIGRTMIN 是 bit 33，`1 << 33 = 0x200000000`。十六进制数只回答「有没有挂起」，不回答「挂起几个」。差别发生在解除阻塞之后：B 组进了 10 次 handler，A 组只进了 1 次。位图后面还有没有一张队列，是这两组唯一的区别。

C 与 D 只差一个 flag。C 的 handler 运行期间，SIGUSR1 被内核自动加进本线程的信号掩码，10 个信号合并成 1 个 pending，handler 返回后才补送 1 次，总数 2；D 关掉这层屏蔽，10 个信号各自打断正在执行的 handler，嵌套出 10 层，总数 11。D 不是「10 个排了队」，而是「10 个各自抢进来」——每层 handler 都从函数开头重新执行，重入风险跟着层数上涨。

E 说明另一件事：不同编号的信号各有各的 pending 位。SIGTERM 是 bit 14，SIGQUIT 是 bit 2，`0x4004` 两个位都亮着，解除阻塞后各送达一次。这个性质后面会变成一个低成本的工程手段。

顺带解释输出里的两个字段：`kill()` 产生的是进程定向信号，记在进程共享的 pending 集合里，所以五组的 `SigPnd` 全是 0、`ShdPnd` 非 0；`sigpending()` 返回的是线程 pending 与进程 pending 的并集。

---

## 机制：pending 是一个位图，不是队列

### 3.1 man 7 signal 的原句

> Standard signals do not queue. If multiple instances of a standard signal are generated while that signal is blocked, then only one instance of the signal is marked as pending (and the signal will be delivered just once when it is unblocked).

这段在 [signal(7)](https://man7.org/linux/man-pages/man7/signal.7.html) 的 "Queueing and delivery semantics for standard signals" 一节。同一节还有一句：如果信号已经 pending，后续实例到达时不覆盖先前的 `siginfo_t`，进程拿到的是第一个实例的信息。

### 3.2 实时信号为什么能排 10 个

> Multiple instances of real-time signals can be queued. By contrast, if multiple instances of a standard signal are delivered while that signal is currently blocked, then only one instance is queued.

同一页 "Real-time signals" 一节列出三条区别：多个实例可排队；用 `sigqueue(3)` 可以带一个 `sigval`；投递顺序有保证（同类型 FIFO，不同类型编号小的优先）。Linux 内核的实时信号范围是 32 到 64，共 33 个；glibc 的 NPTL 实现内部占用了两个，所以 `SIGRTMIN` 被调成 34（LinuxThreads 下是 35）。本机探针开头打印的正是 `SIGRTMIN=34 SIGRTMAX=64`。手册页明确要求程序不要硬编码编号，只用 `SIGRTMIN+n`，并检查不越过 `SIGRTMAX`。

### 3.3 POSIX 的措辞：不要求排队时，行为是实现定义的

POSIX.1-2017 的 Signal Concepts（XSH 2.4）写的是：

> If a subsequent occurrence of a pending signal is generated, it is implementation-defined as to whether the signal is delivered or accepted more than once in circumstances other than those in which queuing is required.

也就是说，标准信号重复到达时送不送多次，标准本身交给实现决定；Linux 的选择是「只送一次」。同一节规定，`sigqueue()` 产生的信号在 `SA_SIGINFO` 下「Multiple occurrences of signals so generated are queued in FIFO order」。所以排队是实时信号与 `sigqueue` 的性质，不是信号的默认性质。原文见 [POSIX.1-2017 System Interfaces, Chapter 2](https://pubs.opengroup.org/onlinepubs/9699919799/functions/V2_chap02.html)。

### 3.4 位图的两个视角：SigPnd 与 ShdPnd

`/proc/PID/status` 里有两个字段：`SigPnd` 是线程自己的挂起集合，`ShdPnd` 是进程共享的挂起集合。`kill()` 产生的是进程定向信号，所以 A、B、E 三组的输出里 `SigPnd` 全是 0，非 0 的是 `ShdPnd`。[sigpending(2)](https://man7.org/linux/man-pages/man2/sigpending.2.html) 的原话是「the union of the set of signals that is pending for that thread and the set of signals that is pending for the process as a whole」。无论从哪个视角看，标准信号都只占一个位；实时信号即使排了 10 个，位图上也只是同一个位亮着。

---

## 阻塞窗口在哪里：五处入口

### 4.1 主动屏蔽：sigprocmask 与 pthread_sigmask

最常见的写法是启动时先把 SIGTERM 屏蔽掉，交给专门的线程或事件循环处理：

```c
sigset_t set;
sigemptyset(&set);
sigaddset(&set, SIGTERM);
sigprocmask(SIG_BLOCK, &set, NULL);
```

从这一行执行到解除阻塞之间，就是一个阻塞窗口。窗口里收到的所有 SIGTERM 合并成一个 pending 位。[sigprocmask(2)](https://man7.org/linux/man-pages/man2/sigprocmask.2.html) 同时提醒：多线程进程里 `sigprocmask()` 的行为是未指定的，要用 `pthread_sigmask(3)`。

### 4.2 handler 运行期间：本信号默认被屏蔽

[signal(7)](https://man7.org/linux/man-pages/man7/signal.7.html) 描述 handler 执行步骤时写明：

> The signal being delivered is also added to the signal mask, unless SA_NODEFER was specified when registering the handler. These signals are thus blocked while the handler executes.

[sigaction(2)](https://man7.org/linux/man-pages/man2/sigaction.2.html) 的说法一致：`sa_mask` 里的信号会被加入掩码，「In addition, the signal which triggered the handler will be blocked, unless the SA_NODEFER flag is used.」这就是 C 组与 D 组的分岔点：handler 执行多久，这个窗口就开多久。handler 里做 300ms 清理，窗口就是 300ms；做 30 秒清理，窗口就是 30 秒。

### 4.3 handler 返回后的清理阶段：第二次屏蔽

比 4.2 更容易漏掉的是 handler 返回之后。常见写法是 handler 只置一个 flag，主循环看到 flag 进入清理；为了防止清理过程被第二次信号打断，又调用一次 `sigprocmask(SIG_BLOCK, ...)` 把 SIGTERM 屏蔽上，等清理结束再解除。这段「重新屏蔽」的时间往往比 handler 长得多：落盘、等连接排空、通知注册中心，都是秒级。第二次 SIGTERM 落在这里，同样只留一个 pending 位；清理不结束就不解除阻塞，解除后也只补送一次——而此时进程已经准备退出了，「强退」根本没有机会生效。

### 4.4 多线程：mask 是每线程的，投递给谁由内核挑

signal(7) 写：「A process-directed signal may be delivered to any one of the threads that does not currently have the signal blocked. If more than one of the threads has the signal unblocked, then the kernel chooses an arbitrary thread to which to deliver the signal.」所以多线程程序里「本线程没屏蔽这个信号」不等于「这个线程会收到」。常见做法是所有工作线程都屏蔽，只留一个线程或 signalfd 处理；这时任何发往进程的信号都只会落到那个线程的 pending 集合里。发送方自己是否屏蔽不影响产生——屏蔽影响的是投递，不是生成。

### 4.5 signalfd 与 sigwait：读走的是 pending 位，不是计数器

[signalfd(2)](https://man7.org/linux/man-pages/man2/signalfd.2.html) 把信号变成一个可读的 fd：先用 `sigprocmask` 把关心的信号屏蔽，再 `read()` 那个 fd，每次读出 `struct signalfd_siginfo`。手册页提醒「Normally, the set of signals to be received via the file descriptor should be blocked using sigprocmask(2)」；读走之后「the signals are consumed, so that they are no longer pending for the process」。`sigwait(3)` 的语义类似：从 pending 集合里取走一个。两者都不会改变「标准信号只有一个位」的事实——阻塞期间来 10 个 SIGTERM，fd 上只可读出一个 `signalfd_siginfo`。另外 signalfd 不能接收 SIGKILL 和 SIGSTOP，写进 mask 会被静默忽略。

### 4.6 SA_RESTART：handler 返回了，阻塞调用还在睡

handler 返回不代表主流程立刻看到 flag。若安装 handler 时带了 `SA_RESTART`，被信号打断的阻塞系统调用会自动重启；signal(7) 把慢设备上的 `read`、`write` 这类调用列在自动重启的名单里。结果就是：flag 早就置上了，`read()` 却接着等下一批数据，直到对端关闭或超时。要让事件循环立刻醒来，可以用 self-pipe、signalfd 或 `ppoll`，别指望 `EINTR`。

---

## 「再发一次就强退」错在哪

### 5.1 一个看起来合理的实现

```c
static volatile sig_atomic_t got_term = 0;

static void on_term(int sig) {
    (void)sig;
    if (++got_term == 1) {
        graceful_shutdown();     /* 第一发：排空连接、落盘、退出 */
    } else {
        _exit(1);                /* 第二发：不再等，立刻退出 */
    }
}
```

这段代码在「两次信号之间进程都在正常运行」时没问题。问题出在 `++got_term` 之前：内核可能已经把两次合并成了一次。

### 5.2 两次都落进同一个窗口

按时间排一遍：10:00:00 收到第一发 SIGTERM，handler 开始执行 `graceful_shutdown()`，本信号被自动屏蔽；10:00:00.2 第二发到达，进 pending 位；10:00:03 清理卡在某个连接上；10:00:30 第三发到达，pending 位还是那一个；10:01:00 清理终于结束，handler 返回，内核补送一次 SIGTERM——`got_term` 从 1 变成 2，`_exit(1)` 执行。看起来「强退」生效了，实际是清理自己结束后才轮到它，等了整整一分钟。若第一发和第二发都发生在 4.1 的屏蔽窗口里，`got_term` 只从 0 变到 1，`_exit` 永远不会被执行。

### 5.3 更隐蔽的一层：强退信号和优雅信号是同一个

如果「强退」和「优雅」用的是同一个编号（比如都发 SIGTERM），合并就不可避免。若改用两个编号，比如 SIGTERM 表示优雅、SIGQUIT 表示强退，两个 pending 位互不影响——E 组已经演示了这一点：同时屏蔽两个信号、各发 3 次，解除后各送达一次。代价是投递顺序未指定（signal(7)：「If multiple standard signals are pending for a process, the order in which the signals are delivered is unspecified」），所以处理函数里仍然要靠状态判断先来后到，不能假设先 SIGTERM 后 SIGQUIT。另外 SIGQUIT 的默认动作是 core dump，进程还没装 handler 时，一条 `kill -QUIT` 会直接产生核心转储；要用它当强退信号，得先把 handler 装上。

### 5.4 把清理放进 handler 里更糟

C 组的结果是 2，不是 11：handler 里忙等 300ms，期间 10 发只合并成 1 发。如果清理本身就在 handler 里做，清理时长就等于阻塞窗口时长，窗口内所有同号信号全部合并；若再打开 `SA_NODEFER`，清理函数会被嵌套重入（D 组 11 次），`malloc`、`stdio`、锁这类非异步信号安全的调用在重入下会出问题。所以 handler 只适合置位、写 self-pipe、`_exit` 这类最小动作。

---

## 把「第二发」从信号计数里拿出来

### 6.1 原子状态加时间窗

不要数「收到几个信号」，改问「现在处于哪个状态、距第一次过了多久」。状态用 `atomic` 变量：`0` 表示还在运行，`first_ms` 为 `0`；第一发用 CAS 把 `first_ms` 从 `0` 写成当前单调毫秒数；之后每一发都看 `first_ms` 是否非零、以及时间差是否小于窗口——小于窗口就立即 `_exit(2)`，否则同样 `_exit(3)`，不再等。`clock_gettime` 在 signal-safety(7) 的异步信号安全列表里，handler 里可以调用。

### 6.2 一个最小实现

```c
#include <signal.h>
#include <stdatomic.h>
#include <time.h>
#include <unistd.h>

static _Atomic long first_ms = 0;
static long window_ms = 10000;      /* 清理预算：10 秒 */
static int wake_fd = -1;            /* self-pipe 的写端 */

static long now_ms(void) {
    struct timespec ts;
    clock_gettime(CLOCK_MONOTONIC, &ts);
    return ts.tv_sec * 1000L + ts.tv_nsec / 1000000L;
}

static void on_term(int sig) {
    (void)sig;
    long now = now_ms();
    long prev = 0;
    if (atomic_compare_exchange_strong(&first_ms, &prev, now)) {
        /* 第一发：first_ms 从 0 变成 now；唤醒主循环去做清理 */
        if (wake_fd >= 0) {
            char c = 'T';
            (void)write(wake_fd, &c, 1);   /* write 是异步信号安全的 */
        }
        return;
    }
    /* 第二发及以后：CAS 失败时 prev 已被更新为 first_ms 的当前值 */
    if (now - prev < window_ms)
        _exit(2);                          /* 窗口内：立刻退出 */
    _exit(3);                              /* 已超窗：同样不再等 */
}
```

两个细节：`_exit` 不执行 `atexit` 回调和 stdio 缓冲刷新，这正是强退想要的，别在信号处理里用 `exit()`；CAS 失败时 `prev` 一定非零，因为期望值是 `0`，值为 `0` 的 CAS 不会失败，所以不存在「读到 0 再算出一个巨大时间差」的分支。

### 6.3 时间窗多长：跟 supervisor 对齐

推演：窗口要大于「清理最慢能接受多久」，又要小于外部 supervisor 的强杀时间，中间留出余量。例如清理预算 10 秒、`TimeoutStopSec=30s`：第一发后 10 秒内再来第二发就立刻退；超过 10 秒还没退，再来信号也立刻退；到 30 秒 supervisor 发 SIGKILL。三层时间预算不互相打架。窗口取多少不是正确性问题，是停机体验问题——但必须显式定下来，不能留给「信号会来两次」的假设。

### 6.4 仍然有上限：合并发生在投递之前

状态机再严谨也救不回一个从未被投递的信号。如果两发 SIGTERM 都在 4.1 或 4.3 的窗口里到达，内核只投递一次，handler 只执行一次，任何用户态代码都无法知道「本来还有第二发」。所以状态机只能解决「handler 执行期间第二发被合并」这一半，不能解决「两次都落在屏蔽窗口」那一半。后一半要靠 7.4 的第二个编号或第 9 节的 supervisor。

---

## 真要排队：实时信号与 sigqueue

### 7.1 SIGRTMIN 为什么是 34

3.2 已经说明来源：内核 32 到 64 共 33 个实时信号，glibc 的 NPTL 内部用掉两个，`SIGRTMIN` 因此是 34。代码里写 `SIGRTMIN+0`，不要写 34；不同 libc 与线程实现会变。B 组把 SIGUSR1 换成 SIGRTMIN 后，解除阻塞送达 10 次，这就是排队生效的直接证据。

### 7.2 sigqueue 带数据

```c
static void on_rt(int sig, siginfo_t *info, void *ctx) {
    (void)sig; (void)ctx;
    int n = info->si_value.sival_int;
    /* 按序号 n 做幂等，而不是按「收到几个」计数 */
}

struct sigaction sa = {0};
sa.sa_sigaction = on_rt;
sa.sa_flags = SA_SIGINFO;
sigemptyset(&sa.sa_mask);
sigaction(SIGRTMIN, &sa, NULL);

union sigval v = { .sival_int = 2 };
if (sigqueue(pid, SIGRTMIN, v) != 0) {
    /* EAGAIN：队列满了；不能假装发送成功 */
}
```

[sigqueue(3)](https://man7.org/linux/man-pages/man3/sigqueue.3.html) 说明 `si_value` 会随信号送到，`si_code` 为 `SI_QUEUE`；POSIX 要求这种信号在 `SA_SIGINFO` 下按 FIFO 排队。

### 7.3 RLIMIT_SIGPENDING 与 EAGAIN

排队不是无限。signal(7) 写：Linux 2.6.8 之后，排队信号的上限由 `RLIMIT_SIGPENDING` 控制，是「a per-user limit for queued signals」；[sigqueue(3)](https://man7.org/linux/man-pages/man3/sigqueue.3.html) 的 `EAGAIN` 说明是「The limit of signals which may be queued has been reached.」发送方必须检查返回值。实时信号解决的是「同一信号能排多个」，不是「信号不会丢」：队列满了，`sigqueue` 返回 -1，信号根本没发出去。

### 7.4 用两个编号比用实时信号更省事

如果需求只是「优雅 + 强退」两个动作，不需要 10 个序号，那么用两个不同的标准信号编号（例如 SIGTERM 优雅、SIGQUIT 强退）就够了：各自有独立的 pending 位，互不合并，E 组已经验证。它比实时信号少两处复杂度：不用处理 `RLIMIT_SIGPENDING`，也不用写 `SA_SIGINFO` 的解包代码。代价是顺序未指定，以及 SIGQUIT 默认会 core dump——handler 必须先装上。

---

## 把信号变成 fd：signalfd 与 self-pipe

### 8.1 signalfd 的标准用法

```c
sigset_t mask;
sigemptyset(&mask);
sigaddset(&mask, SIGTERM);
sigaddset(&mask, SIGQUIT);
sigprocmask(SIG_BLOCK, &mask, NULL);        /* 先屏蔽，再建 fd */

int sfd = signalfd(-1, &mask, SFD_NONBLOCK | SFD_CLOEXEC);
struct signalfd_siginfo si;
for (;;) {
    ssize_t n = read(sfd, &si, sizeof si);
    if (n == sizeof si) {
        if (si.ssi_signo == SIGTERM) on_term(si.ssi_signo);
        else on_quit(si.ssi_signo);
    }
    /* 其余时间做正常工作，用 poll/epoll 同时监听 sfd 与业务 fd */
}
```

signalfd(2) 把「收信号」变成「读 fd」：可以和 socket、timerfd 一起放进 `epoll`，不用在 handler 里碰任何业务状态。

### 8.2 fd 也不能帮你数

8.1 的循环里，如果阻塞期间来了 10 个 SIGTERM，`read(sfd, ...)` 只会返回一个 `signalfd_siginfo`。signalfd 消费的是 pending 位，不是计数器；这一点和 handler 完全一样。它带来的好处是线程安全与可集成进事件循环，不是「信号计数变准了」。

### 8.3 self-pipe：最小的事件循环唤醒

```python
import os, signal, select

r, w = os.pipe()
os.set_blocking(r, False)
signal.set_wakeup_fd(w, warn_on_full_buffer=False)

def on_term(signum, frame):
    pass                      # 真正的清理在主循环，不在 handler 里

signal.signal(signal.SIGTERM, on_term)

while True:
    ready, _, _ = select.select([r], [], [], 1.0)
    if ready:
        os.read(r, 1)
        break                 # 跳出循环，执行清理
```

`signal.set_wakeup_fd` 让 C 层 handler 往 fd 里写一个字节，Python 侧用 `select` 等它。它解决的是 4.6 的 `SA_RESTART` 问题：主循环能立刻醒来。它同样不解决合并问题。

### 8.4 事件循环里怎么处理第二发

把所有线程的 SIGTERM 屏蔽，只在主循环里用 signalfd 读；第一次读到 SIGTERM 后开始清理，清理期间继续 `poll` 同一个 sfd：读到第二个 SIGTERM（且还在时间窗内）就 `_exit(2)`。这个结构把「第二发」的判定从 handler 里搬到了主循环，避开 4.2 的 handler 屏蔽窗口——前提是清理代码不重新屏蔽信号。如果清理必须屏蔽，那就回到 5.2 的坑里；这种情况下 7.4 的两个编号或 supervisor 才是兜底。

---

## 兜底交给 supervisor

### 9.1 systemd 的 TimeoutStopSec

[systemd.service(5)](https://man7.org/linux/man-pages/man5/systemd.service.5.html) 对 `TimeoutStopSec=` 的说明：

> Second, it configures the time to wait for the service itself to stop. If it does not terminate in the specified time, it will be forcibly terminated by SIGKILL (see KillMode= in systemd.kill(5)).

这里用的是 `SIGKILL`，不是再发一次 `SIGTERM`。同一段还说明：没有配置 `ExecStop=` 时，服务立即收到 SIGTERM。systemd 不依赖应用数信号，它按时间兜底。

### 9.2 一份 unit 片段

```ini
[Service]
ExecStart=/usr/local/bin/worker
# 停止时先发 SIGTERM；超过 30 秒仍未退出则 SIGKILL
TimeoutStopSec=30s
```

`TimeoutStopSec` 不写时取 `DefaultTimeoutStopSec`。应用侧的时间预算要小于它：比如清理预算 10 秒，第二发在 10 秒内直接 `_exit`，10 秒后无论有没有第二发都退；systemd 的 30 秒是最后一道。

### 9.3 SIGKILL 不可捕获

signal(7)：「The signals SIGKILL and SIGSTOP cannot be caught, blocked, or ignored.」[sigprocmask(2)](https://man7.org/linux/man-pages/man2/sigprocmask.2.html) 也写「It is not possible to block SIGKILL or SIGSTOP. Attempts to do so are silently ignored.」所以应用不能指望「屏蔽了 SIGKILL 就能慢慢清理」；能做的只有把清理控制在预算内。反过来说，这也是唯一不依赖应用配合的强退路径：即使应用把 SIGTERM 屏蔽到天荒地老，supervisor 的时间一到，进程照样结束。

### 9.4 三层时间预算怎么排

推演：第一层，handler 只置位（微秒级）；第二层，应用内时间窗（如 10 秒）内收到第二发就立即退，超窗也退；第三层，supervisor 的 `TimeoutStopSec`（如 30 秒）到点 SIGKILL。三层的关系是 `handler 时间 << 应用窗口 < TimeoutStopSec`，每层都留余量。任何一层都不依赖「信号会来两次」这个假设。

---

## 验收：怎么确认自己的实现没踩坑

### 10.1 检查清单

- 清理路径上是否调用 `sigprocmask`/`pthread_sigmask` 屏蔽了停机信号？屏蔽了多久？
- handler 里有没有耗时操作？有没有调用非异步信号安全的函数？
- 多线程下是否所有线程都屏蔽了停机信号？有没有专门的处理线程或 signalfd？
- 安装 handler 时是否带了 `SA_RESTART`？事件循环靠什么醒来？
- 「强退」是否复用了「优雅」的同一个信号编号？
- 有没有靠 `kill` 的返回值判断「对方收到了几次」？（`kill` 成功只表示信号已生成，不表示被处理）
- supervisor 的 `TimeoutStopSec` 是否大于应用自己的清理预算？
- 是否检查了 `sigqueue` 的 `EAGAIN`？

### 10.2 一个可复现的自测

```bash
# 编译并跑五组对照（探针源码见第 2 节）
$ gcc -O1 -Wall -o sigprobe sigprobe.c
$ ./sigprobe block_std        # delivered=1
$ ./sigprobe block_rt         # delivered=10
$ ./sigprobe handler_std      # delivered=2
$ ./sigprobe handler_nodefer  # delivered=11
$ ./sigprobe block_two        # delivered=2
```

要测自己的服务，可以在它运行期间用 `kill -TERM <pid>` 连发两次，同时观察 `/proc/<pid>/status` 的 `ShdPnd` 是否只剩一位；或者用 `strace -e trace=rt_sigprocmask,rt_sigaction` 看它什么时候屏蔽、什么时候解除。注意 `strace` 会改变时序，结论以「是否合并」为准，不要拿它量微秒级窗口。

### 10.3 什么时候可以直接用信号

推演：如果信号只用来「通知有事发生」，不承载次数与顺序（例如 SIGHUP 重载配置、SIGCHLD 回收子进程、SIGWINCH 重绘），标准信号完全够用，合并甚至是好事——重载两次不如重载一次。只有当「次数」本身是语义的一部分（第一发/第二发、每个任务一个信号）时，才需要排队或换编号。把「第二发强退」当成次数语义，是这类设计最常见的起点。
