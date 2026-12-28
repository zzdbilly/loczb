---
title: "targetSdk 35 之后，状态栏不再替你让位 —— 系统强制 edge-to-edge：内容铺到栏下，不处理 insets 就遮挡"
description: "targetSdk 升到 35，Android 15 上的窗口默认铺满整屏，状态栏、导航条、刘海都不再给内容留位置。把标题那句话拆成五条可检验的子命题，逐条拿官方 behavior-changes 原文裁决：谁被强制、哪些栏不再让位、哪些系统栏 API 还活着、退出口什么时候消失、处理 insets 到底要取哪几类。"
date: 2026-12-28 16:54:00
category: Android
tags: ["Android", "edge-to-edge", "WindowInsets", "targetSdk"]
read_time: 14
slug: edge-to-edge-enforced-insets
---

## 把标题拆成五个可检验的说法

标题那句话读起来像一句结论，其实里面压着五个各自独立、可以单独判真伪的判断：

1. 有一批 app 被系统强制 edge-to-edge，另一批没有。
2. 被强制之后，状态栏、导航条、刘海都不再给内容让位。
3. 以前用来给系统栏上色的那批 API 失效了。
4. 还能用某个开关退出去。
5. 要修好遮挡，得处理 insets——而且不止状态栏那一条。

这五条每一条都能在 Android 官方文档里找到逐字对应的段落，也都能找到反例。本文按顺序逐条判：先给判定，再贴原文，最后给能抄的代码。

先说清证据的边界：本机没有 Android 构建环境，也没有模拟器，下面所有代码块都是按官方文档片段改写的**示例**，没有编译、没有在设备上跑过；对「页面会变成什么样」的描述是依据官方文档的文字与配图说明作出的**推演**，不是实测截图。

| 编号 | 说法 | 判定 | 依据 |
|:-----|:-----|:-----|:-----|
| ① | 有一批 app 被强制 edge-to-edge | 真，但要补两个限定条件 | behavior-changes-15「Window inset changes」 |
| ② | 状态栏 / 导航条 / 刘海不再让位 | 真，四个栏位各有各的默认值 | 同上，逐条栏位列表 |
| ③ | 系统栏颜色 API 全废 | 不准确，三类 API 要分开看 | 同上，「Deprecated APIs」清单 |
| ④ | 还能退出去 | Android 15 能，Android 16 不能；跨版本组合另有例外 | behavior-changes-16「Edge to edge opt-out going away」 |
| ⑤ | 处理 insets 就是护住状态栏 | 不够，至少四类 insets | Edge to Edge Views / Compose insets 指南 |

---

## 说法一：被强制的是谁

### 判定：真，但「targetSdk 35 的 app」这个说法少了两个限定条件

`Behavior changes: Apps targeting Android 15 or higher` 这一页开篇就把适用范围写死了：

> The following behavior changes apply exclusively to apps that are targeting Android 15 or higher.

「exclusively」这个词把 targetSdk 34 的 app 排除在外。而 `Display content edge-to-edge in views` 那一页补上了设备维度：

> Once you target SDK 35 or higher on a device running Android 15 or higher, your app is displayed edge-to-edge.

两句话合起来才是完整条件：**targetSdk ≥ 35** 且 **设备运行 Android 15 或更高**。缺任何一个，强制就不成立。

### 两个维度拼成一张表

| targetSdk | 设备 Android 14 | 设备 Android 15 | 设备 Android 16 |
|:----------|:----------------|:----------------|:----------------|
| 34 | 不强制 | 不强制 | 不强制（仍按 targetSdk 34 的旧行为） |
| 35 | 不强制 | 强制 | 强制 |
| 36 | 不强制 | 强制（退出口仍有效，见说法四） | 强制且无退出口 |

表里最容易被忽略的是左下角那格：**targetSdk 35 的 app 装在 Android 14 设备上，系统不会替它开 edge-to-edge**。原因是这套默认值写在 Android 15 的窗口管理里，旧系统没有这段逻辑；想让旧系统也铺满，得自己调 `WindowCompat.enableEdgeToEdge(window)`，这也是官方那句「To enable edge-to-edge on previous Android versions, manually call `enableEdgeToEdge` in `onCreate` of your `Activity`」的由来。

### 升级 targetSdk 才是触发点

强制跟的是 `targetSdkVersion`，不是 `compileSdk`，也不是 `minSdk`。把 `targetSdk` 从 34 提到 35 的那一刻，Android 15 设备上的默认布局就换了。

```kotlin
// app/build.gradle.kts
android {
    defaultConfig {
        minSdk = 24
        // 触发点在这一行：34 -> 35
        targetSdk = 35
    }
}
```

一个常见误判是把 `compileSdk = 35` 当成触发条件。它只决定你能引用哪些 API，不改运行时行为；behavior-changes 那一页说的是「targeting Android 15 or higher」，措辞只指 targetSdk。

### 「强制」改的是默认值，不是新增能力

在 Android 14 及以下，窗口的内容区默认避开系统栏：内容从状态栏下沿开始、到导航栏上沿结束，所以 `fitsSystemWindows` 这类属性显得像「加分项」。到 Android 15，默认值反了过来：窗口跨满整个显示屏，系统栏画在内容上面。`Window inset changes` 一节的原话是：

> There are two changes related to window insets in Android 15: edge-to-edge is enforced by default, and there are also configuration changes, such as the default configuration of system bars.

「enforced by default」——不是新增了一个开关，是把默认值改成了铺满。原来靠默认值活着的那批布局，一夜之间全部暴露在系统栏下面。

---

## 说法二：哪些栏不再让位

### 判定：真，而且四个栏位是分开改的

`Window inset changes` 下的「Edge-to-edge enforcement」小节，把受影响的 UI 区域列成四组。逐条抄原文。

### 状态栏：透明，顶部 offset 取消

> * **Status bar**
>   + Transparent by default.
>   + The top offset is disabled so content draws behind the status bar unless insets are applied.
>   + `setStatusBarColor` and `R.attr#statusBarColor` are deprecated and have no effect on Android 15.
>   + `setStatusBarContrastEnforced` and `R.attr#statusBarContrastEnforced` are deprecated but still have an effect on Android 15.

四条里最要紧的是第二条：「the top offset is disabled」。以前窗口的顶边被推到状态栏下沿，现在顶边就是屏幕顶边；「unless insets are applied」——不主动处理 insets，内容就画在栏底下。

### 手势导航条：透明，底部 offset 取消

> * **Gesture handle navigation bar**
>   + Transparent by default.
>   + Bottom offset is disabled so content draws behind the system navigation bar unless insets are applied.
>   + `setNavigationBarColor` and `R.attr#navigationBarColor` are deprecated and don't affect gesture navigation.
>   + `setNavigationBarContrastEnforced` and `R.attr#navigationBarContrastEnforced` continue to have no effect on gesture navigation.

### 3 键导航：80% 不透明，底部 offset 取消

> * **3-button navigation**
>   + Opacity set to 80% by default, with color possibly matching the window background.
>   + Bottom offset disabled so content draws behind the system navigation bar unless insets are applied.
>   + `setNavigationBarColor` and `R.attr#navigationBarColor` are set to match the window background by default. The window background must be a color drawable for this default to apply. This API is deprecated but continues to affect 3-button navigation.
>   + `setNavigationBarContrastEnforced` and `R.attr#navigationBarContrastEnforced` is true by default, which adds an 80% opaque background across 3-button navigation.

3 键导航是四个栏位里唯一还有「底」的：80% 不透明度 + 对比度强制默认 true。这意味着同一个 app，用户用手势导航时底部是一块透明区域，切成 3 键导航时底部是一条半透明的条——两种模式下底部要留的高度不一样，这是后面「坑四」的来源。

### display cutout：非浮动窗口一律按 ALWAYS 解释

> * **Display cutout**
>   + `layoutInDisplayCutoutMode` of non-floating windows must be `LAYOUT_IN_DISPLAY_CUTOUT_MODE_ALWAYS`. `SHORT_EDGES`, `NEVER`, and `DEFAULT` are interpreted as `ALWAYS` so that users don't see a black bar caused by the display cutout and appear edge-to-edge.

这一条的影响面比前三条窄但更硬：以前在主题里写 `shortEdges` 想把内容限制在刘海外的 app，在 Android 15 上会被当成 `ALWAYS`，刘海那块区域不再有黑边兜着，内容直接铺进去。官方在同一节里还提了两个连带场景：用 `SHORT_EDGES` / `NEVER` / `DEFAULT` 的非浮动窗口可能启动崩溃（点名 splashscreen，可升级 core-splashscreen 到 1.2.0-alpha01 或更高，或把 `window.attributes.layoutInDisplayCutoutMode` 设成 `always`）；以及「lower-traffic screens」——引导页、登录页、设置页这类不常访问的页面，最容易漏查。

### 四栏并排：谁透明、谁有底

| 栏位 | 默认外观 | 内容区 offset | 颜色 API |
|:-----|:---------|:--------------|:---------|
| 状态栏 | 透明 | 顶部 offset 取消 | `setStatusBarColor` 无效；对比度强制仍有效 |
| 手势导航条 | 透明 | 底部 offset 取消 | `setNavigationBarColor` 无效；对比度强制本来就无效 |
| 3 键导航条 | 80% 不透明 | 底部 offset 取消 | `setNavigationBarColor` 仍有效（按 80% alpha） |
| display cutout | 内容可画入 | 不适用 | `layoutInDisplayCutoutMode` 被按 `ALWAYS` 解释 |

### 「offset 取消」取消的到底是什么

把这一条翻译成布局语言：以前 `decorView` 的内容区是一个「被系统栏夹住」的矩形，高度等于屏幕高减去状态栏和导航栏；现在这个矩形等于整个窗口。系统栏从「占据布局空间」变成了「浮在内容上方的图层」。

所以「遮挡」不是一个新 bug，是坐标系变了：原来所有按「内容区顶边 = 状态栏下沿」写死的布局，现在顶边等于屏幕顶边，多出来的那段正好是状态栏的高度。修法也只有一条路——把这段高度从 insets 里读回来，自己加到 padding 或 margin 上。

---

## 说法三：系统栏颜色 API 全废

### 判定：不准确，三类 API 要分开看

「Android 15 把系统栏颜色 API 全废了」是流传很广的一句话。官方原文里其实有四种不同的状态：无效果、只对某种导航模式无效、仍然有效、deprecated 但未 disabled。把它们并排放：

| API | Android 15 上的实际效果 | 文档措辞 |
|:----|:------------------------|:---------|
| `Window#setStatusBarColor` / `R.attr#statusBarColor` | 无效 | deprecated and have no effect on Android 15 |
| `Window#setNavigationBarColor` / `R.attr#navigationBarColor` | 手势导航无效；3 键导航仍有效（按 80% alpha） | deprecated ... don't affect gesture navigation / continues to affect 3-button navigation |
| `Window#setNavigationBarContrastEnforced` / `R.attr#navigationBarContrastEnforced` | 手势导航本来就无效；3 键导航默认 true | continue to have no effect on gesture navigation / is true by default |
| `Window#setStatusBarContrastEnforced` / `R.attr#enforceStatusBarContrast` | 仍有效 | deprecated but still have an effect on Android 15 |
| `Window#isStatusBarContrastEnforced` | 仍在，读得到值 | 列在 deprecated but not disabled 清单 |

一句话概括：**状态栏的颜色 API 是真废了；导航栏的颜色 API 是半废——手势导航下废，3 键导航下还活着；对比度 API 只有手势导航那条一直无效，其余仍在生效。**

### 3 键导航为什么还认颜色

原文给了默认值的来源：「`setNavigationBarColor` and `R.attr#navigationBarColor` are set to match the window background by default. The window background must be a color drawable for this default to apply.」

也就是说，3 键导航条那 80% 不透明的底，颜色取自窗口背景，但只认 **color drawable**。窗口背景如果是 `@drawable/xxx` 这种非纯色 drawable，这个「自动匹配」就不成立，底会退回到别的取值。想稳定控制 3 键导航条的颜色，仍然得走 `setNavigationBarColor`（或主题里的 `navigationBarColor`），并且接受它被乘上 80% alpha。

### 官方清单原文

`Window inset changes` 节末尾有两份清单，第一份是「deprecated but not disabled」，逐字如下：

> The following APIs are deprecated but not disabled:
>
> * `R.attr#enforceStatusBarContrast`
> * `R.attr#navigationBarColor` (for 3 button navigation, with 80% alpha)
> * `Window#isStatusBarContrastEnforced`
> * `Window#setNavigationBarColor` (for 3 button navigation, with 80% alpha)
> * `Window#setStatusBarContrastEnforced`

第二份是「deprecated and disabled」，对应状态栏颜色那两条：`setStatusBarColor` 与 `R.attr#statusBarColor` 在「Status bar」小节里被明确写成「have no effect on Android 15」。

### 删掉 setStatusBarColor 之后要补什么

旧代码里常见的三行，在 Android 15 上只剩第一行还有副作用（会触发系统栏重新布局），后两行对状态栏已经无效：

```kotlin
// 旧写法：Android 15 上状态栏这两行不再生效
window.statusBarColor = Color.TRANSPARENT
window.statusBarColor = ContextCompat.getColor(this, R.color.brand_surface)
window.navigationBarColor = Color.TRANSPARENT
```

删掉之后要补的是「背景自己画」：把想铺到状态栏下的颜色交给根布局或 AppBar 的背景，再让内容用 insets 让位。

```xml
<!-- 根布局自己承担状态栏区域的底色，不依赖 window 的 statusBarColor -->
<LinearLayout
    android:id="@+id/root"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:orientation="vertical"
    android:background="@color/brand_surface">
    <!-- 内容 -->
</LinearLayout>
```

---

## 说法四：还能不能退出去

### Android 15 的退出口

`Behavior changes: Apps targeting Android 16 or higher` 这一页在讲退出口消失时，顺带把 Android 15 的退出口写清楚了：

> Android 15 enforced edge-to-edge for apps targeting Android 15 (API level 35), but your app could opt-out by setting `R.attr#windowOptOutEdgeToEdgeEnforcement` to `true`.

对应到主题里：

```xml
<!-- res/values-v35/themes.xml -->
<resources>
    <style name="Theme.App" parent="Theme.Material3.DayNight.NoActionBar">
        <item name="android:windowOptOutEdgeToEdgeEnforcement">true</item>
    </style>
</resources>
```

放在 `values-v35` 下，是为了让旧系统不解析这个属性（老平台的资源解析器遇到未知的 `android:` 属性可能报错）。

### Android 16：deprecated 且 disabled

> For apps targeting Android 16 (API level 36), `R.attr#windowOptOutEdgeToEdgeEnforcement` is deprecated and disabled, and your app can't opt-out of going edge-to-edge.

注意措辞是「deprecated **and** disabled」，不是只标废：属性还在，但不再起作用。

### 那个反直觉的例外

同一个属性，效果取决于**设备**而不只是 app 的 targetSdk。官方紧接着列了两条：

> * If your app targets Android 16 (API level 36) and is running on an Android 15 device, `R.attr#windowOptOutEdgeToEdgeEnforcement` continues to work.
> * If your app targets Android 16 (API level 36) and is running on an Android 16 device, `R.attr#windowOptOutEdgeToEdgeEnforcement` is disabled.

| targetSdk | 设备 Android 15 | 设备 Android 16 |
|:----------|:----------------|:----------------|
| 35 | 退出口有效 | 退出口有效（属性对 targetSdk 35 未被 disabled） |
| 36 | 退出口**仍有效** | 退出口被 disabled |

第二行左侧那格是文档明写的，也是「我们升到 targetSdk 36 了，那个属性早没用了」这句话错的地方：同一个 APK，装在 Android 15 设备上还能退，装在 Android 16 设备上才不能退。判断一个开关是否生效，得把 targetSdk 和设备 API 两个维度一起看。

### 用退出口的正确姿势

Android 16 那一页给的建议是反着来的：测试时把 `windowOptOutEdgeToEdgeEnforcement` 的用法**删干净**，这样 app 在 Android 15 设备上也会走 edge-to-edge 路径：

> For testing in Android 16, ensure your app supports edge-to-edge and remove any use of `R.attr#windowOptOutEdgeToEdgeEnforcement` so that your app also supports edge-to-edge on an Android 15 device.

换句话说，退出口是一个有时间上限的缓冲：targetSdk 35 阶段能用，targetSdk 36 阶段只在 Android 15 设备上还能用，再往后就没得退。把它当长期方案，等于把迁移工作攒到没有退路的那一天。

---

## 说法五：处理 insets 只需要「状态栏高度」

### 判定：不够，官方把 insets 分成至少四类

`Display content edge-to-edge in views` 页在「Handle overlaps using insets」一节列了三类，Compose 的 insets 指南又补上了输入法那一类：

| 类型 | Views 写法 | Compose 写法 | 用在哪 |
|:-----|:-----------|:-------------|:-------|
| 系统栏 | `WindowInsetsCompat.Type.systemBars()` | `WindowInsets.systemBars` | 可点击控件、需要让位的固定栏 |
| 刘海 | `WindowInsetsCompat.Type.displayCutout()` | `WindowInsets.displayCutout` | 刘海/挖孔区域的 padding |
| 系统手势区 | `WindowInsetsCompat.Type.systemGestures()` | `WindowInsets.systemGestures` | 底部弹层、轮播、游戏滑动区 |
| 输入法 | `WindowInsetsCompat.Type.ime()` | `WindowInsets.ime` | 输入框所在的底部区域 |

原文对三类的定位是：system bars insets「best for views that are tappable and that must not be visually obscured by the system bars」；display cutout insets「for areas where there may be a screen cutout due to the shape of the device」；system gesture insets「for gesture-navigational areas used by the system that take priority over your app」。

只取 `systemBars()` 的 top，是把四类塌缩成了一类：横屏时刘海跑到侧边（切不到）、键盘弹出时底部遮挡（切不到）、手势区冲突（切不到）。

### Views 侧：先调 enableEdgeToEdge

```kotlin
// 示例：按官方「Enable edge-to-edge display」片段改写
override fun onCreate(savedInstanceState: Bundle?) {
    super.onCreate(savedInstanceState)
    WindowCompat.enableEdgeToEdge(window)
    setContentView(R.layout.activity_main)
}
```

在 Android 15+ 设备上、targetSdk ≥ 35 时这一步是系统默认做的；显式调用主要是给旧版本补齐同样的行为，让同一套布局逻辑在所有版本上成立。文档描述的默认效果是：

> By default, `enableEdgeToEdge()` makes the system bars transparent, except on 3-button navigation mode where the navigation bar gets a translucent scrim. The colors of the system icons and the scrim are adjusted based on the system light or dark theme.

### 监听器：systemBars + margin

```kotlin
// 示例：官方 system bar insets 片段
ViewCompat.setOnApplyWindowInsetsListener(fab) { v, windowInsets ->
    val insets = windowInsets.getInsets(WindowInsetsCompat.Type.systemBars())
    v.updateLayoutParams<MarginLayoutParams> {
        leftMargin = insets.left
        bottomMargin = insets.bottom
        rightMargin = insets.right
    }
    WindowInsetsCompat.CONSUMED
}
```

### padding 还是 margin：updatePadding 与 updateLayoutParams

官方给这段示例的注释写得很直白：「Apply the insets as a margin to the view ... you can also update the view padding if that's more appropriate.」两者的区别是内容会不会被压缩：

- 用 **margin**：控件整体往里挪，自身尺寸不变，适合 FAB、悬浮按钮这类不该被拉伸的元素。
- 用 **padding**：控件背景仍铺到屏幕边缘，内容往里缩，适合列表、滚动容器、带背景的整页。

### 系统栏 + 刘海一起取

```kotlin
// 示例：官方 display cutout insets 片段（RecyclerView）
ViewCompat.setOnApplyWindowInsetsListener(binding.recyclerView) { v, insets ->
    val bars = insets.getInsets(
        WindowInsetsCompat.Type.systemBars() or WindowInsetsCompat.Type.displayCutout()
    )
    v.updatePadding(
        left = bars.left,
        top = bars.top,
        right = bars.right,
        bottom = bars.bottom,
    )
    WindowInsetsCompat.CONSUMED
}
```

原文要求「take the logical *or* of the system bars and the display cutout types」——用 `or` 合并两个类型再一次性取，取到的四个方向是两者的并集。

### 手势区：systemGestures

```kotlin
// 示例：官方 system gesture insets 片段
ViewCompat.setOnApplyWindowInsetsListener(view) { v, windowInsets ->
    val insets = windowInsets.getInsets(WindowInsetsCompat.Type.systemGestures())
    v.updatePadding(insets.left, insets.top, insets.right, insets.bottom)
    WindowInsetsCompat.CONSUMED
}
```

文档点名的使用场景是底部弹层、游戏里的滑动、用 `ViewPager2` 做的轮播；并说明 Android 10 及以上的手势 insets 包含底部的手势条和左右两侧的返回手势区。

### ime：键盘高度不是 systemBars

```kotlin
// 示例：ime 与 systemBars 取较大值，避免键盘收起时底部留白
ViewCompat.setOnApplyWindowInsetsListener(root) { v, insets ->
    val ime = insets.getInsets(WindowInsetsCompat.Type.ime())
    val bars = insets.getInsets(WindowInsetsCompat.Type.systemBars())
    v.updatePadding(bottom = maxOf(ime.bottom, bars.bottom))
    WindowInsetsCompat.CONSUMED
}
```

`systemBars()` 不包含输入法；键盘弹起时底部被遮住的是 ime 那一份。取 `maxOf` 而不是相加，是因为键盘可见时导航栏通常已经被键盘盖住，相加会在键盘上方多出一段空白。

### CONSUMED 与 API 29 及以下的兄弟派发

`WindowInsetsCompat.CONSUMED` 会阻止 insets 继续传给子 view，避免「外层加了 padding、内层又加一次」。但官方专门写了一节提醒它在旧版本上的副作用：

> However, on devices that run Android 10 (API level 29 and earlier), insets aren't dispatched to siblings after calling `WindowInsetsCompat.CONSUMED`, which can cause unintended visual overlap.

也就是说，在 Android 10 及以下，父容器消费掉 insets 之后，同一层级的兄弟 view 收不到 insets，可能直接压到导航栏上。官方给的修法是消费之前先装一层兼容派发，要求 AndroidX Core / Core-ktx 1.16.0-alpha01 或更高：

```kotlin
// 示例：官方 installCompatInsetsDispatch 片段
val rootView = findViewById<View>(R.id.main)
// Call before consuming insets
ViewGroupCompat.installCompatInsetsDispatch(rootView)
```

### RecyclerView：clipToPadding=false

```xml
<!-- 示例：官方 RecyclerView 片段 -->
<androidx.recyclerview.widget.RecyclerView
    android:id="@+id/recycler_view"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:clipToPadding="false"
    app:layoutManager="androidx.recyclerview.widget.LinearLayoutManager" />
```

`clipToPadding="false"` 的作用是让 padding 跟着列表项一起滚动：静止时首项在状态栏下、末项在导航栏上，滚动起来列表项能滑到系统栏下面去，而不是被 padding 那块区域裁掉。

### Material 组件：谁自动，谁要 fitsSystemWindows

`Display content edge-to-edge in views` 页的「Material components」一节：

> Many views-based Android Material Components (com.google.android.material) automatically handle insets, including `BottomAppBar`, `BottomNavigationView`, `NavigationRailView` and `NavigationView`. However, `AppBarLayout` doesn't automatically handle insets. Add `android:fitsSystemWindows="true"` to handle top insets.

```xml
<!-- 示例：AppBarLayout 需要显式打开 fitsSystemWindows -->
<com.google.android.material.appbar.AppBarLayout
    android:layout_width="match_parent"
    android:layout_height="wrap_content"
    android:fitsSystemWindows="true">
    <com.google.android.material.appbar.MaterialToolbar
        android:id="@+id/toolbar"
        android:layout_width="match_parent"
        android:layout_height="?attr/actionBarSize" />
</com.google.android.material.appbar.AppBarLayout>
```

同一节还点了 `BottomSheet`、`SideSheet` 和自定义容器：这些要自己用 `ViewCompat.setOnApplyWindowInsetsListener` 加 padding；`RecyclerView` 除了监听器还要 `clipToPadding="false"`。

### Compose 侧：Scaffold 的 contentWindowInsets

```kotlin
// 示例：Scaffold 把 insets 换算成 innerPadding 交给内容
Scaffold(
    contentWindowInsets = WindowInsets.systemBars,
) { innerPadding ->
    LazyColumn(
        modifier = Modifier.fillMaxSize(),
        contentPadding = innerPadding,
    ) {
        items(items) { item -> ListItemRow(item) }
    }
}
```

`Scaffold` 的 `contentWindowInsets` 决定它把哪些 insets 折算进 `innerPadding`；不显式传时用它的默认值。内容拿到 `innerPadding` 后，滚动容器应当把它当 `contentPadding`，这样列表项能滚到栏下面。

### Compose 侧：consumeWindowInsets 与 imePadding

外层已经按 `innerPadding` 让过位之后，内层再取一次同样的 insets 就会重复让位。`consumeWindowInsets` 的作用是把已经用掉的那份从后续的 insets 里扣掉：

```kotlin
// 示例：外层让位后声明「这部分已经消费」，内层不重复加
Scaffold { innerPadding ->
    Column(
        modifier = Modifier
            .fillMaxSize()
            .padding(innerPadding)
            .consumeWindowInsets(innerPadding),
    ) {
        SearchField()
        ResultList()
    }
}
```

```kotlin
// 示例：windowInsetsPadding 与 imePadding 的两种写法
Box(
    modifier = Modifier
        .fillMaxSize()
        .windowInsetsPadding(WindowInsets.safeDrawing),
) {
    Content()
}

Column(
    modifier = Modifier
        .fillMaxSize()
        .imePadding(),
) {
    MessageList(modifier = Modifier.weight(1f))
    InputBar()
}
```

`WindowInsets.safeDrawing` 是 Compose 指南里定义的「安全」组合类型之一，另外两个是 `safeGestures`（防手势冲突）和 `safeContent`（两者并集）。原文对 `safeDrawing` 的描述是「protect content that shouldn't be drawn underneath any system UI」。

### M3 自动，M2 手动

`Window inset changes` 一节把 Compose 侧分成两档：

> If your app uses Material 3 Components (`androidx.compose.material3`) in compose, such as `TopAppBar`, `BottomAppBar`, and `NavigationBar`, these components are likely *not* impacted because they automatically handle insets.
>
> If your app is using Material 2 Components (`androidx.compose.material`) in Compose, these components don't automatically handle insets. However, you can get access to the insets and apply them manually. In androidx.compose.material 1.6.0 and later, use the `windowInsets` parameter to apply the insets manually for `BottomAppBar`, `TopAppBar`, `BottomNavigation`, and `NavigationRail`. Likewise, use the `contentWindowInsets` parameter for `Scaffold`.

---

## 常见坑

### 坑一：双重 padding

外层用 `fitsSystemWindows` 或 `Scaffold` 的 `innerPadding` 让过一次，内层又调一次 `getInsets(systemBars())`，结果是两倍的状态栏高度。表现是标题栏下方多出一块空白，或者底部导航上方多出一条空白带。判断方法：把内层监听器临时改成直接返回 `WindowInsetsCompat.CONSUMED`，看空白是否消失。

### 坑二：只护状态栏，忘了 ime 与 cutout

`getInsets(Type.systemBars()).top` 只解决顶部遮挡。底部有输入框的页面，键盘弹起时输入框被盖住；横屏时刘海在侧边，内容被切掉一角。这两处都得单独取 `ime()` 和 `displayCutout()`。

### 坑三：横屏时 cutout 在侧边

`Display content edge-to-edge in views` 明确写了：「When the device screen is in landscape mode, the cutout may be on the vertical edge.」只处理 `top` 的代码在横屏下等于没处理。取 cutout 时要把 `left` / `right` 一起用上。

### 坑四：手势条与 3 键导航高度不同

手势导航下底部是透明区域，3 键导航下是 80% 不透明的条，两者的 inset 高度并不相同；而且同一台设备上用户随时可以切换导航方式。写死一个「48dp 底部留白」的代码，在另一种模式下要么留多了、要么还是被遮。正确做法是每次 insets 回调都重新取 `systemBars().bottom`。

### 坑五：状态栏图标深浅

状态栏变透明之后，图标颜色不再由系统按背景自动兜底。官方在「System bar icons」一节给的写法：

```kotlin
// 示例：浅色状态栏图标（深色背景时用）
WindowCompat.getInsetsController(window, window.decorView)
    .isAppearanceLightStatusBars = false
```

同一节还说明 `enableEdgeToEdge` 会让图标颜色跟着系统明暗主题走；`androidx.activity` 里接受 `SystemBarStyle` 的重载，就是用来在「浅色页面 + 深色图标」这类自定义场景下覆盖默认判断的。深色背景配深色图标，是 edge-to-edge 之后最常见的「看起来像图标消失了」的原因。

### 坑六：自定义背景保护

如果要在 3 键导航条或状态栏后面自己铺一层保护色，官方给的取高度方式是：3 键导航用 `WindowInsets.Type#tappableElement()`，状态栏用 `WindowInsets.Type#statusBars`。想要渐变保护，可以用 `androidx.core.view.insets.ProtectionLayout` 包住布局再 `setProtections(listOf(GradientProtection(...)))`，要求 androidx-core 1.16.0-beta01 或更高；文档还专门提醒「Don't create a translucent gesture navigation bar」。

---

## 逐条判完：五句话的结论

| 说法 | 判定 | 一句话依据 |
|:-----|:-----|:-----------|
| ① 被强制的是谁 | 真，要补条件 | targetSdk ≥ 35 且设备 Android 15+；targetSdk 34 不受影响，旧设备也不受影响 |
| ② 哪些栏不再让位 | 真 | 状态栏/手势条透明、3 键条 80%、cutout 按 ALWAYS 解释，四者的 offset 全取消 |
| ③ 系统栏颜色 API 全废 | 不准确 | `setStatusBarColor` 无效；`setNavigationBarColor` 只对手势导航无效；对比度 API 仍有效 |
| ④ 还能退出去 | 有条件 | Android 15 可用 `windowOptOutEdgeToEdgeEnforcement`；Android 16 上对 targetSdk 36 deprecated and disabled；但同 app 跑在 Android 15 设备上仍有效 |
| ⑤ 处理 insets 只要状态栏 | 不够 | systemBars / displayCutout / systemGestures / ime 四类，各有各的取法 |

把五行合起来，标题那句话的准确版本是：**targetSdk 升到 35 的 app 在 Android 15 及以上设备上会被系统强制 edge-to-edge——状态栏、手势导航条、display cutout 都不再让位，3 键导航条还留着 80% 的底；状态栏颜色 API 失效、导航栏颜色 API 只对手势导航失效；Android 15 上还有退出口，Android 16 起对 targetSdk 36 关闭；要修好遮挡，得按类型取 systemBars、displayCutout、systemGestures、ime 四类 insets。**

---

## 没有设备时怎么自查

本机没有 Android 构建环境，下面这些是能静态做的检查，按顺序跑：

```bash
# 1. 找出所有给系统栏上色的调用（Android 15 上状态栏那两条已无效）
grep -rn "setStatusBarColor\|statusBarColor\|setNavigationBarColor\|navigationBarColor" app/src/main --include=*.kt --include=*.java --include=*.xml

# 2. 找出主题里的退出口与刘海模式
grep -rn "windowOptOutEdgeToEdgeEnforcement\|layoutInDisplayCutoutMode" app/src/main/res

# 3. 找出可能自动让位的容器，确认是不是需要手动补
grep -rn "fitsSystemWindows\|clipToPadding\|contentWindowInsets\|consumeWindowInsets\|imePadding" app/src/main
```

检查完再对照三处原文，别照二手总结改代码：

- [Behavior changes: Apps targeting Android 15 or higher](https://developer.android.com/about/versions/15/behavior-changes-15)（「Window inset changes」节，栏位默认值、废弃 API 清单、cutout）
- [Behavior changes: Apps targeting Android 16 or higher](https://developer.android.com/about/versions/16/behavior-changes-16)（「Edge to edge opt-out going away」节）
- [Display content edge-to-edge in views](https://developer.android.com/develop/ui/views/layout/edge-to-edge)（enableEdgeToEdge、三类 insets、Material 组件、clipToPadding、ProtectionLayout）
- [About window insets（Compose）](https://developer.android.com/develop/ui/compose/layouts/insets)（WindowInsets 类型表、safeDrawing / safeGestures / safeContent）

真机验证这一步本文没做，留给有设备的环境。要做的话，最小矩阵是：Android 15 与 Android 16 各一台，手势导航与 3 键导航各切一次，竖屏与横屏各一次，浅色与深色主题各一次，键盘弹起一次；每个组合看四个位置——顶部标题是否被状态栏压住、底部按钮是否被导航条压住、横屏时左右是否被刘海切掉、输入框是否被键盘盖住。
