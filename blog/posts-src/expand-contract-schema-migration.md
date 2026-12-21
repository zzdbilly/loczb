---
title: "发布能回滚代码，回滚不了跑完的迁移 —— 破坏性改表拆成两次上线：先加后删，每一步都能单独退"
description: "把一次拆列做成 expand 与 contract 两次发布：每个站点都问「此刻回滚代码会怎样、数据在什么状态」，并补齐回填、双写、切读、加约束与删列的锁和恢复路径。"
date: 2026-12-21 15:03:34
category: DevOps
tags: ["数据库迁移", "PostgreSQL", "发布", "回滚"]
read_time: 16
slug: expand-contract-schema-migration
---

## 先把两条回滚路线分开看

一次发布出问题，切回上一个构建产物通常只要几分钟。数据库不在那条线上：迁移脚本在流水线里执行、提交，然后和后续所有写入混成同一份状态。你退掉的是代码的版本，数据没有版本可退。一条 `DROP COLUMN` 提交之后，就算镜像退回到上个月的构建，那个列也不会自己回来。

这就是破坏性改表（删列、改类型、收紧约束）难做的原因：它要求数据在同一时刻满足两份互相矛盾的代码。旧代码只认识旧列，新代码只认识新列；如果只发一次，发布窗口里必然有一段时间其中一边是错的。expand-contract 模式（也叫 parallel change）把这件事拆到两个时间点上完成：

- **发布 N（expand）**：只做旧代码也能接受的 schema 改动，通常是加新列、放宽约束。
- **发布 N 与 N+1 之间**：用若干次纯代码发布和一段可重跑的回填，把数据搬到新形状上。
- **发布 N+1（contract）**：等旧代码彻底退场后，再删旧列、收紧约束。

下面用一次具体的拆列走完这条时间轴：`customers` 表的 `name` 拆成 `first_name` 和 `last_name`。每一站只回答同一个问题——**此刻把代码回滚到上一个版本，会发生什么，数据是什么状态。**

> 文中的数据库断言按三级标注：〔文档〕指能在 PostgreSQL 当前版本文档里查到原文；〔常引〕指业界常见的量级或做法，没有统一基准；〔推演〕指从机制推出来、换环境需要重新验证的结论。示例里的行数和耗时都是编的，只用来把算术对齐。

### 1.1 用一张 customers 表走完时间轴

起点是一张再普通不过的表：

```sql
-- 站点 0：改造前的形状（v1 代码只认识 name）
CREATE TABLE customers (
  id         bigint PRIMARY KEY,
  name       text NOT NULL,
  email      text NOT NULL,
  created_at timestamptz NOT NULL DEFAULT now()
);
```

目标形状是 `first_name text NOT NULL` 与 `last_name text NULL`。老代码读写 `name`，新代码读写两列，两者在中间窗口里必须能同时工作。schema 只改两次：发布 N 加两列并放宽 `name` 的 NOT NULL；发布 N+1 删掉 `name`、给 `first_name` 加 NOT NULL。中间的双写、切读、停写都是代码发布，不碰表结构。

### 1.2 每一站只回答一个问题

把整条时间轴先摊开，回滚的结果可以一眼看完（C1 是最初的代码，C2–C4 是中间的代码发布）：

| 站点 | 做了什么 | 回滚代码到上一版之后 |
|:-----|:---------|:---------------------|
| 站点 0 | 备份、量化拆分规则 | 还没发新代码，没有变化 |
| 发布 N（stage 1） | 加两个可空列，放宽 name 的 NOT NULL | 旧代码无视新列，读写照常；新列全 NULL |
| 中间 1 | 回填脚本分批跑 | 旧代码照常；新列半满，停脚本可续跑 |
| 中间 2（C2） | 双写，读仍读旧列 | 新列停在回滚时刻；旧列仍是完整真相 |
| 中间 3（C3） | 切读新列，继续双写 | 旧列仍在被更新，回滚安全 |
| 中间 4（C4） | 停写旧列 | 回滚到 C3 安全；回到 C2/C1 读到旧值或 NULL |
| 发布 N+1（stage 2） | 删旧列、收紧新列约束 | 只能留在 C4；更早的版本查询直接报错 |

这张表的重心在最后一列：**能回滚的版本集合随每次发布单调缩小**。expand 之后最宽，contract 之后只剩一格。所谓「每一步都能单独退」，退的是上一格，不是退回改造前。

### 1.3 down 迁移描述不了数据

迁移工具都会给每个迁移生成 down 脚本，看到它容易产生一种安全感：加列对应删列，删列对应加列，看起来很对称。但 down 脚本只逆操作 schema，不逆操作数据。

```sql
-- 0007 的 down：把新列删掉
ALTER TABLE customers DROP COLUMN first_name;
ALTER TABLE customers DROP COLUMN last_name;

-- 看起来像回到起点，实际上：双写上线后写进新列的所有值都没了。
-- 如果此时已经切读新列，旧列里的值还是回填前的旧值。
```

反向也一样。发布 N+1 的 down 脚本能 `ADD COLUMN name`，却变不出每一行原本的字符串——原本的多个空格、没有空格的整串名字、被规则误拆的外文名，都在删列那一刻丢掉了。所以真正要设计的是**每一站数据在哪一边、哪一边还是权威**，而不是几条可逆的 DDL。

---

## 站点 0：先把旧形状量一遍

expand-contract 的第一份工作发生在改表之前：弄清楚旧数据的形状，尤其是那些不能被规则完美转换的部分。这一步做得粗，后面回填时会变成漫天的脏数据，contract 之后则变成无法找回的原值。

### 2.1 记录基线：行数、空值与可拆分比例

先把基线数字落在一个文件里，发布 N 之后的每一站都拿它对照（示例数据为编造）：

```sql
-- 基线快照（只读，建议在只读副本上执行）
SELECT count(*)                                                       AS total_rows,
       count(*) FILTER (WHERE name IS NULL)                           AS null_names,
       count(*) FILTER (WHERE name ~ '^[^ ]+ [^ ]+$')                 AS two_token_rows,
       count(*) FILTER (WHERE name !~ '^[^ ]+ [^ ]+$')                AS needs_fallback_rows,
       count(*) FILTER (WHERE char_length(name) > 80)                 AS overlong_rows  -- 拆完可能超列宽
FROM customers;
```

示例输出：`total_rows = 1200000`，`two_token_rows = 180000`，`needs_fallback_rows = 1020000`。也就是说 85% 的行不能按「第一个空格前后各一段」来拆。这个比例本身就是一个信号：拆列规则如果只覆盖 15% 的数据，它更像是给新数据准备的，而不是给历史数据准备的。

### 2.2 备份要能按表恢复

逻辑备份足够用于单表回滚探测，前提是你真的试过恢复：

```bash
# 备份单表（custom-c 自定义格式，恢复时可以直接指定表）
pg_dump "$DATABASE_URL" -Fc -t customers -f /backup/customers-2026-12-21.dump

# 在预发库上验证可恢复，而不是只检查文件大小
createdb restore_check
pg_restore -d restore_check --no-owner --single-transaction /backup/customers-2026-12-21.dump
psql -d restore_check -c "SELECT count(*) FROM customers;"
```

备份文件在不在是一回事，能不能在合理时间内恢复是另一回事。〔常引〕逻辑恢复耗时与表大小、索引数量、磁盘 IO 强相关，没有通用数字；能给出的只有一条：发布 N+1 之前，在预发上把恢复跑一遍，把真实耗时写进变更单。

### 2.3 先在数据上承认拆分的损失

拆列是不可逆的信息压缩。中文姓名通常没有空格，`first_name` 拿整串、`last_name` 置 NULL，是一种诚实的兜底；硬拆成「姓 + 名」需要的是业务字典，不是 SQL。规则先写清楚，再用量化数据把它钉住：

```sql
-- 拆分规则：恰好两段（一个空格分隔）才拆；其余整串进 first_name
SELECT
  CASE WHEN name ~ '^[^ ]+ [^ ]+$' THEN split_part(name, ' ', 1) ELSE name END                     AS first_name,
  CASE WHEN name ~ '^[^ ]+ [^ ]+$' THEN substr(name, strpos(name, ' ') + 1) ELSE NULL END           AS last_name,
  name
FROM customers
WHERE name !~ '^[^ ]+ [^ ]+$'
LIMIT 20;
```

这条查询会在站点 0 就把「三段式外文名」「带前后空格的名字」「单字名」全暴露出来。它们都按兜底规则处理，旧列 `name` 在 contract 之前一直是原样的，所以此刻还没有丢东西；**损失发生在删掉 `name` 的那一天**。站点 0 要得出的结论是：哪些行在删掉旧列之后合不回去，业务能不能接受。如果接受不了，就把这些行导出来单独处理，而不是让 contract 发布后再发现。

---

## 发布 N：expand 只做加法

expand 阶段要守的规矩只有一条：**这次 schema 改完之后，旧代码在线上继续跑，读写都不受影响。** 「只做加法」是这个规矩的简称；放宽约束（比如 DROP NOT NULL）也算 expand，因为它对旧代码向后兼容。

### 3.1 加列迁移与锁

```sql
-- 0007_customers_add_name_parts.up.sql
BEGIN;
SET LOCAL lock_timeout = '3s';

-- 1) 两个可空新列：没有 DEFAULT，没有 NOT NULL
ALTER TABLE customers ADD COLUMN first_name text;
ALTER TABLE customers ADD COLUMN last_name  text;

-- 2) 放宽旧列约束：旧代码写 name 仍然合法，新代码以后可以暂时不写 name
ALTER TABLE customers ALTER COLUMN name DROP NOT NULL;

COMMIT;
```

三条语句放在一个事务里，锁只取一次，持有时间是一次元数据修改的时间。按 PostgreSQL 文档〔文档〕：

- `ALTER TABLE` 默认申请 `ACCESS EXCLUSIVE` 锁，除非该子形式另有说明；一条语句里写多个子命令时，取其中最强的那把锁。
- `ADD COLUMN` 不带默认值不需要重写表；带**非易失**默认值时，PostgreSQL 11 起把默认值存进表元数据，访问旧行时再返回，也不重写表。易失默认值（每行结果可能不同）仍然要重写。
- `SET NOT NULL` 只有在全表没有 NULL 时才允许；通常它会扫描全表，例外见后文的 CHECK 约束写法。

锁的持有时间短，不等于可以忽略。迁移请求会排在正在运行的长事务后面；等待中的 `ACCESS EXCLUSIVE` 还会让之后到达的普通查询跟着排队（锁队列）〔文档〕。所以这里设了 `lock_timeout`：宁可迁移失败重试，也不要挂在那里把整张表的读写一起堵住。

### 3.2 设 lock_timeout，在外面重试

```bash
#!/usr/bin/env bash
set -euo pipefail
for i in 1 2 3 4 5; do
  if psql "$DATABASE_URL" -v ON_ERROR_STOP=1 \
       -f migrations/0007_customers_add_name_parts.up.sql; then
    echo "expand migration applied on attempt $i"
    exit 0
  fi
  echo "lock_timeout or transient error, retry $i" >&2
  sleep $((i * 5))
done
echo "migration did not get the lock after 5 attempts; abort the deploy" >&2
exit 1
```

重试五次都拿不到锁，说明表上一直有长事务或者有遗漏的 `ANALYZE`／报表查询。正确的处理是回去找出那个长事务，而不是把 `lock_timeout` 删掉硬上。发布流水线里也不应该把「迁移失败」当成「跳过继续发代码」——代码和新 schema 是一起设计的，一半成功比整体失败更难处理。

### 3.3 为什么先不加 NOT NULL、不设默认值

三个常见的「顺手」都会破坏 expand 的兼容性：

- **加 NOT NULL 且不给默认值**：C1 的 `INSERT INTO customers (name, email) VALUES (...)` 不提供新列，立刻违反约束。旧代码还在写 `name`，这个发布就成了破坏性发布。
- **给新列设 `DEFAULT ''`**：PostgreSQL 11 起加默认值不重写表〔文档〕，看起来很便宜，但所有旧行读出来都变成「已经填过空串」，回填脚本用 `first_name IS NULL` 判断待处理行时会一行都挑不出来；空串和「不知道」也再也分不开。
- **给 `name` 加重命名或新索引**：重命名会让旧代码的查询直接报 `column does not exist`；在旧列上建新索引则把磁盘和写放大花在一个即将删除的列上。

### 3.4 发布 N 之后回滚代码：无感

此刻把应用回滚到 C1，发生的事情可以精确描述：

- **schema**：`customers` 多了两个可空列，`name` 的 NOT NULL 被放宽——对 C1 来说是一个更宽松的超集。
- **数据**：新列全是 NULL，`name` 一字未动。
- **结果**：读写路径照常，没有报错，没有脏数据。这一站是整条时间轴上回滚最干净的一站。

此时回滚**这次迁移**（把两个新列 drop 掉）也是安全的：没有任何代码知道新列存在，删掉它们和删掉两个空占位没有区别。这个安全窗口极短——双写一上线，再删新列就是在删数据。把「回滚发布」和「回滚迁移」分成两个按钮，是这套流程里最值得先建立的约束。

---

## 发布 N 和 N+1 之间：回填脚本要能随时停

中间窗口的活是把旧列的数据搬到新列。搬运脚本会被反复打断：发布回滚、数据库维护、限速、机器重启。它必须满足三个性质——**按进度断点续跑、重复执行结果不变、任何时刻停下都不影响线上读写**。

### 4.1 按主键游标，不用 OFFSET

回填按主键区间推进：

```sql
-- 每一批：取 id > 上次水位 的一小段，算新值，只在确实不同的时候写
WITH batch AS (
  SELECT id,
         CASE WHEN name ~ '^[^ ]+ [^ ]+$' THEN split_part(name, ' ', 1) ELSE name END           AS fn,
         CASE WHEN name ~ '^[^ ]+ [^ ]+$' THEN substr(name, strpos(name, ' ') + 1) ELSE NULL END AS ln
  FROM customers
  WHERE id > $1
  ORDER BY id
  LIMIT $2
)
UPDATE customers AS c
SET first_name = b.fn,
    last_name  = b.ln
FROM batch AS b
WHERE c.id = b.id
  AND c.name IS NOT NULL
  AND (c.first_name IS DISTINCT FROM b.fn OR c.last_name IS DISTINCT FROM b.ln)
RETURNING c.id;
```

`OFFSET` 会随着偏移量增大而变慢，而且并发写入删除会让窗口滑动、漏行或重复处理〔常引〕。按主键游标没有这两个问题，代价只是不能按「待处理行」跳跃——每批仍要扫过已经处理过的区间，所以批大小和休眠时间要配着来。

`IS DISTINCT FROM` 是幂等的关键：NULL 与 NULL 比较为假，`NULL IS DISTINCT FROM NULL` 也为假；已经是目标值的行不会产生写入，重复跑同一批没有副作用。示例数据 1,200,000 行、每批 5,000 行，共 240 批；按每批 1.7 秒（含休眠，示例）估算，一轮约 408 秒，也就是七分钟左右，可以在业务时段低峰跑完。

### 4.2 外层驱动：提交、休眠、记水位

```python
import re
import time
import psycopg

DSN = "postgresql://app@localhost:5432/shop"  # 占位，生产从环境变量读
TWO_TOKENS = re.compile(r"^[^ ]+ [^ ]+$")
BATCH, SLEEP = 5000, 0.2

def split_name(name):
    if name is None:
        return (None, None)
    if TWO_TOKENS.match(name):
        first, _, rest = name.partition(" ")
        return (first, rest)
    return (name, None)          # 兜底：整串进 first_name

with psycopg.connect(DSN, autocommit=False) as conn:
    last_id = 0                  # 生产里从水位表读出，结束时写回
    while True:
        with conn.cursor() as cur:
            cur.execute(
                "SELECT id, name FROM customers WHERE id > %s ORDER BY id LIMIT %s",
                (last_id, BATCH),
            )
            rows = cur.fetchall()
            if not rows:
                conn.commit()
                break
            updates = []
            for rid, name in rows:
                fn, ln = split_name(name)
                updates.append((fn, ln, rid, fn, ln))
            cur.executemany(
                """
                UPDATE customers
                SET first_name = %s, last_name = %s
                WHERE id = %s AND name IS NOT NULL
                  AND (first_name IS DISTINCT FROM %s OR last_name IS DISTINCT FROM %s)
                """,
                updates,
            )
        conn.commit()
        last_id = rows[-1][0]
        print(f"watermark id={last_id} batch={len(rows)}", flush=True)
        time.sleep(SLEEP)
```

几个工程细节：

- **每批单独提交**。一个大事务包住全表会拉长持有行锁的时间、放大 WAL、拖住 autovacuum 推进；后续的 DDL 也会排在这个长事务后面。
- **不要顺手改 `updated_at`**。批量回填触发下游同步或缓存失效，会把一次内部数据迁移变成一次全量事件洪峰。
- **拆分规则只留一份实现**。SQL 里的正则和 Python 里的正则差一个空格就会产生漂移；生产里让双写、回填、漂移检测调用同一个规则，或者干脆全放进数据库函数里。
- **水位和批次在同一事务里推进**。崩溃后从上一个已提交水位重起，最坏重复一批，靠幂等条件抵消。

### 4.3 这一站回滚代码：旧列仍然是唯一真相

- **回滚应用**：C1 只读写 `name`，新列写了一半也无所谓；没有用户可见变化。
- **回滚回填**：停脚本即可。已提交的批次保留，重启后从水位续跑；重复执行不改变结果。
- **数据状态**：`name` 原封不动，新列部分填充，未被任何读路径使用。
- **不要做的事**：脚本还在跑的时候执行 0007 的 down（删新列）。脚本会开始报错，而且如果队列里还有旧版本的回填任务，后续发布会陷入「删了又加」的循环。先把脚手架上的活干完，再拆脚手架。

---

## 双写与切读：让新旧两边在同一份数据上都说真话

从回填结束到 contract 之前，schema 不再变，变的是**谁写、谁读**。这一段通常拆成三次代码发布：C2 双写读旧、C3 双写读新、C4 只写新读新。每发一次，回滚窗口就窄一格。

### 5.1 双写先让旧代码当权威

C2 让写入路径同时写两套列，读仍然读 `name`。如果写路径本来就只有一条语句，这是最省事的做法：

```sql
INSERT INTO customers (id, name, first_name, last_name, email)
VALUES ($1, $2, $3, $4, $5)
ON CONFLICT (id) DO UPDATE
SET name       = EXCLUDED.name,
    first_name = EXCLUDED.first_name,
    last_name  = EXCLUDED.last_name;
```

风险在于「只有一条语句」往往不成立：ORM 的部分更新只把脏字段写进 `UPDATE`，另一个批处理任务可能只更新 `name`，后台脚本可能绕过应用直连数据库。任何一条路径漏写新列，就会留下漂移。解决办法有两个：要么让所有写入收敛到一条语句，要么把同步放到数据库里。

### 5.2 把兜底放到数据库里

触发器把「写 `name` 必然同步新列」变成引擎保证：

```sql
-- 0008_customers_name_sync_trigger.up.sql
-- 方向：name -> first_name/last_name。旧列是权威源时用这个方向。
CREATE OR REPLACE FUNCTION customers_name_old_to_new() RETURNS trigger
LANGUAGE plpgsql AS $$
BEGIN
  IF TG_OP = 'INSERT' OR NEW.name IS DISTINCT FROM OLD.name THEN
    NEW.first_name := CASE WHEN NEW.name ~ '^[^ ]+ [^ ]+$'
                           THEN split_part(NEW.name, ' ', 1)
                           ELSE NEW.name END;
    NEW.last_name  := CASE WHEN NEW.name ~ '^[^ ]+ [^ ]+$'
                           THEN substr(NEW.name, strpos(NEW.name, ' ') + 1)
                           ELSE NULL END;
  END IF;
  RETURN NEW;
END;
$$;

DROP TRIGGER IF EXISTS trg_customers_name_sync ON customers;
CREATE TRIGGER trg_customers_name_sync
BEFORE INSERT OR UPDATE ON customers
FOR EACH ROW EXECUTE FUNCTION customers_name_old_to_new();
```

触发器只做单向同步，同一时刻只有一个权威方向。双向规则看起来更聪明，实际会在一条语句同时改两组列时产生「谁覆盖谁」的不确定性〔推演〕。触发器属于迁移的一部分：C4 停写旧列时要把它换成相反方向或直接删掉，靠一次显式迁移完成，而不是靠代码里一句注释。

代价也如实写下：每次写入多执行一次 PL/pgSQL 函数，表越大、写入越密，这部分开销越明显〔常引〕；好在它是临时的，合同阶段就删除了。

### 5.3 漂移必须能量化

在切读之前，用一条查询证明两边一致：

```sql
-- 在只读副本上执行；返回 0 才允许切读
SELECT count(*) AS drifted_rows
FROM customers
WHERE first_name IS DISTINCT FROM
        CASE WHEN name ~ '^[^ ]+ [^ ]+$' THEN split_part(name, ' ', 1) ELSE name END
   OR last_name IS DISTINCT FROM
        CASE WHEN name ~ '^[^ ]+ [^ ]+$' THEN substr(name, strpos(name, ' ') + 1) ELSE NULL END;
```

这条查询要扫全表，放到副本或低峰跑。它同时是回填的验收标准：漂移不为 0，要么回填还没覆盖到，要么有某条写入路径绕过了双写。此时 `name` 还是权威源，重跑一遍回填就能追平，因为回填的写法是「按 `name` 重算并覆盖新列」，而不是「只填空 NULL」。

### 5.4 C3：切读新列，旧列继续写

切读的版本读 `first_name` / `last_name`，写入仍然两套列都写。为了防止回填漏掉的行在页面上变成空白，读路径可以带一段过渡期的兜底：

```sql
SELECT id,
       COALESCE(first_name,
                CASE WHEN name ~ '^[^ ]+ [^ ]+$' THEN split_part(name, ' ', 1) ELSE name END) AS first_name,
       COALESCE(last_name,
                CASE WHEN name ~ '^[^ ]+ [^ ]+$' THEN substr(name, strpos(name, ' ') + 1) ELSE NULL END) AS last_name
FROM customers
WHERE id = $1;
```

兜底读的定义是「新列为 NULL 时从旧列现算」，它只在回填未完成时有意义。漂移查询已经为 0 之后，这段兜底永远不该被触发，留着只会掩盖「新列没写上」的错误，所以要给它设一个到期时间，在 C4 一起删掉〔推演〕。

C3 的回滚很干净：退回 C2（读旧列、双写），旧列在 C3 期间一直被双写更新，数据是新的。

### 5.5 C4：停写旧列，回滚窗口在这里收窄

C4 删除触发器（或换成反向），应用写路径只写新列，读只读新列。这是整条时间轴上第一个**回滚会读出错误数据**的点，前提是 3.1 里把 `name` 的 NOT NULL 放宽了——否则只写新列的 `INSERT` 会被旧的 NOT NULL 直接拦下（〔文档〕NOT NULL 拦插入；〔推演〕对本次发布的影响）。

C4 之后回滚到 C3：安全，C3 读新列。回滚到 C2 或 C1：查询不会报错，但会看到两类错数据——

- C4 之后新建的行，`name` 是 NULL（因为已经不写它了），旧代码读出来名字为空；
- C4 之后修改过名字的行，`name` 停留在停写前的值，旧代码读到的是旧名字。

最坏的结果往往不是 500，而是旧代码「正常运行」，把过期值展示给用户。这就是为什么停写旧列要单独做一次发布、并且要能观察一个业务周期：报错容易发现，静默错误只能靠对比。

### 5.6 把回滚窗口画成一张矩阵

| 当前代码 | 读 | 写 | 可安全回滚到 | 回滚到更早版本的数据状态 |
|:---------|:---|:---|:-------------|:-------------------------|
| C1 | name | name | 无（起点） | 正常 |
| C2 | name | name + 新列（触发器） | C1 | C1 不写新列，新列会旧；没人读，无害 |
| C3 | 新列（带兜底） | name + 新列 | C2 | 旧列仍在双写，读旧列正确 |
| C4 | 新列 | 仅新列 | C3 | 回 C2/C1 会读到停写后的 NULL 或旧值 |
| C4 + 发布 N+1 | 新列 | 仅新列，旧列已删 | 仅 C4 | 回 C3/C2/C1 查询旧列名直接报错 |

这张矩阵应该在发布 N 之前就写进变更单，而不是在事故里才推演。

---

## 发布 N+1：contract 之前要凑齐三个证据

contract 是一次不可逆操作。删掉旧列之后想恢复旧版本代码，就只能把列加回来、用新列合成值回填，或者从备份恢复——两条路都有损或昂贵。所以发布 N+1 的准入条件是证据，不是「已经过了两周」。

### 6.1 证据一：运行时已经没有查询碰旧列

先用代码库和运行时两头查。PostgreSQL 的 `pg_stat_statements` 把语句按结构归一化（字面量会变成参数占位，标识符保留），可以用来找还在引用 `name` 的查询〔文档〕：

```sql
SELECT calls,
       round(mean_exec_time::numeric, 2) AS mean_ms,
       left(query, 120)                  AS query_head
FROM pg_stat_statements
WHERE dbid = (SELECT oid FROM pg_database WHERE datname = current_database())
  AND query ILIKE '%customers%'
  AND query ~* '\bname\b'
ORDER BY calls DESC
LIMIT 20;
```

使用的注意点：`pg_stat_statements` 只覆盖经过它的语句，扩展可能被重置过；归一是按结构做的，`SELECT *` 之后应用层按名取列的代码不会在 SQL 文本里出现 `name`，所以还要配合代码库搜索、ORM 模型定义和预发环境的 `log_statement` 采样。观察窗口要覆盖一个完整业务周期——周报、月结、定时任务可能一周甚至一个月才跑一次。

### 6.2 证据二：旧版本的进程数为 0

「发布成功」不等于「旧实例都停了」。滚动更新里的旧 ReplicaSet、手动扩出来的机器、没重启的长连接，都可能还在跑 C3 或更早的代码。给每个构建在连接串里设一个带版本号的 `application_name`，再查连接分布：

```sql
SELECT application_name,
       count(*)                        AS connections,
       max(backend_start)              AS newest_backend,
       max(state_change)               AS last_activity
FROM pg_stat_activity
WHERE datname = current_database()
GROUP BY application_name
ORDER BY connections DESC;
```

如果应用没有配 `application_name`，这一列会是空串或者驱动默认值，查了也分不清版本——这个习惯要在改造之前就养成，而不是到了 contract 才想起来。还要记得，旧实例的连接池排空之前，即使部署平台上旧版本显示为 0，数据库里仍可能挂着旧连接，等一次重启或连接超时才换掉〔常引〕。

### 6.3 证据三：删错了以后，恢复路径有多长

这一条没有技术手段 substitute，只能提前把时间算清楚：

- 从备份恢复整表要多久？在预发上实测过，数字写进变更单〔常引〕：取决于表大小、索引数量、磁盘与网络，没有通用值。
- 有没有更便宜的退路？有：contract 拆两步，先 `RENAME` 旧列并保留一个观察窗，确认无报错后再 `DROP`。按 PostgreSQL 文档〔文档〕，`DROP COLUMN` 只是让列对 SQL 不可见，并不立即缩小磁盘文件；既然直接删也不省空间，先改名留窗的成本几乎为零。

### 6.4 先改名再删除：让残留引用立刻报错

```sql
-- 第一步：改名。ACCESS EXCLUSIVE 短锁，元数据操作
BEGIN;
SET LOCAL lock_timeout = '3s';
ALTER TABLE customers RENAME COLUMN name TO name_legacy;
COMMIT;

-- 观察窗：至少一个完整业务周期，盯 column "name" does not exist 的错误
-- 第二步：删列
BEGIN;
SET LOCAL lock_timeout = '3s';
ALTER TABLE customers DROP COLUMN name_legacy;
COMMIT;
```

改名的作用是让任何遗漏的旧代码从「静默读到过期值」变成「立刻报错」，这是有意的 fail-fast〔推演〕。代价是它在出错时会放大故障，所以改名要放在低峰、有明确 kill switch 的情况下做：一旦错误率上升，把名字改回去就能恢复。把「先改名」当成 contract 的一部分来演练，比直接删多一次观察机会，也多一次后悔的机会。

### 6.5 收紧约束：SET NOT NULL 不扫表的做法

如果 `first_name` 最终要求 NOT NULL，直接 `ALTER COLUMN ... SET NOT NULL` 会在 `ACCESS EXCLUSIVE` 锁下扫描全表〔文档〕。大表上这是典型的长时间锁表。PostgreSQL 提供了一条用 CHECK 约束证明「没有 NULL」的路径：

```sql
-- 1) 先加一个 NOT VALID 的 CHECK：只约束新写入，不扫描历史行，锁时间短
BEGIN;
SET LOCAL lock_timeout = '3s';
ALTER TABLE customers
  ADD CONSTRAINT customers_first_name_nn CHECK (first_name IS NOT NULL) NOT VALID;
COMMIT;

-- 2) 校验历史行：SHARE UPDATE EXCLUSIVE 锁，验证期间不挡读写〔文档〕
ALTER TABLE customers VALIDATE CONSTRAINT customers_first_name_nn;

-- 3) SET NOT NULL：存在已校验的 CHECK 时跳过全表扫描〔文档〕
--    注意：CHECK 不能在同一条命令里被删掉，否则会退化成扫描全表
BEGIN;
SET LOCAL lock_timeout = '3s';
ALTER TABLE customers ALTER COLUMN first_name SET NOT NULL;
COMMIT;

-- 4) 另一个事务里再删 CHECK；NOT NULL 仍然生效
BEGIN;
SET LOCAL lock_timeout = '3s';
ALTER TABLE customers DROP CONSTRAINT customers_first_name_nn;
COMMIT;
```

前提是 C4 之后应用不再写 NULL：如果 `first_name` 仍可能为空，`VALIDATE CONSTRAINT` 会失败，`SET NOT NULL` 也不该做。这套写法的每一步都单独提交，任何一步失败都可以停下来重试，不会把整张表的锁一次性拉长。

### 6.6 删列那一刻：锁、空间和墓碑

`DROP COLUMN` 本身很快，但有几件事必须说清楚〔文档〕：

- 它取 `ACCESS EXCLUSIVE` 锁（默认行为），属于元数据修改，锁时间短。
- 它**不物理删除**列的数据，只是让列对 SQL 不可见；之后的插入和更新会在这个位置写 NULL。磁盘文件不会立刻变小。
- 涉及该列的索引和表约束会被自动删除；依赖该列的**视图不会被自动删除**，直接删列会报错，带 `CASCADE` 则会连视图一起删掉——上线前先用下面的查询确认没有视图依赖。

```sql
-- 查依赖旧列的视图（改名后用新列名查一次）
SELECT DISTINCT v.relname AS dependent_view
FROM pg_depend d
JOIN pg_rewrite r ON r.oid = d.objid
JOIN pg_class v    ON v.oid = r.ev_class
JOIN pg_attribute a ON a.attrelid = d.refobjid AND a.attnum = d.refobjsubid
WHERE d.refobjid = 'customers'::regclass
  AND a.attname = 'name_legacy';
```

删列之后，被删列的值还留在旧的数据页里，知道页面内容的人仍能从磁盘上读到〔文档：列只是不可见〕。如果旧列里是敏感数据（手机号、证件号、旧地址），删列只是让它不可查，真正清除要等一次表重写——`VACUUM FULL`、`pg_repack` 或新建表复制，这些操作各自有锁和磁盘代价，要单独排窗口。

### 6.7 发布 N+1 之后回滚代码：只剩一个版本可退

contract 提交之后，把应用回滚到 C3、C2 或 C1 都会在第一次查询 `customers` 时报错：`column "name" does not exist`。不是降级，是整条读路径 500。唯一安全的位置是 C4（它只读写新列）。

数据状态：新列完整、非空约束生效；旧列在 SQL 层已经不存在，物理上可能还留在页里，直到下一次重写。如果此时业务真的需要退回旧代码，能做的是一次新的前向迁移——把 `name` 加回来并合成值：

```sql
-- 反向 expand：这是一次新的发布，不是 rollback
ALTER TABLE customers ADD COLUMN name text;
UPDATE customers
SET name = first_name || COALESCE(' ' || NULLIF(last_name, ''), '');
ALTER TABLE customers ALTER COLUMN name SET NOT NULL;
```

合成出来的 `name` 与原始值不保证逐字相同：原来多个连续空格会被压成一个，原本按兜底整串放进 `first_name` 的行合回去也许恰好一样，被规则误拆的外文名则再也合不回原样。所以这次合成只能当止血，不能当恢复；恢复原始值靠的是 2.2 的备份。

---

## 清理：把脚手架和退路一起拆掉

发布 N+1 上线并不代表结束。留在 schema 和代码里的临时物，会变成下一次迁移的陷阱。

### 7.1 删触发器、函数和回填脚本

```sql
DROP TRIGGER IF EXISTS trg_customers_name_sync ON customers;
DROP FUNCTION IF EXISTS customers_name_old_to_new();
```

回填脚本也要从仓库里删掉（或加一个硬性 guard：检测到 `name` 列不存在就拒绝执行）。停写旧列之后，如果哪天有人手滑重跑它，它会拿早已停止更新的 `name` 去覆盖新列——脚本越幂等，这种破坏越安静〔推演〕。

### 7.2 确认没有悬空依赖

```sql
-- 旧列只剩墓碑：attisdropped = true 说明它物理还在，但 SQL 已经看不到
SELECT attname, attisdropped, attnum
FROM pg_attribute
WHERE attrelid = 'customers'::regclass
  AND attnum > 0
  AND NOT attisdropped
ORDER BY attnum;
```

返回的列里不应该再有 `name` 或 `name_legacy`；如果还有，说明 contract 只做了一半。`attisdropped = true` 的墓碑项会一直留在 `pg_attribute` 里，属于正常现象。

### 7.3 回收磁盘与敏感数据

```sql
-- 常规 VACUUM 只回收页内空间，不缩小文件
VACUUM (VERBOSE, ANALYZE) customers;

-- 真正缩小文件 / 清除被删列残留，需要重写整表
-- 方案 A：VACUUM FULL，期间 ACCESS EXCLUSIVE 锁表
VACUUM FULL customers;
-- 方案 B：pg_repack 在线重写（需要扩展，占用额外磁盘与 IO，先在预发评估时长）
```

重写是一次独立的小型发布：需要窗口、需要额外磁盘（重写期间新旧两份并存）、需要评估复制延迟。

### 7.4 把这次迁移写进变更记录

至少记下：两个迁移编号、发布 N 与 N+1 的日期和提交号、备份文件位置与保留期、回填规则与兜底行数（示例里是 1,020,000 行）、漂移查询为 0 的时间点、恢复演练的耗时。下一个接手的人需要知道 `first_name` 为什么对 85% 的行等于原来的整串名字——否则他可能在下一次「数据清洗」里把它拆坏。

---

## 同一模式在其他引擎和工具里的样子

expand-contract 的节奏是普适的，变的是每个引擎的「刹车距离」：哪些操作瞬时、哪些会重写表、哪些锁会挡住并发写。

### 8.1 MySQL 8.0：显式指定算法

```sql
ALTER TABLE customers
  ADD COLUMN first_name VARCHAR(100) NULL,
  ADD COLUMN last_name  VARCHAR(100) NULL,
  ALGORITHM=INSTANT, LOCK=NONE;
```

MySQL 8.0 的在线 DDL 把执行方式分成 INSTANT、INPLACE、COPY 三档。加列在满足条件时可以走 INSTANT 的元数据路径；显式写 `ALGORITHM=INSTANT`，条件不满足时会直接报错，而不是悄悄退化成 COPY 重写整表〔文档〕。即使选了在线算法，DDL 开始和结束时仍要拿 metadata lock，前面有长事务时同样会排队〔常引〕。contract 阶段删列、加 NOT NULL 也一样按「先验证数据、再收紧约束」的顺序拆。

### 8.2 SQLite：没有就地改类型，只有重建表

SQLite 的 `ALTER TABLE` 只支持重命名表和列、加列、删列这几类操作；改类型、加约束都要走「建新表 → 复制数据 → 改名 → 重建索引」的重建流程〔文档〕。在 SQLite 上，expand-contract 的表现形式就是新建一张 v2 表加双写，等到旧表没人读了再改名切换。

### 8.3 迁移工具按 diff 出 SQL，发布节奏要自己拆

Prisma Migrate 这类工具从 schema 差异生成迁移 SQL（文档里也有手改迁移文件的说明）：如果一次 schema 修改里同时出现「加新列」和「删旧列」，工具会忠实地把两件事放进同一个迁移。于是两次发布被压成一次，expand-contract 的窗口没有了。正确做法是在 schema 上先只加，生成第一个迁移并发布代码；等中间窗口走完，再删旧列生成第二个迁移。工具能保证 down 脚本存在，但保证不了执行 down 之后数据还在——这一点得靠流程。

---

## 把两次发布落成一张检查单

### 9.1 发布 N（expand）之前

- 按表的备份已做，并在预发上验证过恢复耗时。
- 基线数字已记录：总行数、可拆分比例、兜底规则、超长行数。
- 迁移只包含旧代码能接受的动作：加可空列、放宽 NOT NULL；没有 NOT NULL、没有默认值、没有重命名。
- `lock_timeout` 与重试次数已写进迁移执行脚本，失败会中止发布。

### 9.2 中间窗口

- C2 双写上线，写入路径唯一或用触发器兜底，同一时刻只有单向权威。
- 回填按主键游标分批、每批独立提交、水位可续跑、不碰 `updated_at`。
- 漂移查询在副本上为 0，才进入切读。
- C3 切读带兜底读，兜底有到期时间。
- C4 停写旧列之前，先停掉并删除回填脚本；停写后观察一个完整业务周期。

### 9.3 发布 N+1（contract）之前

- 运行时证据：`pg_stat_statements`、代码搜索、预发日志里都没有旧列引用，观察窗覆盖完整周期。
- 实例证据：`pg_stat_activity` 里只有 C4 版本连接，旧实例和连接池已排空。
- 恢复证据：备份恢复耗时实测过；或者采用「先改名留窗、再删列」。
- 需要 NOT NULL 时按 `CHECK ... NOT VALID` → `VALIDATE CONSTRAINT` → `SET NOT NULL` → 另起事务删 CHECK 的顺序执行。

### 9.4 怎么确认自己确实做到了

```sql
-- 1) 新列完整，且兜底行数与站点 0 的量化一致
SELECT count(*)                                          AS total,
       count(*) FILTER (WHERE first_name IS NULL)        AS missing_first,
       count(*) FILTER (WHERE last_name IS NULL)         AS missing_last
FROM customers;
-- 示例数据：missing_first 应为 0；missing_last 应等于站点 0 的 1,020,000
-- 不是 0 才说明兜底规则（整串进 first_name）仍在起作用，和当时的决策对得上

-- 2) 旧列已不可见（若还有 name / name_legacy，说明 contract 没做完）
SELECT attname, attisdropped
FROM pg_attribute
WHERE attrelid = 'customers'::regclass AND attnum > 0
ORDER BY attnum;
```

最后做一次回滚演练：拿同一份预发快照，把 C1、C2、C3、C4 的镜像各起一遍，跑一遍读路径，确认每个版本落在 5.6 那张矩阵允许的窗口里。做完这件事，「发布能回滚代码，回滚不了迁移」就不再是一句提醒——每一站能退到哪里、退回去数据长什么样、谁会看到旧值，都已经有答案了。
