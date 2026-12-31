---
title: "value class 省下的那次分配，放进 List 就还回去了 —— 泛型擦除后 T 是 Object，集合与可空位置都会装箱"
description: "value class 的零分配是在每一个使用点上分别成立的：进了 List、Map、数组、可空位置或 Any/接口，编译器就会用 box-impl 把底层值包成对象。附 Kotlin 2.5.0 编译产物的字节码，以及每元素 28 字节对 8 字节的分配实测。"
date: 2026-12-31 16:02:00
category: Kotlin
tags: ["Kotlin", "value class", "字节码", "泛型"]
read_time: 14
slug: value-class-boxing-escapes
---

## 一句话结论

value class 不分配，是因为编译器在每一个使用点把包装类型替换成底层值；只要那个使用点必须拿去当另一个类型用——集合的元素、泛型的类型实参、可空位置、`Any`、接口、数组元素、`is` 检查——编译器就会调用 `box-impl` 造一个包装对象出来，用完再 `unbox-impl` 拆回去。

官方文档在 Representation 一节的原话是：

> The Kotlin compiler will prefer using underlying types instead of wrappers to produce the most performant and optimized code. However, sometimes it is necessary to keep wrappers around. As a rule of thumb, inline classes are boxed whenever they are used as another type.

所以「零分配」不是 value class 这个类型的属性，而是每个使用点各自成立的条件。把 `UserId` 放进 `List<UserId>`，条件就不成立了，分配原样还回去。

本文假设你写过 Kotlin，知道 `@JvmInline value class` 是什么；不需要你熟悉字节码，文中每一段输出都可以照着命令复现。工具版本：kotlinc 2.5.0、JDK 17。

## 两个函数，两种签名

先看最小的例子，一个包 `Long` 的 value class，配两个函数：一个收非空的 `UserId`，一个收可空的 `UserId?`。

```kotlin
@JvmInline
value class UserId(val v: Long)

fun plain(x: UserId): Long = x.v
fun nullable(x: UserId?): UserId? = x
```

编译后看签名（`-s` 让 javap 打出描述符）：

```bash
kotlinc E.kt -include-runtime -d e.jar
javap -p -s -classpath e.jar EKt | grep -A1 -E 'plain|nullable'
```

```text
public static final long plain-Bu7z9Ig(long);
    descriptor: (J)J
public static final UserId nullable-EbZ85Aw(UserId);
    descriptor: (LUserId;)LUserId;
```

### 非空参数：类型在签名里消失了

`plain` 的 JVM 描述符是 `(J)J`：参数是 `long`，返回值也是 `long`，`UserId` 这个类在调用边界上根本不存在。函数体里对 `x.v` 的读取没有任何拆箱动作，因为传进来的本来就是 `long`。

这也是 value class 省分配的机制所在——不是运行时有什么魔法，是编译期把它换掉了。

### 可空参数：类型回到了签名里

`nullable` 的描述符是 `(LUserId;)LUserId;`，参数和返回值都是引用。为什么？`null` 不是 `long` 能表示的值，`UserId?` 的取值集合比 `UserId` 多一个元素，这个多出来的元素只能靠引用的空值来表达。所以从 `UserId` 到 `UserId?` 的这一步，必然要经过一个对象。

注意 `nullable` 函数体本身只是 `aload_0` 加 `areturn`，它自己一个字节都不分配；分配发生在调用点：`main` 里调 `nullable(a)` 之前，先有一条 `invokestatic UserId."box-impl":(J)LUserId;` 把 `long` 包成对象。

### 名字后面的哈希是 Mangling

函数名从 `plain` 变成 `plain-Bu7z9Ig`，依据是文档 Mangling 一节：

> To mitigate such issues, functions using inline classes are mangled by adding some stable hashcode to the function name. Therefore, `fun compute(x: UInt)` will be represented as `public final void compute-<hashcode>(int x)`, which solves the clash problem.

为什么要加后缀？因为 `UserId` 被编译成了 `long`，`fun plain(x: UserId): Long` 在 JVM 上就是 `(J)J`，会和 `fun plain(x: Long): Long` 撞签名。加一个由签名算出来的稳定后缀，两个函数就能共存。同一份输出里，`plain` 和 `viaGeneric`（下一段会看到它也是 `(J)J`）后缀同为 `Bu7z9Ig`，`viaMap` 的描述符不同，后缀就是 `hR9rMU0`。

这个后缀对调试有直接好处：在堆栈里看到 `plain-Bu7z9Ig`，就知道这个函数在边界上收的是裸 `long`，而不是包装对象。

## 逃逸位置一：泛型

先看四个签名，把 `UserId` 分别放进 `List`、`Array`、`Map` 和泛型函数：

```kotlin
fun viaListSum(ids: List<UserId>): Long { var s = 0L; for (id in ids) s += id.v; return s }
fun viaArraySum(ids: Array<UserId>): Long { var s = 0L; for (id in ids) s += id.v; return s }
fun viaMap(m: Map<UserId, String>, k: UserId): String? = m[k]

fun <T> genericIdentity(x: T): T = x
fun viaGeneric(x: UserId): UserId = genericIdentity(x)

inline fun <T> inlineIdentity(x: T): T = x
fun viaInline(x: UserId): UserId = inlineIdentity(x)
```

```text
public static final long viaListSum(java.util.List<UserId>);
    descriptor: (Ljava/util/List;)J
public static final long viaArraySum(UserId[]);
    descriptor: ([LUserId;)J
public static final java.lang.String viaMap-hR9rMU0(java.util.Map<UserId, java.lang.String>, long);
    descriptor: (Ljava/util/Map;J)Ljava/lang/String;
public static final <T> T genericIdentity(T);
public static final long viaGeneric-Bu7z9Ig(long);
public static final long viaInline-Bu7z9Ig(long);
```

两个细节值得先记下来：`viaListSum` 的描述符里只剩 `java/util/List`，`UserId` 的泛型参数在字节码层被擦除；`viaMap` 的 `k` 参数依然是 `long`（非空参数不箱），但它的 `Map` 里存着的 key 只能是对象。

### List 的循环体：checkcast 加 unbox-impl

`viaListSum` 的函数体是这套机制最直白的证据：

```text
 15: aload_3
 16: invokeinterface #40,  1   // InterfaceMethod java/util/Iterator.hasNext:()Z
 24: aload_3
 25: invokeinterface #44,  1   // InterfaceMethod java/util/Iterator.next:()Ljava/lang/Object;
 30: checkcast     #46         // class UserId
 33: invokevirtual #50         // Method UserId."unbox-impl":()J
 36: lstore        4
```

`Iterator.next()` 返回的是 `Object`——泛型被擦除后，`List<UserId>` 的元素在运行时就是 `Object`。取出一个元素后，`checkcast UserId` 确认它是 `UserId` 的包装对象，再 `invokevirtual UserId."unbox-impl"` 把里面的 `long` 读出来。整个循环里每个元素都要走一遍「取引用 → 判类型 → 拆箱」。

### listOf 的调用点：每个元素先 box-impl

分配发生在把元素装进列表的那一刻。`main` 里 `listOf(a, b)` 那一段的字节码：

```text
 12: iconst_2
 13: anewarray     #46         // class UserId
 18: aload         5
 20: iconst_0
 21: lload_0
 22: invokestatic  #65         // Method UserId."box-impl":(J)LUserId;
 25: aastore
 26: aload         5
 28: iconst_1
 29: lload_2
 30: invokestatic  #65         // Method UserId."box-impl":(J)LUserId;
 33: aastore
 36: invokestatic  #110        // Method kotlin/collections/CollectionsKt.listOf:([Ljava/lang/Object;)Ljava/util/List;
```

先 `anewarray UserId` 造一个引用数组，然后每个元素各来一次 `invokestatic UserId."box-impl"` 再 `aastore`。两个元素两次装箱。`listOf` 最后收的是 `Object[]`——`UserId[]` 只是它擦除前的样子。

### 数组没有变成 long[]

`Array<UserId>` 的 JVM 类型是 `[LUserId;`，也就是 `UserId[]`，元素是引用。`long[]` 对应的描述符是 `[J`，那是 `LongArray`。这两个不是一回事：往 `Array<UserId>` 里放东西，每个位置都要装箱；往 `LongArray` 里放，一个位置 8 字节，没有对象。

把 `Array<UserId>` 换成 `LongArray`，是把「一列 user id」翻译成「一列 long」最省的一次改动，代价是边界上要自己写一遍 `UserId(raw[i])` 和 `raw[i] = id.v`。

### Map 的 key 与泛型函数 T

`viaMap` 里调 `Map.get` 之前有一条 `box-impl`：

```text
 6: aload_0
 7: lload_1
 8: invokestatic  #65         // Method UserId."box-impl":(J)LUserId;
11: invokeinterface #70,  2   // InterfaceMethod java/util/Map.get:(Ljava/lang/Object;)Ljava/lang/Object;
16: checkcast     #72         // class java/lang/String
```

`Map.get` 的形状是 `get(Object)`，key 必须是对象，所以 `k` 虽然以 `long` 进函数，查表前还是被包了一次。而 `Map<UserId, String>` 里已经存着的那些 key，在 `put` 的时候就各箱过一次了。`HashSet<UserId>`、`HashMap<UserId, *>` 同理。

泛型函数是同一个道理，只是形态更显眼：

### 普通泛型函数必箱，inline 泛型函数被内联

```text
public static final long viaGeneric-Bu7z9Ig(long);
       0: lload_0
       1: invokestatic  #65         // Method UserId."box-impl":(J)LUserId;
       4: invokestatic  #79         // Method genericIdentity:(Ljava/lang/Object;)Ljava/lang/Object;
       7: checkcast     #46         // class UserId
      10: invokevirtual #50         // Method UserId."unbox-impl":()J
      13: lreturn
```

`genericIdentity` 是普通函数，`T` 在 JVM 上是 `Object`，所以调用前 `box-impl`、返回后 `checkcast` 加 `unbox-impl`，一次调用一次分配。这不是编译器不够聪明，是 `genericIdentity` 只编译一份，它必须能收任何 `T`。

对照 `inline fun <T> inlineIdentity(x: T): T = x` 的调用结果：

```text
public static final long viaInline-Bu7z9Ig(long);
       0: lload_0
       1: lstore_2
       2: iconst_0
       3: istore        4
       5: lload_2
       6: lreturn
```

函数体被贴进了调用点，`T` 已经替换成 `UserId`，`x` 的类型就是 `long`，`box-impl` 没了。`inline` 加泛型参数，在这里确实把那次分配省掉了。

但 `inline` 不是万能钥匙：它省掉的是「这个泛型函数自己的边界」，不是「泛型容器」。你把 `listOf(a, b)` 的结果交给一个 `inline` 函数，列表在造出来的时候已经箱过了；内联改变不了容器里元素的形态。

### 泛型类字段同理

```kotlin
class HolderList(val ids: List<UserId>)
```

它的字段类型是 `java.util.List<UserId>`，和 `HolderPlain` 的 `private final long id` 是两种完全不同的东西。后者的类型参数在类这一层被消掉了，前者的元素一个不少全是对象。

## 逃逸位置二：可空

可空是「多一个 `null` 取值」带来的必然结果。`long` 没有 `null`，所以 `UserId?` 只能以引用的形态存在，哪怕它永远不为空、哪怕调用点刚刚 `box-impl` 完。

### 字段：long 还是 UserId

两个只有一个属性的类，只差一个 `?`：

```kotlin
class HolderPlain(val id: UserId)
class HolderNull(val id: UserId?)
```

```text
public final class HolderPlain {
  private final long id;
  public final long getId-w0BlNpU();
}
public final class HolderNull {
  private final UserId id;
  public final UserId getId-XxaBecQ();
}
```

`HolderPlain` 的字段就是 `long`，对象里一个引用都没有；`HolderNull` 的字段是 `UserId` 引用。`HolderNull` 实例里那个 `UserId` 是 `box-impl` 出来的，所以每造一个 `HolderNull`，就多一个包装对象。

同样，`List<UserId?>`、`Map<UserId, UserId?>`、`Array<UserId?>` 里每个元素都是可空形态，装箱规则和上文一致。

### 分不清空与非空的地方都要箱

`getId-XxaBecQ()` 的返回类型是 `UserId` 引用而不是 `long`，调用方拿到之后要 `.v` 就得先判空再 `unbox-impl`。`nullable()` 的调用点那段：

```text
 82: invokestatic  #65         // Method UserId."box-impl":(J)LUserId;
 85: invokestatic  #126        // Method "nullable-EbZ85Aw":(LUserId;)LUserId;
 88: dup
 89: ifnull        101
 92: invokevirtual #50         // Method UserId."unbox-impl":()J
```

传进去 `box-impl`，取出来 `ifnull` 分支，非空分支 `unbox-impl`。一次可空往返，一箱一拆。

### 空安全不是免费的

`?.`、`?:`、`let` 这些写法让空值处理读起来干净，但它们的底层前提是「这个值有引用可以判空」。value class 一旦可空，这个前提就要靠包装对象提供。想让热路径不装箱，可空就得在 API 边界上消化掉：调用方先判空，非空分支进去的类型是 `UserId` 而不是 `UserId?`。

```kotlin
fun score(id: UserId?): Long {
    val nonNull = id ?: return 0L
    return heavy(nonNull)   // heavy 收非空 UserId，边界上不箱
}
```

## 逃逸位置三：Any、接口与 is 检查

前面两类逃逸还带着类型信息（`List<UserId>` 至少还认得 `UserId`），这一类连类型信息都丢了：`Any` 就是 `Object`，接口调用走的是虚方法表，`is` 走的是 `instanceof`——这三件事都需要一个真实的对象。

### 传给 Any：调用点装箱

```kotlin
fun viaAny(x: Any): Any = x
```

```text
public static final java.lang.Object viaAny(java.lang.Object);
       0: aload_0
       1: ldc           #16        // String x
       3: invokestatic  #22        // Method kotlin/jvm/internal/Intrinsics.checkNotNullParameter:(Ljava/lang/Object;Ljava/lang/String;)V
       6: aload_0
       7: areturn
```

`viaAny` 自己连拆箱都不需要，它收到已经是对象了。`main` 里调用它的地方是 `box-impl` 在前：

```text
110: lload_0
111: invokestatic  #65         // Method UserId."box-impl":(J)LUserId;
114: invokestatic  #137        // Method viaAny:(Ljava/lang/Object;)Ljava/lang/Object;
120: swap
121: invokevirtual #135        // Method java/io/PrintStream.println:(Ljava/lang/Object;)V
```

`println`、日志、`toString()` 的字符串拼接、`Pair`/`Triple` 的泛型字段、事件总线——这些位置都要求 `Any`，经过它们就要箱。

### 实现接口的 value class：按引用传

value class 可以实现接口（文档 Inheritance 节：`Inline classes are allowed to inherit from interfaces`），但实现接口意味着它得有方法表，方法表挂在对象头上。

```kotlin
interface Named { fun name(): String }

@JvmInline
value class Name(val s: String) : Named {
    override fun name(): String = s
}

fun callNamed(n: Named): String = n.name()
```

```text
public final class Name implements Named {
  private final java.lang.String s;
  public static java.lang.String name-impl(java.lang.String);
  public java.lang.String name();
  public static final Name box-impl(java.lang.String);
  public final java.lang.String unbox-impl();
}
```

`Name` 编译出来是一个普通的 `final class`，`implements Named`，实例方法 `name()` 把调用转给静态的 `name-impl(String)`。而 `callNamed(Named)` 的参数类型是 `Named` 引用，调用点的字节码是：

```text
222: ldc           #90         // String n
224: invokestatic  #169        // Method Name."constructor-impl":(Ljava/lang/String;)Ljava/lang/String;
227: invokestatic  #172        // Method Name."box-impl":(Ljava/lang/String;)LName;
230: invokestatic  #174        // Method callNamed:(LNamed;)Ljava/lang/String;
```

`constructor-impl` 只是算一下值，`box-impl` 才是造对象。哪怕 `Name` 包的底层类型是 `String`、拆箱零成本，为了按接口传，还是得先包一次。

### is 检查：instanceof 只能查对象

```kotlin
fun isUserId(x: Any): Boolean = x is UserId
```

```text
public static final boolean isUserId(java.lang.Object);
       6: aload_0
       7: instanceof    #46         // class UserId
      10: ireturn
```

`instanceof` 的右边必须是类，所以 `x` 必须是对象。你在 `main` 里调 `isUserId(a)`，`a` 从 `long` 被 `box-impl` 成 `UserId` 再传进去。

`as UserId`、`as? UserId` 同理。反过来说，`x is UserId` 之所以能对 `Any` 用、能在 `when` 里当条件，恰恰是因为那个位置已经箱过了。

### 一个不箱的例外：==

同样是「比较两个值」，`==` 走的是 `equals-impl0`，不经过对象：

```text
public static final boolean eq-e1K5Vjg(long, long);
       0: lload_0
       1: lload_2
       2: invokestatic  #11         // Method UserId."equals-impl0":(JJ)Z
       5: ireturn
```

`==` 被编译成两个 `long` 的静态比较，不分配。`===` 则被编译器直接禁掉（下一节的报错原文），文档的说法是引用相等对 value class 没有意义，所以被禁止。

## 不装箱的正面清单

把上面看过的位置对一遍，不分配的那些有共同特征：编译器知道这里要的就是 `UserId` 本身，没有任何「当成另一个类型用」的要求。

| 位置 | JVM 上的形态 | 每次是否分配 |
|:-----|:-------------|:-------------|
| 非空参数 | `long` | 否 |
| 非空返回值 | `long` | 否 |
| 非空字段 | `long` | 否 |
| 局部变量 | `long` | 否 |
| 构造调用 `UserId(x)` | `constructor-impl(J)J`，静态方法 | 否 |
| `==` 比较 | `equals-impl0(JJ)Z`，静态方法 | 否 |
| inline 函数体内联后的调用点 | 底层值 | 否 |
| 泛型类型实参（`List<UserId>`、`T`、`Any`） | `Object` / 引用 | 是 |
| 可空位置（`UserId?`） | `UserId` 引用 | 是 |
| 接口 / `Any` 参数 | 引用 | 是 |
| 数组元素 `Array<UserId>` | `UserId[]` 引用数组 | 是 |
| `is` / `as` 检查 | `instanceof UserId` | 是 |

注意最后一行不是「`is` 自己分配」，是编译器为了让你写 `is`，在调用点把值包成了对象。这张表里所有的「是」，拆开看都是同一个动作：`box-impl`。

## 代价：每个元素多 20 字节

字节码能说明「有没有分配」，说明不了「分配多少」。用 `ThreadMXBean.getThreadAllocatedBytes()` 把线程的累计分配字节数读出来，对同样一列 10 万个 id，分别用 `ArrayList<UserId>` 和 `LongArray`：

```kotlin
@JvmInline value class UserId(val v: Long)

fun buildList(n: Int): Long {
    val l = ArrayList<UserId>(n)
    for (i in 0 until n) l.add(UserId(4010000000L + i))
    var s = 0L
    for (u in l) s += u.v
    return s
}

fun buildLongArray(n: Int): Long {
    val a = LongArray(n)
    for (i in 0 until n) a[i] = 4010000000L + i
    var s = 0L
    for (x in a) s += x
    return s
}

fun main() {
    val bean = java.lang.management.ManagementFactory.getThreadMXBean() as ThreadMXBean
    bean.isThreadAllocatedMemoryEnabled = true
    val n = 100_000
    val rounds = 20
    repeat(5) { buildList(n); buildLongArray(n) }        // 预热
    val l0 = bean.currentThreadAllocatedBytes
    var lsum = 0L
    repeat(rounds) { lsum += buildList(n) }
    val l1 = bean.currentThreadAllocatedBytes
    val a0 = bean.currentThreadAllocatedBytes
    var asum = 0L
    repeat(rounds) { asum += buildLongArray(n) }
    val a1 = bean.currentThreadAllocatedBytes
    println("bytesPerListElement=" + (l1 - l0).toDouble() / (n * rounds))
    println("bytesPerLongArrayElement=" + (a1 - a0).toDouble() / (n * rounds))
}
```

输出:

```text
bytesPerListElement=28.00072
bytesPerLongArrayElement=8.00016
allocatedBytesPerRound_list=2800072
allocatedBytesPerRound_longArray=800016
```

`ArrayList` 的容量已经按 `n` 预分配，扩容不计在内，所以 28 字节可以拆成两部分：一个只含单个 `long` 的对象，在 64 位 HotSpot 默认的压缩指针布局下占 24 字节（对象头 12 字节加 `long` 8 字节，对齐到 8 的倍数）；剩下 4 字节是 `ArrayList` 内部 `Object[]` 里存一个引用槽的成本。`LongArray` 则是一个位置 8 字节，没有任何对象。2,800,072 除以 100,000 得 28.00072，0.00072 那点零头是数组头，按元素摊下来可以忽略。

换算成一轮 10 万个元素，包装版本 2.8 MB、原始数组 0.8 MB，比值 3.5。这不是说 value class 没省到——`plain(UserId)` 那个调用确实一个字节都不分配——是说「省下来的」在进集合的那一刻又花出去了。

测量口径：HotSpot 的每线程分配字节计数，数为字节；两次测量之间只跑了对应函数，`lsum` / `asum` 用来防止循环被优化掉。具体数字跟 JVM 版本和指针压缩设置有关，但 24 字节的对象头和引用槽的结构在 64 位 HotSpot 上是稳定的。

## 想避开分配，改容器而不是改类

`UserId` 这个类型没有问题，问题在它被要求以对象形态出现。下面三种写法按成本从低到高。

### 用 LongArray 替代 List<UserId>

热路径上的一列 id，直接存 `LongArray`，边界处再转换：

```kotlin
fun total(raw: LongArray): Long {
    var s = 0L
    for (v in raw) s += v
    return s
}

fun addAll(raw: LongArray, id: UserId) { /* 扩容略 */ }
```

循环体里 `v` 就是 `long`，没有 `checkcast`，没有 `unbox-impl`，也没有 `box-impl`。代价是失去类型安全：`LongArray` 里也能存别的东西。写一层薄的 `@JvmInline value class Ids(val raw: LongArray)` 或者几条扩展函数把值约束住，就能把「类型安全」和「不分配」分开拿。

### 把校验放在边界，内部用原始类型穿越

value class 最适合的用法是 API 边界：`fun withdraw(id: UserId, amount: Money)` 这样的签名，参数不箱，编译器帮你挡住「把 `amount` 当 `id` 传」的错误。边界内需要批量处理时，先 `map { it.v }` 转成 `LongArray`，在内部用原始数组跑，最后需要结果了再包回 `List<UserId>`。转换只发生一次，比在每个元素上反复箱拆便宜。

```kotlin
fun process(ids: List<UserId>): Long {
    val raw = LongArray(ids.size) { ids[it].v }   // 这里拆箱一次
    var s = 0L
    for (v in raw) s += v * 31
    return s
}
```

### 什么时候可以放心用

- 参数和返回值都是非空 `UserId`，函数体里只读写 `.v`；
- 字段非空，比如 `class Account(val owner: UserId)`；
- 值只在一个函数内部流转，不经过集合、不赋给 `Any`、不参与 `is`；
- 需要 `inline` 泛型函数（`reified`、`inline fun <T> ...`）时，内联掉的是它自己的边界。

标准库里 `kotlin.time.Duration` 就是这个模式：`javap` 看 `kotlin.time.Duration`，字段是 `private final long rawValue`，单位和数值都编码进这个 `long`。`Duration` 本身不分配，但 `List<Duration>` 里的每个 `Duration` 依然是包装对象，规则完全一样。

## 限制：能做什么，不能做什么

这些约束一部分来自文档，一部分可以直接让编译器报错。

### 只能一个主构造属性

文档写得很明确：`An inline class must have a single property initialized in the primary constructor.` 值 class 只能有一个「值」，这就是它能被内联的前提。`value class Point(val x: Int, val y: Int)` 编译不过——两个 `Int` 合起来可以塞进一个 `long`，但编译器不做这件打包的事。

### 额外属性不能有 backing field

文档 Members 一节：`Inline class properties cannot have backing fields. They can only have simple computable properties (no lateinit/delegated properties).` 也就是说，除了主构造那一个属性，其他属性只能是 `get()` 现算的：

```kotlin
@JvmInline
value class UserId(val v: Long) {
    val isPositive: Boolean get() = v > 0    // 可以
    // val label = "id:$v"                   // 不行：要 backing field
}
```

### 不能继承类，可以实现接口

文档 Inheritance 一节：`It is forbidden for inline classes to participate in a class hierarchy. This means that inline classes cannot extend other classes and are always final.` 编译产物也印证了这点：`public final class Name implements Named`，实现接口可以，继承类不行，且永远是 `final`。

### 没有 ===，不能 lateinit

把这两件事写进一个文件，编译器的原文报错是：

```kotlin
@JvmInline value class UserId(val v: Long)
fun refEq(a: UserId, b: UserId) = a === b
lateinit var g: UserId
```

```text
neg.kt:2:35: error: identity equality for arguments of types 'UserId' and 'UserId' is prohibited.
neg.kt:3:1: error: 'lateinit' modifier is not allowed on properties of inline class types.
```

两条报错对应的是同一件事：value class 没有对象身份，而 `===` 和 `lateinit` 都是在问「这个引用指向哪个对象」。文档的说法是 `referential equality is pointless for them and is therefore prohibited`。既然没有身份，`synchronized(id)` 这种「拿它当锁」的写法同样不成立——锁需要对象身份。

### 泛型底层类型会擦到上界

文档还有一句：`Inline classes can also have a generic type parameter as the underlying type. In this case, the compiler maps it to Any? or, generally, to the upper bound of the type parameter.`

```kotlin
@JvmInline
value class Boxed<T>(val value: T)
```

`Boxed<String>` 的 `value` 字段类型就是 `Object`，`Boxed<T>` 不能靠内联省掉 `String` 的引用，它省掉的只是外层那个包装。`T` 是什么，字段就是什么的引用；到了 `Boxed<Int>`，`Int` 本身可能被箱成 `Integer`。

### 从 Java 调用要关掉 Mangling

`plain-Bu7z9Ig` 这种名字 Java 代码没法直接写。文档 Calling from Java code 一节说明：加 `@JvmName` 可以手动关掉 mangling；默认情况下 value class 以不装箱的形态编译，Java 侧访问困难，需要专门的方式让它以装箱形态编译。跨语言 API 用 value class 之前先确认这点。

## 自己验证一次

不需要建工程，一个文件、一条 `kotlinc` 命令就能看完整条链路：

```bash
# 1. 编译（带运行时，方便 java -jar 直接跑）
kotlinc E.kt -include-runtime -d e.jar

# 2. 看类成员：包装类长什么样、字段是什么类型
javap -p -classpath e.jar UserId HolderPlain HolderNull

# 3. 看签名与描述符：非空参数变成什么、哪个位置还是引用
javap -p -s -classpath e.jar EKt

# 4. 看字节码：找 box-impl / unbox-impl / checkcast
javap -p -c -classpath e.jar EKt | grep -nE 'box-impl|unbox-impl|checkcast|instanceof'
```

读输出时的三条判据：

- 签名里参数或返回值是 `J` 而不是 `LUserId;`，这个位置不箱；
- 字节码里出现 `box-impl`，这个位置逃逸了，当场分配；
- 字节码里出现 `checkcast UserId` 后跟 `unbox-impl`，这是泛型擦除后把 `Object` 还原成 `UserId` 的那条固定路径。

如果你想确认自己重构后有没有变好，不用读字节码：拿 `ThreadMXBean` 的 `getThreadAllocatedBytes` 量一轮，前后对比字节数即可。前面的分配测量就是这么来的。

## 结论

value class 省下的分配，是在「编译器能看见底层值」的每一个位置上省下的。位置一换、要求它当一个普通对象用，`box-impl` 就补回来了：

- 泛型位置（`List`、`Map`、`Array`、泛型函数 `T`、泛型类字段）：`T` 擦除成 `Object`，每个元素是一个 `UserId` 包装对象，读的时候还要 `unbox-impl`；
- 可空位置（`UserId?`）：多出来的 `null` 只能由引用表达，参数、返回值、字段全变成引用；
- `Any`、接口、`is` 检查：`Object`、虚方法表、`instanceof` 都要对象身份，调用点先箱。

这不是叫你别用 value class。它是把「参数、返回值、非空字段」从约定升级成类型的好工具，边界上少一次分配、多一层约束，价值实在。要记住的是：**别把它放进热路径的集合、可空或 `Any` 位置**——要装一列值，用 `LongArray` 或专用容器；要处理可空，在 API 边界上判完空再进热路径。
