# 第四部分：导航与应用架构
### 架构组件
#### Activity 生命周期的阶段
activity 生命周期由 activity 可能会经历的不同状态组成：从 activity 首次初始化一直到销毁，在销毁时，操作系统 (OS) 将收回其内存。

activity 在其整个生命周期内可以在不同状态之间来回切换，而不是仅向一个方向移动。
![CpImages/image-42.png](../CpImages/image-42.png)

- onRestart() 方法（官方生命周期图中的星号标注）表示：每次状态在 Created 和 Started 之间转换时，系统都不会调用此方法。仅当调用 onStop() 并且随后重启 activity 时，系统才会调用此方法。

替换 onCreate() 方法时，您必须调用父类实现来完成 activity 的创建，因此您必须立即调用 super.onCreate()。这也适用于其他生命周期回调方法。

---
```kotlin
Log.d(TAG, "onCreate Called")

```
**Log指令有三个重点**
1. 日志消息的优先级，即消息的重要性。
Log.v() 会记录详细消息。Log.d() 方法会写入调试消息。Log 类中的其他方法包括 Log.i()（表示信息性消息）、Log.w()（表示警告）和 Log.e()（表示错误消息）。
2. 日志 tag（第一个参数），该标签是一个字符串，方便在 Logcat 中找到对应的日志消息。且该标签通常是类的名称
3. 实际的日志消息称为 msg（第二个参数），是一个简短的字符串
---


onCreate() 和 onDestroy() 在单个 activity 实例的生命周期内只会调用一次：onCreate() 用于首次初始化应用，onDestroy() 用于作废、关闭或销毁 activity 可能一直在使用的对象，使其不会继续使用资源（如内存）。

#### 探索配置变更
当设备的状态发生了根本性改变，以至于系统解决改变的最简单方式就是完全关闭并重建 activity 时，就会发生配置变更。
配置变更会导致系统调用 onDestroy()

不对数据进行观察和保护时，设备旋转屏幕会导致数据丢失重置等情况

#### 可组合项的生命周期
应用的界面最初是通过在名称为 Composition 的进程中运行可组合函数而构建的。

当应用的状态发生更改时，系统会安排重组。重组是指 Compose 重新执行状态可能已发生变化的可组合函数，并创建更新后的界面。系统会更新 Composition 以反映这些更改。

创建或更新 Composition 的唯一方法是通过其初始组合和后续重组。

可组合函数有自己的生命周期，并且其生命周期独立于 activity 生命周期。其生命周期由多个事件组成：进入 Composition，重组 0 次或多次，然后退出 Composition。

#### 在配置变量期间使用 rememberSaveable 保存值
为了让 Compose 在配置更改期间保留状态，您必须使用 rememberSaveable。
```kotlin
var revenue by remember { mutableStateOf(0) }
...
var currentDessertImageId by remember {
    mutableStateOf(desserts[currentDessertIndex].imageId)
}

```

```kotlin
var revenue by rememberSaveable { mutableStateOf(0) }
...
var currentDessertImageId by rememberSaveable {
    mutableStateOf(desserts[currentDessertIndex].imageId)
}

```
#### 本节小结
1. activity 生命周期
activity 生命周期是 activity 会转换的一组状态。activity 生命周期从 Android OS 首次创建 activity 时开始，在 Android OS 销毁 activity 时结束。
当用户在 activity 之间以及应用内外导航时，每个 activity 会在 activity 生命周期中的状态之间切换。
activity 生命周期中的每种状态都有一个对应的回调方法，您可以在 Activity 类中替换此类方法。核心的生命周期方法集合包括：onCreate()、onRestart()、onStart()、onResume()、onPause()、onStop()、onDestroy()。
如需添加要在 activity 转换为某种生命周期状态时发生的行为，请替换相应状态的回调方法。
如需在 Android Studio 中为类添加框架替换方法，请依次选择 Code > Override Methods，或按 Control+O。
2. 使用日志进行记录
借助 Android 日志记录 API（具体而言是 Log 类），您可以写入要在 Android Studio 内的 Logcat 中显示的简短消息。
使用 Log.d() 可写入调试消息。此方法采用两个参数：日志标签（通常是类的名称）和日志消息（一个简短的字符串）。
使用 Android Studio 中的 Logcat 窗口可查看系统日志，包括您写入的消息。
3. 配置变更
当设备的状态发生了根本性改变，以至于系统解决改变的最简单方式就是销毁并重建 activity 时，就会发生配置变更。
最常见的配置变更示例是用户将设备从竖屏模式旋转为横屏模式，或者从横屏模式旋转为竖屏模式。当设备语言发生变化或用户插入硬件键盘时，也可能会发生配置更改。
当发生配置变更时，Android 会调用所有 activity 生命周期的关闭回调。然后，Android 会从头开始重启相应 activity，同时运行所有生命周期启动回调。
当 Android 因配置变更而关闭某个应用时，它会使用 onCreate() 重启 activity。
如需保存需要在配置更改后继续存在的值，请使用 rememberSaveable 声明其变量。



#### Compose 中的 ViewModel 和状态

#### 文本字段
OutlinedTextField 可组合函数类似于在之前的 Codelab 中应用所使用的 TextField 可组合函数。
文本字段有两种类型：
已填充文本字段（TextField）
框状文本字段（OutlinedTextField）
框状文本字段的强调效果在视觉上要弱于已填充文本字段。当在表单等有许多文本字段放在一处的位置使用框状文本字段时，其相对较弱的强调效果有助于简化布局。

#### 应用架构
应用架构提供了在应用中的类之间分配责任时应遵循的准则。
常用的应用架构包括：分离关注点和通过模型驱动界面

分离关注点指：应将应用分为函数类，每个类都有各自的责任。
通过模型驱动界面指：应该通过模型驱动界面，最好是通过持久性模型。模型是负责处理应用数据的组件。它们独立于应用中的界面元素和应用组件，因此不受应用的生命周期以及相关的关注点的影响。

常用的应用架构：
每个应用至少有界面层（在屏幕上显示应用数据但独立于数据的层。）和数据层（用于存储、检索和提供应用数据的层。）两个层。可以在此之外添加一个网域层，用来简化和重复使用界面层和数据层次之间的交互。

#### 界面层
每当数据因用户互动（例如按了某个按钮）而发生变化时，界面都应随之更新，以反映这些变化。界面层由以下组件组成：
- 界面元素：用于在屏幕上呈现数据的组件。
- 状态容器：用于保存数据、向界面提供数据以及处理应用逻辑的组件。状态容器的一个示例为 ViewModel。

ViewModel：
- ViewModel 组件用于存储和公开界面所使用的状态。界面状态是经过 ViewModel 转换的应用数据
- ViewModel 可让您的应用遵循通过模型驱动界面的架构原则。

ViewModel 会存储应用相关的数据，这些数据不会在 Android 框架销毁并重新创建 activity 时销毁。与 activity 实例不同，ViewModel 对象不会被销毁。应用会在配置更改期间自动保留 ViewModel 对象，以便它们存储的数据在重组后立即可用。

如需在应用中实现 ViewModel，请扩展架构组件库中提供的 ViewModel 类，并将应用数据存储在该类中。

#### 添加 ViewModel
1. StateFlow
StateFlow 是一个数据容器式可观察数据流，可发出当前状态更新和新状态更新。其 value 属性反映了当前状态值。如需更新状态并将其发送到数据流，请为 MutableStateFlow 类的 value 属性分配一个新值。

适用于需要对外暴露可观察状态、且状态本身保持不可变的场景。


2. 后备属性
使用后备属性，可以从 getter 返回确切对象之外的某些其他内容。

![CpImages/image-46.png](../CpImages/image-46.png)

> 个人理解：_uiState 和 uiState 变量命名是随意的，不一定要是这个；前面加下划线来区分私有还是公有只是一种命名约定，可以用其他形式。

#### 构建 Compose 界面
在 Compose 中，更新界面的唯一方式是更改应用的状态。您可以控制的是界面状态。每当界面的状态发生变化时，Compose 都会重新创建界面树中已更改的部分。可组合函数可以接受状态并公开事件。

1. 单向数据流
单向数据流 (UDF) 是一种设计模式，在该模式下，状态向下流动，事件向上流动。
![CpImages/image-47.png](../CpImages/image-47.png)

使用单向数据流模式会产生如下影响：
    ViewModel 会存储并公开界面所使用的状态。
    界面状态是经过 ViewModel 转换的应用数据。
    界面会向 ViewModel 发送用户事件通知。
    ViewModel 会处理用户操作并更新状态。
    更新后的状态将反馈给界面以进行呈现。
    系统会对导致状态更改的所有事件重复此流程。

2. equals() 方法
是 String 类型自带的方法，语法为 equals(other: String, ignoreCase: Boolean = false)，调用方式示例如下：
```kotlin
userGuess.equals(currentWord, ignoreCase = true)

```
3. copy() 方法
copy() 方法注意事项：使用 copy() 函数复制对象，您可以更改对象的部分属性，同时保持其余属性不变。
示例：
val jack = User(name = "Jack", age = 1)
val olderJack = jack.copy(age = 2)

4. inc() 方法
该方法对应的是自增运算符 ++，用途是返回原值加 1 后的结果（但此时原变量的值不变）。inc 方法是 Kotlin 中数据类型内置的运算符函数，支持在自定义类中进行运算符重载。
示例使用语法：val b = a.inc()

5. stringResource() 相关用法
①定义与基本应用：通过 `<string>` 标签定义文本，使用 name 属性作为唯一标识。
②动态内容格式化（占位符）：字符串中包含需要动态替换的内容时，应当使用位置化占位符，而不是在代码中拼接字符串。

> TODO：stringResource() 的其余用法和对应示例待补充


#### 为ViewModel编写单元测试
在应用中使用对应的库需要配置对应的依赖项。在源代码中使用
对应的库，Android 会帮助将其添加至生成的 apk 文件。但不推荐将单元测试代码并嵌入到 APK 文件，测试代码所需的依赖项也是如此，因为这不会添加用户会使用的功能，还会影响对应的 APK 文件大小。

所以可以使用 testImplementation 配置，表明仅适用于本地测试代码，而非应用代码。

#### APK 简介

每个 Android 应用都会经过编译并打包到一个文件中，即所谓的应用软件包 (APK)，该文件包含应用的所有代码、资源、资产和清单文件。为方便起见，应用软件包文件通常称为 APK，其扩展名为 .apk。搭载 Android 的设备使用此文件安装应用。

#### Compose 物料清单 (BoM)
使用 Compose 物料清单 (BoM) 管理 Compose 库版本。借助 BoM，您只需指定 BoM 的版本，即可管理所有 Compose 库版本。

![CpImages/image-48.png](../CpImages/image-48.png)


#### 测试策略
在最基本的层面上，您可以将测试分类为三种场景：成功路径、错误路径和边界情况。

1. 成功路径：成功路径测试（也称为理想路径测试）侧重于测试正向流的功能。正向流是指不存在任何异常或错误情况的流。与错误路径和边界情况场景相比，创建成功路径场景的详尽列表是很容易的，因为它们关注的是应用的预期行为。
2. 错误路径测试侧重于测试负向流的功能，即检查应用如何响应错误情况或无效用户输入。确定所有可能的错误流是一项极具挑战性的任务，因为如果未实现预期行为，则会有许多可能的结果。
3. 边界情况侧重于测试应用中的边界条件。在 Unscramble 应用中，边界会检查应用加载时的界面状态，以及用户达到单词数量上限后的界面状态。

**创建测试时要具有以下四个属性**：
1. 有针对性：测试应侧重于某个单元，例如一段代码，通常是某个类或方法。测试应有针对性并侧重于验证单段代码的正确性，而不是同时验证多段代码。
2. 易于理解：当您阅读代码时，代码应当简单且易于理解。开发者应当能够立即一目了然地了解测试背后的意图。
3. 确定性：应保持一致的通过或失败结果。如果您运行测试多次且没有更改任何代码，测试应得到相同的结果。测试应避免不可靠性，也就是在未修改代码的情况下，不得在一个实例中测试失败，而在另一个实例中测试通过。
4. 独立性：测试不需要任何人为互动或设置，即可独立运行。

#### 代码覆盖率
右击测试文件（kt 文件）的 Run '测试文件名称' with Coverage，然后可以在右侧点开查看对应的组成应用的类、方法和代码的测试覆盖率。
同时可以点开对应的软件包来查看对应的文件中类，方法和代码的覆盖率。
且打开被测试的 kt 文件，在对应代码的左侧会使用淡绿色标记已覆盖，粉红色标记为未覆盖。
可用于查看哪些类和方法未被测试，而不要用于衡量相关代码的质量。


#### 疑问和解答：为什么已有 rememberSaveable 还要用 StateFlow 和 ViewModel

rememberSaveable 即可实现在配置变更期间实现数据的保存和状态、UI 的更新，那为什么还要使用 StateFlow 和 ViewModel 来保存数据？

解答：
1. 后者适用于复杂的业务数据，跨组件共享，需要与网络请求，数据库等逻辑层交互的数据，遵循单一数据流，否则将状态写在UI层中不方便维护和测试。
2. 前者只能保存简单的可序列化数据（Int，String，Boolean等），如果状态是包含几十个字段的复杂业务对象，包含几千条数据的列表，或者是一个网络请求返回的复杂对象图，强行写进UI层会导致性能开销剧增。后者可以安全持有任何类型的复杂数据。
3. 前者只是存储数据，没有处理业务逻辑的能力，后者的 ViewModel 拥有完整的生命周期，可以配合 StateFlow 处理复杂的异步数据流。
4. 前者容易被意外修改而后者保证了完善的封装，外部只能观察而无法篡改状态。


### Compose 中的 Navigation
#### 使用 Compose 实现多屏幕导航
#### 定义路线并创建 NavHostController
**导航组件的组成部分：**
Navigation 组件有三个主要部分：
1. NavController：负责在目标页面（即应用中的屏幕）之间导航。
2. NavGraph：用于映射要导航到的可组合项目标页面。
3. NavHost：此可组合项充当容器，用于显示 NavGraph 的当前目标页面。


**在应用中为目标页面定义路线**
在 Compose 应用中，导航的一个基本概念就是路线。路线是与目标页面对应的字符串。就像不同网址映射到网站上的不同页面一样，路线是可映射至目标页面并作为其唯一标识符的字符串。目标页面通常是与用户看到的内容相对应的单个可组合项或一组可组合项。

可以使用枚举类来定义应用的路线。Kotlin 中的枚举类具有一个名称属性，该属性会返回具有属性名称的字符串。


**为应用添加NavHost**
NavHost 是一个可组合项，用于根据给定路线来显示其他可组合项目标页面。
NavHost 的语法与任何其他可组合项的语法一样。
![CpImages/image-49.png](../CpImages/image-49.png)

navController：NavHostController 类的实例。您可以使用此对象在屏幕之间导航，例如，通过调用 navigate() 方法导航到另一个目标页面。您可以通过从可组合函数调用 rememberNavController() 来获取 NavHostController。

startDestination：此字符串路线用于定义应用首次显示 NavHost 时默认显示的目标页面。对于 Cupcake 应用，这应该是 Start 路线。

#### NavHostController 与 NavController 的关系

NavHostController 是 NavController 类的子类，可提供与 NavHost 可组合项搭配使用的额外功能。

**在NavHost中处理路线**
与其他可组合项一样，NavHost 接受函数类型作为其内容。
![CpImages/image-50.png](../CpImages/image-50.png)

在 NavHost 的内容函数中，调用 composable() 函数。composable() 函数有两个必需参数。
1. route：与路线名称对应的字符串。这可以是任何唯一的字符串。您将使用 CupcakeScreen 枚举的常量的名称属性。
2. content：您可以在此处调用要为特定路线显示的可组合项。

**composable() 函数是 NavGraphBuilder 的扩展函数。**
语法示例如下：
![CpImages/image-51.png](../CpImages/image-51.png)


#### Context 简介

Context 是一个抽象类，其实现由 Android 系统提供。它允许访问应用专用资源和类，以及向上调用应用级别的操作（例如启动 activity 等）。
使用代码示例：
```kotlin
import androidx.compose.foundation.layout.fillMaxHeight
import com.example.cupcake.data.DataSource.flavors

composable(route = CupcakeScreen.Flavor.name) {
    val context = LocalContext.current
    SelectOptionScreen(
        subtotal = uiState.price,
        options = DataSource.flavors.map { id -> context.resources.getString(id) },
        onSelectionChanged = { viewModel.setFlavor(it) },
        modifier = Modifier.fillMaxHeight()
    )
}

```
**这一部分的 "val context = LocalContext.current" 的作用是？**
核心作用是：获取当前 Android 系统的“上下文对象（Context）”，以便用它去读取存放在 strings.xml 里的文本资源。

#### context 在示例代码中的具体作用

这里发生了一次数据类型的强制转换，context 在其中扮演了“翻译官”的角色：
- 数据源的类型 (DataSource.flavors)：
里面存储的是 List<Int>（资源 ID 列表），例如：listOf(R.string.vanilla, R.string.chocolate, ...)。

- 目标组件要求的类型 (options)：
SelectOptionScreen 的 options 参数需要接收的是 List<String>（真实的文本字符串列表），例如：["香草", "巧克力", ...]。

- 转换逻辑：
必须使用 .map { ... } 遍历每一个资源 ID，并调用系统的 context.resources.getString(id)，拿着身份证号（Int）去资源库里兑换出真正的文字（String）。

#### 补充疑问：为什么不用 stringResource() 来转文字
答：
涉及到一个 Compose 的语法规则
1. stringResource() 是一个被 @Composable 标记的特殊函数。它只能在标准的 Compose 界面环境最外层使用。
2. 而 .map { id -> ... } 的花括号内部，属于 Kotlin 集合操作的普通代码块（非 Compose 环境）。
3. 在普通的 Kotlin 闭包内部，绝对不允许直接调用带 @Composable 注解的函数。如果写 stringResource(id)，编译器会直接报错。



#### 在多个路线之间导航
NavHostController（rememberNavController() 调用中的 navController 属性）负责在多个路线之间导航。但应用的不同屏幕需要访问该属性，如下方法可在不采用将 navController 作为参数传递给每个可组合项，

使用 NavHost 处理应用导航的一项优势就是，导航逻辑将各个界面相隔离。此方法可避免将 navController 作为参数传递时的一些主要缺点。
- 导航逻辑会保存在一个集中位置，这样可以避免意外允许各个屏幕在应用中随意导航，从而让您的代码更易于维护并预防 bug。
- 在需要处理不同外形规格（例如竖屏模式手机、可折叠手机或大屏平板电脑）的应用中，按钮可能会触发导航，也可能不会触发导航，具体取决于应用的布局。各个屏幕应保持独立，无需了解应用中其他屏幕的信息。

我们的方法是为每个可组合项传入一个函数类型，以便确定在用户点击该按钮时应当发生什么。这样，可组合项及其任何子可组合项就可以确定何时调用函数。不过，导航逻辑不会向应用中的各个屏幕公开。所有导航行为都在 NavHost 中处理。

---
**Pair 类型**
存储一对值，接受两个通用类型参数
Pair<参数类型1,参数类型2>
调用第一个参数时使用 first 属性，第二个使用 second 属性。

---
**导航到其他路线**
在 NavHostController 实例上调用 navigate() 方法即可导航到其他路线。
```kotlin
navController.navigate(route)

```
navigate() 方法仅接受一个参数：与 NavHost 中定义的路线相对应的 String。如果路线与 NavHost 中的 composable() 任一调用匹配，应用便会转到该屏幕。

通过调用 navigate()，屏幕不仅会发生变化，而且会实际放置在返回堆栈之上。此外，当您点按系统返回按钮时，即可返回到上一个界面。
应用会将每个界面堆叠在上一个界面上，而返回按钮可以移除这些界面。从底部 startDestination 到刚才显示的最顶部的屏幕的历史记录称为返回堆栈。

---

**跳转至起始屏幕**

使用 popBackStack 方法来实现
```kotlin
navController.popBackStack(route,inclusive)

```
该方法有两个必需参数。
- route：此字符串表示您希望返回到的目标页面的路线。
- inclusive：这是一个布尔值，如果为 true，还会弹出（移除）指定路线。如果为 false，popBackStack() 将移除起始目标页面之上的所有目标页面，但不包含该起始目标页面，并仅留下该起始目标页面作为最顶层的屏幕显示给用户。

#### popBackStack 方法的知识补充
1. 无参数时在 FragmentManager 中会直接弹出返回栈的最上层 Fragment
2. 有参数时在 FragmentManager 中，语法示例如下
```kotlin
getSupportFragmentManager().popBackStack("tagName", 0);

```
第一个参数是事务的 name（在 addToBackStack(name) 时设置）。
第二个参数是标志位：
- 0：弹出到指定事务之后的状态（保留该事务之前的 Fragment）。
- FragmentManager.POP_BACK_STACK_INCLUSIVE：连同指定事务一起弹出。

3. 无参数时在 NavController 中，返回到上一个目的地，相当于一次返回键
4. 有参数时在 NavController 中
```kotlin
findNavController().popBackStack(R.id.homeFragment, false)

```
第一个参数是目标目的地的 ID。
第二个参数 inclusive：
- false：保留目标目的地。
- true：连同目标目的地一起弹出。

5. 返回栈为空不会崩溃，会返回 false，但不会有导航效果。
6. 在 Navigation 中，如果栈清空了，需要手动 navigate() 到一个新目的地，或者调用 finish() 结束 Activity。


#### 导航到其他应用
ShareSheet（覆盖屏幕底部部分的界面组件），该界面组件是由 Android 操作系统提供的。

而 navController 不会调用系统界面（例如分享屏幕）。作为替代方案，可以使用 intent。
intent 将请求系统执行某项操作，通常用于呈现新的 activity。


**设置 intent 的基本过程如下：**

1. 创建一个 intent 对象并指定 intent，例如 ACTION_SEND。
2. 指定随 intent 一同发送的其他数据类型。对于简单的一段文本，您可以使用 "text/plain"，但也可以使用其他类型，例如 "image/*" 或 "video/*"。
3. 通过调用 putExtra() 方法，向 intent 传递任何其他数据，例如要分享的文本或图片。此 intent 将接受两个 extra：EXTRA_SUBJECT 和 EXTRA_TEXT。
4. 调用上下文的 startActivity() 方法，并传入从 intent 创建的 activity。

**所有类型的 intent 创建流程是相同的。**
使用示例：
```kotlin
import android.content.Context
import android.content.Intent
import com.example.cupcake.R

/**
 * 完整原生拆解版：分享订单信息
 */
private fun shareOrder(
    context: Context,       // 1. 系统上下文（用于启动外置 App 和读取资源）
    subject: String,        // 2. 邮件/消息的主题
    summary: String         // 3. 订单的详细摘要正文
) {
    // 步骤 1：创建隐式 Intent 对象，并指定系统动作 ACTION_SEND（代表发送/分享数据）
    val intent = Intent(Intent.ACTION_SEND)

    // 步骤 2：设置数据 MIME 类型（声明分享的是纯文本 text/plain）
    intent.type = "text/plain"

    // 步骤 3：向 Intent 中装载数据 Payload（键值对）
    intent.putExtra(Intent.EXTRA_SUBJECT, subject) // 存入主题
    intent.putExtra(Intent.EXTRA_TEXT, summary)    // 塞入正文

    // 步骤 4：创建系统“应用选择器（Chooser）”弹窗
    val chooserTitle = context.getString(R.string.new_cupcake_order)
    val chooserIntent = Intent.createChooser(intent, chooserTitle)

    // 步骤 5：借助 Context 调用系统方法，启动选择器弹窗并发送 Intent
    context.startActivity(chooserIntent)
}
```

#### 让应用栏响应导航

```kotlin
val backStackEntry by navController.currentBackStackEntryAsState()
```

currentBackStackEntryAsState() 方法的作用：

- 这是一个专门给 Compose 使用的监听函数。
- 它会将导航栈顶部的变化，转化为 Compose 能够感知并触发重组的 State（状态）。

valueOf() 是枚举类编译器自动生成的静态方法，会拿着圆括号内的参数（常量名）到对应的枚举类中查找匹配的常量；找不到时会抛出 IllegalArgumentException。

#### 导航测试编写

测试 Compose Navigation 时，您无权访问在应用代码中能够访问的相同 NavHostController。不过，您可以使用 TestNavHostController 并为此导航控制器配置测试规则。

**在 Kotlin 中，lateinit 关键字用于声明可在声明对象后初始化的属性。**

编写导航测试文件（如 CupcakeNavigationTest.kt）时，每次测试开始前，都必须完成以下 3 步固定装配：
[1. 创建 TestNavHostController] ──> [2. 安装 ComposeNavigator] ──> [3. 注入 主程序]

**@Before 注解：代表在执行下方【每一个】@Test 函数之前，都要先运行一遍这个初始化环境**

```kotlin
// 1. 声明 Compose 测试规则（使用 ComponentActivity 以获取纯净的测试上下文）
@get:Rule
val composeTestRule = createAndroidComposeRule<ComponentActivity>()

// 2. 声明测试导航控制器变量
private lateinit var navController: TestNavHostController

// 3. @Before 注解：代表在执行下方【每一个】@Test 函数之前，都要先运行一遍这个初始化环境
@Before
fun setupCupcakeNavHost() {
    composeTestRule.setContent {
        // 初始化测试导航控制器，并绑定 Compose 导航器
        navController = TestNavHostController(LocalContext.current).apply {
            navigatorProvider.addNavigator(ComposeNavigator())
        }
        // 启动 CupcakeApp，并将我们的测试控制器注入进去
        CupcakeApp(navController = navController)
    }
}
```

#### 创建辅助方法

界面测试通常需要重复执行某些步骤，确保界面处于可以测试界面特定部分的状态。自定义界面可能还需要一些复杂断言，这些复杂断言需要多行代码。在测试中编写辅助方法可以避免编写重复代码

**测试方法命名惯例**
测试方法名称与您在应用代码中使用的函数名称不同。下面提供了一种良好的测试方法命名惯例：thingUnderTest_TriggerOfTest_ResultOfTest。


#### 在 Compose 的自动化测试中

1. onNodeWithText() 是一个查找器方法，用于定位 UI 元素

2. perform 系列方法被称为操作器，用于模拟真实用户交互行为

### 适应不同屏幕的尺寸

#### 构建具有动态导航栏的自适应应用

#### 在大屏设备上运行应用

**创建可调整大小的模拟器来检查应用**
在添加对应的模拟器时选择带有 Resizable (Experimental) 标识的设备，然后剩下的步骤同添加普通的模拟器相同。

- 竖屏模式是手机的主要屏幕方向，但横屏模式是平板电脑的主要屏幕方向。在设计自适应性时，相关屏幕尺寸会受到当前窗口大小和设备屏幕方向（而不仅仅是设备尺寸）的影响。

#### 让布局适应不同的屏幕尺寸

如要构建自适应应用，您需要根据屏幕尺寸更改布局。布局发生更改的测量点称为“断点”。Material Design 创建了一个可以涵盖大多数 Android 屏幕的主观断点范围。

**自适应布局中的“断点”概念与调试中的“断点”术语不同。**

**使用窗口大小类别**
为 Compose 引入的 WindowSizeClass API 简化了 Material Design 断点的实现。
窗口大小类别针对宽度和高度引入了三种尺寸：较小、中等和较大。
其对应的依赖

```kotlin
// 省略部分内容
dependencies {
    // ...
    implementation("androidx.compose.material3:material3-window-size-class")
}
// 省略部分内容
```

#### 实现自适应导航布局

有底部导航栏，侧边导航栏，持续存在的、永久性抽屉式导航栏等导航栏布局类型


#### 构建具有自适应布局的应用

#### 不同屏幕尺寸的预览

- 如需为中等屏幕添加预览，请在 Preview 注解形参中设置中等 widthDp 值，并将 WindowWidthSizeClass.Medium 值指定为对应的预览可组合项的形参
- 大屏幕也是类似，调整对应的 widthDp 值即可

#### 实现自适应内容布局

#### 针对不同屏幕尺寸进行验证

打开自动旋转来测试状态保存是否正常

#### 为自适应应用添加自动化测试

Modifier 的 testTag 方法是用于给 UI 组件打上的专门的 ID，用于自动化测试脚本精确定位对应的 UI 组件。
它不会被用户看到，也不会影响界面外观和排版。

测试配置调整相关参数和设置可以用于单独测试某一部分的内容

**注解类**
注解本质是贴标签，编译器在检查到对应的标签时会决定对对应的代码块执行什么特殊操作

**测试注解**
是一类专门贴给 “测试运行器（Test Runner，如 JUnit）” 看的标签。
是用来告知测试运行器哪些测试是用来做什么工作的。

#### 练习所遇到的相关问题

暂无

---
