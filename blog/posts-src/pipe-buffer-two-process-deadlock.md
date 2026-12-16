---
title: "先 wait 后读：64 KiB 之后父子互等"
description: "管道是一本只有 65536 字节余额的账：子进程写满了就挂在内核的 write 里，父进程的 wait() 等的却是退出。两个进程各等一边，谁都不动，而且一条错误信息都不会有。"
date: 2026-12-16 21:55:00
category: 系统编程
tags: ["Linux", "pipe", "subprocess", "进程"]
read_time: 12
slug: pipe-buffer-two-process-deadlock
---

## 先给这只账户开个户：65536 从哪来

读这篇文章的人应该已经用过 `subprocess`，也知道「阻塞」是什么意思：调用不返回，线程停在那儿。前置就这两条，剩下的每个数字都是本机跑出来的。本机是 aarch64、2 vCPU、内核 `7.0.0-1020-oracle`，Python 3.14.9。

管道（pipe）在内核里是一段环形缓冲，有确定的容量。容量决定了「在没人读的情况下，写入方能先塞进去多少」。要谈父子互等，先把这只账户的初始余额查清楚：

```python
import fcntl, os

F_GETPIPE_SZ, F_SETPIPE_SZ = 1032, 1031   # Linux 的 fcntl 命令号
r, w = os.pipe()
print(fcntl.fcntl(w, F_GETPIPE_SZ))       # 容量
print(os.fpathconf(w, 'PC_PIPE_BUF'))     # 单次写入的原子边界
print(os.sysconf('SC_PAGE_SIZE'))         # 页大小
```

四项实测值：

| 量 | 本机实测 | 取法 |
|:-----|-----:|:-----|
| 管道容量 | 65536 字节 | `fcntl(fd, F_GETPIPE_SZ)` |
| 页大小 | 4096 字节 | `getconf PAGE_SIZE` |
| 单次写入原子边界 | 4096 字节 | `fpathconf(fd, 'PC_PIPE_BUF')` |
| 容量上限 | 1048576 字节 | `/proc/sys/fs/pipe-max-size` |

`65536 ÷ 4096 = 16`。内核给一条管道分配 16 个页框，每个 4096 字节，加起来是 65536。这个数字不是常量，而是「默认开户余额」：它按页记账，16 就是这条管道的页数。

第二件事要立刻说清：**65536 不是上限。** 同一台机器上 `/proc/sys/fs/pipe-max-size` 是 1048576，非特权进程可以通过 `fcntl(fd, F_SETPIPE_SZ, n)` 把容量抬到这个值以内；再高就需要超出普通用户的权限，本机把同一段代码改成请求 2 MiB 时直接被拒（`EPERM`）。所以 65536 属于「默认配置」，不属于「物理定律」。这一条在后面会变成对照实验：同一份代码、同一份输出，只改容量，行为就从互等变成正常退出。

（`fcntl` 的 1032 / 1031 不是猜的：`/usr/include/linux/fcntl.h` 里写着 `F_SETPIPE_SZ = F_LINUX_SPECIFIC_BASE + 7`、`F_GETPIPE_SZ = F_LINUX_SPECIFIC_BASE + 8`，而 `/usr/include/asm-generic/fcntl.h` 里 `F_LINUX_SPECIFIC_BASE` 是 1024，1024 + 7 = 1031，1024 + 8 = 1032。Python 没有为这两个命令号提供符号常量，只能用数字。）

## 记第一笔：300 KB 只落进去 65536

账户开好了，把子进程请进来。它做的事只有一件：往标准输出写 307200 字节，也就是 300 KiB；父进程做的事也只有一件：先 `wait()`，读留到后面。

```python
import subprocess, sys, time

CHILD = "import sys; sys.stdout.buffer.write(b'A'*307200); sys.stdout.buffer.flush()"
p = subprocess.Popen([sys.executable, "-c", CHILD], stdout=subprocess.PIPE)
t0 = time.time()
try:
    p.wait(timeout=3)
except subprocess.TimeoutExpired:
    print("超时于 %.3f s, poll() = %s" % (time.time() - t0, p.poll()))
```

输出：

```
超时于 3.000 s, poll() = None
```

3 秒整到了，`wait` 没有返回。`poll()` 是 `None`，意思是子进程还活着——它既没退出，也没出错。父进程这边等到的是一个超时异常，而那只是 `timeout=3` 这个参数自己造出来的；把 `timeout` 去掉，同一个 `wait()` 会一直等下去。换成 1 秒、2 秒、3 秒、5 秒各查一次 `poll()`，四次全是 `None`，第 5 秒时子进程依然停在原地。

再补一刀，看账上到底有多少钱：不读了，直接杀掉子进程，然后读残余。

```python
p.kill()
p.wait()
print("可读字节 =", len(p.stdout.read()))
```

```
可读字节 = 65536
```

正好 65536。子进程要写 307200，落进管道的只有 65536，剩下的 241664 一个字节都没进内核——它们还在子进程那边，没被写出去。

记账的规矩在这里定下来：**余额 = 管道里还能塞多少，写一笔扣一笔，读一次还一笔。** 开户余额 65536，子进程申请 307200，账上只够 65536，于是这笔交易做了一半就停在柜台前。

## 余额见底：写入方停在内核的 write 里

「停了」是个含糊的说法。停在用户态还是停在内核里，后果完全不同。查一下 `/proc`：

```bash
pid=<子进程 pid>
awk '{print $3}' /proc/$pid/stat   # 状态列
cat /proc/$pid/wchan               # 内核里正在等谁
awk '{print $1}' /proc/$pid/syscall # 正在执行哪个系统调用
```

```
S
anon_pipe_write
64
```

三行合起来说明：进程状态是 `S`（睡眠），它睡在 `anon_pipe_write` 这个内核函数上，当前系统调用号是 64——在这台 aarch64 机器上，asm-generic 编号 64 就是 `write`。

这条证据把「卡住」的机制钉死了：子进程的 `write(2)` 已经进入内核，内核先把它能收的 65536 字节拷进页框，然后发现余额为 0，就把这个进程挂到管道对象的等待队列上睡眠。**它没有返回。** 用户态那一侧，`write()` 这个调用还在原地，连返回值都还没拿到，所以没有 `OSError`、没有 `EPIPE`、没有异常栈。任何指望「写失败会报错」的兜底逻辑，在这一步全部失效——故障还没走到能报错的位置。

`/proc` 里还有一条旁证：`ls -l /proc/<子进程 pid>/fd/1` 显示的是 `pipe:[94526]`，一条匿名管道；`fdinfo/1` 里 `flags: 01` 即 `O_WRONLY`、`pos: 0`。位置停在 0 也说明这段缓冲不靠文件偏移推进，读走的数据直接消失，余额只会被读操作还回来。

内核不把「余额为 0」当成错误，这是一个语义选择：管道是流，写入方快于读方时，正确的动作是让写入方等，而不是丢数据或者报错。背压在这里是默认行为，也是默认的陷阱——只要读的那一侧不动，等待就没有尽头。

## 把等待图画出来：wait() 等的是退出，不是数据

父进程此刻在干什么？同样查 `/proc`。不带 `timeout` 的 `p.wait()`，结果是 `state = S`、`wchan = do_wait`——它睡在 `do_wait` 上，也就是 `wait4` 那一族系统调用里，等子进程改变状态。

带 `timeout` 的写法，`wchan` 换成了 `hrtimer_nanosleep`。这不算矛盾，看一眼源码就明白：CPython 的 `subprocess.Popen._wait` 在 POSIX 上分成两条路，没有 `timeout` 时直接阻塞在 `waitpid`；有 `timeout` 时进入一个轮询循环，用 `time.sleep(delay)` 反复 `_try_wait(WNOHANG)`，`delay` 从 500 微秒起步、每次翻倍、封顶 50 毫秒。所以那 3.000 秒里，父进程是在一次次小睡和一次次「退了吗」的探问中过去的。两条路的等待对象完全相同：子进程的退出。两条路也都不看管道。

两边一画就清楚了：

```
父进程                                子进程
  p.wait()                              write(2, buf, 307200)
     │                                     │
     │                                     ├── 拷入 65536 字节，余额 0
     ▼                                     ▼
  wait4(child)                       挂到管道等待队列，睡眠
     │ 睡眠于 do_wait                      │
     │                                     │ 等「有人读走数据、余额 > 0」
     └──────── 等 child 退出 ──────────────┘
                    ↑
              没有人读这条管道
```

这是一个闭合的环：父进程要子进程退出才返回，子进程要父进程读走数据才继续执行。父进程手里握着唯一的解锁动作（读），却把它排在 `wait()` 之后；子进程握着父进程等待的条件（退出），却永远走不到退出那一步。（图按不带 `timeout` 的 `p.wait()` 画；带 `timeout` 时左侧那一格换成上面说的轮询循环，环的两端不变。）

有一点值得单独强调：父进程阻塞在「等子进程退出」这件事上，不在 `read` 上。这意味着它连「管道已经满了」这个事实都观测不到。它不知道子进程卡在写里，只知道子进程没退出。日志里不会出现「pipe full」，因为内核根本没打算把这件事通知给等待方。

环是可以被第三方动作打破的。把读插进来，账立刻继续记：

```python
data = p.stdout.read()      # 先抽干
print(len(data), p.wait())  # 307200 0
```

读到 307200，`wait()` 返回 0。读把余额一笔笔还回去，子进程的 `write` 得以继续，写完、退出，父进程的等待条件成立。同一份代码，只调整了读和等的先后顺序，结局从永久挂起变成正常收尾。

读的粒度不影响结论：一次 `read()` 读全部、或者 `read(4096)` 循环 16 次，效果一样——每读走一页，余额就回一页，写入方就能再推进一页。两种写法本机都跑过，读到的总量都是 307200，`wait` 都返回 0。真正的约束是「读必须持续到 EOF」：先读走 100000 字节再去 `wait(2)`，实测依然超时，因为剩下的输出很快又把余额填满，环重新合上，只是卡住的偏移量变了。

## 边界精确到 1 个字节

「输出超过容量就卡」这句话太粗，值得量到边界上。固定 `wait(timeout=2)`，只改子进程的输出量：

| 子进程输出 | `wait(2)` 的结果 |
|-----:|:-----|
| 4096 | 退出 0，0.031 s |
| 65535 | 退出 0，0.031 s |
| 65536 | 退出 0，0.032 s |
| 65537 | 超时，被杀 |
| 73728 | 超时，被杀 |
| 307200 | 超时，被杀 |

65536 恰好写完就退，65537 差一个字节就过不去。这条刻度把「容量」和「行为」钉在了同一个位置上：容量就是余额，余额耗尽的那一刻写入方停下，多一个字节都不行。

顺带解释了为什么这类 bug 在测试环境里藏得住：测试用的输入小、输出短，几十 KB 的量级根本碰不到 65536 这条线。只有真实数据、详细日志、完整报告才会越过它，而这些恰好只在大文件、大仓库、线上 verbose 开关打开的时候出现。

## 改额度：1 MiB 之后同一笔账平了

上一节证明了余额决定行为。那就把余额改掉，看同一个子进程会不会被卡：

```python
p = subprocess.Popen([sys.executable, "-c", CHILD], stdout=subprocess.PIPE)
print(fcntl.fcntl(p.stdout.fileno(), F_GETPIPE_SZ))              # 65536
print(fcntl.fcntl(p.stdout.fileno(), F_SETPIPE_SZ, 1048576))     # 1048576
t0 = time.time()
print(p.wait(timeout=3), "%.3f s" % (time.time() - t0))          # 0 0.031 s
print(len(p.stdout.read()))                                      # 307200
```

```
65536
1048576
0 0.031 s
307200
```

同一个子进程、同样 307200 字节输出、父进程同样先 `wait()` 后读——这次没有任何卡顿，`wait` 在 0.031 秒返回 0，读出来 307200 字节完整无损。账户余额从 65536 抬到 1048576，一笔 307200 的支出在余额之内，写入方写完就退，环没有合上。

0.031 秒这个数要解释清楚，否则会被误读成「读 300 KB 花了 31 毫秒」。同一台机器上跑一个什么都不做的子进程（`python3 -c pass`），耗时是 0.0302 s、0.0308 s、0.0311 s 三次——0.031 秒基本全是 Python 解释器启动。数据在管道里的搬运量级远小于这个地板值。

两条边界实验值得一起记下来。第一，容量有上限：`F_SETPIPE_SZ(2 * 1024 * 1024)` 返回 `OSError: [Errno 1] Operation not permitted`，因为 2 MiB 超过了 `/proc/sys/fs/pipe-max-size` 的 1048576，非特权进程越不过去。第二，容量按页取整：请求 100000 得到 131072（32 页），请求 1000 得到 4096（1 页）。内核记的是页数，你给的不是页的整数倍，它向上取整。

改容量把阈值推远了，但没有消灭这个结构。300 KB 在 1 MiB 的账户里平了；把子进程的输出换成 30 MB，同一个环在 1 MiB 账户里照样合上。（这一句是从同一份脚本直接外推的：把 `307200` 换成 `30 * 1024 * 1024`，`wait(3)` 会重新超时。）

## 4096 记的是另一本账：原子性

到这里必须把两个数字分开，否则前面所有推论都会被带偏。65536 是余额，4096 是另一回事：`PIPE_BUF`，单次写入的原子边界。用非阻塞写实测三个场景，管道的容量都设回 65536：

| 余额（可写空间） | 写入量 | 结果 |
|-----:|-----:|:-----|
| 5000 | 8192 | 返回 4096（部分写） |
| 3000 | 4096 | `EAGAIN`，一个字节也没写 |
| 3000 | 3000 | 返回 3000 |

第一行：余额只有 5000，写 8192 会被切开，内核先写 4096，返回部分写的字节数。第二行是关键——余额还有 3000，写 4096 却被整个拒绝，因为 `4096 ≤ PIPE_BUF`，内核承诺这次写要么全部成功、要么一个字节都不动，不允许拆开。第三行：写 3000 小于 `PIPE_BUF`，也不超过余额，整笔通过。

所以两个数字各管一件事：`PIPE_BUF` 管「一次写会不会被撕开」，65536 管「一共能积多少」。它们恰好都是 4096 的倍数，又都在同一个量级附近，混为一谈就会得出错误结论，例如「写超过 4096 会被截断」——实测第一行返回 4096 只说明这次系统调用先写这么多，剩下的交给后续调用，总量仍然可以到 65536。

还有一层：上面的部分写只发生在 `O_NONBLOCK` 下。阻塞模式里，写 8192 但余额不足时内核不会返回 4096，它会等，等到凑够或者等到有空间继续写——那正是上一节里子进程停住不走的那条路径。

## 代价记在谁头上

互等的成本分三份，落在三个地方：

- **父进程**：时间耗在 `wait4` 上。这段时间它不处理别的请求，一个线程或一个工作进程就这么被占住；
- **子进程**：一直活着，占着 pid、占着内存、占着管道 inode，本该几毫秒结束的任务变成常驻；
- **观测面**：什么都没有。没有异常、没有错误日志、没有非零退出码（进程还没退出），`ps` 里两个进程都是安静的 `S` 状态。

第三份代价最贵。一条挂死的任务在监控上看起来和一条正在跑的任务没有区别，直到有人发现某个接口的响应时间变成了分钟级，或者某个定时任务的「上次成功时间」停在了几小时前。排查时最容易走错的方向是去查子进程本身——毕竟它「还在跑」；真正的原因在父进程的调用顺序上，而那里一行日志都没有。

时间这一维也要摆正：这不是「慢」，而是「没有上界」。一笔不平的账，等待时长不服从任何分布，平均值、P99 都算不出来，监控只能在超时阈值被击穿之后才知道出事。生效的顺序通常是：请求超时 → 上游重试 → 同一批 worker 被占住 → 队列堆高 → 整个服务拒绝新请求。第一次故障点是一个请求，最后一次是全部请求，中间没有任何一次真正的报错。

下面这段是推演，不是本机实测：假设这段 `Popen` + `wait()` 写在一个 HTTP 处理函数里，子进程是转码、打包、或者调用某个命令行工具。输出小于 65536 时一切正常；某天输入变大、或者打开了 verbose，输出越过 65536，这个请求就再也不会返回。前端的表现是接口超时，服务端的表现是「进程还在、CPU 不高、日志停了」。等到上游超时重试，同样的一批线程又被占住，故障从「一个请求慢」扩散成「整个服务不可用」。整个过程没有一次 `OSError`。

这也是这类问题在代码评审里难被发现的原因：它读起来完全正常。「起个子进程、等它跑完、再收输出」——每一句都符合直觉，错的只是这三句的排列顺序。

## 三种条件同时成立才噬人

把触发条件列全，比背结论有用：

1. **输出总量超过管道余额**（默认 65536 字节）；
2. **子进程在写的时候不会停下来做别的事**：一次性 flush 全部输出，或者持续往 stdout 写日志，写完才继续计算；
3. **父进程在 `wait()` / `join()` 期间没有读管道**。

三条同时成立，环就合上。缺一条就不会死：输出只有 60 KB，条件一不成立；子进程边算边输出、中间有大段间隔且父进程在间隙里读，条件二不成立；父进程用 `communicate()`，条件三不成立。

`stderr` 要单独算一笔。`stderr=subprocess.PIPE` 开的是另一条管道，账户独立，余额同样是 65536。所以「stdout 读得很勤」不能救 stderr：某个库往 stderr 打了 100 KB 警告，父进程只盯着 stdout，照样互等。`Popen.wait()` 的文档在 Note 里写得很直白：接 `stdout=PIPE` 或 `stderr=PIPE`、子进程输出多到把管道缓冲堵住时，"This will deadlock"，并直接建议改用 `Popen.communicate()`。

输出量这一条要按「子进程写到 stdout 的总字节数」来估，而不是按代码里 `print` 的次数。越线的输出常常不是自己写的：日志库的行数、进度条的刷新、`tar -v` 的每个文件名、编译器打印的每个 warning、某个 SDK 在启动时吐的 banner。判断时只看一个量：这条管道在实际运行中可能出现的最大字节数。

还有一种变体值得记：先用 `Popen` 起进程，然后 `p.wait(timeout=N)` 加上「超时了就 kill 再读」的兜底。这套写法不会永久挂死，但它在超时那一刻扔掉的是**仍然有效的输出**，并且把「管道满了」误判成「子进程太慢」。诊断方向从这里就歪了。

## 自己复现这套判断

下面这个脚本把前面每一笔账都跑一遍，只依赖标准库，Linux 上直接运行。五段输出对应五条结论：开户余额、死锁现场、抽干后正常退出、改额度后不再卡、`communicate` 的耗时。

```python
#!/usr/bin/env python3
"""pipe-ledger.py — 复现「先 wait 后读」在 64 KiB 管道上的父子互等"""
import fcntl, os, subprocess, sys, time

GET, SET = 1032, 1031
CHILD = "import sys; sys.stdout.buffer.write(b'A'*307200); sys.stdout.buffer.flush()"


def ledger():
    r, w = os.pipe()
    cap = fcntl.fcntl(w, GET)
    page = os.sysconf('SC_PAGE_SIZE')
    print("容量 = %d | PIPE_BUF = %d | 页 = %d | 页数 = %d"
          % (cap, os.fpathconf(w, 'PC_PIPE_BUF'), page, cap // page))
    os.close(r); os.close(w)


def deadlock():
    p = subprocess.Popen([sys.executable, "-c", CHILD], stdout=subprocess.PIPE)
    t0 = time.time()
    try:
        p.wait(timeout=3)
        print("wait 返回", p.returncode)
    except subprocess.TimeoutExpired:
        print("wait(3) 超时于 %.3f s, poll() = %s" % (time.time() - t0, p.poll()))
    p.kill(); p.wait()
    print("kill 后可读字节 =", len(p.stdout.read()))


def drained_then_wait():
    p = subprocess.Popen([sys.executable, "-c", CHILD], stdout=subprocess.PIPE)
    time.sleep(0.5)
    data = p.stdout.read()      # 先抽干管道
    rc = p.wait(timeout=5)      # 再等退出
    print("抽干后读到 = %d, wait = %s" % (len(data), rc))


def bigger_pipe():
    p = subprocess.Popen([sys.executable, "-c", CHILD], stdout=subprocess.PIPE)
    before = fcntl.fcntl(p.stdout.fileno(), GET)
    after = fcntl.fcntl(p.stdout.fileno(), SET, 1048576)
    t0 = time.time()
    rc = p.wait(timeout=3)
    print("容量 %d -> %d, 不读直接 wait = %s, 耗时 %.3f s, 随后可读 %d 字节"
          % (before, after, rc, time.time() - t0, len(p.stdout.read())))


def communicate_timed():
    t0 = time.time()
    out = subprocess.run([sys.executable, "-c", CHILD], capture_output=True).stdout
    print("communicate: %.4f s, %d 字节" % (time.time() - t0, len(out)))


if __name__ == "__main__":
    ledger(); deadlock(); drained_then_wait(); bigger_pipe(); communicate_timed()
```

本机两次运行的输出：

```
容量 = 65536 | PIPE_BUF = 4096 | 页 = 4096 | 页数 = 16
wait(3) 超时于 3.000 s, poll() = None
kill 后可读字节 = 65536
抽干后读到 = 307200, wait = 0
容量 65536 -> 1048576, 不读直接 wait = 0, 耗时 0.031 s, 随后可读 307200 字节
communicate: 0.0309 s, 307200 字节
```

第二次运行时除耗时抖动（`0.031` / `0.032`、`0.0309`）外，其余数字逐字一致：容量 65536、`PIPE_BUF` 4096、16 页、超时 3.000 秒、kill 后 65536 字节、抽干后 307200 字节、改额度后 `wait = 0`。

要自己加一组对照，就改 `CHILD` 里的输出量：换成 65536 观察 `wait` 正常返回，换成 65537 观察它超时。这两个数字是这套判断的分水岭，跑一次比读十遍解释更省事。

## 收口：先把管道抽干，再等退出

三个可用的写法，按推荐程度排：

- `subprocess.run(..., capture_output=True)` 或 `Popen.communicate()`。它在内部同时做读和等，读线程把余额不断还回去，等的那一侧在数据流干净后拿到退出码。本机实测 307200 字节 0.0309 秒，与空跑一个子进程的 0.0302–0.0311 秒同量级，读这件事本身没有可测的额外开销。能用它就别自己写循环。
- 自己读：`while chunk := p.stdout.read(65536)` 一直读到返回空（EOF），然后再 `p.wait()`。顺序是**读在前、等在后**；读到 EOF 意味着子进程已经关掉了写端，此时 `wait` 不会久等。
- 必须并行时：把读放进后台线程或 `selectors`，让「读」和「等」同时发生。`communicate()` 做的就是这件事的通用版本。

反面清单同样短：不要在 `wait()` 之前不读；不要以为 `wait(timeout=N)` 是安全网（它只是把永久挂起换成超时，代价是丢弃有效输出并误导诊断）；不要把「抬高容量」当成修复（它只把阈值推远，`F_SETPIPE_SZ` 的返回值还受 `/proc/sys/fs/pipe-max-size` 约束）。

同一个「固定大小的缓冲被写满、失败落在错误的那个对象上」的结构，在这个站上还有两篇可以对照着看：[《1MB 不是建议值，是同一个进程里所有 Binder 事务共享的顶》](/blog/posts/binder-buffer-is-a-shared-budget.html) 讲的是同一个进程内所有在途事务共用一块预算，报错落在最后一个请求上；管道这里换了一层，变成两个进程各自等着对方先动，而且连报错都没有。资源归属与排队长度造成的另两种误判，分别在[锁文件](/blog/posts/a-lock-file-outlives-its-process.html)和[连接池](/blog/posts/pool-size-is-a-queue-length.html)那两篇里，不在这里重复。

管道这本账的特殊之处只有一句：余额 65536，写的人和等的人各站一边不动，账就永远不平；让它平掉需要一个第三方动作——读。而那个动作，恰恰被写在了 `wait()` 后面。
