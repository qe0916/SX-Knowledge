## 一、 支柱一：高德搜索 API 协程化挂起封装 (suspendCancellableCoroutine)

### 1. 契约设计与 continuation 机制

- **核心目的**：将高德旧式 Java 异步监听（OnPoiSearchListener）封装为符合现代单向数据流的挂起函数。
    
- **continuation 角色**：协程挂起时的“唤醒凭据”。
    
    - 搜索成功：调用 continuation.resume(Result.success(stations)) 恢复协程并返回值；
        
    - 搜索失败：调用 continuation.resume(Result.failure(e))；
        
    - 结构化取消：在 continuation.invokeOnCancellation 块中解绑监听，防止页面退出后的内存泄漏。
        

### 2. POI 周边搜索核心参数矩阵
```
// 1. 查询条件：关键词、分类码("011100"为充电设施)、城市编码
val query = PoiSearchV2.Query("充电站", "011100", "").apply {
    pageSize = 10 // 车载屏展示 10 条为宜，防止图层过密
    pageNum = 1
}

// 2. 划定圆形周边检索边界：中心点经纬度、检索半径(米)、是否按距离升序排列
poiSearch.bound = PoiSearchV2.SearchBound(LatLonPoint(lat, lng), 5000, true)
```





## 二、 支柱二：自定义动态气泡 UI 离屏光栅化 (View-to-Bitmap)

### 1. 为什么不能直接把 Compose / XML 放上地图？

高德底层运行在 C++ / OpenGL 渲染线程，**只认内存位图纹理（BitmapDescriptor）**，不识别 Android 的 View 树或 Compose 节点树。

### 2. 离屏光栅化（Offscreen Rasterization）标准流水线
```
┌─────────────────────────────────────────────────────────────┐
│ 步骤 1：动态构造轻量 View 布局容器 (设置圆角背景、文字、Padding)│
└──────────────────────────────┬──────────────────────────────┘
                               │
┌──────────────────────────────▼──────────────────────────────┐
│ 步骤 2：离屏测量 (Measure)                                  │
│ layout.measure(MeasureSpec.UNSPECIFIED, UNSPECIFIED)        │
└──────────────────────────────┬──────────────────────────────┘
                               │
┌──────────────────────────────▼──────────────────────────────┐
│ 步骤 3：离屏排版 (Layout)                                    │
│ layout.layout(0, 0, layout.measuredWidth, layout.measuredHeight) │
└──────────────────────────────┬──────────────────────────────┘
                               │
┌──────────────────────────────▼──────────────────────────────┐
│ 步骤 4：独立画布压制 (Canvas Draw)                           │
│ Canvas(bitmap).apply { layout.draw(this) }                  │
│ 输出：BitmapDescriptorFactory.fromBitmap(bitmap)            │
└─────────────────────────────────────────────────────────────┘
```



## 三、 支柱三：视口智能自适应与图层交互联动

### 1. 全景视口包裹铁律 (LatLngBounds)

- **核心防呆设计**：LatLngBounds.Builder() 中**必须包含当前车身坐标**（builder.include(carLocation)），防止自适应缩放后驾驶员自身车标被移出屏幕，失去参考系。
    
- **安全边距**：newLatLngBounds(bounds, paddingPx) 四周留出 100~150px，避免图标被状态栏或悬浮卡片遮挡。
    

### 2. 图层跃迁与高亮交互规范

- **层级（zIndex）法则**：
    
    - 普通未选中气泡：zIndex = 1f；
        
    - 被点击选中的气泡：**zIndex = 999f**，并动态调用 marker.setIcon(highlightBitmap) 变色高亮，确保其永远浮在视野最顶层，不被相邻 Marker 遮挡。
        
- **事件桥接**：setOnMarkerClickListener 必须返回 true，拦截高德系统自带的简陋气泡，将控制权交给 Compose 的 AnimatedVisibility 弹窗。