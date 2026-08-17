# 第三部分：显示列表并使用 Material Design
### 更多 Kotlin 基础知识
#### 泛型、对象和扩展
#### 使用泛型创建可重复使用的类
- 使用泛型类型（简称“泛型”）时，可以使用数据类型（例如类）指定可与其属性和方法结合使用的未知占位符数据类型。

语法格式如图
![CpImages/image-10.png](../CpImages/image-10.png)
- 可让单个属性根据特定用例具有不同的数据类型。
- 为泛型属性传入的值的数据类型必须与尖括号中的数据类型一致。
![CpImages/image-9.png](../CpImages/image-9.png)

#### 使用枚举类
- 枚举类用于创建具有一组数量有限的可能值的类型。
- 枚举的每个可能值都称为“枚举常量”。枚举常量位于大括号内，互相以英文逗号分隔。按照惯例，常量名称中的每个字母都要大写。
- 使用点运算符来引用枚举常量。
![CpImages/image-11.png](../CpImages/image-11.png)

#### 使用数据类
- 只包含数据，没有任何用于执行操作的方法。这些类可以定义为“数据类”。
- 使用数据类时，系统会根据类的属性自动实现 toString() 和其他方法。
![CpImages/image-12.png](../CpImages/image-12.png)

定义为数据类后，系统会实现以下方法。
- equals()
- hashCode()：在使用某些集合类型时，您会看到此方法。
- toString()
- componentN()：component1()、component2() 等
- copy()

- 数据类的构造函数中必须至少有一个形参，并且所有构造函数形参都必须使用 val 或 var 进行标记。此外，数据类也不能是 abstract、open、sealed 或 inner。

#### 使用单例对象
需要让一个类只包含一个实例时，且需要使用类时，则使用单例。
“单例”是指只能有一个实例的类。
声明一个单例的关键字是 object 而非 class

![CpImages/image-13.png](../CpImages/image-13.png)

单例对象不能包含构造函数，无法直接创建实例，所有属性都要在其中定义并赋予初始值。

1. 访问单例对象
一次只能存在一个 StudentProgress 实例，因此可以通过以下方法来访问其属性：引用对象本身的名称，后跟点运算符 (.)，再后跟属性名称。
![CpImages/image-14.png](../CpImages/image-14.png)

2. 将对象声明为伴生对象
可以使用“伴生对象”在另一个类中定义单例对象。伴生对象允许您从类内部访问其属性和方法（如果对象的属性和方法属于相应类的话）

![CpImages/image-15.png](../CpImages/image-15.png)

#### 使用新的属性和方法来扩展类
1. 添加扩展属性
![CpImages/image-16.png](../CpImages/image-16.png)
由于扩展属性无法存储数据，因此它们必须是 get-only 的。

2. 添加扩展函数
![CpImages/image-17.png](../CpImages/image-17.png)
---
![CpImages/image-18.png](../CpImages/image-18.png)

#### 使用接口重写扩展函数
需要多个类具有相同的额外属性和方法（行为方式可能不同），可以使用接口定义这些属性和方法

- 接口使用 interface 关键字定义，后跟大驼峰式命名法 (UpperCamelCase) 名称，再跟左大括号和右大括号。在大括号内，您可以定义任何符合接口标准的类必须实现的方法签名或 get-only 属性。
![CpImages/image-19.png](../CpImages/image-19.png)

- 接口是一种协定。系统会声明符合接口规范的类以扩展接口。类可以声明它想用“冒号 (:) 后跟一个空格，再跟接口名称”的形式来扩展接口。
![CpImages/image-20.png](../CpImages/image-20.png)

- 类必须实现接口中指定的所有属性和方法。

#### 使用作用域函数来访问类属性和方法
- 作用域函数属于高阶函数，允许您在不引用对象名称的情况下访问对象的属性和方法。
- 作用域函数的一个重要功能是即使尚未将某个对象分配到变量，您也可以对此对象调用作用域函数。

1. 使用let()替换过长的对象名称
- 借助 let() 函数，您可以使用标识符 it 来引用 lambda 表达式中的对象，而无需使用对象的实际名称。
- let() 函数是一个扩展函数，可通过点表示法对任何 Kotlin 对象进行调用。

![CpImages/image-21.png](../CpImages/image-21.png)

2. 使用apply()在没有变量的情况下调用对象方法
- apply() 函数是一个扩展函数，可通过点表示法调用对象。apply() 函数还会返回对相应对象的引用，以便将其存储在变量中。


#### 在 Kotlin 中使用集合
#### Kotlin 中的数组
1. 什么是数组
- 数组中的元素是有序的，可以通过索引访问。
- 索引是与数组中的某个元素对应的整数。索引可以指示某个项与数组起始元素之间的距离。这称为“零索引”。
- 数组有固定的大小

在代码中声明数组，请使用 arrayOf() 函数。
![CpImages/image-22.png](../CpImages/image-22.png)
该函数将数组元素作为形参，并返回类型与传入的形参相符的数组。

数组可以像 Int 类型和 Double 类型一样进行某些操作，例如"+"，将两个数组相加结果是生成一个新的数组，新数组的元素排列顺序为第一个数组的元素后接第二个数组的元素

2. 访问数组中的元素
通过索引访问数组元素
![CpImages/image-23.png](../CpImages/image-23.png)

也可以通过索引来设置数组元素的值
![CpImages/image-24.png](../CpImages/image-24.png)

不能直接在数组的末尾添加新的数组元素

#### 列表
- 列表是有序且可调整大小的集合，通常作为可调整大小的数组实现。
- 可以在特定索引（介于其他元素之间）插入新元素

- List 和 MutableList
您在 Kotlin 中遇到的集合类型会实现一个或多个接口。实现 List 接口的类可为 List 接口的所有属性和方法提供实现。MutableList 也是如此。

- List 和 MutableList 有什么用？
List 是一个接口，用于定义与只读有序项集合相关的属性和方法。
MutableList 通过定义修改列表的方法（例如添加和移除元素）来扩展 List 接口。

- 这些接口仅指定 List 和/或 MutableList 的属性和方法。每个属性和方法的实现方式均由扩展这些接口的类决定。上述基于数组的实现将是最常使用（如果不是始终使用）的实现，但 Kotlin 允许其他类扩展 List 和 MutableList。


1. **listOf() 函数**
其将相关项作为形参，但返回List。
其声明方法同数组类似。
![CpImages/image-25.png](../CpImages/image-25.png)

2. **访问列表中的元素**
- 与数组相同，可以使用下标语法访问。
- 也可以使用 get() 方法执行相同的操作

- 可以使用 indexOf() 方法搜索特定元素的索引，该方法在列表中搜索指定元素（作为实参传入），并返回该元素在第一次出现时的索引。如果该元素未出现在列表中，则返回 -1。


3. **使用 for 循环遍历列表元素**
- 需循环遍历列表，请使用 for 关键字，后跟一组圆括号。在圆括号内添加一个变量名称，后跟 in 关键字，接着是集合的名称。右圆括号后面是一组大括号，其中包含您要针对集合中的每个元素执行的代码。这称为循环主体。每次执行此代码都称为一次迭代。
![CpImages/image-26.png](../CpImages/image-26.png)

- in 关键字之前的变量未使用 val 或 var 进行声明，它假定为 get-only。您可以随意为其命名。如果列表使用的是复数名称（如 planets），则通常将该变量命名为单数形式
- 此变量将用作与集合中的当前元素对应的临时变量，可在大括号内访问。

4. **向列表中添加元素**
- 只有实现 MutableList 接口的类具有在集合中添加、移除和更新元素的功能。
- 在创建要向其中添加元素和从中移除元素的列表时，您需要专门调用 mutableListOf() 函数，而不是 listOf()。

add() 函数有两个版本：
第一个 add() 函数具有一个属于列表中元素类型的参数，并将其添加到列表末尾。
add() 的另一个版本有两个参数。第一个参数对应于应该插入新元素的索引。第二个参数是要添加到列表中的元素。
![CpImages/image-27.png](../CpImages/image-27.png)


5. 更新特定索引处的元素
使用下标语法更新现有元素：
```kotlin
solarSystem[3] = "Future Moon"

```
6. 从列表中移除元素
- 使用 remove() 或 removeAt() 方法可移除元素。可以通过两种方法移除元素：将该元素传递到 remove() 方法中，或者使用 removeAt() 按索引移除该元素。

![CpImages/image-28.png](../CpImages/image-28.png)

#### 集（set）
集是指没有特定顺序且不允许出现重复值的集合
集内部基于哈希表实现，因此元素无序且不可重复
![CpImages/image-29.png](../CpImages/image-29.png)

1. 集的两个重要特性：
- 与列表相比，可以更快地搜索集中的特定元素，尤其是对于大型集合
- 对于相同数量的数据，集占用的内存往往比列表多，因为所需的数组索引通常比集中的数据多。
- 能确保唯一性
- 与 List 和 MutableList 一样，既有 Set 也有 MutableSet。MutableSet 会实现 Set，因此任何实现 MutableSet 的类都需要同时实现这两者。

2. 在 Kotlin 中使用 MutableSet
![CpImages/image-30.png](../CpImages/image-30.png)
其他部分同列表类似，集的大小（size方法），赋值给变量，添加（add方法）。
![CpImages/image-31.png](../CpImages/image-31.png)

#### 映射集合
- Map 是由键和值组成的集合。之所以称之为映射，是因为唯一键会映射到其他值。键及其附带的值通常称为 key-value pair。
- 映射的键具有唯一性，但映射的值不具有唯一性。两个不同的键可以映射到同一个值。
- 通过相关的键访问映射的值通常比在大型列表中搜索值更快

1. 可以使用 mapOf() 或 mutableMapOf() 函数声明映射。映射需要两个泛型类型（以英文逗号隔开），一个用于键，另一个用于值。
![CpImages/image-32.png](../CpImages/image-32.png)

2. 映射具有初始值时，可以使用类型推断，要使用初始值填充映射，每个键值对都由以下部分组成：首先是键，后跟 to 运算符，而后是值。每个键值对均以英文逗号隔开。
![CpImages/image-33.png](../CpImages/image-33.png)

3. 使用下标语法设置键值对，将 "Pluto" 键的值设置为 5。
```kotlin
solarSystem["Pluto"] = 5

```
- 还可以使用 get() 方法访问值。
无论您使用下标语法还是调用 get()，您传入的键都可能不存在于映射中。如果没有键值对，它将返回 null。
- 下标语法或 put() 方法也可以修改已存在的键的值。
其他使用同"集"和"列表"。
```kotlin
println(solarSystem["Pluto"])
println(solarSystem.get("Theia"))
solarSystem.remove("Pluto")
println(solarSystem.size)

```
#### 本节小结
数组存储的是同一类型的有序数据，且具有固定大小。
数组用于实现很多其他集合类型。
列表是可调整大小的有序集合。
集是无序集合，不能包含重复项。
映射的工作方式与集类似，用于存储指定类型的键/值对。


#### 将常用的高阶函数与集合结合使用
#### forEach() 和包含 lambda 的字符串模板
1. 使用 forEach() 循环遍历列表
forEach() 函数会针对集合中的每个项分别执行一次作为形参传递的函数。其运作方式与 repeat() 函数或 for 循环类似。系统会针对第一个元素执行 lambda，然后针对第二个元素执行，以此类推，直到针对集合中的每个元素都执行过为止。
方法签名如下所示：
```kotlin
forEach(action: (T) -> Unit)

```
forEach() 接受单个操作形参，即一个 (T) -> Unit 类型的函数。
T 对应于集合包含的任何数据类型。由于 lambda 接受单个形参，因此您可以省略名称，并使用 it 来引用此形参。

2. 在字符串中嵌入表达式
如需访问属性并将其嵌入字符串，您需要一个表达式。您可以用大括号将表达式括住，使其成为字符串模板的一部分。（不可直接使用点语法来访问属性）
![CpImages/image-34.png](../CpImages/image-34.png)

lambda 表达式位于左大括号和右大括号之间。您可以访问属性、执行数学运算、调用函数等，并且系统会将 lambda 的返回值插入字符串。

#### map()
- 使用该函数可以将一个集合转换为元素数量相同的新集合。
- 使用示例如下，使用map函数时要告知其如何创建新的集合
![CpImages/image-35.png](../CpImages/image-35.png)

#### filter()
- 借助 filter() 函数，您可以创建集合的子集。
- map() 函数的结果始终生成大小相同的集合，但 filter() 生成的集合的大小却是等于或小于原始集合的。
- 与 map() 不同，生成的集合也具有相同的数据类型，
- filter() 接受单个 lambda 表达式作为形参。lambda 包含代表集合中的每个项的单个形参，并会返回 Boolean 值。
- 对于集合中的每个项：
如果 lambda 表达式的结果为 true，则表示此项包含在新集合中。
如果结果为 false，则表示此项不包含在新集合中。
![CpImages/image-36.png](../CpImages/image-36.png)

#### groupBy()
- 该函数可用于根据函数将列表转换为映射。函数的每个唯一返回值都将成为生成的映射中的键。每个键的值都是生成相应唯一返回值的集合中的项。
- 键的数据类型与传递到 groupBy() 的函数的返回类型相同。值的数据类型是原始列表中项的列表。
- 值不必与列表类型相同。
![CpImages/image-37.png](../CpImages/image-37.png)

#### 补充：模数运算符

模数运算符（%）不像除号运算符（/）返回除法的运算结果，而是返回余数。

#### fold()
- 该函数用于从集合中生成单个值。
- fold() 函数具有两个形参：
初始值。调用函数时，系统会推断数据类型（也就是说，系统会将 0 的初始值推断为 Int）。
返回与初始值类型相同的值的 lambda 表达式。
- 此 lambda 表达式还包含两个形参：
第一个称为累加器。其数据类型与初始值相同。可将其视为累计总额。每次调用 lambda 表达式时，累加器都等于上次调用 lambda 时的返回值。
第二个形参的类型与集合中的每个元素相同。

- 与其他函数一致，系统会针对集合中的每个元素调用此 lambda 表达式
使用示例如下
![CpImages/image-38.png](../CpImages/image-38.png)

#### 补充：fold() 与 reduce()

fold() 有时称为 reduce()。Kotlin 中的 fold() 函数的作用与 JavaScript、Swift、Python 等语言中的 reduce() 函数相同。请注意，Kotlin 还具有名称为 reduce() 的专属函数，其累加器从集合中的第一个元素开始计算，而不是从作为实参传递的初始值开始计算。

Kotlin 集合还具有一个适用于数字类型的 sum() 函数，以及一个高阶 sumOf() 函数。

---
#### sortedBy()
- sort() 函数可用于对元素进行排序。但不适用于有多个属性的类的对象的集合。
- 通过 sortedBy()，可以指定一个 lambda 以返回作为排序依据的属性。只要值的数据类型的排列顺序是自然的（字符串按字母顺序排序，数值按升序排序），其排序方式就会与相应类型的集合一模一样。
使用示例如下：
![CpImages/image-39.png](../CpImages/image-39.png)

#### 本节小结
- 可以使用 forEach() 循环遍历集合中的每个元素。
- 表达式可插入字符串中。
- map() 用于为集合中的项设置格式，通常作为另一种数据类型的集合。
- filter() 可生成集合的子集。
- groupBy() 可根据函数的返回值来拆分集合。
- fold() 可将集合转换为单个值。
- sortedBy() 用于按指定属性对集合进行排序。

#### 练习：类与集合遇到的问题和相关知识点补充
1. 在类中声明可为 null 的属性时，对应的 ? 运算符应该紧跟在数据类型（String，Int，Double 等）后面而不是属性名后面（这样极易导致混淆和被编译器误认为 Elvis 运算符）
2. 创建枚举类时，除了想要给枚举常量附加额外信息时，其他时候不需要显式声明数据类型。所有枚举类都有 Kotlin 为其提供的一些内置方法。枚举类的创建不显示声明数据类型时，直接在大括号内声明枚举常量。
3. 创建可变列表等集合时，存储类的实例对象时需要声明其数据类型（即类的名称）
4. 使用 forEach 循环遍历集合输出结果能简化代码量
5. 按位置访问列表元素


- 为了在特定位置获取元素，存在函数 elementAt()。用整数作为参数调用它，你会在给定位置得到集合元素。第一个元素的位置为 0，最后一个元素是 (size - 1)。
- elementAt() 对于不提供索引访问或静态上不提供索引访问的集合非常有用。对于 List，更习惯使用索引访问算子 get()
```kotlin
val numbers = linkedSetOf("one", "two", "three", "four", "five")
println(numbers.elementAt(3))
​
val numbersSortedSet = sortedSetOf("one", "two", "three", "four")
println(numbersSortedSet.elementAt(0)) // elements are stored in the ascending order

```
- 还有一些有用的别名用于检索集合的第一个和最后一个元素：first() 和 last()。
```kotlin
val numbers = listOf("one", "two", "three", "four", "five")
println(numbers.first())
println(numbers.last())

```
为避免在检索不存在位置的元素时出现异常，请使用以下安全的 elementAt() 变体：
- 当指定位置超出集合边界时，elementAtOrNull() 返回 null。
- elementAtOrElse() 还会使用一个 lambda 函数，将参数映射到集合元素类型的实例。当以界外位置被调用时，返回 lambda 对该值的结果。
```kotlin
val numbers = listOf("one", "two", "three", "four", "five")
println(numbers.elementAtOrNull(5))
println(numbers.elementAtOrElse(5) { index -> "The value for index $index is undefined"})

```
6. 扩展属性
在不改动类的源码时，需要增加一个新的属性或方法时，可以使用扩展属性，对其他人无害，向前兼容。声明扩展属性和方法时需要在主函数外部声明，且扩展属性为 get-only，不能存储数据，只能使用 get 方法来读取对应的值。
使用示例：
```kotlin
// 原写法
val durationOfEvent = if (events[0].durationInMinutes < 60) {
    "short"
} else {
    "long"
}
println("Duration of first event of the day: $durationOfEvent")

// 扩展属性写法
val Event.durationOfEvent: String
    get() = if (this.durationInMinutes < 60) {
        "short"
    } else {
        "long"
    }
```
---

#### 构建可滚动列表
#### 向应用添加列表
- 在 Compose 中 Card 可组合项是一种在单个容器中显示内容和操作的 Surface。
- 使用 LazyColumn 可组合项创建可滚动列表。LazyColumn 和 Column 之间的区别在于，当要显示的项数量较少时，应使用 Column，因为 Compose 会一次性加载所有项。Column 只能保存预定义或固定数量的可组合项。LazyColumn 可以按需添加内容，因此非常适合较长的列表，尤其是当列表长度未知时。LazyColumn 还提供默认滚动行为，无需添加其他代码。

- items() 方法用于向 LazyColumn 添加项。此方法对该可组合项有些许独特，对于大多数可组合项来说并不常见。（因为为了支持懒加载所以不能直接在其中编写普通的 Composable 函数，必须通过特定的作用域方法来添加内容）
- items 是 LazyColumn 扩展出来的一个高阶函数，也能接受一个列表，并使用 lambda 表达式对列表里的每一个元素进行循环遍历。
使用示例：
```kotlin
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
items 核心作用是：遍历给定的数据集合（List 或 Array），并将每个数据项自动映射到其后的 lambda 语句（多是用于滚动列表）中的可组合项。

新补充：items 方法有多个属性，现补充一种
使用 key 参数（使用原因：当列表发生删除、插入、重新排序，不指定 key 时，Compose 会默认按位置进行重组，会导致不必要的重绘，浪费性能，且存在丢失单个卡片内部的状态，如输入框内容、勾选状态）
使用示例：
```kotlin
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
#### 本节小结
使用 Card 可组合项创建列表项。
修改 Card 可组合项中包含的界面。
使用 LazyColumn 可组合项创建可滚动列表。
使用自定义列表项构建列表。


#### 更改应用图标
为了避免应用图标模糊不清，请务必针对每个密度级别（mdpi、hdpi、xhdpi 等）提供不同的图标位图图片。请注意，设备屏幕密度不会刚好是 160 dpi、240 dpi、320 dpi 等。Android 会根据设备的屏幕密度，以最接近的较大密度级别选择资源，然后将其缩小。

#### 前景图层和背景图层
- 前景图层会叠加在背景图层上。系统会在其上再叠加一个蒙版（在此例中为圆形蒙版），这样就产生了一个圆形应用图标。

#### 自适应图标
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


#### 本节小结
将应用图标文件放到 mipmap 资源目录中。
针对各个密度级别（mdpi、hdpi、xhdpi、xxhdpi、xxxhdpi）提供不同版本的应用图标位图图片，以便向后兼容旧版 Android。
向资源目录添加资源限定符，以指定应在具有特定配置的设备上使用的资源（v24 或 v26）。
矢量可绘制对象是 Android 平台的矢量图形实现。它们使用 XML 以一组点、线条和曲线以及相关颜色信息的形式进行定义。矢量可绘制对象可针对任何密度进行缩放，而不会降低图片质量。
API 级别为 26 的 Android 平台中引入了自适应图标。它们由符合特定要求的前景和背景图层组成，因此您的应用图标在采用不同 OEM 蒙版的各种设备上都能呈现出较高的质量。
使用 Android Studio 中的 Image Asset Studio 为您的应用创建旧版图标和自适应图标。

---

### 构建精美应用
#### 使用 Compose 实现 Material 主题设置
#### 添加颜色
- 在 Android 系统中，颜色用十六进制颜色值表示。十六进制颜色代码以井号 (#) 字符开头，后跟六个字母和/或数字（代表该颜色的红色、绿色和蓝色 [RGB] 分量）。前两个字母/数字表示红色，后面的两个表示绿色，最后两个表示蓝色。
- 颜色还可以包含 Alpha 值（字母和/或数字），用于表示颜色的透明度（#00 表示不透明度为 0% [完全透明]，#FF 表示不透明度为 100% [完全不透明]）。若添加 alpha 值，则该值为井号 (#) 字符后的十六进制颜色代码的前两个字符。如果未添加 alpha 值，系统会假定它是 #FF，即 100% 不透明（完全不透明）。

1. 颜色映射
Material 组件会自动映射到颜色槽。整个界面中的其他关键组件（例如悬浮操作按钮）也默认为主色。也就是说，您无需为组件明确分配颜色；当您在应用中设置颜色主题时，它会自动映射到颜色槽。您可以通过在代码中明确设置颜色来覆盖此设置。

2. Dimens 文件
使用 dimens.xml 文件来统一存储尺寸值方便管理和更改
![CpImages/image-40.png](../CpImages/image-40.png)

3. 动态配色
![CpImages/image-41.png](../CpImages/image-41.png)

#### 添加形状
许多形状都是使用 RoundedCornerShape 定义的，它所描述的是圆角矩形。

1. 图片设置为圆形
RoundedCornerShape()

- 可单独设置四个角的圆角半径
```kotlin
RoundedCornerShape(
    topStart: CornerSize,
    topEnd: CornerSize,
    bottomEnd: CornerSize,
    bottomStart: CornerSize
)

```
![CpImages/image-43.png](../CpImages/image-43.png)

#### 注：图片裁切

如上使用样例可能会导致部分图片侧边被截断。可通过添加 Image 组件的 ContentScale.Crop 属性来根据显示大小裁剪图片。

2. 向列表项添加形状
Card 是可以包含一个可组合项并包含装饰选项的 Surface，可通过边框、形状等添加装饰。
```kotlin
medium = RoundedCornerShape(bottomStart = 16.dp, topEnd = 16.dp)

```
#### 添加排版
**Material Design 字型比例**
字型比例是一系列字体样式的选择，可在应用中使用，确保样式既灵活又一致。Material Design 字型比例包含字型系统支持的 15 种字体样式。命名和分组已简化为：显示、大标题、标题、正文和标签，每个都有大号、中号和小号。包含可重复使用的文本类别，每个类别都有预期的应用和含义。

![CpImages/image-44.png](../CpImages/image-44.png)

**字体**
向应用添加字体之前，您需要添加一个字体目录。
在 Android Studio 的项目视图中，右键点击 res 文件夹。
依次选择 New > Android Resource Directory。
将目录命名为 font，将资源类型设为 font，然后点击 OK。
然后打开该资源目录，向其中导入准备好的下载的字体资源的 ttf 格式文件（ttf 代表 TrueType 字体，即字体文件的格式）

具体使用时需要初始化对应字体
方法是将其设为 FontFamily 并使用字体文件 montserrat_regular 传入 Font。如需传入对应字体的粗体和斜体版本，还需要将对应的粗体版本的字体文件关联到 FontWeight.Bold 之类的。
```kotlin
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
在对应的文本处添加 style 属性，设置对应的样式
```kotlin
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
#### 添加顶部栏
Scaffold 是一种布局，可为各种组件和屏幕元素（如 Image、Row 或 Column）提供槽。Scaffold 还为 TopAppBar 提供了槽。
- TopAppBar 有四种不同的类型：居中、小、中和大。

Scaffold 支持 contentWindowInsets 参数，该参数有助于为 Scaffold 内容指定边衬区。WindowInsets 是屏幕上应用可与系统界面相交的部分，应通过 PaddingValues 参数将其传递给内容槽。

CenterAlignedTopAppBar() 是 Jetpack Compose Material 3 提供的一个顶部应用栏组件，特点是标题居中显示，适合界面中只有一个主要操作或需要视觉平衡的场景。
它通常包含：
- title：标题内容（文本或自定义 Composable）
- navigationIcon：导航按钮（如返回箭头）
- actions：右侧操作按钮（如搜索、菜单）
- scrollBehavior：与滚动内容联动的动画行为
```kotlin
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

> 更深入的解析（Scaffold 联动机制、实验性 API、无障碍注意事项）见下文"练习题相关知识内容补充"第 5 点。

#### 摘要
借助 Material 主题设置，您可以依据关于自定义颜色、排版和形状的指南，在应用中使用 Material Design。
主题是在 Theme.kt 文件中通过名为 [your app name]+Theme() 的可组合项定义的（在此应用中是 WoofTheme()）。在该函数内，MaterialTheme 对象用于设置应用的 color、typography、shapes 和 content。
Color.kt 用于列出您在应用中使用的颜色。然后，在 Theme.kt 中，将 LightColorPalette 和 DarkColorPalette 中的颜色分配给特定槽。并非所有槽都需要分配。
您的应用可以选择启用 Force Dark，这意味着系统会为您实现深色主题。不过，如果您实现深色主题，可为用户提供更好的体验，以便您能够完全控制应用主题。
Shape.kt 用于定义应用形状。形状尺寸有三种（小、中、大），您可以指定角的圆角程度。
形状能够引导用户注意力、区别组件、传达状态以及呈现品牌风格。
Type.kt 用于初始化字体并为 Material Design 字型比例分配 fontFamily、fontWeight 和 fontSize。
Material Design 字型比例包含一系列对比鲜明的样式，可支持您的应用及其内容的需求。字型比例是字型系统支持的 15 种样式的组合。



#### 使用 Jetpack Compose 添加简单的动画
#### 添加 Gradle 依赖项
需向您的项目添加依赖项，请在模块的 build.gradle.kts 文件的 dependencies 代码块中指定依赖项配置
在指定后需要进行导入或更新库（点击 Sync 按钮进行操作）

#### 添加展开图标
Modifier.weight() 会根据界面元素相对于其加权同级元素（相应行或列中的其他子元素）的权重，按比例设置界面元素的宽度和高度。
系统没有为子级可组合项分配权重（权重为可选形参），那么子级可组合项的高度/宽度将默认为封装内容（封装界面元素中的内容）。

Kotlin 中的浮点值为十进制数，以在数字末尾附上 f 或 F 表示。

#### 点击按钮显示或隐藏
1. 逻辑 NOT 运算符 (!) 会返回 Boolean 表达式的否定值。

2. 点击 Design 窗格右上角的 Interactive Mode 按钮可在交互模式下启动预览（可用于测试对应的事件）（但最终仍然需要在对应的设备上进行测试来避免其他问题）

#### 添加动画
弹簧动画是一种基于物理特性的动画，依靠弹簧弹力来驱动。使用弹簧动画时，移动的值和速度是根据应用的弹簧弹力计算得出的。

实现动画效果：
```kotlin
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
- animationSpec 形参后添加对应的动画类型，示例中使用的是弹簧动画 spring
- spring 对应的参数是阻尼比和刚度

#### 使用其他动画
animate*AsState
- animate*AsState() 函数是 Compose 中最简单的 Animation API 之一，用于为单个值添加动画效果。您只需提供结束值（或目标值），该 API 就会从当前值开始向指定结束值播放动画。
- Compose 为 Float、Color、Dp、Size、Offset 和 Int 等提供了 animate*AsState() 函数。您可以使用接受通用类型的 animateValueAsState() 轻松添加对其他数据类型的支持。


#### 测试无障碍功能
创建新应用时以及为现有应用添加新功能时，请务必注意无障碍功能。通过集成无障碍功能和服务，您可以提高应用的易用性，尤其是对于残障用户来说。


#### 练习题相关知识内容补充
1. 资源ID的属性最好是Int类型（在创建数据类、在类中定义属性引用对应的资源时等情况需要注意）。
原因如下：
①导入资源后，android 的后台编译器会自动扫描，并为其分配一个独一无二的 32 位十六进制数字（类身份证号）
②对应的号码会保存在一个自动生成的名为 R 的类的文件中。所以在写下 R.string.<字符串资源名称> 和 R.drawable.<图像等资源名称> 时实际引用的是对应的 ID（整数 Int 类型）
③使用其他类型会导致如下问题：
    无法做多语言适配
    内存泄漏和卡顿

2. 数据类不强制要求和 Kotlin 文件名保持一致。只是符合规范且方便维护。
①规范 1：如果文件内只有一个核心类 → 强烈建议同名
②规范 2：如果有多个高相关性的极小数据类 → 可以写在同一个文件里

3. 存放静态数据源时，使用 object（对象/单例）
单例使用示例：
![CpImages/image-45.png](../CpImages/image-45.png)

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

> 与上文"添加顶部栏"互为补充：上文为基础 API 与代码示例，本节为四种栏型对比与深层机制解析。

①在 Material 3 规范中，官方提供了四种不同视觉样式的顶部应用栏：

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
- 必须在 Scaffold 中使用，并应用 innerPadding
不要直接将 TopAppBar 和您的列表放在一个普通的 Column 里。必须使用 Scaffold 容器：
原因：Scaffold 会精确测量 TopAppBar 的高度，并通过大括号内的 innerPadding 传出来。
后果：如果在子组件里漏掉了 .padding(innerPadding)，列表的最顶部内容就会直接钻到标题栏下方，发生惨烈的遮挡重叠。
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

> 与上文"添加动画"小节的 animateContentSize 示例互为补充：上文为基础用法，本节为深层机制解析。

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
stiffness = Spring.StiffnessMedium：设置刚度为“中等”。它决定了卡片展开的速度，中等刚度能给用户带来最自然、舒适的视觉物理反馈。

⑥ ! 运算符的逻辑反转
大括号内部的 expanded = !expanded 是标准的布尔值开关逻辑。
- ! 是**逻辑非（Logical NOT）**运算符。
- 如果当前 expanded 是 false（收起状态），!false 就会变为 true，并赋值回 expanded（触发重组，卡片展开）。
- 再次点击时，!true 变为 false，赋值回 expanded（触发重组，卡片收起）。

**待学习的进阶内容**

> TODO：将顶部栏与列表滚动绑定
