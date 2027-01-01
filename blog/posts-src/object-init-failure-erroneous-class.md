---
title: "object 初始化失败就废了"
description: "object 的 init 抛一次异常，同一个类加载器里就不再重试：第一次是 ExceptionInInitializerError，之后只剩 NoClassDefFoundError。JLS 12.4.2 的 erroneous 标记、javap 里的 <clinit>，以及 lazy 为什么能重试。"
date: 2027-01-01 15:26:00
category: Kotlin
tags: ["Kotlin", "JVM", "类初始化", "异常处理"]
read_time: 11
slug: object-init-failure-erroneous-class
---

## object 初始化失败就废了

`object` 的 `init` 块里抛一次异常，这个 object 在当前类加载器里就作废了。第一次访问它，拿到的是 `ExceptionInInitializerError`，message 是 `null`，原始异常藏在 `cause` 里；从第二次开始，拿到的是 `NoClassDefFoundError: Could not initialize class Boom`——原始异常的类型不在 message 里，堆栈顶部只指向这一次的访问点。再往后每次访问都是同一个结果：不重试，也不恢复。

这不是 Kotlin 的规则，是 JVM 的规则。JLS §12.4.2 把「初始化失败」写成了类的一个终态：Class 对象被标成 erroneous，之后的初始化请求在第一步就抛 `NoClassDefFoundError`。Kotlin 的 `object`、`companion object`、顶层 `val` 落到字节码里都是某个类的 `<clinit>`，所以这条规则原样适用。Java 的 `static {}` 块也一样。

下面把「一次初始化 vs 可重试」和「第一次访问 vs 再次访问」摆成 2×2，四个格子各给一段真实输出，再回头看 JLS 的条文、`javap` 的字节码，以及修法。复现环境：Temurin JDK 17.0.21.1+2、kotlinc 2.5.0，命令与输出都在文中。

## 四格表：两轴定住所有情况

| 初始化方式 | 第一次访问 | 再次访问 |
|:-----------|:-----------|:---------|
| 一次初始化（`object` / `companion object` / 顶层 `val`） | `ExceptionInInitializerError`，message 为 `null`，cause 是原始异常 | `NoClassDefFoundError: Could not initialize class X`，cause 里还挂着第一次那个 `ExceptionInInitializerError` |
| 可重试（`val x by lazy`） | 原始异常，如 `IllegalStateException` | 还是原始异常；每次访问都重新执行一次初始化 lambda |

四格的差别只有一处：失败之后，那个类有没有被标成 erroneous。一次初始化走的路径会在失败时打上标记，之后所有访问都在第一步被挡下；`by lazy` 不存在类初始化这回事，初始化 lambda 只是一个普通函数，`_value` 没写成之前，每次 `getValue()` 都会再调用它一次。

### 四格从哪来：一份源码，一次编译

```kotlin
// Probe.kt
package p

object Boom {
    init { throw IllegalStateException("init failed") }
    val x = 1
}

class HasCompanion {
    companion object {
        init { throw IllegalStateException("companion init failed") }
        val y = 2
    }
}

class MyError(msg: String) : Error(msg)

object ErrBoom {
    init { throw MyError("error subclass in init") }
    val z = 3
}

val lazyVal: Int by lazy { throw IllegalStateException("lazy failed") }
```

```kotlin
// TopLevel.kt —— 顶层 val 单独放一个文件，原因见后文「同一文件里的顶层 val」
package p

val topLevel: Int = throw IllegalStateException("top-level init failed")
```

探针外壳只做一件事：逐个调用、把异常类名、message 和整条 cause 链打印出来。

```kotlin
fun tryCall(name: String, block: () -> Unit) {
    try {
        block()
        println("$name -> ok")
    } catch (t: Throwable) {
        val chain = StringBuilder()
        var c: Throwable? = t
        var count = 0
        while (c != null && count < 5) {
            chain.append(" <- ").append(c.javaClass.name).append(": ").append(c.message)
            c = c.cause
            count++
        }
        val top = t.stackTrace.firstOrNull()?.toString() ?: ""
        println("$name -> ${t.javaClass.simpleName} | msg=${t.message}")
        println("    chain:$chain")
        println("    topFrame=$top")
    }
}
```

外壳抓的是 `Throwable`，不是 `Exception`——四个格子里有三种异常都直接或间接继承 `Error`，写 `catch (e: Exception)` 一行都抓不到，后面单开一节。

```bash
kotlinc Probe.kt TopLevel.kt -include-runtime -d probe.jar
java -jar probe.jar
```

编译约 7 秒（kotlinc 2.5.0，JRE 17.0.21.1+2）。下面四格是这份程序输出的节选（每个格子去掉了一两行空白）。

### 第一格：object，第一次访问 → ExceptionInInitializerError

```text
object 1st -> ExceptionInInitializerError | msg=null
    chain: <- java.lang.ExceptionInInitializerError: null <- java.lang.IllegalStateException: init failed
    topFrame=p.ProbeKt.main$lambda$0(Probe.kt:65)
```

message 是 `null`，`init failed` 在 cause 里。`topFrame` 指向访问点（`main` 里读 `Boom.x` 的那行），不是 `Boom.<clinit>`——排查时直接看堆栈，看到的是「谁在访问 Boom」，真正的抛出点在 `Caused by` 的下一层。

### 第二格：object，再次访问 → NoClassDefFoundError

```text
object 2nd -> NoClassDefFoundError | msg=Could not initialize class p.Boom
    chain: <- java.lang.NoClassDefFoundError: Could not initialize class p.Boom <- java.lang.ExceptionInInitializerError: Exception java.lang.IllegalStateException: init failed [in thread "main"]
    topFrame=p.ProbeKt.main$lambda$1(Probe.kt:66)
```

`Could not initialize class <全限定名>` 是 HotSpot 的文案：JLS 只要求抛 `NoClassDefFoundError`，不规定 message，JDK 17 的这个 message 带包名。

cause 链上还有内容：HotSpot 把第一次的 `ExceptionInInitializerError` 存了下来，第二次的 `NoClassDefFoundError` 把它挂在 `cause` 上，message 文本里带原来的异常类型和线程名。信息没有真的丢光，但默认的异常打印只看最外层这一条；很多日志采集只取 `getMessage()`，端上就只剩 `Could not initialize class p.Boom`。`[in thread "main"]` 是 HotSpot 拼进去的字符串，不是 cause 的 message。

### 第三格：by lazy，第一次访问 → 原始异常

```text
lazy 1st -> IllegalStateException | msg=lazy failed
    chain: <- java.lang.IllegalStateException: lazy failed
    topFrame=p.ProbeKt$lazyVal$2.invoke(Probe.kt:15)
```

不包装，不经过类初始化，堆栈直接落在 lambda 里；`IllegalStateException` 原样抛出，message 原样保留。

### 第四格：by lazy，再次访问 → 还是原始异常

```text
lazy 2nd -> IllegalStateException | msg=lazy failed
lazy 3rd -> IllegalStateException | msg=lazy failed
```

连读三次，三次都失败、三次都是同一条异常，每次都要重新走 lambda。也就是说 `lazy` 的初始化块如果有副作用（打日志、发一次 HTTP、写临时文件），失败时这些副作用会跟着每次访问重放。这一点在后面用 `javap` 说明。

## 报错落在哪个类上：object、companion、顶层 val 各不相同

### object：错误类名就是它自己

`Could not initialize class p.Boom`，类名就是那个 object 的名字，和直觉一致。

### companion：错误类名是外层类

```text
companion 1st -> ExceptionInInitializerError | msg=null
    chain: <- java.lang.ExceptionInInitializerError: null <- java.lang.IllegalStateException: companion init failed
companion 2nd -> NoClassDefFoundError | msg=Could not initialize class p.HasCompanion
    chain: <- java.lang.NoClassDefFoundError: Could not initialize class p.HasCompanion <- java.lang.ExceptionInInitializerError: Exception java.lang.IllegalStateException: companion init failed [in thread "main"]
```

报的是 `p.HasCompanion`，不是 `HasCompanion$Companion`。原因在字节码里：companion 的 `init` 块被编进外层类的 `<clinit>`，erroneous 标记也打在外层类的 Class 对象上。所以 companion 初始化失败等于整个外层类废掉，哪怕这个类的构造函数从来没被调用过。

### 顶层 val：错误类名是文件类

```text
topLevel 1st -> ExceptionInInitializerError | msg=null
    chain: <- java.lang.ExceptionInInitializerError: null <- java.lang.IllegalStateException: top-level init failed
topLevel 2nd -> NoClassDefFoundError | msg=Could not initialize class p.TopLevelKt
```

顶层声明没有自己的类，Kotlin 把它放进 `TopLevelKt`（文件名 + `Kt`）。一个文件里所有顶层 `val` 共享这个类的 `<clinit>`，按文本顺序赋值；其中一条抛异常，整个类就被标成 erroneous。那些在它之前已经赋值成功的兄弟属性同样读不出来——访问它们要走 `getstatic`，而 JLS 的初始化检查看到 erroneous 就直接抛 `NoClassDefFoundError`，连字段里那点已写好的值都不给读。

### 同一文件里的顶层 val，会让 main 都进不去

第一次编译时，`val topLevel` 就写在 `Probe.kt` 里，而 `main` 也在 `Probe.kt` 里——同一个类 `ProbeKt`。运行结果不是四格表，而是：

```text
Exception in thread "main" java.lang.ExceptionInInitializerError
Caused by: java.lang.IllegalStateException: top-level init failed
	at p.ProbeKt.<clinit>(Probe.kt:15)
```

JVM 启动要先初始化主类、再进 `main`，`<clinit>` 一抛，`main` 一行都没执行，进程直接退出。把顶层 val 挪到 `TopLevel.kt` 之后（上面那一版），`main` 才跑得起来，四格才被打出来。这不是测试技巧：CLI 小工具、脚本化入口、`main` 与顶层常量同文件的项目，都会遇到「什么都没干进程就退出，栈顶是 `<clinit>`」。

## JLS 12.4.2 的判定表：抛一次，标一次，之后一律 NoClassDefFoundError

§12.4.2 给类初始化定义了一张状态机：未初始化、正在初始化（记着是哪个线程）、已初始化、erroneous。下面四段原文对应四个动作。

### 先看包装：只有非 Error 才包

> If the class of E is not `Error` or one of its subclasses, then create a new instance of the class `ExceptionInInitializerError`, with E as the argument, and use this object in place of E in the following step.

抛出的 E 不是 `Error` 子类，就新建一个 `ExceptionInInitializerError` 并以 E 为参数，在下一步里替换掉 E；是 `Error` 子类，就原样带着走。这解释了第一格里 message 为 `null` 的 `ExceptionInInitializerError`：构造时传的是 cause，没有 message。

### 再看标记：无论包不包，都标 erroneous

> Acquire `LC`, label the `Class` object for C as erroneous, notify all waiting threads, release `LC`, and complete this procedure abruptly with reason E or its replacement as determined in the previous step.

`LC` 是这个类的初始化锁。包装与否都不影响后果：这次初始化失败，类就被打上 erroneous 标记，并通知所有等待中的线程。抛自定义 `Error` 的那一组验证见「边界」。

### 之后再访问：第一步就抛 NoClassDefFoundError

> If the `Class` object for C is in an erroneous state, then initialization is not possible. Release `LC` and throw a `NoClassDefFoundError`.

这条在过程里排第 5 步，位置在「是否正在初始化」「是否已初始化」之后、执行任何初始化代码之前。所以再次访问不会再执行 `<clinit>` 里的任何一行，也不会重新产生原始异常；想靠「重试一次就好了」的逻辑写在 `<clinit>` 里，一行都轮不到它跑。

### 第三次、第四次：没有「再来一次」的窗口

JLS 给类定义的状态里没有「失败但可重试」这一格，只有 erroneous，而且没有从 erroneous 回到未初始化的路径。因此第二次和第一百次的行为没有区别；能重置的只有换一个类加载器，或者重启 JVM。

### 并发：后来的线程在锁上等，等到的是别人的失败

```kotlin
object SlowThread {
    init {
        Thread.sleep(600)
        throw IllegalStateException("slow init failed")
    }
    val w = 4
}
```

两个线程：A 在 t0 立即读 `SlowThread.w`，B 在 t0+100ms 读同一个属性（时间以 `System.nanoTime()` 计，取整到毫秒）：

```text
A: started@3ms ended@604ms ExceptionInInitializerError
B: started@104ms ended@604ms NoClassDefFoundError
```

A 走完整个 600ms 的 sleep 才抛 `ExceptionInInitializerError`；B 在 104ms 进入，卡在初始化锁上等到 604ms，拿到的却是 `NoClassDefFoundError`。按 §12.4.2 的过程：B 检查状态时发现「别的线程正在初始化」，释放锁并阻塞等待；醒来回到第 1 步，看到 erroneous，第 5 步直接抛。

多线程不改变结局，只改变谁拿到哪一种异常：先到的线程拿到带原因的那份，被阻塞的线程拿到类名那份，而且堆栈顶是它自己的访问点。这也是为什么线上偶发「同一处代码两拨人报不同错」——不是两处 bug，是同一个类初始化失败了两次。

## 字节码：object 只是一个带 INSTANCE 和 static {} 的普通类

### javap -p 看字段与方法

```bash
javap -p -classpath probe.jar p.Boom
```

```text
Compiled from "Probe.kt"
public final class p.Boom {
  public static final p.Boom INSTANCE;
  private static final int x;
  private p.Boom();
  public final int getX();
  static {};
}
```

`object` 被编译成 `final class`，单例放在 `public static final` 字段 `INSTANCE` 上，构造函数是 `private`，`init` 块和属性初始化一起进了 `static {}`。没有匿名类、没有代理、没有运行时注册表——就是一个普通的类加一个静态初始化块。

### <clinit> 里先建 INSTANCE，再跑 init 块

```text
  static {};
    Code:
       0: new           #2                  // class p/Boom
       3: dup
       4: invokespecial #18                 // Method "<init>":()V
       7: putstatic     #21                 // Field INSTANCE:Lp/Boom;
      10: new           #23                 // class java/lang/IllegalStateException
      13: dup
      14: ldc           #25                 // String init failed
      16: invokespecial #28                 // Method java/lang/IllegalStateException."<init>":(Ljava/lang/String;)V
      19: athrow
```

三件事在同一个 `<clinit>` 里：`new` + `<init>` 造对象、`putstatic INSTANCE` 存引用、然后才是 `init { throw ... }` 对应的几条字节码。注意 `putstatic` 在 `athrow` 之前：异常抛出时 `INSTANCE` 字段里已经有一个对象了。但这对后续访问没有意义——任何读 `Boom.x` 的代码编译出来都是 `getstatic Boom.INSTANCE; invokevirtual getX()`，`getstatic` 触发初始化检查，直接 `NoClassDefFoundError`。所以不要指望能通过各种绕路拿到一个「半成品但能用」的单例。

### companion 的 <clinit> 挂在外层类上

```text
$ javap -p -classpath probe.jar p.HasCompanion
public final class p.HasCompanion {
  public static final p.HasCompanion$Companion Companion;
  private static final int y;
  public p.HasCompanion();
  public static final int access$getY$cp();
  static {};
}
```

```text
  static {};
       0: new           #19                 // class p/HasCompanion$Companion
       3: dup
       4: aconst_null
       5: invokespecial #22                 // Method p/HasCompanion$Companion."<init>":(Lkotlin/jvm/internal/DefaultConstructorMarker;)V
       8: putstatic     #26                 // Field Companion:Lp/HasCompanion$Companion;
      11: new           #28                 // class java/lang/IllegalStateException
      14: dup
      15: ldc           #30                 // String companion init failed
      17: invokespecial #33                 // Method java/lang/IllegalStateException."<init>":(Ljava/lang/String;)V
      20: athrow
```

companion 实例放在外层类的 `Companion` 字段里，它的 `init` 与外层类的静态初始化是同一段代码（编译器还产出了 `HasCompanion$Companion` 这个类，但其中的初始化代码已经被提到外层类的 `<clinit>`）。`y` 也被提到外层类的 `private static final int`，另有一个合成的 `access$getY$cp()` 访问器。这解释了第二格里为什么错误类名是 `p.HasCompanion`。

### 顶层 val 挂在 FileKt 上

```text
$ javap -p -classpath probe.jar p.TopLevelKt
Compiled from "TopLevel.kt"
public final class p.TopLevelKt {
  private static final int topLevel;
  public static final int getTopLevel();
  static {};
}
```

顶层 val 变成 `FileKt` 类里的私有静态字段加一个公有 getter，读属性一律走 getter，getter 里的 `getstatic` 触发类初始化。文件名改了，类名跟着改——所以一个顶层 val 读文件失败，报错里的类名往往和你写的代码对不上号，只对得上文件名。

## lazy 为什么能重试：_value 只在 invoke 返回之后才写

### SynchronizedLazyImpl.getValue 的两个判断

`by lazy` 默认的委托实现是 `kotlin.SynchronizedLazyImpl`，从 `probe.jar` 里解出它的字节码：

```bash
javap -p -c -classpath probe.jar kotlin.SynchronizedLazyImpl | sed -n '/public T getValue/,/Exception table/p'
```

```text
  public T getValue();
    Code:
       0: aload_0
       1: getfield      #38                 // Field _value:Ljava/lang/Object;
       4: astore_1
       5: aload_1
       6: getstatic     #34                 // Field kotlin/UNINITIALIZED_VALUE.INSTANCE:Lkotlin/UNINITIALIZED_VALUE;
       9: if_acmpeq     14
      12: aload_1
      13: areturn
      14: aload_0
      15: getfield      #41                 // Field lock:Ljava/lang/Object;
      18: astore_2
      19: aload_2
      20: monitorenter
      ...
      24: aload_0
      25: getfield      #38                 // Field _value:Ljava/lang/Object;
      32: getstatic     #34                 // Field kotlin/UNINITIALIZED_VALUE.INSTANCE:...
      35: if_acmpeq     43
      ...
      43: aload_0
      44: getfield      #28                 // Field initializer:Lkotlin/jvm/functions/Function0;
      51: invokeinterface #58,  1           // InterfaceMethod kotlin/jvm/functions/Function0.invoke:()Ljava/lang/Object;
      56: astore        5
      58: aload_0
      59: aload         5
      61: putfield      #38                 // Field _value:Ljava/lang/Object;
      64: aload_0
      65: aconst_null
      66: putfield      #28                 // Field initializer:Lkotlin/jvm/functions/Function0;
      69: aload         5
      71: nop
      72: astore_3
      73: aload_2
      74: monitorexit
    Exception table:
       from    to  target type
          21    73    79   any
```

（节选，略去局部变量表与若干 `nop`/`istore`。）逻辑很短：先无锁读 `_value`，不是 `UNINITIALIZED_VALUE` 就返回；是的话拿 `lock` 加锁，再读一次 `_value`，还是未初始化就调 `initializer.invoke()`，返回值写进 `_value`，同时把 `initializer` 置 `null`。

### 抛异常时 _value 仍是 UNINITIALIZED_VALUE

从偏移 51 的 `invoke` 到偏移 61 的 `putfield _value`，中间没有 `try/catch` 兜住：`invoke` 抛了，控制流走异常表（`21..73 -> 79: any`），`monitorexit` 之后 `athrow` 原样抛出。此时 `_value` 没被赋值，仍是 `UNINITIALIZED_VALUE`；`initializer` 也没被置 `null`（偏移 66 那条同样没执行）。

下一次 `getValue()` 从偏移 0 重新走：第一个判断不成立，加锁后再判断还不成立，于是又 `invoke` 一次。第四格里三次访问三次重跑 lambda，原因就在这里——重试不是额外的容错代码，是「值没写成」的自然结果。

### 代价：每次重试都重放副作用

如果 lambda 里做的事有副作用（打一行日志、建一次连接、写一次缓存），失败一次之后，每次访问这个属性就重放一次。想「失败只发生一次」的话，`lazy` 不是答案：它在「失败可重试」与「副作用只做一次」之间选了前者，两件事只能取一件。

## 后果一：catch (e: Exception) 抓不住它

```text
Boom 3rd -> NOT caught by catch(Exception); escaped as NoClassDefFoundError
Slow 1st -> NOT caught by catch(Exception); escaped as ExceptionInInitializerError
```

两个异常都在 `Error` 这一支：`ExceptionInInitializerError extends LinkageError extends Error`，`NoClassDefFoundError extends LinkageError extends Error`。`catch (e: Exception)` 只接 `Exception` 分支，两种都漏。

```kotlin
try {
    Boom.x
} catch (e: Exception) {          // 抓不到 ExceptionInInitializerError，也抓不到 NoClassDefFoundError
    log.error("boom failed", e)
} catch (e: Throwable) {          // 这两种才会进到这里
    log.error("class init failed", e)
}
```

这个坑在应用层很隐蔽：`catch (e: Exception)` 和 `try/except` 式的兜底写法遍地都是，而 `Error` 会一路冒泡到线程顶层——Android 上直接崩溃，服务端是那条线程终止、任务没有结果。想兜住类初始化失败，catch 的必须是 `Throwable`；如果用的是 `runCatching`，它抓的本来就是 `Throwable`，但会把 `CancellationException` 一并吞掉，协程里同样不能无脑用。

## 后果二：同一个类加载器里，废掉就是永久

erroneous 标记存在 `Class` 对象上，跟着类加载器走。同一个类加载器里没有任何 API 能把它改回「未初始化」。要恢复只有两条路：换一个类加载器重新加载这个类，或者重启 JVM 进程。对应到日常场景：

- **测试**：同一个测试 JVM 里，第一次失败之后，后续用例只要还碰那个 object，拿到的都是 `NoClassDefFoundError`，而且不是第一次那个原因。表现为「单跑第一遍报 A、再跑报 B」，根因在类初始化状态，不在被测逻辑。
- **常驻进程**：构建工具的守护进程、测试 worker、应用服务器里被复用类加载器的部分，第一次失败之后就一直带着这个废类。排查时如果看到「改了代码还是同一个错」，先确认进程有没有重启。
- **热重载**：只有在换了类加载器、重新加载这个类时才会重置；如果热重载复用原类加载器，只重定义字节码，标记还在，改完照报同一个错。

顺带一个推论：类初始化是懒的（下一节），所以一个坏的 object 可以很久都不发作；启动时的冒烟测试就算跑过，也未必碰得到它。

## 修法：别把会失败的事放进 <clinit>

判据很简单：这段代码会不会因为外部状态（文件、配置、网络、环境变量）失败？会，就别放在 `object` 的 `init`、`companion object` 的 `init`、顶层 `val` 初始化、Java 的 `static {}` 里。四条具体做法，前两条优先。

### 一：挪到 by lazy，明确接受「会重试」

```kotlin
object Config {
    val parsed: ParsedConfig by lazy { loadConfig(Path("config/app.toml")) }
}
```

代价是上一节说的副作用重放；适合读配置、解析文件、建连接这类幂等、失败后重试有意义的事。`lazy` 默认同步（`SynchronizedLazyImpl`），多线程首次访问会在它自己的 `lock` 上排队，与类初始化锁是两把锁，互不干扰。

### 二：显式 init()，把失败交给调用方

```kotlin
object Registry {
    private var ready = false
    private var table: Map<String, Handler> = emptyMap()

    fun init(source: Path) {              // 由最外层调用一次，异常直接冒泡给启动流程
        table = parse(source)
        ready = true
    }

    fun lookup(key: String): Handler? {
        check(ready) { "Registry.init() has not been called" }
        return table[key]
    }
}
```

失败发生在普通方法调用里：异常类型、message、重试、降级都在调用方手里，`<clinit>` 干净、无害、不抛异常，类也不会被标成 erroneous。代价是要管「有没有调用过 init」，`ready` 检查和 `check` 就是为此存在的。

### 三：必须在 init 里失败，就把上下文塞进异常

```kotlin
object Settings {
    init {
        try {
            val mode = System.getenv("APP_MODE")
            require(!mode.isNullOrBlank()) { "APP_MODE is blank" }
            // ... 解析、建连接
        } catch (e: Exception) {
            throw IllegalStateException("Settings init failed: APP_MODE=${System.getenv("APP_MODE")}", e)
        }
    }
}
```

理由只有一条：第二次访问只剩 `NoClassDefFoundError: Could not initialize class ...`，原始信息得从 `cause` 链里翻（还要靠 HotSpot 把第一次那份存下来）；日志只打 message 时，端上就只剩类名。把缺了什么、从哪读的写进 message，第一次那条 `ExceptionInInitializerError` 的 cause 才够定位。能挪出 `<clinit>` 就优先走前两条。

### 四：给初始化失败写一个单独的测试

```kotlin
object Bad {
    init { throw IllegalStateException("bad config: APP_MODE missing") }
    val ok = 1
}

class BadInitTest {
    @Test fun `init failure is wrapped once then poisons the class`() {
        val first = assertThrows<ExceptionInInitializerError> { Bad.ok }
        assertTrue(first.cause is IllegalStateException)
        val second = assertThrows<NoClassDefFoundError> { Bad.ok }
        assertTrue(second.message!!.startsWith("Could not initialize class"))
    }
}
```

（示意，未在本机运行。）这类测试有个前提：它要求「同一 JVM 内不重试」，所以会把同进程里其它用到 `Bad` 的用例一起弄脏。要么放在独立 fork 的测试进程（Gradle 的 `forkEvery` 或单独的 test task），要么用一个一次性的类加载器加载 `Bad`，跑完丢掉。

### 不要做：在 init 里 catch 之后吞掉

```kotlin
object Cache {
    private var map: MutableMap<String, String> = mutableMapOf()
    init {
        try { map = loadFromDisk() } catch (e: Exception) {
            // 吞掉，用空 map 继续
        }
    }
}
```

这样类不会被标 erroneous，但半初始化的单例上线后问题更难查：空缓存、默认值被当成真实配置、容量变成 0 之后处处 throttling。宁可初始化失败，也别假装成功。

## 边界：三条容易说过头的话

### Error 子类不被包装，但类照样会废

```text
error-subclass 1st -> MyError | msg=error subclass in init
    chain: <- p.MyError: error subclass in init
error-subclass 2nd -> NoClassDefFoundError | msg=Could not initialize class p.ErrBoom
    chain: <- java.lang.NoClassDefFoundError: Could not initialize class p.ErrBoom <- java.lang.ExceptionInInitializerError: Exception p.MyError: error subclass in init [in thread "main"]
```

第一次抛的是自定义 `MyError`（`Error` 的子类）本身，没有被包成 `ExceptionInInitializerError`——与 JLS 那句「不是 Error 才包」对得上；但紧随其后的「label as erroneous」是无条件执行的，所以第二次照样 `NoClassDefFoundError`。另外注意第二次的 cause：`ExceptionInInitializerError: Exception p.MyError: ...`——第一次并没有抛包装器，HotSpot 保存下来的却还是包了一层的 `ExceptionInInitializerError`。

### object 的初始化是「首次主动使用」才触发

Kotlin 官方文档 Object declarations 一节写得很明确：object expressions 立即初始化，object declarations 则是「initialized lazily, when accessed for the first time」，companion object 是「initialized when the corresponding class is loaded (resolved) that matches the semantics of a Java static initializer」。

落到观测上：`object` 的 `<clinit>` 在应用启动时不会统一跑，只有第一次有人读到这个名字才会触发——`Boom.x` 编译出来是 `getstatic Boom.INSTANCE` 加一次 getter 调用，`getstatic` 本身就算一次主动使用。所以一个坏的 `object` 可以一直潜伏到某个少走的分支；没人访问，进程就没事。`companion object` 的 `init` 挂在外层类上，所以外层类第一次被初始化时就炸——实例化外层类、读它的静态成员、反射调它的方法都算。

### 这不是 Kotlin 独有：Java 的 static 块一模一样

```java
public class JavaStatic {
    public static void main(String[] args) {
        for (int i = 1; i <= 2; i++) {
            try { System.out.println(Holder.x); }
            catch (Throwable t) {
                System.out.println("access #" + i + ": " + t.getClass().getName() + ": " + t.getMessage()
                    + (t.getCause() == null ? "" : " | cause=" + t.getCause().getClass().getName() + ": " + t.getCause().getMessage()));
            }
        }
    }
}
class Holder {
    static {
        if (System.getenv("NEVER_SET") == null) throw new IllegalStateException("java static failed");
    }
    static int x = 1;
}
```

`java JavaStatic.java` 直接跑（JDK 17 的单文件源码模式）：

```text
access #1: java.lang.ExceptionInInitializerError: null | cause=java.lang.IllegalStateException: java static failed
access #2: java.lang.NoClassDefFoundError: Could not initialize class Holder | cause=java.lang.ExceptionInInitializerError: Exception java.lang.IllegalStateException: java static failed [in thread "main"]
```

和 Kotlin 的输出逐字对应，只差类名。另外 Java 与 Kotlin 在这里有个小差别：无条件抛出的 `static { throw new IllegalStateException(...); }` 会被 javac 拒掉（`error: initializer must be able to complete normally`），所以上面写了 `if` 包一层；Kotlin 的 `init { throw ... }` 直接编译通过。

## 怎么确认自己复现了这几格

```bash
export JAVA_HOME=/path/to/jdk-17
export PATH="$JAVA_HOME/bin:/path/to/kotlinc/bin:$PATH"
kotlinc Probe.kt TopLevel.kt -include-runtime -d probe.jar
java -jar probe.jar
javap -p -c -classpath probe.jar p.Boom | sed -n '/static {}/,$p'
javap -p -c -classpath probe.jar kotlin.SynchronizedLazyImpl | sed -n '/public T getValue/,/Exception table/p'
```

核对四点，全部对上才算复现：

1. 第一次访问 `object` → `ExceptionInInitializerError`，message 为 `null`，cause 是原异常。
2. 第二次访问 → `NoClassDefFoundError`，message 以 `Could not initialize class` 开头；companion 报外层类，顶层 val 报 `FileKt`。
3. `by lazy` 连续访问三次 → 三次都是原异常，没有一次变成 `Error`。
4. `javap -p -c` 里，`INSTANCE` 的 `putstatic` 在 `athrow` 之前；`SynchronizedLazyImpl.getValue` 里 `invoke` 在 `putfield _value` 之前，且异常路径不经过那个 `putfield`。

四个格子对照下来，结论只有一句：初始化失败被记在类上，不记在这一次调用上。类还是那个类，后面所有人看到的都是「这类废了」，而不是「刚才那次为什么失败」。把会失败的动作移出 `<clinit>`，是唯一能把「失败原因」留在可重试路径里的做法。
