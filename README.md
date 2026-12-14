# 校园网守护 CampusGuard

Windows 有线校园网自动登录工具，适配深澜北区联通页面。每 30 秒检测一次，网关与首次保存时一致、学校明确返回离线且有线外网探测失败时，才会尝试登录。

## 下载与使用

[下载最新版 ZIP](../../releases/latest/download/CampusGuard-win-x64.zip) · [查看所有版本](../../releases)

1. 在 Windows 10 或 11 x64 上解压到固定目录，运行 `CampusGuard.exe`。需要 .NET Framework 4.8 和 [WebView2 Evergreen Runtime](https://developer.microsoft.com/microsoft-edge/webview2/)。
2. 插好校园网网线，输入自己的账号和密码，按需勾选开机启动和自动重连，点击“保存并登录”。已经在线时不会验证密码。
3. 关闭窗口后程序留在系统托盘。右键可立即检测、查看日志、暂停、显示下一次登录页面或退出。

从旧版升级时先在托盘退出旧程序，再启动新版并保存一次以更新开机启动路径。原有密码留空可沿用。详见[使用说明](使用说明.txt)。

## 适配与隐私

- 仅适配 `http://172.19.0.5/` 的北区联通页面。网卡或网关变化后需要在可信校园网重新保存。
- 学校登录页使用 HTTP，页面有被篡改的风险。网关匹配不能验证服务器身份。请勿在不可信网络配置。
- 程序用当前 Windows 用户的 DPAPI 加密保存凭据。为兼容旧版，本地目录仍为 `%LOCALAPPDATA%\CampusLinkCUCC`。请勿分享此目录。
- 连通性检测会请求 Microsoft 和 Mozilla 的探测地址。程序通过 WebView2 操作学校页面，不支持验证码或二次认证。
- 发布的 EXE 未做代码签名。报告问题时请勿提交账号、密码、认证请求、完整页面截图或配置文件。

## 从源码构建

在装有 .NET Framework 4.8 的 Windows x64 系统中，使用 PowerShell 在仓库根目录执行：

```powershell
.\build.ps1
```

首次构建从 NuGet 下载指定版本的 WebView2 SDK 并校验 SHA-256。产物为 `CampusGuard.exe`。微软组件的许可和声明见 [WebView2-LICENSE.txt](WebView2-LICENSE.txt) 和 [WebView2-NOTICE.txt](WebView2-NOTICE.txt)，仅适用于对应第三方组件。
