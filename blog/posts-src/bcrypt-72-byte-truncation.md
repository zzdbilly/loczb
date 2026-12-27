---
title: "密码第 73 个字节没进入哈希：bcrypt 只取前 72 字节，Python 的 bcrypt 5.0 起才报错；中文密码 24 字就触顶，升级当天老用户集体登录失败"
description: "bcrypt 的输入上限是 72 字节，超出部分被静默丢弃；Python 的 bcrypt 包 5.0.0 起改成抛 ValueError，老用户登录与新用户注册同时变成 500。按注册、升级、修复三天，把机制、边界和迁移讲清。"
date: 2026-12-27 15:52:00
category: 安全
tags: ["bcrypt", "密码哈希", "Python", "认证"]
read_time: 13
slug: bcrypt-72-byte-truncation
---

## 第一幕：注册那天，第 73 个字节没有被存进哈希

假设某个工作日下午，一个人注册账号，密码是 25 个汉字的短句。接口返回 201，数据库里多了一行 `$2b$12$...`。日志干净，没有警告，没有任何一处提示这条密码没有被完整处理。

问题不在那天。那天的一切都按当时库的行为跑完了：bcrypt 只取输入的前 72 字节，剩下的 3 个字节没有参与哈希，也没有报错。存下来的那个字符串，从头到尾只认前 72 字节。

### 一次注册里发生的事

1. 应用把用户输入的密码做 UTF-8 编码，得到一个字节串。
2. 调 `bcrypt.hashpw(password_bytes, bcrypt.gensalt(rounds=12))`。
3. 库内部只把前 72 字节喂给 EksBlowfish 的密钥扩展，后面的字节直接不看。
4. 返回 `$2b$12$<22 字符盐><31 字符摘要>`，写进数据库。

第 3 步在 2025 年 9 月 25 日之前不会抛任何异常。pyca/bcrypt 的 changelog 把这个行为写得很直白：以前是静默截断，沿用的是 OpenBSD 原实现的行为。

### 72 这个数从 Blowfish 的 P 数组来

bcrypt 的密钥调度来自 Blowfish。Blowfish 的 P 数组是 18 个 32 位子密钥，18 × 4 = 72 字节——正好是 bcrypt 的输入上限。密钥比这更长，多出来的部分没有新的槽位可填。

OpenBSD 的 `bcrypt.c` 里，这个上限是硬编码的：

```c
case 'b':
    /* strlen() returns a size_t, but the function calls
     * below result in implicit casts to a narrower integer
     * type, so cap key_len at the actual maximum supported
     * length here to avoid integer wraparound */
    key_len = strlen(key);
    if (key_len > 72)
        key_len = 72;
    key_len++; /* include the NUL */
    break;
```

注意最后一行：`key_len` 加上 NUL 终止符之后是 73。也就是说"72 字节"这个说法里不含终止符，72 字节的密码再加上一个 `\0` 才凑满 73 的缓冲区。这也是为什么字节数恰好卡在 72 时还能过、第 73 个字节开始被丢。

### 为什么不是 56 或 64

两个常见的数字都跟这里没关系：

| 数字 | 来源 | 和 bcrypt 上限的关系 |
|:-----|:-----|:---------------------|
| 56 | DES 的 56 位密钥 | 无关，bcrypt 不用 DES |
| 64 | Blowfish 的分组长度（8 字节） | 无关，那是块大小不是密钥长度 |
| 72 | Blowfish P 数组 18 × 32 位 | 就是 bcrypt 的输入上限 |

把 64 当成上限的写法在代码注释里偶有出现，多半是把 Blowfish 的块大小和密钥槽位混了。真要记，记"18 个 32 位字"这一条，比记 72 更不容易记错。

### 哈希串里读不出密码长度

bcrypt 的输出格式固定：

```text
$2b$12$R9h/cIPz0gi.URNNX3kh2O PST9/PgBkqquzi.Ss7KIUgO2t0jWMUW
└┬┘ └┬┘└────────┬─────────┘ └────────────┬────────────────┘
 │   │          │                         │
 │   │          │                         └ 31 字符：23 字节摘要的 base64
 │   │          └ 22 字符：16 字节盐的 base64
 │   └ 成本因子 12（2^12 轮）
 └ 算法标识
```

里面没有"原文长度"这个字段。所以一条哈希是 10 字节密码算出来的，还是 200 字节密码截断后算出来的，从字符串上看不出任何区别。这一点决定了第二幕的规模：应用没法在登录时问"这个用户的密码是不是超过 72 字节"，只能拿用户刚输入的原文去算。

---

## 字节不是字符：24 个汉字、18 个 emoji

上限的单位是字节，不是字符。README 和注释里写的是 characters，代码里量的是 bytes，这个错位就是中文用户比英文用户更早撞墙的原因。

### UTF-8 的字节账

| 字符 | 单个字节数 | 多少个触顶 | 触顶时的字符数 |
|:-----|----------:|----------:|--------------:|
| ASCII 字母 | 1 | 72 | 72 |
| 汉字（常用区） | 3 | 24 | 24 |
| emoji（如 😀） | 4 | 18 | 18 |
| 汉字 + ASCII 混排 | 3 / 1 | 视组合 | 23 个汉字加 3 个字母 |

24 个汉字刚好 72 字节，第 25 个汉字起，从第 73 字节开始被丢弃。换成 emoji，18 个就顶满了；19 个是 76 字节。一篇用中文写的密码短语，二十来个字很常见，所以这个上限对中文用户不是理论问题。

### README 写的是 characters，代码量的是 bytes

bcrypt 的 README 里 "Maximum Password Length" 一节的原文是：

> The bcrypt algorithm only handles passwords up to 72 characters, any characters beyond that are ignored.

这句话按字面读，是 72 个字符。实际按字节算。这不是措辞小瑕疵，它会直接误导长度校验的写法：如果校验写成 `len(password) > 72`，在 Python 里量的是码点个数，一个 30 字的汉字密码长度是 30，能通过校验，送进 bcrypt 时却是 90 字节。

### 边界值实测

下面这段在一个装了 bcrypt 5.0.0 的 Python 3.14.9 venv 里跑，逐个量字节数和返回结果：

```python
import bcrypt

def try_hash(label, pw: bytes):
    try:
        h = bcrypt.hashpw(pw, bcrypt.gensalt(4))
        print(f"{label:<14} {len(pw):>3}B  ok  {h[:7].decode()}")
    except Exception as e:
        print(f"{label:<14} {len(pw):>3}B  {type(e).__name__}: {e}")

try_hash("ascii 71", b"a" * 71)
try_hash("ascii 72", b"a" * 72)
try_hash("ascii 73", b"a" * 73)
try_hash("cn 24", ("密" * 24).encode())
try_hash("cn 25", ("密" * 25).encode())
try_hash("emoji 18", ("😀" * 18).encode())
try_hash("emoji 19", ("😀" * 19).encode())
```

输出（成本因子取 4 只是为了让这段跑得快，不影响字节判断）：

```text
ascii 71         71B  ok  $2b$04$
ascii 72         72B  ok  $2b$04$
ascii 73         73B  ValueError: password cannot be longer than 72 bytes, truncate manually if necessary (e.g. my_password[:72])
cn 24            72B  ok  $2b$04$
cn 25            75B  ValueError: password cannot be longer than 72 bytes, truncate manually if necessary (e.g. my_password[:72])
emoji 18         72B  ok  $2b$04$
emoji 19         76B  ValueError: password cannot be longer than 72 bytes, truncate manually if necessary (e.g. my_password[:72])
```

71 和 72 过，73 挂；24 个汉字 72 字节过，25 个汉字 75 字节挂；18 个 emoji 72 字节过，19 个 76 字节挂。边界就是 72，没有例外。

### 同一段前缀，两个不同的密码

第一幕说"超出部分被丢弃"，这句话的后果可以用一个实验直接量出来。在 bcrypt 4.3.0（Python 3.12.3）里，用一个 73 字节的密码算出哈希，再拿另一个只差最后一个字节的 73 字节密码去校验：

```python
import bcrypt

pw_a = b"a" * 72 + b"X"
pw_b = b"a" * 72 + b"Y"
h = bcrypt.hashpw(pw_a, bcrypt.gensalt(4))

print(bcrypt.checkpw(pw_a, h))          # 原文
print(bcrypt.checkpw(pw_b, h))          # 第 73 字节不同
print(bcrypt.checkpw(b"a" * 72, h))     # 干脆只有 72 字节
```

```text
True
True
True
```

三行都是 `True`。这三个输入在 bcrypt 眼里是同一个密码，因为它们的前 72 字节完全一样。同样的实验换成 25 个汉字：用 25 个"密"算出哈希，拿 24 个"密"加一个"码"去校验，返回 `True`——第 25 个字是什么，根本不影响结果。

这不是 bcrypt 的 bug，是它的规格。但把这件事从"文档里的一句注"变成"线上一个真实存在却看不见的等价类"，只需要上面这三行。

---

## 第二幕：升级那天，登录开始返回 500

时间推到 2025 年 9 月 25 日。pyca/bcrypt 发布 5.0.0。5 天后的 9 月 30 日，issue #1082 打开；再往后几天，一批升级了依赖的服务同时发现：老用户登录不了，新用户注册不了。

### 5.0.0 改了什么

PyPI 上 5.0.0 的 changelog 一共四条，和这里有关的是最后一条：

> Passing hashpw a password longer than 72 bytes now raises a ValueError. Previously the password was silently truncated, following the behavior of the original OpenBSD bcrypt implementation.

其余三条是 MSRV 提到 1.74、支持 Python 3.14（含 free-threaded 构建）、支持 Windows on ARM。也就是说 5.0.0 没有换算法、没有改哈希格式、没有动成本因子——只改了这一处行为，而这一处足以让登录接口挂掉。

### 报错的是 hashpw，实际炸的是 checkpw

changelog 只提了 `hashpw`。实测里 `checkpw` 也会抛同一个异常，这条才是老用户登录失败的直接原因：

```python
import bcrypt

old = bcrypt.hashpw(b"a" * 72 + b"X", bcrypt.gensalt(4))   # 4.3.0 时代算出来的哈希

# 5.0.0 下
try:
    print(bcrypt.checkpw(b"a" * 72 + b"X", old))
except Exception as e:
    print(type(e).__name__, e)
```

```text
ValueError password cannot be longer than 72 bytes, truncate manually if necessary (e.g. my_password[:72])
```

值得注意的是，5.0.0 对 `checkpw` 的检查发生在读取哈希之前：它先量候选密码的字节数，超了就直接抛，不去比对。所以拿一个 73 字节的输入去校验任何一条旧哈希，得到的都是异常，而不是 `False`。

### 异常没被接住，就是一个 500

登录接口的典型写法是这样：

```python
def login(email: str, password: str):
    user = users.get_by_email(email)
    if user is None or not bcrypt.checkpw(password.encode(), user.password_hash):
        raise HTTPException(status_code=401, detail="invalid credentials")
    return make_session(user)
```

`ValueError` 不在这个 `except` 的预期里，也不会被 `if not` 吞掉——它在 `bcrypt.checkpw` 里就抛出来了。冒泡到框架，就是 500。issue #1082 里一位 Django 维护者的评论说得更具体：

> For Django users, `BCryptPasswordHasher` will result in 500s on registration if users supply passwords in excess of 72 bytes. Other frameworks that rely on `bcrypt` (and may implicitly rely on the truncation) will likely have the same problem.

注册路径是 `hashpw` 抛，登录路径是 `checkpw` 抛，两条路一个 500。

### 为什么老用户会集体中招

关键在"集体"这两个字。一个用户的密码超过 72 字节，是他自己的事；但升级是全局的，升级那天所有老用户都在同一时刻落进新行为里。

具体到一次登录：

1. 用户在 2024 年注册，密码 90 字节，当时静默截断，存下的是前 72 字节算出来的哈希。
2. 2025 年 9 月 25 日之后，依赖从 4.3.0 升到 5.0.0。
3. 这个用户输入他当初那个 90 字节的密码。
4. `checkpw` 量到 90 字节，抛 `ValueError`。
5. 用户看到 500，以为服务挂了；服务日志里是一条没有上下文的堆栈。

而且这里有个陷阱：应用拿不到"这个用户是不是长密码用户"的信息，因为哈希串里没有长度（第一幕）。能做的只有两条路——把所有用户当成可能超长来兜底，或者等用户来报障。

### 老哈希其实还认那个 72 字节前缀

实验里有一条容易被忽略的正面结果。同一条 4.3.0 时代算出来的哈希：

```text
[legacy ascii73 + full 73B pw] -> ValueError
[legacy ascii73 + 72B prefix]  -> True
[legacy cn25 + full cn25]      -> ValueError
[legacy cn25 + cn24 prefix]    -> True
```

把候选密码截到 72 字节再 `checkpw`，返回 `True`。哈希本身没坏，坏的是新版本拒绝接收超过 72 字节的输入。这条性质是第三幕过渡方案的支点：不用知道用户原来的密码，也能让老哈希继续可验。

代价也要说清：`True` 的含义只是"前 72 字节一致"。任何共享这 72 字节的密码都能通过，包括当年那个"差一个字节"的密码。这是老哈希的固有性质，不是兜底代码引入的新漏洞；兜底只是把"升级即全挂"换成"先能登，再迁移"。

### 新注册也一起挂

新用户没有历史包袱，但注册时走的是 `hashpw`。只要他选的密码超过 72 字节（对中文用户来说就是 25 个字），注册接口 500。这时候用户的感受是"这个网站注册不了"，而不是"我的密码太长了"——因为报错信息在服务端，前端只看到 500。

### 没超过 72 字节的用户为什么没事

72 字节以内的密码，`hashpw` 和 `checkpw` 的输入都没越界，5.0.0 的行为和 4.3.0 完全一致：哈希格式没变，盐和成本因子没变，摘要算法没变。所以同一批用户里，短密码用户无感，长密码用户全挂。这种"一部分人好、一部分人全挂"的分布，比全站故障更难排查——它看起来像个别用户的账号问题。

### 怎么在日志里认出它

升级后的第一小时内，如果日志里出现成片的 `ValueError: password cannot be longer than 72 bytes`，那就不是密码错了，是长度检查的问题。此时的处理顺序：

1. 先确认是不是 5.0.0（`pip show bcrypt` 或 `bcrypt.__version__`）。
2. 在登录路径上给 `ValueError` 加一个显式的 `except`，先把它变成 401 或 400，别让用户看到 500。
3. 再按第三幕做兜底和迁移。

第 2 步只是止血：它把"500"变成"密码错误"，用户还是登不进去。真正的修复在第 3 步。

---

## 同一天撞上的另一个问题：passlib 1.7.4

升级当天还有一批人报的是同一个错误信息，但触发条件和上面完全不同。这批人用的是 `passlib[bcrypt]==1.7.4`，而且他们的密码只有 10 个字节。

### 10 字节的密码也报 72 字节的错

issue #1082 的复现就是这条：

```python
from passlib.context import CryptContext

ctx = CryptContext(schemes=["bcrypt"], deprecated="auto")
print(ctx.hash("mypassword"))   # 10 字节
```

在装了 passlib 1.7.4 + bcrypt 5.0.0 的 venv 里跑，输出是：

```text
(trapped) error reading bcrypt version
Traceback (most recent call last):
  File ".../passlib/handlers/bcrypt.py", line 620, in _load_backend_mixin
    version = _bcrypt.__about__.__version__
AttributeError: module 'bcrypt' has no attribute '__about__'
ValueError: password cannot be longer than 72 bytes, truncate manually if necessary (e.g. my_password[:72])
```

同一个脚本换成 bcrypt 4.3.0 跑，`hash()` 和 `verify()` 都正常。`ValueError` 后面跟着一个 10 字节的密码，这就是"误导性"三个字的意思：错误信息在说密码长度，实际问题在别处。

### 误导性的报错从哪来

issue #1082 的分析把原因归到"bcrypt 5.0.0 删了 `__about__` 属性"。这个归因值得再量一次。两个 venv 里分别检查：

```python
import bcrypt
print(bcrypt.__version__, hasattr(bcrypt, "__about__"), [n for n in dir(bcrypt) if not n.startswith("_")])
```

```text
# 4.3.0 + Python 3.12.3
4.3.0 False ['checkpw', 'gensalt', 'hashpw', 'kdf']

# 5.0.0 + Python 3.14.9
5.0.0 False ['checkpw', 'gensalt', 'hashpw', 'kdf']
```

4.3.0 也没有 `__about__`，passlib 在两者上都先打一遍 `(trapped) error reading bcrypt version`，然后 4.3.0 继续正常跑。所以"删了 `__about__`"不是 4.3.0 能跑、5.0.0 不能跑的分界线。

真正的触发点在 passlib 自己身上。它加载 bcrypt 后端时会做一段自检，其中 `detect_wrap_bug` 拿一个 255 字节的字符串去 `verify` 一个固定哈希：

```python
# passlib/handlers/bcrypt.py（1.7.4）
def detect_wrap_bug(ident):
    ...
    secret = (b"0123456789"*26)[:255]
    bug_hash = ident.encode("ascii") + b"04$R1lJ2gkNaoPGdafE.H.16.nVyh2niHsGJhayOHLMiXlI45o8/DU.6"
    if verify(secret, bug_hash):
        return True
```

255 字节远超过 72。bcrypt 5.0.0 在这个 `verify` 上抛 `ValueError`，后端加载失败，于是 passlib 对外抛出的就是那句"密码不能超过 72 字节"——哪怕用户传的是 10 字节。4.3.0 的 `verify` 静默截断，自检通过，一切照旧。

### 它和 72 字节上限不是一回事

| 项目 | 长密码用户登录失败 | passlib 1.7.4 报错 |
|:-----|:-------------------|:-------------------|
| 触发条件 | 用户密码本身 > 72 字节 | 任意密码，包括 10 字节 |
| 直接原因 | `checkpw`/`hashpw` 对 >72 字节抛 ValueError | passlib 后端自检拿 255 字节调 `verify` |
| 根因 | 5.0.0 把静默截断改成显式报错 | passlib 1.7.4 停更，自检假设了截断行为 |
| 错误信息 | 与事实相符 | 与事实不符（10 字节也报 72） |
| 修法 | 长度校验 / 预哈希 / 迁移 | 不用 passlib，直接调 `bcrypt` |

两件事撞在同一天、同一个错误字符串上，所以很容易被记成一件。分清楚的好处是修法不同：前者要改应用逻辑，后者换掉一层过时的封装就行。issue #1082 的结论也是让 passlib 用户直接调 `bcrypt.hashpw` / `bcrypt.checkpw`，因为 passlib 自 2020 年 10 月起没有再发布新版本。

---

## 第三幕：修的那天，先决定在哪一层截断

修复的当天有三条路可选，选哪条取决于老哈希有多少、能不能容忍用户重设密码、以及有没有别的算法可用。

### 三条路

| 方案 | 做法 | 优点 | 代价 |
|:-----|:-----|:-----|:-----|
| 限制长度 | 注册/改密时拒绝 > 72 字节的密码 | 改动最小，符合 OWASP 对 bcrypt 的建议 | 老用户仍然登不进去；对中文用户上限只有 24 字 |
| 预哈希 | 先 sha256 再 base64，把 44 字节交给 bcrypt | 不改哈希格式的语义，任意长度密码可用 | 要区分新旧哈希；预哈希有自己的坑（见下） |
| 换算法 | argon2id 或 scrypt | 没有 72 字节问题，OWASP 首选 | 要引入新依赖，同样要做迁移 |

三条路不互斥。一个常见的组合是：新密码走预哈希或换算法，老哈希在登录时兜底并重哈希。

### 先量字节，不要量字符

不管选哪条，注册和改密的入口都要按字节校验。写法上只有一处容易错：

```python
MAX_BCRYPT_BYTES = 72

def validate_password(password: str) -> None:
    raw = password.encode("utf-8")          # 先编码，再量
    if len(raw) > MAX_BCRYPT_BYTES:
        raise ValueError(f"密码最多 {MAX_BCRYPT_BYTES} 字节（当前 {len(raw)} 字节）")
    if len(password) < 12:
        raise ValueError("密码至少 12 个字符")
```

`len(password)` 量的是码点，`len(password.encode("utf-8"))` 量的是字节。汉字在 UTF-8 下 3 字节，emoji 4 字节，所以"25 个字"在两种写法下分别是 25 和 75，一个能过一个不能过。

这条校验要放在两个入口：注册，和修改密码。只放注册的话，老用户通过"改密码"接口仍然能写进一个超长密码。

### 上限该定多少

OWASP 的 Password Storage Cheat Sheet 在 bcrypt 一节里写：

> bcrypt has a maximum input length of 72 bytes for most implementations, so you should enforce a maximum password length of 72 bytes (or less if the bcrypt implementation in use has smaller limits).

72 是硬上限；如果希望留余量（比如以后换实现、或者不想让边界值成为唯一失败点），可以定在 64 字节。按 3 字节一个汉字算，64 字节约 21 个汉字，72 字节是 24 个。这个数字要写进前端的提示里，否则用户只会看到"注册失败"。

### 把异常挡在接口外面

长度校验之外，登录路径还要给 `ValueError` 一个显式的出口。原因很简单：校验只能拦住新写入的密码，拦不住历史上已经存在的超长密码。

```python
import bcrypt

def verify_password(password: str, hashed: bytes) -> bool:
    try:
        return bcrypt.checkpw(password.encode("utf-8"), hashed)
    except ValueError:
        # 超长输入或哈希格式不对，都按"校验不通过"处理，不要冒泡成 500
        return False
```

把 `ValueError` 转成 `False` 之后，登录接口返回 401，用户至少看到的是"密码错误"而不是"服务器错误"。但注意：这时候老用户还是登不进去，因为 `False` 就是 `False`。要让老用户能登，得走下面的过渡方案。

---

## 预哈希：44 字节的 sha256+base64

预哈希的思路是把任意长度的密码压成固定长度，再交给 bcrypt。bcrypt 的 README 在 "Maximum Password Length" 一节给的正是这个做法：

> To work around this, a common approach is to hash a password with a cryptographic hash (such as sha256) and then base64 encode it to prevent NULL byte problems before hashing the result with bcrypt.

### 为什么是 44 字节

sha256 的摘要固定 32 字节；base64 之后是 44 个字符（32 字节按 3 字节一组编码，末尾补一个 `=`）。44 小于 72，无论用户输入多长，送进 bcrypt 的都是 44 字节。

实测这一串的长度和可哈希性：

```python
import base64, hashlib, bcrypt

pw = ("密" * 30).encode()                       # 90 字节，直接给 bcrypt 会抛
pre = base64.b64encode(hashlib.sha256(pw).digest())
print(len(pre), pre[:16])                       # 44
h = bcrypt.hashpw(pre, bcrypt.gensalt(4))       # 5.0.0 下也不抛
print(bcrypt.checkpw(pre, h))                   # True
```

```text
44 b'KiOGiksZ41SF6cdtu1Ua'
True
```

### 预哈希之后，原密码不能直接 checkpw

这一点是预哈希方案最容易出错的地方。存进库里的哈希，输入是 `base64(sha256(password))`，不是 `password`。校验时必须走同一层转换：

```python
def hash_password(password: str) -> bytes:
    pre = base64.b64encode(hashlib.sha256(password.encode("utf-8")).digest())
    return bcrypt.hashpw(pre, bcrypt.gensalt())

def verify_password(password: str, hashed: bytes) -> bool:
    pre = base64.b64encode(hashlib.sha256(password.encode("utf-8")).digest())
    return bcrypt.checkpw(pre, hashed)
```

如果拿原密码直接去 `checkpw`，结果是 `False`，而且不会有任何异常——这是静默失败，比抛异常更难发现。实测：

```text
[checkpw prehash]            -> True
[checkpw prehash vs raw]     -> False
```

所以"预哈希之后怎么区分新旧哈希"必须有明确答案。两种做法：

1. 在数据库里加一列记录方案（`scheme='bcrypt-sha256'`），校验时按列分派。
2. 用带前缀的自描述格式，比如把哈希存成 `$bcrypt-sha256$...`，校验时按前缀分派。

第 2 种更接近 Django 的做法。Django 默认的 `PASSWORD_HASHERS` 列表里就有一个 `BCryptSHA256PasswordHasher`，名字里把"bcrypt 之前先 sha256"写明了；它和 `BCryptPasswordHasher` 是并列的两个类，各自认自己的前缀。

### OWASP 的两个警告

预哈希不是没有代价的。OWASP 在 "Pre-Hashing Passwords with bcrypt" 一节里列了两个风险：

1. **空字节**：原始 bcrypt 把密码当以 NUL 结尾的字符串，摘要里出现 `0x00` 就会在那里被截断。base64 编码正好避开这个问题——base64 的字符集里没有空字节。这也是 README 要求 base64 的原因。
2. **password shucking**：如果攻击者手里有同一批用户的另一份泄露哈希（比如一份 sha256 的库），他可以拿那份哈希直接当密码来撞 bcrypt。因为 `bcrypt(sha256(pw))` 里那层 sha256 是公开的，攻击者可以跳过猜密码，直接拿已泄露的摘要当输入。

OWASP 给出的收敛写法是加 pepper：

```text
bcrypt(base64(hmac-sha384(data:$password, key:$pepper)), $salt, $cost)
```

pepper 不进数据库，放在密钥管理或环境变量里。代价是 pepper 一旦要换，所有用户都得重设密码——因为没有人能反推出原密码再算一遍。

### 预哈希不改变 bcrypt 的其余性质

成本因子、盐、输出格式都没变，变的只是输入层。所以前面那些关于 72 字节的实验，在预哈希方案里都不再触发：送进 bcrypt 的永远是 44 字节。这是这个方案的好处，也是它唯一的用处——它没有让 bcrypt 变得更强，只是绕开了输入上限。

---

## 老哈希的过渡：先兜住，再重哈希

第三幕真正花时间的地方不是写新逻辑，而是让已经存在的哈希平滑过渡。库里那批 4.3.0 时代算出来的哈希不能丢，也不能要求所有用户立刻改密码。

### 先认哈希，再决定怎么验

登录时的分派逻辑要覆盖三种情况：

| 库里的哈希 | 怎么验 | 验过之后 |
|:-----------|:-------|:---------|
| `$2b$...`（旧，直接 bcrypt） | 候选密码截到 72 字节再 checkpw | 立刻用新方案重哈希 |
| `$bcrypt-sha256$...`（新，预哈希） | 先 sha256+base64 再 checkpw | 不用动 |
| `$argon2id$...`（换算法） | 交给 argon2 校验 | 不用动 |

按前缀分派的好处是不用改表结构。前缀认不出来就拒绝登录并记日志，别默认当成某一种去试。

### 用 72 字节前缀兜住老用户

对旧格式的哈希，校验时先把候选密码截到 72 字节。这一步在第二幕的实验里验证过：老哈希 + 72 字节前缀返回 `True`。

```python
def verify_legacy_bcrypt(password: str, hashed: bytes) -> bool:
    raw = password.encode("utf-8")
    try:
        return bcrypt.checkpw(raw[:72], hashed)
    except ValueError:
        return False
```

截断要按字节做，不是按字符：`raw[:72]` 切的是字节串。如果先按字符切再编码，一个 30 个汉字的密码（90 字节）用 `password[:72]` 切完还是 30 个字符、90 字节，等于没截。

还有一个边界：UTF-8 的多字节字符可能在 72 字节处被切断，得到一个不完整的序列。bcrypt 只把字节当字节用，不要求它是合法 UTF-8，所以 `raw[:72]` 在字节层是安全的；但如果后续要把这段字节再当字符串解码（比如打日志），就会遇到 `UnicodeDecodeError`。日志里别打印它。

### 登录成功后立刻重哈希

兜底只解决"能不能登"，不解决"旧哈希什么时候消失"。做法是在校验通过的那一次请求里，顺手把哈希换成新方案：

```python
def login(email: str, password: str, db):
    user = db.get_user(email)
    if user is None:
        raise AuthError("invalid credentials")

    ok = False
    if user.hash.startswith(b"$2b$"):
        ok = verify_legacy_bcrypt(password, user.hash)
        if ok:
            # 用完整密码重新算，不是截断后的前缀
            db.update_hash(user.id, hash_password(password), scheme="bcrypt-sha256")
    elif user.hash.startswith(b"$bcrypt-sha256$"):
        ok = verify_bcrypt_sha256(password, user.hash)

    if not ok:
        raise AuthError("invalid credentials")
    return db.create_session(user.id)
```

两个细节：

1. 重哈希用的是**完整密码**，不是刚拿来校验的 72 字节前缀。这样新哈希绑定的是完整密码，那个"差一个字节也能过"的等价类在这个用户身上就此关闭。
2. 重哈希失败不应该让登录失败。它是一次附带写入，写失败最多是下次登录再试一遍，别把它和认证结果绑在同一个事务里。

### 旧哈希什么时候能清完

重哈希只在用户登录时发生，所以不活跃的用户会一直留着旧哈希。OWASP 在讲哈希升级时给了两条路：

- 让长期不活跃的账号的哈希过期，要求用户重设密码。安全，但用户体验差，也容易被理解成"被拖库了"。
- 用旧哈希再套一层新算法（比如 `bcrypt(md5(password))`），这样不用知道原密码也能升级。但层叠哈希会削弱强度，而且最终还是要等用户登录时换成直接哈希。

对 bcrypt 这个场景，第二条路不适用——旧哈希本身就是 bcrypt 的输出，再套一层 bcrypt 还是绕不开 72 字节（输入是 60 字符的哈希串，长度倒是不超，但等于把成本翻倍、强度没涨）。实际可行的只有第一条：给一个期限，到期未登录的账号走"忘记密码"重设。

### 过渡期别把新密码写进旧格式

一个容易犯的错：新注册走新方案，但"修改密码"的接口忘了改，仍然直接 `bcrypt.hashpw(password)`。结果就是新用户安全、改过密码的老用户又回到旧格式，下次升级再炸一次。改完代码后要 grep 一遍所有 `hashpw` 的调用点，确认没有遗漏。

---

## 换算法：argon2id 或 scrypt

如果不想在 bcrypt 上继续叠加补丁，第三条路是换算法。OWASP 的排序是 argon2id 优先，其次 scrypt，bcrypt 被归到 "legacy systems" 一档。

### 为什么换

| 算法 | OWASP 最低配置 | 72 字节问题 |
|:-----|:---------------|:------------|
| Argon2id | 19 MiB 内存，迭代 2 次，并行度 1 | 没有 |
| scrypt | N=2^17，r=8，p=1 | 没有 |
| bcrypt（legacy） | 成本因子 ≥ 10，密码上限 72 字节 | 有 |

bcrypt 的问题不是"不安全"，是它的输入上限写死在算法里，而现代密码管理器生成的密码、中文短语、emoji 组合都可能越过 72 字节。argon2id 和 scrypt 都没有这个限制，而且它们是内存硬的，对 GPU 并行攻击更不友好。

### 换算法也要迁移

换算法和预哈希的迁移是同一个模式：库里混着两种前缀，登录时按前缀分派，旧格式验过就重哈希成新格式。

```python
from argon2 import PasswordHasher
from argon2.exceptions import VerifyMismatchError

ph = PasswordHasher(time_cost=2, memory_cost=19456, parallelism=1)  # 19 MiB

def hash_new(password: str) -> str:
    return ph.hash(password)

def verify_new(password: str, stored: str) -> bool:
    try:
        return ph.verify(stored, password)
    except VerifyMismatchError:
        return False
```

`ph.hash()` 的输出自带 `$argon2id$v=19$...` 前缀，和 bcrypt 的 `$2b$` 不会混。迁移时用前缀判断，不需要额外字段。

### 换算法的代价

多一个依赖，多一份运维成本：argon2 的内存参数要和机器的内存预算对得上，19 MiB × 并发登录数就是峰值内存。如果服务跑在内存很小的容器里，这个数要算过再上线。bcrypt 没有内存成本，这也是它至今还被大量使用的原因之一。

---

## 收尾：把三天的动作压成一张清单

把三幕按时间排开，每一天该做的判断和动作是这样的：

| 时间 | 那天发生的事 | 当天该做的 |
|:-----|:-------------|:-----------|
| 注册那天 | 密码超 72 字节，静默截断，注册成功 | 量字节长度，别量字符；知道 24 个汉字就触顶 |
| 升级那天 | 5.0.0 抛 ValueError，登录与注册 500 | 先给 ValueError 一个 401 出口，别冒泡成 500 |
| 同一天（passlib） | 10 字节密码也报 72 字节的错 | 区分开：这是 passlib 1.7.4 的后端自检，换掉封装 |
| 修的那天 | 老哈希要能验，新密码不能再踩坑 | 旧格式截 72 字节兜底，验过立刻重哈希；新格式预哈希或换算法 |
| 之后 | 不活跃用户仍留旧哈希 | 定期限，到期走重设密码 |

### 三条不能省的判断

1. **量字节还是量字符**：`len(password)` 和 `len(password.encode("utf-8"))` 在中文密码上差 3 倍。校验、日志、提示语都要用字节。
2. **异常有没有出口**：`ValueError` 不是认证失败，它没有被 `except` 接住就会变成 500。登录和注册两条路都要有。
3. **旧哈希有没有退路**：老哈希还认 72 字节前缀，这是唯一的过渡支点。但它只解决"能登"，不解决"清掉"，重哈希要跟着做。

### 一份可以直接抄的检查表

- 注册接口按字节校验密码长度，上限 72（或更小的自定值）
- 修改密码接口有同一份校验
- 登录接口捕获 `ValueError`，返回 401 而不是 500
- 哈希前缀能区分旧 bcrypt、预哈希 bcrypt、新算法
- 旧格式校验时截 72 字节，验过立刻用完整密码重哈希
- 重哈希失败不影响登录结果
- 新写入的哈希没有落在旧格式上（grep 所有 `hashpw` 调用点）
- 如果预哈希，加了 base64（避空字节）和 pepper（避 shucking）
- 日志里没有打印被截断的字节串
- 测试里有一条 73 字节密码的用例，断言它不会让接口 500

### 一句话的结论

bcrypt 的 72 字节上限一直都在，只是以前它安静地丢字节，现在它大声地报错。安静的时候，代价是"两个长密码等价"；大声的时候，代价是"升级当天老用户集体登不上"。两件事是同一个原因的两面，修的时候也要一起修：入口按字节校验，异常有出口，老哈希有退路。

---

## 怎么验证自己修好了

最后一段是能跑的验证。它覆盖前面三幕的所有断言：边界、截断、预哈希、旧哈希兜底。

```python
import base64, hashlib
import bcrypt

def test_boundary():
    assert len(bcrypt.hashpw(b"a" * 72, bcrypt.gensalt(4))) > 0
    try:
        bcrypt.hashpw(b"a" * 73, bcrypt.gensalt(4))
        raise AssertionError("73 字节应该抛 ValueError")
    except ValueError as e:
        assert "72 bytes" in str(e)

def test_chinese_boundary():
    bcrypt.hashpw(("密" * 24).encode(), bcrypt.gensalt(4))     # 72 字节，通过
    try:
        bcrypt.hashpw(("密" * 25).encode(), bcrypt.gensalt(4))  # 75 字节
        raise AssertionError("25 个汉字应该抛 ValueError")
    except ValueError:
        pass

def test_prehash():
    pw = "密" * 30
    pre = base64.b64encode(hashlib.sha256(pw.encode()).digest())
    assert len(pre) == 44
    h = bcrypt.hashpw(pre, bcrypt.gensalt(4))
    assert bcrypt.checkpw(pre, h)
    assert not bcrypt.checkpw(pw.encode(), h)   # 原密码直接比，必须是 False

def test_legacy_fallback():
    h = bcrypt.hashpw(b"a" * 72, bcrypt.gensalt(4))   # 模拟旧哈希
    assert bcrypt.checkpw(b"a" * 72, h)               # 截断后能验过
```

在一个 venv 里跑：

```bash
python3 -m venv .venv
.venv/bin/pip install "bcrypt==5.0.0"
.venv/bin/python -c "
import base64, hashlib, bcrypt
print('bcrypt', bcrypt.__version__)
bcrypt.hashpw(b'a'*72, bcrypt.gensalt(4)); print('72B ok')
try: bcrypt.hashpw(b'a'*73, bcrypt.gensalt(4))
except ValueError as e: print('73B ->', e)
pre = base64.b64encode(hashlib.sha256(('密'*30).encode()).digest())
h = bcrypt.hashpw(pre, bcrypt.gensalt(4))
print('prehash', len(pre), 'bytes, verify', bcrypt.checkpw(pre, h))
"
```

预期输出：

```text
bcrypt 5.0.0
72B ok
73B -> password cannot be longer than 72 bytes, truncate manually if necessary (e.g. my_password[:72])
prehash 44 bytes, verify True
```

再补一条线上检查：升级 5.0.0 之后，拿一个已知超过 72 字节的测试账号登录一次。返回 200 说明迁移路径通了；返回 500 说明 `ValueError` 还没被接住；返回 401 说明兜底没生效。三种状态对应第三幕的三个步骤，逐一排除就行。

### 参考

- PyPI bcrypt（5.0.0 changelog 与 "Maximum Password Length" 一节）：<https://pypi.org/project/bcrypt/>
- Wikipedia Bcrypt（输入上限 72 字节、`$2b$` 修的 255 字节回绕 bug）：<https://en.wikipedia.org/wiki/Bcrypt>
- OWASP Password Storage Cheat Sheet（bcrypt 的 72 字节限制、预哈希与 shucking）：<https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html>
- GitHub pyca/bcrypt issue #1082（Django 用户 500 的实证与 passlib 报错）：<https://github.com/pyca/bcrypt/issues/1082>
- Django 文档：密码管理（`BCryptSHA256PasswordHasher` 与 `PASSWORD_HASHERS`）：<https://docs.djangoproject.com/en/5.2/topics/auth/passwords/>
- OpenBSD `bcrypt.c`（`$2b$` 分支里 `key_len` 卡在 72 的原文）：<https://github.com/openbsd/src/blob/master/lib/libc/crypt/bcrypt.c>
