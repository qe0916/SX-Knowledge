# 三大方法，U型责任链与底层寻路机制真相
## 一、 核心载体：MotionEvent 事件序列
```
ACTION_DOWN (手指刚触碰屏幕) ──> 决定性“问路石”！若返回 false，后续 MOVE/UP 将彻底被剥夺接收资格！
     │
     ├─> ACTION_MOVE (手指在屏幕上滑动) ──> 触发 0 次到数百次
     │
     ├─> ACTION_UP   (手指离开屏幕)     ──> 正常交互的终点
     │
     └─> ACTION_CANCEL (事件被上层拦截)  ──> 异常终止（如父容器抢夺了滑动权）
```

## 二、 事件分发三大核心方法权限表

|组件类型|dispatchTouchEvent<br>(负责分发)|onInterceptTouchEvent<br>(负责拦截)|onTouchEvent<br>(负责消费)|角色定位（第一性原理）|
|---|---|---|---|---|
|**Activity**|✅ 有|❌ 无|✅ 有|**顶层调度员**：只管把事件向下派发，若全屏没人要，自己负责兜底。|
|**ViewGroup**<br>(如 LinearLayout, 容器)|✅ 有|**✅ 专属独有！**|✅ 有|**中层管理者**：拥有专属拦截权。既可向下放行给子 View，也可中途拦截自用。|
|**View**<br>(如 Button, 单一控件)|✅ 有|❌ 无|✅ 有|**基层干活人**：叶子节点，无下级。没有拦截权，只决定自己消不消费。|

## 三、 核心传递模型：U 型责任链管道
```
Activity.dispatchTouchEvent()
                              │
                              ▼ (向下分发)
                 ViewGroup.dispatchTouchEvent()
                              │
                    ViewGroup.onInterceptTouchEvent()?
                    ├── (返回 true: 拦截！) ──> 直接交由 ViewGroup.onTouchEvent()
                    │
                    └── (返回 false: 放行) ──> 继续向下分发
                                                     │
                                                     ▼
                                           View.dispatchTouchEvent()
                                                     │
                                                     ▼ (到达底层叶子)
                                            View.onTouchEvent()
                                                     │
               ┌─────────────────────────────────────┴─────────────────────────────────────┐
               ▼ (返回 true: 消费成功！)                                                  ▼ (返回 false: 拒绝消费)
    事件流在此终结，后续 MOVE/UP 均分发给该 View。                             事件沿 U 型管道自底向上回溯给父级 ViewGroup.onTouchEvent()
                                                                                           │
                                                                                           ▼ (若依然返回 false)
                                                                                  最终回溯给 Activity.onTouchEvent() 兜底
```

## 四、 为什么必须自顶向下分发？（底层硬件真相）
```
1. **硬件命中测试（Hit-Testing）**：  
    手机触摸屏硬件只产生原始物理坐标 (X, Y)。系统必须从树根（Activity）向下逐级比对子控件的坐标边界，才能精准找到落点处的叶子控件。
    
2. **容器拦截优先权**：  
    赋予父容器（如 ScrollView、ViewPager）在 onInterceptTouchEvent 中优先判断手势意图的权力，是解决滑动冲突与多组件协同的架构基础。
```


# 外部拦截法，内部拦截法与ACTION_CANCEL
## 一、 滑动冲突的数学判定法则
当外层父容器（如垂直 ScrollView）与内层子容器（如水平 ViewPager）同时具备滑动能力时，通过**位移增量绝对值**进行意图判定：
```
|ΔX| > |ΔY| ──> 用户意图为【水平滑动】 ──> 事件必须放行给子 View (ViewPager / 地图)
|ΔY| > |ΔX| ──> 用户意图为【垂直滑动】 ──> 事件必须由父容器拦截消费 (ScrollView)
```

## 二、 解法一：外部拦截法（Parent-Driven · 官方推荐）
由父容器在 onInterceptTouchEvent 中当家作主进行分流拦截：
```
class ParentScrollView @JvmOverloads constructor(
    context: Context, attrs: AttributeSet? = null
) : ScrollView(context, attrs) {

    private var lastX = 0f
    private var lastY = 0f

    override fun onInterceptTouchEvent(ev: MotionEvent): Boolean {
        var intercepted = false
        val x = ev.x
        val y = ev.y

        when (ev.action) {
            MotionEvent.ACTION_DOWN -> {
                lastX = x
                lastY = y
                // ⚠️ 绝对铁律：ACTION_DOWN 必须返回 false 放行给子 View！
                // 否则后续 MOVE/UP 不再走拦截判断，子 View 彻底瘫痪
                intercepted = false
            }
            MotionEvent.ACTION_MOVE -> {
                val deltaX = Math.abs(x - lastX)
                val deltaY = Math.abs(y - lastY)
                // 核心判定：竖滑大于横滑时强行拦截
                intercepted = deltaY > deltaX
            }
            MotionEvent.ACTION_UP -> {
                // 必须返回 false，保证子 View 内部的普通点击事件 (OnClickListener) 能正常触发
                intercepted = false
            }
        }
        return intercepted
    }
}
```

## 三、 解法二：内部拦截法（Child-Driven · 适用于源码不可改时）
外层父容器无法修改源码时，子控件通过 parent.requestDisallowInterceptTouchEvent 反客为主：
```
// 子 View 重写 dispatchTouchEvent 控制父容器
class ChildView @JvmOverloads constructor(
    context: Context, attrs: AttributeSet? = null
) : View(context, attrs) {

    private var lastX = 0f
    private var lastY = 0f

    override fun dispatchTouchEvent(ev: MotionEvent): Boolean {
        val x = ev.x
        val y = ev.y

        when (ev.action) {
            MotionEvent.ACTION_DOWN -> {
                lastX = x
                lastY = y
                // 按下瞬间命令父容器：“不许拦截我！”
                parent.requestDisallowInterceptTouchEvent(true)
            }
            MotionEvent.ACTION_MOVE -> {
                val deltaX = Math.abs(x - lastX)
                val deltaY = Math.abs(y - lastY)
                if (deltaY > deltaX) {
                    // 发现是纵向滑动，解除禁令放行给父容器：“你可以拦截了！”
                    parent.requestDisallowInterceptTouchEvent(false)
                }
            }
        }
        return super.dispatchTouchEvent(ev)
    }
}
```

## 四. ACTION_CANCEL的底层机制
```
[子 View 接收 DOWN 处于按下状态 (isPressed=true)]
                       │
                       ▼ (父容器在中途 MOVE 发生拦截)
          系统向子 View 发送 ACTION_CANCEL
                       │
                       ▼ (子 View 触发状态重置)
   复位 isPressed=false、清空水波纹、取消 pending 点击，杜绝按钮高亮假死 Bug！
```

