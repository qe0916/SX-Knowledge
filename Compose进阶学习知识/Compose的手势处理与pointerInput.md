## 1. `Modifier.pointerInput` 基础

### 1.1 作用

`Modifier.pointerInput` 是 Compose 中用于**处理底层指针输入**（触摸、鼠标、触控笔等）的修饰符。它比 `clickable` 更底层、更灵活，允许自定义点击、长按、拖拽、滑动、缩放、旋转等复杂手势。

### 1.2 函数签名

```
fun Modifier.pointerInput(
    vararg keys: Any?,
    block: suspend PointerInputScope.() -> Unit
): Modifier
```

### 1.3 参数解析

- **`vararg keys: Any?`**：控制 `block` 协程的重启。当任一 key 变化时，当前协程取消，并重新启动 `block`。
    
- **`block: suspend PointerInputScope.() -> Unit`**：挂起 lambda，运行在 `PointerInputScope` 中。在此可调用 `detectTapGestures`、`detectDragGestures` 等检测器，或直接使用 `awaitPointerEventScope` 读取原始事件。协程生命周期与组件在组合中的存在时间绑定。




## 2. 多个 `pointerInput` 与事件冲突

### 2.1 两个 `pointerInput` 是什么？

它们是**两套完全独立的指针事件处理逻辑**，各自启动一个协程，并行运行。

### 2.2 为什么需要两个？

因为 `detectTapGestures` 和 `detectDragGestures` 内部都是**无限循环的挂起函数**，一旦调用就会一直等待事件，永远不返回。同一个 `pointerInput` 块内无法顺序调用两个检测器。若需同时支持点击和拖拽，必须用两个独立的 `pointerInput`，或手写 `awaitPointerEventScope` 逻辑。

### 2.3 冲突与注意事项

- 两者并行，都会收到事件。需在拖拽的 `onDrag` 中调用 `change.consume()` 消费事件，防止点击检测器误触发。
    
- **修饰符顺序**：Main pass 阶段事件从内到外（链上靠后）先处理。一般将优先级更高、更具体的手势放在后面。




## 3. `detectTapGestures` 点击检测器
### 3.1 函数签名
```
suspend fun PointerInputScope.detectTapGestures(
    onDoubleTap: ((Offset) -> Unit)? = null,
    onLongPress: ((Offset) -> Unit)? = null,
    onPress: suspend PressGestureScope.(Offset) -> Unit = NoPressGesture,
    onTap: ((Offset) -> Unit)? = null
)
```

### 3.2 参数说明

| 参数            | 触发时机                       |
| ------------- | -------------------------- |
| `onTap`       | 单击（按下后快速抬起，未触发长按/双击）       |
| `onDoubleTap` | 双击                         |
| `onLongPress` | 长按（默认约 500ms）              |
| `onPress`     | 按下时触发，可挂起等待释放或取消，适合做按下视觉反馈 |

`onPress` 中可使用 `tryAwaitRelease()`：抬起返回 `true`，取消返回 `false`，常用于按下缩放、改变透明度。

### 3.3 示例：完整点击手势

```
Box(
    modifier = Modifier
        .size(200.dp)
        .graphicsLayer { scaleX = pressScale; scaleY = pressScale }
        .background(Color(0xFF2196F3))
        .pointerInput(Unit) {
            detectTapGestures(
                onTap = { offset -> lastAction = "单击: $offset" },
                onDoubleTap = { offset -> lastAction = "双击: $offset" },
                onLongPress = { offset -> lastAction = "长按: $offset" },
                onPress = {
                    pressScale = 0.9f
                    val released = tryAwaitRelease()
                    pressScale = 1f
                    lastAction = if (released) "正常释放" else "手势取消"
                }
            )
        }
)
```


## 4. `detectDragGestures` 拖拽检测器
### 4.1 函数签名
```
suspend fun PointerInputScope.detectDragGestures(
    onDragStart: (Offset) -> Unit = { },
    onDragEnd: () -> Unit = { },
    onDragCancel: () -> Unit = { },
    onDrag: (change: PointerInputChange, dragAmount: Offset) -> Unit
)
```


### 4.2 参数说明
|参数|触发时机|
|---|---|
|`onDragStart`|拖拽开始|
|`onDrag`|拖拽过程中持续触发，`dragAmount` 是本次移动增量|
|`onDragEnd`|拖拽正常结束|
|`onDragCancel`|拖拽被取消|
**关键**：在 `onDrag` 中必须调用 `change.consume()`，防止父级或其他手势检测器响应同一事件。

### 4.3 示例：可拖拽方块
```
Box(
    modifier = Modifier
        .size(100.dp)
        .offset { IntOffset(offsetX.roundToInt(), offsetY.roundToInt()) }
        .background(if (isDragging) Color.Red else Color(0xFF2196F3))
        .pointerInput(Unit) {
            detectDragGestures(
                onDragStart = { isDragging = true },
                onDrag = { change, dragAmount ->
                    change.consume()
                    offsetX += dragAmount.x
                    offsetY += dragAmount.y
                },
                onDragEnd = { isDragging = false },
                onDragCancel = { isDragging = false }
            )
        }
)
```


- 使用 `Modifier.offset { IntOffset(...) }` 的 lambda 版本，性能更好。
    
- `dragAmount` 是相对上一次的增量，累加即可。
    
- 定向拖拽可使用 `detectHorizontalDragGestures` 或 `detectVerticalDragGestures`。


---
## 5. 辅助知识点
### 5.1 `roundToInt()`

`Float` / `Double` 的扩展函数，四舍五入为 `Int`。在拖拽中用于将浮点偏移量转换为整数像素坐标，因为 `IntOffset` 需要 `Int`。


### 5.2 点击 + 拖拽共存示例
```
Box(
    modifier = Modifier
        .size(120.dp)
        .offset { IntOffset(offsetX.roundToInt(), offsetY.roundToInt()) }
        .background(Color(0xFF4CAF50))
        .pointerInput(Unit) {
            detectTapGestures(
                onTap = { message = "被点击了" },
                onDoubleTap = { message = "被双击了" },
                onLongPress = { message = "被长按了" }
            )
        }
        .pointerInput(Unit) {
            detectDragGestures(
                onDragStart = { message = "开始拖拽" },
                onDrag = { change, dragAmount ->
                    change.consume()
                    offsetX += dragAmount.x
                    offsetY += dragAmount.y
                },
                onDragEnd = { message = "拖拽结束" }
            )
        }
)
```




## 6. 核心总结
| 知识点                  | 要点                                 |
| -------------------- | ---------------------------------- |
| `pointerInput` 参数    | `keys` 控制协程重启，`block` 是挂起手势逻辑      |
| 多个 `pointerInput`    | 两套独立并行逻辑，适用于点击和拖拽共存                |
| `detectTapGestures`  | 处理单击、双击、长按、按下反馈（`tryAwaitRelease`） |
| `detectDragGestures` | 处理拖拽，必须 `change.consume()` 防冲突     |
| `roundToInt()`       | 浮点数四舍五入为整数，用于拖拽坐标转换                |
| 修饰符顺序                | Main pass 从内到外处理，优先级高的手势放后面        |
| 生命周期                 | 组件离开组合时，`pointerInput` 协程自动取消      |
