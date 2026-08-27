
**依赖注入（DI）是控制反转（IoC）原则的最直接实现。**  
它的本质是**“装配车间与管道连接工”**：将对象的“创建与组装逻辑”从具体的“业务逻辑与 UI 渲染”中彻底剥离出来，实现高内聚、低耦合、易重构和可测试的工业级架构。

---

## 一、 架构分工：DI 在 MVVM 中“变与不变”的边界
```
┌────────────────────────────────────────────────────────────────────────┐
│                        业务代码 (90% 完全不变)                          │
│                                                                        │
│  [Compose UI] ──> [ViewModel] ──> [Repository] ──> [Room / Retrofit]   │
│  (组件声明/状态监听)  (UDF/StateFlow)  (增删改查业务)   (SQL / HTTP 请求)      │
└────────────────────────────────────────────────────────────────────────┘
                                    ▲
                                    │ 自动组装与输送 (10% 胶水代码)
┌───────────────────────────────────┴────────────────────────────────────┐
│                    依赖注入框架 (Koin / Hilt)                          │
│  - 负责 Room Database / Retrofit / DAO 的全局单例创建                  │
│  - 负责将 Context 安全注入到 Repository                                │
│  - 负责消灭 ViewModelProvider.Factory，自动组装 ViewModel              │
│  - 负责接管 WorkManager 的 Worker 实例化                              │
└────────────────────────────────────────────────────────────────────────┘
```

---

## 二、 Koin vs Hilt 终极全景对比矩阵


|架构维度|手动注入 (AppContainer)|Koin (轻量级/KMP首选)|Hilt (Google 官方/大厂标配)|
|---|---|---|---|
|**底层实现原理**|人肉手写类和接口，逐层套娃|**运行时 (Runtime)** 纯 Kotlin DSL 字典匹配|**编译期 (Compile-time)** 通过 KSP 生成 Java/Kotlin 字节码工厂|
|**错误暴露时机**|编译期（手写拼错时）|**运行时 (Runtime Crash)**，漏写依赖运行到对应页面才崩|**编译期 (Build Error)**，漏写依赖直接拒绝编译打包|
|**构建耗时**|零额外开销|**极快**（几乎不增加编译时间）|增加注解处理时间（KSP 扫描代码图谱）|
|**语法风格**|冗长的接口、实现类与 Factory|优雅简洁的 Kotlin DSL (module, single)|严谨的 Java/Kotlin 注解树 (@Inject, @Module)|
|**ViewModel 支持**|必须手写 ViewModelProvider.Factory|viewModel { ... } + koinViewModel()|@HiltViewModel + hiltViewModel()（**无需 Module**）|
|**Context 注入**|构造函数逐层手动透传|androidContext()（自动获取 Application）|@ApplicationContext / @ActivityContext 强类型注解|
|**WorkManager**|无法直接构造函数注入|workManagerFactory() + worker { ... }|@HiltWorker + @AssistedInject|
|**多模块解耦**|困难（容易发生跨模块循环依赖）|**极佳**（各模块独立声明 module，主模块聚合）|**极佳**（各模块独立声明 @Module，自动收集）|
|**跨平台支持**|手动适配|**天然支持 Kotlin Multiplatform (KMP)**|仅限 Android / JVM 平台|

---

## 三、 Koin 核心 API 与语法速查

### 1. 核心 DSL 声明与注入
```
val appModule = module {
    // 单例（全局唯一，按需懒加载）
    single<UserRepository> { UserRepositoryImpl(androidContext()) }
    
    // 多例/工厂（每次索取都 new 新对象）
    factory { FormatHelper() }

    // 链式提取复杂对象 (DAO / Retrofit Api)
    single { Room.databaseBuilder(androidContext(), AppDatabase::class.java, "app.db").build() }
    single { get<AppDatabase>().userDao() }
    single { Retrofit.Builder().baseUrl("https://api.com/").client(get()).build() }
    single { get<Retrofit>().create(ApiService::class.java) }

    // ViewModel 注册（消灭 Factory）
    viewModel { UserViewModel(userRepository = get()) }

    // WorkManager 注册
    worker { SyncWorker(context = get(), workerParams = get(), userRepository = get()) }
}
```

### 2. 启动与使用
- Application初始化：
```
startKoin {
    androidLogger()
    androidContext(this@MyApplication)
    workManagerFactory() // 启用 WorkManager 工厂
    modules(networkModule, databaseModule, appModule) // 支持多模块聚合
}
```
- Compose UI中使用
```
@Composable
fun UserScreen(viewModel: UserViewModel = koinViewModel()) { ... }
```

---

## 四、 Hilt 核心注解与语法速查
### 1. 核心五大注解体系

- **@HiltAndroidApp**：标记于 Application，生成全局根依赖容器 SingletonComponent。
    
- **@AndroidEntryPoint**：标记于 Activity / Fragment，声明为注入入口。
    
- **@Inject constructor(...)**：标记于普通类的构造函数，告诉 Hilt 如何制造该类。
    
- **@HiltViewModel**：标记于 ViewModel，结合 Compose 的 hiltViewModel() 一键注入。
    
- **@Module + @InstallIn(SingletonComponent::class)**：声明第三方类或接口绑定的提供车间。

### 2. @Provides 与 @Binds 模版
```
// 1. 提供第三方复杂对象 (@Provides)
@Module
@InstallIn(SingletonComponent::class)
object NetworkModule {
    @Provides
    @Singleton
    fun provideRetrofit(): Retrofit = Retrofit.Builder().baseUrl("...").build()

    @Provides
    @Singleton
    fun provideApiService(retrofit: Retrofit): ApiService = retrofit.create(ApiService::class.java)
}

// 2. 绑定接口与实现类 (@Binds 零字节码开销)
@Module
@InstallIn(SingletonComponent::class)
abstract class RepositoryModule {
    @Binds
    @Singleton
    abstract fun bindUserRepository(impl: UserRepositoryImpl): UserRepository
}
```

### 3. 自定义限定符（解决依赖二义性）
```
@Qualifier
@Retention(AnnotationRetention.BINARY) // 保留至字节码供 KSP 读取，不占运行时内存
annotation class AuthOkHttpClient

// 区分注入
@Provides
@AuthOkHttpClient
fun provideAuthClient(): OkHttpClient { ... }

@Provides
fun provideRepo(@AuthOkHttpClient client: OkHttpClient): MyRepo { ... }
```

---

## 五.底层原理与高频避坑铁律
### 1. Context内存泄漏铁律
绝对红线：单例严禁持有 Activity Context

- **原理**：single / @Singleton 对象与进程同寿命；Activity 随旋转屏幕或返回退出频繁销毁。
    
- **后果**：单例若持有 Activity 引用，GC 无法回收已销毁的 Activity，导致 View、Bitmap 全部泄漏，最终引发 OutOfMemoryError（OOM 闪退）。
    
- **规范**：在单例（Repository、Database、网络拦截器）中，**必须且只能使用 androidContext() (Koin) 或 @ApplicationContext (Hilt)**！

### 2. WorkManager 默认初始化拦截机制 
为什么必须在AndroidManifest.xml 中写 tools:node="remove"？

- **默认黑客行为**：AndroidX App Startup 借助 ContentProvider.onCreate() 先于 Application.onCreate() 执行的特性，自动使用默认反射工厂启动了 WorkManager。
    
- **DI 框架破局**：在 Manifest 中使用 tools:node="remove" 在打包时将 WorkManagerInitializer 从 APK 中物理抹除，从而把控制权交还给 Application.onCreate()，让 Koin 的 workManagerFactory() 或 Hilt 的 HiltWorkerFactory 抢先就位。
    

### 3. @AssistedInject 辅助注入的本质
- **普通注入参数（Repository）**：在应用启动/编译时就已经在 Hilt 容器池中准备就绪的**静态单例工具**。
    
- **辅助参数（@Assisted context, @Assisted workerParams）**：只有后台任务在**运行时真正被操作系统唤醒的一瞬间**，由 WorkManager 现场生成的**动态工单现场数据**。
    
- **@AssistedInject**：连接两者的桥梁，让 Hilt 容器与系统运行时协同完成最终拼装。

### 4. ViewModel 的生命周期与 onCleared()
为什么ViewModel不是单例？：

ViewModel 绑定于页面路由的 NavBackStackEntry。

- 页面打开：分配内存保活状态（旋转屏幕不丢失）；
    
- 页面退出（popBackStack()）：NavBackStackEntry 销毁，触发 onCleared() **自动掐断 viewModelScope 协程并清空内存**，防止浏览多个页面导致内存积压。
    
