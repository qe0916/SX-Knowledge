# Kotlin

## 第一部分 HelloWorld
### 1. HelloWorld
``` kotlin
fun main() {
    println("Hello, world!")
    // Hello, world!
}
```
- 在kotlin中fun用于声明函数
- main（）是程序的起点
- 程序写在大括号{}内
- println和print函数负责将它们的参数打印到标准输出
  
### 2. 变量
- 只读变量Val
- 可变变量Var,其值可以在声明后重新分配
- 赋值算符 =

```kotlin
val popcorn = 5    // There are 5 boxes of popcorn
val hotdog = 7     // There are 7 hotdogs
var customers = 10 // There are 10 customers in the queue
// Some customers leave the queue
customers = 8
println(customers)
// 8
```

### 3. 字符串模板
- 使用字符串表达式来访问存储变量和其他对象中的数据内容并转换为字符串
- 字符串值指一串双引号中的字符序列
- 模板表达式以美元符号开头 " $
- 评估模板表达式中的一段代码时，将代码置于美元符号后的大括号内 {}
- 多个变量时要有多个对应的 $ 符号
示例

```kotlin
    val customers = 10
    println("There are $customers customers")
    // There are 10 customers

    println("There are ${customers + 1} customers")
    // There are 11 customers
```

### 待补充：字符串类型及字符


## 第二部分：基础类型
### 1. 类型
- kotlin中的每个变量和数据结构都有一个类型，决定了其具备的功能和属性
- kotlin能根据变量被赋予的值推断出它的类型，该能力称为类型推断
```
// Some customers leave the queue
customers = 8

customers = customers + 3 // Example of addition: 11
customers += 7            // Example of addition: 18
customers -= 3            // Example of subtraction: 15
customers *= 2            // Example of multiplication: 30
customers /= 3            // Example of division: 10

println(customers) // 10
```

| 类别 | 基本类型 | 示例代码 |
| :--- | :--- | :--- |
| 整数 | `Byte`, `Short`, `Int`, `Long` | `val year: Int = 2020` |
| 无符号整数 | `UByte`, `UShort`, `UInt`, `ULong` | `val score: UInt = 100u` |
| 浮点数 | `Float`, `Double` | `val currentTemp: Float = 24.5f`, `val price: Double = 19.99` |
| 布尔值 | `Boolean` | `val isEnabled: Boolean = true` |
| 字符 | `Char` | `val separator: Char = ','` |
| 字符串 | `String` | `val message: String = "Hello, world!"` |

在第一次读取前要对变量进行初始化，否则会报错
声明而不初始化，只需要指定其类型，声明格式示例：
```
// Variable declared without initialization
val d: Int
// Variable initialized
d = 3

// Variable explicitly typed and initialized
val e: String = "hello"

// Variables can be read because they have been initialized
println(d) // 3
println(e) // hello
```

### 待补充：扩展运算符

### 待补充：类型概览

## 第三部分：集合
- 数据分组为结构方便后续管理
### 1. 集合类型
Kotlin 包含以下用于对元素进行分组的集合类型：

| 集合类型 | 描述 |
| :--- | :--- |
| **列表 (Lists)** | 有序的元素集合。 |
| **集合 (Sets)** | 唯一且无序的元素集合。 |
| **映射 (Maps)** | 键值对（Key-Value pairs）集合，其中键（Key）是唯一的，且每个键只映射到一个对应的值（Value）。 |

集合类型均可为可变或只读

### 2. list列表
- 列表按添加顺序来存储物品（数据），并且允许重复（数据）
- 创建可变列表（MutableList），可以使用mutableListOf（）函数 
- 在创建列表时，Kotlin 可以推断存储的物品类型。要明确声明类型，请在列表声明后用斜括号添加类型：<>

创建示例：
```
// Read only list
val readOnlyShapes = listOf("triangle", "square", "circle")
println(readOnlyShapes)
// [triangle, square, circle]

// Mutable list with explicit type declaration
val shapes: MutableList<String> = mutableListOf("triangle", "square", "circle")
println(shapes)
// [triangle, square, circle]
```

- 为了防止不想要的修改，你可以通过将可变列表赋值给一个 :List 来创建只读视图:
```
val shapes: MutableList<String> = mutableListOf("triangle", "square", "circle")
val shapesLocked: List<String> = shapes
```
也被称为投射

- 列表是有序的，访问列表中对应的一个项目时，可以使用索引访问操作符
```
val readOnlyShapes = listOf("triangle", "square", "circle")
println("The first item in the list is: ${readOnlyShapes[0]}")
// The first item in the list is: triangle
```

//大致理解成链表？索引格式同数组类似？

- 获取首尾项，分别使用.first()和.last()函数
这两个函数是扩展函数，要在对象上调用扩展函数，格式为在对象后加上点并写上函数名

```
val readOnlyShapes = listOf("triangle", "square", "circle")
println("The first item in the list is: ${readOnlyShapes.first()}")
// The first item in the list is: triangle
```

- 获取列表物品（数据）数量，使用.count() function:
```
val readOnlyShapes = listOf("triangle", "square", "circle")
println("This list has ${readOnlyShapes.count()} items")
// This list has 3 items
```

- 检验一个数据是否在一个列表中，使用in操作符，返回的是布尔值
```
val readOnlyShapes = listOf("triangle", "square", "circle")
println("circle" in readOnlyShapes)
// true
```  

- 增删数据，分别使用.add()和.remove()函数
```
val shapes: MutableList<String> = mutableListOf("triangle", "square", "circle")
// Add "pentagon" to the list
shapes.add("pentagon") 
println(shapes)  
// [triangle, square, circle, pentagon]

// Remove the first "pentagon" from the list
shapes.remove("pentagon") 
println(shapes)  
// [triangle, square, circle]
```

### 3. Set集合
- 集合无序且只包含唯一元素，重复的元素会被丢弃。 
- 创建只读集合（Set），可以使用SetOf()
- 创建可变集合（MutableSet），可以使用mutableSetOf（）函数
  
- 同列表相同，可推断数据类型，要明确声明数据类型时，格式类似列表
```
// Read-only set
val readOnlyFruit = setOf("apple", "banana", "cherry", "cherry")
// Mutable set with explicit type declaration
val fruit: MutableSet<String> = mutableSetOf("apple", "banana", "cherry", "cherry")

println(readOnlyFruit)
// [apple, banana, cherry]
```

- 相关的可读视图格式类似列表
```
val fruit: MutableSet<String> = mutableSetOf("apple", "banana", "cherry", "cherry")
val fruitLocked: Set<String> = fruit
```

- 集合无序故无法访问特定索引的数据，获取对应数据数量，使用.count()函数
```
val readOnlyFruit = setOf("apple", "banana", "cherry", "cherry")
println("This set has ${readOnlyFruit.count()} items")
// This set has 3 items
```

- 检验一个数据是否在一个集合中，使用in操作符
```
val readOnlyFruit = setOf("apple", "banana", "cherry", "cherry")
println("banana" in readOnlyFruit)
// true
```

- 增删数据
```
val fruit: MutableSet<String> = mutableSetOf("apple", "banana", "cherry", "cherry")
fruit.add("dragonfruit")    // Add "dragonfruit" to the set
println(fruit)              // [apple, banana, cherry, dragonfruit]

fruit.remove("dragonfruit") // Remove "dragonfruit" from the set
println(fruit)              // [apple, banana, cherry]
```


### 4. Map映射
- 其以键值对的方式存储数据，通过键来获取对应的值
- 映射的键必须唯一，值可以重复
- 要创建只读映射（Map），可以使用 mapOf（） 函数。
要创建可变映射（MutableMap），可以使用 mutableMapOf（） 函数。
在创建映射时，Kotlin 可以推断存储物品的类型。要明确声明类型，在映射声明后用角括号添加键和值的类型。例如：键的类型在前，值的类型在后 
<>MutableMap<String, Int>StringInt

- 创建映射示例
```
// Read-only map
val readOnlyJuiceMenu = mapOf("apple" to 100, "kiwi" to 190, "orange" to 100)
println(readOnlyJuiceMenu)
// {apple=100, kiwi=190, orange=100}

// Mutable map with explicit type declaration
val juiceMenu: MutableMap<String, Int> = mutableMapOf("apple" to 100, "kiwi" to 190, "orange" to 100)
println(juiceMenu)
// {apple=100, kiwi=190, orange=100}
```

- 创建只读视图格式类上述两个集合类型
```
val juiceMenu: MutableMap<String, Int> = mutableMapOf("apple" to 100, "kiwi" to 190, "orange" to 100)
val juiceMenuLocked: Map<String, Int> = juiceMenu
```

- 访问映射中的某个值，使用带键的索引访问运算符
```
// Read-only map
val readOnlyJuiceMenu = mapOf("apple" to 100, "kiwi" to 190, "orange" to 100)
println("The value of apple juice is: ${readOnlyJuiceMenu["apple"]}")
// The value of apple juice is: 100
```
###### 补：使用不存在映射中的键来访问键值对时，会显示null

- 增加数据，使用索引访问运算符"[ ]"来向可变映射添加数据
```
val juiceMenu: MutableMap<String, Int> = mutableMapOf("apple" to 100, "kiwi" to 190, "orange" to 100)
juiceMenu["coconut"] = 150 // Add key "coconut" with value 150 to the map
println(juiceMenu)
// {apple=100, kiwi=190, orange=100, coconut=150}
```

- 删除数据，用.remove()函数
```
val juiceMenu: MutableMap<String, Int> = mutableMapOf("apple" to 100, "kiwi" to 190, "orange" to 100)
juiceMenu.remove("orange")    // Remove key "orange" from the map
println(juiceMenu)
// {apple=100, kiwi=190}
```

- 获取数据数量，用.count()函数
```
// Read-only map
val readOnlyJuiceMenu = mapOf("apple" to 100, "kiwi" to 190, "orange" to 100)
println("This map has ${readOnlyJuiceMenu.count()} key-value pairs")
// This map has 3 key-value pairs
```

- 检索某个键是否在映射中，使用.containsKey()函数；
```
val readOnlyJuiceMenu = mapOf("apple" to 100, "kiwi" to 190, "orange" to 100)
println(readOnlyJuiceMenu.containsKey("kiwi"))
// true
```

- 若要获取 Map 的键或值的集合，请分别使用 keys 和 values 属性：
```
val readOnlyJuiceMenu = mapOf("apple" to 100, "kiwi" to 190, "orange" to 100)
println(readOnlyJuiceMenu.keys)
// [apple, kiwi, orange]
println(readOnlyJuiceMenu.values)
// [100, 190, 100]
```

- 键和值是对象属性的示例，想要访问对象的属性，需要在对象后加上点并写上属性名称

- 查找键或值是否在映射中，使用in运算符
```
val readOnlyJuiceMenu = mapOf("apple" to 100, "kiwi" to 190, "orange" to 100)
println("orange" in readOnlyJuiceMenu.keys)
// true

// Alternatively, you don't need to use the keys property
println("orange" in readOnlyJuiceMenu)
// true

println(200 in readOnlyJuiceMenu.values)
// false
```

## 第四部分：控制流（流程控制）
kotlin提供if和when来检查条件表达式
### 1.if(在两者之间做出选择)
- 为真时执行其后的内容
```
val d: Int
val check = true

if (check) {
    d = 1
} else {
    d = 2
}

println(d)
// 1
```

- kotlin没有三元运算符，作为替代，作为一个表达式来使用，且如果对应的执行代码只有一行，大括号是可选的：condition ? then : elseif{}
```
val a = 1
val b = 2

println(if (a > b) a else b) // Returns a value: 2
```

### 2. when（当条件表达式存在多个分支）
- 将要计算的值放在圆括号 `.()` 内。
将分支放在花括号 `.{}` 内。
在每个分支中使用 `->` 来分隔每个检查及其成功后要执行的操作。
`when` 既可以用作语句，也可以用作表达式。语句不会返回任何值，而是执行相应的操作。

- 用作语句时，以下是使用语句的示例：
```
val obj = "Hello"
when (obj) {
    // Checks whether obj equals to "1"
    "1" -> println("One")
    // Checks whether obj equals to "Hello"
    "Hello" -> println("Greeting")
    // Default statement
    else -> println("Unknown")     
}
// Greeting
```

###### 所有分支条件都会依次检查，直到满足其中一个。且只执行第一个符合的分支动作


- 表达式返回一个值，该值可在代码的后续部分使用，如下是示例，该表达式会立即赋值给一个变量，该变量稍后会在 `when` 函数中使用：`println()`
```
val obj = "Hello"    

val result = when (obj) {
    // If obj equals "1", sets result to "one"
    "1" -> "One"
    // If obj equals "Hello", sets result to "Greeting"
    "Hello" -> "Greeting"
    // Sets result to "Unknown" if no previous condition is satisfied
    else -> "Unknown"
}
println(result)
// Greeting
```

- 前面的 `when` 示例都有一个参数。不过，`when` 也可以在没有参数的情况下使用。
这个示例使用了一个不带参数的 `when` 表达式来检查一系列布尔表达式：
```
fun main() {
    val trafficLightState = "Red" // This can be "Green", "Yellow", or "Red"

    val trafficAction = when {
        trafficLightState == "Green" -> "Go"
        trafficLightState == "Yellow" -> "Slow down"
        trafficLightState == "Red" -> "Stop"
        else -> "Malfunction"
    }

    println(trafficAction)
    // Stop
}
```

有参数的示例：
```
fun main() {
    val trafficLightState = "Red" // This can be "Green", "Yellow", or "Red"

    val trafficAction = when (trafficLightState) {
        "Green" -> "Go"
        "Yellow" -> "Slow down"
        "Red" -> "Stop"
        else -> "Malfunction"
    }

    println(trafficAction)  
    // Stop
}
```

### 3.区间
1. 区间：在kotlin中创建区间常用的方法是使用 `..` 运算符，"1..4"等同序列1，2，3，4.
2. 声明一个不包含结束值的区间，可以使用 `..<` 运算符。例如，`1..<4` 等同于序列 1, 2, 3。
3. 声明一个逆序区间，可以使用 `downTo`。例如，`4 downTo 1` 等同于序列 4, 3, 2, 1。
4. 声明一个步长不为 1 的区间，可以使用 `step` 并指定所需的步长值。例如，`1..5 step 2` 等同于序列 1, 3, 5。
5. 也可以对字符（Char）使用区间：
`'a'..'d'` 等同于 'a', 'b', 'c', 'd'
`'z' downTo 's' step 2` 等同于 'z', 'x', 'v', 't'


### 4.循环
- 编程中最常见的两种循环结构是 `for` 和 `while`。使用 `for` 循环遍历一系列数值并执行操作；使用 `while` 循环持续执行某项操作，直到满足特定条件为止。

1. For

- 将迭代器和范围放在括号中，并使用关键字。在大括号中添加你想要完成的操作：()in{}
使用示例
```
for (number in 1..5) { 
    // number is the iterator and 1..5 is the range
    print(number)
}
// 12345
```

- 集合也可以通过循环遍历
使用示例
```
val cakes = listOf("carrot", "cheese", "chocolate")

for (cake in cakes) {
    println("Yummy, it's a $cake cake!")
}
// Yummy, it's a carrot cake!
// Yummy, it's a cheese cake!
// Yummy, it's a chocolate cake!
```

2. While
使用while的两种方式
- 当条件表达式为真时，执行一段代码块。（while）
- 先执行代码块，然后再检查条件表达式。（do-while）

##### while的使用示例1
while 循环的括号内（）声明用于继续循环的条件表达式。花括号内添加执行的动作
```
var cakesEaten = 0
while (cakesEaten < 3) {
    println("Eat a cake")
    cakesEaten++
}
// Eat a cake
// Eat a cake
// Eat a cake
```

##### 使用示例2
```
var cakesEaten = 0
var cakesBaked = 0
while (cakesEaten < 3) {
    println("Eat a cake")
    cakesEaten++
}
do {
    println("Bake a cake")
    cakesBaked++
} while (cakesBaked < cakesEaten)
// Eat a cake
// Eat a cake
// Eat a cake
// Bake a cake
// Bake a cake
// Bake a cake
```
###### 待补充：更多关于条件和循环的知识


## 第五部分：函数
- 在kotlin中声明自己的函数的关键字是fun
```
fun hello() {
    return println("Hello, world!")
}

fun main() {
    hello()
    // Hello, world!
}
```

- 函数参数写在括号（）内。
- 每个参数都必须有类型，多个参数之间必须用逗号,分隔。
- 返回类型写在函数括号 () 后面，用冒号:分隔。
- 函数体写在花括号 {} 内。
- return 关键字用于退出函数或从函数中返回某个值。
- 如果函数没有返回有用的值，可以省略返回类型和 return 关键字。
###### 待补充：无返回函数
使用示例：
```
fun sum(x: Int, y: Int): Int {
    return x + y
}

fun main() {
    println(sum(1, 2))
    // 3
}
```
- 在编码规范中，函数名以小写字母开头，并使用驼峰命名法，且不使用下划线。

### 1. 命名参数
- 调用函数时可以不包含参数名称，但包含参数名称方便阅读，被称为使用命名参数，包含参数名称时可以按任意参数顺序编写参数
使用示例：
```
fun printMessageWithPrefix(message: String, prefix: String) {
    println("[$prefix] $message")
}

fun main() {
    // Uses named arguments with swapped parameter order
    printMessageWithPrefix(prefix = "Log", message = "Hello")
    // [Log] Hello
}
```

### 2. 默认参数值
- 可以为函数参数定义默认值。调用函数时，任何具有默认值的参数都可以省略。要声明默认值，请在类型:后使用赋值运算符 =。
```
fun printMessageWithPrefix(message: String, prefix: String = "Info") {
    println("[$prefix] $message")
}

fun main() {
    // Function called with both parameters
    printMessageWithPrefix("Hello", "Log") 
    // [Log] Hello
    
    // Function called only with message parameter
    printMessageWithPrefix("Hello")        
    // [Info] Hello
    
    printMessageWithPrefix(prefix = "Log", message = "Hello")
    // [Log] Hello
}
```

- 可以跳过某些参数并使用默认值，而不是全部省略。但第一次跳过的参数之后，后续的所有参数都必须命名。

### 3. 无返回函数(大致等于void)
如果函数没有返回有用的值，那么它的返回类型就是 `Unit`。`Unit` 是一个只包含一个值的类型——即 `Unit`。无需在函数体中显式声明返回该类型。这意味着不需要使用 `return` 关键字或声明返回类型：`Unit`
```
fun printMessage(message: String) {
    println(message)
    // `return Unit` or `return` is optional
}

fun main() {
    printMessage("Hello")
    // Hello
}
```

### 4. 单表达式函数
- 使代码更简洁，使用单表达式函数
可以去除大括号，并使用赋值算符声明函数主体。当使用赋值运算符时，Kotlin使用类型推断，因此也可以省略返回类型。函数随后变成一条直线：
```
fun sum(x: Int, y: Int) = x + y

fun main() {
    println(sum(1, 2))
    // 3
}
```

- 如果使用花括号 {} 来声明函数体，那么必须声明返回值类型，除非返回值类型是 Unit。

### 5.函数的早期返回
- 要防止函数中的代码在某个特定点之后继续执行，可以使用关键字。 如下示例中，如果条件表达式为真，则使用 if  return 从函数中提前返回:
```
// A list of registered usernames
val registeredUsernames = mutableListOf("john_doe", "jane_smith")

// A list of registered emails
val registeredEmails = mutableListOf("john@example.com", "jane@example.com")

fun registerUser(username: String, email: String): String {
    // Early return if the username is already taken
    if (username in registeredUsernames) {
        return "Username already taken. Please choose a different username."
    }

    // Early return if the email is already registered
    if (email in registeredEmails) {
        return "Email already registered. Please use a different email."
    }

    // Proceed with the registration if the username and email are not taken
    registeredUsernames.add(username)
    registeredEmails.add(email)

    return "User registered successfully: $username"
}

fun main() {
    println(registerUser("john_doe", "newjohn@example.com"))
    // Username already taken. Please choose a different username.
    println(registerUser("new_user", "newuser@example.com"))
    // User registered successfully: new_user
}
```

### 6.Lambda表达式
- Kotlin 允许你通过使用 lambda 表达式来编写更简洁的函数代码。
例如，以下函数：uppercaseString()
```
fun main() {
    val upperCaseString = { text: String -> text.uppercase() }
    println(upperCaseString("hello"))
    // HELLO
}
```

- Lambda 表达式可以有多种用途。你可以：
(1)将一个 lambda 表达式作为参数传递给另一个函数
(2)从函数返回一个 lambda 表达式
(3)单独调用一个 lambda 表达式
1. 将一个 lambda 表达式作为参数传递给另一个函数
示例1：
```
val numbers = listOf(1, -2, 3, -4, 5, -6)

val positives = numbers.filter ({ x -> x > 0 })

val isNegative = { x: Int -> x < 0 }
val negatives = numbers.filter(isNegative)

println(positives)
// [1, 3, 5]
println(negatives)
// [-2, -4, -6]
```
- 将lambda表达式赋予变量，然后变量作为函数参数使用时，需要在lambad表达式中指定函数的参数类型
- 只有一个lambda表达式是函数参数时，可以去掉函数中的括号（）

示例2
```
val numbers = listOf(1, -2, 3, -4, 5, -6)
val doubled = numbers.map { x -> x * 2 }

val isTripled = { x: Int -> x * 3 }
val tripled = numbers.map(isTripled)

println(doubled)
// [2, -4, 6, -8, 10, -12]
println(tripled)
// [3, -6, 9, -12, 15, -18]
```

2. 函数类型
- kotlin的类型推断可以从参数类型推断函数类型，但有时需要明确指定函数类型，用于告知编译器哪些操作允许，哪些不允许
- 如果你的 Lambda 表达式没有参数，那么圆括号留空。例如：() -> Unit
- 必须在 lambda 表达式中或以函数类型的形式声明参数和返回类型。否则，编译器将无法确定你的 lambda 表达式的类型。


3. 从函数中返回
- Lambda 表达式可以作为函数的返回值。为了让编译器理解返回的 Lambda 表达式是什么类型，你必须显式声明一个函数类型。
在下面的示例中，函数 toSeconds() 的返回值类型被声明为 (Int) -> Int，因为它总是返回一个接收 Int 类型参数并返回 Int 值的 Lambda 表达式。
这个示例使用了一个 when 表达式，来决定在调用 toSeconds() 时返回哪一个 Lambda 表达式：
```
fun toSeconds(time: String): (Int) -> Int = when (time) {
    "hour" -> { value -> value * 60 * 60 }
    "minute" -> { value -> value * 60 }
    "second" -> { value -> value }
    else -> { value -> value }
}

fun main() {
    val timesInMinutes = listOf(2, 10, 15, 1)
    val min2sec = toSeconds("minute")
    val totalTimeInSeconds = timesInMinutes.map(min2sec).sum()
    println("Total time is $totalTimeInSeconds secs")
    // Total time is 1680 secs
}
```

4. 独立(立即)调用
- Lambda 表达式可以通过在花括号后面直接添加圆括号、并将参数放入圆括号内来独立（立即）调用：
```
println({ text: String -> text.uppercase() }("hello"))
// HELLO
```

###### 注：实际基本不会使用这种写法，太乱了，临时运行使用run函数

5. Trailing lambdas（尾随lambdas）
- 如果一个 Lambda 表达式是函数唯一的参数，你可以完全省略函数的圆括号 ()。如果一个 Lambda 表达式是作为函数的最后一个参数传递的，那么这个表达式可以写在函数的圆括号 () 外面。在这两种情况下，这种语法都被称为“尾随 Lambda”（Trailing Lambda）。
```
// The initial value is zero. 
// The operation sums the initial value with every item in the list cumulatively.
println(listOf(1, 2, 3).fold(0, { x, item -> x + item })) // 6

// Alternatively, in the form of a trailing lambda
println(listOf(1, 2, 3).fold(0) { x, item -> x + item })  // 6
```

#### 认知纠正：kotlin中有匿名内部类（被重名为了对象表达式），lambda表达式没有完全代替它
#### 7. 匿名内部类
如下情况只能使用匿名内部类
- 接口中有多个抽象方法：例如文本监听器 TextWatcher，它有三个方法（beforeTextChanged、onTextChanged、afterTextChanged），系统无法将一个 Lambda 自动映射到三个不同的方法上。
- 需要继承一个抽象类或普通类：是一个抽象类而不是接口时。在 Kotlin 中，即使抽象类只有一个抽象方法，也不能直接用 Lambda，必须使用匿名对象。
- 同时实现多个接口：需要临时创建一个既实现了接口 A、又实现了接口 B 的对象。

1. 在 Kotlin 中，使用 object : 父类/接口 的语法来创建匿名内部类。
使用场景：
- 实现拥有多个方法的接口
- 继承抽象类或普通类
###### 继承类时类名后有括号，代表调用其构造函数
- 同时继承一个类并实现多个接口
- 临时的"无名"对象（临时结构体）

1. 其相较于在java中的改进
- Java的匿名内部类中，想访问外部方法中的局部变量，这个变量必须声明为 final（或者事实上不可变）。你无法在内部类里修改外部变量的值。
- 在kotlin中可以在匿名内部类或lambda表达式中自由读取和修改外部的var变量
示例：
```
fun countClicks() {
    var clickCount = 0 // 注意：这是一个可变的 var 变量

    button.setOnClickListener(object : View.OnClickListener {
        override fun onClick(v: View?) {
            clickCount++ // 允许：直接修改外部变量的值
            println("点击次数：$clickCount")
        }
    })
}
```



## 第六部分：类
- Kotlin 支持面向对象编程，包含类和对象。对象在程序中存储数据非常有用。类允许为对象声明一组特征。当从类创建对象时，可以节省时间和精力，因为不必每次都声明这些特性。
- 声明类的关键字是class：class Customer
### 1. 属性
-类的对象所具有的特征可以在属性中声明。可以通过下列方式为类声明属性：
1. 在类名后面的括号内
```
class Contact(val id: Int, var email: String)
```
2. 在由花括号 {} 定义的类主体（Class Body）内。
```
class Contact(val id: Int, var email: String) {
    val category: String = ""
}
```
- 括号内的内容称为类头部，声明属性时可以使用尾随逗号
如下：
```
class Contact(
    val id: Int,
    var email: String, // <--- 这里的逗号就是“尾随逗号”
)
```
- 可以在圆括号内声明不带 val 或 var 的参数，但在创建实例之后，这些参数是无法被直接访问的。所以一定要声明其是否可变

- 像函数参数一样类属性也可以有默认值
```
class Contact(val id: Int, var email: String = "example@gmail.com") {
    val category: String = "work"
}
```

### 2. 创建实例
- 从类创建对象，需要用构造函数声明类实例
- 默认情况下，kotlin会使用类头部的参数创建构造函数
```
class Contact(val id: Int, var email: String)

fun main() {
    val contact = Contact(1, "mary@gmail.com")
}
```

###### 待补充：其他构造函数

### 3. 访问属性
访问一个实例的属性，在实例后面加上一个.,然后写上属性的名称
```
class Contact(val id: Int, var email: String)

fun main() {
    val contact = Contact(1, "mary@gmail.com")
    
    // Prints the value of the property: email
    println(contact.email)           
    // mary@gmail.com

    // Updates the value of the property: email
    contact.email = "jane@gmail.com"
    
    // Prints the new value of the property: email
    println(contact.email)           
    // jane@gmail.com
}
```
- 要将属性的值连接到字符串中，可以使用字符串模板（）。
示例：
```
println("Their email address is: ${contact.email}")
```

### 4.成员函数
- 除了声明属性作为对象特征的一部分，还可以使用成员函数定义对象的行为。
在Kotlin中，成员函数必须在类体内声明。要在实例上调用成员函数，可在实例名称后加上句点.编写函数名称。例如:

```
class Contact(val id: Int, var email: String) {
    fun printId() {
        println(id)
    }
}

fun main() {
    val contact = Contact(1, "mary@gmail.com")
    // Calls member function printId()
    contact.printId()           
    // 1
}
```

### 5.数据类
- Kotlin的数据类对于存储数据特别有用。数据类与类具有相同的功能，但会自动添加额外的成员函数。这些成员函数允许轻松地将实例打印为可读的输出，比较类的实例，复制实例等。因为这些函数是自动可用的，所以不必花时间为每个类编写相同的样板代码。
- 定义数据类的关键字是data
```
data class User(val name: String, val id: Int)
```

数据类（Data Classes）中最常用且预定义好的成员函数包括：

| 函数 | 描述 |
| :--- | :--- |
| `toString()` | 打印出该类实例及其属性的易读字符串（格式友好，便于调试）。 |
| `equals()` 或 `==` | 比较该类的两个实例是否相等。 |
| `copy()` | 通过复制现有的一个实例来创建新的类实例，并允许在复制时修改部分属性的值。 |

1. 字符串式打印
- 要打印类实例的可读字符串，可以显式调用这个函数，也可以使用print函数并且它会自动为你调用：
```
val user = User("Alex", 1)
// Automatically uses toString() function so that output is easy to read
println(user)            
// User(name=Alex, id=1)
```
//常用于Debug或创建日志

2. 比较实例
- 比较数据类实例，使用相等操作符==
```
val user = User("Alex", 1)
val secondUser = User("Alex", 1)
val thirdUser = User("Max", 2)

// Compares user to second user
println("user == secondUser: ${user == secondUser}") 
// user == secondUser: true

// Compares user to third user
println("user == thirdUser: ${user == thirdUser}")   
// user == thirdUser: false
```

3. 复制实例
- 要创建一个数据类实例的精准副本，在实例上调用copy（）函数
- 创建数据类实例的副本并更改某些属性，可以在实例上调用函数，并将替换属性的值作为函数参数添加。
```
val user = User("Alex", 1)

// Creates an exact copy of user
println(user.copy())       
// User(name=Alex, id=1)

// Creates a copy of user with name: "Max"
println(user.copy("Max"))  
// User(name=Max, id=1)

// Creates a copy of user with id: 3
println(user.copy(id = 3)) 
// User(name=Alex, id=3)

```

- 创建实例的副本要比修改原始实例更安全，因为任何依赖于原始实例的代码都不会受到副本以及如何使用原始实例的影响。


## 第七部分：空安全
- 在Kotlin中，可以有一个null值。Kotlin在缺少内容或尚未设置内容时使用null值。在集合中，你已经看到过一个Kotlin返回null的例子，当尝试使用map中不存在的键来访问一个键值对时。虽然以这种方式使用null值很有用，但如果代码没有准备好处理它们，可能会遇到问题。
为了帮助防止程序中出现null值的问题，Kotlin提供了null安全机制。空安全在编译时（而不是运行时）检测Null值的潜在问题。

- Null安全是一系列特性的组合，允许你：
显式声明程序中何时允许null值。
检查是否为空值。
安全地调用可能包含null值的属性或函数。
声明检测到null值时要执行的操作。

### 1.可空类型
- Kotlin支持可空类型，这允许声明的类型具有null值。默认情况下，类型不允许接受null值。可空类型通过显式添加？在类型声明之后。
示例：
```
fun main() {
    // neverNull has String type
    var neverNull: String = "This can't be null"

    // Throws a compiler error
    neverNull = null

    // nullable has nullable String type
    var nullable: String? = "You can keep a null here"

    // This is OK
    nullable = null

    // By default, null values aren't accepted
    var inferredNonNull = "The compiler assumes non-nullable"

    // Throws a compiler error
    inferredNonNull = null

    // notNull doesn't accept null values
    fun strLength(notNull: String): Int {                 
        return notNull.length
    }

    println(strLength(neverNull)) // 18
    println(strLength(nullable))  // Throws a compiler error
}
```
###### 注：length是String类的一个属性，用于存储字符串中字符的个数。

### 2.空值检测
- 你可以在条件表达式中检查是否存在null值。

示例：
```
fun describeString(maybeString: String?): String {
    if (maybeString != null && maybeString.length > 0) {
        return "String of length ${maybeString.length}"
    } else {
        return "Empty or null string"
    }
}

fun main() {
    val nullString: String? = null
    println(describeString(nullString))
    // Empty or null string
}
```

### 3. 安全调用
- 要安全地访问一个可能包含空值（null）的对象的属性，请使用安全调用操作符 ?.。如果对象本身或其访问的属性之一为 null，安全调用操作符将返回 null。
```
fun lengthString(maybeString: String?): Int? = maybeString?.length
fun main() { 
    val nullString: String? = null
    println(lengthString(nullString))
    // null
}
```

- 安全调用可以链式连接（链式调用）。这样一来，即使对象的任何一个属性包含空值（null），整条调用链也会直接返回 null，而不会抛出任何错误。
```
person.company?.address?.country
```

- 安全调用操作符还可以用于安全地调用扩展函数或成员函数。在这种情况下，系统会在调用函数之前先进行空值检查。如果检查发现对象为 null，则直接跳过该函数调用，并返回 null。
示例：
```
fun main() {
    val nullString: String? = null
    println(nullString?.uppercase())
    // null
}
```

### 4.使用Elvis 操作符
- 你可以通过使用 Elvis 操作符 ?:，来提供一个在检测到空值（null）时返回的默认值。
在 Elvis 操作符的左侧，写入需要检查是否为 null 的表达式。在 Elvis 操作符的右侧，写入在左侧检测到 null 时应该返回的默认值。