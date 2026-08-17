# 第二部分：构建应用界面

## Kotlin 基础知识

### 在 Kotlin 中编写条件

1. 比较运算符：
   等于：==
   小于：<
   大于：>
   小于或等于：<=
   大于或等于：>=
   不等于：!=
2. else语句会在前面所有条件控制语句都不符合时自动执行。
3. when语句处理多个条件时，使用逗号隔开条件，且只要满足一个条件就会执行对应的正文部分。
4. 使用 is 关键字可以用来检查数据的类型
5. 正文仅包含一个返回值或表达式，您可以移除大括号

#### 本节小结

在 Kotlin 中，可以使用 if/else 或 when 条件来实现分支。
仅当 if 分支条件中的布尔表达式返回 true 值时，系统才会执行 if/else 条件中的 if 分支的正文。
仅当前面的 if 或 else if 分支返回 false 值时，系统才会执行 if/else 条件中的后续 else if 分支。
仅当前面的所有 if 或 else if 分支均返回 false 值时，系统才会执行 if/else 条件中的最后一个 else 分支。
当分支数量超过两个时，建议使用 when 条件来替换 if/else 条件。
您可以在 when 条件中使用英文逗号 (,)、in 范围和 is 关键字来编写更复杂的条件。
if/else 和 when 条件可以用作语句或表达式。

---

### 在 Kotlin 中使用可为 null 性

- Kotlin 中声明可为 null 的变量，需要在相应类型的末尾添加 ? 运算符。
- 存在不可为 null 的变量，所以要与可为 null 的变量分开定义，不要混淆
- 在访问变量的成员时（即使用"."来访问时），该变量不能为 null，否则直接访问会编译报错；Kotlin 会强制对可为 null 类型强制执行 null 检查（用 !! 断言绕过时，若变量实际为 null 才会在运行时崩溃）
- 安全调用运算符 "?." 可以访问可为 null 变量的方法和属性，不会导致崩溃
- 也可以使 "!!" 非 null 断言运算符加上 "." 来访问可为 null 的变量的方法和属性。但是变量确实为 null 时，使用该运算符可能会抛出 NullPointerException 错误，在异常未被处理时，运行报错。（异常处理后能正常运行）

#### 使用 if-else 语句来执行 null 检查

- 可以在if/else语句中用if分支来执行null检查，if语句后的正文内容会假定变量不是 null。因此，在这个主体中，您可以随意访问变量的方法或属性
- 在else语句的正文部分会假定变量为 null。因此，在这个主体中，您可以添加应在变量为 null 时运行的语句。else 分支是可选的。当 null 检查失败时，您只能使用 if 条件来运行 null 检查，而不执行默认操作。
- 可以将 null 检查与 if/else 表达式结合使用，以将可为 null 的变量转换为不可为 null 的变量。
- 在if/else语句的主体的最后一行要使用会生成不可为 null 类型的表达式或值，以便在 null 检查通过或失败时，将该表达式或值赋给不可为 null 的变量。

---

#### 使用 Elvis 运算符（?:）

- 可以与 ?: 安全调用运算符搭配使用。这样可以在 ?. 安全调用运算符返回 null 时添加默认值。
  示例如下：

```kotlin
val lengthOfName = favoriteActor?.length ?: 0
```

#### 本节小结

可以将变量设置为 null，以表示该变量不存储任何值。
不可将 null 赋给不可为 null 的变量。
可将 null 赋给可为 null 的变量。
若要访问可为 null 的变量的方法或属性，您需要使用 ?. 安全调用运算符或 !! 非 null 断言运算符。
您可以将 if/else 语句与 null 检查搭配使用，以在不可为 null 的上下文中访问可为 null 的变量。
您可以使用 if/else 表达式将可为 null 的变量转换为不可为 null 类型。
您可以使用 if/else 表达式或 ?: Elvis 运算符，在可为 null 的变量为 null 时，提供默认值。

---

### 在 Kotlin 中使用类和对象

#### 定义类

- 不要使用 Kotlin 关键字，其他均可作为类的名称
- 使用 PascalCase 大小写形式编写，每个单词的首字母大写，且各个单词之间无空格
- 类的组成部分：属性，方法，构造函数
- 属性：用于指定类对象属性的变量。
  方法：包含类的行为和操作的函数。
  构造函数：一种特殊的成员函数，用于在定义类的整个程序中创建类的实例。

#### 创建类的实例
- 方法与定义变量的方式类似。您可以使用 val 关键字来创建不可变变量，使用 var 关键字来创建可变变量。
- 使用 val 关键字定义变量来引用对象时，变量本身为只读（不能重新赋值指向其他对象），但类对象仍然是可变的（仍可更新其对象属性来更改对象的状态）

```kotlin
val smartTvDevice = SmartDevice()
```

#### 定义类方法
- 类中定义方法（函数）的语法与此前定义函数的语法相同，区别仅在于其被称为成员函数或方法，用于表示类的行为
- 要在类的外部调用类方法，请以类对象开头，后面依次跟 . 运算符、函数名称和一对圆括号。

#### 定义类属性

- 用于定义属性和变量的语法相同
- 没有为属性定义 getter 和 setter 函数，Kotlin 编译器会在内部创建这些函数。
- 想读取 get() 函数中的属性值或更新 set() 函数中的值，您需要使用对应属性的后备字段。该字段是由 Kotlin 编译器自动生成，并通过 field 标识符来引用。
- 如果要更新 set() 函数中的属性值，可使用 set() 函数的形参（称为 value 形参），并将其赋给 field 变量

#### 定义构造函数

- 构造函数的主要用途是指定类对象的创建方式。
- 默认构造函数不含形参，构造函数中没有任何注解或可见性修饰符时，可以移除 constructor 关键字。若未定义任何构造函数，默认构造函数会自动生成。
  其示例：

```kotlin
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

#### 实现类的关系

- 在类的关键字（class）前添加 open 关键字，使其具有扩展性（可被继承）

- 创建子类的语法是从创建类标头开始。在构造函数的右圆括号后面，依次跟空格、冒号、另一个空格、父类名称以及一对圆括号。

- 继承的关键字是冒号":"

```kotlin
class SmartTvDevice(deviceName: String, deviceCategory: String) :
    SmartDevice(name = deviceName, category = deviceCategory) {
}
```

- SmartTvDevice 的 constructor 定义没有指定属性是可变的还是不可变的，这意味着，deviceName 和 deviceCategory 形参只是 constructor 形参，而不是类属性。您无法在类中使用这些形参，只能将其传递给父类构造函数。
1. 使用继承，需要在类之间建立关系，对象继承自某个类，也会是该类的实例
- IS-A 关系，父类可执行的操作，子类也可执行

- IS-A 关系指的是继承。
  HAS-A 关系指的是组合。
  Kotlin 中任何一个非抽象类默认都是不可被继承的（类默认是 final 的，需加 open 关键字才可被继承）
2. 替换子类中的父类方法
   使用override关键字，override 关键字会告知 Kotlin 运行时去执行子类所定义方法中包含的代码。

3. 使用 super 关键字在子类中重复使用父类代码
   从子类调用父类中被替换的方法，需要使用super关键字，从父类调用方法与从类外部调用该方法类似。语法是以 super 关键字开头，后面依次跟 . 运算符、函数名称和一对圆括号。

4. 替换子类中的父类属性
   与方法类似，使用同样的步骤来替换属性

#### 可见性修饰符

- 可在类中隐藏自己的属性和方法，防止在类外未经授权的访问。
  可在软件包中隐藏类和接口，防止在软件包外未经授权的访问。

**Kotlin 提供了以下四种可见性修饰符：**

- public：默认的可见性修饰符。可让系统在任何位置访问声明。对于您想在类外部使用的属性和方法，请标记为 public。

- private：可让系统在相同类或源文件中访问声明。
  某些属性和方法可能仅在类的内部使用，而且您不一定想让其他类使用。您可以使用 private 可见性修饰符标记这些属性和方法，以确保其他类不会意外访问它们。

- protected：可让系统在子类中访问声明。对于您想在定义它们的类及其子类中使用的属性和方法，请使用 protected 可见性修饰符进行标记。

- internal：可让系统在相同模块中访问声明。internal 修饰符与 private 类似，但您可以从类的外部访问内部属性和方法，只要是在相同模块中进行访问即可。

---

- 模块（module）是源文件和构建设置的集合，可让您将项目划分为独立的功能单元。您的项目可以包含一个或多个模块。您可以独立构建、测试和调试每个模块。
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

#### 类或构造函数的属性或方法可供访问的位置

| 修饰符         | 可在相同类中访问 | 可在子类中访问 | 可在相同模块中访问 | 可在模块之外访问 |
|:----------- |:--------:|:-------:|:---------:|:--------:|
| `private`   | ✓        | X       | X         | X        |
| `protected` | ✓        | ✓       | X         | X        |
| `internal`  | ✓        | ✓       | ✓         | X        |
| `public`    | ✓        | ✓       | ✓         | ✓        |

---

#### 定义属性委托

> 个人理解：每一个属性的 set 函数内都要写一遍范围检查代码，太重复了。可以写一个通用的“范围管理器”，然后将所有属性都委托给它进行管理。

- Kotlin 中的属性使用后备字段在内存中存储值。可以使用 field 标识符来引用该字段。

- 创建属性委托的语法是以变量声明开头，后面依次跟 by 关键字以及用于为属性处理 getter 和 setter 函数的委托对象。

- 好处：
  代码零重复（DRY 原则）：原本要在音量、频道、亮度里写三遍的范围验证逻辑，现在只在 RangeRegulator 里写了一次。
  极度清晰的属性声明：在声明属性时，通过 by RangeRegulator(...) 一眼就能看出这个属性的初始值和范围限制。

#### 本节小结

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

### 在 Kotlin 中使用函数类型和 lambda 表达式

#### 将函数存储在变量中

将函数作为值来引用，需要使用函数引用运算符(::)

```kotlin
fun main() {
    val trickFunction = ::trick
}

fun trick() {
    println("No treats!")
}
```

#### 将函数用作数据类型

1. 要指定函数参数的类型或返回值类型时，需要用到如下例所示的表达函数类型的语法。

```kotlin
val treat: () -> Unit = {
    println("Have a treat!")
}
```
- trick 变量的数据类型为 () -> Unit。圆括号为空，因为函数没有任何参数。返回值类型为 Unit，因为函数不返回任何内容。如果您的参数接受两个 Int 参数并返回 Int，则其数据类型为 (Int, Int) -> Int。
2. 将函数用作返回值类型
- 函数是一种数据类型，因此您可以像使用任何其他数据类型一样使用函数。您甚至可以从其他函数返回函数。

```kotlin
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
lambda 表达式中无法使用 return 关键字，函数中的最后一个表达式的结果将成为返回值。

![CpImages/image-0.png](../CpImages/image-0.png)

```kotlin
fun trickOrTreat(isTrick: Boolean, extraTreat: (Int) -> String): () -> Unit {
    if (isTrick) {
        return trick
    } else {
        println(extraTreat(5))
        return treat
    }
}

```
4. 可视为 null 的函数类型

与其他数据类型一样，函数类型可声明为可为 null。在这些情况下，变量可以包含函数，也可以为 null。

如需将函数声明为可为 null，请用圆括号括住函数类型，并在右圆括号外后接 ? 符号。例如，如果您想让 () -> String 类型可为 null，则将其声明为 (() -> String)? 类型

![CpImages/image-1.png](../CpImages/image-1.png)

#### 使用简写语法编写 lambda 表达式
1. 省略参数名称
函数只有一个参数，而未提供名称时，Kotlin 会隐式为其分配 it 名称，因此您可以省略参数名称和 -> 符号
![CpImages/image-2.png](../CpImages/image-2.png)

2. 将 lambda 表达式直接传入函数
![CpImages/image-3.png](../CpImages/image-3.png)

3. 使用尾随 lambda 语法
当函数类型是函数的最后一个参数时，可以将 lambda 表达式放在右圆括号后面以调用函数
![CpImages/image-4.png](../CpImages/image-4.png)

#### 使用 repeat() 函数
如果一个函数会返回或接受另一个函数作为实参，该函数就称为高阶函数。
repeat() 函数就是一种高阶函数，是使用函数表达 for 循环的简写模式
```kotlin
repeat(times: Int, action: (Int) -> Unit)

```
- times 参数是操作应发生的次数，action 参数是一个函数，它接受单个 Int 参数并返回 Unit 类型的函数。action 函数的 Int 参数是到目前为止已执行的操作次数，第一次迭代是零，第二次是 1
repeat 函数类似 for 循环如下：
![CpImages/image-5.png](../CpImages/image-5.png)

#### 本节小结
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


## 为应用添加按钮
### 创建交互式 Dice Roll 应用
1. 添加 Image 可组合函数
2. 添加 Button 可组合函数
相关示例
```kotlin
Button(onClick = { result = (1..6).random() }) {
    Text(stringResource(R.string.roll))
}
```
3. Spacer 可组合函数
- Spacer 接受 Modifier 作为形参。
4. 使用 random() 方法生成随机数字
```kotlin
result = (1..6).random()

```
5. 默认情况下，可组合函数是无状态的，这意味着它们不存储值，并且可随时被系统重组，从而导致值被重置。可使用 remember 函数将对象存储在内存中。
语法示例如图：
![CpImages/image-6.png](../CpImages/image-6.png)

#### 本节小结
- 定义可组合函数。
- 使用组合创建布局。
- 使用 Button 可组合函数创建按钮。
- 导入 drawable 资源。
- 使用 Image 可组合函数显示图片。
- 使用可组合函数构建交互式界面。
- 使用 remember 可组合函数将组合中的对象存储到内存中。
- 使用 mutableStateOf() 函数刷新界面以创建可观察对象。

### 使用 Android 中的调试程序
将调试程序连接到应用。
在连接了调试程序的情况下启动应用。
熟悉调试程序窗格。
设置断点。
从调试程序继续运行程序。
使用 Step Into 按钮。
使用 Step Over 按钮。
使用 Step Out 按钮。
使用调试程序检查变量。


## 与界面和状态交互
### Compose 中的状态
#### 接受用户的输入内容
文本框的使用
示例：
```kotlin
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

#### 在 Compose 中使用状态
- 应用中的状态是指可以随时间变化的任何值。

#### 组合
- “组合”是对 Compose 在执行可组合项时所构建界面的描述。
- 如果发生状态更改，Compose 会使用新状态重新执行受影响的可组合函数，从而创建更新后的界面。这一过程称为“重组”。重组是修改组合的唯一方式
- 可以使用 State 和 MutableState 类型让应用中的状态可被 Compose 观察或跟踪。
- 前者类型是不可变的，只能读取值；后者类型是可变的，返回的值会保持状态，值可变，可观察

#### 使用 remember 函数保持状态
不保存可组合项会导致其在重组期间重置状态
使用示例如下：
```kotlin
var amountInput by remember { mutableStateOf("") }

```
#### 修改外观
1. 向文本框添加标签
```kotlin
TextField(
    //...
    label = { }
)
```
2. 将文本框从多行压缩成可水平滚动的单行
```kotlin
TextField(
    // ...
    singleLine = true,
)
```
3. 配置屏幕上显示的键盘
```kotlin
import androidx.compose.foundation.text.KeyboardOptions

TextField(
    // ...
    keyboardOptions = KeyboardOptions(/*传入参数 keyboardType*/),
)
```
#### 状态提升
从可组合函数中提取状态后，生成的可组合函数称为无状态函数

无状态可组合函数是指不存储自身状态的可组合函数。它会显示作为输入实参提供给它的任何状态。

应该提升状态的情况：
- 与多个可组合函数共享状态。
- 创建可在应用中重复使用的无状态可组合项。

#### 本节小结
应用中的状态是指可以随时间变化的任何值。
“组合”是对 Compose 在执行可组合项时所构建界面的描述。Compose 应用调用可组合函数，以将数据转换为界面。
初始组合是指 Compose 会在首次执行可组合函数时创建界面。
重组过程会再次运行相同的可组合项，以便在其数据发生变化时更新树。
状态提升是一种将状态移到其调用方以使组件变为无状态的模式。


### 设置操作按钮
![CpImages/image-7.png](../CpImages/image-7.png)

使用语法示例如下：
```kotlin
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
- 使用的是数字键盘，操作按钮是 Next

### 添加开关
1. 切换开关具有两种状态，可让用户在两个选项之间进行选择。切换开关由滑道、滑块和可选图标组成
2. Switch 可组合项
```kotlin
Switch(
    checked = roundUp,
    onCheckedChange = onRoundUpChanged,
)

```
![CpImages/image-8.png](../CpImages/image-8.png)

3. 向上取整
- kotlin.math.ceil(x) 函数会对给定值进行向上取整。
- 此函数可以接受 Double 或 Float 数字

### 添加对横屏显示的支持
- 向修饰符添加 .verticalScroll(rememberScrollState())，使列能够垂直滚动。rememberScrollState() 会创建并自动记住滚动状态。
```kotlin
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

### 向文本字段添加前置图标
- 添加一个名为 leadingIcon 的参数，类型为 Int，并使用 @DrawableRes 为其添加注解。
```kotlin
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
```kotlin
TextField(
    value = value,
    leadingIcon = { Icon(painter = painterResource(id = leadingIcon), contentDescription = null) },
    //...
)

```
### 编写自动化测试
自动化测试的类型：
1. 本地测试：
本地测试是一种自动化测试，可直接测试一小段代码，以确保其能够正常运行。借助本地测试，您可以测试函数、类和属性。本地测试在工作站上执行，这意味着它们在开发环境中运行，不需要使用实体设备或模拟器。

2. 插桩测试：
在 Android 开发环境中，插桩测试是一种界面测试。借助插桩测试，您可以测试应用中依赖于 Android API 及其平台 API 和服务的部分。
与本地测试不同，界面测试会启动应用的全部或部分内容、模拟用户互动，并检查应用响应是否适当。

本地测试：
编写测试代码时需要先将对应的类和方法先设置为公开状态（可见性修饰符更改，internal 的可见性即可实现在同模块中进行访问），加上对应的注解（@VisibleForTesting），但会向其他元素指明该方法仅为测试目的而公开。

写本地测试时对应的 test 目录要求的软件包结构与应用代码所在的目录相同

以方法的形式编写自动化测试。
使用 @Test 为方法添加注解。这样一来，编译器就能知道相应方法属于测试方法，从而相应地运行该方法。

插桩测试：
插桩测试会测试应用的实际实例及其界面，所以必须设置界面内容，类似于主程序中的 onCreate() 方法中设置的内容


断言方法都是JUnit API下的方法.使用时需要导入对应的包和依赖
使用断言方法 assertTrue()/assertFalse() 来判断某个条件是否为真/假，不符合的话会抛出错误，从而实现自动化测试的反馈。
assertEquals() 方法用来判断对应的条件是否满足（内部参数为预期的值和检验的变量），反馈方式同上。
assertNotEquals() 方法类似
assertExists() 方法用于判定组件是否存在

UI 自动化测试的三段式命名法：`目标对象_前置条件_触发的动作_预期的结果`（各部分用下划线连接）

### 练习题相关的问题

暂无
