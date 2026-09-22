
## 一、 轨迹推进引擎机制（“铁轨与列车”模型）
```
静态路径点列表 (routePoints: 固定的物理铁轨)
    │
    ▼ (协程循环: 0 until routePoints.size - 1)
提取 (当前点 routePoints[i] ──► 下一点 routePoints[i+1])
    │
    ├─► GeoMathHelper.calculateBearing() ──► 动态求解车头切向角度 (atan2)
    ├─► carMarker.position = 当前点 & rotateAngle = 角度
    ├─► 相机 3D 跟随: CameraPosition(target=当前点, tilt=50f, bearing=角度)
    └─► delay(600L) ──► 非阻塞时间节拍器，挂起让渡主线程渲染帧
```


## 二、 高德 SDK 与 Google Maps API 的跨平台差异

- **setPadding 差异**：Google Maps 的 Map 对象自带 setPadding(l, t, r, b)，而**高德的 AMap 类本身无此方法**（高德通过 CameraUpdateFactory 传参或 setPointToCenter 改变屏幕中心点）。强调 aMap.setPadding 会触发 Unresolved reference。
    
- **Setter 命名陷阱**：在 MarkerOptions 中，设置贴地平躺必须调用 **setFlat(true)**，而 isFlat() 是无参 Getter，误传参数会触发重载匹配失败。

## 三、 Compose 与传统 Android 混编避坑指南

### 1. 扩展图标库分离机制

- **现象**：Icons.Default.Navigation 报 Unresolved reference 'icons'。
    
- **根因**：Google 官方将全量 Material 图标从基础库抽离以减小 APK。
    
- **标准依赖引入（BOM 模式）**：
    
- gradle/libs.versions.toml:
```
androidx-compose-material-icons-extended = { group = "androidx.compose.material", name = "material-icons-extended" }
```

- app/build.gradle.kts:
```
implementation(libs.androidx.compose.material.icons.extended)
```


### 2. 双 Color 类命名空间冲突 (Class Name Collision)
- **现象**：Icon(..., tint = Color.WHITE) 报错 None of the following candidates is applicable。
    
- **根因**：
    
    - 传统绘图类 android.graphics.Color.WHITE 返回的是 **Int 整数值**；
        
    - Compose Icon 的 tint 参数强制要求 **androidx.compose.ui.graphics.Color 对象**。
        
- **解决方案**：
    
    - 显式限定：tint = androidx.compose.ui.graphics.Color.White（注意 Compose 为首字母大写 White）；
        
    - 或在导包处起别名：import android.graphics.Color as AndroidColor。
        

---


## 四、 协程生命周期熔断

- **cruiseJob?.cancel()**：在用户点击退出导航或 Activity 执行 onDestroy 时必须手动切断，防止后台死循环推进导致内存泄漏与野指针绘制。

