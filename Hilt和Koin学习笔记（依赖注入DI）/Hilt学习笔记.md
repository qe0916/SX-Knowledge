## 第一部分：编译期原理与三大基础注解
### 一. Hilt与Koin的区别

|维度|Koin (运行时注入)|Hilt (编译期注入)|
|---|---|---|
|**底层实现**|**运行时 (Runtime) 反射-less 字典匹配**|**编译期 (Compile-time) 通过 KSP 生成纯 Java/Kotlin 工厂字节码**|
|**依赖声明**|编写 Kotlin DSL (module { single { ... } })|编写标准注解 (@Inject, @Module, @Provides)|
|**安全性**|漏注依赖在运行时触发 Crash|**漏注依赖在编译期直接构建失败（Build Error），线上零 Crash**|
|**构建开销**|几乎不增加编译时间|KSP 注解扫描会稍微增加大型项目的编译时间|

<br><br>

### 二. 现代环境配置（Kotlin2.0+KSP+Version Catalog）
1. gradle/libs.version.toml
```
[versions]
hilt = "2.51.1"

[libraries]
hilt-android = { group = "com.google.android.dagger", name = "hilt-android", version.ref = "hilt" }
hilt-compiler = { group = "com.google.android.dagger", name = "hilt-compiler", version.ref = "hilt" }
androidx-hilt-navigation-compose = { group = "androidx.hilt", name = "hilt-navigation-compose", version = "1.2.0" }

[plugins]
hilt-android = { id = "com.google.dagger.hilt.android", version.ref = "hilt" }
```
2. app/build.gradle.kts
```
plugins {
    alias(libs.plugins.ksp)          // 必须启用 KSP
    alias(libs.plugins.hilt.android) // 启用 Hilt 插件
}

dependencies {
    implementation(libs.hilt.android)
    ksp(libs.hilt.compiler) // 由 KSP 负责扫描注解并生成工厂代码
    implementation(libs.androidx.hilt.navigation.compose)
}
```

<br><br>

### 三. 核心三大注解及底层机制
1. 全局总开关：@HiltAndroidApp
用法：标记在自定义的Application类上。
机制：触发 Hilt 在编译期生成整个依赖图谱的根容器（SingletonComponent），是整个 App 依赖注入的起点。

```
@HiltAndroid
App class MainApplication : Application()
```


2. 界面容器标记：@AndroidEntryPoint
用法：标记在 Activity、Fragment 或 View 上。
机制：告诉 Hilt 此处是一个依赖注入的入口点，使其能够接收注入对象。
```
@AndroidEntryPoint
class MainActivity : ComponentActivity() { ... }
```

3. 构造函数注入标记： @Inject constructor
用法：标记在开发者自己编写的类的构造函数上。
机制：告诉 Hilt 编译器如何“生产”这个类的实例，并自动递归解析构造函数内部的入参。
```
class AnalyticsHelper @Inject constructor() {
    fun track(event: String) { ... }
}

class UserRepository @Inject constructor(
    private val analytics: AnalyticsHelper // Hilt 自动递归寻找 AnalyticsHelper 填入
)
```

### 四. 核心避坑与原理解析
1. 容器缺失 Crash 机制

- 现象：Activity 标了 @AndroidEntryPoint，但 Application 漏标了 @HiltAndroidApp。
    
- 结果：Activity 启动时找不到父级 SingletonComponent 容器，抛出 IllegalStateException 闪退。

2. @Inject constructor 的能力边界

- **适用范围**：仅适用于开发者拥有源码、且具备公共构造函数的普通类。
    
- **无法处理的场景**：
    
    1. **第三方库类**（如 Retrofit、OkHttpClient，无源码修改权限）；
        
    2. **接口（Interface）**（接口没有构造函数，无法被实例化）；
        
    3. **Builder 模式构造的对象**（如 RoomDatabase）。  
        👉 **解决方案**：针对上述无法使用 @Inject 的场景，必须使用 Hilt 的 **@Module + @Provides / @Binds** 进行配置。

---

## 第二部分：Module依赖提供与接口绑定
### 一.HiltModule的核心定位与两大核心注解
当需要向 Hilt 提供 **第三方类库对象（如 Retrofit、Room）** 或 **接口实现类绑定** 时，必须使用 @Module：
```
@Module                               // 1. 声明为依赖提供模块
@InstallIn(SingletonComponent::class) // 2. 声明生命周期安装在全局单例容器中
object NetworkModule { ... }
```

<br><br>

### 二.场景一：使用@Provides注入第三方类（Room与Retrofit）
适用于需要执行自定义构建逻辑、调用 Builder 模式的对象：
1. 数据库与DAO模块模板
```
@Module
@InstallIn(SingletonComponent::class)
object DatabaseModule {

    @Provides
    @Singleton // 确保全应用唯一实例
    fun provideDatabase(@ApplicationContext context: Context): AppDatabase {
        return Room.databaseBuilder(context, AppDatabase::class.java, "app.db")
            .fallbackToDestructiveMigration()
            .build()
    }

    @Provides // 无需 @Singleton，DAO 随 Database 单例复用
    fun provideUserDao(database: AppDatabase): UserDao {
        return database.userDao()
    }
}
```

2. 网络层 Retrofit 模块模版 (NetworkModule.kt)
```
@Module
@InstallIn(SingletonComponent::class)
object NetworkModule {

    @Provides
    @Singleton
    fun provideRetrofit(): Retrofit {
        return Retrofit.Builder()
            .baseUrl("https://api.example.com/")
            .addConverterFactory(GsonConverterFactory.create())
            .build()
    }

    @Provides
    @Singleton
    fun provideApiService(retrofit: Retrofit): ApiService {
        return retrofit.create(ApiService::class.java)
    }
}
```

<br><br>

### 三. 场景二：使用@Binds绑定抽象接口与实现类
适用于：开发者自己编写的接口与实现类（且实现类构造函数已标记 @Inject）。
```
@Module
@InstallIn(SingletonComponent::class)
abstract class RepositoryModule { // ⚠️ 使用 @Binds 时类必须是 abstract

    @Binds
    @Singleton
    abstract fun bindUserRepository(
        impl: UserRepositoryImpl // 👈 入参：真实的具体实现类
    ): UserRepository           // 👈 返回值：对外暴露的抽象接口
}
```

<br><br>

### 四. @Provides与@Binds的比对（底层机制）
|维度|@Provides|@Binds|
|---|---|---|
|**函数形式**|带有具体函数体 { ... } 的普通函数|**没有函数体的抽象函数 abstract fun**|
|**模块形式**|object 或普通 class|**必须是 abstract class 或 interface**|
|**底层本质**|一个真正会被执行的工厂构建方法|**一条写给编译器的“类型等号契约声明（类型别名）”**|
|**适用场景**|第三方类、Builder 模式构造、需要多行代码配置的对象|**纯接口与实现类的绑定**|
|**字节码性能**|生成独立的 Factory.java 类（微小开销）|**零额外字节码开销（直接转发构造函数，性能最佳）**|


---

## 第三部分：ViewModel注入与Compose导航作用域
### 一. @HiltViewModel的核心机制
通过在 ViewModel 上标注 @HiltViewModel 与 @Inject constructor，彻底消灭 ViewModelProvider.Factory 样板代码：
```
@HiltViewModel
class MarsViewModel @Inject constructor(
    private val repository: MarsPhotosRepository // 自动沿依赖图谱注入
) : ViewModel() { ... }
```

#### 补充：为什么无需在 Module 中注册 ViewModel？
- ViewModel 属于拥有 @Inject constructor 的具体类，Hilt 编译器在编译阶段通过扫描直接生成专属的 ViewModelAssistedFactory 字节码，无需额外的 Module 配置。

<br><br>

### 二. Compose UI中的零样板消费
在 Compose 界面中，通过导入 androidx.hilt.navigation.compose.hiltViewModel 直接获取实例：
```
@Composable
fun MarsScreen(
    // 一行代码搞定创建、依赖装配与生命周期绑定
    viewModel: MarsViewModel = hiltViewModel()
) {
    val uiState by viewModel.uiState.collectAsState()
    // UI 渲染...
}
```

<br><br>

### 三. 页面生命周期与内存回收机制（onCleared（））
```
[用户打开页面] ──> 生成 NavBackStackEntry ──> hiltViewModel() 实例化 ViewModel
                                                     │
                                                     ▼ (在当前页面内旋转屏幕)
                                           ViewModel 自动保活 (状态不丢失)
                                                     │
                                                     ▼ (用户按返回键退出 popBackStack())
[用户退出页面] ──> NavBackStackEntry 销毁 ──> 触发 onCleared() (自动取消协程并清空内存)
```

#### 补充：为什么 ViewModel 必须随页面退出而销毁？
- ViewModel 不是全局单例，它持有着当前页面的 UiState、大数据列表和活跃的 viewModelScope 协程。如果页面退出后不执行 onCleared() 释放，连续浏览多个页面将导致大量废弃 ViewModel 常驻内存，直接引发 OutOfMemoryError（OOM 闪退）

<br><br>

### 四. 跨页面共享ViewModel实战（父级导航栈绑定）
当多个子页面需要共享同一个ViewModel实例时，使用 hiltViewModel(parentBackStackEntry)：
```
composable("step_one") { backStackEntry ->
    // 获取父级导航图条目
    val parentEntry = remember(backStackEntry) {
        navController.getBackStackEntry("checkout_flow")
    }
    // 绑定至父级生命周期，实现多页面共享同一个实例
    val sharedViewModel: OrderViewModel = hiltViewModel(parentEntry)
    StepOneScreen(viewModel = sharedViewModel)
}
```


## 第四部分：限定符,Context注入与WorkManager辅助注入
### 一. 预置Context机制（@ApplicationContext vs @ActivityContext）
为避免单例对象持有短命 Context 引发内存泄漏，Hilt 内置了两个严格的限定注解：

|注解|绑定的 Context|生命周期|适用场景|
|---|---|---|---|
|**@ApplicationContext**|全局 Application|与 App 进程同生共死（最长）|**Room 数据库、DataStore、Repository、网络拦截器（单例安全）**|
|**@ActivityContext**|当前 Activity|随屏幕旋转/页面关闭而销毁（极短）|**需要依附 Activity 窗口的传统 Dialog、UI 适配器**|

```
@Provides
@Singleton
fun provideDatabase(@ApplicationContext context: Context): AppDatabase { ... }
```

<br><br>

### 二. 自定义限定符（@Qualifier）消除依赖二义性
当同一个返回类型（如OkHttpClient）存在多个不同配置的实例时，使用@Qualifier创建自定义注解，在编译期杜绝歧义：
1. 定义限定符
```
@Qualifier
@Retention(AnnotationRetention.BINARY)
annotation class AuthOkHttpClient


//@Qualifier <--- 告诉 Hilt：我是用来解决重名冲突的专属标签 
//@Retention(AnnotationRetention.BINARY) <--- 告诉编译器：保留在字节码里供编译期 KSP 读取，不占运行期内存 
//annotation class AuthOkHttpClient <--- 自定义的强类型注解名称

@Qualifier
@Retention(AnnotationRetention.BINARY)
annotation class PublicOkHttpClient
```

2. 在Module中绑定并使用
```
@Module
@InstallIn(SingletonComponent::class)
object NetworkModule {

    @AuthOkHttpClient // 👈 打上限定标记 A
    @Provides
    @Singleton
    fun provideAuthClient(): OkHttpClient {
        return OkHttpClient.Builder().addInterceptor(AuthInterceptor()).build()
    }

    @PublicOkHttpClient // 👈 打上限定标记 B
    @Provides
    @Singleton
    fun providePublicClient(): OkHttpClient = OkHttpClient()

    // 精准索取带 Token 的客户端
    @Provides
    @Singleton
    fun provideAuthRetrofit(@AuthOkHttpClient client: OkHttpClient): Retrofit {
        return Retrofit.Builder().client(client).build()
    }
}
```

#### 补充：为什么必须使用限定符
若同类型存在多个 @Provides 且未加限定符，Hilt 会在 **编译期（Build 阶段）直接报错 [Dagger/DuplicateBindings]** 拒绝打包，从源头杜绝二义性。

<br><br>


### 三. Hilt 与 WorkManager 深度集成（@HiltWorker + @AssistedInject）
1. AndroidMainfest.xml拦截默认初始化
```
<provider
    android:name="androidx.startup.InitializationProvider"
    android:authorities="${applicationId}.androidx-startup"
    android:exported="false"
    tools:node="merge">
    <meta-data
        android:name="androidx.work.WorkManagerInitializer"
        android:value="androidx.startup"
        tools:node="remove" /> <!-- 抹杀默认反射工厂 -->
</provider>
```

2. Application 注入 HiltWorkerFactory
```
@HiltAndroidApp
class MainApplication : Application(), Configuration.Provider {

    @Inject
    lateinit var workerFactory: HiltWorkerFactory

    override val workManagerConfiguration: Configuration
        get() = Configuration.Builder().setWorkerFactory(workerFactory).build()
}
```

3. 编写辅助注入函数Worker（@AssistedInject）
```
@HiltWorker
class SyncWorker @AssistedInject constructor(
    @Assisted context: Context,             // WorkManager 运行时动态提供的工单数据
    @Assisted workerParams: WorkerParameters,// WorkManager 运行时动态提供的工单数据
    private val repository: UserRepository   // Hilt 依赖容器提供的静态单例仓库
) : CoroutineWorker(context, workerParams) {

    override suspend fun doWork(): Result {
        repository.fetchUserProfile()
        return Result.success()
    }
}
```

### 四. 参数产生机制对比图
```
			   ┌── 动态运行现场参数 (@Assisted) ──> 由 WorkManager 运行时现场生成提供(Context, Params)
               │
SyncWorker ────┤
(辅助注入)       
               └── 静态业务依赖项 (Hilt 容器) ───> 由 Hilt 依赖图谱提前在全局单例池中匹配提供 (Repository)
```



