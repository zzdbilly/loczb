---
title: "Python 的读不是读：fork 之后只遍历一遍，88MB 进程多出 37MB 私有页"
description: "父进程 200k 个 dict 约 88MB RSS，fork 出的子进程只跑了一遍 s += d['b']，Private_Dirty 从 0 涨到 37MB，Rss 一直是 83MB。四个流行说法逐个用实测核对：页表共享、遍历只读、GC 作祟、RSS 够用。"
date: 2026-12-17 16:38:00
category: 系统编程
tags: ["Python", "fork", "Linux", "内存"]
read_time: 13
slug: python-fork-cow-private-dirty
---

## 先把六个数字摆上桌

读这篇文章需要两个前置：知道 `fork()` 之后父子进程各自有一份页表、物理页仍然共享；知道 `Rss` 是「驻留页数」。剩下的不需要预备知识，六行数字是本机一次跑出来的。

本机环境：Linux `7.0.0-1020-oracle`、2 vCPU、11G 内存，Python 3.14.9，`gc.get_threshold()` 打印出来是 `(2000, 10, 10)`。探针只做一件事：父进程先造 200,000 个 dict，形状是 `{'a': f"v{i}", 'b': i, 'c': (i, i+1)}`，`parent Rss` 是 88MB；然后 `os.fork()`，子进程按不同 mode 执行一种操作，操作完立刻读自己的 `/proc/self/smaps_rollup`，打印 `Private_Dirty`、`Pss`、`Rss` 三个数，然后 `os._exit(0)`。

读数的函数很短，六个 mode 用的是同一份：

```python
import os, sys, gc

def smaps():
    d = {}
    for line in open('/proc/self/smaps_rollup'):
        p = line.split()
        if len(p) >= 2 and p[0].endswith(':'):
            d[p[0][:-1]] = int(p[1])   # 单位是 kB
    return d
```

创建对象和分叉的骨架也只有这么多：

```python
N = 200_000
objs = [{'a': f"v{i}", 'b': i, 'c': (i, i+1)} for i in range(N)]
print('parent Rss', smaps()['Rss'] // 1024, 'MB')   # 88 MB
if mode.startswith('freeze'):
    gc.freeze()                                     # 只有 freeze_collect 走这里
pid = os.fork()
if pid == 0:
    # 子进程按 mode 做事，然后读 smaps() 并 os._exit(0)
    ...
os.waitpid(pid, 0)
```

六种 mode 的实测值：

| mode | 子进程做的事 | Private_Dirty | Pss | Rss |
|:-----|:-------------|----------:|----:|----:|
| `exit` | 什么也不做，直接读 smaps | 0MB | 40MB | 83MB |
| `iter` | `for d in objs: s += d['b']` | 37MB | 58MB | 83MB |
| `collect` | `gc.collect()` | 27MB | 53MB | 83MB |
| `freeze_collect` | fork 前 `gc.freeze()`，子进程 `gc.collect()` | 0MB | 40MB | 83MB |
| `alloc` | 建 200k 个 `{'x': i, 'y': str(i)}` 再 `del` | 29MB | 55MB | 85MB |
| `alloc_small` | 建 20k 个 `[i, str(i)]` 再 `del` | 2MB | 42MB | 85MB |

### 三个量各量的是什么

`Rss` 是进程地址空间里当前驻留在物理内存中的页数，共享页、私有页都算，一页算一次。父子进程都映射着同一块物理页时，这一页在父子的 `Rss` 里各算一次，但机器上只有一份。

`Private_Dirty` 是已经驻留、内容被改过、而且只属于当前进程的页。fork 刚结束时它接近 0，因为所有页都还挂着共享；某一页一旦被任一方写入，内核复制一份出来，这一页就开始记进写入方的 `Private_Dirty`。

`Pss` 是把共享页按共享它的进程数分摊之后的占用：私有页全算，两个进程共享的页各算一半。它和 `Private_Dirty` 一起看，能同时回答「我独占了多少」和「我实际摊了多少」。

## 说法一：fork 只复制页表，不写就共享

### 空子进程确实一页没多

`exit` 那一行给出的就是 fork 本身的账单：子进程什么都没做，`Private_Dirty` 是 0MB，`Pss` 是 40MB，`Rss` 是 83MB。它没有从父进程那里复制任何数据页，页表项指向同一批物理页，并且被标成了只读；谁想写，谁触发缺页异常，由内核复制。父进程 88MB、子进程 83MB，两份虚拟地址空间叠在同一份物理内存上，这个机制成立。

### Pss 40 说明八十兆还在共享

子进程的 `Pss` 是 40MB，它和父进程一比一共享这些页，所以共享部分折算回去大约是 `40 × 2 = 80MB`。这 80MB 加上子进程自己的少量私有页，落在 83MB 的 `Rss` 里。从数字上看，fork 刚结束时共享得相当彻底，这符合「只复制页表」的描述。

### 这句话的问题在「不写」由谁保证

「不写就共享」作为内核行为没有错；它作为一份可以依赖的承诺，前提是没人写。Python 子进程只要开始执行字节码，写就发生了：解释器要维护对象头里的引用计数，要为每帧的执行栈、临时值写内存，分配器要为新建的整数对象改堆里的空闲链表。写这些数据的人不是你的 `s += d['b']`，是 CPython 自己。

所以这句话留得住前半句，留不住后半句的暗示——「子进程读别人的数据，页就一直是共享的」。共享是一笔按页计的账，没有一劳永逸的状态：只要某个对象所在的那一页被解释器碰了一笔，这整页就要复制。

## 说法二：遍历只是读，不写内存

### 子进程只跑了一行加法

`iter` 模式的全部代码就是循环求和：

```python
s = 0
for d in objs:
    s += d['b']
```

写这篇文章的人（也是跑探针的人）预期它是「只读」的：没有赋值给 `objs` 里的任何元素，没有改 dict，没有增删键。跑完读 `smaps_rollup`，`Private_Dirty` 是 37MB，`Pss` 从 40MB 涨到 58MB，`Rss` 还是 83MB。父进程那 88MB 的共享堆里，有 37MB 的页在子进程这边变成了私有副本。

37MB 换算成页大约是 `37 × 1024 ÷ 4 = 9472` 页，接近 9500 页，占子进程 83MB 驻留页的四成多。一次遍历没有新建任何容器，也没有显式写过 `objs`，却把 83MB 驻留页里四成多的共享区复制成了私有页。

### 引用计数就写在对象头上

CPython 的每个堆对象开头都有一段头，里面第一个字段是引用计数。对象被「借用」到栈上、被放进临时变量、被返回给调用方，解释器都要改这个字段：拿到引用加一，用完减一。

```c
/* 概念示意：引用计数是对象自身内存里的一个字段，不是一张侧表 */
typedef struct {
    Py_ssize_t ob_refcnt;   /* 读写它，就是写对象所在的那一页 */
    PyTypeObject *ob_type;
    /* ... 对象数据 ... */
} PyObject;
```

`for d in objs` 这一行里，列表迭代器每取一个元素，都会返回一个新的引用，`d` 指向的 dict 的 `ob_refcnt` 先加一，下一轮再减一。`d['b']` 返回的是 dict 里那个整数对象的新引用，同样加一、减一；`s += ...` 还要新建一个整数、丢掉旧的 `s`。这些加减都落在对象自己所在的内存页上，而 dict 对象、它内部的整数对象，和父进程共享的是同一批页。

每写一次引用计数，触发一次写时复制：内核把整个 4096 字节的页复制给子进程。改的是 8 字节的字段，复制的是 4KB 的页；一页上只要有一个对象被读到，整页就变成私有页。200,000 个 dict 加上它们各自的值，按对象堆的分布散在上千个页里，加起来就是 37MB。`'a'` 的字符串和 `'c'` 的元组没有被这次遍历碰到，那些页仍然共享——这也解释了为什么不是全部 88MB 都变成私有页。

概念上可以把这一行拆成四个动作，其中三个会写对象所在的页：

```text
for d in objs:      # 迭代器返回 d 的新引用：dict 的 ob_refcnt +1，读完 -1
    s += d['b']     # 取出 d['b']：整数的 ob_refcnt +1，算完 -1
                    # s + d['b']：新建一个整数对象，旧 s 的 ob_refcnt -1
```

### 页粒度：改八字节，复制四千零九十六

写时复制是按页判断的，不是按字段。子进程第一次读某个 dict 的 `ob_refcnt`，内核发现这页是只读共享页，就分配一页新的、拷过去、把子进程页表改指向新页；同一页上后面几千次引用计数增减都落在这份私有副本里，不再重复复制。这解释了 37MB 为什么是个按页累积出来的数，而不是「遍历了多少个对象 × 8 字节」。

它也解释了为什么 `alloc_small` 只有 2MB：20,000 个小列表的元数据挤在少数几个分配器 arena 里，只碰到 2MB 的页。页数由「被写到的对象散布在多少页上」决定，对象数量只是其中一项。

### 新建对象也会写页，Rss 却只多两兆

`alloc` 和 `alloc_small` 两行不是关于遍历的，它们给了一个参照：子进程显式分配新对象，同样在于进程地址空间里写内存。`alloc` 建了 200,000 个 dict、每个带一条字符串，随后 `del junk`；留下的 `Private_Dirty` 是 29MB，`Pss` 是 55MB。子进程的分配器优先在已有的堆区里划空间，对象头、字典槽位、分配器元数据写进那些原本还共享着的页，于是共享页一页页变成私有页。

看 `Rss`：`alloc` 是 85MB，只比 `exit` 的 83MB 多 2MB，而 `Private_Dirty` 写着 29MB。29MB 私有页和 83MB 基线并不冲突：原本共享的那些页被写成了私有页，页还是那些页，驻留计数没变，变的是归属。`alloc_small` 更小，只碰了 2MB 私有页，`Rss` 也停在 85MB。这一组数字放到第四节还会再遇到。

## 说法三：是 GC 搞的鬼

### 一次 gc.collect() 自己就添了 27MB

如果遍历那 37MB 是垃圾回收引起的，那么显式调用一次 `gc.collect()` 会把这件事做得更彻底，同时也会先把垃圾收走。实测 `collect` 行：`Private_Dirty` 27MB，`Pss` 53MB，`Rss` 83MB。

`collect` 子进程什么都没遍历，只调用了 `gc.collect()`。结果它没有把子进程的私有页降下来，自己就制造了 27MB。原因是 GC 要遍历所有被追踪的容器对象：读它们的类型、标记、引用计数，往对象的 GC 头里写临时标记，还要在栈和临时列表里记下要回收集合。200,000 个 dict 和它们包含的元组都是被追踪对象，GC 走到哪里，哪里的页就被写一遍。

```python
elif m == 'collect':
    gc.collect()
```

27MB 和遍历的 37MB 是同一个量级。只看这两行会得出「GC 是祸首」的结论；这种结论的问题在于，它把一个本来就存在的写源，误认成了唯一的写源。

### 关 gc 不关引用计数

`gc.disable()` 关掉的是自动触发的循环垃圾回收，也就是「分配次数到阈值后自动跑一次 `collect`」。它管不到 `ob_refcnt`：引用计数在解释器执行每条涉及对象引用的指令时更新，这部分代码不在 `gc` 模块里，也没有一个开关能把它关掉。

这次探针没有单独跑 `gc.disable()` 的模式，所以本节的结论不靠一个新数字：看 `iter` 行本身，子进程没有调用 `gc.collect()`，它只做了循环求和，`Private_Dirty` 已经是 37MB。就算自动 GC 是打开状态，`iter` 这一行也没有给出「GC 触发造成 37MB」的证据；循环里 `s += d['b']` 每次新建的是不可被 GC 追踪的整数，正常也不会触发对容器对象的收集。

### gc.freeze() 把 collect 压回 0 说明了什么

`freeze_collect` 模式在 fork 之前先调用一次 `gc.freeze()`，再让子进程 `gc.collect()`。结果是 `Private_Dirty` 0MB、`Pss` 40MB、`Rss` 83MB，与空子进程完全一样。

`gc.freeze()` 做的事情是把当前所有被 GC 追踪的对象移进永久代，让它们从此不再被 `gc.collect()` 遍历；它既不释放内存，也不改变引用计数的规则。于是 `collect` 那 27MB 的来源被定位了：27MB 几乎全是「GC 遍历这 200,000 个对象」的写页成本。对象被移出遍历范围，这笔成本就归零，但对象仍然在共享内存里，父子的那 80MB 共享依然在。

这一格不能反过来当作「freeze 之后遍历也不写页」的证据：探针没有跑 freeze 加 iter 的组合。从机制上，引用计数在对象被读到时照样要改，`gc.freeze()` 挡的是 GC 的遍历，挡不住 `for d in objs: s += d['b']` 里的每一次增减。表里没有那一格，这篇文章就不替它编一个数。

## 说法四：看 RSS 就知道涨没涨

### 六个 mode 的 Rss 几乎是一条直线

把六行的 `Rss` 列抽出来：83、83、83、83、85、85。哪一行是遍历、哪一行是显式收集、哪一行是空子进程，从 `Rss` 上完全分不出来。`iter` 比 `exit` 多出 37MB 私有页，`Rss` 一个字节没变；`alloc` 的 `Private_Dirty` 是 29MB，`Rss` 只多 2MB。

`Rss` 回答的问题是「这个进程地址空间里现在挂着多少驻留页」，它不区分这些页是共享的还是私有的。写时复制把一页从共享改成私有，页仍然驻留，仍然数一次，所以 `Rss` 不动。用 `Rss` 来监控「fork 之后子进程有没有偷偷变胖」，等于拿一把只量总长度、不量归属的尺子。

### Pss 的增量和 Private_Dirty 的一半对得上

把三列放在一起做一遍算术：共享页变私有之后，`Pss` 从「算一半」变成「全算」，增量应当接近 `Private_Dirty` 的一半。

| mode | Private_Dirty | Pss | Pss 增量 | Private_Dirty ÷ 2 |
|:-----|----------:|----:|-------:|------:|
| `exit` | 0MB | 40MB | — | 0MB |
| `iter` | 37MB | 58MB | +18MB | 18.5MB |
| `collect` | 27MB | 53MB | +13MB | 13.5MB |
| `freeze_collect` | 0MB | 40MB | 0MB | 0MB |
| `alloc` | 29MB | 55MB | +15MB | 14.5MB |
| `alloc_small` | 2MB | 42MB | +2MB | 1MB |

五行在取整误差内对得上，`alloc_small` 差 1MB，来自它顺带新建的页。这组数字彼此自洽，也说明 `Pss` 更适合回答「这个子进程真正从我这里拿走了多少内存」：`iter` 的 `Private_Dirty` 37MB 里，一半本来就在 `Pss` 40MB 里算给了子进程，另一半是从共享账上转过来的，净增 18MB。

### 该看哪两个字段

`/proc/self/status` 里的 `VmRSS` 和 `smaps_rollup` 的 `Rss` 是一套口径，都只回答总量。要看写时复制有没有发生，读 `smaps_rollup`：

```bash
grep -E '^(Rss|Pss|Private_Dirty|Shared_Dirty):' /proc/<pid>/smaps_rollup
```

`Private_Dirty` 用来看「有多少驻留页已经成了这个进程独占的副本」，`Pss` 用来看「按共享比例分摊后，这个进程实际占多少」。要判断 fork 之后的第一遍遍历有没有踩脏共享页，在子进程里遍历前后各读一次 `Private_Dirty`，做差；两个快照之间没有别的动作，差值就归因到这段代码。

## 四句话里哪句能留

| 说法 | 判定 | 依据 |
|:-----|:-----|:-----|
| fork 只复制页表，不写就共享 | 前半句成立，后半句要靠「没人写」保证 | `exit` 行 `Private_Dirty` 0MB、`Pss` 40MB；`iter` 行 37MB |
| 遍历只是读，不写内存 | 不成立 | `iter` 行只跑 `s += d['b']`，`Private_Dirty` 37MB |
| 是 GC 搞的鬼 | 只解释了 `collect` 那一格，解释不了 `iter` | `collect` 27MB；fork 前 `gc.freeze()` 后 `collect` 0MB；`iter` 行未调用收集仍 37MB |
| 看 RSS 就知道涨没涨 | 不成立 | 六个 mode 的 `Rss` 只有 83/85 两种，`Private_Dirty` 从 0 到 37MB |

一句话收束：fork 之后没有「只读的遍历」。只要子进程碰了共享堆里的对象，引用计数就把这次「读」变成一次写，页粒度让这次写复制出一整页；GC 的遍历会再加一笔，但它不是第一笔。测量时要看的是 `Private_Dirty` 和 `Pss`，`Rss` 在页从共享改成私有时不动。

这个「账记在谁头上」的误判，本站另有三篇各写了一面：[Binder 事务共享 1MB 预算](/blog/posts/binder-buffer-is-a-shared-budget.html) 讲同一进程内所有在途事务共用一块固定缓冲，写满时错误落在最后一个请求上；[连接池的长度](/blog/posts/pool-size-is-a-queue-length.html) 讲排队区的长度被当成并发旋钮；[suspend 不切线程](/blog/posts/suspend-does-not-switch-threads.html) 讲后台任务换队列在等。这篇不重复它们的调度与配额，落点只在写时复制的页分裂和量法。

## 在代码里怎么避

### fork 前先把 GC 的账冻结

如果是预加载数据的 fork server，父进程把该建的长期对象建完之后、`fork()` 之前调用 `gc.freeze()`，能省掉子进程第一次 `gc.collect()` 时对这批对象的遍历写页。这一条在本机有实测支撑：`freeze_collect` 的 `Private_Dirty` 是 0MB，`collect` 是 27MB。它只覆盖 GC 遍历那一笔，别把它当成「子进程读数据就免费」的保证。

### 别把大堆当成只读遗产留给子进程

fork 省的是创建时间，不是内存：共享堆一直在，但任何一次读触发的引用计数写都可能把页复制出来。长期存活的 fork worker 如果反复遍历同一批大对象，第一次遍历就会把涉及的页私有掉；这部分成本按页一次性发生，同一页之后的写落在私有副本里，不再复制。如果子进程只是短命地读一遍就退出，37MB 的私有页会随它退出释放；父进程不受影响，但机器上的峰值内存确实多了这 37MB。

### 数据在 fork 之后再加载

预加载大堆再 fork，适合子进程完全不动堆、只处理新分配内存的场景。子进程要读这份堆，最稳妥的顺序是先把父子共同要用的部分减到最小，把读取放在各自进程内加载；这会多花加载时间和内存，换掉的是不可控的写时复制。哪边划算要拿 `Pss` 和 `Private_Dirty` 实际量，不能看 `Rss` 拍脑袋。

## 复现它、核对它

### 一条命令跑六个模式

探针接受一个 mode 参数，逐个跑就是：

```bash
for m in exit iter collect freeze_collect alloc alloc_small; do
  python3 cow3.py "$m"
done
```

本机今天重跑一遍，六行子进程读数与之前的结果文件逐行一致，父进程打印的基线是 `py 3.14.9 threshold (2000, 10, 10) parent Rss 88 MB`：

```text
child[exit              ]: Private_Dirty=  0MB Pss= 40MB Rss= 83MB
child[iter              ]: Private_Dirty= 37MB Pss= 58MB Rss= 83MB
child[collect           ]: Private_Dirty= 27MB Pss= 53MB Rss= 83MB
child[freeze_collect    ]: Private_Dirty=  0MB Pss= 40MB Rss= 83MB
child[alloc             ]: Private_Dirty= 29MB Pss= 55MB Rss= 85MB
child[alloc_small       ]: Private_Dirty=  2MB Pss= 42MB Rss= 85MB
```

### 数字对不上时先查这几处

一是页大小，本机是 4096 字节，页越大，同一批引用计数写复制出来的私有页越多；二是 Python 版本和构建方式，3.14.9 的 `gc` 阈值打印为 `(2000, 10, 10)`，对象布局、永久代行为和引用计数实现都可能随版本变化；三是对象形状，这里的 dict 带两个整数/字符串和一个元组，字段越多、对象在堆上铺得越开，被一页带到的对象越少、私有页面积可能越大。精确到 MB 的数只对应这套环境，`Private_Dirty > 0` 这个方向在各版本上都成立。

### 表里没跑的两格

`gc.disable()` 后遍历、以及 `gc.freeze()` 后遍历，这两格这次没有单独跑，文章的结论没有引用它们的数字。前者的机制由 `iter` 行和引用计数位置给出，后者的边界由 `freeze_collect` 行给出；如果要在自己的服务上定阈值，把这两格补进探针里跑一遍，再决定 fork server 前要不要 `gc.freeze()`。
