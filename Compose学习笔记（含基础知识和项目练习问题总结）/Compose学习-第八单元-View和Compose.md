## 第八部分View和Compose

### Android View 和 View中的Compose

在工业级企业开发中，极少有商业 App 能一夜之间将数百万行旧 XML 代码完全重构。渐进式迁移（Progressive Migration） 是唯一的工程落地路径。
本单元的核心目标是掌握 View 系统与 Compose 声明式 UI 的双向互操作性，实现新老代码的无缝缝合与平滑过渡。

#### 使用View构建Android应用

在compose模板创建项目时，会默认全部使用compose，从而默认删除了布局layout文件夹，所以需要创建安卓资源目录然后再在其中创建布局文件（xml格式）（同时需要导入对应的依赖）

##### 阶段一：纯 View / XML 视图构建基础

1. 核心布局组件：ConstraintLayout（约束布局）
   在传统的 XML 中，为了防止多层嵌套导致手机卡顿，谷歌推出了 ConstraintLayout。它的核心思想是：通过相对约束确定每一个控件的 X 轴和 Y 轴位置。
```
<!-- 将当前控件的【顶部】对齐到目标控件的【底部】 -->
app:layout_constraintTop_toBottomOf="@id/target_view_id"   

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
##### 阶段二：在传统View/Fragment项目中引入Compose
项目整体是旧的XML/Fragment架构，在某个部分使用Compose替代原本繁琐的XML控件。

**第一步：**
在传统的XML项目中是默认没有启用Compose编译器的，要在旧项目中写 Compose，必须先修改 app/build.gradle.kts。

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

**第二步：**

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

<br><br>

##### 第三步：在Fragment中挂载Compose并治理生命周期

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

<br><br>

#### 第四步:核心原理解析：写 setViewCompositionStrategy的原因？
1️⃣默认行为（DisposeOnDetachedFromWindow...）：
ComposeView 默认会在从屏幕 Window 剥离（Detach） 的瞬间销毁组合（Composition）。
2️⃣Fragment 的生命周期痛点：
在 Fragment 发生页面跳转或被压入后台栈（BackStack）时，Fragment 的视图（View）会被剥离，但 Fragment 实例本身还活着。如果使用默认策略，Compose 会在页面切后台时提前把 UI 状态销毁掉，导致页面切回来时内容变空白或状态丢失。
3️⃣DisposeOnViewTreeLifecycleDestroyed 的作用：
它明确告知 Compose：“请绑定 Fragment 的 viewLifecycleOwner（视图生命周期）。只有当 Fragment 正式回调 onDestroyView() 时，你才可以真正销毁 Compose 组合！”


<br><br>

### Compose中的View（Compose中的View互操作性）
要在 Compose 的声明式世界里摆放一个传统的命令式 View，必须使用 AndroidView 可组合项。

AndroidView() 可组合函数会在可组合函数中创建 View 元素或层次结构。

#### 第一步：核心载体：AndroidView 深度剖析
AndroidView 可组合函数接受四个参数，包含了3个最重要的闭包参数：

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


#### 第二步：在Compose中嵌入传统RatingBar并实现双向绑定（双向状态绑定）
```
import android.widget.RatingBar
import androidx.compose.runtime.Composable
import androidx.compose.runtime.getValue
import androidx.compose.runtime.mutableIntStateOf
import androidx.compose.runtime.remember
import androidx.compose.runtime.setValue
import androidx.compose.ui.Modifier
import androidx.compose.ui.viewinterop.AndroidView

@Composable
fun RatingBarInCompose(
    rating: Int,
    onRatingChanged: (Int) -> Unit,
    modifier: Modifier = Modifier
) {
    AndroidView(
        modifier = modifier,

        // 1. factory: 创建 RatingBar 实例并注册传统监听器 (View -> Compose 事件上行)
        factory = { context ->
            RatingBar(context).apply {
                numStars = 5
                stepSize = 1f
                
                // 传统 View 的事件监听：当用户手指拖动打分条时，反向更新 Compose 的 State
                setOnRatingBarChangeListener { _, newRating, _ ->
                    onRatingChanged(newRating.toInt())
                }
            }
        },

        // 2. update: 当外部传进来的 rating 状态改变时触发 (Compose -> View 状态下行)
        update = { ratingBar ->
            // 注意：先判断数值是否不同，避免重复设置触发无限死循环
            if (ratingBar.rating.toInt() != rating) {
                ratingBar.rating = rating.toFloat()
            }
        },

        // 3. onRelease: 离开屏幕时置空监听器防内存泄漏
        onRelease = { ratingBar ->
            ratingBar.onRatingBarChangeListener = null
        }
    )
}
```

<br><br>

#### 第三步:用 AndroidViewBinding 在 Compose 中加载一整块 XML 布局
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
##### 整个阶段的总结：

总结：
                ┌── 简单单个控件 (如 WebView/RatingBar) ──> 使用 AndroidView
               │                                            ├─ factory  (new 实例 + 加载监听)
               │                                            ├─ update   (状态重绘更新)
嵌入传统 View ──┤                                            └─ onRelease(资源回收)
               │
               └── 一整块复杂 XML 布局文件 ────────────────> 使用 AndroidViewBinding
                                                            └─ factory = YourBinding::inflate



<br><br>


### 主题迁移与导航接管
1. 在不重写配色，该如何让Compose组件复用旧XML的主题与配色？

2. 路由与数据共享：在传统的 nav_graph.xml + Fragment 框架下，Compose 界面如何触发页面跳转？两个 Fragment 之间如何共享同一个 ViewModel？

#### 主题与资源迁移 (Mdc3Theme 与 XML 资源复用)
##### 第一步：痛点与第一性原理
痛点：旧项目已经在 res/values/themes.xml 和 colors.xml 里定义了成百上千种主色调、背景色和字体。如果在 Compose 里重新写一遍 Color.kt 和 Type.kt，不仅工作量巨大，而且一旦旧 XML 样式修改，Compose 新页面就会出现颜色不一致的 Bug。

解法：使用 Accompanist Mdc3Theme 适配器（全称 Material Design Components 3 Theme Adapter）。

原理：Mdc3Theme 会在运行时自动读取当前 Activity/Context 生效的 XML themes.xml 属性（如 colorPrimary, colorSecondary），并在内存里自动翻译为 Compose 所需的 ColorScheme 和 Typography。

<br>

##### 第二步：使用代码示例
在任何 Compose 组件最外层包裹 Mdc3Theme 即可，内部的所有 Text 和 Icon 会自动继承 XML 里的颜色与字体：

```
import com.google.accompanist.themeadapter.material3.Mdc3Theme

@Composable
fun JuiceListItem(juice: Juice, modifier: Modifier = Modifier) {
    // 自动读取 XML 主题！无需手动定义 ComposeTheme
    Mdc3Theme {
        Row(modifier = modifier) {
            Text(
                text = juice.name,
                // MaterialTheme 的颜色与字体全由 XML themes.xml 自动提供
                style = MaterialTheme.typography.titleMedium 
            )
        }
    }
}
```

<br>

##### 第三步：在Compose中复用传统XML资源API
除了主题外， Compose 原生提供了直接读取传统 XML 资源的四个快捷函数：

```
// 1. 读取 res/values/colors.xml 里的颜色
val mainColor = colorResource(id = R.color.purple_500)

// 2. 读取 res/values/dimens.xml 里的尺寸
val paddingPadding = dimensionResource(id = R.dimen.padding_medium)

// 3. 读取 res/values/strings.xml 里的文本
val titleText = stringResource(id = R.string.app_name)

// 4. 读取 res/drawable/ 里的图片/矢量图
val logoPainter = painterResource(id = R.drawable.ic_launcher_foreground)
```


<br><br>

#### 混合架构下的导航栈与跨页面状态共享
在（例如Juice Tracker这样的）部分旧项目中，主导航框架依然是传统的 Jetpack Navigation 组件（即 nav_graph.xml + NavHostFragment）。

为了让Compose写的界面与传统的Fragment导航无缝缝合，需要如下步骤：

##### 第一步：导航解耦（不要在Compose中强绑定NavController）
原则：不要在 Compose 可组合项内部直接调用 findNavController()。 Compose UI 应该保持纯粹，只通过 Lambda 回调 将点击事件暴露给宿主 Fragment。

[Compose 界面 (TrackerScreen)]
       │ 用户点击悬浮按钮 (FAB)
       ▼ 触发 Lambda 回调 onAddJuiceClick()
[宿主 Fragment (TrackerFragment)]
       │ 执行传统 Navigation 路由跳转
       ▼ findNavController().navigate(R.id.action_tracker_to_entry)
[目标 Fragment (EntryDialogFragment)]

<br>

1️⃣ComposeUI层（只负责抛出回调）
```
@Composable
fun TrackerScreen(
    onAddJuiceClick: () -> Unit, // 定义跳转回调
    modifier: Modifier = Modifier
) {
    Scaffold(
        floatingActionButton = {
            FloatingActionButton(onClick = onAddJuiceClick) { // 点击时调用
                Icon(Icons.Default.Add, contentDescription = "Add")
            }
        }
    ) { ... }
}
```

<br>

2️⃣宿主Fragment层（负责接管并执行findNavController（））
```
class TrackerFragment : Fragment() {

    override fun onViewCreated(view: View, savedInstanceState: Bundle?) {
        super.onViewCreated(view, savedInstanceState)

        binding.composeView.setContent {
            Mdc3Theme {
                TrackerScreen(
                    onAddJuiceClick = {
                        // 在 Fragment 作用域里，执行标准的传统 Fragment 路由跳转！
                        findNavController().navigate(
                            R.id.action_trackerFragment_to_entryDialogFragment
                        )
                    }
                )
            }
        }
    }
}
```

#### 示例程序疑惑解答和知识补充：
1️⃣为什么Action 方法的参数叫 R.id.action_trackerFragment_to_entryDialogFragment？

命名规范：这是 Android Studio 官方推荐的默认生成规范，格式为：
action_[起点 Fragment]_to_[终点 Fragment]

当在nav-graph.xml拖拽连线时，IDE会自动生成这个名字。

**知识补充：**
传统的Jetpack Navigation 是通过 XML 资源文件（nav_graph.xml）来管理路由的。你在 XML 里写下的每一条 < action android:id="@+id/action_xxx" >，在 Gradle 编译项目时，都会被编译器自动写入 R.java 文件中，编译成一个 32 位的十六进制数字 ID（例如 0x7f080050）。所以调用 findNavController().navigate(R.id.xxx) 传的就是这个资源 ID。

<br>

##### 第二步：跨 View 与 Compose 页面共享 ViewModel
当用户在 EntryDialogFragment（Compose 弹窗）中添加了一杯新果汁并点击保存后，主页 TrackerFragment（包含列表）如何立刻感知并刷新？
解法：使用 Activity 作用域的共享 ViewModel。
在 TrackerFragment（主页）和 EntryDialogFragment（弹窗）中，统一使用 activityViewModels() 委托：

```
// 1. 在 TrackerFragment 中
class TrackerFragment : Fragment() {
    // 共享绑定在宿主 Activity 上的同一份 ViewModel 实例
    private val viewModel: JuiceTrackerViewModel by activityViewModels {
        AppViewModelProvider.Factory
    }
}

// 2. 在 EntryDialogFragment 中
class EntryDialogFragment : BottomSheetDialogFragment() {
    // 同样共享绑定在宿主 Activity 上的同一份 ViewModel 实例
    private val viewModel: JuiceTrackerViewModel by activityViewModels {
        AppViewModelProvider.Factory
    }
    
    private fun saveJuice() {
        viewModel.saveJuice(...) // 修改数据
        dismiss() // 关闭弹窗，主页 TrackerFragment 会自动从同一个 ViewModel 收到最新列表！
    }
}
```

#### 示例程序疑惑解答与知识补充：
1️⃣TrackerFragment 是如何收到最新列表的？saveJuice 的底层逻辑是？

activityViewModels 是桥梁，而真正驱动界面刷新的，是 ViewModel 内部的“响应式数据流”（Flow + Room）。
1. 第 1 步（共享实例）：因为两个 Fragment 都写了 by activityViewModels()，所以弹窗和主页操作的是内存中同一个 ViewModel 实例。
2. 第 2 步（修改数据）：弹窗调用 viewModel.saveJuice()，把数据写入 Room 数据库。
3. 第 3 步（数据源响应）：我们在 Unit 6 学过，Room 数据库的 DAO 查询如果返回的是 Flow< List < Juice > >，只要数据库数据发生增删改，Room 会自动把最新数据推送到 Flow 中！
4. 第 4 步（状态更新）：ViewModel 里的 juicesStream（StateFlow）收到了 Room 推送的最新列表，自动更新了自己的状态。
5. 第 5 步（UI 自动重绘）：主页 TrackerFragment 里的 Compose 界面因为写了 viewModel.juicesStream.collectAsState()，检测到了状态变化，自动触发重构（Recomposition），把新的果汁列表刷到了屏幕上！弹窗此时 dismiss 关闭，用户正好看到更新后的列表。


<br>

#### 总结流程

┌── 样式统一 ──> 使用 Accompanist Mdc3Theme 自动读取 XML themes.xml
                  │
混合开发全局治理 ──┼── 路由跳转 ──> Compose 暴露 Lambda 回调，由宿主 Fragment 统一执行 findNavController().navigate()
                  │
                  └── 状态共享 ──> 多个 Fragment 统一使用 by activityViewModels() 绑定同一 ViewModel 实例


