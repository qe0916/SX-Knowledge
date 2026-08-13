# Markdown 常用语法与编写规范速查手册（完整进阶版）

本手册包含了 Markdown 编写中最常用的标记符号、语法格式、VS Code 快捷键以及进阶图表语法，可直接作为学习和排版速查笔记。

---

## 一、 基础文本与标题格式

### 1. 标题（Headings）
使用 `#` 号表示标题，`#` 的数量代表标题的层级（1 到 6 级标题，`#` 后必须紧跟一个英文空格）。

# 一级标题 (# + 空格)
## 二级标题 (## + 空格)
### 三级标题 (### + 空格)
#### 四级标题 (#### + 空格)
##### 五级标题 (##### + 空格)
###### 六级标题 (###### + 空格)

### 2. 文本修饰（Text Formatting）

* **加粗**：`**加粗文本**` 或 `__加粗文本__`
* *斜体*：`*斜体文本*` 或 `_斜体文本_`
* ***加粗斜体***：`***加粗斜体***`
* ~~删除线~~：`~~删除线文本~~`
* <u>下划线</u>：`<u>下划线文本</u>`（使用 HTML 标签）
* 高亮标记：`==高亮文本==`（需编辑器或渲染器支持）

---

## 二、 列表与任务清单

### 1. 无序列表（Unordered List）
使用 `-`、`*` 或 `+` 加空格开头。按 `Tab` 键缩进可形成嵌套子列表：

- 第一项
- 第二项
  - 子选项 A (缩进 2 个空格或按 Tab)
  - 子选项 B
- 第三项

### 2. 有序列表（Ordered List）
使用数字加上英文句点 `.` 和空格开头：

1. 第一步：打开 VS Code
2. 第二步：编写 Markdown 代码
3. 第三步：同步至 GitHub

### 3. 待办任务清单（Task List）
使用 `- [ ]` 表示未完成，`- [x]` 表示已完成（注意短横线后有空格）：

- [x] 已完成的学习任务（如：Kotlin 基础语法）
- [x] 已完成的项目练习（如：30天烹饪 App）
- [ ] 待完成的任务（如：Unit 4 架构与 ViewModel）

---

## 三、 代码与指令标注（重点）

### 1. 行内代码（Inline Code）
使用一对反引号 `` `代码` `` 将单个变量、指令或参数包裹起来：

在 Kotlin 中，定义变量使用 `val` 或 `var` 关键字，尺寸单位使用 `dp` 和 `sp`。

### 2. 多行代码块（Code Block）
使用三个反引号 ``` 开头和结尾。在开头的三个反引号后指定编程语言名称（如 `kotlin`、`java`、`xml`、`bash`）可开启语法高亮：

```kotlin
// 这是一个 Kotlin 代码块示例
data class User(
    val name: String,
    val age: Int
)

fun main() {
    val user = User(name = "Tony", age = 18)
    println("User name: ${user.name}")
}
```

```
# 这是一个终端 Git 命令代码块示例
git add .
git commit -m "feat: 新增 Markdown 手册"
git push
```

```
<!-- 这是一个 XML 资源文件示例 -->
<resources>
    <string name="app_name">My Application</string>
</resources>
```



## 四、 区块引用与分割线
1. 区块引用（Blockquote）
使用大于号 > 加空格开头，可以嵌套使用

2. 分割线（Horizontal Rule）
在一行中使用三个或更多的 --- 或 *** 即可绘制分割线：

## 五、 链接与多媒体资源
1. 超链接（Hyperlinks）
语法格式：[链接显示的文字](网址)

2. 嵌入图片（Images）
语法格式：![图片说明](图片地址或本地相对路径)
![alt text](https://developer.android.google.cn/static/images/brand/tf_logo_all_white_stacked.png)

## 六、 表格排版（Tables）
使用竖线 | 区分列，使用短横线 - 区分表头和内容。可以使用冒号 : 控制文本的对齐方式：
左对齐 (:---)	居中对齐 (:---:)	右对齐 (---:)
文本靠左显示	文本水平居中	文本靠右显示
val	只读变量	不可重新赋值
var	可变变量	可以重新赋值


## 七、 特殊字符转义与 HTML 扩展
1. 符号转义（Escaping）
想在文档中输出 Markdown 的保留符号本身时，可以在符号前加上反斜杠 \：
\*这不会变成斜体*
\# 这不会变成一级标题
2. 折叠/展开内容（Details）
适合用来隐藏长代码或参考答案：

<details>
<summary>点击此处展开查看详细答案/隐藏代码</summary>
code
Kotlin
fun hiddenCode() {
    println("这是被隐藏的代码块")
}
</details>


## 八、 VS Code 中 Markdown 常用快捷键
在 VS Code 中编写 Markdown 时，使用以下快捷键可大幅提升效率：
快捷键 (Windows)	快捷键 (Mac)	功能说明
Ctrl + Shift + V	Cmd + Shift + V	打开 Markdown 实时预览窗口
Ctrl + K 然后按 V	Cmd + K 然后按 V	在侧边栏开启双栏实时对比预览
Ctrl + B	Cmd + B	快速将选中文本加粗
Ctrl + I	Cmd + I	快速将选中文本变为斜体
Shift + Alt + F	Shift + Option + F	自动对齐和格式化 Markdown 表格
