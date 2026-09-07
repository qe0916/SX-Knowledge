## 一、 支柱一：路径规划服务与 TMC 数据拓扑解构

### 1. 复杂数据链穿透原则

高德驾车算路（RouteSearchV2）返回的数据结构高度嵌套，要提取实时分段路况，必须逐层深入至 **TMC（Traffic Message Channel）**：
```
DriveRouteResult (算路总结果)
 └── DrivePath (推荐方案，通常取第 0 项最优路线)
      └── DriveStep (机动动作切片，如“前方 300 米左转”)
           └── TMC (核心路况切片)
                ├── status: "畅通" | "缓行" | "拥堵" | "严重拥堵"
                └── polyline: [LatLonPoint, ...] (该路况下的离散经纬度点)
```


### 2. 协程挂起封装规范

- 使用 suspendCancellableCoroutine 将旧式 OnRouteSearchListener 封装为挂起函数；
    
- 在 continuation.invokeOnCancellation 中注销监听器引用，防止退出页面后发生内存泄漏。



## 二、 支柱二：OpenGL 顶点分段着色机制 (Polyline & colorValues)

### 1. 顶点着色铁律

- **一一对应原则**：PolylineOptions.colorValues 传入的颜色数组大小，**必须与 addAll() 传入的坐标点集合大小保持一致**。底层着色器会将每个坐标顶点与颜色值按索引绑定。
    
- **渐变开关**：**isUseGradient = false**。导航路线必须设为 false，确保不同路况之间呈现清晰硬切效果，而非模糊的渐变过渡。
    

### 2. 车规级颜色与线形美化规范
```
val polylineOptions = PolylineOptions().apply {
    addAll(totalPoints)
    colorValues = totalColors // 绿(#00B060)、黄(#FFB000)、红(#FF4D4F)
    isUseGradient = false
    width(28f)                // 车载高辨识度线宽 (24f~32f)
    lineJoinType = PolylineOptions.LineJoinType.LineJoinRound // 拐角圆润平滑
    lineCapType = PolylineOptions.LineCapType.LineCapRound   // 首尾端点圆头
    zIndex = 50f
}
```



## 三、 支柱三：指令工厂与视口生命周期治理

### 1. CameraUpdateFactory 工厂模式本质

- moveCamera 和 animateCamera 的参数由工厂统一生产，屏蔽底层三维矩阵变换的复杂数学计算；
    
- **航线全览指令**：
```
val boundsBuilder = LatLngBounds.Builder()
routePoints.forEach { boundsBuilder.include(it) }
// 四周预留 150~200px 边距，防止折线被状态栏或底部卡片遮挡
val update = CameraUpdateFactory.newLatLngBounds(boundsBuilder.build(), 180)
aMap.animateCamera(update, 1000L, null)
```


### 2. 折线内存与图层防叠铁律

- 重新规划或切换站点前，**必须显式调用 activePolyline?.remove()** 并置空引用；
    
- 严禁无节制叠加 addPolyline()，否则会导致重叠渲染发脏并引发 Native 显存泄漏。


## 四、 核心语法与 Compose 交互速查

- **LatLng（com.amap.api.maps.model.LatLng）**：全行业通用的地理坐标数据类（封装 latitude 纬度与 longitude 经度）。
    
- **currentRoutePlan?.let { plan -> ... }**：Kotlin 安全调用作用域函数。当对象非空时执行代码块并提供非空别名，消除空指针风险。
    
- **AnimatedVisibility**：Compose 声明式显隐容器。通过 visible = condition 与 enter = slideInVertically(...) 实现平滑的滑动入场与退场，替代生硬的 if 瞬断渲染。