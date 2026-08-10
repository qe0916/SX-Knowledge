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

|要排查的技术组件	|对应在 Device Explorer 中的路径|
|:--|:--|
|Room 数据库	|/data/data/<包名>/databases/xxx.db （可以直接导出到电脑用 SQLite 工具打开）
|DataStore |偏好设置	/data/data/<包名>/files/datastore/ 或 /shared_prefs/
|临时缓存文件	|/data/data/<包名>/cache/

3. 常用操作右键菜单指南：
在 Device Explorer 的文件树中，选中任意文件右键：
- Save As...：把设备/模拟器里的文件（如数据库、图片）下载保存到电脑本地；
- Upload...：把电脑本地的文件上传推进模拟器目录中；
- Delete：手动强制删除应用生成的缓存或数据库（常用于测试应用在“首次启动/无缓存”时的逻辑表现）。