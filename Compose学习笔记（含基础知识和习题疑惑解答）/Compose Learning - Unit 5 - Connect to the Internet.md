## 第五部分：连接到互联网

### 从互联网获取数据

#### kotlin园地中的协程（coroutine）简介

##### 同步代码

一个函数是同步函数还是异步函数取决于其组成部分。
同步函数仅在其任务彻底完成后才会返回。

delay() 实际上是 Kotlin 协程库提供的特殊挂起函数。main() 函数的执行将在此时挂起（即暂停），然后在指定的延迟时长结束后恢复执行。

调用协程库中提供的 runBlocking() 函数来封装现有代码。runBlocking() 用于运行一个事件循环，该事件循环可在每项任务准备好恢复时从中断处继续执行任务，因此可以同时处理多项任务。

runBlocking() 是同步函数；在其 lambda 块中的所有工作完成之前，它不会返回。这意味着它会等待 delay() 调用中的工作完成，然后执行之后的语句。

**挂起函数**
挂起函数只能从协程或从其他挂起函数中调用。

在函数声明中的fun 关键字前添加suspend修饰符可以使其成为挂起函数。但其不一定会发生非阻塞挂起，只是赋予了该函数“拥有挂起能力”的权限。

挂起函数可包含零个或多个挂起点。挂起点是函数内可挂起函数执行的位置。函数执行恢复后，会从代码中上次中断的地方继续执行函数的其余部分。

想知道执行程序所用的时间（包含延迟时间在内），那么可以将代码封装在对 measureTimeMillis() 的调用中，以毫秒为单位返回运行传入的代码块所用的时间。添加 import 语句 (import kotlin.system.*) 以访问此函数。输出执行时间并除以 1000.0，将毫秒转换为秒。

```
import kotlin.system.*
import kotlinx.coroutines.*

fun main() {
    val time = measureTimeMillis {
        runBlocking {
            println("Weather forecast")
            printForecast()
            printTemperature()
        }
    }
    println("Execution time: ${time / 1000.0} seconds")
}
suspend fun printForecast() {
    delay(1000)
    println("Sunny")
}

suspend fun printTemperature() {
    delay(1000)
    println("30\u00b0C")
} 
```

##### 异步代码

**launch（）**
使用协程库中的 launch() 函数启动一个新协程。如需并发执行任务，请向代码中添加多个 launch() 函数，以便多个协程可以同时执行。

使用协程编写代码的方式称为结构化并发。

Kotlin 中的协程遵循名为结构化并发的关键概念，即除非您明确要求并发执行（例如，使用 launch()），否则代码在默认情况下依序执行并与底层事件循环协同工作。此原则假定，如果您调用一个函数，那么无论该函数在实现细节中使用了多少协程，都应在彻底完成其工作后再返回。即使因异常而失败，一旦系统抛出异常，该函数也不再有待处理的任务。因此，在函数返回控制流后，所有工作都会完成，无论函数抛出异常还是成功完成工作都是如此。

Kotlin 协程通过结构化并发，为所有并发任务划定了明确的“作用域边界”。调用一个函数，要么它内部所有协程全部成功完成后返回；要么内部任何一个环节出错，所有子任务全部清理干净后抛出异常返回 —— 绝不会在后台留下任何不受控制的悬空任务。

launch() 具有“触发后不理”的性质。您可以使用 launch() 触发一个新协程，而无需担心其工作何时完成。

**async（）**
关心协程何时完成并需要从中返回的值，使用协程库中的 async() 函数。

async() 函数会返回一个类型为 Deferred 的对象，就好像在承诺结果准备就绪后就会出现在其中。您可以使用 await() 访问 Deferred 对象上的结果。

```
import kotlinx.coroutines.*

fun main() {
    runBlocking {
        println("Weather forecast")
        val forecast: Deferred<String> = async {
            getForecast()
        }
        val temperature: Deferred<String> = async {
            getTemperature()
        }
        println("${forecast.await()} ${temperature.await()}")
        println("Have a good day!")
    }
}

suspend fun getForecast(): String {
    delay(1000)
    return "Sunny"
}

suspend fun getTemperature(): String {
    delay(1000)
    return "30\u00b0C"
}
```

##### Deferred是一个接口，继承自Job，它是一个可以取消，可以等待完成的任务，且具备返回结果的能力。

##### 使用Deferred的原因是为了在并发任务中，简洁地获取返回值，且不阻塞线程。

可以通过对 Deferred 对象调用 await() 来访问这些协程的结果。

```
import kotlinx.coroutines.*

fun main() {
    runBlocking {
        println("Weather forecast")
        val forecast: Deferred<String> = async {
            getForecast()
        }
        val temperature: Deferred<String> = async {
            getTemperature()
        }
        println("${forecast.await()} ${temperature.await()}")
        println("Have a good day!")
    }
}

suspend fun getForecast(): String {
    delay(1000)
    return "Sunny"
}

suspend fun getTemperature(): String {
    delay(1000)
    return "30\u00b0C"
}
```

**并行分解**
并行分解是将一个问题分解成可以并行解决的更小的子任务。子任务的结果准备好之后，您可以将其合并为最终结果。

**coroutineScope{} 函数**
coroutineScope{} 用于为任务创建局部作用域。在此作用域内启动的协程会归入此作用域内，这对取消和异常都会产生影响。

使用 coroutineScope() 时，即使函数内部是并发完成工作的，调用方也会将其视为同步操作，因为 coroutineScope 只有在所有工作完成后才会返回。

##### 关于结构化并发的要点：您可以将多个并发操作放入单个同步操作中，在这种情况下，并发是一个实现细节。对发起调用的代码只有一个要求：它必须在挂起函数或协程中。除此之外，发起调用的代码的结构不需要考虑并发细节。

<br><br>

##### 异常和取消

异常是指代码执行期间发生的意外事件，应实现适当的方法来处理异常，以防止应用崩溃。

**协程异常**
可以抛出AssertionError方法并传入详细说明响应错误的消息字符串

```
throw AssertionError("Temperature is invalid")
```

协程存在父子关系，当某个子协程因发生异常而失败时，异常会向上传播。系统会取消父协程，继而取消所有其他子协程

**try-catch 异常** (异常捕获)
使用try-catch将可能会抛出异常的代码块括起来，格式类似java的异常捕获，且同样适用于包含协程的异步代码。

提供方会执行工作并生成结果。使用方则使用相应结果。当提供方存在异常时，如果异常未得到处理，使用方便会获取相应异常，而协程也将失败。不过，如果提供方能够捕获并处理异常，使用方便不会看到相应异常，并会看到有效的结果。

##### 对于以 launch() 开头的协程与以 async() 开头的协程，异常的传播方式有所不同。在以 launch() 开头的协程内，系统会立即抛出异常。

<br><br>

##### 在协程代码中的 try-catch 语句中，请避免捕获常规 Exception，因为这包含的异常极多。您可能会无意中捕获并抑制某个错误，而实际上这个错误属于代码中应该予以修复的 bug。另一个重要原因是，协程的取消（参见下文）依赖于 CancellationException。因此，如果您捕获任何类型的 Exception（包括 CancellationExceptions）而不重新将其抛出，协程内的取消行为便可能与预期不同。

<br><br>

**取消**

```
...

suspend fun getWeatherReport() = coroutineScope {
    val forecast = async { getForecast() }
    val temperature = async { getTemperature() }

    delay(200)
    temperature.cancel()

    "${forecast.await()}"
}

...
```

- 协程可以取消，但不会影响同一作用域内的其他协程，并且父协程不会取消。
- 取消操作必须协同工作，因此您应实现协程，这样才能将其取消。

<br><br>

##### 协程概念

异步或并发执行工作时，您需要回答一些问题，包括执行工作的方式、协程应存在的时长、协程取消或因错误而失败时应执行的操作等。协程遵循结构化并发原则，当您在结合使用不同机制的代码中使用协程时，这一原则会迫使您不得不回答这些问题。

**作业**

- 使用 launch() 函数启动协程时，它会返回一个 Job 实例。作业包含协程的句柄（即对协程的引用），因此您可以管理其生命周期。
- 从以 async() 函数开头的协程返回的 Deferred 对象也是 Job，并且包含相应协程未来的结果。
- 作业可用于控制协程的生命周期或持续时间（job.cancel()）
- 协程因为其他原因（例如被取消或者失败引发异常）而完成时。会像（协程及其启动的所有协程均已完成所有工作）一样仍被视为完成。
- 作业会跟踪协程之间的父子关系

<br><br>

**作业层次结构**

- 当一个协程启动另一个协程时，从新协程返回的作业称为原始父作业的子级。
- 这些父级与子级关系形成了作业层次结构，其中的每个作业都可以启动其他作业，依此类推。

**这些父级与子级的关系会规定子级和父级以及属于同一个父级的其他子级的某些行为。**
影响如下：

- 如果某个父作业被取消，那么其子作业也会被取消。
- 使用 job.cancel() 取消某个子作业时，该子作业会终止，但其父级不会被取消。
- 如果某个作业失败并引发异常，其父级中具有该异常的作业也会被取消。这称为错误向上传播（到父级、父级的父级，依此类推）。

**CoroutineScope**

- 协程通常启动到 CoroutineScope 中。这可以确保没有不受管理而不知所踪的协程，因此不会浪费资源。
- launch() 和 async() 是 CoroutineScope 的扩展函数。对该作用域调用 launch() 或 async()，以在该作用域内创建新协程。
- CoroutineScope 与生命周期相关联，生命周期对该作用域内的协程存留时长设置了界限。如果某个作用域被取消，那么其作业也会被取消，而且取消会传播到其子作业。如果作用域内的某个子作业失败并引发异常，那么其他子作业会被取消，父作业也会被取消，而且会向调用方重新抛出异常。

结构化并发的思路是，协程具有层次结构，任务可以启动子任务，子任务可以再启动子任务。这种层次结构的单位称为协程作用域。协程作用域应始终与生命周期相关联。

在具有定义明确的生命周期实体中，android支持协程作用域。在这些作用域内启动的协程将遵循相应实体的生命周期。对应实体被销毁时，对应的协程作用域也会被取消，且所有子协程也会被自动取消。

- CoroutineScope的实现细节：
    其被声明为一个接口并包含一个 CoroutineContext 作为变量。

**CoroutineContext**
CoroutineContext 提供将在其中运行协程的上下文的相关信息。CoroutineContext 本质上是一个用于存储元素的映射，其中的每个元素都有一个唯一的键。

上下文中可能包含的字段（非必填）：

- name - 协程的名称，用于唯一标识协程
- job - 控制协程的生命周期
- dispatcher - 将工作分派到适当的线程
- exception handler - 处理协程中执行的代码所抛出的异常

**以下是 CoroutineContext 的默认值，如果您没有为其提供值，则会使用这些值：**

- 协程名称的默认值为“coroutine”
- 父作业无默认值
- 协程调度程序的默认值为 Dispatchers.Default
- 异常处理程序无默认值

子协程将从父协程继承CoroutineContext，但只会为刚创建的携程替换作业。
也可以替换从父上下文继承的任何元素，只需要对要更改的部分向launch或async函数传入参数即可。

<br><br>

**调度程序**
调度程序的作用是将工作分派或分配到线程。

协程使用调度程序来确定用于执行协程的线程。线程可以启动、执行一些工作（执行一些代码），然后在没有更多工作要完成时终止。

用户启动应用时，Android 系统会为应用创建一个新进程和一个执行线程（称为主线程）。主线程负责为应用处理许多重要的操作，包括 Android 系统事件、在屏幕上绘制界面、处理用户输入事件等。因此，应用编写的大多数代码可能都在主线程上运行。

常规函数会阻塞发起调用的线程，直到其工作完成。这意味着，它不会让出发起调用的线程，直到工作完成为止，因此在此期间无法执行任何其他工作。相反，非阻塞代码会让出发起调用的线程，直到满足特定条件为止，因此在此期间您可以执行其他工作。

所以推荐使用异步函数执行非阻塞工作，因为它会在其工作完成前返回。

<br><br>

为了让主线程保持未阻塞状态（以便主线程能够在触发新事件时立即执行工作），避免“卡顿”现象，需要将任何长时间运行的工作项移出主线程，在其他线程中进行处理。

除了应用开始时的主线程，创建多个线程来执行其他工作，这些额外的线程被称为工作器线程。

**kotlin内置的一些调度程序**

- Dispatchers.Main:使用此调度程序可在 Android 主线程上运行协程。此调度程序主要用于处理界面更新和互动以及执行快速工作。
- Dispatchers.IO:此调度程序经过了专门优化，适合在主线程之外执行磁盘或网络 I/O。例如，读取或写入文件以及执行任何网络操作。
- Dispatchers.Default:在调用 launch() 和 async() 时，如果其上下文中未指定调度程序，就会使用此默认调度程序。您可以使用此调度程序在主线程之外执行计算密集型工作。例如，处理位图图片文件。
  
  ###### 补充：还有 Executor.asCoroutineDispatcher() 和 Handler.asCoroutineDispatcher() 扩展

<br><br>

1. 可以通过修改用于协程的上下文来切换调度程序。
2. 希望将某些操作移出主线程，就可以使用 withContext 切换用于相应工作的调度程序。从可用调度程序（Main、Default 和 IO）中进行相应选择，具体取决于操作的类型。然后，就可以将工作分配到指定用于相应用途的线程（或称为线程池的线程组）。协程可以自行挂起，而调度程序也会影响协程的恢复方式。

#### 摘要

借助协程，您无需学习新的编程方式，即可编写以并发方式长时间运行的代码。协程采用依序执行的设计。
协程遵循结构化并发的原则，不仅有助于确保工作不会不知所踪，还能将工作与限定了工作存留时长的作用域相关联。除非您明确要求并发执行（例如，使用 launch() 或 async()），否则代码在默认情况下依序执行并与底层事件循环协同工作。此原则假定，如果您调用一个函数，那么无论该函数在实现细节中使用了多少协程，都应在彻底完成其工作（除非因异常而失败）后再返回。
suspend 修饰符用于标记函数，表示可以挂起并于稍后恢复该函数的执行。
suspend 函数只能从其他挂起函数或协程中调用。
您可以使用 CoroutineScope 的 launch() 或 async() 扩展函数启动新协程。
Job 可管理协程的生命周期并维护父级与子级关系，在确保结构化并发方面发挥着重要作用。
CoroutineScope 通过其 Job 来控制协程的生命周期，并以递归方式对其子级和子级的子级执行取消和其他规则。
CoroutineContext 定义协程的行为，并可包含对作业和协程调度程序的引用。
协程使用 CoroutineDispatcher 来确定用于其执行的线程。

#### android studio中的协程简介

如果需从可组合项内安全地调用挂起函数，则需要使用 LaunchedEffect() 可组合项。只要还在组合中，LaunchedEffect() 可组合项就会运行提供的挂起函数。您可以使用 LaunchedEffect() 可组合函数实现下述所有目标：

- 借助 LaunchedEffect() 可组合项，您可以安全地从可组合项调用挂起函数。
- 当 LaunchedEffect() 函数进入组合时，它会启动一个协程，并将代码块作为参数传递。只要还在组合中，它就会运行提供的挂起函数。当用户点按 RaceTracker 应用中的 Start 按钮时，LaunchedEffect() 会进入组合并启动一个协程来更新进度。
- 当 LaunchedEffect() 退出组合时，协程会被取消。在应用中，如果用户点按 Reset/Pause 按钮，系统会从组合中移除 LaunchedEffect()，并取消底层协程。

##### 编写单元测试测试协程

可以直接在 runtTest 构建器中调用 对应的函数，但默认的测试实现会忽略对 delay() 的调用。因此，需要等到 run() 完成执行后，才能分析进度。

所以可以使用advancedTimeBy()辅助函数将时间提前。
但使用该方法不会运行原定在给定持续时间运行的任务，所以需要调用runCurrent()函数，该函数会在当前时间执行所有待处理的任务。

然后进行和普通单元测试一样的流程即可。

#### 摘要

- 借助协程，您无需学习新的编程方式，即可编写以并发方式长时间运行的代码。协程的执行按照设计顺序进行。
- suspend 关键字用于标记函数或函数类型，以指示其可以执行、暂停和恢复一组代码指令。
- suspend 函数只能通过其他挂起函数进行调用。
- 您可以使用 launch 或 async 构建器函数启动新协程。
- 协程上下文、协程构建器、Job、协程作用域和调度程序是实现协程的主要组件。
- 协程使用调度程序来确定用于其执行的线程。
- Job 可管理协程的生命周期并维护父子关系，在确保结构化并发方面发挥着重要作用。
- CoroutineContext 使用 Job 和协程调度程序来定义协程的行为。
- CoroutineScope 通过其 Job 来控制协程的生命周期，并以递归方式对其子级和子级的子级执行取消和其他规则。
- 启动、完成、取消和失败是协程执行中的四个常见操作。
- 协程遵循结构化并发的原则。

<br><br>

#### 从互联网获取数据

##### 网络服务和Retrofit

如今，大多数 Web 服务器都使用一种名为表征状态转移 (REST, REpresentational State Transfer) 的常用无状态网络架构来运行 Web 服务。提供此架构的 Web 服务称为 RESTful 服务。

通过统一资源标识符 (URI) 以标准化方式向 RESTful Web 服务发出请求。URI 可按名称识别服务器中的资源，而不会暗示其位置或访问方式。

网址（统一资源定位符）是 URI 的子集，用于指定资源的位置以及检索资源的机制。

网址指的是可通过超文本传输协议 (http:) 从网络获取的标识资源，如 /realestate 或 /photos。

**Web服务请求**
每个 Web 服务请求均包含 URI，并使用网络浏览器（例如 Chrome）所使用的 HTTP 协议传输至服务器。HTTP 请求包含一项用于告知服务器该执行什么操作的操作。

常见的HTTP操作包括：
GET，用于检索服务器数据。
POST，用于在服务器上创建新数据。
PUT，用于更新服务器上现有的数据。
DELETE，用于从服务器中删除数据。

- Web 服务的响应会采用一种常用的数据格式，例如 XML（可扩展标记语言）或 JSON（JavaScript 对象表示法）。JSON 格式以键值对形式表示结构化数据。

**Retrofit 库**
Retrofit 库与 REST 后端进行通信。它会生成代码，但需要根据我们传递给它的参数为 Web 服务提供 URI。

相关的依赖项如下：

```
// Retrofit 
implementation("com.squareup.retrofit2:retrofit:2.9.0")
// Retrofit with Scalar Converter
implementation("com.squareup.retrofit2:converter-scalars:2.9.0")
```

- 这两个库协同工作。第一个依赖项用于 Retrofit 2 库本身，而第二个依赖项则用于 Retrofit 标量转换器。Retrofit2 是 Retrofit 库的更新版本。此标量转换器允许 Retrofit 将 JSON 结果作为 String 返回。JSON 是一种在客户端和服务器之间存储和传输数据的格式。

<br><br>

##### 连接互联网

Retrofit 会根据 Web 服务的内容为应用创建网络 API。它从 Web 服务提取数据，并通过独立的转换器库来路由数据。该库知道如何解码数据，并以 String 等对象形式返回这些数据。Retrofit 内置对 XML 和 JSON 等常用数据格式的支持。Retrofit 最终会创建一个代码来为您调用和使用此服务，包括关键详细信息（例如在后台线程上运行请求）。

Retrofit 包含一个 ScalarsConverter，它支持字符串和其他基元类型。

lazy 延迟初始化：是指特意延迟创建对象，直至需要该对象为止，避免不必要的计算和使用其他的计算资源。

**ViewModelScope**
viewModelScope 是为应用中的每个 ViewModel 定义的内置协程作用域。在此作用域内启动的协程会在 ViewModel 被清除时自动取消。

- 可以使用 viewModelScope 启动协程，并在后台发出 Web 服务请求。由于 viewModelScope 属于 ViewModel，因此，即使应用发生配置更改，请求也会继续发出。

<br><br>

##### 添加互联网权限和异常处理

**Android权限**

- Android 上的权限旨在保护 Android 用户的隐私。Android 应用必须声明或请求访问敏感用户数据（如联系人、通话记录和某些系统功能，如相机或互联网）的权限。

使用对应的权限需要在mainfest文件中添加声明其所需的权限

异常是指在不通知用户的情况下，可能在运行时（并非编译时）出现并最终导致应用突然终止的错误。

**网络请求的基础地址不要写错，对应的请求资源端点也是，否则会出现404等错误**

#### 内容补充：网络请求地址拼接规范：基础地址要以 / 结尾，否则会报错，接口注解的路径不以 / 开头，否则会被识别为绝对地址，会完全替换掉 baseUrl 中的整个路径部分。()

![CpImages/image-54.png](../CpImages/image-54.png)

##### 使用kotlinx.serialization解析JSON响应

**JSON**
请求的数据通常采用 XML 或 JSON 等常见数据格式之一。每次调用都会返回结构化数据，并且您的应用需要知道该结构是什么，才能从响应中读取数据。

JSON 响应的结构具有以下特征：

- JSON 响应是一个数组（以英文方括号表示）。该数组包含 JSON 对象。
- JSON 对象括在英文大括号中。
- 每个 JSON 对象都包含一组以英文逗号分隔的键值对。
- 键值对中的键和值以英文冒号分隔。
- 名称会用英文引号引起来。
- 值可以是数字、字符串、布尔值、数组、对象（JSON 对象）或 null。

序列化是将应用所用的数据转换成可通过网络传输的格式的过程。与“序列化”相反，“反序列化”是从外部来源（如服务器）读取数据并将其转换为运行时对象的过程。这两者是大多数通过网络交换数据的应用的必备组件。

kotlinx.serialization 提供了一系列库，用于将 JSON 字符串转换为 Kotlin 对象。Kotlin 序列化转换器是一个社区开发的第三方库，可与 Retrofit 配合使用。

<br><br>

**@SerialName 注解**

- 有时，JSON 响应中的键名可能会使 Kotlin 属性引起混淆，或者可能与建议的编码样式不匹配。例如，在 JSON 文件中，img_src 键使用下划线，而按照惯例，Kotlin 属性则使用大写和小写字母（“驼峰命名法”）。

如需在数据类中使用与 JSON 响应中的键名不同的变量名称，请使用 @SerialName 注解。
使用该注解可将变量映射到对应的JSON属性
示例如下：

```
@SerialName(value = "img_src") 
val imgSrc: String
```

#### 摘要

REST Web 服务

- Web 服务是通过互联网提供的基于软件的功能，可让您的应用发出请求并获取返回的数据。
- 常见 Web 服务使用的是 REST 架构。提供 REST 架构的 Web 服务称为 RESTful 服务。RESTfulRESTful Web 服务是使用标准网络组件和协议构建的。
- 您可通过 URI 以标准化方式向 REST Web 服务发出请求。
- 若要使用 Web 服务，应用必须建立网络连接，然后与该服务进行通信。然后，应用必须接收响应数据，并将该数据解析成应用可以使用的格式。
- Retrofit 库是一个客户端库，可让应用向 REST Web 服务发出请求。
- 使用转换器指示 Retrofit 如何处理它发送至 Web 服务的数据，以及它从 Web 服务获取的返回数据。例如，ScalarsConverter 会将 Web 服务数据视为 String 或其他基元。
  如需让应用能够连接到互联网，请在 Android 清单中添加 "android.permission.INTERNET" 权限。
- 延迟初始化会将对象创建操作委派为在首次使用时执行。它会创建引用，但不会创建对象。在首次访问对象后，此后每次访问都会创建并使用引用。

JSON 解析

- Web 服务的响应通常会采用 JSON 格式（一种表示结构化数据的通用格式）。
- JSON 对象是键值对的集合。
- JSON 对象集合是一个 JSON 数组。作为 Web 服务的响应，您会得到一个 JSON 数组。
  键值对中的键会用英文引号引起来。值可以是数字或字符串。
- 在 Kotlin 中，数据序列化工具位于单独的组件 kotlinx.serialization 中。kotlinx.serializationkotlinx.serialization 提供了一系列库，用于将 JSON 字符串转换为 Kotlin 对象。kotlinx.serialization
- Kotlin 序列化转换器库是一个由社区开发的库，适用于 Retrofit：retrofit2-kotlinx-serialization-converter。
- kotlinx.serialization 可将 JSON 响应中的键与具有相同名称的数据对象中的属性进行匹配。kotlinx.serialization
- 如需为键使用不同的属性名称，请使用 @SerialName 注解和 JSON 键 value 为该属性添加注解。

### 从互联网加载和显示图片

#### 添加仓库和手动依赖项注入

如果数据源编码比较复杂或添加了额外的数据源，则数据源职责会被封装在单独的数据源类中，而仓库将负责管理所有数据源。

##### 什么是仓库

通常，仓库类的作用包括：

- 向应用的其余部分公开数据。
- 集中管理数据更改。
- 解决多个数据源之间的冲突。
- 对应用其余部分的数据源进行抽象化处理。
- 存放业务逻辑。

##### 创建数据层

仓库类以其所负责的数据命名。仓库命名惯例是数据类型 + 仓库。

<br><br>

##### 依赖项注入

某个类需要另一个类，则所需的类被称为依赖项。

类获取这些所需对象的方法有两种：

1. 让类实例化所需的对象本身
2. 将所需对象作为实参传入

第一种方法会导致代码不够灵活且更加难以测试，因为类与所需对象是紧密耦合的。
调用类需要调用对象的构造函数，其中包含实现细节。如果构造函数发生更改，调用代码也需要做出更改。

为了提升代码的灵活性和适应性，类不得对其所依赖的对象进行实例化。它所依赖的对象必须在类外部进行实例化，然后再传入。

传入所需对象的过程称为依赖项注入(DI)，也被称为控制反转。
依赖项注入是指在运行时提供依赖项，而不是将其硬编码到调用类中。

实现依赖项注入的好处：

- 有助于提高代码的可重用性。代码不依赖于特定对象，从而提高灵活性。
- 使重构更轻松。代码是松散耦合的，因此重构一段代码不会影响另一段代码。
- 有助于进行测试。可以在测试期间传入测试对象。

容器是一个包含应用所需的依赖项的对象。这些依赖项在整个应用中使用，因此它们必须位于所有 activity 都可以使用的通用位置。您可以创建 Application 类的子类并存储对容器的引用。

<br><br>

##### 编写测试调度程序

默认协程调度程序（称为Main调度程序），会封装Android界面线程，而Android界面线程在单元测试中不可用。因为单元测试是在工作站上（而非 Android 设备或模拟器）执行的。所以在编写单元测试时，测试的类等对象使用了默认协程调度需要将其替换为支持单元测试的调度程序。

- Kotlin 协程库为此提供了一个名为 TestDispatcher 的协程调度程序。在任何创建新协程的单元测试中，都需要使用 TestDispatcher（而非 Main 调度程序）

<br><br>

##### 如需在任何情况下将 Main 调度程序替换为 TestDispatcher，请使用 Dispatchers.setMain() 函数。您可以使用 Dispatchers.resetMain() 函数将线程调度程序重置为 Main 调度程序。为避免在每项测试中重复使用替换 Main 调度程序的代码，您可以将其提取到 JUnit 测试规则中。TestRule 提供了一种控制运行测试的环境的方法。TestRule 可能会添加其他检查，对测试执行必要的设置或清理，或者观察测试作业以向其他位置报告。可以在测试类之间轻松共享这些测试规则。

![CpImages/image-52.png](../CpImages/image-52.png)

#### 从互联网加载和显示图片

使用Coil库来下载，缓冲，解码以及缓存图片

##### 添加AsyncImage可组合项

它是一个用于异步执行图片请求并呈现结果的可组合项

```
AsyncImage(
    model = "https://android.com/sample_image.jpg",
    contentDescription = null
)
```

- AsyncImage 支持与标准 Image 可组合项相同的实参。此外，它还支持设置 placeholder/error/fallback 绘制程序和 onLoading/onSuccess/onError 回调。

AsyncImage的placeholder与error属性 同Image的painter属性一样，可以使用同样的方法访问资源以用来显示加载中的图片和加载错误图片。

<br><br>

##### 延迟网格

LazyVerticalGrid 和 LazyHorizontalGrid 可组合项支持在网格中显示列表项。延迟垂直网格会在可垂直滚动容器中跨多个列显示其列表项，而延迟水平网格则会在水平轴上实现相同的行为。
![CpImages/image-53.png](../CpImages/image-53.png)

**项键**
当用户滚动网格（LazyColumn 中的 LazyRow）时，列表项的位置会发生变化。不过，由于屏幕方向发生变化或者添加或移除了项，用户可能会丢失该行中的滚动位置。项键可以帮助人根据键来保持滚动位置。

通过提供键，您可以帮助 Compose 正确处理重新排序。例如，如果您的项包含记忆状态，设置键将允许 Compose 在项的位置发生变化时将此状态随该项一起移动。

<br><br>

#### 练习：构建两栖动物应用

Jetpack Compose 现代网络请求与数据渲染应用通用构建指南

本指南梳理了基于 Jetpack Compose + Retrofit + Coil + MVVM + 手动依赖注入
构建现代网络通信应用的通用思路、架构分层、规范编写流程及范式代码，用于指导此类应用从零开始的规范化搭建。

一、 整体架构思路与数据流向

应用遵循 单向数据流（UDF） 与 分层解耦架构。整个应用划分为三大核心层级：

 ┌────────────────────────────────────────────────────────────────────────┐
 │ 1. UI 视图层 (Compose UI)                                             │
 │    • 纯粹的视图渲染（Card, LazyColumn, Scaffold）                       │
 │    • 根据 UI State 切换展示：LoadingScreen / SuccessList / ErrorScreen  │
 └──────────────────────────────────▲─────────────────────────────────────┘
                                    │ 订阅 UI State (StateFlow / MutableState)
                                    │ 抛出 用户事件 (事件回调)
 ┌──────────────────────────────────┴─────────────────────────────────────┐
 │ 2. 表现层 (ViewModel Layer)                                           │
 │    • 持有并管理 UI State（通过 Sealed Interface 定义 Loading/Success/Error）│
 │    • 在 viewModelScope 协程内发起异步网络调用                           │
 │    • 使用 try-catch 拦截 IOException 与 HttpException 异常               │
 └──────────────────────────────────▲─────────────────────────────────────┘
                                    │ 调用 仓库接口
                                    │ 返回 数据实体列表 List<Model>
 ┌──────────────────────────────────┴─────────────────────────────────────┐
 │ 3. 数据层 (Data Layer: Repository + Network)                           │
 │    • Repository：统一数据对外接口，隔离底层实现                         │
 │    • Retrofit ApiService：将 HTTP 接口映射为 Kotlin 挂起函数            │
 │    • kotlinx.serialization：将 JSON 文本反序列化为 Kotlin Data Class      │
 └────────────────────────────────────────────────────────────────────────┘

二、 核心技术栈选型

| 功能模块        | 选用技术 / 库                             | 说明                                  |
|:----------- |:------------------------------------ |:----------------------------------- |
| **UI 框架**   | Jetpack Compose (Material 3)         | 声明式 UI 框架，使用 `LazyColumn` 实现高效列表渲染  |
| **网络通信**    | Retrofit 2                           | 官方推荐 HTTP 客户端，基于接口与注解声明请求           |
| **JSON 解析** | `kotlinx.serialization`              | 官方轻量级 Kotlin 原生 JSON 序列化/反序列化库      |
| **图片加载**    | Coil Compose (`AsyncImage`)          | 基于 Kotlin 协程的高效图片异步加载与缓存库           |
| **异步并发**    | Kotlin Coroutines (`viewModelScope`) | 保证网络调用在后台线程执行，避免阻塞主线程               |
| **依赖管理**    | AppContainer (Manual DI)             | 应用级容器，管理单例 Retrofit 与 Repository 实例 |

三、 标准标准化编写流程（8 步构建法）

步骤 1：清单文件配置网络权限与 Application 类 (AndroidManifest.xml)

声明网络权限，并将 <application> 的 android:name 指向自定义的全局 Application。

```
<manifest xmlns:android="http://schemas.android.com/apk/res/android">

    <!-- 1. 声明网络权限 -->
    <uses-permission android:name="android.permission.INTERNET" />

    <application
        android:name=".MyApplication"
        android:allowBackup="true"
        android:icon="@mipmap/ic_launcher"
        android:label="@string/app_name"
        android:theme="@style/Theme.MyApplication">

        <activity
            android:name=".MainActivity"
            android:exported="true">
            <intent-filter>
                <action android:name="android.intent.action.MAIN" />
                <category android:name="android.intent.category.LAUNCHER" />
            </intent-filter>
        </activity>
    </application>

</manifest>
```

步骤 2：数据模型层 (model/DataItem.kt)

分析远端返回的 JSON 字段，使用 @Serializable 标记数据类。若 JSON 字段名包含下划线，使用 @SerialName 映射为 Kotlin
驼峰命名。

```
package com.example.myapp.model

import kotlinx.serialization.SerialName
import kotlinx.serialization.Serializable

@Serializable
data class DataItem(
    val id: String,
    val title: String,
    val description: String,
    @SerialName("img_src") val imageUrl: String // 映射下划线字段
)
```

步骤 3：网络通信层 (network/ApiService.kt)

声明 Retrofit 接口，使用 @GET 注解绑定请求路径，并将方法声明为 suspend 挂起函数。

```
package com.example.myapp.network

import com.example.myapp.model.DataItem
import retrofit2.http.GET

interface ApiService {
    @GET("items") // 拼接在 BASE_URL 后面的 Endpoint 路径
    suspend fun getItems(): List<DataItem>
}
```

步骤 4：数据仓库层 (data/AppRepository.kt)

定义仓库接口以遵循“依赖倒置原则”，再编写具体的网络实现类。

```
package com.example.myapp.data

import com.example.myapp.model.DataItem
import com.example.myapp.network.ApiService

// 1. 仓库接口
interface AppRepository {
    suspend fun getDataItems(): List<DataItem>
}

// 2. 网络实现类（构造函数注入 ApiService）
class NetworkAppRepository(
    private val apiService: ApiService
) : AppRepository {
    override suspend fun getDataItems(): List<DataItem> = apiService.getItems()
}
```

步骤 5：依赖注入容器 (data/AppContainer.kt 与 MyApplication.kt)

集中初始化 Retrofit，并将组装好的 Repository 挂载到全局 Application 容器中。

```
// File: data/AppContainer.kt
package com.example.myapp.data

import com.example.myapp.network.ApiService
import com.jakewharton.retrofit2.converter.kotlinx.serialization.asConverterFactory
import kotlinx.serialization.json.Json
import okhttp3.MediaType.Companion.toMediaType
import retrofit2.Retrofit

interface AppContainer {
    val appRepository: AppRepository
}

class DefaultAppContainer : AppContainer {
    private val baseUrl = "https://your-api-server.com/" // 必须以斜杠 / 结尾

    private val retrofit: Retrofit = Retrofit.Builder()
        .addConverterFactory(Json.asConverterFactory("application/json".toMediaType()))
        .baseUrl(baseUrl)
        .build()

    private val retrofitService: ApiService by lazy {
        retrofit.create(ApiService::class.java)
    }

    override val appRepository: AppRepository by lazy {
        NetworkAppRepository(retrofitService)
    }
}

// File: MyApplication.kt
package com.example.myapp

import android.app.Application
import com.example.myapp.data.AppContainer
import com.example.myapp.data.DefaultAppContainer

class MyApplication : Application() {
    lateinit var container: AppContainer

    override fun onCreate() {
        super.onCreate()
        container = DefaultAppContainer()
    }
}
```

步骤 6：表现层 ViewModel 与 UI 状态 (ui/screens/MainViewModel.kt)

使用密封接口（Sealed Interface）精确建模 UI 三态（Loading/Success/Error），在 try-catch
中捕获网络与解析异常。

```
package com.example.myapp.ui.screens

import androidx.compose.runtime.getValue
import androidx.compose.runtime.mutableStateOf
import androidx.compose.runtime.setValue
import androidx.lifecycle.ViewModel
import androidx.lifecycle.ViewModelProvider
import androidx.lifecycle.ViewModelProvider.AndroidViewModelFactory.APPLICATION_KEY
import androidx.lifecycle.viewModelScope
import androidx.lifecycle.viewmodel.initializer
import androidx.lifecycle.viewmodel.viewModelFactory
import com.example.myapp.MyApplication
import com.example.myapp.data.AppRepository
import com.example.myapp.model.DataItem
import kotlinx.coroutines.launch
import retrofit2.HttpException
import java.io.IOException

sealed interface MainUiState {
    data class Success(val items: List<DataItem>) : MainUiState
    object Error : MainUiState
    object Loading : MainUiState
}

class MainViewModel(
    private val appRepository: AppRepository
) : ViewModel() {

    var uiState: MainUiState by mutableStateOf(MainUiState.Loading)
        private set

    init {
        loadData()
    }

    fun loadData() {
        viewModelScope.launch {
            uiState = MainUiState.Loading
            uiState = try {
                MainUiState.Success(appRepository.getDataItems())
            } catch (e: IOException) {
                MainUiState.Error // 断网或超时异常
            } catch (e: HttpException) {
                MainUiState.Error // 404 / 500 等 HTTP 状态码异常
            }
        }
    }

    companion object {
        val Factory: ViewModelProvider.Factory = viewModelFactory {
            initializer {
                val application = (this[APPLICATION_KEY] as MyApplication)
                val repository = application.container.appRepository
                MainViewModel(appRepository = repository)
            }
        }
    }
}
```

步骤 7：界面层构建 (ui/screens/HomeScreen.kt)

根据 UI 状态进行分支渲染，实现卡片展示、Coil 图片加载以及错误重试逻辑。

```
package com.example.myapp.ui.screens

import androidx.compose.foundation.layout.*
import androidx.compose.foundation.lazy.LazyColumn
import androidx.compose.foundation.lazy.items
import androidx.compose.material3.*
import androidx.compose.runtime.Composable
import androidx.compose.ui.Alignment
import androidx.compose.ui.Modifier
import androidx.compose.ui.layout.ContentScale
import androidx.compose.ui.platform.LocalContext
import androidx.compose.ui.unit.dp
import coil.compose.AsyncImage
import coil.request.ImageRequest
import com.example.myapp.model.DataItem

@Composable
fun HomeScreen(
    uiState: MainUiState,
    onRetry: () -> Unit,
    modifier: Modifier = Modifier
) {
    when (uiState) {
        is MainUiState.Loading -> LoadingScreen(modifier = modifier.fillMaxSize())
        is MainUiState.Success -> DataList(items = uiState.items, modifier = modifier.fillMaxSize())
        is MainUiState.Error -> ErrorScreen(onRetry = onRetry, modifier = modifier.fillMaxSize())
    }
}

@Composable
fun DataItemCard(item: DataItem, modifier: Modifier = Modifier) {
    Card(
        modifier = modifier,
        elevation = CardDefaults.cardElevation(defaultElevation = 4.dp)
    ) {
        Column {
            Text(
                text = item.title,
                style = MaterialTheme.typography.titleLarge,
                modifier = Modifier.padding(16.dp)
            )
            AsyncImage(
                model = ImageRequest.Builder(LocalContext.current)
                    .data(item.imageUrl)
                    .crossfade(true)
                    .build(),
                contentDescription = item.title,
                contentScale = ContentScale.Crop,
                modifier = Modifier.fillMaxWidth().height(200.dp)
            )
            Text(
                text = item.description,
                style = MaterialTheme.typography.bodyMedium,
                modifier = Modifier.padding(16.dp)
            )
        }
    }
}

@Composable
fun DataList(items: List<DataItem>, modifier: Modifier = Modifier) {
    LazyColumn(
        modifier = modifier,
        contentPadding = PaddingValues(16.dp),
        verticalArrangement = Arrangement.spacedBy(16.dp)
    ) {
        items(items = items, key = { it.id }) { item ->
            DataItemCard(item = item, modifier = Modifier.fillMaxWidth())
        }
    }
}

@Composable
fun LoadingScreen(modifier: Modifier = Modifier) {
    Box(contentAlignment = Alignment.Center, modifier = modifier) {
        CircularProgressIndicator()
    }
}

@Composable
fun ErrorScreen(onRetry: () -> Unit, modifier: Modifier = Modifier) {
    Column(
        verticalArrangement = Arrangement.Center,
        horizontalAlignment = Alignment.CenterHorizontally,
        modifier = modifier
    ) {
        Text("数据加载失败，请检查网络设置。")
        Spacer(modifier = Modifier.height(16.dp))
        Button(onClick = onRetry) {
            Text("重新加载")
        }
    }
}
```

步骤 8：主入口集成 (MainActivity.kt)

在 MainActivity 中绑定 Scaffold 并接入 ViewModel.Factory。

```
package com.example.myapp

import android.os.Bundle
import androidx.activity.ComponentActivity
import androidx.activity.compose.setContent
import androidx.activity.enableEdgeToEdge
import androidx.compose.foundation.layout.fillMaxSize
import androidx.compose.foundation.layout.padding
import androidx.compose.material3.*
import androidx.compose.ui.Modifier
import androidx.lifecycle.viewmodel.compose.viewModel
import com.example.myapp.ui.screens.HomeScreen
import com.example.myapp.ui.screens.MainViewModel

class MainActivity : ComponentActivity() {
    @OptIn(ExperimentalMaterial3Api::class)
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        enableEdgeToEdge()
        setContent {
            MaterialTheme {
                Scaffold(
                    topBar = { TopAppBar(title = { Text("数据展示中心") }) },
                    modifier = Modifier.fillMaxSize()
                ) { innerPadding ->
                    val viewModel: MainViewModel = viewModel(factory = MainViewModel.Factory)
                    HomeScreen(
                        uiState = viewModel.uiState,
                        onRetry = viewModel::loadData,
                        modifier = Modifier.padding(innerPadding)
                    )
                }
            }
        }
    }
}
```

四、 核心技术点与常见避坑指南

1. 异常处理：IOException 与 HttpException 的区分
   
   - IOException：捕获设备无网络、WiFi 断开、DNS 无法解析或连接超时。
   - HttpException：捕获服务器返回的 HTTP 错误状态码（如 404 Not Found、500 Internal Server
     Error）。
   - 避坑：如果不捕获 HttpException，遇到 404 错误时应用会在主线程直接闪退。

2. Retrofit 拼接规则
   
   - BASE_URL 必须以斜杠 / 结尾（如 "https://api.example.com/"）。
   - @GET("path") 注解中的路径不能以斜杠 / 开头（若写成 @GET("/path") 会导致根域名路径被覆盖错误）。

3. 全面屏内边距适配
   
   - 在使用 Scaffold 与 enableEdgeToEdge() 时，必须将 Scaffold 提供的 innerPadding 传给子组件的
     Modifier.padding(innerPadding)，防止列表卡片滑动到系统状态栏或导航栏下方被遮挡。

4. 依赖项与 API 编译版本稳定性 (Gradle)
   
   - 若遇到 AAR Metadata 错误（要求 API 37 编译），需将 libs.versions.toml 中的 coreKtx 强制锁定为与
     API 36 兼容的稳定版本（如 1.15.0）。

#### 第五章的知识补全与加深

1. **协程调度器（Coroutines Dispatchers）**
   在 Kotlin 协程中，Dispatchers.Main、Dispatchers.IO 和 Dispatchers.Default 分别适用于什么场景？在没有 Retrofit 自动处理线程切换的情况下，耗时的网络请求或数据库读写应该强制运行在哪个调度器上？

答：
Main 用于界面更新与互动；IO 优化用于磁盘/网络 I/O；Default 用于计算密集型工作。强制运行在 Dispatchers.IO 上。

Retrofit 内部通过底层的挂起机制自动帮我们切换到了 Dispatchers.IO。如果在没有 Retrofit 的情况下手写网络或数据库操作，必须使用 withContext(Dispatchers.IO) 显式切换。

<br><br>

2. **Retrofit 拼接规则与坑点**
   在 Retrofit 中，如果 baseUrl 声明为 "https://api.example.com/v1"（末尾无斜杠 /），而接口注解声明为 @GET("/users")（开头有斜杠 /），最终拼接出的完整请求地址是什么？为避免此类问题，Retrofit 对 baseUrl 和 @GET 路径的斜杠规范是什么？

答：
拼接地址为 https://api.example.com/users。规则是 baseUrl 必须以 / 结尾，@GET 路径开头不能有 /。
@GET("/users") 开头的 / 会强行抹去 baseUrl 中的 /v1 路径，导致拼接为根域名路径，这是引发 404 错误的高频原因。

<br><br>

3. **网络异常处理（IOException vs HttpException）**
   当用户手机处于“完全无网/断网”状态时发起网络请求，与当网络正常但服务器返回“404 Not Found”时，Retrofit 分别会抛出什么异常？为什么仅写 catch (e: IOException) 无法阻止 404 错误引发的 App 闪退？

答：
断网/超时：抛出的是 java.io.IOException（如 UnknownHostException）。
服务器 404/500：抛出的是 retrofit2.HttpException。
为什么仅写 IOException 会闪退？
因为在 Java/Kotlin 异常继承体系中，HttpException 继承自 RuntimeException（运行时异常），它不是 IOException 的子类。因此，catch (e: IOException) 无法拦截 HttpException，导致该异常漏网并直达主线程触发闪退。

<br><br>

4. **仓库模式的价值**
   在项目架构中，为什么不推荐让 ViewModel 直接调用 MarsApi.retrofitService.getPhotos()，而是必须在中间隔一层 MarsPhotosRepository 接口？这种设计对自动化单元测试（Unit Test）有什么决定性作用？ 

答：
直接调用会导致 ViewModel 与数据源锁死，不方便测试。对测试的决定性作用是可以传入假的数据仓库进行测试而不用连接真实网络。
直接调用不会导致重绘问题，主要问题在于违背了“单一职责”与“依赖倒置原则”。

<br><br>

5. **手动依赖注入与ViewModel工厂**
   在手动依赖注入中，AppContainer（配货箱）与 Application（全局应用类）各自扮演什么角色？为什么当 ViewModel 的构造函数中包含了参数（如 private val repository: MarsPhotosRepository）时，系统要求我们必须编写 ViewModelProvider.Factory？

答：
AppContainer 创建并组装工具，Application 负责暴露它。工厂是因为系统默认只懂构建无参 ViewModel，需要说明书指导系统如何构建带参 ViewModel。

<br><br>

6. **结构化并发**
   什么是协程的“结构化并发”？如果一个挂起函数内部启动了 3 个子协程，其中 1 个子协程抛出了未捕获的异常，另外 2 个子协程会发生什么？

答：
“用协程写代码”不等于结构化并发。结构化并发特指：协程必须在明确的作用域（CoroutineScope）内声明，建立树状的父子关系。
父协程捕获子协程的异常后，会自动链式取消所有的兄弟协程，等待它们清理完毕后再抛出异常，保证绝不泄漏后台任务。

<br><br>

7. **代码找错示例**
   以下是一段有缺陷的 ViewModel 网络请求代码，其中包含 3 处严重错误/隐患（会导致编译失败、主线程卡死或 App 闪退）。请指出这 3 处错误并说明原因：
   
   ```
   class MarsViewModel(private val repository: MarsPhotosRepository) : ViewModel() {
   
    // ❌ 错误 1：普通 String 变量无法触发 Compose 重组！
    // 应该写成：var uiState: String by mutableStateOf("") 或使用 StateFlow
    var uiState: String = ""
   
    fun loadData() {
        // ❌ 错误 2：没有使用 viewModelScope.launch 开启协程！
        // 如果接口没有 suspend，在主线程同步发请求会报 NetworkOnMainThreadException 崩溃！
        try {
            val list = repository.getMarsPhotos()
            uiState = "成功获取 ${list.size} 条数据"
        } catch (e: IOException) {
            // ❌ 错误 3：只捕获了 IOException！
            // 一旦服务器返回 404/500（HttpException），异常逃逸导致闪退！
            uiState = "网络错误"
        }
    }
   }
   ```

<br><br>

8. **依赖注入容器编写示例：**

基础地址保持不变

```
interface AppContainer{
···
val usersReposity: UserReposity
}
```

DefaultAppContainer如下：

```
class DefaultAppContainer: AppContainer{
···
//基础地址保持一致，拼接的后续地址改变
private val retrofitUserService: UsersApiService by lazy{
retrofit.create(UserApiService::class.java)
}
override val usersReposity: UserReposity by lazy{
NetworkUsersReposity(retrofitUserService)
}
···
}
```

<br><br>

9. **状态机与 Compose UI 分支绘制**
   请编写一个 Kotlin sealed interface MainUiState，定义 Loading（加载中）、Success（成功，携带 List String 数据）和 Error（失败，携带 message: String 错误信息）三种状态。
   然后写一个 Compose 函数 MainScreen(uiState: MainUiState)，展示如何使用 when 表达式对这三种状态进行安全的分支渲染。

答：

```
import androidx.compose.foundation.lazy.LazyColumn
import androidx.compose.foundation.lazy.items
import androidx.compose.material3.CircularProgressIndicator
import androidx.compose.material3.Text
import androidx.compose.runtime.Composable

// 1. 使用 sealed interface 建模 UI 的封闭三态
sealed interface MainUiState {
    object Loading : MainUiState
    data class Success(val list: List<String>) : MainUiState
    data class Error(val message: String) : MainUiState
}

// 2. 在 Compose 中使用 when 表达式进行类型安全的分支渲染
@Composable
fun MainScreen(uiState: MainUiState) {
    when (uiState) {
        // 状态 1：加载中 ──► 显示转圈组件
        is MainUiState.Loading -> CircularProgressIndicator()

        // 状态 2：成功 ──► 渲染列表
        is MainUiState.Success -> LazyColumn {
            items(uiState.list) { item ->
                Text(text = item)
            }
        }

        // 状态 3：失败 ──► 显示错误信息
        is MainUiState.Error -> Text(text = "加载失败: ${uiState.message}")
    }
}
```
