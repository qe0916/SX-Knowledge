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

#####  总结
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
- 在类的关键字（class）前添加open关键字，使其具有扩展性
- 创建子类的语法是从创建类标头开始。在构造函数的右圆括号后面，依次跟空格、冒号、另一个空格、父类名称以及一对圆括号。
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
| 修饰符 | 可在相同类中访问 | 可在子类中访问 | 可在相同模块中访问 | 可在模块之外访问 |
| :--- | :---: | :---: | :---: | :---: |
| `private` | ✓ | X | X | X |
| `protected` | ✓ | ✓ | X | X |
| `internal` | ✓ | ✓ | ✓ | X |
| `public` | ✓ | ✓ | ✓ | ✓ |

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
|TopAppBar	|标题靠左，小尺寸。	|最普通的二级子页面。|
|CenterAlignedTopAppBar	|标题在正中间，小尺寸。	|应用的主入口页面。|
|MediumTopAppBar	|标题较大偏左，向下滚动时可折叠变小。	|个人中心页、中等信息密度的列表页。|
|LargeTopAppBar	|标题极大偏左，向下滚动时可折叠变小。	|视觉冲击力强的大图/详情页（类似微博、网易云音乐歌手页）。|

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
