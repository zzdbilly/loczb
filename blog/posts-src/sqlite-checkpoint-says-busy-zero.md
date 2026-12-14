---
title: "WAL 把磁盘撑满时，checkpoint 一直在报 busy=0"
description: "PRAGMA wal_checkpoint(PASSIVE) 返回 busy=0，却一帧都没搬回主库。读者不挡写，只挡写回：三个数里真正该看的是第三个。"
date: 2026-12-14 16:07:30
category: 数据库
tags: ["SQLite", "WAL", "数据库", "并发"]
read_time: 12
slug: sqlite-checkpoint-says-busy-zero
---

## 先认一遍这三个数

读这篇需要两件东西：知道 `BEGIN` / `COMMIT` 划出的读事务意味着什么，知道 WAL 模式下库文件旁边会多出 `-wal` 与 `-shm` 两个文件。不用读 VFS 源码，也不用装什么扩展。下面所有数字来自本机一段四十来行的 Python 脚本，Python 3.14.9 自带的 sqlite 库是 3.53.1，同一台机器上的 `sqlite3` 命令行是 3.45.1；你照抄会拿到同一量级的输出，字节数可能因页内行布局略有出入。

`PRAGMA wal_checkpoint` 返回三个整数。官方文档对它们的定义是：第一个「通常是 0」，只有在 RESTART / FULL / TRUNCATE 被挡住、没能完成时才为 1；第二个是 WAL 里有多少个改过的页，也就是帧数；第三个是这次调用结束时真正搬回主库的页数。

「通常是 0」这五个字是整件事的入口。它等于承认：第一个数为 0 的时候，你没法区分「全都搬完了」和「一帧都没搬」。

WAL 是什么、busy_timeout 怎么设、索引怎么建，[《SQLite 进阶：WAL 模式与性能优化》](/blog/posts/sqlite-wal-performance.html) 里都写过。这篇不重复那些，只跟着一次写事务产生的那批帧走一圈：写入、落到 WAL、试着搬回去、被谁挡住、读者关掉后归零。每一站只回答两件事——帧此刻在哪，谁掌握它。

### 一帧在 WAL 里占多少字节

页大小 4096 时，WAL 里一帧 = 24 字节帧头 + 4096 字节页正文 = 4120 字节，文件开头另有 32 字节的 WAL 头。所以一帧的代价是 4120 字节，不是 4096。

```python
wal = 2191872
print((wal - 32) // 4120)   # 532
```

这个反算是后面所有判读的基础：返回值的第二个、第三个数字单位是帧，`ls -l` 给你的单位是字节，两者差 4120 倍。

## 第一站：提交返回，帧停在 -wal 尾部

开一个 WAL 库，插一万行、每行 200 字节的 blob，然后看两个文件的字节数。

```python
import sqlite3, os
p = 'w.db'
def sz(x): return os.path.getsize(x) if os.path.exists(x) else 0

c = sqlite3.connect(p, isolation_level=None)   # 自己管事务，不隐式 BEGIN
c.execute('PRAGMA journal_mode=WAL')
c.execute('CREATE TABLE t(id INTEGER PRIMARY KEY, v BLOB)')
c.execute('BEGIN')
c.executemany('INSERT INTO t(v) VALUES(?)', [(b'x'*200,) for _ in range(10000)])
c.execute('COMMIT')
print(sz(p), sz(p+'-wal'))
```

我这一轮拿到的是 `4096 2195992`。主库 4096 字节，整整一页，里面只有表结构。一万行数据一个字节都没进主库。

### 主库可以停在 4096 字节

这是 WAL 的正常形态，不是异常。提交返回时，改动已经以帧的形式追加到 `-wal` 尾部并且落盘，主库不需要知道这批行存在。读路径会先查 WAL 索引（`-shm` 里的哈希表）看某一页有没有更新版本，有就从 WAL 读，没有才去主库读。所以「主库很小」本身不说明任何问题。

### 533 帧是怎么数出来的

`2195992 - 32 = 2195960`，`2195960 / 4120 = 533`。一万行 200 字节的 blob 有效载荷是 2,000,000 字节，摊进 WAL 变成 533 帧、2,195,992 字节，多出来的是页内槽位、行头与帧头。谁掌握这批帧：写连接。提交完成即意味着它不再需要为这批帧负责——写者已经把球踢给了下一个 checkpoint。

## 第二站：第一次 TRUNCATE 把 533 帧搬回主库

接着让写连接要一次最强的 checkpoint：

```python
print('checkpoint', c.execute('PRAGMA wal_checkpoint(TRUNCATE)').fetchone())
print(sz(p), sz(p+'-wal'))
```

输出 `checkpoint (0, 0, 0)`，然后 `2174976 0`。

### 搬完的现场

主库从 4096 变成 2,174,976 字节，`2174976 / 4096 = 531` 页；`-wal` 归零。这一轮里 533 帧被逐页写进主库，WAL 文件被截成 0 字节。三个数全 0，因为 WAL 已经不存在了，第二、三个数在 WAL 被清空后就归 0。

这里藏着后面所有混乱的源头：(0, 0, 0) 既可以表示「全部搬完并把 WAL 截断」，也可以表示「什么都没搬」——只要 WAL 里本来就没有帧。返回值本身不带这个信息，得配着 `-wal` 的字节数一起看。

## 第三站：一个 BEGIN 把帧钉在原地

现在加一个读者，只读，只做一件在业务代码里到处都是的事：开一个事务，读完，然后迟迟不提交。

```python
r = sqlite3.connect(p, isolation_level=None)
r.execute('BEGIN')
print(r.execute('SELECT count(*) FROM t').fetchone())   # (10000,)
print(r.execute('SELECT count(*) FROM t').fetchone())    # (10000,)
```

### 读标记停在 mxFrame

读者第一次真正读表时，从 `-shm` 里取一份当前 WAL 索引的快照，记下一个值（WAL 索引里的 `mxFrame`），含义是「我看到的 WAL 到此为止」。此后它能读到的页版本，全部由这个位置决定。只要读事务不结束，这个位置不动。

### 同一个文件，两个行数

这条读事务挂着的时候，让写连接再插一万行（第二批），然后另开一个连接读一次行数：

```python
c.execute('BEGIN'); c.executemany('INSERT INTO t(v) VALUES(?)', [(b'y'*200,) for _ in range(10000)]); c.execute('COMMIT')
print('pinned', r.execute('SELECT count(*) FROM t').fetchone())          # (10000,)
print('fresh ', sqlite3.connect(p).execute('SELECT count(*) FROM t').fetchone())  # (20000,)
```

`(10000,)` 和 `(20000,)` 出现在同一个文件、同一秒。读者没被阻塞，也没报错，它只是待在自己那份快照里。WAL 的隔离性在这里体现得非常干净：读者与写者互不等待。

## 第四站：第二批帧落进来，PASSIVE 报 0

第二批落盘之后，两个文件是 `2174976 2191872`：主库跟上一站一模一样，`-wal` 又长到 532 帧（`(2191872-32)/4120 = 532`）。

```python
print(sz(p), sz(p+'-wal'))
print('PASSIVE', c.execute('PRAGMA wal_checkpoint(PASSIVE)').fetchone())
print('RESTART', c.execute('PRAGMA wal_checkpoint(RESTART)').fetchone())
```

我拿到的是 `PASSIVE (0, 532, 0)` 和 `RESTART (1, 532, 0)`。

### 三个数同时为真

第一句：WAL 里有 532 帧待搬。第二句：这次调用搬了 0 帧。第三句：它没被挡住。

三句都是真的。PASSIVE 确实拿到了 checkpoint 锁、确实执行了、确实搬不动——挡它的不是锁，是一个不持锁的东西。

### 可搬区间是空的

checkpoint 只能把帧搬到「最老读者的读标记」之前。原因在帧的语义上：WAL 里每一帧是某个页的完整副本，同一个页在一段 WAL 里会出现多个历史版本，主库只能保留一份。要把第 N 帧写回主库，就必须保证没有任何读者还需要第 N 帧之前那个版本的同一页；否则那个读者下一次读这一页，会去主库拿到一份比它的快照更新的内容。

读者的读标记停在第一批 533 帧被搬走之后、这 532 帧之前。可搬区间的上界就是那个标记，下界已经搬完，区间长度 0。所以 0 帧，且不阻塞。

## 第五站：busy 位实际在报什么

PASSIVE 的定义是「能搬多少搬多少，不等待，不要求任何人让路」。目标定得这么低，就没有失败的余地：只要它能拿到 checkpoint 锁并跑完一轮，它就算成功。所以它的第一个数几乎总是 0，而那一位恰恰是很多监控脚本唯一在看的东西。

### PASSIVE 的目标定得太低

对照 RESTART：它要求在搬完之后把 WAL 重置回文件开头，供后续写入复用空间。这个目标会和还挂在 WAL 上的读者正面冲突，于是同一时刻它回 `(1, 532, 0)`——busy=1，一帧没搬。同一个读者、同一个数据库，换个模式，第一位数就变了。变的不是状态，是它给自己定的目标。

### 三秒的等待换来一个 1

`busy_timeout` 也改变不了结论，只改变你等多久才知道结论：

```python
c.execute('PRAGMA busy_timeout=3000')
import time; t0 = time.time()
print(c.execute('PRAGMA wal_checkpoint(RESTART)').fetchone(), '%.2fs' % (time.time()-t0))
```

实测输出 `(1, 1599, 0)` 与 `3.00s`——这一轮脚本在读者挂着时插了三批，WAL 里 1599 帧。RESTART 老老实实等满了三秒，然后回 busy=1。把 `busy_timeout` 调到 30 秒，就是等 30 秒再回 1。

### 写者持锁时的两个回答

反过来做一个对照：让一个连接开着未提交的写事务（持有写锁），再让第三个连接去 checkpoint。

```python
w = sqlite3.connect(p, isolation_level=None, timeout=0)
w.execute('BEGIN IMMEDIATE'); w.execute("INSERT INTO t(v) VALUES(randomblob(200))")
m = sqlite3.connect(p, isolation_level=None, timeout=0)
print('PASSIVE', m.execute('PRAGMA wal_checkpoint(PASSIVE)').fetchone())   # (0, 533, 533)
print('RESTART', m.execute('PRAGMA wal_checkpoint(RESTART)').fetchone())   # (1, 533, 533)
```

PASSIVE 回了 `(0, 533, 533)`：搬了全部 533 帧，busy 还是 0。同一时刻 RESTART 回 `(1, 533, 533)`：busy=1，而它明明搬完了 533 帧，只是没能把 WAL 重置回开头。

把两组结果摆在一起，busy 位的含义就清楚了：它报的是「你要求的那个目标有没有达成」，不报「搬了多少」。PASSIVE 的目标只是「尽力而为」，所以它没有失败的条件；RESTART 的目标是「清空并重置」，所以它经常达不成。任何拿 busy=0 当平安信号的判断，都是在读一个恒真的位。

## 第六站：代价记在谁账上

帧被钉住不会让谁立刻报错，所以成本是摊开的、安静的。

### 钉住快照的读者自己

那个读者看到的世界停在 10000 行，而库里已经有 20000 行。如果它顺手在这个事务里写一笔：

```python
try:
    r.execute('UPDATE t SET v=? WHERE id=1', (b'z',))
except sqlite3.OperationalError as e:
    print(type(e).__name__, e, getattr(e, 'sqlite_errorname', None))
```

输出是 `OperationalError database is locked SQLITE_BUSY_SNAPSHOT`。注意异常的类型名：报的是「database is locked」，真正的原因是 `SQLITE_BUSY_SNAPSHOT`——读事务要升级成写事务，必须基于最新的 WAL 状态，而它的快照已经过期，写下去会基于一个不存在的过去。所以「只读连接不参与并发」这个印象是错的：它不抢写锁，但它占着 WAL 的一段历史，而且自己也可能被写路径拒绝。

### 自动 checkpoint 的静默空转

`PRAGMA wal_autocheckpoint` 默认是 1000 帧，文档写明「所有自动 checkpoint 都是 PASSIVE」。读者钉着的时候，WAL 每超过 1000 帧就触发一次自动 checkpoint，每次都在可搬区间为 0 的情况下跑完，然后什么都不说——没有返回值可看，没有日志可查。你只能从 `-wal` 文件一直在长这一件事上推断它在空转。

### 只看 busy 位的监控

监控脚本里那句 `PRAGMA wal_checkpoint(PASSIVE)`，在没有写者争锁的情况下回回都是 0。它测到的是「我能不能拿到 checkpoint 锁」，不是「有没有东西被搬回去」。这两个问题的答案在磁盘快满的时候正好相反。

## 第七站：二十秒里 WAL 长到 637 MB

把「钉住读者」和「持续写」放在一起，看磁盘上多出来的是什么。测试条件是读者挂在事务里不提交，写连接每轮插 2000 行、每行 200 字节，跑 20 秒。

```python
import time
t0 = time.time(); n = 0
while time.time() - t0 < 20:
    c.execute('BEGIN')
    c.executemany('INSERT INTO t(v) VALUES(?)', [(b'z'*200,) for _ in range(2000)])
    c.execute('COMMIT'); n += 2000
    c.execute('PRAGMA wal_checkpoint(PASSIVE)')
print('rows', n, 'wal', sz(p+'-wal'), 'db', sz(p))
print('PASSIVE', c.execute('PRAGMA wal_checkpoint(PASSIVE)').fetchone())
```

实测：20.02 秒写入 2,904,000 行，`-wal` 变成 668,198,112 字节，主库还是 2,174,976 字节，最后一次 PASSIVE 回 `(0, 162184, 0)`。

### 主库数字一动不动

`668198112 = 32 + 162184 × 4120`，帧数对得上。主库在这一整段时间里一个字节没写——不是慢，是根本没轮到它。

### 每行摊到 230 字节

这六百多 MB 的写入量里没有一行是「新数据」，WAL 里装的是同一批页的多个历史版本：每轮插入都会重写索引页和若干数据页，落成一帧一帧的副本，读者不放手，这些副本就一帧都不能丢。

按实测数字算：668,198,112 字节 / 20.02 秒 ≈ 31.8 MiB/s 的纯增长；每行摊到 230 字节左右（668198112 / 2904000）。这个速率不是 SQLite 的写吞吐上限，是这台机器上 fdatasync 与页写入的速度，换台机器会变，但形态不变：只要读者不放手，增长就不停。

## 第八站：读者关闭，队列一次清空

让读者提交并关闭，然后要一次 TRUNCATE：

```python
r.execute('COMMIT'); r.close()
t0 = time.time()
print(c.execute('PRAGMA wal_checkpoint(TRUNCATE)').fetchone(), '%.3fs' % (time.time()-t0))
print(sz(p), sz(p+'-wal'))
```

实测 `(0, 0, 0) 13.923s`，然后 `636321792 0`。

### 13.9 秒的写回

主库从 2,174,976 变成 636,321,792 字节，`636321792 / 4096 = 155352` 页；搬回 634,146,816 字节，约 605 MiB，13.9 秒，折合 43.6 MiB/s。前七站攒下来的所有帧，在这一次调用里全部落地。

代价没有消失，只是延迟了。它从「每轮几毫秒的 checkpoint」变成「一次 13.9 秒的写回」，而且发生在一个随机的、没人在看的时刻。如果这次 TRUNCATE 是由某个请求路径触发的，那个请求就在原地卡了近十四秒；如果是被进程退出时的清理触发的，退出就会超时。

### (0,0,0) 的两种意思

注意这次成功也是 `(0, 0, 0)`——和第一站之后那次成功一样，和「什么都没搬」也长得一样。所以单看返回值无法判断这一轮到底做了多少事，必须同时看 `-wal` 的字节数，或者在调用前先读一次 `(busy, log, checkpointed)`：`log` 是这次搬运规模的上界。

## 三个条件凑齐才吃磁盘

以上是一条完整的链路，但它需要三个条件同时成立，缺一个就不会把磁盘吃掉。

### 长事务

「长」指的是读事务跨越了多次提交。一个自动提交模式下读完的查询不钉快照——语句结束，读事务就结束了：

```python
r1 = sqlite3.connect(p, isolation_level=None)
rows = r1.execute('SELECT * FROM t').fetchall()      # 读完
print('PASSIVE', c.execute('PRAGMA wal_checkpoint(PASSIVE)').fetchone())   # (0, 532, 532)
```

同样在自动提交模式下，一个没读完的游标就钉住了：

```python
r2 = sqlite3.connect(p, isolation_level=None)
cur = r2.execute('SELECT * FROM t'); one = cur.fetchone()   # 只取一行，剩下的没读完
print('PASSIVE', c.execute('PRAGMA wal_checkpoint(PASSIVE)').fetchone())   # (0, 533, 0)
cur.close()
print('PASSIVE', c.execute('PRAGMA wal_checkpoint(PASSIVE)').fetchone())   # (0, 533, 533)
```

两次调用都是 busy=0、log 都是五百多，只有第三个数字从 0 变成 533。这就是「有没有人钉着快照」在现场唯一可靠的读数。业务代码里最容易出现的形态不是显式的 `BEGIN`，而是「边遍历游标边写同一张表」，或者在 ORM 里拿到一个迭代器之后去做别的写入。

### 高频写

写得多，WAL 才长得快。低频写配上长事务，`-wal` 也只是慢慢涨，磁盘水位有足够时间被别的机制发现。第七站的 31.8 MiB/s 来自每轮 2000 行、几乎不留间隔的写入；把间隔拉到每十秒一批，同样的读者挂一天，WAL 也就几百 MB。

### 磁盘水位

WAL 的增长没有上限，唯一的边界是文件系统还剩多少空间。当写入因为磁盘满而失败时，SQLite 返回 `SQLITE_FULL`（`database or disk is full`），而此时的处境比平时更难收拾：WAL 里的帧还在，读者还钉着，主库还没更新，你想搬回去需要空间，而空间正是没有的东西。这一段是机制推断，我没有在真机上跑到磁盘写满——跑那个测试要一块能随时丢弃的盘。

### 三个条件是乘法

长事务单独存在，只浪费一点快照内存；高频写单独存在，checkpoint 追得上，`-wal` 稳定在一个小尺寸；磁盘水位单独存在，清一清就好。三者相乘才是事故：读者把可搬区间按成 0，写入让 WAL 一直变大，磁盘变满后连搬回去的空间都没有。

判断顺序也应该按乘法来：先看 `-wal` 的字节数，再看 `PRAGMA wal_checkpoint(PASSIVE)` 的第三个数是不是长期为 0，最后才去看是谁的读事务还开着。

## 怎么自己复现这套判断

### 完整脚本

把前面的片段按顺序拼起来，就是这个实验的全部。脚本放在一个空目录里跑，`w.db*` 跑完删掉即可。前面每一节的输出都能在这份脚本里找到对应行。

```python
import sqlite3, os, time
p = 'w.db'
def sz(x): return os.path.getsize(x) if os.path.exists(x) else 0

c = sqlite3.connect(p, isolation_level=None)
c.execute('PRAGMA journal_mode=WAL')
c.execute('CREATE TABLE t(id INTEGER PRIMARY KEY, v BLOB)')
print('page_size', c.execute('PRAGMA page_size').fetchone(),
      'autocheckpoint', c.execute('PRAGMA wal_autocheckpoint').fetchone())

c.execute('BEGIN'); c.executemany('INSERT INTO t(v) VALUES(?)', [(b'x'*200,) for _ in range(10000)]); c.execute('COMMIT')
print('第一批  db/wal', sz(p), sz(p+'-wal'))
print('TRUNCATE', c.execute('PRAGMA wal_checkpoint(TRUNCATE)').fetchone(), sz(p), sz(p+'-wal'))

r = sqlite3.connect(p, isolation_level=None)
r.execute('BEGIN'); print('读者首读', r.execute('SELECT count(*) FROM t').fetchone())

for i in range(1, 5):
    c.execute('BEGIN'); c.executemany('INSERT INTO t(v) VALUES(?)', [(b'y'*200,) for _ in range(10000)]); c.execute('COMMIT')
    print('第%d批' % i, 'db', sz(p), 'wal', sz(p+'-wal'),
          'PASSIVE', c.execute('PRAGMA wal_checkpoint(PASSIVE)').fetchone())

print('读者仍在快照里', r.execute('SELECT count(*) FROM t').fetchone())
print('新连接看到    ', sqlite3.connect(p).execute('SELECT count(*) FROM t').fetchone())

try:
    r.execute('UPDATE t SET v=? WHERE id=1', (b'z',))
except sqlite3.OperationalError as e:
    print('读者自写', type(e).__name__, e, getattr(e, 'sqlite_errorname', None))

r.execute('COMMIT'); r.close()
t0 = time.time()
print('TRUNCATE 收尾', c.execute('PRAGMA wal_checkpoint(TRUNCATE)').fetchone(),
      '%.3fs' % (time.time()-t0), 'db', sz(p), 'wal', sz(p+'-wal'))
```

我这次跑出来的关键行，供对照：`page_size (4096,) autocheckpoint (1000,)`；第一批 `4096 2195992`；读者首读 `(10000,)`；四批的 PASSIVE 依次是 `(0, 532, 0)`、`(0, 1065, 0)`、`(0, 1599, 0)`、`(0, 2132, 0)`，而 `db` 四次都是 `2174976`；读者仍在快照里 `(10000,)`，新连接看到 `(50000,)`；读者自写 `OperationalError database is locked SQLITE_BUSY_SNAPSHOT`；收尾 `(0, 0, 0) 0.064s`、`db 10813440 wal 0`。

### 按返回值的形状判读

| 返回值 | log | checkpointed | 现场含义 |
|:---|:---|:---|:---|
| (0, 532, 0) | 532 | 0 | 有 532 帧等着，一帧没搬，没有报错 |
| (0, 532, 532) | 532 | 532 | 全部搬回，但 WAL 文件还在（没重置） |
| (0, 0, 0) | 0 | 0 | 要么刚搬完全部并截断，要么 WAL 本来就是空的 |
| (1, 532, 0) | 532 | 0 | 目标是 RESTART / FULL / TRUNCATE，被挡住，什么都没动 |
| (1, 533, 533) | 533 | 533 | 搬完了，但没能重置 WAL，目标只达成一半 |

判读规则只有一条：先看第二个数和第三个数的差，那是积压；差为 0 再看 `-wal` 的字节数，那是这次回答是否可信的依据。

### 挂到监控上的那一条

监控侧不要问「busy 是不是 0」，要问「积压有多少、涨得多快」。一段可以直接塞进巡检脚本的代码：

```python
import sqlite3, os
p = '/var/lib/app/app.db'
con = sqlite3.connect(p, isolation_level=None, timeout=0)
busy, log, moved = con.execute('PRAGMA wal_checkpoint(PASSIVE)').fetchone()
wal = p + '-wal'
wal_bytes = os.path.getsize(wal) if os.path.exists(wal) else 0
print({'busy': busy, 'frames_in_wal': log, 'frames_moved': moved,
       'backlog_frames': log - moved, 'wal_bytes': wal_bytes,
       'wal_mib': round(wal_bytes / 1048576, 1)})
```

这个连接必须有写权限：checkpoint 要把页写回主库，用 `mode=ro` 打开再执行同一个 PRAGMA，本机实测直接抛 `OperationalError: disk I/O error`（`SQLITE_IOERR_WRITE`），一帧都不会搬。巡检代码如果把异常吞掉、当成「没问题」处理，这条线就是静音的。`timeout=0` 保证它不会把巡检本身拖住。把 `backlog_frames` 和 `wal_mib` 按分钟采样，看的就不是「有没有报错」，而是「队列在以什么速度变长」。

## 把第三个数接进告警

告警条件按实测数字定：健康状态下 `backlog_frames` 是 0 或者个位数，因为自动 checkpoint 追得上；一旦它连续几分钟单调增长，就说明可搬区间被压住了，此时看 `frames_in_wal` 的增速比看 `wal_mib` 的绝对值更早发现问题——第七站的 162184 帧对应 637 MiB，两个数字是同一个事实的两种刻度。

### 阈值怎么定

我在这台机器上把阈值定成两条：`backlog_frames` 连续三次采样大于 0 且递增，或者 `wal_mib` 超过库文件本身的 20%。第一条抓「有人在钉快照」，第二条抓「已经堆了很多」。第二条的参照物必须是主库大小而不是绝对字节数，因为一个 4 KB 的库旁边挂 200 MB 的 WAL 和一个 4 GB 的库旁边挂 200 MB 的 WAL，是完全不同的两件事。

真出问题时，处理动作按代价从低到高排：先找出持有读事务的连接（业务侧的 `BEGIN` 没提交、迭代器没关闭、连接池里借出去没还的只读连接），再考虑临时提高 `wal_autocheckpoint` 让自动 checkpoint 更勤——这一步没用，因为挡它的不是频率；然后是设置 `SQLITE_CHECKPOINT_TRUNCATE` 的显式调用加超时；最后才是停掉写入、等读者释放。

回到开头那个判断：`busy=0` 是一个几乎恒真的位，它说「本次调用没被挡住」，不说「WAL 已经被搬空」。真正能告诉你现场状况的，是第三个数字与第二个数字的差——那个差值就是磁盘上正在堆积的历史版本数量，也是下一次崩溃恢复要处理的工作量。
