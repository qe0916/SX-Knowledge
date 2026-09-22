
## 一、 实体生命周期管理（防重叠与 GPU 显存泄漏）

- **PolylineOptions**：纯参数图纸，无 Native 渲染开销。
    
- **Polyline（activePolyline）**：OpenGL 显存内的真实图元句柄。
    
- **防御铁律**：每次重绘新折线前及页面 onDestroy 时，必须显式调用 **activePolyline?.remove()** 并置空，防止折线重叠发黑及底层显存无限泄漏。

## 二、 路况变色与 Kotlin .apply 局部变量假赋值陷阱

### 1. 经典暗坑：局部变量静默失效

- **现象**：代码写了 val zIndex = 50f 或 val lineJoinType = ...，编译通过但折线美化完全不生效。
    
- **根因**：高德 PolylineOptions 为链式调用方法（如 zIndex(50f)），在 apply 中加了 val 会变成声明一个随用随丢的 Kotlin 本地局部变量，并未配置进对象。
    
- **标准调用范式**：
```
val polylineOptions = PolylineOptions().apply {
    addAll(routePoints)
    colorValues(trafficColors) // 顶点与颜色 1:1 严格对齐
    useGradient(false)         // 核心：调用 Setter useGradient(false)，而非 Getter isUseGradient()
    width(22f)
    lineJoinType(PolylineOptions.LineJoinType.LineJoinRound) // 拐角圆滑
    lineCapType(PolylineOptions.LineCapType.LineCapRound)   // 首尾圆头
    zIndex(50f)
}
```


## 三、 视口包裹：LatLngBounds.Builder

- **机制**：收集成百上千个坐标点，一键生成包裹全线的最简几何外接矩形（SW 西南角与 NE 东北角）。
    
- **安全边距**：newLatLngBounds(bounds, 160) 强制留白，防止导航线被屏幕圆角或悬浮卡片遮挡。

## 四、 经典调试案发现场：?.let 静默跳过 (Silent Null Skip)

- **Bug 现象**：按钮点击波纹正常，但地图毫无反应，无任何 Crash 报错。
    
- **根因还原**：声明了全局引用 private var aMapInstance: AMap? = null，但在 onMapReady 中**遗漏了赋值语句 aMapInstance = aMap**。
    
- **运行机制**：在执行 aMapInstance?.let { ... } 时，由于对象为 null，大括号内部代码被 Kotlin 安全操作符整体静默跳过。
    
- **排错法则**：当 ?.let 块内毫无动静且无报错时，第一排查点永远是 **前置对象是否未初始化为 null**