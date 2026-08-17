# 第一部分：首个Android应用

## Kotlin编程简介

### 1. Kotlin 入门

- Kotlin 程序需要有一个 main 函数作为程序的入口点。
- 若要在 Kotlin 中定义函数，请使用 fun 关键字，后跟函数名称，用圆括号括起全部输入，后跟用花括号括起来的函数主体。
- 函数名称应遵循驼峰命名法，并以小写字母开头。
- 使用 println() 函数调用输出一些文本。

### 2. 在 Kotlin 中创建和使用变量

- 变量是存储单项数据的容器。必须先声明变量，然后才能使用它。
  val 关键字用于定义只读变量；其中的变量一旦赋值，就不能再更改。
  var 关键字用于定义可变变量。
  在 Kotlin 中，建议您尽可能使用 val，而不是 var。
  如需声明变量，请以 val 或 var 关键字开头，然后指定变量名称、数据类型和初始值。例如：val count: Int = 2。
  使用类型推断时，如果提供了初始值，则可以在变量声明中省略数据类型。
  一些常见的基本 Kotlin 数据类型包括：Int、String、Boolean、Float 和 Double。
  在声明或更新变量时，请使用赋值运算符 (=) 为变量赋值。
  只能更新通过 var 声明为可变变量的变量。
  增量运算符 (++) 用于为整数变量的值加 1，减量运算符 (--) 用于为整数变量的值减 1。
  “+” 符号用于串联各个字符串，也可用于将其他数据类型的变量（如 Int 和 Boolean）串联到 Strings。

#### 注释

单行和多行注释方法同 C++ 和 Java 一样：

```
// 单行注释

/*
 * 多行注释
 */
```

#### 转义序列

常见转义序列：`\n`（换行）、`\t`（制表符）、`\"`（双引号）、`\'`（单引号）、`\\`（反斜杠）、`\$`（美元符号）。

### 3. 在 Kotlin 中创建和使用函数

- Kotlin 中的形参是不可变的。不能在函数主体中重新分配形参的值。

- 函数是用 fun 关键字定义的，包含可重复使用的代码段。

- 函数有助于使大型程序更易于维护，并避免无谓地重复编写代码。

- 函数可以返回值，您可以将其存储在变量中以备后用。

- 函数可以接受形参，即函数主体内可用的变量。

- 实参是您在调用函数时传入的值。

- 您可以在调用函数时为实参命名。使用具名实参时，您可以对实参重新排序，而不会影响输出。

- 您可以指定默认实参，以便在调用函数时省略该实参。

## 设置 Android

### 如何连接Android设备

您可以通过有线方式或 Wi-Fi 在实体设备上运行 Android 应用。
Windows 用户需要安装 USB 调试驱动程序，才能在实体设备上运行应用。
如果您是通过 Wi-Fi 运行应用，则可以使用二维码或 6 位数配对码进行配对。

## 构建基本布局

### 使用文本可组合项构建简单的应用

#### 注解

是用于在代码中附加额外信息的方式，应用方法为在要注解的声明开头添加@字符

#### 如下是可组合函数的命名要求和规范

可组合函数命名：
不返回任何内容且带有 @Composable 注解的 Compose 函数必须使用 Pascal 命名法命名。Pascal 命名法是指一种命名惯例，采用这种命名法时，复合词中每个单词的首字母大写。Pascal 命名法与驼峰命名法之间的区别在于：在 Pascal 命名法中，所有单词的首字母都大写；而在驼峰命名法中，首字母可以是大写或小写。
Compose 函数：

- 必须是名词：DoneButton()
- 不能是动词或动词短语：DrawTextField()
- 不能是名词性介词：TextFieldWithLink()
- 不能是形容词：Bright()
- 不能是副词：Outside()
- 名词可以添加描述性形容词作为前缀：RoundIcon()

#### 注：可组合函数的预览条件

可组合函数必须为所有形参提供默认值时才可预览。所以不要直接预览，而是在另一个函数中使用适当的形参调用可组合函数来预览。

1. **添加新的文本元素：在可组合函数中加入可组合项**
   使用示例如下

   ```kotlin
   @Composable
   fun GreetingText(message: String, modifier: Modifier = Modifier) {
       Text(
           text = message
       )
   }
   ```
- 预览函数中调用该可组合函数并传入实参即可预览

#### 注：全面屏（Edge-to-Edge）

在 onCreate 里多了一行代码：enableEdgeToEdge()。它的作用是让 App 的界面彻底铺满屏幕，甚至延伸到手机最顶部的“电池、时间状态栏”和底部的“虚拟导航栏”下方（即沉浸式体验）。

#### 注：Scaffold 的 innerPadding

在最新的 Android 中新加入了 Scaffold（脚手架）安全设计，会将页面结构固定好，现在默认创建的新项目会自动存在。使用了 Scaffold，就必须在它内部的第一个组件上应用 innerPadding。作用是防止内容被屏幕设计、图标、摄像头等遮盖，它会自动测量这些的高度，使内容在安全区域内显示。

2. **更改文字大小**
   属性是：fontSize。fontSize = <数值>.sp
   其单位有两种：SP(可缩放像素)和DP(密度无关像素).
   默认情况下两者单位大小相同，但前者会根据手机设置的首选文本大小进行调整
   使用时顶部需要导入对应的库

且同时需要指定行高，否则极易出现文字重叠效果
lineHeight，行高，其单位和文字大小相同

3. **再添加文本元素**
   在原来的组合项下直接重复之前的操作即可，不要忘记对应的形参，实参等。

4. **将文本元素排列成一行或一列**
   界面层次结构基于包含机制，可用作父界面元素的可组合项有Column，Row，Box
- Column、Row 和 Box 都是接受可组合内容作为参数的可组合函数，因此您可以在这些布局元素内放置项目。例如，Row 可组合项中的各个子元素彼此相邻地水平放置成一行。

- 最后一个形参是函数时，可使用尾随lambda语法将函数作为形参传递给函数。可以将函数放在圆括号外部的大括号中，而不是放在圆括号内。

#### 文本元素排列成行或列的快捷操作

- 在android studio中框选对应的内容，alt+enter（回车）选择surround with widget 然后进一步选择对应的排列方式即可。
- 使用该方法会自动导入相关的包，手动编写时要手动在顶部导入。
5. **对齐方式初见**
- 在排列方式的参数列表中添加一个名为 verticalArrangement 的形参，并将其设置为 Arrangement.Center
- 边距：modifier.padding,单位为dp
- 文本对齐方式，添加textAlign属性：textAlign = TextAlign.Center

Jetpack Compose 是用于构建 Android 界面的新款工具包。它使用更少的代码、强大的工具和直观的 Kotlin API，可以帮助您简化并加快 Android 界面开发。
应用的界面 (UI) 就是您在屏幕上所看到的内容，包括文本、图片、按钮和许多其他类型的元素。
可组合函数是 Compose 的基本构建块。可组合函数是用于描述界面中某一部分的函数。
可组合函数带有 @Composable 注解；此注解可告知 Compose 编译器：此函数用于将数据转换为界面。
Compose 中的三个基本标准布局元素是 Column、Row, 和 Box。它们是接受可组合内容的可组合函数，因此您可以在其中放置项目。例如，Row 中的各个子项将彼此相邻地水平放置。

### 向安卓应用添加图片

- 访问资源 ：R 类是 Android 自动生成的类，其中包含了项目中所有资源的 ID。在大多数情况下，资源 ID 与文件名相同。例如，可以使用以下代码访问上面的文件层次结构中的图片：
  R.drawable.graphic
  传入对应的资源ID（如上）作为参数调用painterResource() 函数，并将返回值分配给对应的变量

相关使用示例如下

```kotlin
@Composable
fun GreetingImage(message: String, from: String, modifier: Modifier = Modifier) {
    val image = painterResource(R.drawable.androidparty)
    Image(
        painter = image,
        contentDescription = null
    )
}
```

---

#### 添加盒子布局

- 添加盒子布局：方法同前面的添加行列布局相同。
- 导入的相关语句为：androidx.compose.foundation.layout.Box
- 参数，属性设置同行列布局

#### 更改不透明度并缩放图片

1. 缩放内容
- 缩放内容：使用 ContentScale 属性，有多种类型
- 使用 ContentScale.Crop 来缩放时，会均匀缩放，保持宽高比
- 相关的导入语句为：androidx.compose.ui.layout.ContentScale
2. 更改不透明度
- 向 Image 可组合项添加 alpha 形参
- alpha 的取值范围是 0f~1f 的 Float 类型：0f 表示完全透明，1f 表示完全不透明

---

### 布局修饰符 Modifier

- 用于装饰界面元素或为其添加行为（如内边距、背景、点击行为等）。使用时需要将其作为可组合项或布局的形参传入。
  使用示例如下：

  ```kotlin
  // Example
  Text(
    text = "Hello, World!",
    // Solid element background color
    modifier = Modifier.background(color = Color.Green)
  )
  ```

- 与上述示例类似，您可以使用排列方式和对齐方式属性将修饰符添加到布局中，以控制子元素的位置。

- 如需在 Row 中设置子元素的位置，请设置 horizontalArrangement 和 verticalAlignment 实参。对于 Column，请设置 verticalArrangement 和 horizontalAlignment 实参。

- 排列方式属性用于在布局大小大于其子元素大小的总和时排列子元素。

#### 对齐和排列文本

**内边距**

- 界面元素会用自身包裹住其内容。为避免包裹地过紧，您可以在每一侧指定内边距大小。
- 内边距将作为修饰符使用，这意味着您可以将其应用于任何可组合项。对于可组合项的每一侧（top,bottom, start,end），padding 修饰符都接受一个可选实参，该实参定义了内边距的大小。
  使用示例：

  ```kotlin
  // This is an example.
  Modifier.padding(
    start = 16.dp,
    top = 16.dp,
    end = 16.dp,
    bottom = 16.dp
  )
  ```

#### 修饰符属性补充

aspectRatio()（宽高比修饰符），作用是约束组件保持指定的宽度与高度比例。参数为一个 Float 比例值（宽/高），传入 1f 时保持正方形。

#### 总结

Android Studio 中的 Resource Manager 标签页可帮助您添加和整理图片及其他资源。
Image 可组合项是用于在应用中显示图片的界面元素。
Image 可组合项应包含内容说明，以便提高应用的无障碍性。
应将向用户显示的文本（例如生日祝福语）提取到字符串资源中，以便让应用更容易翻译成其他语言。

### 练习题所遇问题与相关知识

1. 对齐和排列
   Compose 的布局中，两者的分工是非常明确的：
   Arrangement（排列方式）：用于控制主轴（对于 Column 来说是垂直方向）上的子组件分布。
   Alignment（对齐方式）：用于控制交叉轴（对于 Column 来说是水平方向）上的子组件对齐
   使用示例：

   ```kotlin
   Column(
       verticalArrangement = Arrangement.Center,
       horizontalAlignment = Alignment.CenterHorizontally,
       modifier = modifier.fillMaxSize()
   )
   ```

2. 多层嵌套Column中间某些Column缺少对齐方式会导致最终想要的对齐方式失效，同时多层嵌套会导致性能开销增大，代码出错可能性增强。

3. 不给子组件包裹任何定位容器会导致使用默认的布局行为（堆叠布局），全部堆在左上角

4. 使用 Modifier 的 weight 属性可以分配其内部子组件各自所占比重，权重值为 Float 类型，表示占剩余空间的几份

#### weight属性的具体使用

一、 使用前提：必须在 Row 或 Column 内部
weight 修饰符并不是全局通用的，它被定义在 RowScope 和 ColumnScope 内部。
这意味着：只有作为 Row 或 Column 的直接子组件，才能使用 weight。

二、 核心原理：它是如何计算空间的？
当一个 Row（水平）或 Column（垂直）在测量其子组件尺寸时，步骤如下：
先测量没有设置 weight 的组件：系统先看哪些组件是固定大小或包裹内容的，把它们的空间先扣除。
计算剩余空间：用父容器的总长度，减去这些固定组件占用的空间，得到“剩余可用空间”。
按比例分配剩余空间：将“剩余可用空间”按照各个子组件设置的 weight 比例分配给它们。

三、 关键参数：fill
weight 函数的完整声明如下：

```kotlin
fun Modifier.weight(
    weight: Float,
    fill: Boolean = true // 默认为 true
): Modifier
```

fill 参数决定了：当分配给该子组件的空间比它实际所需的内容还要大时，它是否强行占满该空间。
fill = true（默认值）：强行撑满。子组件的尺寸会被强制设定为分到的最大空间（即使它的文本只有两个字，也会撑大）。我们之前的四象限布局就是利用这个特性平分屏幕的。
fill = false：非强行撑满。子组件在分配到的最大空间内，可以只保持自己的实际内容大小。但分配给它的那部分空间依然是属于它的，其他未设置 weight 的组件无法抢占这部分空间。
