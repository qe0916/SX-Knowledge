# 广播机制
## 一、 广播的第一性原理与核心定位

- **模式本质**：发布-订阅（Publish-Subscribe）模式的跨进程（IPC）单向消息总线。
    
- **唯一使命**：处理 **“操作系统与 App 之间”**（如电量、充电、开机、断网）或 **“不同 App 进程之间”** 的一对多事件通知。
    
- **现代架构禁忌**：应用内部（同进程）通信已**彻底废弃本地广播**，统一使用 SharedFlow / StateFlow。


## 二、 动态注册 vs 静态注册（Android 8.0+ 限制）

```
┌─────────────────────────────────────────────────────────────┐
│ 1. 动态注册 (代码中 Context.registerReceiver)              │
│    - 优点：随页面生命周期启停，安全省电。                     │
│    - 规则：现代 Android 绝大多数广播必须使用动态注册！        │
├─────────────────────────────────────────────────────────────┤
│ 2. 静态注册 (AndroidManifest.xml 中配置)                   │
│    - 优点：App 彻底关闭后依然能被广播唤醒拉活。               │
│    - 限制：Android 8.0+ 全面封杀隐式静态广播（仅开机自启等少数白名单允许）。│
└─────────────────────────────────────────────────────────────┘
```

## 三、 现代 Compose 动态监听系统广播标准模板
利用 DisposableEffect 实现生命周期对齐与自动注销：
```
@Composable
fun BatteryReceiverSample() {
    val context = LocalContext.current
    var isCharging by remember { mutableStateOf(false) }

    DisposableEffect(context) {
        val receiver = object : BroadcastReceiver() {
            override fun onReceive(context: Context, intent: Intent) {
                val status = intent.getIntExtra(BatteryManager.EXTRA_STATUS, -1)
                isCharging = status == BatteryManager.BATTERY_STATUS_CHARGING
            }
        }

        val filter = IntentFilter(Intent.ACTION_BATTERY_CHANGED)
        // 注册广播监听
        context.registerReceiver(receiver, filter)

        // 离开页面时强制注销，杜绝 Receiver 内存泄漏！
        onDispose {
            context.unregisterReceiver(receiver)
        }
    }
}
```

## 四、 广播安全攻防三道防线(防外部恶意 App 偷听或伪造广播)
1. 定向包名：发送时调用 intent.setPackage(context.packageName)，限制为内部私信；
2. 签名级权限：声明 protectionLevel="signature" 权限，保证仅同签名应用可通信；
3. 导出控制：动态注册时使用 Context.RECEIVER_NOT_EXPORTED，防止外部仿冒攻击。

## 五、 onReceive 耗时红线与任务接力
**ANR 禁区与进程被杀风险**
- onReceive() 运行在主线程，执行耗时操作（超过 10 秒）会直接触发 **ANR 闪退**；
- onReceive() 执行完后进程会变成低优先级缓存进程，随时被系统杀死。
- **规范**：耗时任务（如拉取大文件、同步数据库）必须在 onReceive() 中通过 **WorkManager.getInstance(context).enqueue(...)** 委托给系统后台调度。

# ContentProvider与Settings Provider
## 一、 ContentProvider 第一性原理：
- **物理隔离**：Linux 进程沙盒将 App 的 /data/data/包名/databases/app.db 文件的物理读写权限严格限制在专属 UID 内，外部应用无法直接读写该文件。
    
- **破壁机制**：App 通过实现 ContentProvider 在沙盒上开设标准对外窗口，通过 **统一资源标识符（Uri）** 暴露安全的增删改查（CRUD）接口。

```
标准 URI 结构：content://com.example.app.provider/users/1
               └──┬───┘  └──────────┬──────────┘ └──┬─┘ └┬┘
                Scheme           Authority       Path   ID (可选)
```

## 二、 核心三要素与客户端调用
1. **Uri**：跨进程数据的标准化资源门牌号；
    
2. **ContentResolver**：客户端通过 context.contentResolver 发起跨进程 CRUD；
    
3. **UriMatcher**：服务端路由匹配分发器，将进来的 URI 映射为对应的数字代码执行 SQL。

```
// 客户端发起跨进程标准查询
val cursor = context.contentResolver.query(
    Uri.parse("content://com.example.app.provider/users"),
    arrayOf("id", "name"), // 查询列
    "age > ?",             // 查询条件
    arrayOf("18"),         // 条件参数
    "id DESC"              // 排序
)
```

## 三、Settings Provider（系统设置与车机配置）
Android 操作系统全局参数（亮度、飞行模式、音量、车机全局开关）底层全由系统级 ContentProvider 托管：
```
// 1. 读取系统屏幕亮度 (0 ~ 255)
val brightness = Settings.System.getInt(
    context.contentResolver,
    Settings.System.SCREEN_BRIGHTNESS,
    128
)

// 2. 读取系统飞行模式状态 (0: 关, 1: 开)
val isAirplaneMode = Settings.Global.getInt(
    context.contentResolver,
    Settings.Global.AIRPLANE_MODE_ON,
    0
)
```

结合Compose实现跨进程响应式监听（ContentObserver）：
```
@Composable
fun SystemBrightnessMonitor() {
    val context = LocalContext.current
    var brightness by remember { mutableIntStateOf(128) }
    val brightnessUri = Settings.System.getUriFor(Settings.System.SCREEN_BRIGHTNESS)

    DisposableEffect(brightnessUri) {
        val observer = object : ContentObserver(Handler(Looper.getMainLooper())) {
            override fun onChange(selfChange: Boolean) {
                // 系统亮度在下拉栏被修改时，自动同步更新 Compose 状态！
                brightness = Settings.System.getInt(context.contentResolver, Settings.System.SCREEN_BRIGHTNESS, 128)
            }
        }

        // 注册跨进程内容观察者
        context.contentResolver.registerContentObserver(brightnessUri, false, observer)

        // 离开页面时注销，杜绝泄露
        onDispose {
            context.contentResolver.unregisterContentObserver(observer)
        }
    }

    Text("当前系统亮度: $brightness")
}
```

## 四. 底层机制与安全红线
1️⃣ 突破Binder 1MB限制的物理真相（CursorWindow）
ContentResolver.query() 查询万条海量数据时不会触发 TransactionTooLargeException，因为底层使用了 **CursorWindow 匿名共享内存（Ashmem）**。Binder 管道只负责传输一个 **4 字节的文件描述符（fd）**，客户端通过共享内存零拷贝分批次读取，性能极高。

2️⃣ 清单安全红线：
android:exported="false"  
私有 ContentProvider 必须显式声明 android:exported="false"。若误设为 true，手机内任何第三方恶意 App 均可越权静默窃取所有用户数据甚至恶意删库。

# Binder、AIDL 底层原理与系统组件总线
## 一.Android 跨进程通信（IPC）四大核心工具全景定位

|机制 / 组件|通信模式|适用场景|性能与并发|典型实战案例|
|---|---|---|---|---|
|**BroadcastReceiver** (广播)|**一对多**<br>(发布-订阅)|单向通知类事件，跨应用/系统级广播唤醒|异步分发，较慢|电量变化、网络切换、应用安装卸载|
|**ContentProvider** (内容提供器)|**一对多**<br>(标准 CRUD)|跨应用共享结构化海量数据，提供查询窗口|基于 CursorWindow 共享内存，**高吞吐零拷贝**|手机通讯录、相册、Settings Provider 系统设置|
|**Messenger** (信使)|**点对点**<br>(轻量消息)|两个进程间简单的排队通信与双向应答|基于 Handler 串行排队，**不支持高并发**|简单后台服务状态查询、轻量日志上报|
|**AIDL + Binder** (接口定义语言)|**点对点**<br>(全功能 RPC)|**高并发、多线程、同步/异步实时方法调用**|**极高**（Binder 单次拷贝 + 16线程池并发）|**车载多屏中控互联、车控核心服务、微信支付 SDK**|

## 二、 Binder 物理基石：mmap 单次内存拷贝机制
传统 Linux IPC（Socket、管道）需经历两次内存拷贝，Binder 通过内存映射将性能做到极致：
```
【客户端进程 (Client)】                【Linux 内核空间 (/dev/binder)】            【服务端进程 (Server)】
 ┌────────────────┐                     ┌────────────────────────┐                ┌────────────────┐
 │ 用户空间内存   │ ──(第 1 次拷贝 copy)─>│  物理内核缓冲区 (Buffer) │                │ 用户空间内存   │
 └────────────────┘                     └───────────┬────────────┘                └───────▲────────┘
                                                    │                                     │
                                                    └──────(通过 mmap 建立直接地址映射)────┘
                                                           【无需第 2 次拷贝！服务端直接读取物理内存！】
```

**Binder 核心优势:**
1. **高性能**：通过 mmap 仅需 **1 次数据拷贝**；
    
2. **极高安全性**：内核级为每次调用注入真实的 CallingUID / CallingPID，无法伪造身份；
    
3. **1MB 事务限制**：Binder 缓冲区大小通常限制在约 1MB（超出会抛 TransactionTooLargeException），大文件必须配合 ContentProvider 共享内存或文件描述符传输。

## 三、 AIDL 核心架构：Stub（存根）与 Proxy（代理）
AIDL 编译器在编译期自动生成类结构，屏蔽复杂的底层序列化细节：
```
┌── 客户端持有: Proxy (代理对象) ──> 负责将方法与参数打包成 Parcel，调用 transact()
AIDL 核心角色 ──┤
               └── 服务端实现: Stub  (存根对象) ──> 继承自 Binder，在 onTransact() 中解包并执行真实逻辑
```

### 1. AIDL 契约接口 (IVehicleControl.aidl)
```
package com.example.vehicle;

interface IVehicleControl {
    int getSpeed();
    void setTemperature(int temp);
}
```

### 2. 服务端实现 Stub (VehicleService.kt)
```
class VehicleService : Service() {
    // 运行在 Binder 线程池中，必须保证多线程安全！
    private val binder = object : IVehicleControl.Stub() {
        private val currentTemp = AtomicInteger(24) // 线程安全变量

        override fun getSpeed(): Int = 80

        override fun setTemperature(temp: Int) {
            currentTemp.set(temp)
        }
    }

    override fun onBind(intent: Intent?): IBinder = binder
}
```

### 3. 客户端绑定与调用 (MainActivity.kt)
```
class MainActivity : ComponentActivity() {
    private var vehicleService: IVehicleControl? = null

    private val connection = object : ServiceConnection {
        override fun onServiceConnected(name: ComponentName?, service: IBinder?) {
            // 👈 Stub.asInterface 自动判断：跨进程返回 Proxy，同进程返回 Stub 实体！
            vehicleService = IVehicleControl.Stub.asInterface(service)
        }
        override fun onServiceDisconnected(name: ComponentName?) {
            vehicleService = null
        }
    }
}
```

## 四.容灾防线：Binder死亡监听（DeathRecipient）
解决服务端进程意外崩溃导致客户端持有“僵尸代理”并触发 DeadObjectException 崩溃的痛点：
```
val deathRecipient = object : IBinder.DeathRecipient {
    override fun binderDied() {
        // 1. 解绑旧监听并置空
        serviceBinder.unlinkToDeath(this, 0)
        vehicleService = null

        // 2. 触发自动重连机制（Re-bind Service）
        rebindService()
    }
}

// 绑定成功后挂载死亡监听
serviceBinder.linkToDeath(deathRecipient, 0)
```