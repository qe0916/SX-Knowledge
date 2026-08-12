# Compose入门基础

## 第一部分：首个Android应用

### Kotlin编程简介

#### 1. kotlin入门

- Kotlin 程序需要有一个 main 函数作为程序的入口点。
- 若要在 Kotlin 中定义函数，请使用 fun 关键字，后跟函数名称，用圆括号括起全部输入，后跟用花括号括起来的函数主体。
- 函数名称应遵循驼峰命名法，并以小写字母开头。
- 使用 println() 函数调用输出一些文本。

#### 2. 在kotlin中创建和使用变量

- 变量是存储单项数据的容器。
  必须先声明变量，然后才能使用它。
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

---

- 注释：

单行和多行注释方法同C++和Java一样
单行： 
//
多行： 
/*
 *
 */

###### 待补充：转义序列

#### 3.在kotlin中创建和使用函数

- Kotlin 中的形参是不可变的。不能在函数主体中重新分配形参的值。 

- 函数是用 fun 关键字定义的，包含可重复使用的代码段。

- 函数有助于使大型程序更易于维护，并避免无谓地重复编写代码。

- 函数可以返回值，您可以将其存储在变量中以备后用。

- 函数可以接受形参，即函数主体内可用的变量。

- 实参是您在调用函数时传入的值。

- 您可以在调用函数时为实参命名。使用具名实参时，您可以对实参重新排序，而不会影响输出。

- 您可以指定默认实参，以便在调用函数时省略该实参。

### 设置Android

#### 如何连接Android设备

您可以通过有线方式或 Wi-Fi 在实体设备上运行 Android 应用。
Windows 用户需要安装 USB 调试驱动程序，才能在实体设备上运行应用。
如果您是通过 Wi-Fi 运行应用，则可以使用二维码或 6 位数配对码进行配对。

### 构建基本布局

#### 使用文本可组合项构建简单的应用

##### 注解

是用于在代码中附加额外信息的方式，应用方法为在要注解的声明开头添加@字符

##### 如下是可组合函数的命名要求和规范

可组合函数命名：
不返回任何内容且带有 @Composable 注解的 Compose 函数必须使用 Pascal 命名法命名。Pascal 命名法是指一种命名惯例，采用这种命名法时，复合词中每个单词的首字母大写。Pascal 命名法与驼峰命名法之间的区别在于：在 Pascal 命名法中，所有单词的首字母都大写；而在驼峰命名法中，首字母可以是大写或小写。
Compose 函数：

- 必须是名词：DoneButton()
- 不能是动词或动词短语：DrawTextField()
- 不能是名词性介词：TextFieldWithLink()
- 不能是形容词：Bright()
- 不能是副词：Outside()
- 名词可以添加描述性形容词作为前缀：RoundIcon()

###### 注：可组合函数必须为所有形参提供默认值时才可预览。所以不要直接预览，而是在另一个函数中使用适当的形参调用可组合函数来预览。

1. **添加新的文本元素：在可组合函数中加入可组合项**
   使用示例如下
   
   ```
   @Composable
   fun GreetingText(message: String, modifier: Modifier = Modifier) {
    Text(
        text = message
    )
   }
   ```
- 预览函数中调用该组合函数并传入实参即可预览

###### 注：全面屏时代的到来（Edge-to-Edge）：在 onCreate 里多了一行代码：enableEdgeToEdge()。它的作用是让 App 的界面彻底铺满屏幕，甚至延伸到手机最顶部的“电池、时间状态栏”和底部的“虚拟导航栏”下方（即沉浸式体验）。

###### 注：在最新的Android中新加入了Scaffold（脚手架）安全设计，会将页面结构固定好，现在默认创建的新项目会自动存在，使用了 Scaffold，就必须在它内部的第一个组件上应用 innerPadding。作用是防止内容被屏幕设计，图标，摄像头等遮盖，它会自动测量这些的高度，使内容在安全区域内显示。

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

###### 文本元素排列成行或列的快捷操作

- 在android studio中框选对应的内容，alt+enter（回车）选择surround with widget 然后进一步选择对应的排列方式即可。
- 使用该方法会自动导入相关的包，手动编写时要手动在顶部导入。
5. **对齐方式初见**
- 在排列方式的参数列表中添加一个名为 verticalArrangement 的形参，并将其设置为 Arrangement.Center
- 边距：modifier.padding,单位为dp
- 文本对齐方式，添加textAlign属性：textAlign = TextAlign.Center

** Jetpack Compose 是用于构建 Android 界面的新款工具包。它使用更少的代码、强大的工具和直观的 Kotlin API，可以帮助您简化并加快 Android 界面开发。
应用的界面 (UI) 就是您在屏幕上所看到的内容，包括文本、图片、按钮和许多其他类型的元素。
可组合函数是 Compose 的基本构建块。可组合函数是用于描述界面中某一部分的函数。
可组合函数带有 @Composable 注解；此注解可告知 Compose 编译器：此函数用于将数据转换为界面。
Compose 中的三个基本标准布局元素是 Column、Row, 和 Box。它们是接受可组合内容的可组合函数，因此您可以在其中放置项目。例如，Row 中的各个子项将彼此相邻地水平放置。

#### 向安卓应用添加图片

- 访问资源 ：R 类是 Android 自动生成的类，其中包含了项目中所有资源的 ID。在大多数情况下，资源 ID 与文件名相同。例如，可以使用以下代码访问上面的文件层次结构中的图片：
  R.drawable.graphic
  传入对应的资源ID（如上）作为参数调用painterResource() 函数，并将返回值分配给对应的变量

相关使用示例如下

```
@Composable
fun GreetingImage(message:String,from:String,modifier:Modifier = Modifier){
    val Image= painterResource (R.drawable.androidparty)
    Image(
        painter = Image,
        contentDescription = null
    )
}
```

---

##### 添加盒子布局：

- 添加盒子布局：方法同前面的添加行列布局相同。
- 导入的相关语句为：androidx.compose.foundation.layout.Box
- 参数，属性设置同行列布局

##### 更改不透明度并缩放图片

1. 缩放内容
- 缩放内容：使用ContentScale属性，有多种类型
- 使用ContentScale.Crop来缩放式，会均匀缩放，保持宽高比
- 相关的导入语句为：androidx.compose.ui.layout.ContentScal
2. 更改不透明度
- 向 Image 可组合项添加 alpha 形参
- 其单位为F

---

#### 布局修饰符modifier

- 用于装饰界面元素或为其添加行为，使用时需要将其作为可组合项或布局的形参,内边距，背景，行为等都是它负责的一部分   （描述不太正确）
  使用示例如下：
  
  ```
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

##### 对齐和排列文本

**内边距**

- 界面元素会用自身包裹住其内容。为避免包裹地过紧，您可以在每一侧指定内边距大小。
- 内边距将作为修饰符使用，这意味着您可以将其应用于任何可组合项。对于可组合项的每一侧（top,bottom, start,end），padding 修饰符都接受一个可选实参，该实参定义了内边距的大小。
  使用示例：
  
  ```
  // This is an example.
  Modifier.padding(
    start = 16.dp,
    top = 16.dp,
    end = 16.dp,
    bottom = 16.dp
  )
  ```

##### 修饰符属性补充

aspectRatio（）（宽高比修饰符），作用是约束组件强行保持指定的“宽度与高度的比例，其中参数设置方法同weight属性，1.0f时保持正方形。

##### 总结

Android Studio 中的 Resource Manager 标签页可帮助您添加和整理图片及其他资源。
Image 可组合项是用于在应用中显示图片的界面元素。
Image 可组合项应包含内容说明，以便提高应用的无障碍性。
应将向用户显示的文本（例如生日祝福语）提取到字符串资源中，以便让应用更容易翻译成其他语言。

### 练习题所遇问题相关知识

1. 对齐和排列 
   Compose 的布局中，两者的分工是非常明确的：
   Arrangement（排列方式）：用于控制主轴（对于 Column 来说是垂直方向）上的子组件分布。
   Alignment（对齐方式）：用于控制交叉轴（对于 Column 来说是水平方向）上的子组件对齐
   使用示例：
   
   ```
   Column(
            verticalArrangement = Arrangement.Center,
            horizontalAlignment = Alignment.CenterHorizontally,
            modifier = modifier.fillMaxSize()
        )
   ```

2. 多层嵌套Column中间某些Column缺少对齐方式会导致最终想要的对齐方式失效，同时多层嵌套会导致性能开销增大，代码出错可能性增强。

3. 不给子组件包裹任何定位容器会导致使用默认的布局行为（堆叠布局），全部堆在左上角

4. 使用Modifier的weight属性可以分配其内部子组件各自所占比重，单位为f，表明占剩余空间的几份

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
code
Kotlin
fun Modifier.weight(
    weight: Float,
    fill: Boolean = true // 默认为 true
): Modifier
fill 参数决定了：当分配给该子组件的空间比它实际所需的内容还要大时，它是否强行占满该空间。
fill = true（默认值）：强行撑满。子组件的尺寸会被强制设定为分到的最大空间（即使它的文本只有两个字，也会撑大）。我们之前的四象限布局就是利用这个特性平分屏幕的。
fill = false：非强行撑满。子组件在分配到的最大空间内，可以只保持自己的实际内容大小。但分配给它的那部分空间依然是属于它的，其他未设置 weight 的组件无法抢占这部分空间。

---

## 第二部分：构建应用界面

### kotlin基础知识

#### 在kotlin中编写条件

1. 比较运算符：
   等于：==
   小于：<
   大于：>
   小于或等于：<=
   大于或等于：>=
   不等于：!=
2. else语句会在前面所有条件控制语句都不符合时自动执行。
3. when语句处理多个条件时，使用逗号隔开条件，且只要满足一个条件就会执行对应的正文部分。
4. 使用is 关键字可以用来检查数据的类型
5. 正文仅包含一个返回值或表达式，您可以移除大括号

##### 摘要总结：

在 Kotlin 中，可以使用 if/else 或 when 条件来实现分支。
仅当 if 分支条件中的布尔表达式返回 true 值时，系统才会执行 if/else 条件中的 if 分支的正文。
仅当前面的 if 或 else if 分支返回 false 值时，系统才会执行 if/else 条件中的后续 else if 分支。
仅当前面的所有 if 或 else if 分支均返回 false 值时，系统才会执行 if/else 条件中的最后一个 else 分支。
当分支数量超过两个时，建议使用 when 条件来替换 if/else 条件。
您可以在 when 条件中使用英文逗号 (,)、in 范围和 is 关键字来编写更复杂的条件。
if/else 和 when 条件可以用作语句或表达式。

---

#### 在kotlin中使用可为null性

- Kotlin 中声明可为 null 的变量，需要在相应类型的末尾添加 ? 运算符。
- 存在不可为null的变量，所以要与可为null的变量分开定义，不要混淆
- 在访问变量的成员时（即使用"."来访问时），该变量不能为null，否则编译报错（运行时崩溃），kotlin会强制对可为null类型强制执行null检查
- 安全调用运算符"?." 可以访问可为null变量的方法和属性，不会导致崩溃
- 也可以使"!!"非null断言运算符加上"."来访问可为null的变量的方法和属性。但是变量确实为null时，使用该运算符可能会抛出NullPointerException 错误，在异常未被处理时，运行报错。（异常处理后能正常运行）

##### 使用if-else语句来执行null检查

- 可以在if/else语句中用if分支来执行null检查，if语句后的正文内容会假定变量不是 null。因此，在这个主体中，您可以随意访问变量的方法或属性
- 在else语句的正文部分会假定变量为 null。因此，在这个主体中，您可以添加应在变量为 null 时运行的语句。else 分支是可选的。当 null 检查失败时，您只能使用 if 条件来运行 null 检查，而不执行默认操作。
- 可以将 null 检查与 if/else 表达式结合使用，以将可为 null 的变量转换为不可为 null 的变量。
- 在if/else语句的主体的最后一行要使用会生成不可为 null 类型的表达式或值，以便在 null 检查通过或失败时，将该表达式或值赋给不可为 null 的变量。

---

##### 使用Elvis运算符（?:）

- 可以与 ?: 安全调用运算符搭配使用。这样可以在 ?. 安全调用运算符返回 null 时添加默认值。
  示例如下：
  
  ```
  val lengthOfName = favoriteActor?.length ?: 0
  ```

#### 摘要内容

可以将变量设置为 null，以表示该变量不存储任何值。
不可将 null 赋给不可为 null 的变量。
可将 null 赋给可为 null 的变量。
若要访问可为 null 的变量的方法或属性，您需要使用 ?. 安全调用运算符或 !! 非 null 断言运算符。
您可以将 if/else 语句与 null 检查搭配使用，以在不可为 null 的上下文中访问可为 null 的变量。
您可以使用 if/else 表达式将可为 null 的变量转换为不可为 null 类型。
您可以使用 if/else 表达式或 ?: Elvis 运算符，在可为 null 的变量为 null 时，提供默认值。

---

#### 在kotlin中使用类和对象

##### 定义类

- 不要使用kotlin关键字，其他均可作为类的名称
- 使用PascalCase大小写形式编写，每个字母以大写字母开头，且各个单词之间无空格
- 类的组成部分：属性，方法，构造函数
- 属性：用于指定类对象属性的变量。
  方法：包含类的行为和操作的函数。
  构造函数：一种特殊的成员函数，用于在定义类的整个程序中创建类的实例。
  
  ##### 创建类的实例
- 方法与定义变量的方式类似。您可以使用 val 关键字来创建不可变变量，使用 var 关键字来创建可变变量。
- 使用 val 关键字定义变量来引用对象时，变量本身为只读，但类对象仍然是可变的。（指不能改变其指向的存储的数据位置，但是能在更新其对象属性时更改对象的状态）
  
  ```
  val smartTvDevice = SmartDevice()
  ```
  
  ##### 定义类方法
- 类中定义方法（函数）的语法与此前定义函数的语法相同，区别仅在于其被称为成员函数或方法，用于表示类的行为
- 要在类的外部调用类方法，请以类对象开头，后面依次跟 . 运算符、函数名称和一对圆括号。

##### 定义类属性

- 用于定义属性和变量的语法相同
- 没有为属性定义 getter 和 setter 函数，Kotlin 编译器会在内部创建这些函数。
- 想读取 get() 函数中的属性值或更新 set() 函数中的值，您需要使用对应属性的后备字段。该字段是由 Kotlin 编译器自动生成，并通过 field 标识符来引用。
- 如果要更新 set() 函数中的属性值，可使用 set() 函数的形参（称为 value 形参），并将其赋给 field 变量

##### 定义构造函数

- 构造函数的主要用途是指定类对象的创建方式。
- 默认构造函数不含形参，构造函数中没有任何注解或可见性修饰符时，可以移除constructor关键字。
- 默认构造函数会自动生成
  其示例
  
  ```
  class SmartDevice constructor() {
    ...
  }
  ```

**定义形参化构造函数**

- 若要保持不变性，同时避免使用硬编码值，请使用形参化构造函数进行初始化

- 类没有默认构造函数，而尝试在不使用实参的情况下实例化对象，编译器就会报告错误。

- Kotlin 中的构造函数主要有两类：
  主要构造函数：一个类只能有一个主要构造函数（在类标头中定义）。主要构造函数可以是默认构造函数，也可以是形参化构造函数。主要构造函数没有主体，表示其中不能包含任何代码。
  辅助构造函数：一个类可以有多个辅助构造函数。您可以定义包含形参或不含形参的辅助构造函数。辅助构造函数可以初始化类，具有包含初始化逻辑的主体。如果类有主要构造函数，则每个辅助构造函数都需要初始化该主要构造函数。

- 辅助构造函数包含在类的主体中，其语法包括以下三个部分：
  辅助构造函数声明：辅助构造函数定义以 constructor 关键字开头，后跟圆括号。可视情况在圆括号中包含辅助构造函数所需的形参。
  主要构造函数初始化：初始化以冒号开头，后面依次跟 this 关键字和一对圆括号。可视情况在圆括号中包含主要构造函数所需的形参。
  辅助构造函数主体：在主要构造函数的初始化后跟一对大括号，其中包含辅助构造函数的主体。

##### 实现类的关系

- 在类的关键字（class）前添加open关键字，使其具有扩展性（可被继承）

- 创建子类的语法是从创建类标头开始。在构造函数的右圆括号后面，依次跟空格、冒号、另一个空格、父类名称以及一对圆括号。

- 继承的关键字是冒号":"
  
  ```
  class SmartTvDevice(deviceName: String, deviceCategory: String) :
    SmartDevice(name = deviceName, category = deviceCategory) {
  }
  ```

- SmartTvDevice 的 constructor 定义没有指定属性是可变的还是不可变的，这意味着，deviceName 和 deviceCategory 形参只是 constructor 形参，而不是类属性。您无法在类中使用这些形参，只能将其传递给父类构造函数。
1. 使用继承，需要在类之间建立关系，对象继承自某个类，也会是该类的实例
- IS——A关系，父类可执行的操作，子类也可执行

- IS-A 关系指的是继承。
  HAS-A 关系指的是组合。
  Kotlin中任何一个非抽象类默认都是不可以被继承的
2. 替换子类中的父类方法
   使用override关键字，override 关键字会告知 Kotlin 运行时去执行子类所定义方法中包含的代码。

3. 使用 super 关键字在子类中重复使用父类代码
   从子类调用父类中被替换的方法，需要使用super关键字，从父类调用方法与从类外部调用该方法类似。语法是以 super 关键字开头，后面依次跟 . 运算符、函数名称和一对圆括号。

4. 替换子类中的父类属性
   与方法类似，使用同样的步骤来替换属性

##### 可见性修饰符

- 可在类中隐藏自己的属性和方法，防止在类外未经授权的访问。
  可在软件包中隐藏类和接口，防止在软件包外未经授权的访问。

**Kotlin 提供了以下四种可见性修饰符：**

- public：默认的可见性修饰符。可让系统在任何位置访问声明。对于您想在类外部使用的属性和方法，请标记为 public。

- private：可让系统在相同类或源文件中访问声明。  
  某些属性和方法可能仅在类的内部使用，而且您不一定想让其他类使用。您可以使用 private 可见性修饰符标记这些属性和方法，以确保其他类不会意外访问它们。

- protected：可让系统在子类中访问声明。对于您想在定义它们的类及其子类中使用的属性和方法，请使用 protected 可见性修饰符进行标记。

- internal：可让系统在相同模块中访问声明。internal 修饰符与 private 类似，但您可以从类的外部访问内部属性和方法，只要是在相同模块中进行访问即可。

---

- 模块module是源文件和构建设置的集合，可让您将项目划分为独立的功能单元。您的项目可以包含一个或多个模块。您可以独立构建、测试和调试每个模块。
  软件包就像是用来对相关类进行分组的目录或文件夹，模块则是用来为应用的源代码、资源文件和应用级设置提供容器。一个模块可以包含多个软件包。

---

- 不指定可见性修饰符时，类默认处于公开状态。类中的属性和方法也一样。

- 声明类、方法或属性时，应将可见性修饰符放在声明语法之前

- 为属性指定可见性修饰符的语法是以 private、protected 或 internal 修饰符开头，后跟定义属性的语法。

- 为方法指定可见性修饰符的语法是以 private、protected 或 internal 修饰符开头，后跟定义方法的语法。

- 为构造函数指定可见性修饰符的语法与定义主要构造函数的语法类似，但存在以下两点差异：
  
  - 修饰符是在类名称之后、constructor 关键字之前的位置指定。
  - 为主要构造函数指定修饰符时，即使函数内没有任何形参，也必须保留 constructor 关键字和圆括号。

---

##### 类或构造函数的属性或方法可供访问的位置

| 修饰符         | 可在相同类中访问 | 可在子类中访问 | 可在相同模块中访问 | 可在模块之外访问 |
|:----------- |:--------:|:-------:|:---------:|:--------:|
| `private`   | ✓        | X       | X         | X        |
| `protected` | ✓        | ✓       | X         | X        |
| `internal`  | ✓        | ✓       | ✓         | X        |
| `public`    | ✓        | ✓       | ✓         | ✓        |

---

##### 定义属性委托

每一个属性的set函数内都要写一遍范围检查代码太过重复，写一个通用的“范围管理器”，然后将所有的都委托给它进行管理

- Kotlin 中的属性使用后备字段在内存中存储值。可以使用 field 标识符来引用该字段。

- 创建属性委托的语法是以变量声明开头，后面依次跟 by 关键字以及用于为属性处理 getter 和 setter 函数的委托对象。

- 好处：
  代码零重复（DRY 原则）：原本要在音量、频道、亮度里写三遍的范围验证逻辑，现在只在 RangeRegulator 里写了一次。
  极度清晰的属性声明：在声明属性时，通过 by RangeRegulator(...) 一眼就能看出这个属性的初始值和范围限制。

#### 摘要总结：

OOP 有四大原则：封装、抽象、继承和多态性。
类是使用 class 关键字定义的，并包含属性和方法。
属性与变量类似，不同之处在于属性可包含自定义 getter 和 setter。
构造函数用于指定如何实例化类的对象。
在定义主要构造函数时，可以省略 constructor 关键字。
继承可让您更轻松地重复使用代码。
IS-A 关系指的是继承。
HAS-A 关系指的是组合。
可见性修饰符在实现封装方面发挥着重要作用。
Kotlin 提供了四种可见性修饰符：public、private、protected 和 internal 修饰符。
属性委托可让您在多个类中重复使用 getter 和 setter 代码。

#### 在kotlin中使用函数类型和lambda表达式

##### 将函数存储在变量中

将函数作为值来引用，需要使用函数引用运算符(::)

```
fun main() {
    val trickFunction = ::trick
}

fun trick() {
    println("No treats!")
}
```

##### 将函数用作数据类型

1. 要指定函数参数的类型或返回值类型时，需要用到如下例所示的表达函数类型的语法。
   
   ```
   val treat: () -> Unit = {
    println("Have a treat!")
   }
   ```
- trick 变量的数据类型为 () -> Unit。圆括号为空，因为函数没有任何参数。返回值类型为 Unit，因为函数不返回任何内容。如果您的参数接受两个 Int 参数并返回 Int，则其数据类型为 (Int, Int) -> Int。
2. 将函数用作返回值类型
- 函数是一种数据类型，因此您可以像使用任何其他数据类型一样使用函数。您甚至可以从其他函数返回函数。
  
  ```
  fun main() {
    val treatFunction = trickOrTreat(false)
    val trickFunction = trickOrTreat(true)
    treatFunction()
    trickFunction()
  }
  ```

fun trickOrTreat(isTrick: Boolean): () -> Unit {
    if (isTrick) {
        return trick
    } else {
        return treat
    }
}

val trick = {
    println("No treats!")
}

val treat = {
    println("Have a treat!")
}

```
3. 将一个函数作为参数传递给另一个函数
lambda表达式中无法使用return关键字，函数中的最后一个表达式的结果将成为返回值。
![alt text](CpImages/image-0.png)
```

fun trickOrTreat(isTrick: Boolean, extraTreat: (Int) -> String): () -> Unit {
    if (isTrick) {
        return trick
    } else {
        println(extraTreat(5))
        return treat
    }
}

```
1. 可视为null的函数类型

与其他数据类型一样，函数类型可声明为可为 null。在这些情况下，变量可以包含函数，也可以为 null。

如需将函数声明为可为 null，请用圆括号括住函数类型，并在右圆括号外后接 ? 符号。例如，如果您想让 () -> String 类型可为 null，则将其声明为 (() -> String)? 类型

![alt text](CpImages/image-1.png)

##### 使用简写语法编写lambda表达式
1. 省略参数名称
函数只有一个参数，而未提供名称时，Kotlin 会隐式为其分配 it 名称，因此您可以省略参数名称和 -> 符号
![alt text](CpImages/image-2.png)

1. 将lambda表达式直接传入函数
![alt text](CpImages/image-3.png)

1. 使用尾随lambda语法
当函数类型是函数的最后一个参数时，可以将lambda表达式放在右圆括号后面以调用函数
![alt text](CpImages/image-4.png)

##### 使用repeat()函数
如果一个函数会返回或接受另一个函数作为实参，该函数就称为高阶函数。
repeat（）函数函数就是一种高阶函数，是使用函数表达for循环的简介模式
```

repeat(times: Int, action: (Int) -> Unit)

```
- times参数是操作应发生的次数，action参数是一个函数，它接受单个 Int 参数并返回 Unit 类型的函数。action 函数的 Int 参数是到目前为止已执行的操作次数，第一次迭代是零，第二次是1
repeat函数类似for循环如下：
![alt text](CpImages/image-5.png)

摘要总结：
- Kotlin 中的函数是一级结构，可以视为数据类型。
- lambda 表达式提供了一种用于编写函数的简写语法。
- 您可以将函数类型传入其他函数。
- 对于一个函数类型，您可以从另一个函数返回它。
- lambda 表达式会返回最后一个表达式的值。
- 如果只有一个参数的 lambda 表达式中省略了某个参数标签，系统会使用 it 标识符来引用它。
- lambda 可以内嵌方式编写，无需使用变量名称。
- 在调用某个函数时，如果该函数的最后一个参数是函数类型，可以使用尾随 lambda 语法将 lambda 表达式移至最后一个圆括号后面。
- 高阶函数是指接受函数作为参数或返回函数的函数。
- repeat() 函数是一个高阶函数，其工作方式与 for 循环类似。


### 为应用添加按钮
#### 创建交互式Dice Roll应用
1. 添加Image可组合函数
2. 添加Button可组合函数
相关示例
```

Button(onClick = { result = (1..6).random() }) {
            Text(stringResource(R.string.roll))
        }

```
3. Spacer可组合函数
- Spacer 接受 Modifier 作为形参。   
4. 生成随机数字使用random()方法
```

result = (1..6).random()

```
5. 默认情况下，可组合函数是无状态的，这意味着它们不存储值，并且可随时被系统重组，从而导致值被重置。可使用Remember可组合函数1将对象存储在内存中。
语法示例如图：
![alt text](CpImages/image-6.png)

摘要：
- 定义可组合函数。
- 使用组合创建布局。
- 使用 Button 可组合函数创建按钮。
- 导入 drawable 资源。
- 使用 Image 可组合函数显示图片。
- 使用可组合函数构建交互式界面。
- 使用 remember 可组合函数将组合中的对象存储到内存中。
- 使用 mutableStateOf() 函数刷新界面以创建可观察对象。

#### 使用android中的调试程序
将调试程序连接到应用。
在连接了调试程序的情况下启动应用。
熟悉调试程序窗格。
设置断点。
从调试程序继续运行程序。
使用 Step Into 按钮。
使用 Step Over 按钮。
使用 Step Out 按钮。
使用调试程序检查变量。


### 与界面和状态交互
#### Compose中的状态
##### 接受用户的输入内容
文本框的使用
示例：
```

@Composable
fun EditNumberField(modifier: Modifier = Modifier) {
   TextField(
      value = "",
      onValueChange = {},
      modifier = modifier
   )
}

```
传递的形参：
- value 形参是一个文本框，用于显示您在此处传递的字符串值。
- onValueChange 形参是用户在文本框中输入文本时触发的 lambda 回调。

##### 在compose中使用状态
- 应用中的状态是指可以随时间变化的任何值。

##### 组合
- “组合”是对 Compose 在执行可组合项时所构建界面的描述。
- 如果发生状态更改，Compose 会使用新状态重新执行受影响的可组合函数，从而创建更新后的界面。这一过程称为“重组”。重组是修改组合的唯一方式
- 可以使用 State 和 MutableState 类型让应用中的状态可被 Compose 观察或跟踪。
- 前者类型是不可变，只能读取值；后者类型是可变的，返回的值会保持状态，值可变，可观察

##### 使用rember函数保持状态
不保存可组合项会导致其在重组期间重置状态
使用示例如下：
```

var amountInput by remember { mutableStateOf("") }

```
##### 修改外观
1. 向文本框添加标签
```

TextField(
//...
   label = { }
)

```
2. 将文本框从多行压缩成可水平滚动的单行
```

TextField(
  // ...
   singleLine = true,
)

```
3. 配置屏幕上显示的键盘
```

import androidx.compose.foundation.text.KeyboardOptions

TextField(
  // ...
   keyboardOptions = KeyboardOptions(/*传入参数 keyboardType*/),
)

```
##### 状态提升
从可组合函数中提取状态后，生成的可组合函数称为无状态函数

无状态可组合函数是指不存储自身状态的可组合函数。它会显示作为输入实参提供给它的任何状态。

应该提升状态的情况：
- 与多个可组合函数共享状态。
- 创建可在应用中重复使用的无状态可组合项。

#### 摘要总结：
应用中的状态是指可以随时间变化的任何值。
“组合”是对 Compose 在执行可组合项时所构建界面的描述。Compose 应用调用可组合函数，以将数据转换为界面。
初始组合是指 Compose 会在首次执行可组合函数时创建界面。
重组过程会再次运行相同的可组合项，以便在其数据发生变化时更新树。
状态提升是一种将状态移到其调用方以使组件变为无状态的模式。


##### 设置操作按钮
![alt text](CpImages/image-7.png)

使用语法示例如下：
```

import androidx.compose.ui.text.input.ImeAction

@Composable
fun EditNumberField(
    //...
) {
    TextField(
        //...
        keyboardOptions = KeyboardOptions.Default.copy(
            keyboardType = KeyboardType.Number,
            imeAction = ImeAction.Next
        )
    )
}

```
- 使用的是数字键盘，操作按钮是Next

##### 添加开关
1. 切换开关具有两种状态，可让用户在两个选项之间进行选择。切换开关由滑道、滑块和可选图标组成
2. Switch可组合项
```

Switch(
    checked = roundUp,
    onCheckedChange = onRoundUpChanged,
)

```
![alt text](CpImages/image-8.png)

3. 向上取整
- kotlin.math.ceil(x) 函数会对给定值进行向上取整。
- 此函数可以接受Double或Float数字

##### 添加对横屏显示的支持
- 向修饰符添加 .verticalScroll(rememberScrollState())，使列能够垂直滚动。rememberScrollState() 会创建并自动记住滚动状态。
```

@Composable
fun TipTimeLayout() {
    // ...
    Column(
        modifier = Modifier
            .padding(40.dp)
            .verticalScroll(rememberScrollState()),
        horizontalAlignment = Alignment.CenterHorizontally,
        verticalArrangement = Arrangement.Center
    ) {
        //...
    }
}

```
##### 向文本字段添加前置图标
- 添加一个名为 leadingIcon 的参数，类型为 Int，并使用 @DrawableRes 为其添加注解。
```

@Composable
fun EditNumberField(
    @StringRes label: Int,
    @DrawableRes leadingIcon: Int,
    keyboardOptions: KeyboardOptions,
    value: String,
    onValueChanged: (String) -> Unit,
    modifier: Modifier = Modifier
) 

```
在文本字段中添加
```

TextField(
    value = value,
    leadingIcon = { Icon(painter = painterResource(id = leadingIcon), null) },
    //...
)

```
#### 编写自动化测试
自动化测试的类型：
1. 本地测试：
本地测试是一种自动化测试，可直接测试一小段代码，以确保其能够正常运行。借助本地测试，您可以测试函数、类和属性。本地测试在工作站上执行，这意味着它们在开发环境中运行，不需要使用实体设备或模拟器。

2. 插桩测试：
在 Android 开发环境中，插桩测试是一种界面测试。借助插桩测试，您可以测试应用中依赖于 Android API 及其平台 API 和服务的部分。
与本地测试不同，界面测试会启动应用的全部或部分内容、模拟用户互动，并检查应用响应是否适当。

本地测试：
编写测试代码时需要先将对应的类和方法先设置为公开状态（可见性修饰符更改，internal的可见性即可实现在同模块中进行访问），加上对应的注解（@VisibleForTesting），但会向其他元素指明该方法仅为测试目的而公开。

写本地测试时对应的test目录要求的软件包结构与应用代码所在的目录相同

以方法的形式编写自动化测试。
使用 @Test 为方法添加注解。这样一来，编译器就能知道相应方法属于测试方法，从而相应地运行该方法。

插桩测试：
插桩测试会测试应用的实际实例及其界面，所以必须设置界面内容，类似于主程序中的onCreate（）方法中设置的内容


断言方法都是JUnit API下的方法.使用时需要导入对应的包和依赖
使用断言方法assertTrue/False（）来判断某个条件是否为真/假，不符合的话会抛出错误。从而实现自动化测试的反馈。
assertEquals()方法用来判断对应的条件是否满足（内部参数为预期的值和检验的变量），反馈方式同上。
assertNotEquals()方法类似
assertExists()方法用于判定组件是否存在

UI自动化测试的三段式命名法：
目标对象\前置条件_触发的动作_\预期的结果

#### 练习题相关的问题：
暂无


## 第三部分显示列表并使用Material Design
### 更多Kotlin基础知识
#### 泛型，对象和扩展
##### 使用泛型创建可重复使用的类
- 使用泛型类型（简称“泛型”）时，可以使用数据类型（例如类）指定可与其属性和方法结合使用的未知占位符数据类型。

语法格式如图
![alt text](CpImages/image-10.png)
- 可让单个属性根据特定用例具有不同的数据类型。
- 为泛型属性传入的值的数据类型必须与尖括号中的数据类型一致。
![alt text](CpImages/image-9.png)

##### 使用枚举类
- 枚举类用于创建具有一组数量有限的可能值的类型。
- 枚举的每个可能值都称为“枚举常量”。枚举常量位于大括号内，互相以英文逗号分隔。按照惯例，常量名称中的每个字母都要大写。
- 使用点运算符来引用枚举常量。
![alt text](CpImages/image-11.png)

##### 使用数据类
- 只包含数据，没有任何用于执行操作的方法。这些类可以定义为“数据类”。
- 使用数据类时，系统会根据类的属性自动实现 toString() 和其他方法。
![alt text](CpImages/image-12.png)

定义为数据类后，系统会实现以下方法。
- equals()
- hashCode()：在使用某些集合类型时，您会看到此方法。
- toString()
- componentN()：component1()、component2() 等
- copy()

- 数据类的构造函数中必须至少有一个形参，并且所有构造函数形参都必须使用 val 或 var 进行标记。此外，数据类也不能是 abstract、open、sealed 或 inner。

##### 使用单例对象
需要让一个类只包含一个实例时，且需要使用类时，则使用单例。
“单例”是指只能有一个实例的类。
声明一个单例的关键字是object而非class

![alt text](CpImages/image-13.png)

单例对象不能包含构造函数，无法直接创建实例，所有属性都要在其中定义并赋予初始值。

1. 访问单例对象
一次只能存在一个 StudentProgress 实例，因此可以通过以下方法来访问其属性：引用对象本身的名称，后跟点运算符 (.)，再后跟属性名称。
![alt text](CpImages/image-14.png)

2. 将对象声明为伴生对象
可以使用“伴生对象”在另一个类中定义单例对象。伴生对象允许您从类内部访问其属性和方法（如果对象的属性和方法属于相应类的话）

![alt text](CpImages/image-15.png)

##### 使用新的属性和方法来扩展类
1. 添加扩展属性
![alt text](CpImages/image-16.png)
由于扩展属性无法存储数据，因此它们必须是 get-only 的。

2. 添加扩展函数
![alt text](CpImages/image-17.png)
---
![alt text](CpImages/image-18.png)

##### 使用接口重写扩展函数
需要多个类具有相同的额外属性和方法（行为方式可能不同），可以使用接口定义这些属性和方法

- 接口使用interface关键字定义，后跟大驼峰式命名法 (UpperCamelCase) 名称，再跟左大括号和右大括号。在大括号内，您可以定义任何符合接口标准的类必须实现的方法签名或 get-only 属性。
![alt text](CpImages/image-19.png)

- 接口是一种协定。系统会声明符合接口规范的类以扩展接口。类可以声明它想用“冒号 (:) 后跟一个空格，再跟接口名称”的形式来扩展接口。
![alt text](CpImages/image-20.png)

- 类必须实现接口中指定的所有属性和方法。

##### 使用作用域函数来访问类属性和方法
- 作用域函数属于高阶函数，允许您在不引用对象名称的情况下访问对象的属性和方法。
- 作用域函数的一个重要功能是即使尚未将某个对象分配到变量，您也可以对此对象调用作用域函数。

1. 使用let()替换过长的对象名称
- 借助 let() 函数，您可以使用标识符 it 来引用 lambda 表达式中的对象，而无需使用对象的实际名称。
- let() 函数是一个扩展函数，可通过点表示法对任何 Kotlin 对象进行调用。

![alt text](CpImages/image-21.png)

2. 使用apply()在没有变量的情况下调用对象方法
- apply() 函数是一个扩展函数，可通过点表示法调用对象。apply() 函数还会返回对相应对象的引用，以便将其存储在变量中。


#### 在kotlin中使用集合
##### kotlin中的数组
1. 什么是数组
- 数组中的元素是有序的，可以通过索引访问。
- 索引是与数组中的某个元素对应的整数。索引可以指示某个项与数组起始元素之间的距离。这称为“零索引”。
- 数组有固定的大小

在代码中声明数组，请使用 arrayOf() 函数。
![alt text](CpImages/image-22.png)
该函数将数组元素作为形参，并返回类型与传入的形参相符的数组。

数组可以像Int类型和Double类型一样进行某些操作，例如"+"，将两个数组相加结果是生成一个新的数组，新数组的元素排列顺序为第一个数组的元素后接第二个数组的元素

2. 访问数组中的元素
通过索引访问数组元素
![alt text](CpImages/image-23.png)

也可以通过索引来设置数组元素的值
![alt text](CpImages/image-24.png)

不能直接在数组的末尾添加新的数组元素

##### 列表
- 列表是有序且可调整大小的集合，通常作为可调整大小的数组实现。
- 可以在特定索引（介于其他元素之间）插入新元素

- List 和 MutableList
您在 Kotlin 中遇到的集合类型会实现一个或多个接口。实现 List 接口的类可为 List 接口的所有属性和方法提供实现。MutableList 也是如此。

- List 和 MutableList 有什么用？
List 是一个接口，用于定义与只读有序项集合相关的属性和方法。
MutableList 通过定义修改列表的方法（例如添加和移除元素）来扩展 List 接口。

- 这些接口仅指定 List 和/或 MutableList 的属性和方法。每个属性和方法的实现方式均由扩展这些接口的类决定。上述基于数组的实现将是最常使用（如果不是始终使用）的实现，但 Kotlin 允许其他类扩展 List 和 MutableList。


1. **ListOf()函数**
其将相关项作为形参，但返回List。
其声明方法同数组类似。
![alt text](CpImages/image-25.png)

2. **访问列表中的元素**
- 与数组相同，可以使用下标语法访问。
- 也可以使用get()方法执行相同的操作

- 可以使用 indexOf() 方法搜索特定元素的索引，该方法在列表中搜索指定元素（作为实参传入），并返回该元素在第一次出现时的索引。如果该元素未出现在列表中，则返回 -1。


3. **使用for循环遍历列表元素**
- 需循环遍历列表，请使用 for 关键字，后跟一组圆括号。在圆括号内添加一个变量名称，后跟 in 关键字，接着是集合的名称。右圆括号后面是一组大括号，其中包含您要针对集合中的每个元素执行的代码。这称为循环主体。每次执行此代码都称为一次迭代。
![alt text](CpImages/image-26.png)

- in 关键字之前的变量未使用 val 或 var 进行声明，它假定为 get-only。您可以随意为其命名。如果列表使用的是复数名称（如 planets），则通常将该变量命名为单数形式
- 此变量将用作与集合中的当前元素对应的临时变量，可在大括号内访问。

4. **向列表中添加元素**
- 只有实现 MutableList 接口的类具有在集合中添加、移除和更新元素的功能。
- 在创建要向其中添加元素和从中移除元素的列表时，您需要专门调用 mutableListOf() 函数，而不是 listOf()。

add() 函数有两个版本：
第一个 add() 函数具有一个属于列表中元素类型的参数，并将其添加到列表末尾。
add() 的另一个版本有两个参数。第一个参数对应于应该插入新元素的索引。第二个参数是要添加到列表中的元素。
![alt text](CpImages/image-27.png)


5. 更新特定索引处的元素
使用下标语法更新现有元素：
```

solarSystem[3] = "Future Moon"

```
6. 从列表中移除元素
- 使用 remove() 或 removeAt() 方法可移除元素。可以通过两种方法移除元素：将该元素传递到 remove() 方法中，或者使用 removeAt() 按索引移除该元素。

![alt text](CpImages/image-28.png)

##### 集（set）
集是指没有特定顺序且不允许出现重复值的集合
集使用哈希代码作为数组索引
![alt text](CpImages/image-29.png)

1. 集的两个重要特性：
- 与列表相比，可以更快地搜索集中的特定元素，尤其是对于大型集合
- 对于相同数量的数据，集占用的内存往往比列表多，因为所需的数组索引通常比集中的数据多。
- 能确保唯一性
- 与 List 和 MutableList 一样，既有 Set 也有 MutableSet。MutableSet 会实现 Set，因此任何实现 MutableSet 的类都需要同时实现这两者。  

2. 在kotlin中使用MutableSet
![alt text](CpImages/image-30.png)
其他部分同列表类似，集的大小（size方法），赋值给变量，添加（add方法）。
![alt text](CpImages/image-31.png)

##### 映射集合
- Map 是由键和值组成的集合。之所以称之为映射，是因为唯一键会映射到其他值。键及其附带的值通常称为 key-value pair。
- 映射的键具有唯一性，但映射的值不具有唯一性。两个不同的键可以映射到同一个值。
- 通过相关的键访问映射的值通常比在大型列表中搜索值更快

1. 可以使用 mapOf() 或 mutableMapOf() 函数声明映射。映射需要两个泛型类型（以英文逗号隔开），一个用于键，另一个用于值。
![alt text](CpImages/image-32.png)

2. 映射具有初始值时，可以使用类型推断，要使用初始值填充映射，每个键值对都由以下部分组成：首先是键，后跟 to 运算符，而后是值。每个键值对均以英文逗号隔开。
![alt text](CpImages/image-33.png)

3. 使用下表语法设置键值对,将 "Pluto" 键的值设置为 5。
```

solarSystem["Pluto"] = 5

```
- 还可以使用get()方法访问值。
无论您使用下标语法还是调用 get()，您传入的键都可能不存在于映射中。如果没有键值对，它将返回 null。
- 下标语法或 put() 方法也可以修改已存在的键的值。
其他使用同"集"和"列表"。
```

println(solarSystem["Pluto"])
println(solarSystem.get("Theia"))
solarSystem.remove("Pluto")
println(solarSystem.size)

```
#### 摘要总结
数组存储的是同一类型的有序数据，且具有固定大小。
数组用于实现很多其他集合类型。
列表是可调整大小的有序集合。
集是无序集合，不能包含重复项。
映射的工作方式与集类似，用于存储指定类型的键/值对。


#### 将常用的高阶函数与集合结合使用
##### forEach()和包含lambda的字符串模板
1. 使用forEach()循环遍历列表
forEach() 函数会针对集合中的每个项分别执行一次作为形参传递的函数。其运作方式与 repeat() 函数或 for 循环类似。系统会针对第一个元素执行 lambda，然后针对第二个元素执行，以此类推，直到针对集合中的每个元素都执行过为止。
方法签名如下所示：
```

forEach(action: (T) -> Unit)

```
forEach() 接受单个操作形参，即一个 (T) -> Unit 类型的函数。
T 对应于集合包含的任何数据类型。由于 lambda 接受单个形参，因此您可以省略名称，并使用 it 来引用此形参。

2. 在字符串中嵌入表达式
如需访问属性并将其嵌入字符串，您需要一个表达式。您可以用大括号将表达式括住，使其成为字符串模板的一部分。（不可直接使用点语法来访问属性）
![alt text](CpImages/image-34.png)

lambda 表达式位于左大括号和右大括号之间。您可以访问属性、执行数学运算、调用函数等，并且系统会将 lambda 的返回值插入字符串。

##### map()
- 使用该函数可以将一个集合转换为元素数量相同的新集合。
- 使用示例如下，使用map函数时要告知其如何创建新的集合
![alt text](CpImages/image-35.png)

##### filter()
- 借助 filter() 函数，您可以创建集合的子集。
- map() 函数的结果始终生成大小相同的集合，但 filter() 生成的集合的大小却是等于或小于原始集合的。
- 与 map() 不同，生成的集合也具有相同的数据类型，
- filter() 接受单个 lambda 表达式作为形参。lambda 包含代表集合中的每个项的单个形参，并会返回 Boolean 值。
- 对于集合中的每个项：
如果 lambda 表达式的结果为 true，则表示此项包含在新集合中。
如果结果为 false，则表示此项不包含在新集合中。
![alt text](CpImages/image-36.png)

##### groupBy()
- 该函数可用于根据函数将列表转换为映射。函数的每个唯一返回值都将成为生成的映射中的键。每个键的值都是生成相应唯一返回值的集合中的项。
- 键的数据类型与传递到 groupBy() 的函数的返回类型相同。值的数据类型是原始列表中项的列表。
- 值不必与列表类型相同。
![alt text](CpImages/image-37.png)

---
扩展： 模数运算符（%）不像除号运算符（/）返回除法的运算结果，而是返回余数。
---

##### fold()
- 该函数用于从集合中生成单个值。
- fold() 函数具有两个形参：
初始值。调用函数时，系统会推断数据类型（也就是说，系统会将 0 的初始值推断为 Int）。
返回与初始值类型相同的值的 lambda 表达式。
- 此 lambda 表达式还包含两个形参：
第一个称为累加器。其数据类型与初始值相同。可将其视为累计总额。每次调用 lambda 表达式时，累加器都等于上次调用 lambda 时的返回值。
第二个形参的类型与集合中的每个元素相同。

- 与其他函数一致，系统会针对集合中的每个元素调用此 lambda 表达式
使用示例如下
![alt text](CpImages/image-38.png)

##### 补充：fold() 有时称为 reduce()。Kotlin 中的 fold() 函数的作用与 JavaScript、Swift、Python 等语言中的 reduce() 函数相同。请注意，Kotlin 还具有名称为 reduce() 的专属函数，其累加器从集合中的第一个元素开始计算，而不是从作为实参传递的初始值开始计算。
##### Kotlin 集合还具有一个适用于数字类型的 sum() 函数，以及一个高阶 sumOf() 函数。

---
##### sortedBy()
- sort() 函数可用于对元素进行排序。但不适用于有多个属性的类的对象的集合。
- 通过 sortedBy()，可以指定一个 lambda 以返回作为排序依据的属性。只要值的数据类型的排列顺序是自然的（字符串按字母顺序排序，数值按升序排序），其排序方式就会与相应类型的集合一模一样。
使用示例如下：
![alt text](CpImages/image-39.png)

#### 摘要总结
- 可以使用 forEach() 循环遍历集合中的每个元素。
- 表达式可插入字符串中。
- map() 用于为集合中的项设置格式，通常作为另一种数据类型的集合。
- filter() 可生成集合的子集。
- groupBy() 可根据函数的返回值来拆分集合。
- fold() 可将集合转换为单个值。
- sortedBy() 用于按指定属性对集合进行排序。

#### 练习：类与集合 遇到的问题和相关知识点补充
1. 在类中声明可为null的属性时，对应的?运算符应该紧跟在数据类型（String，Int，Double等）后面而不是属性名后面（这样极易导致混淆和被编译器误认为Elvis运算符）
2. 创建枚举类时，除了想要给枚举常量附加额外信息时，其他时候不需要显式声明数据类型。所有枚举类都有kotlin为其提供的一些内置方法。枚举类的创建不显示声明数据类型时，直接在大括号内声明枚举常量。
3. 创建可变列表等集合时，存储类的实例对象时需要声明其数据类型（即类的名称）
4. 使用forEach循环遍历集合输出结果能简化代码量
5. 按位置访问列表元素


- 为了在特定位置获取元素，存在函数 elementAt（）。用整数作为参数调用它，你会在给定位置得到集合元素。第一个元素的位置为0，最后一个元素是(size - 1).
- elementAt()对于不提供索引访问或静态上不提供索引访问的集合非常有用。对于List，更习惯使用索引访问算子get（）
```

val numbers = linkedSetOf("one", "two", "three", "four", "five")
println(numbers.elementAt(3))    
​
val numbersSortedSet = sortedSetOf("one", "two", "three", "four")
println(numbersSortedSet.elementAt(0)) // elements are stored in the ascending order

```
- 还有一些有用的别名用于检索集合的第一个和最后一个元素：first（） 和 last（）。
```

val numbers = listOf("one", "two", "three", "four", "five")
println(numbers.first())    
println(numbers.last())    

```
为避免在检索不存在位置的元素时出现异常，请使用以下安全的elementAt()变体：
- 当指定位置超出集合边界时，elementAtOrNull（） 返回 null。
- elementAtOrElse（） 还会使用一个 lambda 函数，将参数映射到 集合元素类型的实例。当以界外位置被调用时，返回λ对该值的结果。IntelementAtOrElse()
```

val numbers = listOf("one", "two", "three", "four", "five")
println(numbers.elementAtOrNull(5))
println(numbers.elementAtOrElse(5) { index -> "The value for index $index is undefined"})

```
6. 扩展属性
在不改动类的源码时，需要增加一个新的属性或方法时，可以使用扩展属性，对其他人无害，向前兼容。声明扩展属性和方法时需要在主函数外部声明，且扩展属性为get-only,不能存储数据，只能使用get方法来读取对应的值。
使用示例：
```

// 原写法
val durationOfEvent = if (events[0].durationInMinutes < 60) {
        "short"
    } else {
        "long"
    }
println("Duration of first event of the day: $durationOfEvent")

//扩展属性写法
 val Event.durationOfEvent:String 
        get() = if(this.durationInMinutes < 60){
            "short"
        }else{
            "long"
        }

```
---

#### 构建可滚动列表
##### 向应用添加列表
- 在Compose中Card可组合项是一种在单个容器中显示内容和操作的 Surface。
- 使用 LazyColumn 可组合项创建可滚动列表。LazyColumn 和 Column 之间的区别在于，当要显示的项数量较少时，应使用 Column，因为 Compose 会一次性加载所有项。Column 只能保存预定义或固定数量的可组合项。LazyColumn 可以按需添加内容，因此非常适合较长的列表，尤其是当列表长度未知时。LazyColumn 还提供默认滚动行为，无需添加其他代码。

- items() 方法用于向 LazyColumn 添加项。此方法对该可组合项有些许独特，对于大多数可组合项来说并不常见。（因为为了支持懒加载所以不能直接在其中编写普通的COmposeable函数，必须通过特定的作用域方法来添加内容）
- items是LazyColumn扩展出来的一个高阶函数，也能接受一个列表，并使用lambda表达式对列表里的每一个元素进行循环遍历。
使用示例：
```

import androidx.compose.foundation.lazy.LazyColumn
import androidx.compose.foundation.lazy.items
import androidx.compose.material3.Text
import androidx.compose.runtime.Composable

@Composable
fun SimpleNameList(names: List<String>) {
    LazyColumn {
        // items 遍历 names 列表，并将当前项命名为 name
        items(names) { name ->
            Text(text = "你好，$name！")
        }
    }
}

```
items核心作用是：遍历给定的数据集合（List 或 Array），并将每个数据项自动映射到到其后的lambda语句（多是用于滚动列表）中的可组合项。

新补充：items方法有多个属性，现补充一种
使用key参数（使用原因：当列表发生删除，插入，重新排序，不指定key是，compose会默认按位置进行重组，会导致不必要的重绘，浪费性能，且存在丢失单个卡片内部的状态，如输入框内容，勾选状态）
使用示例：
```

data class Task(val id: String, val title: String)

@Composable
fun TaskList(tasks: List<Task>) {
    LazyColumn {
        items(
            items = tasks,
            // 指定使用 Task 的唯一 id 作为 key（类似 Vue/React 中的 key）
            key = { task -> task.id } 
        ) { task ->
            TaskItemCard(task = task)
        }
    }
}

```
##### 摘要总结
使用 Card 可组合项创建列表项。
修改 Card 可组合项中包含的界面。
使用 LazyColumn 可组合项创建可滚动列表。
使用自定义列表项构建列表。


#### 更改应用图标
为了避免应用图标模糊不清，请务必针对每个密度级别（mdpi、hdpi、xhdpi 等）提供不同的图标位图图片。请注意，设备屏幕密度不会刚好是 160 dpi、240 dpi、320 dpi 等。Android 会根据设备的屏幕密度，以最接近的较大密度级别选择资源，然后将其缩小。

##### 前景图层和背景图层
- 前景图层会叠加在背景图层上。系统会在其上再叠加一个蒙版（在此例中为圆形蒙版），这样就产生了一个圆形应用图标。

##### 自适应图标
矢量可绘制对象是 Android 平台的矢量图形实现，可在移动设备上展现灵活性。您可以使用 XML 并利用这些可能的元素对其进行定义。您只需要定义一次图片，而不必针对所有密度级别提供各种版本的位图资源。这样可以减少应用的大小，并使其更易于维护。

**补充：**
在选择使用矢量可绘制对象还是位图图片时，需要进行权衡。例如，对于图标来说，矢量可绘制对象是理想之选，因为它们由简单的形状组成；而对于照片，却很难用一系列形状来描述。在这种情况下，使用位图资源会更加有效。


更改应用图标的完整步骤手册
🛠️步骤 1：打开 Image Asset 工具
在 Android Studio 的左侧项目目录中，右键点击 res 目录（或 mipmap 目录）。
在弹出的菜单中选择：New ──► Image Asset。
🛠️ 步骤 2：配置前景层 (Foreground Layer)
在弹出的配置窗口中：
Icon Type：确保选择为 Launcher Icons (Adaptive and Legacy)。
Name：保持默认的 ic_launcher（这样会自动覆盖旧图标，无需修改配置文件）。
切换到 Foreground Layer 标签页：
Asset Type：选择 Image（如果您准备了图片）或 Clip Art（使用系统内置小图标）。
Path：点击文件夹图标，选择您存放在电脑上的新图标路径（推荐使用-透明背景的 .png 或 .svg 矢量图）。
Scaling (缩放)：拖动下方 Resize 的进度条。
⚠️ 关键操作：观察预览框中的黑色圆形安全圈，确保您的核心 logo 完全缩放在黑色安全圈内部，不要超出边界。
🛠️ 步骤 3：配置背景层 (Background Layer)
切换到 Background Layer 标签页：
Asset Type：如果您的背景是纯色，选择 Color；如果是有图案的图片，选择 Image。
Color：如果是纯色，点击颜色方块，输入或选择您想要的底色（例如：#FFFFFF 白色或您品牌的标志色）。
🛠️ 步骤 4：确认并生成
切换到 Legacy 标签页，确保传统旧版本圆角、圆形图标已勾选（系统会自动根据前两步帮您生成兼容旧系统的图标）。
点击右下角的 Next。
此时窗口会展示即将生成并覆盖的文件路径（均为红色显示，表示覆盖）。
点击 Finish。Android Studio 会自动在各大 mipmap 分辨率目录下生成对应的自适应图标文件。


##### 内容摘要：
将应用图标文件放到 mipmap 资源目录中。
针对各个密度级别（mdpi、hdpi、xhdpi、xxhdpi、xxxhdpi）提供不同版本的应用图标位图图片，以便向后兼容旧版 Android。
向资源目录添加资源限定符，以指定应在具有特定配置的设备上使用的资源（v24 或 v26）。
矢量可绘制对象是 Android 平台的矢量图形实现。它们使用 XML 以一组点、线条和曲线以及相关颜色信息的形式进行定义。矢量可绘制对象可针对任何密度进行缩放，而不会降低图片质量。
API 级别为 26 的 Android 平台中引入了自适应图标。它们由符合特定要求的前景和背景图层组成，因此您的应用图标在采用不同 OEM 蒙版的各种设备上都能呈现出较高的质量。
使用 Android Studio 中的 Image Asset Studio 为您的应用创建旧版图标和自适应图标。

---

### 构建精美应用
#### 使用compose实现 Material 主题设置
##### 添加颜色
- 在 Android 系统中，颜色用十六进制颜色值表示。十六进制颜色代码以井号 (#) 字符开头，后跟六个字母和/或数字（代表该颜色的红色、绿色和蓝色 [RGB] 分量）。前两个字母/数字表示红色，后面的两个表示绿色，最后两个表示蓝色。
- 颜色还可以包含 Alpha 值（字母和/或数字），用于表示颜色的透明度（#00 表示不透明度为 0% [完全透明]，#FF 表示不透明度为 100% [完全不透明]）。若添加 alpha 值，则该值为井号 (#) 字符后的十六进制颜色代码的前两个字符。如果未添加 alpha 值，系统会假定它是 #FF，即 100% 不透明（完全不透明）。

1. 颜色映射
Material 组件会自动映射到颜色槽。整个界面中的其他关键组件（例如悬浮操作按钮）也默认为主色。也就是说，您无需为组件明确分配颜色；当您在应用中设置颜色主题时，它会自动映射到颜色槽。您可以通过在代码中明确设置颜色来覆盖此设置。

2. Dimens文件
使用dimens.xml文件来统一存储尺寸值方便管理和更改
![alt text](CpImages/image-40.png)

3. 动态配色
![alt text](CpImages/image-41.png)

##### 添加形状
许多形状都是使用 RoundedCornerShape 定义的，它所描述的是圆角矩形。

1. 图片设置为圆形
RoundedCornerShape()

- 可单独设置四个角的圆角半径
```

RoundedCornerShape(
    topStart: CornerSize,
    topEnd: CornerSize,
    bottomEnd: CornerSize,
    bottomStart: CornerSize
)

```
![alt text](CpImages/image-43.png)

##### 注：如上使用样例可能会导致部分图片侧边被截断。可通过添加Image组件的ContentScale 和 Crop 属性来根据显示大小来裁剪图片。

2. 向列表项添加形状
Card 是可以包含一个可组合项并包含装饰选项的 Surface，可通过边框、形状等添加装饰。
```

medium = RoundedCornerShape(bottomStart = 16.dp, topEnd = 16.dp)

```
##### 添加排版
**Material Design 字型比例**
字型比例是一系列字体样式的选择，可在应用中使用，确保样式既灵活又一致。Material Design 字型比例包含字型系统支持的 15 种字体样式。命名和分组已简化为：显示、大标题、标题、正文和标签，每个都有大号、中号和小号。包含可重复使用的文本类别，每个类别都有预期的应用和含义。

![alt text](CpImages/image-44.png)

**字体**
向应用添加字体之前，您需要添加一个字体目录。
在 Android Studio 的项目视图中，右键点击 res 文件夹。
依次选择 New > Android Resource Directory。
将目录命名为 font，将资源类型设为 font，然后点击 OK。
然后打开该资源目录，向其中导入准备好的下载的字体资源的ttf格式文件（ttf 代表 TrueType 字体，即字体文件的格式）

具体使用时需要初始化对应字体
方法是将其设为 FontFamily 并使用字体文件 montserrat_regular 传入 Font。如需传入对应字体的粗体和斜体版本，还需要将对应的粗体版本的字体文件关联到FontWeight.Bold之类的。
```

import androidx.compose.ui.text.font.FontWeight

val AbrilFatface = FontFamily(
   Font(R.font.abril_fatface_regular)
)

val Montserrat = FontFamily(
   Font(R.font.montserrat_regular),
   Font(R.font.montserrat_bold, FontWeight.Bold)
)

```
**向应用文本添加排版**
在对应的文本处添加style属性，设置对应的样式
```

@Composable
fun DogInformation(
   @StringRes dogName: Int,
   dogAge: Int,
   modifier: Modifier = Modifier
) {
   Column(modifier = modifier) {
       Text(
           text = stringResource(dogName),
           style = MaterialTheme.typography.displayMedium,
           modifier = Modifier.padding(top = dimensionResource(id = R.dimen.padding_small))
       )
       Text(
           text = stringResource(R.string.years_old, dogAge),
           style = MaterialTheme.typography.bodyLarge
       )
   }
}

```
##### 添加顶部栏
Scaffold 是一种布局，可为各种组件和屏幕元素（如 Image、Row 或 Column）提供槽。Scaffold 还为 TopAppBar 提供了槽。
- TopAppBar 有四种不同的类型：居中、小、中和大。

Scaffold 支持 contentWindowInsets 参数，该参数有助于为 Scaffold 内容指定边衬区。WindowInsets 是屏幕上应用可与系统界面相交的部分，应通过 PaddingValues 参数将其传递给内容槽。

CenterAlignedTopAppBar() 是 Jetpack Compose Material 3 提供的一个顶部应用栏组件，特点是 标题居中显示，适合界面中只有一个主要操作或需要视觉平衡的场景。
它通常包含：
◦ title：标题内容（文本或自定义 Composable）
◦ navigationIcon：导航按钮（如返回箭头）
◦ actions：右侧操作按钮（如搜索、菜单）
◦ scrollBehavior：与滚动内容联动的动画行为
```

import androidx.compose.material3.*
import androidx.compose.runtime.Composable
import androidx.compose.ui.graphics.Color

@OptIn(ExperimentalMaterial3Api::class)
@Composable
fun MyCenterAlignedTopAppBar() {
    CenterAlignedTopAppBar(
        title = { Text("主页") },
        navigationIcon = {
            IconButton(onClick = { /* 返回操作 */ }) {
                Icon(Icons.Default.ArrowBack, contentDescription = "返回")
            }
        },
        actions = {
            IconButton(onClick = { /* 搜索操作 */ }) {
                Icon(Icons.Default.Search, contentDescription = "搜索")
            }
        },
        colors = TopAppBarDefaults.centerAlignedTopAppBarColors(
            containerColor = Color(0xFF6200EE),
            titleContentColor = Color.White
        )
    )
}

```
- 如果页面需要多个操作按钮或可折叠效果，可以考虑 MediumTopAppBar 或 LargeTopAppBar。
搭配 TopAppBarDefaults.exitUntilCollapsedScrollBehavior() 可实现随内容滚动的收缩动画。

#### 摘要
借助 Material 主题设置，您可以依据关于自定义颜色、排版和形状的指南，在应用中使用 Material Design。
主题是在 Theme.kt 文件中通过名为 [your app name]+Theme() 的可组合项定义的（在此应用中是 WoofTheme()）。在该函数内，MaterialTheme 对象用于设置应用的 color、typography、shapes 和 content。
Color.kt 用于列出您在应用中使用的颜色。然后，在 Theme.kt 中，将 LightColorPalette 和 DarkColorPalette 中的颜色分配给特定槽。并非所有槽都需要分配。
您的应用可以选择启用 Force Dark，这意味着系统会为您实现深色主题。不过，如果您实现深色主题，可为用户提供更好的体验，以便您能够完全控制应用主题。
Shape.kt 用于定义应用形状。形状尺寸有三种（小、中、大），您可以指定角的圆角程度。
形状能够引导用户注意力、区别组件、传达状态以及呈现品牌风格。
Type.kt 用于初始化字体并为 Material Design 字型比例分配 fontFamily、fontWeight 和 fontSize。
Material Design 字型比例包含一系列对比鲜明的样式，可支持您的应用及其内容的需求。字型比例是字型系统支持的 15 种样式的组合。



#### 使用Jetpack Compose添加简单的动画
##### 添加Gradle依赖项
需向您的项目添加依赖项，请在模块的 build.gradle.kts 文件的 dependencies 代码块中指定依赖项配置
在指定后需要进行导入或更新库（点击Sync按钮进行操作）

##### 添加展开图标
Modifier.weight() 会根据界面元素相对于其加权同级元素（相应行或列中的其他子元素）的权重，按比例设置界面元素的宽度和高度。
系统没有为子级可组合项分配权重（权重为可选形参），那么子级可组合项的高度/宽度将默认为封装内容（封装界面元素中的内容）。

Kotlin 中的浮点值为十进制数，以在数字末尾附上 f 或 F 表示。

##### 点击按钮显示或隐藏
1. 逻辑 NOT 运算符 ( ! ) 会返回 Boolean 表达式的否定值。

2. 点击 Design 窗格右上角的 Interactive Mode 按钮可在交互模式下启动预览（可用于测试对应的事件）（但最终仍然需要在对应的设备上进行测试来避免其他问题）

##### 添加动画
弹簧动画是一种基于物理特性的动画，依靠弹簧弹力来驱动。使用弹簧动画时，移动的值和速度是根据应用的弹簧弹力计算得出的。

实现动画效果：
```

import androidx.compose.animation.core.Spring
import androidx.compose.animation.core.spring

Column(
   modifier = Modifier
       .animateContentSize(
           animationSpec = spring(
               dampingRatio = Spring.DampingRatioNoBouncy,
               stiffness = Spring.StiffnessMedium
           )
       )
)

```
- animationSpec 形参后添加对应的动画类型，示例中使用的是弹簧动画spring
- spring其对应的参数是 阻尼比和刚度

##### 使用其他动画
animate*AsState
- animate*AsState() 函数是 Compose 中最简单的 Animation API 之一，用于为单个值添加动画效果。您只需提供结束值（或目标值），该 API 就会从当前值开始向指定结束值播放动画。
- Compose 为 Float、Color、Dp、Size、Offset 和 Int 等提供了 animate*AsState() 函数。您可以使用接受通用类型的 animateValueAsState() 轻松添加对其他数据类型的支持。


#### 测试无障碍功能
创建新应用时以及为现有应用添加新功能时，请务必注意无障碍功能。通过集成无障碍功能和服务，您可以提高应用的易用性，尤其是对于残障用户来说。


#### 练习题相关知识内容补充
1. 资源ID的属性最好是Int类型（在创建数据类、在类中定义属性引用对应的资源时等情况需要注意）。
原因如下：
①导入资源后，android的后台编译器会自动扫描，并为其分配一个独一无二的 32 位十六进制十六进制数字（类身份证号）
②对应的号码会保存在一个自动生成的名为R的类的文件中。所以在写下R.string.<字符串资源名称>和R.drawable.<图像等资源名称> 时实际引用的时对应的ID（整数Int类型）
③使用其他类型会导致如下问题：
    无法做多语言适配
    内存泄漏和卡顿

2. 数据类不强制要求和kotlin文件名保持一致。只是符合规范且方便维护。
①规范 1：如果文件内只有一个核心类 → 强烈建议同名
②规范 2：如果有多个高相关性的极小数据类 → 可以写在同一个文件里    

3. 存放静态数据源时，使用object（对象/单例）
单例使用示例：
![alt text](CpImages/image-45.png)

4. 圆括号和花括号的使用注意事项 
①圆括号 ()：负责**传参**。
在定义类时：() 代表构造函数（告诉系统：创建我时需要传入什么数据）。
在创建对象（实例化）时：() 代表调用构造函数（把具体的数据传进去，真正制造出一个对象）。
②花括号 {}：负责**声明内部成员**。
无论是 class 还是 object，它们都需要用 {} 来包围它们的类体/对象体。在这个花括号内部，我们可以写变量（属性）和函数（方法）。
③定义普通类/数据类时：class MyClass(...) { ... }
(...) 声明构造函数（要传什么）；{...} 声明内部成员。
定义单例对象时：object MyObject { ... }
不能写 (...)，因为不能手动传参创建它；只需用 {...} 声明内部成员。
制造（实例化）一个具体对象时：val obj = MyClass(...)
必须用 (...)，代表把具体的数据塞进模具里，制造出实体。

5. 顶部应用栏

①在Material 3规范中，官方提供了四种不同视觉样式的顶部应用栏：

|组件名称 | 视觉特点 | 常见应用场景 |
| :--- | :--- | :--- |
|TopAppBar    |标题靠左，小尺寸。    |最普通的二级子页面。|
|CenterAlignedTopAppBar    |标题在正中间，小尺寸。    |应用的主入口页面。|
|MediumTopAppBar    |标题较大偏左，向下滚动时可折叠变小。    |个人中心页、中等信息密度的列表页。|
|LargeTopAppBar    |标题极大偏左，向下滚动时可折叠变小。    |视觉冲击力强的大图/详情页（类似微博、网易云音乐歌手页）。|

②核心结构与关键参数解析
所有的 Material 3 顶部应用栏都遵循同一个标准的结构设计：
[ 1. navigationIcon (左插槽) ][ 2. title (中/偏左插槽) ][ 3. actions (右插槽组) ]

title：接收一个 Composable 函数（通常是一个 Text），用于显示页面的标题。
navigationIcon：左侧的导航插槽。通常放入一个 IconButton，包含返回箭头（Icons.Default.ArrowBack）或菜单图标。
actions：右侧的操作按钮插槽（接收 RowScope）。可以并排放入多个 IconButton（如搜索、分享、设置按钮）。
colors：用于配置标题栏的颜色背景和文字颜色。
scrollBehavior（进阶）：用于控制列表向上滚动时，标题栏如何收缩或隐藏。

③注意事项：
- 必须在 Scaffold 中使用，并应用 innerPadding [5]
不要直接将 TopAppBar 和您的列表放在一个普通的 Column 里。必须使用 Scaffold 容器：
原因：Scaffold 会精确测量 TopAppBar 的高度 [5]，并通过大括号内的 innerPadding 传出来 [5]。
后果：如果在子组件里漏掉了 .padding(innerPadding) [5]，列表的最顶部内容就会直接钻到标题栏下方，发生惨烈的遮挡重叠。
- 实验性 API 注解处理
androidx.compose.material3 的四大应用栏及其配套方法，目前都是实验性的。
做法：必须在使用了它们的函数上方，显式添加 @OptIn(ExperimentalMaterial3Api::class) 注解。
- 无障碍设计（contentDescription）
在顶部栏的 IconButton 内部：
不要为了省事把 contentDescription 填为 null（除了纯装饰性的无意义图标）。
应该填入 "返回"、"搜索"、"分享" 等无障碍描述。因为视障人士依赖屏幕阅读器，当他们摸到这些按钮时，系统需要朗读这些描述告诉他们按钮的作用。

④顶部应用栏（Top App Bar）与 Scaffold 的联动深层逻辑
在 setContent 中，不能直接把 TopAppBar 和 LazyColumn 堆在一个 Column 布局里，而必须要用 Scaffold，出于如下考量：
- 边缘穿透与安全测量（Edge-to-Edge）
在您的 MainActivity 中，调用了 enableEdgeToEdge()（全面屏边缘穿透）：
  1. 这意味着您的应用会直接“钻到”手机最顶部的状态栏（显示时间、电量的区域）和最底部的系统导航栏下方绘制。

  2. 如果我们不用 Scaffold，顶部的 TopAppBar 会直接和手机状态栏的文字、前置摄像头挖孔重叠，导致无法阅读。

- CenterAlignedTopAppBar 的自我防护：
CenterAlignedTopAppBar 在设计时，内部会自动向系统查询“状态栏占用了多少高度”，然后在自己内部的顶部加上同等高度的安全空白（WindowInsets），防止其标题文本（app_name）被挖孔或电量图标遮挡。

- Scaffold 的高度广播机制
  1. Scaffold 作为一个“大管家”，首先会将 CenterAlignedTopAppBar 的总物理高度测量出来。
  2. 它通过 Lambda 参数中的 innerPadding，将这个测量出的高度“广播”给大括号内部的组件。
  3. 我们在 FitnessDaysList 的修饰符中链式追加了 .padding(innerPadding)。这行代码告诉滚动列表：
“请自动在顶部留出与标题栏完全相等的高度，然后再开始显示您的第一张卡片。”
这样，即使列表向上滚动，卡片也可以平滑地钻入半透明标题栏的下方，同时在初始状态下又绝对不会产生重叠遮挡。

⑤ Compose 动画（Animation）的驱动逻辑
在 Column 的修饰符中加上一行 .animateContentSize(...)，卡片就能产生平滑的伸缩效果，而不需要我们手写过渡动画
- 尺寸变化拦截机制（LayoutModifier）
.animateContentSize() 是一个 布局修饰符（LayoutModifier）。在 Compose 的渲染管线中，它处于 测量（Measure） 阶段：
  1. 当 expanded 状态从 false 变为 true 时，Text(text = ...descRes) 组件被临时添加进了组件树。
  2. Column 会立刻在后台重新测量自己：
    未展开时，高度是 150dp。
    加入新文字后，目标高度是 220dp。
  3. 如果没有加动画：在下一帧中，Column 的高度会瞬间从 150dp 跳变到 220dp（画面产生生硬的闪烁和跳跃）。
  4. 加了 animateContentSize() 之后：它会在中间拦截这次突变。它对系统说：“我知道新的目标高度是 220dp，但请不要立刻跳过去。我将在接下来的每一帧中，利用弹簧公式，将高度逐步设定为 151dp、153dp、158dp... 最终平滑过渡到 220dp。”
- 弹簧物理引擎（Spring）
您在代码中使用的 spring(...) 属于物理拟真引擎：
dampingRatio = Spring.DampingRatioNoBouncy：设置弹簧的阻尼系数为“无弹性（不回弹）”。这保证了卡片高度到达终点后，会稳稳地停住，而不会像橡皮筋一样上下抖动。
stiffness = Spring.StiffnessMedium：设置刚度为“中等”。它决定了卡片展开的速度，中等刚度能给用户带来最自然、舒适的视觉物理反馈 [1]。

⑥ ! 运算符的逻辑反转
大括号内部的 expanded = !expanded 是标准的布尔值开关逻辑。
- ! 是**逻辑非（Logical NOT）**运算符。
- 如果当前 expanded 是 false（收起状态），!false 就会变为 true，并赋值回 expanded（触发重组，卡片展开）。
- 再次点击时，!true 变为 false，赋值回 expanded（触发重组，卡片收起）。

**待学习的进阶内容**
将顶部栏与列表滚动绑定



## 第四部分：导航与应用架构
### 架构组件
#### Activity生命周期的阶段
activity 生命周期由 activity 可能会经历的不同状态组成：从 activity 首次初始化一直到销毁，在销毁时，操作系统 (OS) 将收回其内存。

activity 在其整个生命周期内可以在不同状态之间来回切换，而不是仅向一个方向移动。
![alt text](CpImages/image-42.png)

- onRestart() 方法上的星号表示，每次状态在 Created 和 Started 之间转换时，系统都不会调用此方法。仅当调用 onStop() 并且随后重启 activity 时，系统才会调用此方法。

替换 onCreate() 方法时，您必须调用父类实现来完成 activity 的创建，因此您必须立即调用 super.onCreate()。这也适用于其他生命周期回调方法。

---
```

Log.d(TAG, "onCreate Called")

```
**Log指令有三个重点**
1. 日志消息的优先级，即消息的重要性。
Log.v() 会记录详细消息。Log.d() 方法会写入调试消息。Log 类中的其他方法包括 Log.i()（表示信息性消息）、Log.w()（表示警告）和Log.e()（表示错误消息）。
2. 日志tag（第一个参数），该标签是一个字符串，方便在Logcat中找到对应的日志消息。且该标签通常是类的名称
3. 实际的日志消息称为msg（第二个参数），是一个简短的字符串
---


onCreate() 和 onDestroy() 在单个 activity 实例的生命周期内只会调用一次：onCreate() 用于首次初始化应用，onDestroy() 用于作废、关闭或销毁 activity 可能一直在使用的对象，使其不会继续使用资源（如内存）。

##### 探索配置变更
当设备的状态发生了根本性改变，以至于系统解决改变的最简单方式就是完全关闭并重建 activity 时，就会发生配置变更。
配置变更会导致系统调用 onDestroy()

不对数据进行观察和保护时，设备旋转屏幕会导致数据丢失重置等情况

##### 可组合项的生命周期
应用的界面最初是通过在名称为 Composition 的进程中运行可组合函数而构建的。

当应用的状态发生更改时，系统会安排重组。重组是指 Compose 重新执行状态可能已发生变化的可组合函数，并创建更新后的界面。系统会更新 Composition 以反映这些更改。

创建或更新 Composition 的唯一方法是通过其初始组合和后续重组。

可组合函数有自己的生命周期，并且其生命周期独立于 activity 生命周期。其生命周期由多个事件组成：进入 Composition，重组 0 次或多次，然后退出 Composition。

##### 在配置变量期间使用 rememberSaveable 保存值
为了让 Compose 在配置更改期间保留状态，您必须使用 rememberSaveable。
```

var revenue by remember { mutableStateOf(0) }
...
var currentDessertImageId by remember {
    mutableStateOf(desserts[currentDessertIndex].imageId)
}

```

```

var revenue by rememberSaveable { mutableStateOf(0) }
...
var currentDessertImageId by rememberSaveable {
    mutableStateOf(desserts[currentDessertIndex].imageId)
}

```
#### 摘要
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



#### Compose中的ViewModel和状态

##### 文本字段
OutlinedTextField 可组合函数类似于在之前的 Codelab 中应用所使用的 TextField 可组合函数。
文本字段有两种类型：
已填充文本字段（TextField）
框状文本字段（OutlinedTextField）
框状文本字段的强调效果在视觉上要弱于已填充文本字段。当在表单等有许多文本字段放在一处的位置使用框状文本字段时，其相对较弱的强调效果有助于简化布局。

##### 应用架构
应用架构提供了在应用中的类之间分配责任时应遵循的准则。
常用的应用架构包括：分离关注点和通过模型驱动界面

分离关注点指：应将应用分为函数类，每个类都有各自的责任。
通过模型驱动界面指：应该通过模型驱动界面，最好是通过持久性模型。模型是负责处理应用数据的组件。它们独立于应用中的界面元素和应用组件，因此不受应用的生命周期以及相关的关注点的影响。

常用的应用架构：
每个应用至少有界面层（在屏幕上显示应用数据但独立于数据的层。）和数据层（用于存储、检索和提供应用数据的层。）两个层。可以在此之外添加一个网域层，用来简化和重复使用界面层和数据层次之间的交互。

##### 界面层：
每当数据因用户互动（例如按了某个按钮）而发生变化时，界面都应随之更新，以反映这些变化。界面层由以下组件组成：
- 界面元素：用于在屏幕上呈现数据的组件。
- 状态容器：用于保存数据、向界面提供数据以及处理应用逻辑的组件。状态容器的一个示例为 ViewModel。

ViewModel：
- ViewModel 组件用于存储和公开界面所使用的状态。界面状态是经过 ViewModel 转换的应用数据
- ViewModel 可让您的应用遵循通过模型驱动界面的架构原则。

ViewModel 会存储应用相关的数据，这些数据不会在 Android 框架销毁并重新创建 activity 时销毁。与 activity 实例不同，ViewModel 对象不会被销毁。应用会在配置更改期间自动保留 ViewModel 对象，以便它们存储的数据在重组后立即可用。

如需在应用中实现 ViewModel，请扩展架构组件库中提供的 ViewModel 类，并将应用数据存储在该类中。

##### 添加ViewModel
1. StateFlow
StateFlow 是一个数据容器式可观察数据流，可发出当前状态更新和新状态更新。其 value 属性反映了当前状态值。如需更新状态并将其发送到数据流，请为 MutableStateFlow 类的 value 属性分配一个新值。

适用于必须维护可观察的不可变状态的类。


2. 后备属性
使用后备属性，可以从 getter 返回确切对象之外的某些其他内容。

![alt text](CpImages/image-46.png)

_uistate和uistate变量命名是随意的，不一定要是这个，且前加下划线来区分私有还是共有只是一种命名约定，可以用其他形式。

##### 构建Compose界面
在 Compose 中，更新界面的唯一方式是更改应用的状态。您可以控制的是界面状态。每当界面的状态发生变化时，Compose 都会重新创建界面树中已更改的部分。可组合函数可以接受状态并公开事件。

1. 单向数据流
单向数据流 (UDF) 是一种设计模式，在该模式下，状态向下流动，事件向上流动。
![alt text](CpImages/image-47.png)

使用单向数据流模式会产生如下影响：
    ViewModel 会存储并公开界面所使用的状态。
    界面状态是经过 ViewModel 转换的应用数据。
    界面会向 ViewModel 发送用户事件通知。
    ViewModel 会处理用户操作并更新状态。
    更新后的状态将反馈给界面以进行呈现。
    系统会对导致状态更改的所有事件重复此流程。

2. equals（）方法
大致的语法示例：   
equals(参数，ignoreCase = true/false)
是string类型自带的方法，调用方式示例如下：
```

userGuess.equals(currentWord, ignoreCase = true)

```
3. copy（）方法
copy() 方法注意事项：使用 copy() 函数复制对象，您可以更改对象的部分属性，同时保持其余属性不变。
示例：
val jack = User(name = "Jack", age = 1)
val olderJack = jack.copy(age = 2)

4. inc()方法
该方法对应的是自增运算符 ++ ，用途是返回原值加1后的结果(但此时原变量的值不变)。inc方法是kotlin中数据类型内置的运算符函数，支持在自定义类中进行运算符重载。
示例使用语法：val b = a.inc()

5. StringResource（）相关用法
①定义与基本应用：通过 <string>标签定义文本，使用name属性作为唯一标识。
②动态内容格式化（占位符）：字符串中包含需要动态替换的内容是，应当使用位置化占位符,而不是在代码中拼接字符串。
##### 剩下的用法和对应的示例待补充


#### 为ViewModel编写单元测试
在应用中使用对应的库需要配置对应的依赖项。在源代码中使用
对应的库，android会帮助将其添加至生成的apk文件。但不推荐将单元测试代码并嵌入到APK文件，测试代码所需的依赖项也是如此，因为这不会添加用户会使用的功能，还会影响对应的APK文件大小。

所以可以使用testImplementation配置，表明仅适用于本地测试代码，而非应用代码。

##### 每个 Android 应用都会经过编译并打包到一个文件中，即所谓的应用软件包 (APK)，该文件包含应用的所有代码、资源、资产和清单文件。为方便起见，应用软件包文件通常称为 APK，其扩展名为 .apk。搭载 Android 的设备使用此文件安装应用。

##### Compose 物料清单 (BoM)
使用 Compose 物料清单 (BoM) 管理 Compose 库版本。借助 BoM，您只需指定 BoM 的版本，即可管理所有 Compose 库版本。

![alt text](CpImages/image-48.png)


##### 测试策略
在最基本的层面上，您可以将测试分类为三种场景：成功路径、错误路径和边界情况。

1. 成功路径：成功路径测试（也称为理想路径测试）侧重于测试正向流的功能。正向流是指不存在任何异常或错误情况的流。与错误路径和边界情况场景相比，创建成功路径场景的详尽列表是很容易的，因为它们关注的是应用的预期行为。
2. 错误路径测试侧重于测试负向流的功能，即检查应用如何响应错误情况或无效用户输入。确定所有可能的错误流是一项极具挑战性的任务，因为如果未实现预期行为，则会有许多可能的结果。
3. 边界情况侧重于测试应用中的边界条件。在 Unscramble 应用中，边界会检查应用加载时的界面状态，以及用户达到单词数量上限后的界面状态。

**创建测试时要具有以下四个属性**：
1. 有针对性：测试应侧重于某个单元，例如一段代码，通常是某个类或方法。测试应有针对性并侧重于验证单段代码的正确性，而不是同时验证多段代码。
2. 易于理解：当您阅读代码时，代码应当简单且易于理解。开发者应当能够立即一目了然地了解测试背后的意图。
3. 确定性：应保持一致的通过或失败结果。如果您运行测试多次且没有更改任何代码，测试应得到相同的结果。测试应避免不可靠性，也就是在未修改代码的情况下，不得在一个实例中测试失败，而在另一个实例中测试通过。
4. 独立性：测试不需要任何人为互动或设置，即可独立运行。

##### 代码覆盖率
右击测试文件（kt文件）的 Run '测试文件名称' with Coverage，然后可以在右侧点开查看对应的组成应用的类、方法和代码的测试覆盖率。
同时可以点开对应的软件包来查看对应的文件中类，方法和代码的覆盖率。
且打开被测试的kt文件，在对应代码的左侧会使用淡绿色标记已覆盖，粉红色标记为未覆盖。
可用于查看哪些类和方法未被测试，而不要用于衡量相关代码的质量。


#### 疑问和解答：使用rememberSaveable即可实现在配置变更期间实现数据的保存和状态，UI的更新，那为什么还要使用StateFlow和ViewModel来保存数据。

解答：
1. 后者适用于复杂的业务数据，跨组件共享，需要与网络请求，数据库等逻辑层交互的数据，遵循单一数据流，否则将状态写在UI层中不方便维护和测试。
2. 前者只能保存简单的可序列化数据（Int，String，Boolean等），如果状态是包含几十个字段的复杂业务对象，包含几千条数据的列表，或者是一个网络请求返回的复杂对象图，强行写进UI层会导致性能开销剧增。后者可以安全持有任何类型的复杂数据。
3. 前者只是存储数据，没有处理业务逻辑的能力，后者的VieModel拥有完整的生命周期，可以配合StateFlow处理复杂的异步数据流。
4. 前者容易被意外修改而后者保证了完善的封装，外部只能观察而无法篡改状态。

<br><br>

### Compose中的Navigation
#### 使用Compose实现多屏幕导航
##### 定义路线并创建NavHostController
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
![alt text](CpImages/image-49.png)

navController：NavHostController 类的实例。您可以使用此对象在屏幕之间导航，例如，通过调用 navigate() 方法导航到另一个目标页面。您可以通过从可组合函数调用 rememberNavController() 来获取 NavHostController。

startDestination：此字符串路线用于定义应用首次显示 NavHost 时默认显示的目标页面。对于 Cupcake 应用，这应该是 Start 路线。

##### NavHostController 是 NavController 类的子类，可提供与 NavHost 可组合项搭配使用的额外功能。
<br><br>

**在NavHost中处理路线**
与其他可组合项一样，NavHost 接受函数类型作为其内容。
![alt text](CpImages/image-50.png)

在 NavHost 的内容函数中，调用 composable() 函数。composable() 函数有两个必需参数。
1. route：与路线名称对应的字符串。这可以是任何唯一的字符串。您将使用 CupcakeScreen 枚举的常量的名称属性。
2. content：您可以在此处调用要为特定路线显示的可组合项。

**composable() 函数是 NavGraphBuilder 的扩展函数。**
语法示例如下：
![alt text](CpImages/image-51.png)
<br><br>


##### Context 是一个抽象类，其实现由 Android 系统提供。它允许访问应用专用资源和类，以及向上调用应用级别的操作（例如启动 activity 等）。
使用代码示例：
```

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
**这一部分的“val context = LocalContext.current” 的作用是？：**
核心作用是：获取当前 Android 系统的“上下文对象（Context）”，以便用它去读取存放在 strings.xml 里的文本资源。

##### 其在上述示例代码中服务的对象是“options = DataSource.flavors.map { id -> context.resources.getString(id) }”这一行代码，具体内容如下：

这里发生了一次数据类型的强制转换，context 在其中扮演了“翻译官”的角色：
- 数据源的类型 (DataSource.flavors)：
里面存储的是 List<Int>（资源 ID 列表），例如：listOf(R.string.vanilla, R.string.chocolate, ...)。

- 目标组件要求的类型 (options)：
SelectOptionScreen 的 options 参数需要接收的是 List<String>（真实的文本字符串列表），例如：["香草", "巧克力", ...]。

- 转换逻辑：
必须使用 .map { ... } 遍历每一个资源 ID，并调用系统的 context.resources.getString(id)，拿着身份证号（Int）去资源库里兑换出真正的文字（String）。

##### 再补充疑问：为什么不用stringResource()来转文字
答：
涉及到一个compose的语法规则
1. stringResource() 是一个被 @Composable 标记的特殊函数。它只能在标准的 Compose 界面环境最外层使用。
2. 而 .map { id -> ... } 的花括号内部，属于 Kotlin 集合操作的普通代码块（非 Compose 环境）。
3. 在普通的 Kotlin 闭包内部，绝对不允许直接调用带 @Composable 注解的函数。如果写 stringResource(id)，编译器会直接报错。


<br><br>

##### 在多个路线之间导航
NavHostController（rememberNavController() 调用中的 navController 属性）负责在多个路线之间导航。但应用的不同屏幕需要访问该属性，如下方法可在不采用将 navController 作为参数传递给每个可组合项，

使用 NavHost 处理应用导航的一项优势就是，导航逻辑将各个界面相隔离。此方法可避免将 navController 作为参数传递时的一些主要缺点。
- 导航逻辑会保存在一个集中位置，这样可以避免意外允许各个屏幕在应用中随意导航，从而让您的代码更易于维护并预防 bug。
- 在需要处理不同外形规格（例如竖屏模式手机、可折叠手机或大屏平板电脑）的应用中，按钮可能会触发导航，也可能不会触发导航，具体取决于应用的布局。各个屏幕应保持独立，无需了解应用中其他屏幕的信息。

我们的方法是为每个可组合项传入一个函数类型，以便确定在用户点击该按钮时应当发生什么。这样，可组合项及其任何子可组合项就可以确定何时调用函数。不过，导航逻辑不会向应用中的各个屏幕公开。所有导航行为都在 NavHost 中处理。

<br><br>
**Pair类型**
存储一对值，接受两个通用类型参数
Pair<参数类型1,参数类型2>
调用第一个参数时使用first属性，第二个使用second属性。

<br><br>
**导航到其他路线**
在 NavHostController 实例上调用 navigate() 方法即可导航到其他路线。
```

navController.navigate(route)

```
navigation 方法仅接受一个参数：与 NavHost 中定义的路线相对应的 String。如果路线与 NavHost 中的 composable() 任一调用匹配，应用便会转到该屏幕。

通过调用 navigate()，屏幕不仅会发生变化，而且会实际放置在返回堆栈之上。此外，当您点按系统返回按钮时，即可返回到上一个界面。
应用会将每个界面堆叠在上一个界面上，而返回按钮可以移除这些界面。从底部 startDestination 到刚才显示的最顶部的屏幕的历史记录称为返回堆栈。

<br><br>

**跳转至起始屏幕**

使用popBackStack方法来实现
```

navController.popBackStack(route,inclusive)

```
该方法有两个必需参数。
- route：此字符串表示您希望返回到的目标页面的路线。
- inclusive：这是一个布尔值，如果为 true，还会弹出（移除）指定路线。如果为 false，popBackStack() 将移除起始目标页面之上的所有目标页面，但不包含该起始目标页面，并仅留下该起始目标页面作为最顶层的屏幕显示给用户。

##### popBackSatck方法的知识补充
1. 无参数时在FragmentManager中会直接弹出返回栈的最上层Fragment
2. 有参数时在FragmentManager中，语法示例如下
```

getSupportFragmentManager().popBackStack("tagName", 0);

```
第一个参数是事务的 name（在 addToBackStack(name) 时设置）。
第二个参数是标志位：
- 0：弹出到指定事务之后的状态（保留该事务之前的 Fragment）。
- FragmentManager.POP_BACK_STACK_INCLUSIVE：连同指定事务一起弹出。

3. 无参数时在NavController中，返回到上一个目的地，相当于一次返回键
4. 有参数时在NavController中
```

findNavController().popBackStack(R.id.homeFragment, false)

```
第一个参数是目标目的地的 ID。
第二个参数 inclusive：
- false：保留目标目的地。
- true：连同目标目的地一起弹出。

5. 返回栈为空不会崩溃，会返回false，但不会有导航效果。
6. 在 Navigation 中，如果栈清空了，需要手动 navigate() 到一个新目的地，或者调用 finish() 结束 Activity。


##### 导航到其他应用
ShareSheet（覆盖屏幕底部部分的界面组件），该界面组件是由Android 操作系统提供的。

而navController 不会调用系统界面（例如分享屏幕）。作为替代方案，可以使用 intent。
intent 将请求系统执行某项操作，通常用于呈现新的 activity。、


**设置 intent 的基本过程如下：**

1. 创建一个 intent 对象并指定 intent，例如 ACTION_SEND。
2. 指定随 intent 一同发送的其他数据类型。对于简单的一段文本，您可以使用 "text/plain"，但也可以使用其他类型，例如 "image/*" 或 "video/*"。
3. 通过调用 putExtra() 方法，向 intent 传递任何其他数据，例如要分享的文本或图片。此 intent 将接受两个 extra：EXTRA_SUBJECT 和 EXTRA_TEXT。
4. 调用上下文的 startActivity() 方法，并传入从 intent 创建的 activity。

**所有类型的intent创建流程是相同的。**
使用示例：
```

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
   intent.putExtra(Intent.EXTRA_TEXT, summary)     // 塞入正文
  
   // 步骤 4：创建系统“应用选择器（Chooser）”弹窗
   val chooserTitle = context.getString(R.string.new_cupcake_order)
   val chooserIntent = Intent.createChooser(intent, chooserTitle)
  
   // 步骤 5：借助 Context 调用系统方法，启动选择器弹窗并发送 Intent
   context.startActivity(chooserIntent)
  }
  
  ```
  
  ```

##### 让应用栏响应导航

```
val backStackEntry by navController.currentBackStackEntryAsState()
```

currentBackStackEntryAsState()方法的作用：

- 这是一个专门给 Compose 使用的监听函数。
- 它会将导航栈顶部的变化，转化为 Compose 能够感知并触发重组的 State（状态）。

valueOf()会拿着圆括号内的参数去对应的的类中找到对应的常量

#### 导航测试编写

测试 Compose Navigation 时，您无权访问在应用代码中能够访问的相同 NavHostController。不过，您可以使用 TestNavHostController 并为此导航控制器配置测试规则。

**在 Kotlin 中，lateinit 关键字用于声明可在声明对象后初始化的属性。**

编写导航测试文件（如 CupcakeNavigationTest.kt）时，每次测试开始前，都必须完成以下 3 步固定装配：
[1. 创建 TestNavHostController] ──> [2. 安装 ComposeNavigator] ──> [3. 注入 主程序]

**@Before 注解：代表在执行下方【每一个】@Test 函数之前，都要先运行一遍这个初始化环境**

```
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

##### 创建辅助方法

界面测试通常需要重复执行某些步骤，确保界面处于可以测试界面特定部分的状态。自定义界面可能还需要一些复杂断言，这些复杂断言需要多行代码。在测试中编写辅助方法可以避免编写重复代码

**测试方法命名惯例**
测试方法名称与您在应用代码中使用的函数名称不同。下面提供了一种良好的测试方法命名惯例：thingUnderTest_TriggerOfTest_ResultOfTest。

<br><br>

##### 在compose的自动化测试中：

1. onNodeWithText()是一个查找器方法，用于定位UI元素

2. perform系列方法被称为操作器，用于模拟真实用户交互行为

### 适应不同屏幕的尺寸

#### 构建具有动态导航栏的自适应应用

##### 在大屏设备上运行应用

**创建可调整大小的模拟器来检查应用**
在添加对应的模拟器时选择带有Resizable (Experimental)标识的设备 ，然后剩下的步骤同添加普通的模拟器相同。

- 竖屏模式是手机的主要屏幕方向，但横屏模式是平板电脑的主要屏幕方向。在设计自适应性时，相关屏幕尺寸会受到当前窗口大小和设备屏幕方向（而不仅仅是设备尺寸）的影响。

##### 让布局适应不同的屏幕尺寸

如要构建自适应应用，您需要根据屏幕尺寸更改布局。布局发生更改的测量点称为“断点”。Material Design 创建了一个可以涵盖大多数 Android 屏幕的主观断点范围。

**自适应布局中的“断点”概念与调试中的“断点”术语不同。**

**使用窗口大小类别**
为 Compose 引入的 WindowSizeClass API 简化了 Material Design 断点的实现。
窗口大小类别针对宽度和高度引入了三种尺寸：较小、中等和较大。
其对应的依赖

```
···
dependencies {
...
    implementation("androidx.compose.material3:material3-window-size-class")
···
```

##### 实现自适应导航布局

有底部导航栏，侧边导航栏，持续存在的、永久性抽屉式导航栏等导航栏布局类型

<br><br>

#### 构建具有自适应布局的应用

##### 不同屏幕尺寸的预览

- 如需为中等屏幕添加预览，请在 Preview 注解形参中设置中等 widthDp 值，并将 WindowWidthSizeClass.Medium 值指定为 对应的预览可组合项的形参
- 大屏幕也是类似，调整对应的widthDp值即可

##### 实现自适应内容布局

##### 针对不同屏幕尺寸进行验证

打开自动旋转来测试状态保存是否正常

##### 为自适应应用添加自动化测试

Modifier的testTag方法是用于给UI组件打上的专门的ID，用于自动化测试脚本精确定位对应的UI组件。
它不会被用户看到，也不会影响界面外观和排版。   

测试配置调整相关参数和设置可以用于单独测试某一部分的内容

**注解类**
注解本质是贴标签，编译器在检查到对应的标签时会决定对对应的代码块执行什么特殊操作

**测试注解**
是一类专门贴给 “测试运行器（Test Runner，如 JUnit）” 看的标签。
是用来告知测试运行器哪些测试是用来做什么工作的。

#### 练习所遇到的相关问题：暂无

<br><br>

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

![alt text](CpImages/image-54.png)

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

![alt text](CpImages/image-52.png)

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
![alt text](CpImages/image-53.png)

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

<br><br>

## 第六部分：数据持久性

### SQL简介

#### 使用SQL对数据库执行读写操作

Android 应用能够以多种方式存储数据，包括使用内部和外部存储空间。

##### 关系型数据库的主要概念

- 如果数据库可对表之间的关系进行建模，则称为关系型数据库。
- 关系型数据库中的每个表均包含用于行的唯一标识符（例如，每行中的值都是自动递增整数的一个列）。此标识符称为主键。
- 如果某个表引用了另一个表的主键，则该主键称为外键。出现外键表示表之间存在关系。

**什么是SQLite？**
SQLite 是一种常用的关系型数据库。具体而言，SQLite 指的是使用结构化查询语言（称为 SQL，有时简短发音为“sequel”）进行关系型数据库管理的一种轻量级 C 库。

<br><br>

##### 注意事项：

并非所有数据库都会整理成表、列和行。其他类型的数据库称为 NoSQL，其结构与 JSON 对象类似，均包含嵌套的键值对。NoSQL 数据库的示例包括 Redis 或 Cloud Firestore。

<br><br>

**使用SQLite表示数据**
![alt text](CpImages/image-55.png)
数据库中的表和每个表中的列统称为架构。

##### 使用SELECT语句读取数据

**SQL SELECT 语句**

SQL 语句（有时称为查询）可用于读取或操纵数据库。

1. 可使用 SELECT 语句从 SQLite 数据库读取数据。简单的 SELECT 语句包含 SELECT 关键字，后跟列名称，接着是 FROM 关键字，然后是表名称。每个 SQL 语句都以英文分号 ; 结尾。

```
SELECT Column name FROM Table name;
```

2. SELECT 语句也可以返回多个列的数据。您必须使用英文逗号分隔列名。
   
   ```
   SELECT Column1,Column2 FROM Table name;
   ```

3. 要选择表中的每个列，则使用通配符（*）代替列名称
   
   ```
   SELECT * FROM Table name; 
   ```

无论是哪种情况，这样的简单 SELECT 语句都会返回表中的每一行。您只需指定希望其返回的列名称。

<br><br>

##### 注意事项

虽然按照惯例，每个 SQL 语句都以英文分号 (;) 结尾，但 Android Studio 中的 Database Inspector 等某些编辑器可能会允许您省略英文分号。

<br><br>

##### 将SELECT语句同聚合函数和不同的值搭配使用

**使用聚合函数减少列数：**

SQL 语句不限于返回行。SQL 提供多种函数，可对特定列执行操作或计算，例如查找最大值或计算特定列可能的唯一值数量。这些函数称为聚合函数。您可以返回特定列的单个值，而不是返回特定列的所有数据。

SQL聚合函数示例；

- COUNT()：返回与查询匹配的行总数。
- SUM()：返回所选列中所有行的值的总和。
- AVG()：返回所选列中所有值的平均值。
- MIN()：返回所选列中的最小值。
- MAX()：返回所选列中的最大值。

可以不直接使用列名称，而是调用聚合函数，并在圆括号里传入列名称作为参数。

```
SELECT Aggregate function(Column name)
```

<br><br>

**使用DISTINCT过滤重复结果**
选择一列时，您可以在前面添加 DISTINCT 关键字，可以从查询结果中移除重复项。

```
SELECT DISTINCT Column name FROM Table name;
```

**也可以在聚合函数中的列名称前面添加DISTINCT关键字**

```
SELECT Aggregate function(DISTINCT Column name) FROM Table name
```

<br><br>

##### 使用WHERE子句过滤查询结果

在表格名称后另起一行添加WHERE关键字，后跟表达式，提高可读性。

```
SELECT Column or aggregate functions FROM Table name WHERE Conditions.
```

与 Kotlin 不同，SQL 中的比较运算符是单个等号 (=)，而不是双等号 (==)。
不等式运算符 (!=) 与 Kotlin 中的相同。SQL 还提供比较运算符 <、<=、> 和 >=。

<br><br>

**包含WHERE子句的逻辑运算符**

1. SQL WHERE 子句不限于单个表达式。您可以使用 AND 关键字来仅包含同时满足这两个条件的结果，等同于 Kotlin and 运算符 (&&)
2. 也可以使用 OR 关键字在结果中包含满足任一条件的行，等同于 Kotlin or 运算符 (|| )。
3. 为确保可读性，您还可以使用 NOT 关键字来否定表达式。

```
WHERE First condition AND Second condition
WHERE First condition OR Second condition
WHERE NOT Condition
```

<br><br>

**使用LIKE搜索文字**
使用 WHERE 子句可以执行的一项超级实用操作是搜索特定列中的文本。如需实现此结果，您需要指定列名称，后跟 LIKE 关键字，然后是搜索字符串。

```
WHERE Column name LIKE Search string
```

1. 搜索字符串以百分号 (%) 开头，接着是要搜索的文本（搜索字词），再后跟百分号 (%)。
2. 如果要搜索前缀（以特定文本开头的结果），请省略第一个百分号 (%)。
3. 或者，如果您要搜索后缀，请省略最后一个百分号 (%)。

```
LIKE '%Search term%'
LIKE 'Search term%'
LIKE '%Search term'
```

<br><br>

##### 对结果进行分组，排序和限制结果数量

SQL 提供了一些其他子句，可以帮助您设置查询结果的格式。这些子句包括对结果进行分组、排序和限制结果数量。

**使用GROUP BY对结果进行分组**
如需向 SELECT 语句添加 GROUP BY 子句，请添加 GROUP BY 关键字，后跟要作为结果分组依据的列名称。

```
GROUP BY Column name 
```

一种常见用例是将 GROUP BY 子句与聚合函数搭配使用，以便按照不同的分区（例如列的值）划分聚合函数的结果。

<br><br>

**使用ORDER BY对结果进行排序**
可以使用 ORDER BY 子句对查询结果进行排序，更改查询结果的顺序。添加 ORDER BY 关键字，后跟列名称，然后是排序方向。

```
ORDER BY Column name Sort direction
```

默认情况下，排序方向是a升序，您可以在 ORDER BY 子句中将其省略关键字ASC。如果您希望结果按降序排序，请在列名称后面添加 DESC。

**如果在同一查询中同时使用排序与分组功能，则GROUP BY子句放在ORDER BY子句之前。**

<br><br>

**使用LIMIT限制结果数量**
可以在查询中添加 LIMIT 子句，以仅返回特定数量的结果。添加 LIMIT 关键字，后跟要返回的行数上限。如果同时使用排序和限制数量功能，则 LIMIT 子句在 ORDER BY 子句之后。

```
LIMIT Max rows to return
```

也可以选择添加OFFSET关键字，后跟另一个数字，表示要跳过的行数。

```
LIMIT Max rows to return OFFSET Rows to skip
```

##### 在数据库中插入，更新和删除数据。

**将数据插入数据库**
可以使用 INSERT 语句向数据库添加新行。INSERT 语句以 INSERT INTO 开头，后跟要插入新行的表名称。VALUES 关键字另起一行，后跟一对圆括号，其中包含以英文逗号分隔的值列表。需要按照数据库列的相同顺序列出值。

```
INSERT INTO Table Name VALUES(Value of column 1,Value of Column,...);
```

##### CURRENT_TIMESTAMP 是一个特殊变量，在查询运行时，它会替换成当前时间 (UTC)

<br><br>

##### 更新数据库中的现有数据

可以使用 UPDATE 语句更新一个或多个列的值。UPDATE 语句以 UPDATE 关键字开头，后跟表名称，然后是 SET 子句。

```
UPDATE Table name SET Set of columns and values;
```

SET 子句包含 SET 关键字，后跟要更新的列的名称。

```
SET First column = First Value,Second Column = Second Value,···
```

UPDATE 语句通常包含一个 WHERE 子句，用于指定要更新的单行或多行，这行/这些行会在各列更新为指定的“列-值”对。

```
UPDATE Table name SET Sets of Column and values Where Condition（s）; 
```

<br><br>

##### 从数据库中删除行

可以使用 SQL DELETE 语句从表中删除一行或多行。DELETE 语句以 DELETE 关键字开头，后跟 FROM 关键字，然后是表名称，接着是 WHERE 子句（用于指定要删除哪一行或哪些行）。

```
DELETE FROM Table name WHERE Condition;
```

<br><br>

##### SELECT语句语法

```
SELECT Columns or aggregate functions FROM Table name 
WHERE Conditions
GROUP BY Columns
ORDER BY Column name Sort folder 
LIMIT Number of rows;
```

### 使用Room持久保留数据

#### 使用Room持久保留数据

Room 是一个持久性库，属于 Android Jetpack 的一部分。Room 是在 SQLite 数据库基础上构建的一个抽象层。SQLite 使用一种专门的语言 (SQL) 来执行数据库操作。Room 并不直接使用 SQLite，而是负责简化数据库设置和配置以及数据库与应用交互方面的琐碎工作。Room 还提供 SQLite 语句的编译时检查。
(抽象层是一组隐藏了底层实现/复杂性的函数。抽象层可为现有功能集提供一个接口)

##### Room的主要组件

Room 的以下三个组件可以使这些工作流变得顺畅。：

- Room 实体 表示应用数据库中的表。您可以使用它们更新表中的行所存储的数据，以及创建要插入的新行。
- Room DAOs 提供了供应用在数据库中检索、更新、插入和删除数据的方法。
- Room Database 类是一个数据库类，可为您的应用提供与该数据库关联的 DAO 实例。

**添加ROOM依赖项**
在build.gradle.kts中的dependencies代码块中，为ROOM库添加依赖项。

```
implementation("androidx.room:room-runtime:${rootProject.extra["room_version"]}")
ksp("androidx.room:room-compiler:${rootProject.extra["room_version"]}")
implementation("androidx.room:room-ktx:${rootProject.extra["room_version"]}")
```

**KSP 是一个功能强大且简单易用的 API，用于解析 Kotlin 注解。**

<br><br>

##### 创建item实体

1. @Entity 注解用于将某个类标记为数据库 Entity 类。对于每个 Entity 类，该应用都会创建一个数据库表来保存这些项。除非另行说明，否则 Entity 的每个字段在数据库中都表示为一列。存储在数据库中的每个实体实例都必须有一个主键。主键用于唯一标识数据库表中的每个记录/条目。应用分配主键后，便无法再修改主键；只要主键存在于数据库中，它就会表示实体对象。

2. @Entity 注解有多个可能的参数。默认情况下（@Entity 没有参数），表名称与类名称相同。使用 tableName 参数可自定义表名称。

<br>

添加主键：为对应的属性添加@PrimaryKey 注解即可，可添加autoGenerate参数设置为true来实现自动生成主键列

<br>

##### 创建item DAO

1. 数据访问对象 (DAO) 是一种模式，其作用是通过提供抽象接口将持久性层与应用的其余部分分离。这种分离遵循单一责任原则。

2. DAO 的功能在于，让在底层持久性层执行数据库操作所涉及的所有复杂性与应用的其余部分分离。

3. Room 库提供了便捷注解（例如 @Insert、@Delete 和 @Update），用于定义执行简单插入、删除和更新的方法，而无需编写 SQL 语句。

4. 如果需要定义更复杂的插入、删除或更新操作，或者需要查询数据库中的数据，请改用 @Query 注解。

5. 添加DAO接口需要给对应的接口添加对应的Dao注解，其他的方法也需要添加对应的注解（@Insert之类的）。

**注：数据库操作比较耗时，需要在单独的线程上运行，Room不允许在主线程上访问数据库**

<br>

**冲突处理**
代码中可能存在多个位置尝试使用存在冲突的不同值（比如同一主键）更新实体。实体是数据库中的行。我们需要设置冲突策略。
设置方式为在对应的方法的注解部分后传入参数onConflict（参数 onConflict 用于告知 Room 在发生冲突时应该执行的操作。），并为其赋值（即选择对应的冲突策略）。
@Insert(onConflict = OnConflictStrategy.IGNORE) 会在发生冲突时忽视新添加的内容。

> [!WARNING]
> **其他冲突策略待学习补充**

<br><br>

**Room数据库中的Flow**

1. 建议在持久性层中使用 Flow。将返回值类型设为 Flow 后，只要数据库中的数据发生更改，就会收到通知。Room 会保持更新此 Flow，也就是说，只需要显式获取一次数据。
2. 由于返回值类型为 Flow，Room 还会在后台线程上运行该查询。您无需将其明确设为 suspend 函数并在协程作用域内调用它。
   Room 数据库中的 Flow 可以在数据库中的数据更改时发送通知，从而使数据处于最新状态。

<br><br>

##### 创建Database实例

Database 类可为您的应用提供您定义的 DAO 实例。反过来，应用可以使用 DAO 从数据库中检索数据，作为关联的数据实体对象的实例。此外，应用还可以使用定义的数据实体更新相应表中的行，或者创建新行供插入。

需要创建一个抽象 RoomDatabase 类，并为其添加 @Database 注解。此类有一个方法，如果数据库不存在，该方法会返回 RoomDatabase 的现有实例。

<br><br>

**以下是获取 RoomDatabase 实例的一般过程：**

1. 创建一个扩展 RoomDatabase 的 public abstract 类。您定义的新抽象类将用作数据库持有者。您定义的类是抽象类，因为 Room 会为您创建实现。
2. 为该类添加 @Database 注解。在参数中，为数据库列出实体并设置版本号。
3. 定义一个返回 ItemDao 实例的抽象方法或属性，Room 会为您生成实现。
4. 整个应用只需要一个 RoomDatabase 实例，因此请将 RoomDatabase 设为单例。
5. 使用 Room 的 Room.databaseBuilder 创建 (item_database) 数据库。不过，仅当该数据库不存在时才应创建。否则，请返回现有数据库。

<br><br>

**如上内容的解释如下（直接理解比较抽象，让AI解释了一下）：**
如果把 Room 比作一个图书馆：
Entity（实体类） ＝ 书籍的物理分类与排版（数据表）。
DAO（数据访问接口） ＝ 图书管理员（负责借书、还书、查找的动作）。
RoomDatabase（数据库类） ＝ 这座图书馆本身（持有所有的表，并向外提供管理员）。

以下为逐句解析的话，并拆解标准代码结构与底层原理。

1. “Database 类可为您的应用提供您定义的 DAO 实例...”
   意思：您在代码里不需要去 new 一个 DAO。您只需要找到 Database，调用它的抽象方法（如 db.itemDao()），Room 就会自动把一个现成的 DAO 递给您。
2. “创建一个扩展 RoomDatabase 的 public abstract（抽象）类...”
   为什么必须是 abstract（抽象类）？
   因为您不需要也不可能自己去写打开 SQLite 数据库文件、读写二进制流的代码。您只需要声明一个抽象类，在项目编译时，Room 框架会自动帮您生成一个名为 InventoryDatabase_Impl 的隐藏实现类，去完成所有底层重活。
3. “在 @Database 参数中，为数据库列出实体并设置版本号”
   为什么需要版本号（version）？
   数据库保存在用户的手机硬盘里。如果您今天发布的 App 数据库表有 3 列，下个月更新版本加了 1 列，版本号就必须从 1 改成 2。Room 看到版本号变大，就会自动去触发数据库迁移（Migration）。
4. “整个应用只需要一个 RoomDatabase 实例，设为单例”
   为什么必须是单例（Singleton）？
   在手机磁盘上打开/关闭一个 SQLite 数据库文件是极其消耗 CPU 和内存的重度操作。如果每次要读数据都创建一个新的数据库对象，手机会瞬间卡顿甚至内存泄漏。必须保证整个应用全局共享这一个连接。

<br>

**多个线程可能会同时请求数据库实例，导致产生两个数据库，而不是一个。此问题称为竞态条件。封装代码以在 synchronized 块内获取数据库意味着，一次只有一个执行线程可以进入此代码块，从而确保数据库仅初始化一次。使用 synchronized{} 代码块来避免出现竞态条件。**

synchronized的作用即是给代码块上锁，它接受两个参数，第一个参数是一个用于同步的监视器对象。任何线程要进入代码块，都必须先获得这个对象的锁。第二个参数包含了需要被执行的代码块。

<br><br>

创建Database实例的实示例代码

```
package com.example.inventory.data

import android.content.Context
import androidx.room.Database
import androidx.room.Room
import androidx.room.RoomDatabase

// 【1. 标注图纸与货架】
@Database(entities = [Item::class], version = 1, exportSchema = false)
abstract class InventoryDatabase : RoomDatabase() {

    // 【2. 留出取货员（DAO）的入口】
    abstract fun itemDao(): ItemDao

    // 【3. 前台单例建造工厂】
    companion object {
        @Volatile
        private var Instance: InventoryDatabase? = null

        fun getDatabase(context: Context): InventoryDatabase {
            // 如果已经盖好了，直接返回；如果没有，进入旋转门排队盖库
            return Instance ?: synchronized(this) {
                Room.databaseBuilder(
                    context.applicationContext,
                    InventoryDatabase::class.java,
                    "item_database"
                )
                .fallbackToDestructiveMigration()
                .build()
                .also { Instance = it } // 盖好后存入对讲机记录中
            }
        }
    }
}
```

#### 代码内容讲解

1. abstract class InventoryDatabase : RoomDatabase()
   • 通俗理解：“画一张保险库的建筑图纸”。
   • 你写 abstract，意思是：“我只负责规划图纸，具体的出砖头、盖墙等脏活累活，让编译工具（Room 施工队）去生成真正的建筑类（InventoryDatabase_Impl）”。
2. @Database(entities = [Item::class], version = 1, exportSchema = false)
   • 通俗理解：“在图纸角落标注施工说明”。
   • 告诉施工队：
   ◦ entities = [Item::class]：里面要放一套叫 Item（物品）的货架。
   ◦ version = 1：这是第 1 版图纸。
   ◦ exportSchema = false：不需要导出图纸备份文件。
3. companion object 与 @Volatile private var Instance
   • 通俗理解：“在前台挂一块【保险库建造状态】对讲机”。
   • 因为盖保险库很贵（消耗手机内存和 CPU），我们只需要盖一座（单例）。
   • Instance 就是一个记录状态的变量：如果为 null 代表“还没盖”；如果不为 null 代表“已经盖好了，直接用”。
   • @Volatile 是对讲机：只要有某个工人把保险库盖好了，立刻通过对讲机广播给所有工人（多线程），防止大家信息不同步去重复盖库。
4. fun getDatabase(context: Context) 与 synchronized(this)
   • 通俗理解：“前台的单人安装旋转门”。
   • 当多个地方同时申请要用数据库时，synchronized 充当旋转门，一次只放一个人进来。
   • 流程：
5. 第一个人进来，发现 Instance == null（没盖库），于是找施工队（Room.databaseBuilder）去硬盘上盖库。
6. 盖好后，把库赋值给 Instance，并走出旋转门。
7. 第二个人进来，发现 Instance 已经有值了，直接拿走使用，不再重复盖库。
8. Room.databaseBuilder(...).fallbackToDestructiveMigration().build()
   • 通俗理解：“召唤施工队在硬盘上盖保险库”。
   • context：告诉施工队在哪个手机应用沙盒里盖。
   • "item_database"：给存放在硬盘里的数据库文件起的名字。
   • fallbackToDestructiveMigration()：安全保险。如果以后图纸升到了第 2 版，而你没写拆迁规划，施工队直接清空旧保险库重盖（开发阶段防止崩溃）。

<br><br>

##### 使用Database Inspector查看数据库内容

借助 Database Inspector，您可以在应用运行时检查、查询和修改应用的数据库。此功能对于数据库调试尤为有用。

<br><br>

#### 摘要：

将您的表定义为带有 @Entity 注解的数据类。将带有 @ColumnInfo 注解的属性定义为表中的列。
将数据访问对象 (DAO) 定义为带有 @Dao 注解的接口。DAO 用于将 Kotlin 函数映射到数据库查询。
使用注解来定义 @Insert、@Delete 和 @Update 函数。
将 @Query 注解和作为参数的 SQLite 查询字符串用于所有其他查询。
使用 Database Inspector 查看 Android SQLite 数据库中保存的数据。

<br><br>

### 使用Room读取和更新数据

从数据流中获取数据的过程称为收集数据流。从界面层中的数据流收集数据时，需要考虑一些事项。：

- 配置更改等生命周期事件（例如旋转设备）会导致重新创建 activity，进而导致重组，并从您的 Flow 重新收集数据。
- 建议您将值缓存为状态，这样现有数据就不会在生命周期事件之间丢失。
- 如果没有任何观察器（例如在可组合项的生命周期结束后），则应取消数据流。

<br><br>

**stateIn操作符**
无论界面生命周期如何，使用 StateFlow 均可保存和观察数据。如需将 Flow 转换为 StateFlow，您可以使用 stateIn 操作符。

而stateIn操作符you三个参数，如下所述：

1. scope - viewModelScope 定义了 StateFlow 的生命周期。取消 viewModelScope 后，StateFlow 也会取消。
2. started - 仅当界面可见时，流水线才应有效。为此，请使用 SharingStarted.WhileSubscribed()。如需配置从最后一个订阅者消失到停止共享协程之间的延迟时间（以毫秒为单位），请将 TIMEOUT_MILLIS 传递给 SharingStarted.WhileSubscribed() 方法。
3. initialValue - 将状态流的初始值设置为 HomeUiState()。

<br>

将 Flow 转换为 StateFlow 后，您可以使用 collectAsState() 方法对其进行收集，并将其数据转换为相同类型的 State。

<br><br>

**first()函数**
在 Kotlin 协程与 Flow 中，first() 函数是一个“终端操作符（Terminal Operator）”。
这行代码的意思是：只获取 Flow 数据流发射出来的“第一条数据”（即当前时刻数据库的静态快照），拿到数据后立刻切断水管（取消流订阅）

- 在单元测试（Unit Test）或单次校验任务中，这个函数被极高频地使用的原因：
1. 测试需要“静态快照”：
   在写测试断言（如 assertEquals(expectedItem, allItems[0])）时，测试代码需要的是一个确定的、当前的列表结果，而不是一个无限期等待数据库后续变动的“动态流”。
2. 防止测试程序卡死：
   普通的 Flow 是一个“冷流/持续流”，如果不调用 .first()，用 collect { } 去收集它，测试线程会因为数据流永远不关闭而一直卡在监听状态，无法向下执行断言。调用 .first() 可以在拿到当前数据后主动结束监听，让测试顺利向下推进。

<br>

##### 功能补充：first函数本身具有解包的功能

```
public suspend fun <T> Flow<T>.first(): T
```

接收者：Flow<T> （一个包裹着类型 T 的数据流管道）。
返回值：T （直接返回解包后的泛型类型 T，不再带有 Flow 壳）。

泛型自动推导：
当对 Flow<String> 调用 .first() 时，T 被推导为 String，函数直接返回 String。
您对 Flow<Item> 调用 .first() 时，T 被推导为 Item，函数直接返回 Item。

<br><br>

#### 练习题中所遇问题与相关知识

##### 从已有的数据载入数据库

1. 在调用Room.databaseBuilder时加上.createFromAsset("已有数据的所存储的位置")，Room 第一次启动时就会直接把自带的数据载入数据库，无需手动写 INSERT 语句。

<br><br>

---

2. Room预填充数据库与条件查询指南 
- 本指南归纳了在 Android 应用开发中挂载既有 SQLite 数据库（.createFromAsset）、执行 SQL 条件过滤查询（WHERE / ORDER BY） 以及 在 Compose 中对数据表进行响应式渲染 的完整知识体系与范式代码。

一、 核心概念与场景
在实际工程中，并非所有数据库都必须从零开始新建空表。当应用需要内置大量初始数据（如城市公交时刻表、省市区行政区划表、预设字典等）时，需要采用 预填充数据库（Pre-populated Database） 技术。

```
┌────────────────────────────────────────────────────────┐
│ 1. 预打包资源文件 (.db)                                 │
│    • 存放在 app/src/main/assets/database/bus_schedule.db│
└─────────────────────────▲──────────────────────────────┘
                           │ 首次启动时拷贝挂载
                           │ .createFromAsset("database/bus_schedule.db")
 ┌─────────────────────────┴──────────────────────────────┐
 │ 2. Room 运行时数据库 (AppDatabase)                      │
 │    • 将资源文件载入沙盒，生成正式 SQLite 数据库          │
 └─────────────────────────▲──────────────────────────────┘
                           │ SQL 条件查询 (DAO)
                           │ SELECT * FROM Schedule WHERE stop_name = :stopName
 ┌─────────────────────────┴──────────────────────────────┐
 │ 3. 响应式数据流与 UI 渲染 (Compose)                     │
 │    • DAO 返回 Flow ──► ViewModel 传递 ──► UI 自动更新   │
 └────────────────────────────────────────────────────────┘
```

1️⃣数据实体映射 (data/BusSchedule.kt)
当数据库文件已存在时，Entity 的类名、表名（tableName）和列名（ColumnInfo）必须与既有数据库中的字段严格保持一致。

2️⃣在Room DAO中，通过在变量名前添加冒号将 Kotlin 函数的参数传递给 SQL SELECT 语句的方式，称为 命名参数绑定。

**为什么不使用字符串拼接的方式而是使用参数绑定：**
在SQL中绝对禁止使用字符串拼接。使用参数绑定的优势如下：

- 彻底防御 SQL 注入攻击：参数绑定防护：使用 :stopName 时，底层将其当作纯文本数据处理。无论用户输入什么特殊字符，系统都会将其强行转义为普通文本，绝不作为 SQL 命令执行。

<br>

- 提高数据库执行效率（预编译和缓存）：
  SQLite 数据库在执行一条 SQL 之前，需要先解析语法、生成执行计划。
  使用 :stopName 参数绑定时，SQLite 可以缓存编译好的 SQL 执行计划。后续无论 stopName 传入 "Main Street" 还是 "Park Street"，数据库直接复用已编译好的计划，只需替换底层的参数值，显著提升高频查询性能。

<br>

- 自动处理特殊字符转义：
  如果站点名称中包含单引号（如 O'Connor Street），参数绑定机制会自动处理单引号转义，避免 SQL 报语法错误崩溃。

**补充：使用IN关键字可以用于绑定集合用于查询多个。**
**补充：配合LIKE关键字执行模糊搜索，在SQL中使用字符串拼接符“||”**

```
// 查询站名中包含 searchKeyword 的所有记录
@Query("SELECT * FROM Schedule WHERE stop_name LIKE '%' || :searchKeyword || '%'")
fun searchStops(searchKeyword: String): Flow<List<BusSchedule>>
```

<br><br><br>

3. Jetpack Compose + Room 本地数据持久化与响应式应用通用构建指南

本指南总结了基于 Jetpack Compose + Room 数据库 + Flow 响应式流 + Repository 仓库模式 + 手动依赖注入
构建离线持久化 Android 应用的通用设计思路、分层架构、标准化编写流程及范式代码。

一、 整体架构思路与数据流向

应用遵循 单一真实数据源（SSOT） 与 响应式数据流（Reactive Data Stream） 架构。数据持久化保存在本地 SQLite 数据库中，通过
Room 框架转化为 Flow 自动向上发射，驱动 Compose UI 自动重组渲染。

 ┌────────────────────────────────────────────────────────────────────────┐
 │ 1. UI 视图层 (Compose UI)                                             │
 │    • 订阅 StateFlow 状态（collectAsStateWithLifecycle）                │
 │    • 渲染卡片与列表（LazyColumn, Card, Scaffold）                     │
 │    • 抛出用户交互事件（如：点击保存、删除、修改）                        │
 └──────────────────────────────────▲─────────────────────────────────────┘
                                    │ 1. 订阅 StateFlow (数据流向向上 ⬆️)
                                    │ 2. 调用 ViewModel 方法 (事件流向向下 ⬇️)
 ┌──────────────────────────────────┴─────────────────────────────────────┐
 │ 2. 表现层 (ViewModel Layer)                                           │
 │    • 将 Repository 的冷流 Flow 转为热流 StateFlow（使用 stateIn）       │
 │    • 暴露无状态的 UiState 给 UI 层                                     │
 │    • 在 viewModelScope 协程内调用 Repository 执行增删改               │
 └──────────────────────────────────▲─────────────────────────────────────┘
                                    │ 读操作：返回 Flow<List<Entity>>（自动响应）
                                    │ 写操作：调用 suspend 挂起函数
 ┌──────────────────────────────────┴─────────────────────────────────────┐
 │ 3. 仓库层 (Repository Layer)                                           │
 │    • 抽象接口（Repository Interface）隔离数据源细节                   │
 │    • 具体实现类（OfflineRepository）将操作委派给 DAO                     │
 └──────────────────────────────────▲─────────────────────────────────────┘
                                    │ 映射操作指令
 ┌──────────────────────────────────┴─────────────────────────────────────┐
 │ 4. 数据库层 (Room Database Layer)                                      │
 │    • DAO (Data Access Object)：声明 SQL 语句与接口方法                   │
 │    • Entity：声明数据库表结构                                           │
 │    • RoomDatabase：单例模式（@Volatile + synchronized）提供 SQLite 连接  │
 └────────────────────────────────────────────────────────────────────────┘

二、 核心组件与技术选型

| 架构层级      | 选用技术 / 组件                                | 核心职责                                                |
|:--------- |:---------------------------------------- |:--------------------------------------------------- |
| **持久化引擎** | SQLite + Room 框架                         | 将对象操作转化为底层 SQL 指令，自动管理数据库创建与迁移                      |
| **代码生成**  | KSP (Kotlin Symbol Processing)           | 编译期读取 `@Dao` 与 `@Database` 注解，自动生成 SQL 适配实现代码       |
| **数据流**   | Kotlin Coroutines + `Flow` / `StateFlow` | 提供异步响应式数据流；数据表一旦变动，自动向 UI 推送最新快照                    |
| **依赖注入**  | `AppContainer` + `Application`           | 维护 `RoomDatabase` 全局单例，向 ViewModel 注入 Repository 依赖 |
| **视图层**   | Jetpack Compose (Material 3)             | 响应式 UI 框架，通过监听 `StateFlow` 实现零手动刷新的自动重组             |

三、 标准化编写流程（8 步构建法）

步骤 1：插件与依赖配置 (libs.versions.toml & build.gradle.kts)

确保项目启用了 KSP 编译插件，并引入了 Room 运行时与 KSP 编译器依赖。

```
// File: build.gradle.kts (Module :app)
plugins {
    alias(libs.plugins.android.application)
    alias(libs.plugins.kotlin.android)
    alias(libs.plugins.kotlin.compose)
    alias(libs.plugins.ksp) // 1. 引入 KSP 符号处理器插件
}

dependencies {
    // ... 其他 Compose 依赖 ...

    // 2. 引入 Room 架构组件
    implementation(libs.androidx.room.runtime)
    implementation(libs.androidx.room.ktx) // 提供对 Coroutines & Flow 的支持
    ksp(libs.androidx.room.compiler)       // KSP 注解编译器
}
```

步骤 2：数据实体映射 (data/Item.kt)

使用 @Entity 声明数据库表，用 @PrimaryKey 指定主键。

```
package com.example.inventory.data

import androidx.room.Entity
import androidx.room.PrimaryKey

@Entity(tableName = "items") // 指定 SQLite 数据表名称
data class Item(
    @PrimaryKey(autoGenerate = true) // 设置主键自增
    val id: Int = 0,
    val name: String,
    val price: Double,
    val quantity: Int
)
```

步骤 3：数据访问对象 (data/ItemDao.kt)

使用 @Dao 声明 SQL 交互接口。读操作返回 Flow（无需 suspend），写操作必须声明为 suspend 函数。

```
package com.example.inventory.data

import androidx.room.Dao
import androidx.room.Delete
import androidx.room.Insert
import androidx.room.OnConflictStrategy
import androidx.room.Query
import androidx.room.Update
import kotlinx.coroutines.flow.Flow

@Dao
interface ItemDao {

    // 1. 写入：冲突时忽略
    @Insert(onConflict = OnConflictStrategy.IGNORE)
    suspend fun insert(item: Item)

    // 2. 更新与删除
    @Update
    suspend fun update(item: Item)

    @Delete
    suspend fun delete(item: Item)

    // 3. 查询单条数据：绑定动态参数 :id，返回 Flow 实现实时响应
    @Query("SELECT * from items WHERE id = :id")
    fun getItem(id: Int): Flow<Item?>

    // 4. 全量查询：按名称排序，返回列表 Flow
    @Query("SELECT * from items ORDER BY name ASC")
    fun getAllItems(): Flow<List<Item>>
}
```

步骤 4：数据库单例类 (data/InventoryDatabase.kt)

声明继承自 RoomDatabase 的抽象类，通过双重检查锁（synchronized）实现全局安全的数据库单例。

```
package com.example.inventory.data

import android.content.Context
import androidx.room.Database
import androidx.room.Room
import androidx.room.RoomDatabase

@Database(entities = [Item::class], version = 1, exportSchema = false)
abstract class InventoryDatabase : RoomDatabase() {

    abstract fun itemDao(): ItemDao

    companion object {
        @Volatile
        private var Instance: InventoryDatabase? = null

        fun getDatabase(context: Context): InventoryDatabase {
            return Instance ?: synchronized(this) {
                Room.databaseBuilder(
                    context.applicationContext,
                    InventoryDatabase::class.java,
                    "item_database" // 物理数据库文件名
                )
                .fallbackToDestructiveMigration()
                // 若使用预填充数据库，解除下行注释：
                // .createFromAsset("database/bus_schedule.db") 
                .build()
                .also { Instance = it }
            }
        }
    }
}
```

步骤 5：数据仓库层 (data/ItemsRepository.kt & OfflineItemsRepository.kt)

定义统一契约接口，并在离线实现类中将方法委派给 ItemDao。

```
package com.example.inventory.data

import kotlinx.coroutines.flow.Flow

// 1. 契约接口
interface ItemsRepository {
    fun getAllItemsStream(): Flow<List<Item>>
    fun getItemStream(id: Int): Flow<Item?>
    suspend fun insertItem(item: Item)
    suspend fun deleteItem(item: Item)
    suspend fun updateItem(item: Item)
}

// 2. 离线数据库实现类
class OfflineItemsRepository(
    private val itemDao: ItemDao
) : ItemsRepository {
    override fun getAllItemsStream(): Flow<List<Item>> = itemDao.getAllItems()
    override fun getItemStream(id: Int): Flow<Item?> = itemDao.getItem(id)
    override suspend fun insertItem(item: Item) = itemDao.insert(item)
    override suspend fun deleteItem(item: Item) = itemDao.delete(item)
    override suspend fun updateItem(item: Item) = itemDao.update(item)
}
```

步骤 6：依赖项注入容器 (data/AppContainer.kt & InventoryApplication.kt)

在 AppContainer 中实例化数据库与 DAO，并在自定义 Application 中全局持有。

```
// File: data/AppContainer.kt
package com.example.inventory.data

import android.content.Context

interface AppContainer {
    val itemsRepository: ItemsRepository
}

class AppDataContainer(private val context: Context) : AppContainer {
    override val itemsRepository: ItemsRepository by lazy {
        OfflineItemsRepository(InventoryDatabase.getDatabase(context).itemDao())
    }
}

// File: InventoryApplication.kt
package com.example.inventory

import android.app.Application
import com.example.inventory.data.AppContainer
import com.example.inventory.data.AppDataContainer

class InventoryApplication : Application() {
    lateinit var container: AppContainer

    override fun onCreate() {
        super.onCreate()
        container = AppDataContainer(this)
    }
}
```

⚠️ 必须在 AndroidManifest.xml 中配置：<application android:name=".InventoryApplication"
...>

步骤 7：ViewModel 与状态流转换 (ui/home/HomeViewModel.kt)

在 ViewModel 中使用 stateIn 将来自 Room 的冷流 Flow 转化为供 Compose 订阅的热流 StateFlow。

```
package com.example.inventory.ui.home

import androidx.lifecycle.ViewModel
import androidx.lifecycle.ViewModelProvider
import androidx.lifecycle.ViewModelProvider.AndroidViewModelFactory.APPLICATION_KEY
import androidx.lifecycle.viewModelScope
import androidx.lifecycle.viewmodel.initializer
import androidx.lifecycle.viewmodel.viewModelFactory
import com.example.inventory.InventoryApplication
import com.example.inventory.data.Item
import com.example.inventory.data.ItemsRepository
import kotlinx.coroutines.flow.SharingStarted
import kotlinx.coroutines.flow.StateFlow
import kotlinx.coroutines.flow.map
import kotlinx.coroutines.flow.stateIn

data class HomeUiState(val itemList: List<Item> = emptyList())

class HomeViewModel(itemsRepository: ItemsRepository) : ViewModel() {

    // 使用 stateIn 将数据流转为 StateFlow，并配置超时缓冲策略
    val homeUiState: StateFlow<HomeUiState> =
        itemsRepository.getAllItemsStream()
            .map { HomeUiState(itemList = it) }
            .stateIn(
                scope = viewModelScope,
                started = SharingStarted.WhileSubscribed(TIMEOUT_MILLIS),
                initialValue = HomeUiState()
            )

    companion object {
        private const val TIMEOUT_MILLIS = 5_000L

        val Factory: ViewModelProvider.Factory = viewModelFactory {
            initializer {
                val application = (this[APPLICATION_KEY] as InventoryApplication)
                HomeViewModel(application.container.itemsRepository)
            }
        }
    }
}
```

步骤 8：UI 界面绑定与渲染 (ui/home/HomeScreen.kt)

在 Compose UI 中订阅 StateFlow，当数据库中的数据发生任何增删改时，界面将自动重组更新。

```
package com.example.inventory.ui.home

import androidx.compose.foundation.layout.*
import androidx.compose.foundation.lazy.LazyColumn
import androidx.compose.foundation.lazy.items
import androidx.compose.material3.*
import androidx.compose.runtime.Composable
import androidx.compose.runtime.getValue
import androidx.compose.ui.Modifier
import androidx.compose.ui.unit.dp
import androidx.lifecycle.compose.collectAsStateWithLifecycle
import androidx.lifecycle.viewmodel.compose.viewModel
import com.example.inventory.data.Item

@Composable
fun HomeScreen(
    modifier: Modifier = Modifier,
    viewModel: HomeViewModel = viewModel(factory = HomeViewModel.Factory)
) {
    // 订阅 StateFlow，实现数据驱动 UI 自动重组
    val homeUiState by viewModel.homeUiState.collectAsStateWithLifecycle()

    LazyColumn(
        modifier = modifier.fillMaxSize(),
        contentPadding = PaddingValues(16.dp),
        verticalArrangement = Arrangement.spacedBy(8.dp)
    ) {
        items(items = homeUiState.itemList, key = { it.id }) { item ->
            ItemCard(item = item, modifier = Modifier.fillMaxWidth())
        }
    }
}

@Composable
fun ItemCard(item: Item, modifier: Modifier = Modifier) {
    Card(modifier = modifier) {
        Row(
            modifier = Modifier.padding(16.dp).fillMaxWidth(),
            horizontalArrangement = Arrangement.SpaceBetween
        ) {
            Text(text = item.name, style = MaterialTheme.typography.titleLarge)
            Text(text = "库存: ${item.quantity}", style = MaterialTheme.typography.bodyMedium)
        }
    }
}
```

四、 核心知识点与避坑指南

1. DAO 读写函数的 suspend 关键字规则
   
   - 查询方法（返回 Flow）：绝对不要加 suspend 关键字。Flow 本身即为异步数据流，添加 suspend 会触发编译错误。
   - 修改操作（插入/更新/删除）：必须声明为 suspend 挂起函数，确保底层磁盘 I/O 运行于子线程，避免卡顿 UI 主线程。

2. 冷流转热流：stateIn 参数配置

使用 .stateIn() 转换 Flow 为 StateFlow 时：

- scope：传入 viewModelScope，确保 ViewModel 销毁时自动停止数据流收集。
- started = SharingStarted.WhileSubscribed(5000L)：当最后一个订阅者（UI 界面）注销后，保持数据流存活 5
  秒。这可以防范手机屏幕旋转/配置变更导致的短时间 UI 重新订阅，避免频繁断开和重新连接数据库。
3. 预填充数据库资源路径规则 (createFromAsset)
   
   - 若项目自带预填充 .db 文件，需存放在 app/src/main/assets/database/filename.db。
   - 在 .createFromAsset() 中填入参数时，严禁包含 assets/
     前缀，正确写法为：.createFromAsset("database/filename.db")。

4. SQL 参数绑定与安全规范
   
   - 在 DAO 的 @Query 注解中，使用冒号 :paramName（如 WHERE id = :id）绑定 Kotlin 函数形参。
   - 严禁使用字符串拼接构造 SQL，: 参数绑定底层基于 PreparedStatement，可有效防御 SQL 注入攻击并提升 SQLite
     预编译执行效率。

<br><br>

### 通过对DataStore 使用键来存储和访问数据

#### 使用DataStore在本地保存偏好设置

SQL 和 Room 是功能强大的工具。但是，在您不需要存储关系型数据的情况下，DataStore 可以提供一种简单的解决方案。Jetpack 中的 DataStore 组件非常适合存储简单的小型数据集，且开销较低。DataStore 有两种不同的实现：Preferences DataStore 和 Proto DataStore。

- Preferences DataStore 存储键值对。这些值可以是 Kotlin 的基本数据类型，例如 String、Boolean 和 Integer。它不存储复杂的数据集，也不需要预定义的架构。Preferences Datastore 的主要应用场景是在用户的设备上存储其偏好设置。
- Proto DataStore 存储自定义数据的类型。它需要一个预定义的架构，用于将 proto 定义映射到对象结构。

##### 写入DataStore

可以通过将 lambda 传递给 edit() 方法来在 DataStore 中创建和修改值。系统会向 lambda 传递 MutablePreferences 的实例，您可以使用该实例来更新 DataStore 中的值。系统会将此 lambda 内的所有更新作为单个事务执行。换句话说，这种更新是原子性的，所有更新都同时发生。此类更新可防止出现某些值已更新而其他值未更新的情况。

<br>
DataStore 要求在同一进程内，同一个物理文件只能存在一个 DataStore 实例。如果在同一进程中针对同一个文件名创建了多个 DataStore 实例，会导致 DataStore 抛出 IllegalStateException 或引发数据读写竞争。

#### 练习题相关知识

1. 和此前JSON中的@SerialName注解一样，在Room数据库中使用@ColumnInfo注解来解耦外部命名规范与 Kotlin 内部代码规范。使用原因如下：
   1️⃣命名规范冲突（Snake Case vs Camel Case）：
   SQL/JSON 标准：习惯使用下划线命名法（snake_case），如 departure_code、created_at。
   Kotlin 代码标准：强制要求使用小驼峰命名法（camelCase），如 departureCode、createdAt。

2️⃣重构隔离保护：
如果没有 @ColumnInfo(name = "iata_code")，Room 默认会直接用你的 Kotlin 变量名 iataCode 作为数据库列名。
风险：假设有一天你想把 Kotlin 变量名从 iataCode 重命名为 airportCode，如果没有 @ColumnInfo 明确指定数据库字段名，Room 会认为你删除了旧列、新增了新列，从而引发数据库迁移错误或数据丢失。使用了 @ColumnInfo(name = "iata_code") 后，你可以随意重构 Kotlin 内部的变量名，而数据库底层的列名永远保持不动。

2. @Volatile注解的作用 

1️⃣保证可见性
当一个线程修改了被 @Volatile 标记的变量后，新值会立即被写回主内存。
其他线程在读取这个变量时，会强制从主内存重新加载，从而拿到最新值。
这避免了线程在本地缓存（如 CPU 寄存器）中一直使用旧值。

2️⃣禁止指令重排序
编译器和 CPU 为了优化性能，可能会调整指令的执行顺序。@Volatile 会在读写这个变量的前后插入内存屏障，禁止特定类型的内存重排序。
这保证了代码执行顺序的“看起来”顺序性。

## 第七部分：WorkManager

### 使用WorkManager调度任务

 WorkManager 是一种具有向后兼容性且简单灵活的库，用于处理可延迟的后台工作。WorkManager 是 Android 平台上推荐的任务调度程序，用于处理可延迟的工作，同时可保证其得到执行。

#### 什么是WorkManager？

 WorkManager 属于 Android Jetpack 的一部分，是一种架构组件，用于处理既需要机会性执行，又需要有保证的执行的后台工作。机会性执行意味着 WorkManager 会尽快执行您的后台工作。有保证的执行意味着 WorkManager 会负责通过逻辑保障在各种情况下启动您的工作，即使用户离开您的应用也无妨。WorkManager是在主线程以外运行任务的一种方式

<br><br>

 **WorkManager的优势（部分）**

- 支持异步一次性任务和定期任务。
- 支持网络条件、存储空间和充电状态等约束条件。
- 链接复杂的工作请求，例如并行运行工作。
- 将来自一个工作请求的输出用作下一个工作请求的输入。
- 处理到 API 级别 14 的 API 级别向后兼容性（请参阅备注）。
- 无论是否使用 Google Play 服务都可以运行。
- 遵循系统健康最佳实践。
- 支持在应用界面中轻松显示工作请求的状态。

<br>

#### 何时使用WorkManager

WorkManager 库非常适合需要完成的任务：这些任务的运行不依赖于应用在工作加入队列后继续运行。即使应用已关闭或用户返回主屏幕，这些任务仍会运行。
典型示例：

- 定期查询最新新闻报道  
- 对图片应用过滤条件，然后保存图片。
- 定期将本地数据与网络上的数据同步

对应Gradle依赖项语句为：

```
implementation("androidx.work:work-runtime-ktx:(版本号)")
```

<br>

#### WorkManager基础知识

**一· WorkManager的一些类：**

1. Worker / CoroutineWorker：Worker 是一个在后台线程上同步执行工作的类。需要的是异步工作时，可以使用 CoroutineWorker，它可与 Kotlin 协程进行互操作。
2. WorkRequest：此类表示请求执行某些工作。WorkRequest 用于定义 worker 是需要运行一次还是定期运行。也可以对 WorkRequest 设置约束条件，要求在运行工作之前满足特定条件。
3. WorkManager：此类实际上会调度 WorkRequest 并使其运行。它以一种在系统资源上分散负载的方式调度 WorkRequest，同时遵循指定的约束条件。

<br>

**二·WorkManager 使用 Result.success() 和 Result.failure() 来指示所请求的工作执行后的最终状态。**

<br>

**三·WorkRequest 有两种类型，都继承自抽象父类 WorkRequest。：**
OneTimeWorkRequest：仅执行一次的 WorkRequest。
PeriodicWorkRequest：按周期重复执行的 WorkRequest。

这两种类型都有其专用Builder：

1. OneTimeWorkRequest对应的Request：OneTimeWorkRequestBuilder，构造器：OneTimeWorkRequestBuilder< YourWorker >()
2. PeriodicWorkRequest对应的Request：PeriodicWorkRequest，构造器：PeriodicWorkRequestBuilder< YourWorker >(15, TimeUnit.MINUTES)

<br>

**四.WorkManager类自带的方法**
enqueue方法：把构建好的 WorkRequest 提交给 WorkManager 的底层调度系统，让系统安排这个任务进入待执行队列。
其与start不同，在启用后不一定会立刻运行

输入和输出通过 Data 对象传入和传出 worker。Data 对象是轻量化的键值对容器。它们用于存储少量可通过 WorkRequest 传入和传出 worker 的数据。

<br>

**五.WorkManager工作链**
使您能够创建按顺序运行或并行运行的单独 WorkerRequest。
链接的另一个特点是它能够接受输入并生成输出。一个 WorkRequest 的输出将成为链中下一个 WorkRequest 的输入。

调用 OneTimeWorkRequest.from(CleanupWorker::class.java) 等同于调用 OneTimeWorkRequestBuilder<CleanupWorker>().build()。

<br>

##### beginWith方法

beginWith方法的作用是：把多个独立的后台任务按照指定的顺序、依赖关系组织成一个“工作流”，并保证任务按顺序接力执行。和then方法搭配使用

第一个 Worker处理完毕后，返回 Result.success(outputData)
下一个 Worker通过 inputData 提取参数时，会自动收到上一个 Worker 导出的 outputData！。

**核心约束与注意事项**

1. 返回值类型：beginWith() 返回的不是 Operation，而是一个 WorkContinuation 对象（任务链对象）。因此你必须在链条的末尾调用 .enqueue() 才能让整条链生效入队。
2. 仅支持一次性任务：beginWith()只支持 OneTimeWorkRequest（包含其列表），不支持周期性任务（PeriodicWorkRequest）。因为周期性任务是无限循环的，逻辑上无法定义“周期任务完成后再去执行下一个任务”。
3. 单一职责原则（First Principle）：使用 beginWith() 的本质，是为了遵循软件工程的“单一职责”。把“清理”、“滤镜”、“保存”拆分成 3 个独立的小 Worker，代码可复用性与可测试性会大幅提升，而 beginWith 就是把它们粘合起来的胶水。

<br><br>

# 知识库手册：Jetpack WorkManager 进阶指南

> **核心定义**：用于执行可延迟、保障可靠性（Persistent）的后台任务的 Jetpack 组件。
> **适用场景**：日志上传、离线数据同步、大文件导出、图片视频后台处理。

---

## 1. 核心 API 速查表

| 类 / 接口            | 核心作用                         | 关键方法 / 关键属性                                                |
|:----------------- |:---------------------------- |:---------------------------------------------------------- |
| `CoroutineWorker` | 任务执行载体（运行在 `Dispatchers.IO`） | `doWork(): Result`                                         |
| `Data`            | 任务间参数传递（大小限制 **10 KB**）      | `inputData.getXXX()`, `workDataOf()`                       |
| `Constraints`     | 任务运行的前提环境要求                  | `setRequiresCharging()`, `setRequiredNetworkType()`        |
| `WorkRequest`     | 任务请求包装类（一次性/周期性）             | `OneTimeWorkRequestBuilder`, `PeriodicWorkRequestBuilder`  |
| `WorkManager`     | 系统级任务调度单例                    | `enqueue()`, `beginWith().then()`, `getWorkInfoByIdFlow()` |

---

## 2. 关键语法模式与代码模版

### 模式 A：定义带入参和出参的 Worker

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

### 模式 B：链式任务编排与入队

```
workManager
    .beginWith(taskA)
    .then(taskB)
    .then(taskC)
    .enqueue()
```

## 3. 避坑指南与底层陷阱

1. Data 对象 10 KB 大小限制
   Data 底层会被序列化存入 SQLite。绝对不能在 Data 中传递 Bitmap 或大数组！只能传递 URI、字符串路径或数据库 ID。

2. 周期性任务（PeriodicWorkRequest）的时间下限
   周期性任务的最小间隔时间为 15 分钟。任何小于 15 分钟的设置都会被系统强制修正为 15 分钟。

3. 任务重试与退避策略 (Backoff Policy)
   当 doWork() 返回 Result.retry() 时，WorkManager 会自动按照退避策略重新调度任务。建议配置 setBackoffCriteria(BackoffPolicy.EXPONENTIAL, ...) 避免频繁打爆服务器。

#### 高级WorkManager和测试

##### 确保工作具有唯一性

1. 一次只希望运行一个工作链。例如，也许您有一条将本地数据与服务器同步的工作链。您可能需要先完成首次数据同步，然后再开始新的数据同步。为此，请使用 beginUniqueWork() 而非 beginWith()，并且要提供唯一的 String 名称。这个输入会命名整个工作请求链，以便您一起引用和查询这些请求。

2. 还需要传入 ExistingWorkPolicy 对象。此对象会告知 Android OS 如果工作已存在，会发生什么情况。可能的 ExistingWorkPolicy 值为 REPLACE、KEEP、APPEND 或 APPEND_OR_REPLACE。

<br><br>

##### 根据工作状态标记和更新界面

可以通过如下三种方法（不止这三种）来获取工作信息

1. 使用id获取工作，对应的WorkManager方法：getWorkInfoByIdLiveData()，此函数按 ID 返回特定 WorkRequest 的单个 LiveData< WorkInfo >。

2. 使用唯一链名称获取工作，对应的WorkManager方法：getWorkInfosForUniqueWorkLiveData()，此函数为 WorkRequest 的唯一链中的所有工作返回 LiveData< List < WorkInfo >>。

3. 使用标记获取工作，对应的WorkManager方法：getWorkInfosByTagLiveData()，此函数为标记返回 LiveData< List < WorkInfo >>。

<br>

WorkInfo 对象包含有关 WorkRequest 的当前状态的详细信息，其中包括：
工作是否为 BLOCKED、CANCELLED、ENQUEUED、FAILED、RUNNING 或 SUCCEEDED。
WorkRequest 是否已完成，并且工作有任何输出数据。

这些方法会返回 LiveData。LiveData 是生命周期感知型可观察数据容器。我们通过调用 .asFlow() 将其转换为 WorkInfo 对象的 Flow。

<br><br>

##### 取消工作

可以使用 ID、标记和唯一链名称取消工作。

取消工作API对照表

| 类型          | WorkManager 方法       | 说明                                     |
|:----------- |:-------------------- |:-------------------------------------- |
| 使用 id 取消工作  | cancelWorkById()     | 此函数按 ID 取消特定的单个 WorkRequest（参数为 UUID）。 |
| 使用唯一链名称取消工作 | cancelUniqueWork()   | 此函数按唯一链名称取消该链中的所有未完成工作（参数为 String）。    |
| 使用标记取消工作    | cancelAllWorkByTag() | 此函数按标记取消包含该指定标记的所有未完成工作（参数为 String）。   |
| 取消所有工作      | cancelAllWork()      | 此函数取消该应用入队的所有未完成工作。                    |

<br><br>

#### 可调用引用/方法引用(一种语法糖)

1. 只要一个已有方法的参数类型和返回值，与形参所要求的**函数类型（Function Type）**完全匹配，Kotlin 就允许你直接使用 对象::方法名 来代表这个函数，而无需再用 { ... } 嵌套一层闭包
   ![alt text](CpImages/image-56.png)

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

<br><br>

##### 工作约束

WorkManager 支持 Constraints。约束条件是运行 WorkRequest 之前必须满足的要求。

对于 requiresDeviceIdle() 约束条件，如果向其传递值 true，则仅当设备空闲时，工作才会运行。
对于 requiresStorageNotLow() 约束条件，如果向其传递值 true，则仅当存储空间不足时，工作才会运行。

##### 为WorkManager实现编写测试

worker中完成的工作无法直接访问界面，属于业务逻辑，且WorkManager需要Android Context才能运行，默认情况下，本地单元测试没有Context，所以即使没有要测试的直接界面元素，也必须使用界面测试。

<br>

测试 worker 需要不同的工作构建器。WorkManager API 提供两种不同的构建器：
TestWorkerBuilder
TestListenableWorkerBuilder

借助这两个构建器都可以测试 worker 的业务逻辑。对于 CoroutineWorkers（例如 CleanupWorker、BlurWorker 和 SaveImageToFileWorker），请使用 TestListenableWorkerBuilder 进行测试，因为它会处理协程的线程复杂性。

<br><br>

## 第八部分View和Compose

### Android View 和 View中的Compose

在工业级企业开发中，极少有商业 App 能一夜之间将数百万行旧 XML 代码完全重构。渐进式迁移（Progressive Migration） 是唯一的工程落地路径。
本单元的核心目标是掌握 View 系统与 Compose 声明式 UI 的双向互操作性，实现新老代码的无缝缝合与平滑过渡。

#### 使用View构建Android应用

在compose模板创建项目时，会默认全部使用compose，从而默认删除了布局layout文件夹，所以需要创建安卓资源目录然后再在其中创建布局文件（xml格式）（同时需要导入对应的依赖）

1. 核心布局组件：ConstraintLayout（约束布局）
   在传统的 XML 中，为了防止多层嵌套导致手机卡顿，谷歌推出了 ConstraintLayout。它的核心思想是：通过相对约束确定每一个控件的 X 轴和 Y 轴位置。
   
   ```
   <!-- 将当前控件的【顶部】对齐到目标控件的【底部】 -->
   app:layout_constraintTop_toBottomOf="@id/target_view_id"
   ```

<!-- 将当前控件的【左边(Start)】对齐到目标控件的【左边(Start)】 -->

app:layout_constraintStart_toStartOf="@id/target_view_id"

<!-- 将当前控件的【右边(End)】对齐到目标控件的【左边(Start)】 -->

app:layout_constraintEnd_toStartOf="@id/target_view_id"

<!-- 宽度设为 0dp (MATCH_CONSTRAINT)，表示让宽度自动撑满左右约束之间的距离 -->

android:layout_width="0dp"

```
对标 Compose：这相当于 Compose 中的 Modifier.align() 或者 ConstraintLayout 组合项。

<br>

2. Guideline（辅助线）
它是一个只在设计阶段可见、运行在手机上完全透明的隐形参考线。

1️⃣固定边距辅助线（如左侧 16dp 留白线）：
```

<androidx.constraintlayout.widget.Guideline
    android:id="@+id/guideline_left"
    android:layout_width="wrap_content"
    android:layout_height="wrap_content"
    android:orientation="vertical"
    app:layout_constraintGuide_begin="16dp" /> <!-- 距离左侧固定 16dp -->

```
2️⃣百分比中线（如屏幕中央 50% 划分线）：
```

<androidx.constraintlayout.widget.Guideline
    android:id="@+id/guideline_middle"
    android:layout_width="wrap_content"
    android:layout_height="wrap_content"
    android:orientation="vertical"
    app:layout_constraintGuide_percent="0.5" /> <!-- 永远停在屏幕宽度 50% 的位置 -->

```
<br>

3. 传统视图绑定ViewBinding（取代 findViewById）
在传统 XML 开发中，我们要想在 Kotlin 代码里拿到 XML 控件，最早是用 findViewById(R.id.header_title)（极其容易写错 ID 导致空指针崩溃）。现代传统开发使用 ViewBinding。

1️⃣工作原理
只要你在 build.gradle.kts 中开启 buildFeatures { viewBinding = true }，系统就会根据你的 XML 文件名，自动生成一个 Binding 绑定类：
布局文件：fragment_entry_dialog.xml
自动生成的类：FragmentEntryDialogBinding

2️⃣在Fragment中的标准写法（防内存泄漏）
```

class EntryDialogFragment : BottomSheetDialogFragment() {

    // 1. 声明可空的内部 _binding
    private var _binding: FragmentEntryDialogBinding? = null
    // 2. 声明非空的只读 binding 供内部使用
    private val binding get() = _binding!!
    //每次你在代码里访问 binding 时，不要直接取值，而是去实时运行一次 get() 里面的代码——把 _binding 强行当作非空对象返回给我！
    //重点问答：为什么不能直接写 private val binding = _binding!! ？
    //如果你去掉 get()，写成 private val binding = _binding!!：
    //这行代码会在 EntryDialogFragment 刚被 new 出来（初始化）的时候就立即执行。
    //但此时 _binding 还是 null！一启动就会 直接报空指针崩溃（NullPointerException）。
    //加了 get() 后，只有当你真正去调用 binding.headerTitle 时，它才会去取值。
    
    
    override fun onCreateView(
        inflater: LayoutInflater,
        container: ViewGroup?,
        savedInstanceState: Bundle?
    ): View {
        // 3. 展开 XML 并生成 binding 实例
        _binding = FragmentEntryDialogBinding.inflate(inflater, container, false)
        return binding.root
        //FragmentEntryDialogBinding 这个类名是Android 编译器根据你的 XML 文件名 自动生成 的,inflate函数的作用是把 XML 文本文件翻译成内存里的 Java/Kotlin View 对象。
    }
    
    override fun onViewCreated(view: View, savedInstanceState: Bundle?) {
        super.onViewCreated(view, savedInstanceState)
    
        // 4. 直接通过点语法访问 XML 中的控件（ID 为 header_title 的控件变成了 headerTitle）
        binding.headerTitle.text = "Type of juice"
    }
    
    override fun onDestroyView() {
        super.onDestroyView()
        // 5. 必须在 onDestroyView 中置空，防止 Fragment 视图泄露！
        _binding = null 
    }

}

```
<br><br><br>

#### 将Compose添加到基于View的应用
项目整体是旧的XML/Fragment架构，在某个部分使用Compose替代原本繁琐的XML控件。

在传统的XML项目中是默认没有启用Compose编译器的，要在旧项目中写 Compose，必须先
**修改 app/build.gradle.kts**。

**修改示例：**
```

// app/build.gradle.kts
android {
    // ... 其他配置 ...

    buildFeatures {
        viewBinding = true // 保持旧项目的 ViewBinding 正常工作
        compose = true     // 1. 开启 Compose 编译开关
    }
    
    composeOptions {
        // 2. 指定 Kotlin 与 Compose 编译器的匹配版本
        kotlinCompilerExtensionVersion = "1.5.1" 
    }

}

dependencies {
    // 3. 引入 Compose BOM 依赖阵列
    val composeBom = platform("androidx.compose:compose-bom:2024.02.00")
    implementation(composeBom)

    // 4. 引入 Compose UI 核心库
    implementation("androidx.compose.ui:ui")
    implementation("androidx.compose.material3:material3")
    implementation("androidx.compose.ui:ui-tooling-preview")

}

```
<br><br>

在传统 XML 布局中，我们不需要再写大量的 TextView、Button 或 RatingBar，而是放置一个 ComposeView 容器，充当 Compose 的“画布”。

ComposeView 需要在 Fragment 的 onCreateView 或 onViewCreated 中进行挂载。


**如下是将Compose添加到基于View应用的操作步骤**
1. 步骤一：修改 XML 布局，插入 ComposeView 占位符
```

<androidx.compose.ui.platform.ComposeView
        android:id="@+id/compose_view"
        android:layout_width="0dp"
        android:layout_height="wrap_content"
        app:layout_constraintTop_toBottomOf="@id/header_title"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintEnd_toEndOf="parent" />

```
2. 步骤二：用Compose编写表单组件（在新的kotlin文件中编写）

3. 步骤三：在Fragment中挂载Compose并治理生命周期
利用 ViewBinding 找到 compose_view，并调用 setContent 把上面的 Compose 表单挂载进去。

编写示例：
```

class EntryDialogFragment : BottomSheetDialogFragment() {

    private var _binding: FragmentEntryDialogBinding? = null
    private val binding get() = _binding!!
    
    // 拿到共享的 ViewModel
    private val entryViewModel: EntryViewModel by activityViewModels()
    
    override fun onCreateView(
        inflater: LayoutInflater,
        container: ViewGroup?,
        savedInstanceState: Bundle?
    ): View {
        _binding = FragmentEntryDialogBinding.inflate(inflater, container, false)
        return binding.root
    }
    
    override fun onViewCreated(view: View, savedInstanceState: Bundle?) {
        super.onViewCreated(view, savedInstanceState)
    
        // 操作 ComposeView
        binding.composeView.apply {
    
            // ⚠️ 极其关键：设置 Compose 组合的销毁策略！
            // 确保 Compose 的生命周期跟随 Fragment 视图的 viewLifecycleOwner
            setViewCompositionStrategy(
                ViewCompositionStrategy.DisposeOnViewTreeLifecycleDestroyed
            )
    
            // 在 setContent 中塞入纯 Compose UI
            setContent {
                MaterialTheme {
                    EntryDialogForm(
                        onSaveClick = { name, rating ->
                            // 调用 ViewModel 保存数据
                            entryViewModel.saveJuice(name, rating)
                            // 保存完后关闭 Dialog 弹窗
                            dismiss()
                        }
                    )
                }
            }
        }
    }
    
    override fun onDestroyView() {
        super.onDestroyView()
        _binding = null // 斩断 ViewBinding 引用防止内存泄漏
    }

}

```
<br>

4. **核心原理解析：写 setViewCompositionStrategy的原因？**
1️⃣默认行为（DisposeOnDetachedFromWindow...）：
ComposeView 默认会在从屏幕 Window 剥离（Detach） 的瞬间销毁组合（Composition）。
2️⃣Fragment 的生命周期痛点：
在 Fragment 发生页面跳转或被压入后台栈（BackStack）时，Fragment 的视图（View）会被剥离，但 Fragment 实例本身还活着。如果使用默认策略，Compose 会在页面切后台时提前把 UI 状态销毁掉，导致页面切回来时内容变空白或状态丢失。
3️⃣DisposeOnViewTreeLifecycleDestroyed 的作用：
它明确告知 Compose：“请绑定 Fragment 的 viewLifecycleOwner（视图生命周期）。只有当 Fragment 正式回调 onDestroyView() 时，你才可以真正销毁 Compose 组合！”
```


### Compose中的View
#### 在 Compose 中使用 View Interoperability
要在 Compose 的声明式世界里摆放一个传统的命令式 View，必须使用 AndroidView 可组合项。
AndroidView() 可组合函数会在可组合函数中创建 View 元素或层次结构。

<br>

1. AndroidView 可组合函数接受四个参数，包含了3个最重要的闭包参数：

|参数名|执行时机|核心职责
|:--|:--|:--
|1️⃣factory |仅在首次进入组合树（Composition）时执行 1 次。|用代码 new 出传统的 View 对象，并设置一次性的监听器/初始配置。
|2️⃣update |每次闭包内捕获的 Compose State 改变触发重绘时执行。|负责把 Compose 的最新状态传递给传统 View（实现“Compose 驱动 View”）。
|3️⃣onRelease|当该 View 彻底离开屏幕/离开组合树（Disposition）时执行。|销毁资源、取消网络加载、停止动画，防止内存泄漏。

语法示例：
```
@Composable
fun <T : View> AndroidView(
    factory: (Context) -> T,           // 1. 创建闭包（仅执行 1 次）
    modifier: Modifier = Modifier,
    update: (T) -> Unit = NoOpUpdate,  // 2. 更新闭包（重绘时多次执行）
    onRelease: (T) -> Unit = NoOpUpdate// 3. 释放闭包（离开页面时执行）
)
```

<br><br>

2. 用 AndroidViewBinding 在 Compose 中加载一整块 XML 布局
不想用 Kotlin 代码去 new 控件，而是想直接把一整块已经写好的 XML 文件（如 layout_custom_card.xml）丢进 Compose 里，可以使用 AndroidViewBinding。

步骤如下：
1️⃣添加依赖
```
// app/build.gradle.kts
dependencies {
    implementation("androidx.compose.ui:ui-viewbinding")
}
```
2️⃣有一个XML布局时，系统会自动生成它的Binding。
假设你有一个 XML 布局叫 layout_custom_card.xml，系统会自动生成 LayoutCustomCardBinding.

语法示例如下：
```
import androidx.compose.runtime.Composable
import androidx.compose.ui.Modifier
import androidx.compose.ui.viewinterop.AndroidViewBinding
import com.example.juicetracker.databinding.LayoutCustomCardBinding

@Composable
fun CustomXmlCardInCompose(
    titleText: String,
    onButtonClick: () -> Unit,
    modifier: Modifier = Modifier
) {
    AndroidViewBinding(
        // 1. 传入自动生成的 Binding inflate 函数
        factory = LayoutCustomCardBinding::inflate,
        modifier = modifier,
        
        // 2. 在 update 闭包里，可以直接点语法拿到 XML 里的控件！
        update = {
            // this 作用域就是 LayoutCustomCardBinding 实例
            this.textViewTitle.text = titleText
            this.btnAction.setOnClickListener {
                onButtonClick()
            }
        }
    )
}
```


<br>

#### 注：该部分不要看preview的效果，而是直接看原md文档，其表示效果更好更美观

总结：
                ┌── 简单单个控件 (如 WebView/RatingBar) ──> 使用 AndroidView
               │                                            ├─ factory  (new 实例 + 加载监听)
               │                                            ├─ update   (状态重绘更新)
嵌入传统 View ──┤                                            └─ onRelease(资源回收)
               │
               └── 一整块复杂 XML 布局文件 ────────────────> 使用 AndroidViewBinding
                                                            └─ factory = YourBinding::inflate
<br>