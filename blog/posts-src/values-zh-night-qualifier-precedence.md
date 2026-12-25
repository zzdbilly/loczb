---
title: "深色模式没变黑：values-zh 和 values-night 是筛不是兜底 —— 语言先于 night 筛完，中文夜间落到 values-zh"
description: "中文设备开了深色模式，界面还是亮的。res 里同时有 values/、values-zh/、values-night/ 时，直觉会以为后者盖在前者上；官方算法却是按 Table 2 的优先级逐级筛——语言排第 2 位、night 排第 14 位，走到语言这一级，values-night 就已经被剪掉了。"
date: 2026-12-25 15:44:00
category: Android
tags: ["Android", "资源限定符", "深色模式", "多语言"]
read_time: 12
slug: values-zh-night-qualifier-precedence
---

## 三个目录，两种读法

一个页面在英文系统上开深色模式，一切正常；切到中文系统、打开系统深色开关，界面还是亮的。把 `res/` 摊开看，三个目录都定义了同一套颜色：

```text
res/
├── values/
│   └── colors.xml        # 日间配色（默认）
├── values-zh/
│   └── colors.xml        # 中文配色，从 values/ 复制来的日间色
└── values-night/
    └── colors.xml        # 夜间配色
```

目录都在，名字看着也顺：一个是语言，一个是夜间。为什么中文夜间不生效？同一份 `res/`，可以有两种读法，而它们给出的预测完全相反。

| 读法 | 心智模型 | 对「中文 + 夜间」的预测 | 来源 |
|:-----|:---------|:-------------------------|:-----|
| A | 目录是一条兜底链：默认 < 语言 < 夜间，越具体越靠后，夜间盖在中文上 | 深色生效 | 直觉 |
| B | 目录是一组筛子：按官方优先级一项一项筛，语言先筛、night 后筛 | 停在 `values-zh`，深色不生效 | 官方算法 |

### 读法 A：目录是一条兜底链

这种读法的画面是层叠：`values/` 打底，`values-zh/` 把中文那层铺上去，`values-night/` 最后把夜间那层盖上去。三个阶段叠加，谁靠后谁赢，夜里自然该是深色。

按这个模型，`values-zh-night/` 应该是「两层的交集」，是可选优化项而不是必需品；只要 `values-night/` 存在，夜间就该黑。它也解释了一个表面事实：`values-zh/` 里确实有颜色、`values-night/` 里确实有颜色，看起来两边都配了。

### 读法 B：目录是一组筛子

另一种读法里没有「叠加」：系统按官方 Table 2 的优先级从高到低逐项检查，某一项有候选目录命中，就把所有不含该项限定符的目录全部剔除，再继续下一项，直到只剩一个目录。这个过程中只有一个目录能留下。

按这个模型，语言在第 2 位、night 在第 14 位。机器 locale 是 `zh`、夜间是 `yes`，走到语言这一级时，`values-night/`（不含语言限定符）和 `values/`（也不含）一起被剔掉，只剩 `values-zh/`。名单只剩一个，筛选提前结束，night 这一级根本没轮到。

### 官方裁决不是猜的

两种读法没有折中方案：要么夜间目录生效，要么语言目录生效，二者互斥。下判断只能看 Android 官方对资源匹配的定义——`App resources overview` 的 Table 2 和「How Android finds the best-matching resource」那一节的五步流程。把官方原文摆出来之后，读法 B 是唯一能逐字对上流程的那个。

## 官方算法：Table 2 是一条筛选序列

先把顺序摆全。`App resources overview (Views)` 版的 Table 2 给出 21 项，顺序即优先级，从高到低：

| 序 | 限定符 | 目录名示例 |
|:--|:-------|:-----------|
| 1 | MCC and MNC | `mcc310-mnc004` |
| 2 | Language, script (optional), region (optional) | `values-zh`、`values-zh-rCN`、`values-b+zh+Hans` |
| 3 | Grammatical gender（API 34） | `values-fr-feminine` |
| 4 | Layout direction（API 17） | `layout-ldrtl` |
| 5 | Smallest width（API 13） | `layout-sw600dp` |
| 6 | Available width and height（API 13） | `layout-w600dp` |
| 7 | Screen size（API 4） | `layout-large` |
| 8 | Screen aspect（API 4） | `layout-notlong` |
| 9 | Round screen（API 23） | `layout-round` |
| 10 | Wide Color Gamut（API 26） | `values-widecg` |
| 11 | HDR（API 26） | `values-highdr` |
| 12 | Screen orientation | `layout-land` |
| 13 | UI mode（API 8） | `values-watch` |
| 14 | **Night mode（API 8）** | `values-night` |
| 15 | Screen pixel density (dpi) | `drawable-xhdpi` |
| 16 | Touchscreen type | `layout-notouch` |
| 17 | Keyboard availability | `layout-keysexposed` |
| 18 | Primary text input method | `layout-12key` |
| 19 | Navigation key availability | `layout-navexposed` |
| 20 | Primary non-touch navigation method | `layout-dpad` |
| 21 | Platform version（API level） | `values-v31` |

语言排第 2，night 排第 14，中间还夹着 11 项：语法性别、布局方向、最小宽度、可用宽高、屏幕尺寸、屏幕长宽比、圆形屏、广色域、HDR、屏幕方向、UI 模式。

### 算法是四步循环

官方给的五步流程，去掉例子后是这样的骨架：

```text
1. 淘汰与设备配置矛盾的目录
   （例外：屏幕密度是唯一不按「矛盾」淘汰的限定符）
2. 按 Table 2 找到下一个最高优先级的限定符（从 MCC 开始）
3. 有目录带这个限定符吗？
   - 没有 → 回到第 2 步，看下一个限定符
   - 有   → 进入第 4 步
4. 淘汰所有不带这个限定符的目录
5. 重复 2–4，直到只剩一个目录
```

原文的措辞：第 4 步是「eliminate resource directories that don't include this qualifier」，第 5 步是「Repeat steps two, three, and four until only one directory remains」。整个流程是减法，不是叠加。

### 第 3 步是开关：没有候选命中就不剪

第 3 步的条件容易被跳过：「Do any of the resource directories include this qualifier?」——**有目录带这个限定符，才进入剪枝**。如果没有目录带，这一级直接跳过，名单保持原样。

这个开关决定了问题的形态：只有当 `res/` 里存在带语言限定符的目录时，语言这一级才会剪别人。只出英文包、没有 `values-en/` 的应用，语言这一级静默跳过，夜间照常生效。同一份 `values-night/colors.xml`，在英文包上是对的，在中文包上是失效的。

### 优先级压过匹配个数

官方那节最后专门有一条 Note，说 Table 2 的优先级「比精确匹配的限定符个数更重要」：示例里 `drawable-night-notouch-12key` 同时精确匹配三项（night、触摸屏、输入法），`drawable-en` 只匹配语言一项，结果前者在第 4 步（语言）就被淘汰了。

这条 Note 顺手堵死了「匹配越多越优先」的折中说法。中文设备上 `values-night/` 精确匹配 night，而 `values-zh/` 只匹配语言——按匹配个数夜间该赢，按官方算法语言先剪。结论仍然落在 `values-zh/`。

### 两版 Table 2 的序号不能混用

`guide/topics/resources/providing-resources` 那一版（Compose 版）的 Table 2 只有 14 行：它把 layout direction、smallest width、available width / height、screen size、screen aspect、round screen、screen orientation 拿掉了，并在正文里说明了原因——Compose 应用不需要这批尺寸类限定符。于是 night 在那一版排第 7。

两版各有各的用途，但序号不能跨版套：本文所有「第 2 位 / 第 14 位 / 中间 11 项」都按 Views 版的 21 行来数。若用 Compose 版去解释传统 Views 工程的目录优先级，会漏掉整整 7 个排在 night 前面的限定符，反而把坑讲浅了。

## 把三种目录代进算法走一遍

把开头的三个目录和「locale = zh、night = yes」代进那五步：

```text
候选：
  res/values/        colors.xml
  res/values-zh/     colors.xml
  res/values-night/  colors.xml

设备：Locale = zh（推断脚本 zh-Hans），Night mode = night

第 1 步 淘汰矛盾目录
        values-night 声明 night，设备 night=yes   → 留
        values-zh    声明 zh，设备 zh            → 留
        values      不带限定符，不矛盾            → 留

第 2 步 取 Table 2 最高优先级：MCC and MNC
第 3 步 有目录带 mcc/mnc 吗？没有 → 回到第 2 步

        …… 依此类推，一直到第 2 项 Language, script, region
第 3 步 有目录带语言限定符吗？有（values-zh）→ 进入第 4 步
第 4 步 淘汰所有不带语言限定符的目录
        res/values/        ✗ 剪掉
        res/values-night/  ✗ 剪掉
        res/values-zh/     ✓ 留下
第 5 步 只剩一个目录 → 结束

结果：@color/background 解析到 res/values-zh/colors.xml
      night 这一级从未被问到
```

### 换一个 night 结论就反过来

如果设备是 `night = no`、locale 仍是 `zh`，流程在语言这一级同样剪到只剩 `values-zh/`，只是这回颜色恰好是对的。所以「中文日间正常、中文夜间发白」不是配置时对时错，而是同一个筛选结果在不同夜间开关下呈现的两种面貌：白天看不出问题，夜里才露出来。

再换一个设备：locale = `en-US`，`res/` 只有 `values/` 和 `values-night/`。语言这一级没有目录带语言限定符，第 3 步直接跳过，名单原样往下走；到第 14 位 night，`values-night/` 命中，`values/` 被剪掉，夜间生效。这解释了为什么「英文测试全绿」。

### 第 1 步和第 4 步是两种不同的剪法

第 1 步剪的是**矛盾**：目录写了 `values-fr/`，设备是 `zh`，这种目录先出局，跟优先级无关。第 4 步剪的是**不够具体**：目录没错，但没带当前这一级的限定符，于是出局。语言这一级对中文设备而言，`values-night/` 不是矛盾（它没说自己是别的语言），却因为「不带语言」在第 4 步被剪——这点最容易被「兜底」的直觉盖过去。

## 「兜底」这个直觉错在哪

### 默认目录不是底，是候选之一

`values/` 确实在「没有任何目录匹配上」时兜底，官方也是这么写的：没有匹配的替代资源时，系统用对应的默认资源。但这句话的成立前提是「筛选走完、没有更匹配的」。语言这一级既然有目录命中，`values/` 就在那一刻被剪掉了，它不是「垫在最底下那层」，而是排在名单里的一个普通候选。

### 没有覆盖，只有胜出

读法 A 把资源选择想成了 CSS 的层叠：后写的规则覆盖先写的规则，可以叠加三层。Android 的资源匹配不是这套。官方描述是「每次请求一个资源，系统检查哪些替代资源目录里有这个资源文件，然后找出最匹配的那个」——定位在「找最佳匹配的目录」，全程没有合并步骤。每个资源名单独跑一次筛选，最后一次只有一个目录胜出，不存在「中文目录把默认目录的颜色改掉，夜间目录再把中文目录的颜色改掉」这种链式覆盖。

### 症状为什么总落在中文上

一个只出英文的应用几乎不会遇到这个坑：没有 `values-en/`，语言那一级跳过，`values-night/` 稳赢。坑只在「有语言目录的语言」上出现——你把哪几种语言翻了，那几种语言的夜间就是坏的，其他语言的夜间还好着。英文测试通过不代表这套目录没问题。真机测试如果用英文系统、切深色，永远复现不出来。

## 边界一：资源名逐个解析，locale 目录放 strings 不会抢颜色

### 筛选的单位是资源名

五步流程是对「一个被请求的资源」执行的，不是对整个目录。`values-zh/strings.xml` 只定义 `<string>`，那么解析 `R.color.background` 时，`values-zh/` 里根本没有这个资源名，它不构成候选，语言那一级也就没有目录可命中。

| 资源名 | 定义在哪 | 请求时的候选目录 | 中文夜间结果 |
|:-------|:---------|:-----------------|:-------------|
| `string/app_name` | `values/`、`values-zh/` | `values/`、`values-zh/` | `values-zh`（语言级剪完） |
| `color/background` | `values/`、`values-night/` | `values/`、`values-night/` | `values-night`（语言级无候选） |
| `style/AppTheme` | `values/`、`values-night/` | `values/`、`values-night/` | `values-night` |

### 同一目录混放能跑，但会埋坑

很常见的半修复是把 `values-zh/colors.xml` 删掉、只在 `values-zh/strings.xml` 里留字符串，又或者顺手把颜色也挪回 `values-zh/` 一起放——前者是对的，后者在「字符串目录顺便带两行颜色」时最容易发生。目录名看起来只是「中文资源」，但同目录里只要多出一个 `<color>`，颜色就重新进入语言级的筛选。

```xml
<!-- res/values-zh/strings.xml：只放字符串，颜色一个都不要 -->
<?xml version="1.0" encoding="utf-8"?>
<resources>
    <string name="app_name">示例应用</string>
    <string name="empty_state">还没有内容</string>
</resources>
```

### 判断规则要落到「资源名 × 目录」这一格

把目录名当整体判断（「这个目录算语言目录还是夜间目录」）会原地打转，因为一个目录可以既带语言又带 night。正确的判据只有一格：某个资源名被请求时，哪些目录里有这个资源名、各自带了什么限定符。字符串目录里没颜色，颜色就轮不到语言参与。

## 边界二：values-zh-night 合法，顺序写反会被忽略

### 正确与错误的目录名

限定符可以叠加，但必须按 Table 2 的顺序出现。语言在前、night 在后：

```text
合法：  res/values-zh-night/    语言（第 2 位）→ night（第 14 位）
合法：  res/layout-ldrtl-night/  布局方向（第 4 位）→ night
合法：  res/values-b+zh+Hans-night/
写反了：res/values-night-zh/     night（第 14 位）→ 语言（第 2 位）
写反了：res/layout-night-sw600dp/
```

官方在「Provide alternative resources」一节和「Qualifier name rules」里各写了一次：多个限定符必须按 Table 2 的顺序排列。Compose 版写得最直白的一句是「If the qualifiers are ordered incorrectly, the resources are ignored.」——注意措辞是 ignored，不是报错。写反的目录不会被当成一个「夜间中文」资源参与筛选，等于没写。

### 顺序写反时会发生什么

```text
res/values/           colors.xml   # 日间默认
res/values-night/     colors.xml   # 夜间
res/values-zh/        colors.xml   # 中文日间（想顺手给中文夜间也写一份，写反了）
res/values-night-zh/  colors.xml   # ← 无效目录

locale=zh, night=yes 的筛选结果：仍是 values-zh
```

这是把「漏配夜间」换成「配了但没生效」的另一种形态：目录树上有四份颜色，人眼一看觉得齐了，机器只看三份。review 时单看目录名容易放过它。

### 目录不能嵌套

另一个同源规则：替代资源目录不能嵌套，官方举的反例是 `res/drawable/drawable-en/`。限定符只能拼在目录名里，不能另一种层级重来一遍。

## 边界三：zh、zh-rCN、zh-Hans、zh-Hant 也在语言这一级被筛

语言这一级不是「zh 对所有中文通吃」。官方语言分辨率文档专门讲中文：Android 7.0 起用语言加脚本（显式或从区域推断）来匹配目录，脚本不同的目录不算匹配。

### 裸 values-zh 被推断成 zh-Hans

官方文档的 Caution 原文大意是：别把中文文案放进不带脚本的 `res/values-zh/`——在 Android 7.0 及以上，系统把裸 `zh` 推断成简体（`Hans`）；设备设成 `zh-Hant-TW`、`zh-Hant-HK`、`zh-Hant-MO` 时，`values-zh/` 不匹配，直接回落默认 `res/values/`（通常是英文）。

| 设备语言 | 目录 | 分辨率文档给出的结果 |
|:---------|:-----|:---------------------|
| `zh-Hant-HK` | `values/`（英文）、`values-zh/`（推断 Hans） | 试 zh-Hant-HK 失败 → 试 zh-Hant 失败 → 用默认英文 |
| `zh-Hant-HK` | `values-b+zh+Hans/`、`values-b+zh+Hant/`、`values-zh-rHK/` 等 | 命中 `values-zh-rHK/`，未覆盖的字符串回落 `values-b+zh+Hant/` |

### 区域目录压在脚本基线上

官方推荐的中文目录结构是：先用 BCP 47 标签建脚本基线（`values-b+zh+Hans/`、`values-b+zh+Hant/`），只在术语或习惯有差异的地区再加区域目录（`values-zh-rCN/`、`values-zh-rTW/`、`values-zh-rHK/`）。文档把这些区域目录的角色写成「region-specific overrides on top of」脚本基线。也就是说，`zh-rCN` 和纯 `zh` 同时存在时，`zh-rCN` 设备吃的是区域目录；纯 `zh` 目录覆盖不到繁体设备。

### localeFilters 把语言目录在打包阶段就收敛

如果项目里混进了依赖库自带的 `values-zh/`，官方建议用 AGP 8.8 及以上的 `localeFilters` 在打包期过滤：

```groovy
android {
    androidResources {
        localeFilters += ["en", "es", "b+zh+Hans", "b+zh+Hant", "zh-rTW", "zh-rHK"]
    }
}
```

过滤掉多余语言目录，不只是包体变小：它同时减少「语言这一级有候选命中」的机会，让资源匹配的路径更可预测。这一节也再次印证读法 B——语言这一级做的是排除，不同脚本、不同区域都在这里分胜负，轮不到 night。

## 边界四：排在 night 前面的还有 11 个限定符

`values-zh` 只是最出名的一个。凡是排在 night（第 14 位）前面的限定符，只要在 `res/` 里有目录命中，都会先剪一次。下面这些目录名放进工程，效果和 `values-zh/colors.xml` 是同一个形状：

| 限定符（位置） | 目录示例 | 触发设备 | 被剪掉的夜间目录 |
|:---------------|:---------|:---------|:-----------------|
| 语言（2） | `values-zh/` | 中文系统 | `values-night/` |
| 语法性别（3） | `values-fr-feminine/` | 法语 + feminine（API 34+） | 其他所有不含该限定符的目录 |
| 布局方向（4） | `layout-ldrtl/` | 阿拉伯语、希伯来语等 RTL | `layout-night/`（如果只写了 day 版） |
| 最小宽度（5） | `layout-sw600dp/` | 平板 | 无 sw 的 night 版本 |
| 可用宽高（6） | `layout-w600dp/` | 折叠屏展开、平板分屏 | 同上 |
| 屏幕尺寸（7） | `layout-large/` | 大屏 | 无 size 的 night 版本 |
| 屏幕长宽比（8） | `layout-notlong/` | 普通手机 | 不含该限定符的目录 |
| 圆形屏（9） | `layout-round/` | 圆形手表 | 无 round 的 night 版本 |
| 广色域（10） | `values-widecg/` | 广色域屏 | 不含 widecg 的目录 |
| HDR（11） | `values-highdr/` | HDR 屏 | 不含 highdr 的目录 |
| 屏幕方向（12） | `layout-land/` | 横屏 | 无 land 的 night 版本 |
| UI 模式（13） | `values-watch/`、`values-car/` | 手表、车机 | 不含该模式的 night 目录 |

### 平板上的夜间也会翻车

`layout-sw600dp/` 与 `layout-night/` 同时存在时，平板上走语言/尺寸这些更靠前的级，先剪到只剩 sw600dp 目录，night 不再参与。很多「平板没法深色」「横屏没法深色」的反馈，和中文夜间是同一类问题，只是触发限定符不同。

### 反过来，night 排在 dpi 前面

第 15 位是屏幕密度。`drawable-night-xhdpi/` 是合法的（night 在前、dpi 在后），而 `drawable-xhdpi/` 与 `drawable-night/` 冲突时，night 在 dpi 之前到，先剪到 night 那一个。dpi 还有一条特殊规则：它是第 1 步里唯一不按「矛盾」淘汰的限定符，系统会在剩下的候选里挑密度最接近的。这套规则让「按密度分图片 + 按夜间分图片」比「按语言分颜色 + 按夜间分颜色」安全得多。

### 为什么这 11 个容易被忽略

语言、尺寸、方向这些限定符在目录树里往往早于深色适配就存在了：先做多语言、先做平板布局，后来才加 `values-night/`。深色是在一张已有的筛选网络上加节点，节点放的位置（优先级）完全由 Table 2 决定，不由加入顺序决定。

## 修复：把 locale 目录降级成纯字符串

### 目录分工

最小改动是把职责按资源类型切开：语言管字符串，夜间管颜色和主题档。

```text
res/
├── values/
│   ├── strings.xml        # 默认字符串（英文或兜底）
│   ├── colors.xml         # 日间颜色
│   └── themes.xml         # DayNight 主题
├── values-night/
│   ├── colors.xml         # 夜间颜色
│   └── themes.xml         # 如需夜间主题属性覆盖
├── values-zh/
│   └── strings.xml        # 只放字符串
├── values-zh-rCN/
│   └── strings.xml        # 只放区域措辞差异
└── drawable-night/        # 图标等资源同理
```

### 颜色与主题只放两个地方

`values/` 和 `values-night/` 之外不再定义颜色。这样在任一语言下，`R.color.*` 的候选集合里都不含语言限定符，语言那一级跳过，night 那一级决定结果。字符串照旧走语言筛选，两条线互不干扰。

```xml
<!-- res/values-night/colors.xml -->
<?xml version="1.0" encoding="utf-8"?>
<resources>
    <color name="background">#FF121212</color>
    <color name="surface">#FF1E1E1E</color>
    <color name="on_background">#FFE6E6E6</color>
</resources>
```

### DayNight 主题管不到你的 @color

把主题改成 `Theme.AppCompat.DayNight` 或 `Theme.MaterialComponents.DayNight`，解决的是系统主题属性随夜间切换的问题；它对 `res/values-zh/colors.xml` 里一个 `@color/background` 的归属没有任何影响。两个机制叠在一起才生效：主题走 DayNight，自己的调色板走 `values/` + `values-night/`。只改主题不搬颜色，中文夜间照样是亮的。

### 默认 values 必须是完整的一套

官方反复强调默认目录要全：只在 `values-night/` 里定义一个颜色而在 `values/` 里不定义，一旦夜间关闭，这个颜色就没有候选，运行时可能抛找不到资源的异常。修复时先确认 `values/colors.xml` 覆盖了所有在 `values-night/` 里出现的名字，再确认 `values-zh/` 里没有任何 `<color>`。

## 2×2 网格：确实要按语言分色时才用 values-zh-night

### 四个目录对应四种组合

有些产品真的要在中文下用另一套配色（比如中文排版对比度不同）。这时正确写法不是把颜色留在 `values-zh/`，而是补齐四个格子：

```text
res/
├── values/            colors.xml   # 非中文 日间（默认）
├── values-night/      colors.xml   # 非中文 夜间
├── values-zh/         colors.xml   # 中文 日间
└── values-zh-night/   colors.xml   # 中文 夜间
```

设备配置决定落在哪一格：中文 + 日间 → `values-zh`；中文 + 夜间 → 走完语言级后剩 `values-zh`、`values-zh-night`，night 级剪到 `values-zh-night`；非中文 + 夜间 → 语言级无候选，night 级剪到 `values-night`。

### 少一个格子的后果

四个格子里缺哪个，缺的那一格就退到别处的目录，而不是「当成夜间」或「当成中文」处理。少了 `values-zh-night/`，中文夜间会落回 `values-zh/`（中文的日间色），也就是开头那个症状。少了 `values-zh/` 则相反：中文日间时 night 级不命中，颜色候选只剩 `values/` 与 `values-night/`，落回默认配色，白天看着像配色丢了。每缺一格，都表现为「配了夜间却没生效」或「中文配色时有时无」。

### 维护成本要算进去

2×2 意味着配色改一次要改两处（中文与非中文各一套），且新增语言时还要再想一遍。除非产品明确要求按语言换色，更省事的做法是只保留 `values/` + `values-night/`，把语言差异放到字符串与排版上；颜色用主题属性（`?attr/colorSurface` 这类）引用，让 DayNight 主题统一调度。

## 自查：找出夹带 colors/themes 的 locale 目录

### grep 版

先做一个成本最低的检查：扫 `values-*`，跳过名字里带 `night` 的，看剩下的目录里有没有 `<color>` 或 `<style>`。

```bash
res=app/src/main/res
for d in "$res"/values-*; do
  name=$(basename "$d")
  echo "$name" | grep -q -- '-night' && continue
  grep -lE '<(color|style)[ >]' "$d"/*.xml 2>/dev/null
done
```

命中的每一行都是一个「夜间会被语言剪掉」的颜色或主题定义。这条命令不区分 `values-zh`、`values-zh-rCN`、`values-fr`，也不用列出白名单：在任何非 night 的 `values-*` 目录里放颜色，都会改变该目录命中时的筛选结果。

### 解析 XML 的版本

grep 会被注释里的 `<color` 误报。要做成 CI 门禁，用解析器把目录名里的限定符拆开、只认真正的资源元素：

```python
#!/usr/bin/env python3
"""列出 values-* 里带非 night 限定符、又定义了 color/style 的目录。"""
import sys
import xml.etree.ElementTree as ET
from pathlib import Path

FLAGGED = {"color", "style"}

def main(res_dir: str) -> int:
    bad = []
    for d in sorted(Path(res_dir).iterdir()):
        if not d.is_dir() or not d.name.startswith("values-"):
            continue
        quals = d.name.split("-")[1:]
        if not quals or "night" in quals:
            continue  # 默认目录与夜间目录本来就该放颜色
        for f in sorted(d.glob("*.xml")):
            try:
                root = ET.parse(f).getroot()
            except ET.ParseError as exc:
                print(f"解析失败 {f}: {exc}")
                continue
            names = [el.get("name") for el in root if el.tag in FLAGGED]
            if names:
                bad.append((path_of(f), names))
    for path, names in bad:
        print(f"夹带颜色/主题: {path} -> {', '.join(names)}")
    return 1 if bad else 0

def path_of(f: Path) -> str:
    return f.as_posix().split("res/", 1)[-1]

if __name__ == "__main__":
    sys.exit(main(sys.argv[1] if len(sys.argv) > 1 else "app/src/main/res"))
```

### 示例输出

下面是一段示例输出（不是某次真实扫描的结果）：

```text
$ python3 scripts/check_locale_colors.py app/src/main/res
夹带颜色/主题: values-zh/colors.xml -> background, surface, on_background
夹带颜色/主题: values-zh-rCN/themes.xml -> AppTheme
exit 1
```

脚本返回非零就挂 CI，比在 review 里靠眼睛扫目录树可靠。要注意它只判「目录带非 night 限定符且定义了颜色/主题」；`values-zh-night/` 不在报告里，它是合法的。

## 验证一：adb 切 night 与 locale

真机上把两个变量分别拨一下，是最直接的复现与验收。两个命令的语法都能在 AOSP 源码里找到原文：

```bash
# 夜间开关：yes / no / auto（另有 custom_schedule、custom_bedtime）
adb shell cmd uimode night yes
adb shell cmd uimode night no
adb shell cmd uimode night auto

# 应用级语言（Android 13 起），包名换成自己的
adb shell cmd locale set-app-locales com.example.app --locales zh-CN
adb shell cmd locale set-app-locales com.example.app --locales ""
```

### 命令的出处与参数

`cmd uimode` 的 `night` 子命令定义在 AOSP `UiModeManagerService` 的 shell 命令里，帮助文本是 `night [yes|no|auto|custom_schedule|custom_bedtime]`；`cmd locale` 的帮助文本是 `set-app-locales <PACKAGE_NAME> [--user <USER_ID>] [--locales <LOCALE_INFO>]`，`--locales` 传空串即清除应用级设置。两个都是系统的 shell 命令，不是第三方工具。

### 复现路径

1. 装包，确认系统语言为中文（或在上面设成 per-app `zh-CN`）。
2. `adb shell cmd uimode night yes`，让 Activity 重建——官方深色主题文档说明 `uiMode` 变化会触发配置变更，默认会重建 Activity。
3. 看颜色。修之前这里是日间配色；修之后应是夜间配色。
4. `adb shell cmd uimode night no` 回到日间，确认中文文案与日间配色都在。
5. `--locales ""` 清掉应用级语言，换系统语言再走一遍，确认非中文夜间没被改坏。

### per-app locale 与系统语言的差异

Android 13 引入的应用级语言（`LocaleManager`，API 33）会在系统语言之外给单个应用一个 locale。用 `set-app-locales` 改它，比在设置里反复切系统语言快，而且能同时测「系统中文、应用英文」的组合——这正是最容易被漏掉的一格：应用级 locale 是英文时，`values-zh/` 根本不参与，夜间反而正常。

## 验证二：Robolectric 把设备配置钉死

单测里不必等真机，可以用 `@Config(qualifiers = ...)` 指定设备配置。Robolectric 文档给的写法是：

```kotlin
@RunWith(RobolectricTestRunner::class)
@Config(qualifiers = "zh-night")
class NightPaletteTest {

    @Test
    fun chineseNightResolvesNightColor() {
        val context = ApplicationProvider.getApplicationContext<Context>()
        assertEquals(0xFF121212.toInt(), context.getColor(R.color.background))
    }

    @Test
    @Config(qualifiers = "zh-rCN-night")
    fun regionVariantWithNight() {
        val context = ApplicationProvider.getApplicationContext<Context>()
        assertEquals(0xFF121212.toInt(), context.getColor(R.color.background))
    }
}
```

### qualifiers 字符串就是目录名去掉前缀

Robolectric 从 3.6 起按资源限定符的规则解析 `qualifiers`，只是不带前面的目录名。所以 `values-zh-night` 对应 `"zh-night"`，`values-zh-rCN-night` 对应 `"zh-rCN-night"`，顺序与 Table 2 一致；官方示例是 `@Config(qualifiers = "fr-rFR-w360dp-h640dp-xhdpi")`。

### 默认值不是空的

Robolectric 的默认配置是有具体值的：locale 默认 `en-rUS`，night 默认 `notnight`，density 默认 `mdpi`，screen size 默认 `normal`。这意味着只写 `@Config(qualifiers = "zh")` 时，night 是 `notnight`，测的是中文日间；要测中文夜间必须显式写 `night`。反过来说，一个只写了 `night` 的用例跑的是英文夜间——正好绕过这个 bug。

### 用 + 叠加与运行中切换

方法级 qualifiers 默认覆盖类级；以 `+` 开头表示叠加：

```kotlin
@Config(qualifiers = "zh")
class LocaleNightTest {
    @Test
    @Config(qualifiers = "+night")   // 合并为 zh-night
    fun nightAfterLocale() { /* ... */ }

    @Test
    fun switchAtRuntime() {
        RuntimeEnvironment.setQualifiers("+night")
        // 之后读取资源，按 zh-night 解析
    }
}
```

`RuntimeEnvironment.setQualifiers()` 更新的是系统与应用资源里的配置，不会主动触发已有 Activity 的回调；要模拟真机的重建流程，还要配合 `ActivityController.configurationChange()`。

## 验证三：aapt2 dump resources 看打包后的配置

测试跑的是源码里的目录，打包产物是另一回事：写反顺序的目录、被某个 merge 规则覆盖的定义，只有看 APK 里的资源表才知道。AAPT2 的 `dump` 子命令就是干这个的：

```bash
aapt2 dump sub-command app.apk
aapt2 dump resources app/build/outputs/apk/debug/app-debug.apk \
  | grep -A6 'color/background'
```

### 输出里该看到什么

`aapt2 dump resources` 会把每个资源在所有配置下的值列出来。以下为示例（格式随 build-tools 版本略有差异）：

```text
$ aapt2 dump resources app-debug.apk | grep -A6 'color/background'
resource 0x7f060001 color/background
      () #ffffffff
      (night) #ff121212
      (zh) #ffffffff
      (zh-night) #ff121212
```

### 顺序写反的目录在这里会露馅

如果目录写成 `values-night-zh/`，按官方语义它被忽略，资源表里就不会出现 `(zh-night)` 这一行，或者只出现 `(zh)` 与 `(night)` 两项。看到 `(zh)` 而没有 `(zh-night)`，就能确认那一份颜色根本没进包。这个检查比在 `res/` 里数目录更可信：它看的是编译器认可后的结果，而不是文件系统里的名字。

## 收束：判据是「谁会删掉谁」

这个问题不需要背 21 项的顺序，只需要换一个问法：**请求这个资源名时，哪个目录会先被删掉？** 语言级有候选，`values-night/` 就是被删的那一个；语言级没候选（纯字符串目录），night 才轮得到。

留三条可以立刻执行的检查：

- `res/values-zh/`（以及任何非 night 的 `values-*`）里有没有 `<color>` 或 `<style>`？有就搬走，或者补齐 2×2 网格。
- 有 `values-night/` 与语言目录并存时，是否同时在中文、英文、日间、夜间四个组合下都看过颜色？只测英文夜间等于没测。
- `values-zh-night/` 写了吗？顺序是语言在前、night 在后，写反的目录在资源表里连一行配置都不会留下。

本文的目录树、命令输出与测试代码均为写法示例，未在真机或模拟器上执行；表格顺序与算法措辞以官方文档为准：[App resources overview (Views)](https://developer.android.com/topic/architecture/views/resources/providing-resources-views)、[App resources overview（算法与 Compose 版 Table 2）](https://developer.android.com/guide/topics/resources/providing-resources)、[Language and locale resolution overview](https://developer.android.com/guide/topics/resources/multilingual-support)、[Implement dark theme](https://developer.android.com/develop/ui/views/theming/darktheme)、[Robolectric: Device Configuration](https://robolectric.org/device-configuration/)、[AAPT2](https://developer.android.com/tools/aapt2)。
