---
title: "2MB 的参数上限是幌子：先撞上的墙在 128KB，还是内核随手定的"
description: "getconf ARG_MAX 给的是栈上限的四分之一，可 2MB 基本轮不到。真正先拦住你的是单串 131,072 字节，而它的注释里写着 essentially random。"
date: 2026-12-15 22:30:00
category: 系统编程
tags: ["Linux", "execve", "内核", "命令行"]
read_time: 15
slug: arg-max-two-walls
---

读这篇需要两件东西：知道 `execve(2)` 是进程把自己换成另一个程序的唯一路径，知道父进程 fork 出子进程后要把 argv 与 envp 整块交给内核。不用读 `fs/exec.c`，也不用改任何内核参数。下面每个数字都在一台 Linux `7.0.0-1017-oracle`（aarch64、4 KiB 页、GNU findutils 4.9.0）上重跑过，命令与输出都贴着。

## 先把判据立起来：一条命令要必然撞墙，得同时凑齐五件事

与其跟着一个数字走，不如反过来问：如果我要让某条命令**必然**拿到 `E2BIG`，需要同时满足哪些条件？把必要条件列全，再看现实里的做法逐条对照，判据自己就浮出来了。

条件一，某**单个**字符串（一个参数，或一个环境变量，含 `NAME=` 前缀）长度达到 131,072 字节。这一条与栈大小无关，只与页大小有关。

条件二，或者所有字符串**加起来**超过总预算。总预算不是常数，它随 `RLIMIT_STACK` 变化。

条件三，总预算的占用是 argv 与 envp **共用**一份。你给命令加参数时，父 shell 导出的环境变量已经在里面占着位置了。

条件四，调用方式必须是「一次性把整份清单交给 execve」。中间夹一层会分块的工具（`xargs`、`find -exec {} +`），这道墙就被绕开了。

条件五，字符串里不能有 NUL。参数是 C 字符串，内核按 NUL 截断，所以「一个 300 KB 的参数」在字节层面根本不存在——它一定是被拆成数组元素的。这一点连 Python 都拦在更早的地方：

```python
>>> import subprocess
>>> subprocess.run(['/bin/true', 'a\x00b'])
ValueError: embedded null byte
```

C 里没有这层报错，`strlen` 会在 NUL 处停在 `a`，后面的 `b` 被静默丢弃——一个「拼接后传参」的脚本里混进 NUL，现象是参数莫名变短而不是报错。

这五条里，前两条决定了墙的高度，第三、四条决定了你会不会真的走到墙前面，第五条决定了你能不能靠拼接绕过。下面逐条算。

## 算第一道墙：单串 131,072 字节，来自 PAGE_SIZE × 32

`MAX_ARG_STRLEN` 不在 `man 2 execve` 里，也不在 `getconf` 的任何一项里。它在内核头文件里，跟着注释一起：

```c
/*
 * These are the maximum length and maximum number of strings passed to the
 * execve() system call.  MAX_ARG_STRLEN is essentially random but serves to
 * prevent the kernel from being unduly impacted by misaddressed pointers.
 * MAX_ARG_STRINGS is chosen to fit in a signed 32-bit integer.
 */
#define MAX_ARG_STRLEN (PAGE_SIZE * 32)
#define MAX_ARG_STRINGS 0x7FFFFFFF
```

这段原文来自本机 `/usr/include/linux/binfmts.h`（第 9 至 16 行）。`essentially random` 是内核自己写的措辞：这个上限不是从栈、不是从内存、也不是从任何硬件约束推导出来的，是为了挡住「野指针指过来一串离谱长度」而随手定的一个够用的数。

于是它等于页大小乘 32。本机 `getconf PAGE_SIZE` 给的是 4096：

```bash
$ getconf PAGE_SIZE
4096
$ python3 -c "print(4096*32)"
131072
```

131,072 字节 = 128 KiB。这就是那道 128 KB 的墙的来历：它是页大小的函数，与你的机器有多少内存、栈开多大、命令有多重要都无关。

### 边界精确到字节

拿 `/bin/true` 试四个相邻长度，长度指参数本身的字节数：

```python
import subprocess, errno
for n in (131070, 131071, 131072, 131073):
    try:
        subprocess.run(['/bin/true', 'a' * n])
        print(n, 'OK')
    except OSError as e:
        print(n, 'errno=%d %s' % (e.errno, errno.errorcode[e.errno]))
```

本机输出：

```text
131070 OK
131071 OK
131072 errno=7 E2BIG
131073 errno=7 E2BIG
```

分界线落在 131,071 与 131,072 之间，而且 131,071 能过。原因在第五条条件：C 字符串要带结尾的 NUL，内核比的是「长度 + 1」与 `MAX_ARG_STRLEN`。131,071 + 1 = 131,072，正好等于上限，判据是「大于」才拒绝，所以擦着边过；131,072 + 1 = 131,073 就出界了。

这也解释了为什么很多人第一次遇到它时报的是「Argument list too long」而不是别的：glibc 把内核的 `-E2BIG` 翻译成 `errno 7`，Python 抛 `OSError`，shell 打印那句话，三者指向同一件事。

### 这道墙跟栈没关系

值得单独记一笔：把栈从默认的 8 MiB 调到 64 MiB，单串上限一个字节都不会动。本机实测：

```bash
$ bash -c 'ulimit -s 65536; getconf ARG_MAX; python3 -c "
import subprocess
for n in (131071, 131072):
    try:
        subprocess.run([\"/bin/true\", \"a\" * n]); print(n, \"OK\")
    except OSError as e: print(n, \"errno\", e.errno)
"'
6291456
131071 OK
131072 errno 7
```

`getconf` 从 2,097,152 涨到 6,291,456，总预算翻了三倍；而 131,072 依旧 `errno 7`。这就是两道墙互相独立的直接证据：调栈只能抬高账本，抬不动单笔上限。

它只认 `PAGE_SIZE`。在 64 KiB 页的机器上（`PAGE_SIZE * 32` 就是 2 MiB），同一个常量会变成 2,097,152——128 KiB 这个数字是 4 KiB 页的产物，不是普适常数。我手上只有 4 KiB 页的机器，这一句是从宏定义推的，没实测。

## 算第二道墙：2 MiB 是栈的四分之一，不是常数

`getconf ARG_MAX` 报的那个数才是大家背下来的 2,097,152。它同样是算出来的，输入是栈上限：

```bash
$ for kb in 512 1024 2048 4096 8192 16384 24576 32768; do
>   printf "%6s KB -> %s\n" "$kb" "$(bash -c "ulimit -s $kb; getconf ARG_MAX")"
> done
```

本机输出：

```text
   512 KB -> 131072
  1024 KB -> 262144
  2048 KB -> 524288
  4096 KB -> 1048576
  8192 KB -> 2097152
 16384 KB -> 4194304
 24576 KB -> 6291456
 32768 KB -> 6291456
```

前七行是干净的线性关系，写成式子：

```text
ARG_MAX = RLIMIT_STACK / 4
```

512 KiB 栈 → 131,072；2048 KiB → 524,288；8192 KiB → 2,097,152。三个数字分别等于 `512*1024/4`、`2048*1024/4`、`8192*1024/4`，误差为零。

### 二十四兆之后不再涨

表里最后两行是同一个数：24 MiB 栈和 32 MiB 栈都给 6,291,456。再往上测 64 MiB，还是 6,291,456。于是完整式子是：

```text
ARG_MAX = min(RLIMIT_STACK / 4, 6291456)
```

6,291,456 = 6 MiB，恰好是默认 8 MiB 栈的四分之三。这个拐点是我实测出来的：24 MiB 时两条分支相交（24/4 = 6），再加大栈只会让 `min` 一直取右边。所以「总预算 = 栈上限 ÷ 4」这句话只在栈不超过 24 MiB 时成立，超过之后它变成常数 6 MiB。

### 512 KiB 栈时，两道墙撞在一起

看表里第一行：512 KiB 栈给 `ARG_MAX = 131,072`，和 `PAGE_SIZE * 32` 完全相等。这不是设计，是巧合——`512*1024/4` 与 `4096*32` 碰巧都是 2 的 17 次方。它意味着在 512 KiB 栈下你无法区分自己撞的是哪道墙：任何超过 131,072 的总量，都必然先有一个字符串超过 131,072。诊断这类问题时，先把栈改回 8192 再看，两道墙就分开了。

### 第三个常量，永远够不着

同一段头文件里还有 `MAX_ARG_STRLEN` 的邻居：

```c
#define MAX_ARG_STRINGS 0x7FFFFFFF
```

注释给它的理由是 `chosen to fit in a signed 32-bit integer`——和 `essentially random` 形成对照：一个是随手挑的够用值，一个是被 32 位有符号整数的宽度逼出来的。21 亿个参数，在任何真实命令行上都不会出现。

但它值得算一遍，因为它能验证记账式的另一半。用空参数把「个数」顶满：

```python
import subprocess
def ok(n):
    try:
        subprocess.run(['/bin/true'] + [''] * n, env={}, capture_output=True)
        return True
    except OSError:
        return False

lo, hi = 1, 400000
while lo < hi:
    mid = (lo + hi + 1) // 2
    if ok(mid): lo = mid
    else: hi = mid - 1
print(lo)
```

本机输出 `233013`。每个空参数占 1 字节 NUL 加 8 字节指针，共 9 字节，`2097152 / 9 = 233,016`；再扣掉 34 字节固定开销（`argv[0]` 的 `/bin/true` 10 字节、它的指针 8 字节、两个 NULL 指针 16 字节），落在 233,013。

把这个数放到 6 MiB 的上限预算下：`6,291,456 / 9 ≈ 699,050`。也就是说这台机器上一条命令最多带约 70 万个参数，离 21 亿差三个数量级。要让 `MAX_ARG_STRINGS` 变成真正的约束，预算得先涨到 `2^31 * 9` 字节，约 19 GB——而预算被 6 MiB 封死。所以第三个常量在本机是不可达的，参数个数永远不是你的瓶颈。

## 看两道墙谁先到：预算还剩 52 万，却只能再塞 13 万

前两节算的是墙高，这一节算的是你走到墙前时，先被哪一道拦下。做一个对照：24 个 65,535 字节的参数，配极小的 envp，先确认能过；然后往里塞一个大环境变量。

```python
import subprocess, errno
base = {}                                  # 空 envp，排除干扰
argv = ['/bin/true'] + ['a' * 65535] * 24

def probe(env):
    try:
        subprocess.run(argv, env=env, capture_output=True); return 'OK'
    except OSError as e:
        return 'E2BIG' if e.errno == 7 else str(e)

print('小 envp        ', probe(base))
print('+1.0 MB 环境变量', probe({'BIG': 'b' * 1048576}))
print('+1.5 MB 环境变量', probe({'BIG': 'b' * 1572864}))
```

本机输出三行：`OK`、`E2BIG`、`E2BIG`。24 个参数本身只占 1,572,864 字节，离 2,097,152 的预算还差 52 万，可加一个 1 MB 的环境变量就死了。

### 把账算到字节

总预算的记账方式是「所有字符串的（长度 + 1）之和，加上每个字符串一个 8 字节指针，再加两个数组各自的 NULL 结尾指针」：

```text
sum(len_i + 1) + 8 * 字符串个数 + 16 <= ARG_MAX
```

那 16 字节是实测对出来的，不是猜的：后面用空参数把个数顶满，`9n + 34 <= 2,097,152` 解出 233,013，与实测完全一致；漏掉这 16 字节就会算成 233,015。

24 个参数那组的账单：`24 * 65536 = 1,572,864`，加 `argv[0]`（`/bin/true`，9 字节 + NUL = 10），加 25 个指针 `25 * 8 = 200`，加两个 NULL 指针 16，合计 1,573,090。预算 2,097,152 减掉它，剩 524,062 字节——这才是你真正还能塞给 envp 的空间。

### 指针为什么也要进预算

因为参数不是「一堆字符串」，是「一张指针表指向一堆字符串」，两样东西都得复制进新进程。execve 把 argv 与 envp 放到新进程栈顶那一段，字符串逐页拷过去，指针数组也一并拷过去——所以参数占的是**栈**的一部分，预算自然按栈来定。这也回答了 `栈/4` 里的除法从哪来：参数区不能把整个栈吃光，内核只允许它用四分之一，剩下的留给被启动程序自己。

同一个原因解释了为什么 8 字节不能忽略：一个空参数没有内容，却仍要一个指针加一个 NUL，9 字节。参数越短、个数越多，指针占比越高。2 万个 10 字节的参数，字符串本身 22 万字节，指针另占 16 万。

用二分法把单个环境变量的上限逼出来：

```python
lo, hi = 0, 600000
while lo < hi:
    mid = (lo + hi + 1) // 2
    if probe({'BIG': 'b' * mid}) == 'OK': lo = mid
    else: hi = mid - 1
print(lo)
```

本机输出 `131067`。注意这个数：**总预算还剩 524,062，可这个环境变量的值最大只能到 131,067**。原因在名字上——`BIG=` 占 4 字节，加 NUL 是 5，`131,067 + 5 = 131,072`，正好顶到 `MAX_ARG_STRLEN`。

这就是标题里那句话的实测依据：2 MB 的总预算在这条命令上是个幌子，你只用掉 1.5 MB 就被 128 KB 的单串墙拦住了；剩余的 524 KB 预算因为无法装进任何一个字符串而作废。

### 反过来，小字符串能把预算吃干净

同样是 24 个大参数，换成 516 个 1,006 字节的小环境变量（`K0000=` 5 字节 + 值 1,000 字节 + NUL = 1,007）：

```text
24 大参数基础      1,573,090
516 个 env 字符串   516 * 1007 = 519,612
516 个指针          516 * 8    = 4,128
合计                            2,096,830  <= 2,097,152   通过
再加一个           +1,007 +8 =  2,097,845  >  2,097,152   E2BIG
```

二分的结果正好停在 516，517 就过不去。两组合起来说明同一件事：预算是**求和**的，与「单个多大」无关；而求和的空间只有在每个元素都足够小时才能用满。

## 找谁最疼：env 堆积，与把清单塞进一个参数的人

判据已经齐了，回到现实里找人。

### 量一下现场，再决定改哪

诊断时先量两个数：envp 占了多少，最长的一个参数有多长。

```bash
$ env | wc -c
3858
$ env | wc -l
90
$ printf '%s\n' "$@" | awk '{print length($0)}' | sort -rn | head -1
```

本机这个 shell 有 90 个变量、3,858 字节（含换行），只占 2,097,152 的 0.2%。看着无害，但其中 `PATH` 一条就 798 字节；CI 里几百个变量、每条几百字节是常态，逼近的正是第四节那 52 万的真实余量。第三条命令给出最长参数的长度，它一旦超过 131,071，剩下的都不用算了。

栈这一侧同样要量。容器把 `RLIMIT_STACK` 设成 1 MiB 时，按上表预算直接落到 262,144——八分之一。命令行一个字没改，昨天能跑今天 `E2BIG`，根因在镜像的 ulimit，不在代码。这种情况下 `ulimit -s` 比 `getconf ARG_MAX` 更接近答案，因为前者是输入、后者是输出。

第一类是 CI 流水线。构建脚本里的 `export` 只增不减，前一个 stage 留下的 token、路径、矩阵参数、缓存指纹全在 envp 里，而它们和你的命令行参数抢同一份 2 MB。上面那组 516 个变量的实验就是它的极端形态：命令行一个字没改，加一个 `export` 就从能跑变成 `E2BIG`。诊断方法很直白——把 envp 清空再跑一次，如果过了，问题在环境不在参数。

第二类是把文件清单或大 JSON 拼成单个参数的人。真实例子是 `git commit -m` 接一段上千行的生成式变更日志：

```python
for n in (131071, 131072):
    try:
        subprocess.run(['git', 'commit', '--allow-empty', '-q', '-m', 'm' * n])
        print(n, 'rc=0')
    except OSError as e:
        print(n, 'errno=%d' % e.errno)
```

本机在一个临时仓库里的输出：131,071 通过，131,072 直接 `errno=7`。`git` 本身没有对消息长度设限，是 execve 在它启动之前就把参数拦下了——所以这类报错永远发生在「命令还没开始执行」的时刻，日志里看不到任何 git 的痕迹。

同一类还有把 `grep` 的模式写成几十万字节的拼接串：

```bash
$ python3 -c "import subprocess; subprocess.run(['/bin/grep', 'a'*200000, '/etc/hostname'])"
[Errno 7] Argument list too long: '/bin/grep'
```

模式串来自 `grep -f` 的文件内容拼接、或 `git ls-files` 的输出 join，都是常见来源。引号里永远是被 execve 拒绝的那个可执行文件路径，不是你的参数——这也是判断「是内核拦的还是程序自己判的」最快的线索。

第三类是反向的：误以为 `ARG_MAX 2 MB` 是安全边界，于是按 1.9 MB 去拼参数。按第四节的结果，只要清单里出现一个超过 128 KB 的成员，这个预算就一分都用不上。

## 定下什么时候该改走 stdin：先看工具自己怎么分块

条件四说「中间夹一层会分块的工具就绕开了」。分块值不该靠记忆，`xargs` 自己会报：

```bash
$ xargs --version | head -1
xargs (GNU findutils) 4.9.0
$ xargs --show-limits </dev/null
Your environment variables take up 3770 bytes
POSIX upper limit on argument length (this system): 2091334
POSIX smallest allowable upper limit on argument length (all systems): 4096
Maximum length of command we could actually use: 2087564
Size of command buffer we are actually using: 131072
```

五行数字都能对本机的 `getconf ARG_MAX = 2,097,152`：

```text
2097152 - 3770 - 2048 = 2091334      # 扣掉当前 envp，再留 2048 字节余量
2091334 - 3770        = 2087564      # 再扣一次 envp，得到「实际可用」
```

最后一行是关键：`Size of command buffer we are actually using: 131072`。GNU xargs 默认按 128 KiB 一批往下发，这个默认值与 `MAX_ARG_STRLEN` 相等纯属巧合，效果是它永远主动停在单串墙以下，用户几乎不可能通过 xargs 触发 `E2BIG`。

`find -exec {} +` 的分块不上报，得从被调用方看。造 3,000 个 191 字节的文件名，让被执行的脚本记录每次收到多少参数：

```bash
$ cat probe.sh
#!/bin/bash
n=$#; bytes=0
for a in "$@"; do bytes=$((bytes + ${#a} + 1)); done
echo "$n $bytes" >> chunks.log

$ find . -name '*.txt' -exec ./probe.sh {} +
$ cat chunks.log
682 130944
682 130944
682 130944
682 130944
272 52224
```

五次调用，前四次每次 682 个参数、130,944 字节，正好卡在 131,072 以下（再加一个 191 + 1 + 8 字节就超了），第五次收尾。用 `xargs -0` 走同一批文件，得到完全相同的 `682 130944` 四行加一行 `272 52224`——GNU find 与 GNU xargs 用的是同一个 128 KiB 缓冲区常量。

### 判据落到操作上

于是决策可以写成四条，按顺序问：

第一条，单个参数会不会超过 131,072 字节？会，就必须换通道（stdin、临时文件、`-f` 选项），没有任何 ulimit 能救。

第二条，所有参数加当前 envp 会不会超过 `min(栈/4, 6 MiB)`？会，就先清 envp 再看，仍然超就换通道。

第三条，清单是不是「一批文件路径」？是，用 `find -print0 | xargs -0` 或 `find -exec {} +`，让工具替你分块，不要自己 join 成字符串。

第四条，工具支持从 stdin 读清单（`git ls-files -z`、`grep -f -`、`tar -T -`）？支持就走 stdin，一并省掉 NUL 与转义问题——这也是条件五的落地方式：文件路径里可能有空格，唯一安全的容器是 NUL 分隔的流，而不是空格 join 的字符串。

`xargs` 在这套判据里是「分块器」，不是「加速器」。它唯一的职责是把一次巨大的 execve 拆成若干次合法的 execve。

## 自己复现这套判断

把前面几节的探针收成一个脚本，跑完能同时验证两道墙与它们的先后关系。存为 `argwall.py`，`python3 argwall.py` 直接运行。

```python
#!/usr/bin/env python3
"""验证 execve 的两道墙：MAX_ARG_STRLEN 与 ARG_MAX。"""
import errno, os, subprocess, sys

def run(argv, env=None):
    try:
        subprocess.run(argv, env=env, capture_output=True)
        return 'OK'
    except OSError as e:
        return 'E2BIG' if e.errno == errno.E2BIG else 'errno=%d' % e.errno

print('PAGE_SIZE      =', os.sysconf('SC_PAGE_SIZE'))
print('MAX_ARG_STRLEN =', os.sysconf('SC_PAGE_SIZE') * 32)

# 第一道墙：单串边界三连
for n in (131071, 131072, 131073):
    print('单串 %6d -> %s' % (n, run(['/bin/true', 'a' * n])))

# 第二道墙：总预算的记账式（二分最大参数个数）
L, budget = 1000, 2097152
def fits(n):
    return n * (L + 1) + (n + 1) * 8 + len('/bin/true') + 1 + 16 <= budget
lo, hi = 1, 4000
while lo < hi:
    mid = (lo + hi + 1) // 2
    if run(['/bin/true'] + ['a' * L] * mid, env={}) == 'OK': lo = mid
    else: hi = mid - 1
print('L=1000 空 envp 最大个数 =', lo, ' 记账式预测 =', max(n for n in range(1, 4000) if fits(n)))

# 两道墙的先后：预算充足，但单串先超
argv = ['/bin/true'] + ['a' * 65535] * 24
print('24x65535 小 envp   ->', run(argv, {}))
lo, hi = 0, 600000
while lo < hi:
    mid = (lo + hi + 1) // 2
    if run(argv, {'BIG': 'b' * mid}) == 'OK': lo = mid
    else: hi = mid - 1
print('单个 env 值上限     =', lo, '（预算余量 524062，却只用到这么多）')
sys.exit(0 if lo == 131067 else 1)
```

本机运行结果（Python 3.14.9）：

```text
PAGE_SIZE      = 4096
MAX_ARG_STRLEN = 131072
单串 131071 -> OK
单串 131072 -> E2BIG
单串 131073 -> E2BIG
L=1000 空 envp 最大个数 = 2078  记账式预测 = 2078
24x65535 小 envp   -> OK
单个 env 值上限     = 131067 （预算余量 524062，却只用到这么多）
```

`2078` 这个数与记账式逐字节吻合：`2078 * 1001 + 2079 * 8 + 10 + 16 = 2,096,736`，再加一组就是 `2,097,745 > 2,097,152`。最后一行 `131067` 是整篇文章的结论：如果这行输出不是 `131067`，说明你的页大小不是 4096，`PAGE_SIZE * 32` 换算出来的墙位会跟着变，前面所有字节数都要按新页大小重算。

脚本退出码用 `lo == 131067` 判定，可以塞进 CI 当一次自检：机器换了页大小，它会红。

想把这套判断搬到线上观测，`execve` 的每次调用都能用 eBPF 抓参数长度——[《Linux eBPF 入门：内核可观测性新范式》](/blog/posts/linux-ebpf-getting-started.html) 里有 tracepoint 的接法，把 `sys_enter_execve` 的 argv 指针解出来量长度，就能在生产里直接看谁在往 128 KB 上撞。

## 收口

三道数字的关系可以压成一句话：`ARG_MAX` 是 `min(栈/4, 6 MiB)`，随环境浮动；`MAX_ARG_STRLEN` 是 `PAGE_SIZE * 32`，只随架构浮动，而它的注释自己承认是随手定的。前者是账本，后者是每笔账的上限——账本再厚，单笔超过 128 KB 也过不去。

两个数之间还藏着一个整齐的倍数：131,072 × 16 = 2,097,152，单串上限正好是默认总预算的十六分之一。它纯属巧合（`4096 * 32` 与 `8192 * 1024 / 4` 都落在 2 的 17 次与 21 次方），但正好解释了为什么「先撞 128 KB」这件事在默认配置下如此稳定：你只有十六笔账可记，每笔上限是总额的十六分之一。

所以看到 `Argument list too long`，先量最长的那一个参数，而不是先看 `getconf ARG_MAX`。前者几乎总是答案。
