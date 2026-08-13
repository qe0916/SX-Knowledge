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
![CpImages/image-55.png](../CpImages/image-55.png)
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