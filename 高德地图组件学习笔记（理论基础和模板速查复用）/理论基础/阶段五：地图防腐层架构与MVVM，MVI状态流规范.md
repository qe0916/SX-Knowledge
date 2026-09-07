## 一、 架构坏味道 (Anti-Patterns) 审查清单

1. **严禁泄漏**：ViewModel 中禁止出现任何 AMap、TextureMapView、Marker 等 SDK 原生引用（导致内存泄漏与单元测试崩溃）。
    
2. **严禁依赖倒置失守**：业务实体类中禁止直接使用 com.amap.api.maps.model.LatLng，必须使用纯 Kotlin 领域模型。
    
3. **瞬态与常态混淆**：相机视口移动必须走 **一次性副作用通道（Channel / SharedFlow）**，不能存在于 StateFlow 中，避免重组或旋转屏幕时相机无限重复平移。


## 二、 核心领域模型与适配器模式 (ACL)

### 1. 业务领域通用坐标模型 (GeoPoint.kt)
```
package com.example.map.domain.model

data class GeoPoint(val latitude: Double, val longitude: Double)
```

### 2. 边界转换器 (Mappers)
```
fun LatLng.toDomain() = GeoPoint(latitude, longitude)
fun GeoPoint.toAmap() = LatLng(latitude, longitude)
```




## 三、 单向数据流 (UDF) 标准设计模板
```
用户操作 (UI Intent) ──► ViewModel ──► 业务用例 (UseCase/Repo)
                             │
            ┌────────────────┴────────────────┐
            ▼                                 ▼
   StateFlow<MapUiState>             Channel<MapUiEffect>
   (常态：图层数据、选中项)            (瞬态：相机平滑缩放、错误弹窗)
            │                                 │
            ▼                                 ▼
   渲染 Marker / 列表高亮              执行 aMap.animateCamera()
```

ViewModel模板
```
class MapViewModel : ViewModel() {
    private val _uiState = MutableStateFlow(MapUiState())
    val uiState: StateFlow<MapUiState> = _uiState.asStateFlow()

    private val _effectChannel = Channel<MapUiEffect>(Channel.BUFFERED)
    val uiEffect = _effectChannel.receiveAsFlow()

    fun moveToLocation(point: GeoPoint) {
        viewModelScope.launch {
            _effectChannel.send(MapUiEffect.AnimateTo(point))
        }
    }
}
```

