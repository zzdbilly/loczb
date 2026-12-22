---
title: "令牌放进 URL 就撤不回了 —— RFC 6750 写明在查询参数里带 access_token 是 SHOULD NOT：访问日志和代理缓存各存一份"
description: "把 access_token 放进查询参数，RFC 6750 §2.3 的措辞是 SHOULD NOT，RFC 9700 又把它收紧成 MUST NOT。本文把「令牌放进 URL 就撤不回了」拆成六条可检验的子命题，逐条判真伪：规范原文、撤销的作用点、副本落在哪里、授权码为什么不算反例、替代方案各自的代价，以及已经放出去之后的止损顺序。"
date: 2026-12-22 15:16:18
category: 安全
tags: ["OAuth", "HTTP", "安全", "日志"]
read_time: 12
slug: token-in-url-cannot-be-revoked
---

## 一句话拆成六道题

「令牌放进 URL 就撤不回了」这句话传播得很广，但它把三件不同的事压成了一件：规范到底怎么写、撤销在哪个环节生效、副本落在谁手里。三件事混在一起，结论就变成情绪；分开看，每一条都能自己查原文、自己推。

以下每条都标一个判定：**真**、**部分真**、**假**。判定的依据是 RFC 原文加协议本身的机制，不是谁的经验之谈。文中引用协议原文的地方标〔文档〕，并写出文档编号与章节号，方便直接翻。

先把六条子命题摆出来：

1. **规范只说了 SHOULD NOT，而且给了例外。** 那不是绝对禁令，原文附条件是「无法用请求头或请求体传输时」。
2. **「撤不回」指的是副本，不是令牌本身。** 令牌可以吊销；撤不回的是已经复制出去的那些字符串。
3. **副本具体落在访问日志、边缘日志、代理缓存、Referer、浏览器历史里。** 每一条都有前提和边界，不是一句「到处都漏」。
4. **授权码也在 query 里，所以把令牌放 query 没问题。** 这是最常见的反驳，答案是「设计」与「事故」的区别。
5. **总有不方便设请求头的场景，所以 URL 是没办法的办法。** 确实有这种场景，但每一种都有代价可算。
6. **已经放出去了，清掉日志就行。** 清日志通常做不到，能做的顺序是轮换、缩短有效期、审计。

要先把 bearer 这个词说清楚，后面所有推论都从它的定义来：

```text
RFC 6750 §1.2  Terminology

   Bearer Token
      A security token with the property that any party in possession of
      the token (a "bearer") can use the token in any way that any other
      party in possession of it can.  Using a bearer token does not
      require a bearer to prove possession of cryptographic key material
      (proof-of-possession).
```

〔文档〕RFC 6750 §1.2。

「任何持有者都能用，且不需要证明持有」——这一句就是全部问题的源头。它意味着令牌一旦被复制，复制件和原件等价；也意味着安全目标不在「令牌被看见」本身，而在「谁还能拿到它」。

---

## 命题一：规范说的不是「禁止」，是「除非别无办法才用」

### §2.3 的原文：SHOULD NOT 附了例外条件

叫它「安全问题」并不准确，它首先是**协议设计的取舍**：把凭据放进 URI，等于把它交给了 URI 会经过的每一个环节。

```text
RFC 6750 §2.3  URI Query Parameter

   Because of the security weaknesses associated with the URI method
   (see Section 5), including the high likelihood that the URL
   containing the access token will be logged, it SHOULD NOT be used
   unless it is impossible to transport the access token in the
   "Authorization" request header field or the HTTP request entity-body.
   Resource servers MAY support this method.
```

〔文档〕RFC 6750 §2.3。

注意两处措辞的精度。第一，它举的理由是「高概率会被写进日志」，这是对**承载介质**的判断，不是对某个具体攻击的判断；第二，它给的例外是「无法用 Authorization 头或请求体传输时」，属于**能力约束**，不是「嫌麻烦时」。

同一节还有一段给客户端和服务端的缓存约束，本身也说明作者知道 URL 会被缓存层处理：

```text
RFC 6750 §2.3

   Clients using the URI Query Parameter method SHOULD also send a
   Cache-Control header containing the "no-store" option.  Server
   success (2XX status) responses to these requests SHOULD contain a
   Cache-Control header with the "private" option.
```

〔文档〕RFC 6750 §2.3。

### §5.3 把它落成一条操作建议

安全考量一节的总结清单里，这条建议写得比 §2.3 更直白，把「为什么」也补全了：

```text
RFC 6750 §5.3  Summary of Recommendations

   Don't pass bearer tokens in page URLs:  Bearer tokens SHOULD NOT be
   passed in page URLs (for example, as query string parameters).
   Instead, bearer tokens SHOULD be passed in HTTP message headers or
   message bodies for which confidentiality measures are taken.
   Browsers, web servers, and other software may not adequately
   secure URLs in the browser history, web server logs, and other
   data structures.  If bearer tokens are passed in page URLs,
   attackers might be able to steal them from the history data, logs,
   or other unsecured locations.
```

〔文档〕RFC 6750 §5.3。

「may not adequately secure URLs in ... history, web server logs, and other data structures」——作者没有论证某个 CVE，而是指出一类结构性问题：**URL 在设计上就是要被记录、被展示、被复制的字符串**，日志和历史不是 bug，是功能。

### RFC 9700 把 SHOULD NOT 收紧成了 MUST NOT

2025 年发布的 OAuth 2.0 Security Best Current Practice 更新了 6750 的建议，在「浏览器历史」一节的应对措施里，措辞从 SHOULD NOT 变成了 MUST NOT：

```text
RFC 9700 §4.3.2  Access Token in Browser History

   An access token may end up in the browser history if a client or a
   website that already has a token deliberately navigates to a page
   like provider.com/get_user_profile?access_token=abcdef.  [RFC6750]
   discourages this practice and advises transferring tokens via a
   header, but in practice websites often pass access tokens in query
   parameters.
   ...
   Countermeasures:
   *  Clients MUST NOT pass access tokens in a URI query parameter in
      the way described in Section 2.3 of [RFC6750].
```

〔文档〕RFC 9700 §4.3.2（BCP 240，2025 年 1 月）。

这份文档同时更新 6749、6750、6819，说明写进 6750 时的「SHOULD NOT 加例外」在实践中没有拦住这种做法，只好升级为 MUST NOT；例外条件也被删掉了。

### 判定

**部分真。** 6750 说的是 SHOULD NOT，且自带「除非无法设置请求头」的例外；把它复述成「RFC 禁止这样做」是不准确的。但 RFC 9700 已经把它升级为对客户端的 MUST NOT，今天再按「只是个建议」处理，就是拿 2012 年的措辞挡 2025 年的最佳实践。更值得记住的其实是 6750 给的理由：它担心的不是某一次攻击，而是 URL 这个载体天然会被复制。

---

## 命题二：「撤不回」撤的是副本，不是令牌

### 撤销的作用点在验证方

先把机制摆清楚。资源服务器收到请求时，判断令牌是否有效只有两种实现路径。第一种是**交互式**的：拿令牌去查签发方、或者查自己的会话表。

```python
# 路径 A：引用型令牌 —— 每次请求都问一次「这张票还有效吗」
def authenticate_reference(token: str):
    row = db.fetch_one(
        "SELECT subject, scope, expires_at, revoked_at"
        " FROM access_tokens WHERE token_hash = ?",
        sha256(token),
    )
    if row is None or row.revoked_at is not None:
        raise Unauthorized("invalid_token")
    if row.expires_at < now():
        raise Unauthorized("invalid_token")
    return Principal(row.subject, row.scope)
```

第二种是**自包含**的：令牌本身带着签名和声明，验证方只用公钥验签，不问任何人。

```python
# 路径 B：自包含令牌 —— 验签即通过，除非另外查一张吊销表
def authenticate_jwt(token: str):
    claims = verify_signature(token, public_key)   # 只看签名和 exp
    if claims["exp"] < now():
        raise Unauthorized("invalid_token")
    # 到这一步就放行了；吊销列表是额外的一层，不是默认的一层
    return Principal(claims["sub"], claims["scope"])
```

这两条路径决定了「撤销」这个词在系统里的**落点**：它落在验证方的一次判断上——查库、查黑名单、或者干脆不查。令牌本身没有被「收回」这个动作，它是服务器手里的一行状态。

### 副本为什么不经过验证方

令牌被吊销之后，签发方把那一行状态改成 `revoked_at = now()`。这一步对**之后带着同一个字符串来请求的人**生效——验证方查到了那一行，拒绝。

但对已经存在于别处的副本，这一步什么也没做：

```text
令牌原件        验证方 -> 查库 -> 吊销后拒绝          ✅ 生效
副本 1  访问日志 验证方 -> 不再读取                   ❌ 没有变化
副本 2  CDN 缓存 验证方 -> 不再读取                   ❌ 没有变化
副本 3  浏览器历史 验证方 -> 不再读取                 ❌ 没有变化
副本 4  截图/分享 验证方 -> 不再读取                  ❌ 没有变化
```

副本之所以「撤不回」，不是因为它不能被删，而是因为**它是一个静态字符串，不会主动来找验证方**。它躺在日志文件里、缓存键里、浏览器的历史数据库里，等待某个拥有它的人把它拿出来用。而一旦被拿出来用，它会不会被拒绝，取决于**那个**验证方是否查了同一张吊销表。

这就是为什么单靠撤销不够：一个系统里常有多个验证方——新版本服务、还没下线的旧实例、离线校验的批处理、把 JWT 放在边缘校验的网关。每个验证方各自决定查不查、缓存多久。签发方改了状态，不等于所有验证方同时改。

### 两种令牌实现的分野

把这个机制套回两种令牌，结论不一样：

- **引用型（不透明字符串）**：令牌本身就是一把钥匙，验证方每次都要查状态。撤销天然存在，代价是每次请求多一次查询（通常加索引、或者用内存表 + 发布订阅）。
- **自包含（JWT 类）**：令牌自带声明，验证方只验签。撤销天然**不存在**，想撤销就得额外加一张吊销表或短 TTL 的缓存黑名单，而一旦加了，就退回到「每次要查」的代价。

顺带说一个常见误解：**「有效期短」不是撤销**。有效期内它一直有效；缩短 TTL 只能把窗口压小，不能把已经复制出去的副本作废。RFC 6750 §5.3 对短命令牌的定位也写得很清楚——它是「reduce the impact」（减轻影响），不是「prevent」（阻止）：

```text
RFC 6750 §5.3

   Issue short-lived bearer tokens:  Token servers SHOULD issue
   short-lived (one hour or less) bearer tokens, particularly when
   issuing tokens to clients that run within a web browser or other
   environments where information leakage may occur.  Using
   short-lived bearer tokens can reduce the impact of them being
   leaked.
```

〔文档〕RFC 6750 §5.3。

### 判定

**基本真，但要改写表述。** 准确的说法不是「令牌撤不回」（引用型令牌当然撤得回），而是：**吊销只能阻止「之后的验证」，无法收回「已经被复制的字符串」；而一份副本是否仍然可用，取决于每一个可能验证它的服务是否都查同一张吊销表。** 系统里验证方越多、缓存越久，这句话越接近字面意义上的「撤不回」。

---

## 命题三：副本到底落在哪儿

这一段最容易写成一刀切的「到处都漏」。实际每一处都要看前提：什么日志格式、什么缓存策略、什么浏览器策略。逐项说。

### 访问日志：默认的 nginx 日志格式里，query 就在行内

nginx 的 `combined` 格式里，`$request` 是完整请求行，包含查询字符串；不写 `log_format` 时默认就是它：

```nginx
# nginx 默认格式（等价写法）
log_format combined '$remote_addr - $remote_user [$time_local] '
                    '"$request" $status $body_bytes_sent '
                    '"$http_referer" "$http_user_agent"';
access_log /var/log/nginx/access.log combined;
```

于是日志里会出现这样一行（令牌用占位符）：

```text
203.0.113.7 - - [22/Dec/2026:10:04:11 +0800] "GET /api/me?access_token=eyJhbGciOiJIUzI1NiJ9.EXAMPLE.PAYLOAD HTTP/1.1" 200 412 "-" "Mozilla/5.0 (X11; Linux x86_64)"
```

〔示例〕IP 与令牌均为占位。

只要 `$request` 进了格式，查询参数就原样落盘。对比之下，`$uri` 是**解码后、不含查询字符串**的路径；把日志格式换成 `$uri` 就能让这一行不再带令牌：

```nginx
# 只记路径，不记 query：成本是排查问题时看不到参数
log_format noparams '$remote_addr - $remote_user [$time_local] '
                    '"$request_method $uri $server_protocol" $status $body_bytes_sent '
                    '"$http_referer" "$http_user_agent"';
access_log /var/log/nginx/access.log noparams;
```

代价要说清楚：日志里没有 query，排障、审计、风控就少了一维信息；而且这只解决**这一处**的日志，不解决网关、APM、CDN、浏览器。

还有两个容易漏的落点：**错误日志**（4xx 的请求行同样可能进 error.log，取决于配置）和**反向代理的审计日志**（网关、WAF、API 网关往往单独记一份完整 URL，且默认保留更久）。

### 边缘日志、APM 与错误上报：默认行为各不相同

这一层不能一概而论，取决于组件的配置。常见的三类：

1. **CDN / 边缘访问日志**：和 nginx 同理，记录的是收到的请求行，默认含 query。有些 CDN 提供「日志字段裁剪」，需要在控制台显式关掉 query。
2. **APM 与链路追踪**：事务名、HTTP span 的 `url.full` 属性通常取完整 URL。是否脱敏由 SDK 的 `send_default_pii`、`url_sanitizer` 一类开关决定，默认值因 SDK 而异。
3. **错误上报（Sentry 一类）**：事件里带 `request.url`，以及面包屑里的请求地址；同样取决于脱敏规则。

这一层的特点是**数据会被复制到第三方**：日志采集器发出去之后，你本地删了文件，对方那套系统里还有一份。

```json
{
  "time": "2026-12-22T10:04:11+08:00",
  "method": "GET",
  "url": "https://api.example.com/v1/orders?access_token=EXAMPLE_TOKEN",
  "status": 200,
  "trace_id": "4bf92f3577b34da6",
  "service": "orders-api"
}
```

〔示例〕中性占位域名与令牌；是否出现这一行，取决于该 APM 组件有没有开启 URL 脱敏。

### 代理缓存：缓存键里就带着 URI

RFC 9111 规定缓存能不能复用一条已存响应，第一条就是目标 URI 必须匹配：

```text
RFC 9111 §4  Constructing Responses from Caches

   When presented with a request, a cache MUST NOT reuse a stored
   response unless:
   *  the presented target URI (Section 7.1 of [HTTP]) and that of the
      stored response match, and
   *  the request method associated with the stored response allows it
      to be used for the presented request, and
   *  request header fields nominated by the stored response (if any)
      match those presented (see Section 4.1), ...
```

〔文档〕RFC 9111 §4。

目标 URI 包含查询部分，所以「带上令牌的 URL」本身就成了缓存键的一部分，随键一起被存下来：

```text
缓存键（共享缓存）
  GET https://api.example.com/v1/orders?access_token=EXAMPLE_TOKEN
  └─ 存在共享缓存的 key 表里；命中时整条 URL 也会被日志/调试接口打出来
```

这里要把边界说准，不能夸大：**缓存键不同，别的用户拿不到你的响应**。带着另一个令牌的请求是另一个键，缓存不会把 A 的响应发给 B。真正的风险有三条：

1. **令牌被持久化**在缓存层：键表、访问日志、缓存命中报告、调试端点。运维、调试、第三方 CDN 都能看到。
2. **共享缓存默认信任「带 query 的 GET」是普通匿名请求**。RFC 9111 §3.5 对带 `Authorization` 头的请求有额外保护：共享缓存默认不能拿它去满足后续请求，除非响应显式允许（`public`、`s-maxage`、`must-revalidate`）。而令牌放在 query 里时，请求**看起来就是一个普通 GET**，这层保护不存在。

```text
RFC 9111 §3.5  Storing Responses to Authenticated Requests

   A shared cache MUST NOT use a cached response to a request with an
   Authorization header field (Section 11.6.2 of [HTTP]) to satisfy any
   subsequent request unless the response contains a Cache-Control field
   with a response directive (Section 5.2.2) that allows it to be stored
   by a shared cache, and the cache conforms to the requirements of that
   directive for that response.
```

〔文档〕RFC 9111 §3.5。

3. **响应若被标成可共享缓存**（`Cache-Control: public`），那份响应体就会按这个带令牌的键存下来；而它是否还会被别的路径复用，取决于 Vary 与缓存策略，不是你在应用层能一眼看全的。

### Referer：默认只给 origin，但不是永远

现代浏览器的默认 Referrer-Policy 是 `strict-origin-when-cross-origin`：跨源请求只发送 origin（`https://host`，不含路径和 query），同源请求发送完整 URL。Chromium 系自 2020 年（Chrome 85）起把这个值设为默认，Firefox 在 2021 年（87）跟进。所以「现在默认会把完整 URL 甩给第三方」是不准确的。

但下面这些情况仍然会把完整 URL 带出去：

```http
# 1) 同源请求：完整 URL（含 query）会出现在 Referer 里
GET /static/app.js HTTP/1.1
Referer: https://app.example.com/dashboard?access_token=EXAMPLE_TOKEN

# 2) 页面自己把策略放宽了：unsafe-url 或 no-referrer-when-downgrade
Referrer-Policy: unsafe-url

# 3) 老页面、邮件模板、内嵌页仍可能带 no-referrer-when-downgrade
Referrer-Policy: no-referrer-when-downgrade
```

还有一种容易被忽略的情况：**同源跳转**。页面从 `/dashboard?access_token=...` 跳到同源的 `/help`，同源请求按默认策略发送完整 URL，于是令牌进了目标页面的访问日志——哪怕你没请求任何第三方。RFC 9700 列出的泄漏前提是「页面里有攻击者控制的链接且用户点了，或者页面嵌了第三方内容（iframe 广告、图片等）」：

```text
RFC 9700 §4.2.1  Leakage from the OAuth Client

   Leakage from the OAuth client requires that the client, as a result
   of a successful authorization request, renders a page that
   *  contains links to other pages under the attacker's control and a
      user clicks on such a link, or
   *  includes third-party content (advertisements in iframes, images,
      etc.), for example, if the page contains user-generated content
      (blog).

   As soon as the browser navigates to the attacker's page or loads the
   third-party content, the attacker receives the authorization response
   URL and can extract code or state (and potentially access_token).
```

〔文档〕RFC 9700 §4.2.1。

对应的缓解措施也在 RFC 9700 §4.2.4：`Referrer-Policy: no-referrer` 可以完全抑制 Referer，或者「把响应类型换成授权码」——注意这是从根上不让令牌出现在 URL 里。

### 浏览器历史、书签、分享链接与截图

这一类没有策略可以关：URL 是用户界面的一部分。

```text
# 浏览器历史库（SQLite，示例查询；路径因平台而异）
sqlite3 History "SELECT url, last_visit_time FROM urls WHERE url LIKE '%access_token=%';"

# 可能命中：
# https://app.example.com/callback?access_token=EXAMPLE_TOKEN
# https://app.example.com/embed#access_token=EXAMPLE_TOKEN
```

〔示例〕查询语句与命中内容均为示意。

副本会顺着它所在的载体继续扩散：账号同步把历史传到别的设备、剪贴板里的链接被贴进群聊、书签被整理进共享文件夹、标签页被随手截图、浏览器扩展请求了 `history` 权限、崩溃转储里带上当前 URL。

fragment（`#` 后面的部分）不发往服务器，所以不会进访问日志——但**会进历史和地址栏**。RFC 9700 §4.3.2 专门点了这条：implicit grant 返回的 `...#access_token=...` 会以重定向结果的形式留在历史里。所以「放 fragment 就不进日志了」这个说法只对了一半：不进日志，不等于不进浏览器和后续的同步、复制。

### 判定

**真，但要逐项加前提。** 访问日志默认含 query（取决于 log_format）；边缘日志、APM、错误上报取决于脱敏配置；共享缓存不把响应给别的令牌，但会把令牌存进键表，而且 query 令牌绕过了 Authorization 头那层默认的缓存保护；Referer 在默认策略下跨源只给 origin，同源仍给完整 URL，旧策略和同源跳转会放大；浏览器历史一类副本没有开关。加起来，副本的数量至少是「日志一份、缓存键一份、浏览器一份」，且各自有独立的留存期。

---

## 命题四：授权码也在 query，为什么那是设计

### RFC 6749 给授权码上了三道约束

授权码确实放在重定向 URI 的查询部分：

```text
RFC 6749 §4.1.2  Authorization Response

   ... and delivers it to the client by adding the following parameters
   to the query component of the redirection URI using the
   "application/x-www-form-urlencoded" format, per Appendix B:

   code
      REQUIRED.  The authorization code generated by the authorization
      server.  The authorization code MUST expire shortly after it is
      issued to mitigate the risk of leaks.  A maximum authorization
      code lifetime of 10 minutes is RECOMMENDED.  The client MUST NOT
      use the authorization code more than once.  If an authorization
      code is used more than once, the authorization server MUST deny
      the request and SHOULD revoke (when possible) all tokens previously
      issued based on that authorization code.  The authorization code
      is bound to the client identifier and redirection URI.
```

〔文档〕RFC 6749 §4.1.2。

把这段拆成约束，一共三条，加上一条兑换要求：

| 约束 | 内容 | 效果 |
|:-----|:-----|:-----|
| 短命 | RECOMMENDED 最大 10 分钟 | 泄漏窗口被压到分钟级 |
| 单次 | 客户端 MUST NOT 用超过一次；重复使用 MUST 拒绝并 SHOULD 吊销已发令牌 | 只能用一次，用过即废 |
| 绑定 | 绑定 client_id 与 redirection URI | 偷到的人不能换个客户端去换 |
| 兑换要认证 | 公共客户端走 PKCE，机密客户端要 client 认证 | 光有 code 换不到令牌 |

用一张图把它写成请求：

```http
# 第一步：浏览器收到 302，code 在 Location 的 query 里
HTTP/1.1 302 Found
Location: https://client.example.com/cb?code=EXAMPLE_CODE&state=xyz

# 第二步：客户端拿 code 到 token 端点换令牌；code 在这里被消费掉
POST /oauth/token HTTP/1.1
Host: auth.example.com
Content-Type: application/x-www-form-urlencoded

grant_type=authorization_code&code=EXAMPLE_CODE&redirect_uri=https%3A%2F%2Fclient.example.com%2Fcb
```

〔示例〕占位值。注意 code 只在这一步出现一次，且这一步是客户端到授权服务器的直接请求，不经过浏览器地址栏。

### PKCE 绑的是发起方

公共客户端没法保管 client secret，所以 PKCE 用一次性的 `code_verifier` 把授权请求和换令牌的请求绑在一起：

```bash
# 发起前生成 verifier，发送它的 S256 摘要；兑换时出示原值
verifier=$(openssl rand -base64 32 | tr -d '=+/' | cut -c1-43)
challenge=$(printf '%s' "$verifier" | openssl dgst -sha256 -binary | openssl base64 | tr '+/' '-_' | tr -d '=')

# 授权请求里带 challenge，code 泄漏了也换不出令牌
#   &code_challenge=$challenge&code_challenge_method=S256
# 换令牌时带 verifier：
#   grant_type=authorization_code&code=...&code_verifier=$verifier
```

〔示例〕命令仅示意派生关系，`code_verifier` 的生成规则见 RFC 7636 §4.1。

RFC 7636 的摘要说得很清楚，它针对的是「授权码拦截」：公共客户端的授权码被截获后，攻击者直接去换令牌。PKCE 让「截获 code」变成「截获一个没有 verifier 就用不了的字符串」。RFC 9700 则把它提到了 MUST：公共客户端 MUST 使用 PKCE，授权服务器 MUST 支持 PKCE。

### 授权码泄漏了也疼，但疼法不同

不要把授权码说成安全：它会泄漏，也会被抢先用。RFC 9700 §4.2.4 明确写了这个边界——若攻击者在合法客户端之前兑换，单次使用挡不住，所以 6749 才要求「重复兑换时吊销此前签发过的所有令牌」。

区别在于**后果的形态**：

- 授权码泄漏，攻击者需要**在 10 分钟内、带着正确的 client 身份/verifier、到 token 端点**去换一次；而且换来的访问令牌有独立有效期；一旦出现第二次兑换，可以触发吊销。
- access_token 泄漏，攻击者只需要**把字符串贴到任何一个能调用的接口上**；它本身就是要来用的凭据，没有「兑换」这一步可以拦截。

### fragment 那一支：不进日志，不等于安全

implicit grant 把 access_token 放在 `#` 后面，浏览器不会把它发给服务器，所以不会出现在访问日志里。这是设计者当年的考虑之一，但 RFC 9700 已经明确不推荐：

```text
RFC 9700 §2.1.2  Implicit Grant

   In order to avoid these issues, clients SHOULD NOT use the implicit
   grant (response type token) or other response types issuing access
   tokens in the authorization response, unless access token injection
   in the authorization response is prevented and the aforementioned
   token leakage vectors are mitigated.
```

〔文档〕RFC 9700 §2.1.2。

原因是 fragment 躲开了日志，却没躲开历史、同步、前端脚本、Referer 实现缺陷——RFC 9700 §4.3.2 的标题就是「Access Token in Browser History」。

### 判定

**假。** 授权码在 query 里是**有止损设计的接口**：短命、一次性、绑定客户端、再加 PKCE；它是「设计好的、会被看见的凭据」。access_token 在 query 里是**没有止损设计的事故**：长期可重放、任何验证方都能直接用、没有兑换环节可以拦。把两者类比成同一件事，等于把「有有效期和一次性检查的兑换券」和「已经盖了章的付款凭证」说成一样。

---

## 命题五：正确做法，以及每一步的代价

### 首选：Authorization 头

```http
GET /api/me HTTP/1.1
Host: api.example.com
Authorization: Bearer EXAMPLE_TOKEN
```

代价要说全：

- **浏览器直接导航、下载、`EventSource`、`WebSocket` 都设不了这个头**。`window.open`、`<a href>`、`<img src>`、`<script src>` 都不行。
- **跨源会触发预检**：`Authorization` 不是 CORS 安全列表头，带它的跨源请求要先过 `OPTIONS`。同源没这个问题。
- **令牌不能从静态文件里读**。为了刷新页面还能用，常见做法是放内存 + 刷新时用 refresh token 换新的（或走一遍静默认证）。放 `sessionStorage` 会多一处可被 XSS 读取的地方。

```javascript
// 前端：令牌放内存，按需带上头
let accessToken = null;   // 页面刷新即丢；刷新时用 cookie 里的 refresh / 静默登录换新

async function api(path, init = {}) {
  const res = await fetch(path, {
    ...init,
    headers: {
      ...(init.headers || {}),
      Authorization: `Bearer ${accessToken}`,
    },
    credentials: "same-origin",
  });
  if (!res.ok) throw new Error(res.statusText);
  return res.json();
}
```

### EventSource：浏览器不给它设自定义头

`new EventSource(url)` 没有 headers 参数。三条路：

**路 1：一次性短期票据**。先用带 `Authorization` 的普通请求换一张票据，再把票据放进 SSE 的 URL。票据的设计要点是：单次、短命（秒级到分钟级）、只够订阅、服务端可查状态。

```javascript
// 1) 用 Authorization 头换一张一次性 SSE 票据
const { ticket } = await api("/api/sse-ticket", { method: "POST" });

// 2) 票据进 URL；它只能用来订阅，不能用来调任何业务接口
const es = new EventSource(
  `/api/events/stream?ticket=${encodeURIComponent(ticket)}`,
  { withCredentials: true }
);
es.onmessage = (ev) => console.log(ev.data);
```

```python
# 服务端：票据表（单次、短命、限定用途）
def issue_ticket(user_id: str) -> str:
    ticket = secrets.token_urlsafe(32)
    cache.setex(f"sse:{sha256(ticket)}", 60, {"user_id": user_id, "uses": 1})
    return ticket

def consume_ticket(ticket: str):
    key = f"sse:{sha256(ticket)}"
    # get-and-delete 必须是原子的；否则并发下会被用两次
    data = cache.getdel(key)
    if data is None:
        raise Unauthorized("invalid_ticket")
    return data["user_id"]
```

代价：多了一次往返、服务端多了一张状态表；票据仍然进日志，所以有效期要短到「被读到也来不及」；用 `getdel` 保证单次，否则并发下能重放。

**路 2：cookie**。同源 EventSource 会自动带 cookie（`withCredentials: true`）。代价见下一节。

**路 3：不用 `EventSource`，用 `fetch` + `ReadableStream` 自己解析 SSE**。好处是能带 `Authorization` 头；代价是多写一个解析器，要处理重连和 `Last-Event-ID`。

```javascript
// fetch 流：能设 Authorization，代价是自己实现重连与 Last-Event-ID
async function subscribe(path, onEvent) {
  const res = await fetch(path, {
    headers: { Authorization: `Bearer ${accessToken}`, Accept: "text/event-stream" },
  });
  const reader = res.body.pipeThrough(new TextDecoderStream()).getReader();
  let buf = "";
  for (;;) {
    const { value, done } = await reader.read();
    if (done) break;
    buf += value;
    const frames = buf.split("\n\n");
    buf = frames.pop() || "";
    for (const f of frames) onEvent(f);
  }
}
```

### WebSocket：握手也是浏览器发的，同样设不了头

浏览器 `WebSocket` API 只允许传子协议名。四条路，按推荐顺序：

1. **一次性票据放在 URL**：同 EventSource 路 1，握手前换票，票短命单次。
2. **子协议字段传票**：`Sec-WebSocket-Protocol` 是请求头、不是 URL；但服务端必须回显选中的子协议，且代理/日志可能记录它。

```javascript
// 子协议传票：不进 URL，但会进代理的 header 日志（如果代理记 header）
const ws = new WebSocket("wss://ws.example.com/socket", ["bearer", ticket]);
ws.onopen = () => ws.send(JSON.stringify({ type: "subscribe", channel: "orders" }));
```

3. **cookie**：握手时浏览器会带同源 cookie；跨站要过 `SameSite` 与 `Origin` 校验。
4. **连上后第一条消息发令牌**：URL 干净，代价是服务端要接受「未认证连接」并设一个很短的认证超时、超时即断，同时限流防刷。

```text
# 服务端处理要点（伪码）
on connect:  # 不给任何数据，不加入任何房间
    set_timer(5s, close_if_unauthenticated)
on first_message:
    require(msg.type == "auth") and verify_bearer(msg.token)
    if ok: bind_session(); cancel_timer()
    else: close(4401)
```

### Cookie 的边界

如果令牌必须靠浏览器自动携带，cookie 是比 URL 更受控的载体，但不是免费的午餐：

```http
Set-Cookie: session=EXAMPLE_SESSION; Path=/; Secure; HttpOnly; SameSite=Lax; Max-Age=1800
```

- `HttpOnly` 只防**脚本读取**，不防**脚本代发请求**——XSS 仍然可以用这个 cookie 调接口。
- `SameSite` 防跨站携带，但 `SameSite=Lax` 在顶层 GET 导航时仍会带，写操作要配合 CSRF token 或 `Origin` 校验。
- RFC 6750 §5.3 对 bearer token 放 cookie 的措辞是 MUST NOT 存进「可以明文发送的 cookie」（cookie 默认就是明文发送），允许存的前提是采取 CSRF 防护：

```text
RFC 6750 §5.3

   Don't store bearer tokens in cookies:  Implementations MUST NOT store
   bearer tokens within cookies that can be sent in the clear (which
   is the default transmission mode for cookies).  Implementations
   that do store bearer tokens in cookies MUST take precautions
   against cross-site request forgery.
```

〔文档〕RFC 6750 §5.3。

- cookie 仍然可能进日志？一般不会进访问日志（在头里，不在请求行），但会被代理、WAF、APM 的 header 采样记录，且会被浏览器带到 `Path` 下的所有请求。

### 页面跳转与文件下载：短期票据替代长期令牌

`<a href>` 下载、`window.open` 打开报表、把链接发到邮件里，都需要 URL。做法与 SSE 票据同构：用 `Authorization` 换一张一次性、短命、限定资源的票据，URL 里只放票据。代价是服务端要存票据、要处理过期；好处是就算链接被转发，也已经过期或用过。

### 令牌本身的约束：把「泄漏即失守」降级

不管令牌放在哪，都可以让「拿到令牌」不等于「能一直用」：

- **sender-constrained**（RFC 9449 DPoP、RFC 8705 mTLS）：验证方要求出示与令牌绑定的密钥证明，泄漏的字符串单独没用。
- **audience 限制**：令牌只对指定资源服务器有效；RFC 9700 §2.3 对这点用的是 SHOULD。
- **scope 最小化**：只给这次要做的事的权限。

代价是客户端要改、网关要支持、库要跟上——不是改一行配置的事，这也是为什么它在很多存量系统里只停在「建议」。

### 判定

**假（但有前提）。** 「设不了头所以只能放 URL」在 EventSource、WebSocket、直接导航这三类场景里确实成立；但它能推出的是「换一种更窄的凭据」，不是「把长期令牌放进去」。每一类都有可算的替代方案，代价各不相同：多一次往返、多一张状态表、多一个解析器、多一层 CSRF 防护、或者客户端升级。

---

## 命题六：已经放出去了怎么办

### 有效动作按顺序：先吊销，再缩短，再清，再审计

如果确认 URL 里的令牌已经暴露（发到了群里、写进了工单、进了外部日志），顺序应当是：

1. **吊销**：引用型令牌改状态；自包含令牌进吊销表，或者把该类令牌全部作废重签。
2. **轮换**：把同一用户的 refresh token / 会话一起作废，强制重新认证。只吊销一个 access token，如果 refresh token 也一起泄了，等于没做。
3. **缩短**：把新令牌的 TTL 压到分钟级，在确认干净的窗口内用短期预算观察。
4. **清可达副本**：你控制的日志、CDN 缓存、工单附件、聊天消息——能做就做，但要知道这不能回溯。
5. **审计**：查这份令牌在暴露窗口内被用在哪些 IP、哪些接口、有没有越权。

```bash
# 吊销 + 强制重认证：状态在签发方，一步到位
curl -X POST https://auth.example.com/oauth/revoke \
  -H "Authorization: Bearer $ADMIN_TOKEN" \
  -d "token=EXAMPLE_TOKEN&token_type_hint=access_token"

# 把该用户的会话一并作废（示例：按 subject 失效）
curl -X POST https://auth.example.com/admin/users/12345/logout-all \
  -H "Authorization: Bearer $ADMIN_TOKEN"
```

〔示例〕端点与路径为中性占位，具体以所用授权服务器为准。

### 「清日志」为什么往往做不到

因为日志不是一份，是一棵树上的许多份，且各自有留存：

| 副本位置 | 你能否删 | 通常拦在哪儿 |
|:-----|:-----|:-----|
| 本机 access.log | 能 | 但删了也影响不了已采集出去的 |
| 采集器 / 日志平台 | 能（走流程） | 冷存、备份、快照不是同一份 |
| 对象存储归档 | 有时 | 合规保留、WORM 不可删 |
| 第三方 APM / 错误上报 | 一般不能 | 对方保留期与导出副本 |
| CDN 边缘日志 | 有时 | 对方已落盘，字段裁剪只对新日志生效 |
| 已经被人读过的日志 | 不能 | 读过就是读过 |

还有一层：**删除不等于失效**。凭据被读到过，就只能按已泄漏处理。仓库历史也是同理——把令牌从 git 历史里重写掉，不影响已经克隆的副本、也不影响托管方的缓存对象；这件事的教训就是「先轮换，再清理历史」，反过来做没有意义。

### CDN 缓存清理本身，也会带着令牌发一次请求

按 URL 清理缓存时，那个 URL 就是带令牌的那一条；请求会进 CDN 的 API 审计日志、也可能进你自己的脚本日志：

```bash
# 按 URL 清理：注意这行命令本身就把令牌写进了 shell 历史和 API 日志
curl -X POST "https://api.cdn.example.com/v1/purge" \
  -H "Authorization: Bearer $CDN_API_TOKEN" \
  -H "Content-Type: application/json" \
  --data '{"urls":["https://api.example.com/v1/orders?access_token=EXAMPLE_TOKEN"]}'
```

〔示例〕占位端点。清理仍然要做，但要意识到：做这件事的同时又多了一份副本；能用通配符或按路径清理就别把完整 URL 写进命令。

### 撤销之后的残留

即便吊销做完了，下面这些残留在验证方一致之前都还有效：

- **验证缓存**：有的网关会把「有效」的验签结果缓存几十秒到几分钟，吊销后仍可能放行。
- **多验证方**：旧实例、离线批处理、边缘校验各自决定查不查吊销表。
- **已缓存的响应**：如果当时响应是 `public` 可缓存的，缓存层拿着带令牌键的副本，缓存表里的键依然在。
- **已经用掉的权限**：泄漏窗口内令牌做过什么，是审计要回答的，不是吊销能撤销的。

### 判定

**假。** 「清日志」是最弱的一步：多数副本不在你手里，能删的也多半有备份和第三方留存。真正有效的是先让令牌不可用（吊销）、再让同族令牌失效（轮换）、再缩短窗口（TTL），清理和审计是配套动作，不是解决方案。

---

## 一张表把六条命题钉住

| # | 命题 | 判定 | 依据（文档 / 机制） |
|:--|:-----|:-----|:-----|
| 1 | RFC 禁止在查询参数里放令牌 | 部分真 | RFC 6750 §2.3、§5.3 是 SHOULD NOT 且带例外；RFC 9700 §4.3.2 收紧为 MUST NOT |
| 2 | 令牌放进 URL 就撤不回 | 基本真，需改述 | 吊销只作用于验证方的判断；副本不经过验证方，多验证方不一致 |
| 3 | 副本落在各处 | 真，逐项有前提 | 访问日志（`$request`）、边缘/APM、代理缓存键（RFC 9111 §4）、Referer（默认跨源只给 origin）、浏览器历史 |
| 4 | 授权码也在 query，所以没问题 | 假 | RFC 6749 §4.1.2 短命 + 单次 + 绑定；RFC 7636 PKCE；有止损设计 vs 无 |
| 5 | 有些场景只能放 URL | 假 | 有替代：票据、cookie、子协议、fetch 流；每种有代价，但不是长期令牌 |
| 6 | 放出去后清日志就行 | 假 | 副本在第三方与冷存，删不掉；有效顺序是吊销→轮换→缩短→清理→审计 |

### 三条可以拿去自检的问题

1. 这个字符串**如果出现在日志里**，读到它的人能用它做什么？能做的那件事，就是泄漏后的爆炸半径。
2. 它**能活多久**？如果它是自包含的，吊销靠什么生效——有没有一张所有验证方都查的表？
3. 这个 URL **会被谁看见**？浏览器地址栏、历史、代理、缓存、截图、转发，每一处都要有答案。

---

## 收束：能被引用的那一句

> 令牌能不能撤，取决于它有没有被复制；副本能不能用，取决于每一个验证方是否都查同一张吊销表。把 access_token 放进 URL，等于默认所有读日志、读缓存、读浏览器历史的人，都成了你的验证方。

所以「令牌放进 URL 就撤不回了」这句话，严格说并不精确——令牌撤得回，撤不回的是副本。但把它当作一句工程判据使用是合适的：**URL 不是传输通道，它是一个会被记录、被缓存、被收藏、被转发的字符串。** RFC 6750 在 2012 年写的是 SHOULD NOT 加例外，RFC 9700 在 2025 年把它改成了 MUST NOT——中间这十几年，就是这句话被反复验证的过程。
