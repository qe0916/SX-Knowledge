# 第七部分：WorkManager

### 使用 WorkManager 调度任务

WorkManager 是一种具有向后兼容性且简单灵活的库，用于处理可延迟的后台工作。WorkManager 是 Android 平台上推荐的任务调度程序，用于处理可延迟的工作，同时可保证其得到执行。

#### 什么是 WorkManager？

WorkManager 属于 Android Jetpack 的一部分，是一种架构组件，用于处理既需要机会性执行，又需要有保证的执行的后台工作。机会性执行意味着 WorkManager 会尽快执行您的后台工作。有保证的执行意味着 WorkManager 会负责通过逻辑保障在各种情况下启动您的工作，即使用户离开您的应用也无妨。WorkManager 是在主线程以外运行任务的一种方式

---

**WorkManager 的优势（部分）**

- 支持异步一次性任务和定期任务。
- 支持网络条件、存储空间和充电状态等约束条件。
- 链接复杂的工作请求，例如并行运行工作。
- 将来自一个工作请求的输出用作下一个工作请求的输入。
- 处理到 API 级别 14 的 API 级别向后兼容性（请参阅备注）。
- 无论是否使用 Google Play 服务都可以运行。
- 遵循系统健康最佳实践。
- 支持在应用界面中轻松显示工作请求的状态。


#### 何时使用 WorkManager

WorkManager 库非常适合需要完成的任务：这些任务的运行不依赖于应用在工作加入队列后继续运行。即使应用已关闭或用户返回主屏幕，这些任务仍会运行。
典型示例：

- 定期查询最新新闻报道
- 对图片应用过滤条件，然后保存图片。
- 定期将本地数据与网络上的数据同步

对应 Gradle 依赖项语句为：

```kotlin
implementation("androidx.work:work-runtime-ktx:(版本号)")
```


#### WorkManager 基础知识

**一、WorkManager 的一些类：**

1. Worker / CoroutineWorker：Worker 是一个在后台线程上同步执行工作的类。需要的是异步工作时，可以使用 CoroutineWorker，它可与 Kotlin 协程进行互操作。
2. WorkRequest：此类表示请求执行某些工作。WorkRequest 用于定义 worker 是需要运行一次还是定期运行。也可以对 WorkRequest 设置约束条件，要求在运行工作之前满足特定条件。
3. WorkManager：此类实际上会调度 WorkRequest 并使其运行。它以一种在系统资源上分散负载的方式调度 WorkRequest，同时遵循指定的约束条件。


**二、WorkManager 使用 Result.success() 和 Result.failure() 来指示所请求的工作执行后的最终状态。**

**三、WorkRequest 有两种类型，都继承自抽象父类 WorkRequest：**
OneTimeWorkRequest：仅执行一次的 WorkRequest。
PeriodicWorkRequest：按周期重复执行的 WorkRequest。

这两种类型都有其专用 Builder：

1. OneTimeWorkRequest 对应的 Builder 是 OneTimeWorkRequestBuilder，构造器：OneTimeWorkRequestBuilder< YourWorker >()
2. PeriodicWorkRequest 对应的 Builder 是 PeriodicWorkRequestBuilder，构造器：PeriodicWorkRequestBuilder< YourWorker >(15, TimeUnit.MINUTES)


**四、WorkManager 类自带的方法**
enqueue 方法：把构建好的 WorkRequest 提交给 WorkManager 的底层调度系统，让系统安排这个任务进入待执行队列。
enqueue 只是入队，不保证立即执行（与 Service 的 start 不同，启用后不一定会立刻运行）

输入和输出通过 Data 对象传入和传出 worker。Data 对象是轻量化的键值对容器。它们用于存储少量可通过 WorkRequest 传入和传出 worker 的数据。


**五、WorkManager 工作链**
使您能够创建按顺序运行或并行运行的单独 WorkerRequest。
链接的另一个特点是它能够接受输入并生成输出。一个 WorkRequest 的输出将成为链中下一个 WorkRequest 的输入。

调用 OneTimeWorkRequest.from(CleanupWorker::class.java) 等同于调用 OneTimeWorkRequestBuilder<CleanupWorker>().build()。


#### beginWith 方法

beginWith 方法的作用是：把多个独立的后台任务按照指定的顺序、依赖关系组织成一个“工作流”，并保证任务按顺序接力执行。和 then 方法搭配使用。

第一个 Worker 处理完毕后，返回 Result.success(outputData)
下一个 Worker 通过 inputData 提取参数时，会自动收到上一个 Worker 导出的 outputData。

**核心约束与注意事项**

1. 返回值类型：beginWith() 返回的不是 Operation，而是一个 WorkContinuation 对象（任务链对象）。因此你必须在链条的末尾调用 .enqueue() 才能让整条链生效入队。
2. 仅支持一次性任务：beginWith() 只支持 OneTimeWorkRequest（包含其列表），不支持周期性任务（PeriodicWorkRequest）。因为周期性任务是无限循环的，逻辑上无法定义“周期任务完成后再去执行下一个任务”。
3. 单一职责原则（First Principle）：使用 beginWith() 的本质，是为了遵循软件工程的“单一职责”。把“清理”、“滤镜”、“保存”拆分成 3 个独立的小 Worker，代码可复用性与可测试性会大幅提升，而 beginWith 就是把它们粘合起来的胶水。


#### 知识库手册：Jetpack WorkManager 进阶指南

> **核心定义**：用于执行可延迟、保障可靠性（Persistent）的后台任务的 Jetpack 组件。
> **适用场景**：日志上传、离线数据同步、大文件导出、图片视频后台处理。

---

#### 1. 核心 API 速查表

| 类 / 接口            | 核心作用                         | 关键方法 / 关键属性                                                |
|:----------------- |:---------------------------- |:---------------------------------------------------------- |
| `CoroutineWorker` | 任务执行载体（运行在 `Dispatchers.IO`） | `doWork(): Result`                                         |
| `Data`            | 任务间参数传递（大小限制 **10 KB**）      | `inputData.getXXX()`, `workDataOf()`                       |
| `Constraints`     | 任务运行的前提环境要求                  | `setRequiresCharging()`, `setRequiredNetworkType()`        |
| `WorkRequest`     | 任务请求包装类（一次性/周期性）             | `OneTimeWorkRequestBuilder`, `PeriodicWorkRequestBuilder`  |
| `WorkManager`     | 系统级任务调度单例                    | `enqueue()`, `beginWith().then()`, `getWorkInfoByIdFlow()` |

---

#### 2. 关键语法模式与代码模版

**模式 A：定义带入参和出参的 Worker**

```kotlin
class SampleWorker(ctx: Context, params: WorkerParameters) : CoroutineWorker(ctx, params) {
    override suspend fun doWork(): Result {
        val input = inputData.getString("KEY_IN") ?: return Result.failure()
        // ... 执行逻辑 ...
        val output = workDataOf("KEY_OUT" to "Result Value")
        return Result.success(output)
    }
}
```

**模式 B：链式任务编排与入队**（与上文"beginWith 方法"互为补充）

```kotlin
workManager
    .beginWith(taskA)
    .then(taskB)
    .then(taskC)
    .enqueue()
```

#### 3. 避坑指南与底层陷阱

1. Data 对象 10 KB 大小限制
   Data 底层会被序列化存入 SQLite。绝对不能在 Data 中传递 Bitmap 或大数组！只能传递 URI、字符串路径或数据库 ID。

2. 周期性任务（PeriodicWorkRequest）的时间下限
   周期性任务的最小间隔时间为 15 分钟。任何小于 15 分钟的设置都会被系统强制修正为 15 分钟。

3. 任务重试与退避策略 (Backoff Policy)
   当 doWork() 返回 Result.retry() 时，WorkManager 会自动按照退避策略重新调度任务。建议配置 setBackoffCriteria(BackoffPolicy.EXPONENTIAL, ...) 避免频繁打爆服务器。

### 高级 WorkManager 和测试

#### 确保工作具有唯一性

1. 一次只希望运行一个工作链。例如，也许您有一条将本地数据与服务器同步的工作链。您可能需要先完成首次数据同步，然后再开始新的数据同步。为此，请使用 beginUniqueWork() 而非 beginWith()，并且要提供唯一的 String 名称。这个输入会命名整个工作请求链，以便您一起引用和查询这些请求。

2. 还需要传入 ExistingWorkPolicy 对象。此对象会告知 Android OS 如果工作已存在，会发生什么情况。可能的 ExistingWorkPolicy 值为 REPLACE、KEEP、APPEND 或 APPEND_OR_REPLACE。


#### 根据工作状态标记和更新界面

可以通过如下三种方法（不止这三种）来获取工作信息

1. 使用 id 获取工作，对应的 WorkManager 方法：getWorkInfoByIdLiveData()，此函数按 ID 返回特定 WorkRequest 的单个 LiveData< WorkInfo >。

2. 使用唯一链名称获取工作，对应的 WorkManager 方法：getWorkInfosForUniqueWorkLiveData()，此函数为 WorkRequest 的唯一链中的所有工作返回 LiveData< List < WorkInfo >>。

3. 使用标记获取工作，对应的 WorkManager 方法：getWorkInfosByTagLiveData()，此函数为标记返回 LiveData< List < WorkInfo >>。


WorkInfo 对象包含有关 WorkRequest 的当前状态的详细信息，其中包括：
工作是否为 BLOCKED、CANCELLED、ENQUEUED、FAILED、RUNNING 或 SUCCEEDED。
WorkRequest 是否已完成，并且工作有任何输出数据。

这些方法会返回 LiveData。LiveData 是生命周期感知型可观察数据容器。我们通过调用 .asFlow() 将其转换为 WorkInfo 对象的 Flow。


#### 取消工作

可以使用 ID、标记和唯一链名称取消工作。

取消工作 API 对照表

| 类型          | WorkManager 方法       | 说明                                     |
|:----------- |:-------------------- |:-------------------------------------- |
| 使用 id 取消工作  | cancelWorkById()     | 此函数按 ID 取消特定的单个 WorkRequest（参数为 UUID）。 |
| 使用唯一链名称取消工作 | cancelUniqueWork()   | 此函数按唯一链名称取消该链中的所有未完成工作（参数为 String）。    |
| 使用标记取消工作    | cancelAllWorkByTag() | 此函数按标记取消包含该指定标记的所有未完成工作（参数为 String）。   |
| 取消所有工作      | cancelAllWork()      | 此函数取消该应用入队的所有未完成工作。                    |


#### 可调用引用/方法引用（一种语法糖）

1. 只要一个已有方法的参数类型和返回值，与形参所要求的**函数类型（Function Type）**完全匹配，Kotlin 就允许你直接使用 对象::方法名 来代表这个函数，而无需再用 { ... } 嵌套一层闭包
   ![CpImages/image-56.png](../CpImages/image-56.png)

2. 绑定的方法引用 (Bound Callable Reference)
   :: 的使用分为绑定和未绑定两种形式：

   1. 绑定对象引用（截图中的形式）：对象实例::方法名
      例子：blurViewModel::applyBlur
      解释：它不仅引用了 applyBlur 这个函数，而且将这个函数绑定到了 blurViewModel 这个具体的内存对象上。当回调触发时，相当于直接在 blurViewModel 实例上执行该方法。
   2. 未绑定类引用：类名::方法名
      例子：String::isNotEmpty
      解释：只引用了类的方法，并没有绑定具体的实例。调用时需要把类实例作为第一个参数传进去。
   3. 双冒号的其他用法

| 用法           | 语法示例                     | 说明                                      |
|:------------ |:------------------------ |:--------------------------------------- |
| 方法引用         | viewModel::applyBlur     | 引用一个成员函数。                               |
| 属性引用         | viewModel::blurAmount    | 引用一个变量/属性，可用于获取属性反射信息或 Getter/Setter。   |
| 构造函数引用       | ::User 或 ::BlurWorker    | 引用类的构造函数，等价于 { User() }。                |
| 类引用 (KClass) | MainActivity::class.java | 获取 Kotlin 或 Java 的类反射对象（常用于 Intent 跳转）。 |


#### 工作约束

WorkManager 支持 Constraints。约束条件是运行 WorkRequest 之前必须满足的要求。

对于 requiresDeviceIdle() 约束条件，如果向其传递值 true，则仅当设备空闲时，工作才会运行。
对于 requiresStorageNotLow() 约束条件，如果向其传递值 true，则仅当存储空间充足（不低于阈值）时，工作才会运行。

#### 为 WorkManager 实现编写测试

worker 中完成的工作无法直接访问界面，属于业务逻辑，且 WorkManager 需要 Android Context 才能运行，默认情况下，本地单元测试没有 Context，所以即使没有要测试的直接界面元素，也必须使用界面测试。


测试 worker 需要不同的工作构建器。WorkManager API 提供两种不同的构建器：
TestWorkerBuilder
TestListenableWorkerBuilder

借助这两个构建器都可以测试 worker 的业务逻辑。对于 CoroutineWorkers（例如 CleanupWorker、BlurWorker 和 SaveImageToFileWorker），请使用 TestListenableWorkerBuilder 进行测试，因为它会处理协程的线程复杂性。

---
