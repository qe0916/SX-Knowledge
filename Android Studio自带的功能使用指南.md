# Android Studio功能使用指南

## 安卓界面层工具窗口

### Device Manager

Device Explorer（在旧版本 Android Studio 中称为 Device File Explorer）是 Android Studio 内置的设备文件资源管理器。
你可以把它理解为 Android 模拟器或连接的真机上的“此电脑”或“访达（Finder）”。它允许开发者直接浏览、调取、上传、下载或删除 Android 设备文件系统中的任何文件。

**核心作用与使用场景**
在 Android 开发中，Device Explorer 主要有以下 3 个核心作用：

1. 突破沙盒限制，查看应用私有文件（最核心作用）
   Android 系统出于安全考虑，采用了严格的沙盒隔离机制（Sandbox）。应用通过 context.filesDir 或 context.cacheDir 保存的文件，都存放在内部私有路径：
   /data/data/<你的应用包名>/
   普通用户视角：手机自带的“相册”或外部“文件管理器”是无法访问这个私有目录的；
   开发者视角：通过 Device Explorer，开发者可以在电脑上直接展开 /data/data/com.example.bluromatic/ 目录，精准查看后台代码到底有没有成功创建文件。

<br>

2. 调试其他本地持久化组件（未来排错利器）
   后续你在排查数据库或偏好设置的 Bug 时， Device Explorer 是使用频率极高的工具：

| 要排查的技术组件  | 对应在 Device Explorer 中的路径                                  |
|:--------- |:--------------------------------------------------------- |
| Room 数据库  | /data/data/<包名>/databases/xxx.db （可以直接导出到电脑用 SQLite 工具打开） |
| DataStore | 偏好设置    /data/data/<包名>/files/datastore/ 或 /shared_prefs/ |
| 临时缓存文件    | /data/data/<包名>/cache/                                    |

<br>

3. 常用操作右键菜单指南：
   在 Device Explorer 的文件树中，选中任意文件右键：
- Save As...：把设备/模拟器里的文件（如数据库、图片）下载保存到电脑本地；
- Upload...：把电脑本地的文件上传推进模拟器目录中；
- Delete：手动强制删除应用生成的缓存或数据库（常用于测试应用在“首次启动/无缓存”时的逻辑表现）。

<br><br>

### App Inspection

App Inspection 的革命性在于：实时动态交互（Live & Interactive）。
当你的 App 在模拟器/真机上运行时，App Inspection 会实时抓取内存中的状态。你在手机上每点一下，电脑上的数据库、后台任务和网络请求就会同步更新。

在App Inspection中整合了四个专用检查器：

1. Database Inspector（数据库检查器）—— 对应 Unit 6 (Room)
   干什么用的：实时查看和修改手机内部的 Room/SQLite 数据库表。
   核心功能：
   实时数据同步（Live Updates）：勾选“Keep database connections open”，当你在 App 中插入一条新数据时，表格视图会瞬间自动刷出新行，无需手动刷新。
   直接修改数据库：你可以直接在表格的格子里修改字符串或数字，改完后，App 界面上的 Flow / StateFlow 会立刻响应并刷新 UI（测试边缘数据的神器，无需重新运行 App）。
   手动执行 SQL 语句：可以在输入框里直接运行自定义的 SELECT / UPDATE / DELETE 语句。
2. Background Task Inspector（后台任务检查器）—— 对应 Unit 7 (WorkManager)
   干什么用的：可视化追踪 WorkManager 任务流、JobScheduler 和后台服务。
   核心功能：
   任务链可视化：如果使用 beginWith().then() 开启了链式任务，这里会直观展示树状依赖图。
   状态追踪：实时显示 Worker 处于 ENQUEUED（黄）、RUNNING（蓝）、SUCCEEDED（绿）还是 CANCELLED（灰）。
   查看 Data 键值对：点击任意一个 Worker，右侧面板直接列出传入的 inputData 和传出的 outputData（如图片 URI），无需写 Log.d()。
3. Network Inspector（网络检查器）—— 对应 Unit 5 (Retrofit)
   干什么用的：拦截并分析 App 发出的所有 HTTP/HTTPS 网络请求（无需配置复杂的 Fiddler/Charles 抓包工具）。
   核心功能：
   请求与响应明细：查看 Retrofit 发出的 URL、请求头（Headers）、请求体（Body）以及服务器返回的 JSON 数据。
   性能耗时分析：直观展示每个接口的响应时间（DNS 解析、连接建立、数据传输时间）与数据包大小。
4. Layout Inspector / Compose Inspector（布局检查器）—— 对应 Unit 1-4 (Compose)
   干什么用的：分析 UI 界面结构与 Compose 重构（Recomposition）性能。
   核心功能：
   Compose 重构计数（Recomposition Counts）：高亮显示哪些 Compose 组件正在被频繁重绘，帮你定位因为状态不当导致的界面卡顿/无效重绘 Bug。
   状态查看：点击界面上的任意组件，直接查看它当前绑定的状态变量值。