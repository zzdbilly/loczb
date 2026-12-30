---
title: "不加 __Host- 前缀，子域就能替你写会话 cookie —— 子域可塞同名 cookie；前缀强制 Secure、Path=/、无 Domain"
description: "cookie 没有「谁写的」字段，子域发一条 Domain=父域的 Set-Cookie 就能替主域写会话 cookie；浏览器按路径长度和创建时间给同名 cookie 排序，服务器框架取哪条不由你定。__Host- 前缀把「谁能写」写进名字：必须 Secure、Path=/、无 Domain。按 MDN 与 RFC 6265bis 原文拆开两层门、迁移步骤与边界。"
date: 2026-12-30 15:22:45
category: 安全
tags: ["Cookie", "会话安全", "HTTP", "子域"]
read_time: 13
slug: host-cookie-prefix-subdomain
---

## 两层门，中间夹着一个洞

一个站点把会话 token 放进 cookie，浏览器每次请求自动带上。直觉上，能到服务器手里的只有站点自己签发的那个值。实际链路里有两个决策点，中间还夹着一个没有名字的洞。第一个决策点在浏览器存 cookie 的时候：这条 Set-Cookie 能不能进 cookie store、存成 host-only 还是父域作用域。第二个决策点在服务器读 cookie 的时候：一个 Cookie 头里出现两条同名 cookie，框架取哪一条。

洞在两者之间。cookie 没有「谁设的」这个字段，只有 domain 和 path。[MDN 的 Set-Cookie 页面](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Set-Cookie)对 Domain 属性的说明是：它的值可以是发 Set-Cookie 的那个服务器自己的域名，也可以是它的父域。于是 sub.example.com 发一条 `Domain=example.com` 的 cookie，浏览器会把它存成 example.com 的 cookie，之后 example.com 以及所有子域（包括 app.example.com）的请求都会带上它。

先把这个洞说清楚，再看两层门各自挡什么、为什么只靠服务器那一层守不住，最后是迁移、自查和边界。文中所有代码块与行为描述都是按规范原文做的示例与推演，没有在本地起服务跑过；标了「示例」的地方，不要当成实测结果。

### 第一层门：存的时候

浏览器收到 Set-Cookie 后走 [RFC 6265bis](https://datatracker.ietf.org/doc/html/draft-ietf-httpbis-rfc6265bis) 第 5.7 节的存储模型：解析属性、检查 domain 是否匹配请求 host、检查 Secure、检查前缀，任何一步不过就整条忽略。`__Host-` 前缀的检查就在这里，第 21 步。

### 第二层门：读的时候

服务器收到的是 `Cookie: name=value; name=value` 这样一串。同名两条同时出现时，浏览器按第 5.8.3 节排了个序，但排序只是 SHOULD；服务器框架把它解析成映射时，取第一条还是最后一条，各框架不一样。这一层门能不能守住，取决于两件你都不完全控制的事：用户浏览器的排序实现，和框架的解析实现。

## 洞在哪：cookie 只记 domain 和 path

### Set-Cookie 里没有「签发者」字段

Set-Cookie 是一组属性：name=value、Domain、Path、Expires、Max-Age、Secure、HttpOnly、SameSite、Partitioned。没有一个是「这条 cookie 由哪个 host 签发」。请求回来时，Cookie 头只带 name=value，连 Domain 和 Path 都不带。服务器看到 `session=abc`，无法从语法上判断它是 app.example.com 自己设的，还是 sub.example.com 替它设的。

RFC 6265bis 第 4.1.3 节开头把这件事写成了设计前提：服务器无法对「某条 cookie 是以某组特定属性设置的」建立信心，原文是 it is impossible for a server to have confidence that a given cookie was set with a particular set of attributes。前缀机制就是为补这个缺口加的。

### Domain 可以写成自己的父域

MDN 给的规则是：Domain 的值必须是发 Set-Cookie 的服务器域名本身，或者它的父域；不能是子域，也不能是公共后缀。原文举的例子：api.example.com 可以设 `Domain=api.example.com` 或 `Domain=example.com`，不能设 `Domain=beta.api.example.com`、`Domain=other.example.com`、`Domain=com`。

换句话说，子域把自己的作用域放大到父域，是规范允许的。下面的响应头来自 sub.example.com，是示例：

```http
HTTP/1.1 200 OK
Content-Type: text/html
Set-Cookie: session=ATTACKER_TOKEN; Domain=example.com; Path=/; Secure; SameSite=Lax
```

浏览器会把这条 cookie 记在 example.com 名下（host-only 标志为假）。之后访问 app.example.com 时，请求头里就会同时出现它和站点自己设的那条：

```http
GET /app/dashboard HTTP/1.1
Host: app.example.com
Cookie: session=ATTACKER_TOKEN; session=LEGIT_TOKEN
```

这里两条都叫 session。服务器拿到的一行字符串里没有任何标记说明哪条来自子域。

### 任何子域都能替主域写

能发这条 Set-Cookie 的不止是「攻击者控制的子域」。按常见部署形态，至少这几类都够用：被接管的子域、给客户做自定义域的子域、多年没升级的老子系统、某个页面被 XSS 的子域、允许用户上传内容的子域。它们不需要能读主域的 cookie，只要能发响应头，就能往父域写一条。

OWASP 的 [Session Management Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html) 在 Domain 属性一节点了同一个机制：把 Domain 设成过于宽松的值（例如 example.com），会让攻击者可以在同一域名下不同 host 的会话 ID 之间发起攻击，并把它归为 cross-subdomain cookies；它同时建议不要把安全等级不同的 Web 应用放在同一个域名下。同一节还有一句更直白的：any web application can set cookies for any path on that host，路径隔离也不是安全边界。

### 应用自己设了 Domain=父域时，连排序都不用争

如果应用本来就把会话 cookie 设成 `Domain=example.com`（为了在多个子域共享登录态），情况更直接。RFC 6265bis 第 5.7 节第 23 步规定：cookie store 里已有同名、同 domain、同 host-only 标志、同 path 的 cookie 时，新 cookie 替换旧的，并把创建时间继承下来。子域发一条一样的 `Domain=example.com`、`Path=/`、同名 cookie，直接覆盖，不会出现两条。

## 第二层门：同名 cookie 是排队，不是覆盖

### 同名两条会同时存在

第 23 步的替换条件里包含 host-only 标志。站点自己设的那条不带 Domain，host-only 为真、domain 是 app.example.com；子域塞进来的那条带 Domain，host-only 为假、domain 是 example.com。两者对不上，所以同时留在 store 里：

| 字段 | 站点自己设的那条 | 子域塞进来的那条 |
|:-----|:------------------|:-----------------|
| name | session | session |
| value | LEGIT_TOKEN | ATTACKER_TOKEN |
| domain | app.example.com | example.com |
| host-only | 真 | 假 |
| path | / | / |
| secure | 真 | 真 |
| 创建时间 | 用户登录时 | 攻击者先访问子域时 |

### 排序规则：长路径在前，同长先建的在前

RFC 6265bis 第 5.8.3 节第 4 步规定：路径更长的 cookie 排在前面；路径等长时，创建时间更早的排在前面。[RFC 6265](https://www.rfc-editor.org/rfc/rfc6265)（2011 年的旧版）第 5.4 节是同一段文字。

这两个排序键都对攻击者有利。路径键：子域塞一条 `Path=/app` 的同名 cookie，比站点的 `Path=/` 长，排到前面。创建时间键：攻击者在用户登录之前先访问过子域、先把 `Path=/` 的那条种下，等站点登录时再种自己的，攻击者的创建时间更早，还是排前面。两条路都不需要篡改站点自己的 cookie。

### 排序只是 SHOULD，解析器各取各的

规范原文在排序规则后面跟了一句注：Not all user agents sort the cookie-list in this order, but this order reflects common practice when this document was written。排序是 SHOULD，不是 MUST；文档自己承认有 UA 不这么排。

服务器这一端也不统一。框架把 Cookie 头解析成 name→value 映射时，常见的两种做法是保留先出现的那条或保留后出现的那条，也有的直接把重复项丢掉或拼接。哪一种取决于框架、语言和版本，不取决于安全意图。

```text
RFC 6265bis §5.8.3, step 4 原文（示例引用）

   The user agent SHOULD sort the cookie-list in the following order:

   *  Cookies with longer paths are listed before cookies with
      shorter paths.

   *  Among cookies that have equal-length path fields, cookies with
      earlier creation-times are listed before cookies with later
      creation-times.

   Note: Not all user agents sort the cookie-list in this order, but
   this order reflects common practice when this document was
   written...
```

结论：第二层门靠「取第一条」来认合法的会话，等于把判断权交给了浏览器排序和框架解析。两处都不保证，一处是 SHOULD，一处是实现细节。所以只靠服务器守不住，得让浏览器在存的时候就拒绝替主域写的同名 cookie，这就是第一层门要做的事。

## 第一层门：__Host- 把「谁能写」写进名字

### 三条硬条件

MDN 的前缀规则：以 `__Host-` 开头的 cookie 必须带 Secure、必须从 HTTPS 页面设置、不得带 Domain 属性、Path 必须是 `/`。RFC 6265bis 第 5.7 节第 21 步把它写成存储模型里的三个判断：secure-only-flag 为真、host-only-flag 为真、cookie-attribute-list 里有 Path 属性且 path 是 `/`。

第三个条件有个容易漏的细节：Path 属性必须显式出现。请求 URL 恰好是 `https://example.com/` 时，不写 Path 默认路径也会算成 `/`，但存储模型查的是属性列表里有没有 Path 这个属性，没有就不过。

```http
# 示例：以下四条都会被支持前缀的浏览器拒绝
Set-Cookie: __Host-session=abc
Set-Cookie: __Host-session=abc; Secure
Set-Cookie: __Host-session=abc; Secure; Path=/app
Set-Cookie: __Host-session=abc; Secure; Path=/; Domain=example.com

# 示例：这条才会被接受（从 HTTPS 响应发出）
Set-Cookie: __Host-session=abc; Secure; Path=/; HttpOnly; SameSite=Lax
```

### 禁止 Domain 之后，子域写的只能落在自己头上

RFC 第 4.1.3.2 节解释得很清楚：没有 Domain 属性意味着 host-only 标志为真，cookie 被锁在某个 host 上，不会跨子域；`Path=/` 意味着这条 cookie 对整个 host 生效，不会被某个具体路径覆盖；Secure 保证它不会被非安全来源改动，也不跨协议。

所以 sub.example.com 想设 `__Host-session` 时只有两条路：带 `Domain=example.com` 会被存储模型拒绝；不带 Domain 则只能存成 sub.example.com 的 host-only cookie，浏览器不会把它发给 app.example.com。攻击者拿不到主域的这个名字。

### Path=/ 让长路径覆盖失效

第二层门里的路径技巧要求攻击者能设 `Path=/app` 或更长的路径。`__Host-` 要求 Path 必须是 `/`，这条路径技巧在第一层就被挡住了。合法 cookie 也固定在 `/`，不会出现「合法的是 `/`、攻击者的是 `/app`」这种长短竞争。

### __Secure- 只挡了 Secure 这一半

`__Secure-` 的要求只有一条：必须带 Secure。它不禁止 Domain。所以 sub.example.com 仍然可以发 `__Secure-session=...; Secure; Domain=example.com`，被所有子域带上。OWASP 的 Cheat Sheet 也是这么分的：`__Host-` 用于会话 ID，`__Secure-` 只在确实需要子域共享时用。

## 前缀不是建议：存储模型里直接丢掉

### 5.7 节第 20、21 步

```text
RFC 6265bis §5.7（存储模型），第 20、21 步原文

   20.  If the cookie-name begins with a case-insensitive match for the
        string "__Secure-", abort this algorithm and ignore the cookie
        entirely unless the cookie's secure-only-flag is true.

   21.  If the cookie-name begins with a case-insensitive match for the
        string "__Host-", abort this algorithm and ignore the cookie
        entirely unless the cookie meets all the following criteria:

        1.  The cookie's secure-only-flag is true.
        2.  The cookie's host-only-flag is true.
        3.  The cookie-attribute-list contains an attribute with an
            attribute-name of "Path", and the cookie's path is /.
```

注意措辞是 abort this algorithm and ignore the cookie entirely：整条 cookie 不进入 store，不是存下来但降级。服务器后面再检查属性也没用，因为浏览器已经不收了。

### 前缀匹配大小写不敏感

第 5.4 节规定 UA 必须大小写不敏感地匹配前缀（UAs MUST match the prefix string case-insensitively）。理由是有些服务器会大小写不敏感地处理 cookie，如果 UA 按大小写敏感匹配，服务器可能误以为自己拿到了前缀保证。

```http
# 示例：RFC 5.4 描述的场景
# 站点已有一条：__Secure-SID=12345
# 攻击者设法让 UA 收到：
Set-Cookie: __SeCuRe-SID=evil

# 如果 UA 大小写敏感地匹配前缀，这条会被收下；
# 之后 UA 发出的请求头同时带两条：
Cookie: __Secure-SID=12345; __SeCuRe-SID=evil
```

### 大小写混写为什么危险

如果服务器按大小写不敏感解析 cookie 名，两条都叫 `__secure-sid`，取值时可能先拿到 evil。RFC 5.4 的结论是 UA 必须大小写不敏感匹配，所以上面这条没有 Secure 的混写会被 UA 直接拒绝；但不同大小写仍是不同的 cookie 名，`__Secure-foo` 和 `__secure-foo` 可以同时存在，都受前缀规则约束。服务器这边最好按大小写精确比较 cookie 名，不要给混写留解释空间。

## 新一点的前缀：__Http- 与 __Host-Http-

### MDN 现在列了四个前缀

MDN 的 Set-Cookie 页面前缀一节列了四个：`__Secure-`、`__Host-`、`__Http-`、`__Host-Http-`。后两个要求额外带 HttpOnly，用来证明这条 cookie 只能由 Set-Cookie 设置，不能由 Document.cookie 或 Cookie Store API 写。`__Host-Http-` 相当于 `__Host-` 加 HttpOnly。

```http
# 示例（MDN 的写法）
Set-Cookie: __Http-ID=123; Secure; Domain=example.com
Set-Cookie: __Host-Http-ID=123; Secure; Path=/
```

### 6265bis-22 里还没有这两个

核对 2025 年 12 月的 draft-ietf-httpbis-rfc6265bis-22 原文，第 5.7 节的存储模型只检查 `__Secure-` 与 `__Host-` 两种前缀，全文没有 `__Http-` 或 `__Host-Http-`。这两个前缀目前只出现在 MDN 文档里，尚未进入这份草案。用它们之前先确认目标浏览器的支持情况；把 `__Host-` 作为基线、`__Host-Http-` 作为加固更稳妥。

## 迁移：改名分四步，老用户不能掉线

前缀改的是 cookie 的名字。名字一换，所有读它的地方都要跟着换；用户浏览器里已经存着旧名字的 cookie，直接切会全员掉线。

### 第一步：新旧两个名字都读

```js
// 示例：解析 Cookie 头时保留重复项，别在解析阶段就悄悄合并
function parseCookieHeader(header = '') {
  const jar = new Map(); // name -> string[]
  for (const part of header.split(';')) {
    const eq = part.indexOf('=');
    if (eq < 0) continue;
    const name = part.slice(0, eq).trim();
    const value = part.slice(eq + 1).trim();
    if (!jar.has(name)) jar.set(name, []);
    jar.get(name).push(value);
  }
  return jar;
}

// 示例：迁移期双读，新名字优先；任一同名出现多条就拒绝
function readSessionToken(header) {
  const jar = parseCookieHeader(header);
  for (const values of jar.values()) {
    if (values.length > 1) return null; // 交给上层返回 400
  }
  return jar.get('__Host-session')?.[0] ?? jar.get('session')?.[0] ?? null;
}
```

`??` 只在值为 null 或 undefined 时回退，空字符串也会被当成有效值；生产代码里要把空值一并判掉。

### 第二步：只写新名字

```http
# 示例：登录成功时写新名字
Set-Cookie: __Host-session=NEW_TOKEN; Secure; Path=/; HttpOnly; SameSite=Lax
```

HttpOnly 意味着前端 JS 读不到这条 cookie。如果现有前端从 `document.cookie` 里取会话 token 再塞进请求头，这条路径要一起改：要么改成由浏览器自动带 cookie，要么把需要读的值挪到服务端渲染。

### 第三步：删掉旧 cookie

```http
# 示例：删除旧名字。删除用的 name/domain/path 必须和旧 cookie 一致
Set-Cookie: session=; Max-Age=0; Secure; Path=/; HttpOnly; SameSite=Lax
```

如果旧 cookie 当初带 `Domain=example.com`，删除时也要带 `Domain=example.com`；只按 host-only 删，浏览器会留下那条 domain cookie，store 里出现两条不同作用域的旧 cookie。第 23 步的替换键包含 domain 和 host-only 标志，删除本质上是写一条同键、已过期的 cookie。

### 第四步：停读旧名字

过渡窗口按旧 cookie 的 Max-Age 来定。旧 cookie 没有 Max-Age 时是会话 cookie，关浏览器通常会清掉，但 MDN 提醒很多浏览器有会话恢复功能，会把会话 cookie 一起恢复；所以窗口不能只按「关浏览器」算，要么按旧 cookie 的实际存活期，要么看线上旧名字的出现比例再决定。

```js
// 示例：过渡窗口结束后只认新名字
function readSessionToken(header) {
  const jar = parseCookieHeader(header);
  for (const values of jar.values()) {
    if (values.length > 1) return null;
  }
  return jar.get('__Host-session')?.[0] ?? null;
}
```

## 工程侧：怎么写、怎么查

### 写对这一条响应头

```http
# 示例：会话 cookie 的目标形态
Set-Cookie: __Host-session=NEW_TOKEN; Secure; Path=/; HttpOnly; SameSite=Lax
```

- Secure：前缀硬性要求，也让 cookie 只在 HTTPS 上发。
- `Path=/`：前缀硬性要求。
- 不带 Domain：前缀硬性要求，也是 host-only 的来源。
- HttpOnly：JS 读不到，Document.cookie 也覆盖不了（第 5.7 节第 23 步对非 HTTP API 覆盖 HttpOnly cookie 的处理是忽略新 cookie）。
- SameSite=Lax 或 Strict：OWASP 建议显式写，不要依赖浏览器默认值。
- 如果还需要「只能由 Set-Cookie 设置」，考虑 `__Host-Http-` 前缀（先确认浏览器支持）。

### DevTools 与 curl 各看一处

DevTools：Application → Storage → Cookies → 选中站点，看 Domain 列。host-only 的 cookie 在 Domain 列显示的是确切 host；如果显示父域（有些浏览器带前导点），说明它不是 host-only，会发给子域。同时看 Path、Secure、HttpOnly、SameSite 四列。

```bash
# 示例：看响应头里实际发出的 Set-Cookie（把 URL 换成你的登录请求）
curl -sS -D - -o /dev/null -A 'Mozilla/5.0' \
  -X POST https://app.example.com/login \
  -d 'user=demo&pass=demo' | grep -i '^set-cookie:'
```

### grep 出代码里所有 cookie 名

```bash
# 示例：先找出所有设置和读取 cookie 的位置
rg -n --glob '!node_modules' \
  -e 'Set-Cookie' -e 'setCookie' -e 'res\.cookie' -e 'document\.cookie' \
  -e '__Host-' -e '__Secure-' -e 'session'
```

这段输出是清单，不是结论：每一处都要判是写 cookie、读 cookie，还是只在日志里出现。

## 前缀挡不住的四种情况

### 主域自己 XSS

前缀管的是「不同 host 之间谁能写」。如果脚本已经跑在 app.example.com 上，它和站点自己同源，`__Host-` 不构成隔离。没带 HttpOnly 的 `__Host-` cookie，同源脚本可以用 document.cookie 按同名同 path 覆盖；带了 HttpOnly，脚本读不到也覆盖不了（第 5.7 节第 23 步会忽略非 HTTP API 对 HttpOnly cookie 的覆盖），但仍然能以用户身份发请求。要挡这一层得靠 XSS 防护和 CSP，不是前缀。`__Host-Http-` 把 HttpOnly 变成前缀的硬性条件。

### 不支持前缀的旧浏览器

MDN 的警告：不能指望不支持 cookie 前缀的浏览器提供这些保证；在这类浏览器里，带前缀的 cookie 会被照常接受。前缀是渐进增强，不是所有客户端都执行的硬约束。

### 应用读的是无前缀名字

前缀只约束以该前缀开头的 cookie 名。如果应用读的是 `session`，攻击者塞的也是 `session`（无前缀），前缀规则管不到。改名的意义就在于：让「应用读的名字」和「只有这个 host 能写的名字」是同一个。

### 合法但属于攻击者的 token

服务器校验 token（查库、验签）能挡住伪造值，但挡不住一个真实的、属于攻击者的 token。攻击者可以在自己的浏览器里登录，拿到一条合法 token，再用子域的 `Domain=example.com` 把它种到受害者浏览器里。受害者之后的请求带的是攻击者的会话；如果站点在登录时没有重新生成会话 ID，这就会滑向会话固定。防御在服务端：登录和权限变化时重新生成会话 ID，校验会话与用户的绑定，拒绝同名多条。

## 代价：路径作用域和端口

### 不能按路径限定作用域

Path 必须是 `/`，意味着 cookie 会发给这个 host 的所有路径，包括静态资源、错误页、不该看到它的接口。想用 `Path=/admin` 缩小暴露面，和 `__Host-` 互斥。这是拿作用域换「子域不能替你写」。对会话 cookie 来说通常是划算的；对只需要在某个子路径用的 cookie，不一定。

### 端口仍在边界之外

RFC 第 4.1.3.2 节有一句：端口是 origin 模型里 `__Host-` cookie 仍然忽略的唯一一块。cookie 不按端口隔离，同一 host 上不同端口的服务共享 cookie。如果同一域名不同端口跑着安全等级不同的服务，前缀不会把它们隔开。

## 怎么验证自己改对了

| 检查点 | 期望 | 在哪看 |
|:-------|:-----|:-------|
| Set-Cookie 名字 | `__Host-session=...` | 响应头 |
| Secure | 存在 | 响应头 / DevTools |
| Path | `/` | 响应头 / DevTools |
| Domain | 不出现 | 响应头 / DevTools 的 Domain 列 |
| HttpOnly | 存在 | 响应头 / DevTools |
| 子域伪造 | 带 `Domain=example.com` 的 `__Host-session` 被拒 | 在 sub.example.com 页面尝试设置后看 cookie store |
| 同名多条 | 服务端拒绝或只认新名字 | 服务端日志 / 单测 |

```python
# 示例：简化检查器，只判 __Host- 的三个硬条件
def host_prefix_problems(set_cookie: str) -> list[str]:
    attrs = [a.strip() for a in set_cookie.split(";")]
    name = attrs[0].split("=", 1)[0]
    kv = {}
    for a in attrs[1:]:
        k, _, v = a.partition("=")
        kv[k.lower()] = v
    problems = []
    if not name.lower().startswith("__host-"):
        problems.append("名字不是 __Host- 开头")
    if "secure" not in kv:
        problems.append("缺 Secure")
    if "domain" in kv:
        problems.append("带了 Domain")
    if kv.get("path") != "/":
        problems.append("Path 不是 /")
    return problems

# 示例输出（推演）：
# host_prefix_problems("__Host-session=abc; Secure; Path=/; HttpOnly") -> []
# host_prefix_problems("__Host-session=abc; Secure; Path=/; Domain=example.com") -> ["带了 Domain"]
```

## 参考原文

- MDN, Set-Cookie：<https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Set-Cookie>
- RFC 6265bis（draft-ietf-httpbis-rfc6265bis-22，2025 年 12 月）：<https://datatracker.ietf.org/doc/html/draft-ietf-httpbis-rfc6265bis>
- RFC 6265（2011 年，旧版）：<https://www.rfc-editor.org/rfc/rfc6265>
- OWASP Session Management Cheat Sheet：<https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html>

## 收尾：两层门各管一段

第一层门管的是「谁能写这个名字」：`__Host-` 要求 Secure、`Path=/`、无 Domain，存储模型在第 21 步把不合条件的整条丢掉。它把「子域替父域写同名会话 cookie」这条路封死，代价是名字换了、路径作用域没了、旧浏览器不认。

第二层门管的是「一个 Cookie 头里有多条同名时信哪条」。规范只给了 SHOULD 的排序，解析器各有各的取法，所以它守不住「哪条是合法的」这个问题；它能做的是不装作能分清：遇到同名多条就拒绝，校验 token 的签名或库记录，登录时重新生成会话 ID。

> 前缀不是服务端授权的替代品。它只是让浏览器在存 cookie 的那一刻替你守住「这个名字只有这个 host 能写」。剩下的那半扇门，仍然在服务器代码里。
