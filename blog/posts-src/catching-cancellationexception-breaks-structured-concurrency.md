---
title: "catch (e: Exception) 吞掉 CancellationException —— 结构化并发靠异常传播，接住它取消就传不出去了"
description: "跟着一次 job.cancel() 从叶子挂起点往上走：业务层、repository、withContext、coroutineScope、async、顶层 scope，看每一层的 catch (e: Exception)、runCatching 与 finally 会把取消异常停在哪里，以及正确的写法。"
date: 2026-12-23 21:18:22
category: Kotlin
tags: ["Kotlin", "协程", "结构化并发", "异常处理"]
read_time: 15
slug: catching-cancellationexception-breaks-structured-concurrency
---

## 先看一次取消：`cancel()` 之后，协程还在跑

下面这段代码里没有一行在检查 `isActive`，也没有故意和取消作对。它只是给 `delay` 套了一个再普通不过的错误兜底：

```kotlin
import kotlinx.coroutines.*

fun main() = runBlocking {
    val job = launch {
        repeat(5) { i ->
            try {
                println("working $i")
                delay(500)
            } catch (e: Exception) {
                println("caught: ${e.javaClass.simpleName}")
            }
        }
    }
    delay(1_200)
    println("cancelling")
    job.cancelAndJoin()
    println("done")
}
```

按协程的语义推演：`cancelling` 打印出来时，循环大约走到第 3 轮。取消之后，剩下的两轮并没有停下——每次进入 `delay(500)` 都会立刻抛出 `CancellationException`，然后被同一个 `catch (e: Exception)` 接住，紧接着进入下一轮，直到 `repeat` 走完，`cancelAndJoin()` 才返回。

官方文档给过形状几乎一样的反例〔文档：Cancellation and timeouts › Cancellation is cooperative〕：`repeat(5)` 里用 `try/catch` 包住 `delay`，再 `cancelAndJoin()`；文档的结论是取消没有生效，并列出一句 "While catching `Exception` is an anti-pattern, this issue may surface in more subtle ways, like when using the `runCatching` function, which does not rethrow `CancellationException`."。

这篇文章只讲一件事：取消信号是怎么沿着调用栈往上走的，哪一层会把它按住。协程的异常处理总览（`launch`/`async` 的差异、`CoroutineExceptionHandler`、`SupervisorJob` 的常规用法）不在范围里。

先给出结论：**结构化并发把「取消」实现成一次异常传播**。`cancel()` 并不中断线程，它只是改了一个 `Job` 的状态；真正让上层知道「这次停是被取消」的，是 `CancellationException` 一路离开这个协程。任何一层把它当成普通错误接住、记日志、返回默认值，这条链条就在哪里断了。

---

## 第 0 站：`cancel()` 只改了 `Job` 的状态，消息靠挂起点往上抛

### 取消是协作式的：代码不回头看，就不知道被取消

文档的定义很直接："Coroutine cancellation is *cooperative*. A coroutine code has to cooperate to be cancellable."〔文档：Cancellation and timeouts › Cancellation is cooperative〕。所谓配合，就是执行到某个挂起点，或者自己调用检查的 API。`delay`、`withContext`、`emit`、`await`、`join` 这些 `kotlinx.coroutines` 提供的挂起函数都会在挂起时检查，文档说它们内部走的是 `suspendCancellableCoroutine()`；而自己用 `suspendCoroutine()` 写的挂起函数不会对取消作出反应〔文档：同上，"Suspension points and cancellation"〕。

### 叶子挂起点：`delay` 里真的发生了一次检查

`delay` 的实现细节不必背，看清它的形状就够了：

```kotlin
// 示意：省略了调度器与定时任务的细节
suspend fun delay(timeMillis: Long) {
    if (timeMillis <= 0) return
    suspendCancellableCoroutine<Unit> { cont ->
        // 登记一个 timeMillis 之后恢复的定时任务；
        // Job 被取消时，这次恢复会被换成 CancellationException，
        // 哪怕恢复的值已经准备好了也一样
    }
}
```

“已经准备好了也一样”对应文档里的 prompt cancellation："When a suspended coroutine is canceled, it resumes with a `CancellationException` instead of returning any values, even if those values are already available."〔文档：Cancellation and timeouts › Handle values safely when canceling coroutines〕。所以取消和“结果还没算完所以拿不到”是两回事：一个已经被取消的协程，不会拿到 `withContext` 的返回值，也不会走到 `await()` 后面的那一行。

### 不挂起、也不检查的循环，是取消的盲区

```kotlin
fun main() = runBlocking {
    val job = launch(Dispatchers.Default) {
        val start = System.currentTimeMillis()
        var next = start
        while (System.currentTimeMillis() - start < 5_000) {
            if (System.currentTimeMillis() >= next) {
                println("still working")
                next += 500
            }
        }
    }
    delay(300)
    println("cancelling")
    job.cancelAndJoin()   // 要等循环自己跑满 5 秒才返回
    println("joined")
}
```

这段循环没有挂起点，`cancel()` 之后它一次都不会“回头看”，`cancelAndJoin()` 只能等它自己结束。文档的写法是加 `ensureActive()`、`yield()` 或者 `while (isActive)`；其中 `ensureActive()` 在协程被取消时直接抛 `CancellationException`，`isActive` 只是返回 `false`〔文档：Cancellation and timeouts › Check for cancellation explicitly〕。

阻塞调用是另一类盲区：JVM 上的 `Thread.sleep()`、`BlockingQueue.take()` 不响应协程取消，文档要求用 `runInterruptible()` 包起来才会中断线程〔文档：同上，"Interrupt blocking code when coroutines are canceled"〕。

---

## 第 1 站：业务层 `catch (e: Exception)`——信号第一次被按住

### 这一层的写法在代码评审里挑不出毛病

```kotlin
suspend fun loadProfile(userId: String): Profile =
    try {
        api.fetchProfile(userId)
    } catch (e: Exception) {
        logger.warn("fetch profile failed: $userId", e)
        Profile.empty()
    }
```

兜底、记日志、返回空对象——单看这个函数，它比抛异常更“稳”。但它对取消做的事是：`api.fetchProfile` 里的挂起点抛出 `CancellationException`，被这里接住，日志写成“fetch profile failed”，然后返回一个 `Profile.empty()`。调用方收到的是一个正常返回值，不知道这一轮是被取消的。

### 信号没有消失：每个挂起点都会重新抛一次

这里有个容易被误解的地方：`CancellationException` 被接住，**不等于** `Job` 被恢复。`Job` 仍然处于取消状态；对这段代码而言，发生了什么取决于下一次检查：

- `catch` 之后如果还有 `delay`、`withContext`、`await`、`emit` 这类挂起点，它们进入时会立刻再抛一次 `CancellationException`，然后再次被同一个 `catch` 接住；
- `catch` 之后如果直接 `return Profile.empty()`，这一次「取消」就以「成功返回」的形式交给了上层，中间不会再有任何异常。

所以真正的效果是：信号在每个挂起点亮一次，被这一层的 `catch` 按住一次。只要这一层一直包着它，从函数外部看，取消等于从未发生。开头那段 `repeat(5)` 的例子之所以能跑完所有轮次，就是这个机制——每一轮的 `delay` 都重新抛、每一轮都被重新接住。

### `runCatching` 是同一个动作换了包装

```kotlin
suspend fun loadProfile(userId: String): Profile =
    runCatching { api.fetchProfile(userId) }
        .getOrElse { Profile.empty() }
```

`runCatching` 的行为写在 API 文档里："catching any `Throwable` exception that was thrown from the block function execution"〔文档：kotlin runCatching API 页〕——没有为 `CancellationException` 开例外。`kotlinx.coroutines` 的文档直接点了它的名，说它不会重新抛出 `CancellationException`〔文档源码：kotlinx.coroutines `docs/topics/cancellation-and-timeouts.md`〕。于是 `getOrElse` 在协程被取消时照常执行，返回 `Profile.empty()`。

它比显式的 `catch (e: Exception)` 更难被发现：函数签名上没有任何 `try` 的痕迹，读代码的人看到的是一次“带默认值的结果转换”，很容易把它当成安全的写法。

### 这一层把「被取消」记成了「查询失败」

接住取消的代价不是多写了一行日志，而是让所有下游的逻辑都按「查询失败」处理：显示空状态、写入缓存、触发重试、上报一条错误指标。真实取消的语义是「调用方不再需要这个结果」，这两种语义差得很远。第 3 站会看到，多几层这样的兜底之后，取消会一路被当成失败穿到最上面。

---

## 第 2 站：`finally` 里再挂起，会被同一个异常再打回来

### `finally` 会在取消时执行，但它跑在已取消的协程里

文档说 `try { ... } finally { ... }` 和 `use` 在协程被取消时都会正常执行收尾动作〔文档：Cancellation and timeouts › Cancellation is cooperative〕。所以关闭文件、释放锁这类普通调用放在 `finally` 里没问题。问题出在清理本身需要挂起的时候：

```kotlin
suspend fun archiveDraft(draft: Draft) {
    val temp = openTempFile()
    try {
        writeDraft(temp, draft)        // suspend
        uploadDraft(draft)             // suspend
    } finally {
        temp.close()                   // 普通调用：照常执行
        cleanupRemoteTemp(draft.id)    // suspend：一进去就抛 CancellationException
    }
}
```

价格是：`cleanupRemoteTemp` 这个挂起函数在被取消的协程里执行，进入时立刻抛出 `CancellationException`，清理没有跑完，异常从 `finally` 里离开。如果外层恰好又有一个 `catch (e: Exception)`，这次清理失败也会被写成一条“清理失败”的警告，然后代码继续往下走——看起来什么都没发生。

### `withContext(NonCancellable)` 只为清理开一扇门

文档的说法是："Any attempt to use a suspending function in the `finally` block of the previous example causes `CancellationException`, because the coroutine running this code is cancelled."，随后给的解法是 `withContext(NonCancellable) { ... }`〔文档源码：kotlinx.coroutines `docs/topics/cancellation-and-timeouts.md`，Run non-cancellable block〕。写成代码：

```kotlin
suspend fun archiveDraft(draft: Draft) {
    val temp = openTempFile()
    try {
        writeDraft(temp, draft)
        uploadDraft(draft)
    } finally {
        temp.close()
        withContext(NonCancellable) {
            withTimeoutOrNull(2_000) {   // 给清理自己一个上限
                cleanupRemoteTemp(draft.id)
            }
        }
    }
}
```

`NonCancellable` 的作用域里挂起点不再因为协程被取消而抛异常，清理才能真的跑完。外面套的 `withTimeoutOrNull` 是清理自己的截止时间：清理不能无限等，但它的超时由清理这层决定，不是继承调用方的取消。

### `NonCancellable` 不该包业务逻辑

文档同时给了一条警告：不要把它和 `.launch()`、`.async()` 这类构建器一起用，那会破坏父子关系〔文档：Cancellation and timeouts › Run non-cancelable blocks〕。同样的道理，把整段业务逻辑放进 `withContext(NonCancellable)`，等于手动宣布这段代码不可取消——`withTimeout` 和 `viewModelScope` 的取消对它都不再有效。它只适合“已经开始、必须让它收尾”的那几步：关闭连接、提交偏移量、写审计记录。

---

## 第 3 站：repository / service 再兜一次底

### 每一层都有一份「为你好」的 catch

单个函数里的兜底已经很常见，分层架构会让它变成常态：

```kotlin
class ProfileRepository(
    private val api: Api,
    private val cache: Cache,
    private val logger: Logger,
) {
    suspend fun load(userId: String): Profile? =
        runCatching { api.fetchProfile(userId).also { cache.put(userId, it) } }
            .onFailure { logger.warn("profile load failed", it) }
            .getOrNull()
}

class ProfileService(private val repo: ProfileRepository) {
    suspend fun warmUp(userIds: List<String>) {
        for (id in userIds) {
            val profile = repo.load(id) ?: continue   // 取消在这里变成了一次 continue
            cache.preload(profile)
        }
    }
}
```

每一层单独看都合理：repository 不该让网络错误炸掉调用方，service 不该因为一个用户失败就中断 `warmUp`。叠在一起，取消从 `api.fetchProfile` 抛出，被 `runCatching` 接住，变成 `null`；`warmUp` 的 `?: continue` 把它当成“这个用户没有数据”，进入下一个 `id`。下一轮又抛一次、又被接住、又 `continue`。循环把一次取消消化成了 N 次“跳过”。

### 层数越多，「没有抛出去」越像正常路径

这里还有一个排查上的代价：日志里只会出现 `profile load failed`，永远看不到 “cancelled”。读日志的人会以为后端在报错；写日志的函数没做错什么，它只是把 `CancellationException` 当成了 `Exception` 的一个普通子类。

判断一个 `catch` 该不该放行 `CancellationException`，标准很简单：**这段代码是想知道“操作失败了”，还是想知道“操作被取消了”？** `catch (e: IOException)` 是在处理前者；`catch (e: Exception)` 两者都混了进来，必须把后者放走。

### 重试逻辑把一次取消当成一次普通失败

```kotlin
suspend fun fetchWithRetry(times: Int = 3): Profile? {
    repeat(times) {
        try {
            return api.fetchProfile()
        } catch (e: Exception) {
            // 记一笔，然后继续下一轮
        }
    }
    return null
}
```

对于这段代码，一次取消会先在 `api.fetchProfile()` 里抛出，被 `catch (e: Exception)` 接住；下一次 `api.fetchProfile()` 进入挂起点时又立刻抛出，又被接住。是否真的发出多余的请求，取决于这个 API 在挂起前有没有检查取消；能确定的是函数对外的结论——它把取消记成了“三次都没成”，最后返回 `null`。如果 `times` 是一个配置项，取消就会被消化成与配置同数量的“失败”。

---

## 第 4 站：`withContext` 进块之前、出块之后各看一次

### 块里的阻塞调用不查取消，`withContext` 会替它查

```kotlin
suspend fun loadAndRender(path: String) {
    val lines = withContext(Dispatchers.IO) {
        Files.readAllLines(Path.of(path))   // 阻塞调用，自己不响应取消
    }
    render(lines)                            // 被取消时不会走到这里
}
```

文档专门用 `withContext(Dispatchers.IO)` 举过例子："withContext() checks for cancellation before entering the block and after the block returns"，所以被取消的协程不会把 `lines` 交给 `render`〔文档：Cancellation and timeouts › Handle values safely when canceling coroutines〕。也就是说，`withContext` 本身不制造取消的盲区：块里的阻塞调用即使跑完了，出块后的检查仍会把 `CancellationException` 抛出来。

反过来，这个特性也意味着：如果有一层 `catch (e: Exception)` 包在 `withContext` 外面，取消就会在那里被接住，`render` 不会执行，但调用方收到的是一个“刷新失败”的错误。

### 包住 `withContext` 的 catch 会把取消写成「刷新失败」

```kotlin
suspend fun refresh() {
    try {
        withContext(Dispatchers.IO) { fetch() }
        showContent()
    } catch (e: Exception) {
        showError("刷新失败")   // 取消也走到这里
    }
}
```

页面已经关掉、`viewModelScope` 被取消时，这里会先弹一条“刷新失败”。它不至于让程序崩，但语义是错的：没有请求失败，只是不需要了。把 `catch` 收窄到 `IOException`，或者接住后判断 `CancellationException` 原样抛出，都不会丢掉这个分支。

### `withTimeout` 的异常本身就是 `CancellationException`

文档写明："The `TimeoutCancellationException` that is thrown by `withTimeout` is a subclass of `CancellationException`."〔文档源码：`docs/topics/cancellation-and-timeouts.md`，Timeout〕。这带来两个推论：

```kotlin
suspend fun fetchWithDeadline(): Profile? =
    try {
        withTimeout(1_500) { api.fetchProfile() }
    } catch (e: TimeoutCancellationException) {
        logger.info("deadline exceeded")
        null
    }
```

1. `catch (e: CancellationException)` 会同时接住“这次超时”和“外层把整个任务取消了”，这两件事需要区别对待；只捕 `TimeoutCancellationException` 才能精确处理自己的超时〔文档：同上〕。
2. 外层 `job.cancel()` 抛出的不是 `TimeoutCancellationException`，所以上面这个 `catch` 接不住它，取消能继续往上走——这是这段代码写对了的地方。

只关心“有没有超时”而不需要区分原因时，文档推荐 `withTimeoutOrNull`：超时返回 `null`，不抛异常〔文档：Cancellation and timeouts › Timeout〕。

---

## 第 5 站：`coroutineScope` 与 `supervisorScope` 的分叉

### `coroutineScope`：任一子协程失败，整组一起停

```kotlin
suspend fun loadBoth(): Pair<Profile, Feed> = coroutineScope {
    val profile = async { repo.profile() }
    val feed = async { repo.feed() }
    profile.await() to feed.await()
}
```

文档的规则是：协程遇到 `CancellationException` 以外的异常时，会用这个异常取消它的父协程，这个行为不能覆盖，是结构化并发的稳定机制；反之，用 `Job.cancel()` 取消一个协程，它终止，但不会取消它的父协程〔文档：Coroutine exceptions handling › Exception propagation〕。所以在 `loadBoth` 里：`repo.profile()` 抛 `IOException`，`feed` 会被连坐取消，`coroutineScope` 把这个 `IOException` 抛给调用方；而如果只是某个子协程被正常取消，另一个不受影响。

### `supervisorScope`：失败不连坐，取消仍然向下压

`supervisorScope` 的作用是只让失败单向传播：文档说它 "propagates the cancellation in one direction only and cancels all its children only if it failed itself"，并且和 `coroutineScope` 一样会等所有子协程结束〔文档：Coroutine exceptions handling › Supervision scope〕。取消的方向没有变：父 scope 自己被取消时，所有子协程照样全部取消。

这个组合很容易写出一段看起来很稳、实际吞取消的代码：

```kotlin
suspend fun loadDashboard() = supervisorScope {
    val profile = async { repo.profile() }
    val feed = async { repo.feed() }
    val p = runCatching { profile.await() }.getOrElse { Profile.empty() }
    val f = runCatching { feed.await() }.getOrNull()
    Dashboard(p, f)
}
```

`supervisorScope` 保证一个子协程失败不影响另一个，`runCatching` 又把每个 `await()` 的异常换成默认值。当页面被关、父 scope 被取消时，`profile.await()` 和 `feed.await()` 都会抛出 `CancellationException`，两次都被 `runCatching` 接住，函数最后**正常返回**一个 `Dashboard(empty, null)`——上层看不到任何取消。`supervisorScope` 控制的是“失败要不要连坐”，它不负责替你决定“取消要不要放行”。

### 取消不连坐，失败才连坐

把这一站压缩成一句：在 `supervisorScope` 里，**失败**止步于出问题的那个子协程（交给它自己的异常处理），**取消**仍然从父 scope 流向每一个子协程。处理 `await()` 的结果时，只捕具体的失败类型；看到 `CancellationException` 就让它走。

---

## 第 6 站：`async` 把异常留到 `await()` 才交出来

### `launch` 的异常当场爆发，`async` 的异常挂在 `Deferred` 上

文档说：自动传播异常的构建器（`launch`）和把异常暴露给使用者的构建器（`async`、`produce`）是两类；`async` 总是把所有异常收进结果里的 `Deferred`，连装在它上面的 `CoroutineExceptionHandler` 都不起作用〔文档：Coroutine exceptions handling › Exception propagation〕。这决定了取消信号在 `async` 这条路径上的出口不是“顶层”，而是 `await()`（或者 `join()`）那一刻。

### 被取消的 `Deferred`，`await()` 抛出的是取消

```kotlin
val deferred = async { repo.profile() }
// ...
deferred.cancel()
val value = deferred.await()   // 抛 CancellationException
```

如果整个父 scope 被取消，`await()` 处抛出的同样是 `CancellationException`；如果 `async` 体里抛的是 `IOException`，`await()` 抛出的才是 `IOException`。文档还提了一句容易被忽略的细节：取消异常默认是透明的，子协程取消时带上的“原始原因”在往上走的时候会被解开〔文档：Coroutine exceptions handling › Exceptions aggregation〕——所以顶层看到的往往不是一条 `CancellationException` 堆栈，而是真正导致取消的那个异常。

### `catch (e: Exception)` 包住 `await()`，取消就换成了兜底值

```kotlin
val result = try {
    deferred.await()
} catch (e: Exception) {
    null   // 取消与失败在这里合流
}
```

这是 `async` 分支上最常见的一处吞咽。`deferred.await()` 是这条异步路径唯一的异常出口；把它包进 `catch (e: Exception)`，`IOException` 和 `CancellationException` 就一起变成 `null`。`deferred.cancel()` 这句调用表面上“取消了一个任务”，如果后面还有一个 `await()` 被宽 catch 包着，取消实际只会表现为一个空结果。

---

## 第 7 站：顶层 scope，以及 Android 上取消是谁发起的

### `viewModelScope` 在 `onCleared()` 里被取消

Android 官方文档说，`ViewModel` 有 `viewModelScope`，`Lifecycle` 有 `lifecycleScope`，它们都是绑定生命周期的 `CoroutineScope`；`viewModelScope` 的取消由 `ViewModel` 自己在 `onCleared()` 里完成〔文档：Android Developers › Improve app performance with Kotlin coroutines〕。换句话说，取消是框架发起的——发起方不等人回话，也不会检查你的 `catch` 写了什么。

```kotlin
class ProfileViewModel(private val repo: ProfileRepository) : ViewModel() {
    private val _state = MutableStateFlow<ProfileUiState>(ProfileUiState.Loading)
    val state: StateFlow<ProfileUiState> = _state

    fun load(userId: String) {
        viewModelScope.launch {
            val profile = repo.loadProfile(userId)   // 内部 runCatching + getOrElse 的话
            _state.value = ProfileUiState.Ready(profile)  // 这一行仍会执行
        }
    }
}
```

如果 `repo.loadProfile` 像第 1 站那样用 `runCatching { ... }.getOrElse { Profile.empty() }`，那么 `onCleared()` 取消掉 `viewModelScope` 时，`loadProfile` 会把取消接住并返回 `Profile.empty()`，紧接着 `_state.value = Ready(empty)` 照常执行完。目标对象已经被清理了，状态却还在被写——这类“泄漏”不会有异常，也不会留下日志。

### 被吞掉的取消不会出现在 `CoroutineExceptionHandler` 里

文档写得很清楚：`CancellationException` 被所有 handler 忽略，只能从 `catch` 块里拿到它当调试信息用〔文档：Coroutine exceptions handling〕；而 `CoroutineExceptionHandler` 只处理没有被任何地方捕获的异常。所以取消被吞掉之后，**没有任何地方会报警**：

- 不会崩，因为取消本来就设计成“正常结束”；
- 不会进 `CoroutineExceptionHandler`/`Thread.uncaughtExceptionHandler`；
- 不会出现在日志里，除非你自己打印。

能观察到它的只有 `Job` 的状态和代码的实际行为：该停的循环还在跑、`cancelAndJoin()` 迟迟不返回、`withTimeout` 的等待比预期长。这也是为什么这个 bug 能长期藏在业务层兜底里的原因。

---

## 分叉：Flow 的 `catch` 只接上游，不接下游

### 文档里 `catch` 的边界

`Flow.catch` 的 KDoc 原文："If the upstream flow completes with an exception, this operator catches that exception ... This operator is *transparent* to exceptions that occur in downstream flow and does not catch exceptions that are thrown to cancel the flow."〔文档源码：kotlinx.coroutines `flow/operators/Errors.kt`，`Flow.catch` KDoc〕

```kotlin
flow { emit(fetch()) }                 // 上游
    .map { parse(it) }                 // 上游
    .catch { e -> emit(cached()) }     // 只接 fetch / parse 抛出的异常
    .collect { value -> render(value) } // 这里抛的，.catch 接不到
```

文档网页的说法一致："You can use the `.catch()` operator to handle exceptions from the upstream flow"〔文档：Flows › Flow exceptions〕。所以下游的 `render` 抛异常，或者在 `collect` 所在协程被取消，`catch` 都不会拦；它们由 `collect` 的调用方处理。

### `flow { }` 里自己写 try/catch，会把取消也接住

```kotlin
fun items(): Flow<Item> = flow {
    try {
        repeat(100) { emit(load(it)) }
    } catch (e: Exception) {
        logger.warn("load failed", e)   // 取消也走到这里
    }
}
```

当收集被取消时，`emit(load(it))` 在挂起点抛出 `CancellationException`，被这里的 `catch (e: Exception)` 接住，记完日志后 `flow` 块正常结束——对 `collect` 来说，这是一个“正常跑完的流”。文档在讲异常透明性时说：在 flow builder 里接住下游抛进来的异常后必须重抛，才能让 `collect()` 的调用方处理〔文档：Flows › Flow exceptions〕。取消也是同一类“应该交给调用方”的信号。

### 下游的兜底只能写在 `collect` 外面

```kotlin
try {
    items().collect { render(it) }
} catch (e: IOException) {
    showError("加载失败")
}
```

这里的 `catch` 只捕 `IOException`，协程被取消时抛出的 `CancellationException` 不会被它接住。如果想在 Flow 层做“上游失败就换缓存值”，`.catch` 是合适的工具——它按文档的设计不接取消、也不接下游；如果需要在 `.catch` 的 action 里只处理某类异常，可以 `if (e !is IOException) throw e` 原样放行〔文档源码：`Flow.catch` KDoc 示例〕。

---

## 回到正确的写法

### 写法一：只捕具体的异常类型

```kotlin
suspend fun loadProfile(userId: String): Profile? =
    try {
        api.fetchProfile(userId)
    } catch (e: IOException) {   // 只接网络层失败
        logger.warn("fetch profile failed: $userId", e)
        null
    }
```

在 JVM 上，`kotlinx.coroutines.CancellationException` 是 `java.util.concurrent.CancellationException` 的类型别名，属于 `IllegalStateException` 一支；所以 `catch (e: RuntimeException)` 甚至 `catch (e: IllegalStateException)` 都会把它接住。想靠“捕得窄一点”避开取消，就得窄到真正的业务异常类型（`IOException`、自定义的 `ApiException`），而不是换个宽泛层级。

### 写法二：接到了就原样抛出

```kotlin
try {
    riskyCall()
} catch (e: Exception) {
    if (e is CancellationException) throw e
    handleFailure(e)
}
```

文档用词是 "If you must catch it, rethrow it to let the cancellation propagate correctly through the coroutine hierarchy."〔文档：Cancellation and timeouts › Cancel coroutines〕。用 `throw e` 而不是 `throw CancellationException()`，是为了保留原始异常对象：取消异常在往上走时默认会被解开，原始原因还要靠它带上去〔文档：Coroutine exceptions handling › Exceptions aggregation〕。

### 写法三：计算循环里放检查点

```kotlin
for (item in items) {
    ensureActive()      // 被取消时抛 CancellationException
    process(item)       // 不挂起、纯 CPU 的工作
}
```

`ensureActive()` 抛异常，`isActive` 返回布尔，`yield()` 会释放线程并顺带检查取消〔文档：Cancellation and timeouts › Check for cancellation explicitly〕。计算密集的长循环里每轮放一个 `ensureActive()`，取消才有机会生效；`suspendCoroutine()` 手写的挂起函数同理，得自己接上取消（文档推荐改用 `suspendCancellableCoroutine()`）。

### 写法四：清理走 `NonCancellable`，把异常继续往上放

```kotlin
suspend fun sync() {
    val temp = openTempFile()
    try {
        withContext(Dispatchers.IO) { upload(temp) }
    } catch (e: IOException) {
        logger.warn("upload failed", e)
    } finally {
        temp.close()
        withContext(NonCancellable) {
            withTimeoutOrNull(2_000) { reportResult() }
        }
    }
}
```

`catch` 只接 `IOException`，取消继续往上走；`finally` 在 `NonCancellable` 里跑完清理，然后原来的 `CancellationException` 照常离开函数。清理有上限，取消没有被接住。

### 写法五：非要用 `runCatching`，就自己把取消放行

```kotlin
suspend fun <T> runCatchingCancellable(block: suspend () -> T): Result<T> =
    try {
        Result.success(block())
    } catch (e: CancellationException) {
        throw e
    } catch (e: Throwable) {
        Result.failure(e)
    }
```

或者至少在使用处检查一次：

```kotlin
runCatching { api.fetchProfile(userId) }
    .onFailure { if (it is CancellationException) throw it }
    .getOrNull()
```

`runCatching` 的问题不在它的实现，而在它的契约——捕获一切 `Throwable`；只要把它用在 `suspend` 调用外面，它就会把取消一起吞掉。包一层“放行取消”的版本，比在每个调用处记得检查省事。

---

## 怎么确认自己没有吞掉

### 写一个会因为吞掉而失败的测试

```kotlin
class FakeApi : Api {
    val started = CompletableDeferred<Unit>()
    override suspend fun fetchProfile(userId: String): Profile {
        started.complete(Unit)
        awaitCancellation()   // 一直到被取消
    }
}

@Test
fun `取消时 loadProfile 不应该返回默认值`() = runTest {
    val api = FakeApi()
    val repo = ProfileRepository(api)   // 构造参数从略
    val returned = CompletableDeferred<Profile>()
    val job = launch { returned.complete(repo.loadProfile("u-1")) }

    api.started.await()   // 让 loadProfile 进入挂起
    job.cancel()
    job.join()

    assertFalse(returned.isCompleted)
}
```

写法要点在最后一句：**不要断言 `job.isCancelled`**——`job.cancel()` 一旦调用，这个 `Job` 就处于取消状态，即使函数体吞掉异常正常返回，`isCancelled` 也是 `true`。要断言的是“取消之后函数有没有交出返回值”：吞掉取消的实现会执行 `returned.complete(Profile.empty())`，`isCompleted` 变成 `true`，测试失败；正确实现里 `returned` 永远等不到值。

### 三个线上观测点

- **日志里的“失败”**：页面关闭、超时之后，日志还在刷 `load failed`，先怀疑 `catch (e: Exception)` 接了取消。
- **`cancelAndJoin()` / `join()` 的耗时**：取消后等待时间接近被取消任务本身的执行时间，说明有循环没检查取消，或者清理在已取消的协程里卡住。
- **超时的时间**：`withTimeout(100)` 实际等了几秒才抛，同样说明被取消的代码没有配合——取消是协作式的，外层只能等它跑完。

---

## 收束：取消只有一条路能传出去

`job.cancel()` 做的事很少：把一个 `Job` 标成取消状态。真正让上层知道“这次停是被取消”的，是 `CancellationException` 从挂起点抛出后，沿着每一层调用栈往外走。这条路上，`catch (e: Exception)`、`runCatching().getOrElse`、`catch` 里的 `onFailure`、`flow { }` 里的兜底，都是一个个闸门；你可以在闸门上记日志、做清理、决定要不要重试，但**取消信号要原样放行**。

判断一段代码有没有吞取消，看一件事就够了：协程被取消时，这个函数的结论是“抛出了取消”，还是“返回了一个看起来正常的值”。前者让取消继续传播，后者让取消在那一层永远停住。
