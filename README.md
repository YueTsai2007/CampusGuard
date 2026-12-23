# 校园网守护 CampusGuard

深技大北区联通校园网自动登录工具，适配 `http://172.19.0.5/` 的 `@cucc` 页面。当前提供 Windows 与 Android 客户端。

## Android

[下载 Android APK](./release/CampusGuard-android.apk)

原生 Kotlin 客户端，支持 **SZTU** 与 **SZTU-student**。安装、权限、安全设计和源码构建见 [android/README.md](android/README.md)。

1. 将 APK 拷到手机，允许“安装未知应用”后安装。本包为可旁路安装的调试签名包。
2. 打开应用并授予定位权限。Android 读取当前 Wi-Fi 名称需要该权限，应用不会收集位置。Android 13 及以上如需后台守护通知，请同时允许通知。
3. 先连接 **SZTU** 或 **SZTU-student**，选择对应网络，填写学号（无需 `@cucc`）和密码，按需打开自动守护，点击“检测并登录”。密码留空则沿用已保存密码。
4. 检测时先经当前 Wi-Fi 探测外网；外网可用则判定在线。外网不可用时再校验门户并登录。`rad_user_info` 返回 `speed_limit_error` 时不会单独阻断登录。

凭据由 Android Keystore 加密保存。应用禁止备份，明文 HTTP 仅允许门户和连通性探测地址。发送凭据前会核对 SSID，并确认门户返回 SRun 特征与北区联通页面。

从源码构建需要 JDK 17+ 与 Android SDK：

```bash
cd android
echo "sdk.dir=$ANDROID_HOME" > local.properties
./gradlew test
./gradlew assembleRelease
```

## Windows

Windows 校园网自动登录工具（1.3.0），适配深澜北区联通页面。每 30 秒检测一次，网关与首次保存时一致、学校明确返回离线且所选网卡外网探测失败时，才会尝试登录。

### 下载与使用

[下载最新版 ZIP](./CampusGuard-win-x64.zip)

1. 在 Windows 10 或 11 x64 上解压到固定目录，运行 `CampusGuard.exe`。需要 .NET Framework 4.8 和 [WebView2 Evergreen Runtime](https://developer.microsoft.com/microsoft-edge/webview2/)。
2. 先在 Windows 中接入校园网，在“网络”里选择 **有线网络**、**SZTU** 或 **SZTU-student**，再输入自己的账号和密码，按需勾选开机启动和自动重连，点击“保存并登录”。已经在线时不会验证密码。
3. 关闭窗口后程序留在系统托盘。右键可立即检测、查看日志、暂停、显示下一次登录页面或退出。

从旧版升级时先在托盘退出旧程序，再启动新版并保存一次以更新开机启动路径。原有密码留空可沿用。详见[使用说明](使用说明.txt)。

### 网络选择

一次保存一个网络。旧配置默认为有线。无线模式只匹配所选 Wi-Fi 的完整名称，不会自动切换 Wi-Fi。若系统拒绝读取名称，请检查 Windows 定位权限。更换网关后需要重新保存。登录页返回的 IP 必须与所选网卡一致。

无线模式沿用北区联通登录页，尚未在两个校园 Wi-Fi 上实测。如认证地址、页面或运营商不同，程序会跳过。

### 适配与隐私

- 仅适配 `http://172.19.0.5/` 的北区联通页面。网卡或网关变化后需要在可信校园网重新保存。
- 学校登录页使用 HTTP，页面有被篡改的风险。网关匹配不能验证服务器身份。请勿在不可信网络配置。
- 程序用当前 Windows 用户的 DPAPI 加密保存凭据。为兼容旧版，本地目录仍为 `%LOCALAPPDATA%\CampusLinkCUCC`。请勿分享此目录。
- 连通性检测会请求 Microsoft 和 Mozilla 的探测地址。程序通过 WebView2 操作学校页面，不支持验证码或二次认证。
- 发布的 EXE 未做代码签名。报告问题时请勿提交账号、密码、认证请求、完整页面截图或配置文件。

### 从源码构建

在装有 .NET Framework 4.8 的 Windows x64 系统中，使用 PowerShell 在仓库根目录执行：

```powershell
.\build.ps1
```

首次构建从 NuGet 下载指定版本的 WebView2 SDK 并校验 SHA-256。产物为 `CampusGuard.exe`。微软组件的许可和声明见 [WebView2-LICENSE.txt](WebView2-LICENSE.txt) 和 [WebView2-NOTICE.txt](WebView2-NOTICE.txt)，仅适用于对应第三方组件。
