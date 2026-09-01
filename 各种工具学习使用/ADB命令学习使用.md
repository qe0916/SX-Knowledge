## adb基础架构与核心工作原理

```
💻 开发机器（Host）                        📱 运行中的 Android 设备
┌─────────────────────────────────┐       ┌─────────────────────────────────┐
│  adb 客户端 (Client)             │       │                                 │
│  (通过终端发出 adb 命令时启动)    │       │
│                │                │       │                                 │
│                ▼                │       │                                 │
│  adb 服务器 (Server)             ├──────►│  adb 守护进程 (adbd)            │
│  (后台进程，绑定5037端口，管理通信)  │  TCP  │  (每台设备后台运行，执行具体指令) │
└─────────────────────────────────┘ 5037  └─────────────────────────────────┘
```


# ADB核心指令速查手册
## 场景1：设备连接与通信管理

|命令	|作用	|工业级实战场景
|:--|:--|:--
|adb devices	|列出当前连接的所有模拟器和真机设备	|检查设备是否连接成功、是否处于 unauthorized（未授权）状态。
|adb kill-server <br> adb start-server	|杀掉/重启 ADB 后台守护进程	|连接卡死、设备掉线找不到时的神级重置命令。
|adb -s <设备ID> <命令>	|向指定设备发送命令	|当电脑同时插着真机和开着模拟器时，指定对哪台机器操作。

## 场景2：应用安装，卸载与包管理（pm命令）
pm（Package Manager）是 Android 系统的包管理器：
```
# 1. 安装 APK（-r 代表保留数据覆盖安装，-d 允许降级安装）
adb install -r app-debug.apk

# 2. 卸载应用（-k 代表保留缓存数据卸载）
adb uninstall com.example.myapp

# 3. 列出手机中安装的所有第三方应用包名
adb shell pm list packages -3

# 4. 强制清空应用的所有本地数据（相当于在系统设置里点击“清除数据”，重置到刚安装状态）
adb shell pm clear com.example.myapp
```

## 场景3：组件调度与深层链接测试（am命令）
am（Activity Manager）是 Android 系统的活动管理器，用于调起页面、发送广播、启动服务：
```
# 1. 启动指定页面的 Activity
# 格式：adb shell am start -n <包名>/<完整类名>
adb shell am start -n com.example.myapp/.MainActivity

# 2. 模拟 Deep Link 深层链接唤醒（测试我们在 Navigation 学过的深链！）
adb shell am start -d "rally://single_account/Checking" -a android.intent.action.VIEW

# 3. 强行杀死应用进程（测试 App 被系统在后台 Kill 后的状态恢复）
adb shell am force-stop com.example.myapp

# 4. 发送自定义广播（测试 BroadcastReceiver）
adb shell am broadcast -a com.example.ACTION_LOGOUT
```

## 场景4：文件传输与屏幕录制（告别手动传文件）
```
# 1. 把电脑本地的文件推送到手机中（如测试图片）
adb push <设备储存文件路径>

# 2. 把手机内部的文件拉取下载到电脑本地（如导出崩溃日志、数据库 .db 文件）
adb pull /data/data/com.example.myapp/databases/app.db <本地文件路径>

# 3. 截屏并保存到手机
adb shell screencap -p /sdcard/screenshot.png

# 4. 录制手机屏幕操作视频（录屏做 Bug 汇报非常方便）
adb shell screenrecord /sdcard/demo.mp4
```

## 场景5：日志精准抓取与过滤（logcat）
在离开 Android Studio 或排查启动闪退时使用：
```
# 1. 清空当前手机的所有旧日志缓存
adb logcat -c

# 2. 仅抓取特定 Tag 的日志（例如只看我们的 "TAG_TEST" 标签）
adb logcat -s TAG_TEST

# 3. 抓取包含崩溃异常（Crash / Fatal）的堆栈信息，并保存到电脑桌面文件
adb logcat *:E > <文件路径>
// *:E是日志过滤器，格式为标签:优先级，*表示所有日志标签，E表示优先级为Error。表示只显示所有标签中优先级为 Error 或更严重的日志。
// > 是命令行的输出重定向符号，将前面的命令产生的标准输出写入到后面的文件中
```

## 场景6：网络反向代理与端口映射（reverse·联调）
场景：你在电脑本地搭建了一个后端 Node/Java 模拟服务器（运行在 http://localhost:8080），真机连上 USB 想要访问电脑上的这个接口：
```
# 将手机端的 8080 端口直接映射到电脑的 8080 端口
adb reverse tcp:8080 tcp:8080
```

映射后，在手机 App 里的 Retrofit 直接请求 http://localhost:8080/api/，就能直接调通电脑本地的服务器