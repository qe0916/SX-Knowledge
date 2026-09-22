## Compose的基本布局
### 滚动列表内边距黄金法则

- **普通静态容器（Column / Row / Box）**：使用 **Modifier.padding()**。
    
- **可滚动列表容器（LazyRow / LazyColumn / LazyGrid）**：**必须使用 contentPadding = PaddingValues(...)**！
    
- **目的**：保证列表在**静止时有头尾边距**，在**滚动时保持全屏满幅穿透**，杜绝半空截断 Bug。

### Arrangement（分布/排列）和Alignment(对齐/靠边)的区别
**主轴看分布，交叉轴看对齐**
任何一个线性布局，在屏幕上都有两条相交的轴：
```
Column (上下排布)                         Row (左右排布)
        ┌────────────────────────────┐           ┌────────────────────────────┐
  主轴  │  【垂直方向 Y 轴】          │     主轴  │  【水平方向 X 轴】          │
 (Main) │  负责：子元素的整体流动方向 │    (Main) │  负责：子元素的整体流动方向 │
        ├────────────────────────────┤           ├────────────────────────────┤
 交叉轴 │  【水平方向 X 轴】          │    交叉轴 │  【垂直方向 Y 轴】          │
(Cross) │  负责：垂直于主轴的宽度方向 │   (Cross) │  负责：垂直于主轴的高度方向 │
        └────────────────────────────┘           └────────────────────────────┘
```

1. **Arrangement（排列/分配）**：**永远只管【主轴】**！负责决定多个子元素之间“**怎么分散空间、间距隔开多少 dp**”。
    
2. **Alignment（对齐/靠边）**：**永远只管【交叉轴】**！负责决定单个或多个子元素“**往左靠、往右靠、还是居中对齐**”。

<br><br>

### 延迟布局与滚动行为
**在列表中有许多元素或需要加载大型数据集时，需要使用延迟布局**

列表中的元素数量有限时，也可以选择使用简单的 `Column` 或 `Row`，然后**手动添加滚动行为**。

**手动添加滚动行为**
	使用 verticalScroll 或 horizontalScroll 修饰符。这些修饰符需要 ScrollState，后者包含当前的滚动状态，可用于从外部修改滚动状态。不需要修改滚动状态时，可以只用rememberScrollState创建一个持久的ScrollState实例。


<br><br>

## 迁移到 Jetpack Compose（Sunflower 实战）

### 一、 跨技术栈数据桥接（observeAsState）
```
// 将旧架构中的 LiveData 转为 Compose State
@Composable
fun PlantDetailDescription(viewModel: PlantDetailViewModel) {
    val plant by viewModel.plant.observeAsState()
    plant?.let { PlantDetailContent(it) }
}
```

observeAsState() 会自动感知 Composable 的生命周期。进入组合时自动注册 Observer，离开组合时自动注销，杜绝内存泄漏。

### 二、 顽固富文本与传统 View 嵌入（AndroidView）
针对 HTML 标签富文本解析等 Compose 原生不支持的场景：
```
@Composable
private fun PlantDescription(description: String) {
    // 使用 remember 缓存高 CPU 消耗的 HTML 解析
    val htmlDescription = remember(description) {
        HtmlCompat.fromHtml(description, HtmlCompat.FROM_HTML_MODE_COMPACT)
    }

    AndroidView(
        factory = { context ->
            TextView(context).apply {
                movementMethod = LinkMovementMethod.getInstance() // 激活超链接点击
            }
        },
        update = { textView ->
            textView.text = htmlDescription
        }
    )
}
```

### 三、 Fragment 生命周期对齐
```
binding.composeView.apply {
    // 必须显式绑定 Fragment 的 View 生命周期，防止后台栈提前销毁组合或内存泄漏
    setViewCompositionStrategy(
        ViewCompositionStrategy.DisposeOnViewTreeLifecycleDestroyed
    )
    setContent {
        MdcTheme { PlantDetailDescription(...) }
    }
}
```

### 四、 混合界面秒级 UI 隔离测试
```
@RunWith(AndroidJUnit4::class)
class PlantDetailDescriptionTest {

    @get:Rule
    val composeTestRule = createComposeRule()

    @Test
    fun testPlantNameDisplayed() {
        val fakePlant = Plant("id", "Apple", "Desc", 3, 30, "")
        
        composeTestRule.setContent {
            MdcTheme { PlantDetailContent(fakePlant) }
        }

        // 语义树断言
        composeTestRule.onNodeWithText("Apple").assertIsDisplayed()
    }
}
```

---
