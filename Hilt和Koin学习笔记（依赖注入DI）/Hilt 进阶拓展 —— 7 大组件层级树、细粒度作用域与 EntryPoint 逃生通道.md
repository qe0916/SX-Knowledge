总结了 Hilt 在处理传统四大组件（Service / BroadcastReceiver）、复杂生命周期作用域以及非 Hilt 原生支持类（如 ContentProvider / 三方库对象）时的进阶机制与逃生通道。

## 一、 字段注入（Field Injection）

在由 Android 操作系统直接例化、无法使用构造函数注入的原生组件（如 Activity、Fragment、Service）中，使用字段注入：
```
@AndroidEntryPoint
class LegacyActivity : ComponentActivity() {

    // ⚠️ 字段注入约束：
    // 1. 变量不能是 private（私有），否则 Hilt 生成的类无法直接访问赋值；
    // 2. 通常配合 lateinit var 使用。
    @Inject
    lateinit var analyticsAdapter: AnalyticsAdapter

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        // 在 super.onCreate() 执行完毕后，analyticsAdapter 已经被自动完成赋值，可直接使用
        analyticsAdapter.track("Activity_Created")
    }
}
```

---

## 二、 Hilt 7 大内置组件层级与生命周期树

Hilt 并不是只有一个全局容器，它根据 Android 原生组件的生命周期，在底层构建了一棵 **自上而下的树状组件层级（Component Hierarchy）**：
```
				┌── SingletonComponent (与 Application 同寿命)
               │      └── ServiceComponent (与 Service 同寿命)
               │
组件继承树 ────┼── ActivityRetainedComponent (屏幕旋转不销毁)
               │      └── ViewModelComponent (与 ViewModel 同寿命)
               │
               └── ActivityComponent (随 Activity 每次重建而重建)
                      ├── FragmentComponent (与 Fragment 同寿命)
                      │      └── ViewWithFragmentComponent
                      └── ViewComponent (与普通 View 同寿命)
```

### 补充：组件继承三大法则
1. **单向可见性**：子组件可以自动获取**自身及所有祖先父组件**中的依赖；但父组件**无法获取**子组件中的依赖。
    
2. **作用域越级约束**：不能把安装在 ActivityComponent（短命）里的依赖，注入给 SingletonComponent（长命）的单例中（防止内存泄漏）。
    
3. **默认未标记行为**：如果一个依赖没有加任何 @Scope 注解，Hilt 默认不会缓存它，**每次注入都会 new 一个全新实例（相当于 Un-scoped 多例）**。

---

## 三、 细粒度作用域注解矩阵（Scope Matrix）

将 Module 用 @InstallIn 安装到对应组件时，方法可以使用对应的作用域注解来控制**单例存活的生命周期范围**：


|作用域注解 (Scope)|绑定的 Hilt 组件|创建时机|销毁时机|适用场景|
|---|---|---|---|---|
|**@Singleton**|SingletonComponent|Application.onCreate|App 进程被杀死|全局数据库、Retrofit、Repository、DataStore|
|**@ActivityRetainedScoped**|ActivityRetainedComponent|Activity 首次创建|Activity 彻底退出（finish）|**跨屏幕旋转保持单例**的业务状态对象|
|**@ViewModelScoped**|ViewModelComponent|ViewModel 实例化|ViewModel.onCleared|ViewModel 内部独享的缓存辅助类|
|**@ActivityScoped**|ActivityComponent|Activity onCreate|Activity onDestroy|与当前窗口绑定的 UI 工具、Dialog|
|**@FragmentScoped**|FragmentComponent|Fragment onAttach|Fragment onDestroy|Fragment 专属的导航器、适配器|
|**@ServiceScoped**|ServiceComponent|Service onCreate|Service onDestroy|后台服务专用的播放控制器、定位追踪器|

---

## 四、 各组件的默认隐式预置绑定（Default Bindings）

当你把 Module 安装到特定组件时，Hilt 会**自动向依赖图谱中免费提供该组件的上下文对象**，你无需写 @Provides 即可在参数中直接索取：

|安装的目标组件|Hilt 自动提供的隐式默认绑定对象|
|---|---|
|SingletonComponent|Application|
|ActivityRetainedComponent|Application|
|ViewModelComponent|SavedStateHandle, Application|
|ActivityComponent|Application, Activity (即当前的 Activity 实例)|
|FragmentComponent|Application, Activity, Fragment|
|ViewComponent|Application, Activity, View|
|ServiceComponent|Application, Service|

---

## 五、 非 Hilt 原生支持类的逃生通道：自定义入口点（@EntryPoint）

### 1. 适用场景

@AndroidEntryPoint 仅支持标准 Android 组件。遇到以下**无法直接标记 @AndroidEntryPoint 的特殊类**时，必须使用 @EntryPoint 手动索取依赖：

- 系统底层的 ContentProvider；
    
- 某些只接受反射/无参构造的第三方 SDK 回调类；
    
- 动态功能模块（Dynamic Feature Modules）；
    
- 纯 C++/JNI 调用的桥接对象。
    

### 2. 标准实现两步法

#### 步骤 1：定义 EntryPoint 接口与需要暴露的方法
```
// 声明一个入口点，指定从全局单例池 SingletonComponent 中获取依赖
@EntryPoint
@InstallIn(SingletonComponent::class)
interface ContentProviderEntryPoint {
    // 声明你需要索取的依赖对象
    fun getAnalyticsService(): AnalyticsService
}
```

#### 步骤 2：在不受支持的类中通过 EntryPoints.get() 手动拉取
```
class CustomContentProvider : ContentProvider() {

    override fun query(...): Cursor? {
        val appContext = context?.applicationContext ?: throw IllegalStateException()

        // 核心：使用 EntryPoints.get() 静态方法手动提取依赖
        val entryPoint = EntryPoints.get(
            appContext,
            ContentProviderEntryPoint::class.java
        )
        
        // 拿到注入的对象并调用
        val analytics = entryPoint.getAnalyticsService()
        analytics.track("ContentProvider_Query")

        return null
    }

    override fun onCreate(): Boolean = true
    // ... 其他抽象方法实现 ...
}
```

---

## 六、 Service 与 BroadcastReceiver 的注入

在传统的后台 Service 和广播中，注入方式与 Activity 完全相同：
```
// 1. Service 注入
@AndroidEntryPoint
class MusicPlaybackService : Service() {
    @Inject lateinit var playerController: PlayerController

    override fun onStartCommand(intent: Intent?, flags: Int, startId: Int): Int {
        playerController.play()
        return START_STICKY
    }
    override fun onBind(intent: Intent?): IBinder? = null
}

// 2. BroadcastReceiver 注入
@AndroidEntryPoint
class BootCompletedReceiver : BroadcastReceiver() {
    @Inject lateinit var syncRepository: SyncRepository

    override fun onReceive(context: Context, intent: Intent) {
        if (intent.action == Intent.ACTION_BOOT_COMPLETED) {
            syncRepository.scheduleSync()
        }
    }
}
```