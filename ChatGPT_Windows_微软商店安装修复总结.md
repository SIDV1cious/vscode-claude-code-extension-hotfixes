# ChatGPT Windows 微软商店安装与修复总结

## 一、问题现象

### Microsoft Store / winget 安装失败

常见错误：

```
0x80070005
0x80073CF6
无法注册 OpenAI.Codex
```

表现：

- 安装进度卡在 90%
- 安装失败回滚
- AppX 注册失败

---

## 二、问题原因

Windows Store 应用依赖：

- AppX Deployment Service
- State Repository Service
- AppContainer
- WindowsApps 权限
- 用户 Package 数据目录

如果曾经迁移：

```
C:\Users\用户名\AppData\Local\Packages
```

例如迁移到：

```
E:\CodexCache\AppData\Local\Packages
```

并使用 Junction 重定向，可能导致：

- AppX 注册残留
- StateRepository 数据异常
- AppContainer 创建失败

---

# 三、修复流程

## 1. 检查服务

管理员 PowerShell：

```powershell
Get-Service AppXSvc,ClipSVC,StateRepository,InstallService
```

---

## 2. 检查残留

```powershell
Get-AppxPackage -AllUsers | findstr /i "OpenAI"
```

检查：

```powershell
reg query "HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\AppModel\StateRepository\Cache" /s /f "OpenAI.Codex"
```

修改前备份：

```powershell
reg export "HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\AppModel\StateRepository" C:\StateRepository_backup.reg
```

---

## 3. 检查 Junction 缓存迁移

查看：

```powershell
dir "C:\Users\用户名\AppData\Local\Packages" -Force
```

如果出现：

```
<JUNCTION> OpenAI.Codex_xxxxx
```

查看：

```powershell
fsutil reparsepoint query "路径"
```

删除 Junction：

```cmd
rmdir "路径"
```

重新创建普通目录：

```powershell
mkdir "路径"
```

---

## 4. 修复 Windows 组件

执行：

```powershell
DISM /Online /Cleanup-Image /RestoreHealth
```

完成后：

```powershell
sfc /scannow
```

说明：

- DISM 用于修复系统组件
- 可能需要网络
- 通常需要 10~30 分钟

---

## 5. 重新注册 AppX

执行：

```powershell
Get-AppXPackage -AllUsers | Foreach {
Add-AppxPackage -DisableDevelopmentMode -Register "$($_.InstallLocation)\AppXManifest.xml"
}
```

可能出现大量红字，这是 Windows AppX 修复的常见现象。

---

## 6. 重置 Microsoft Store

```powershell
wsreset.exe
```

---

## 7. 重新安装 ChatGPT/Codex

刷新源：

```powershell
winget source reset --force
```

安装：

```powershell
winget install --id 9PLM9XGG6VKS --source msstore
```

验证：

```powershell
Get-AppxPackage -AllUsers | findstr /i "OpenAI"
```

正常：

```
OpenAI.Codex
C:\Program Files\WindowsApps\OpenAI.Codex_xxx
```

---

# 四、ChatGPT 黑屏修复

## 1. 结束进程

```powershell
taskkill /f /im ChatGPT.exe
```

## 2. 清理缓存

打开：

```
Win + R
%localappdata%
```

找到：

```
OpenAI
ChatGPT
```

不要删除，先改名：

```
ChatGPT.old
```

---

## 3. 检查 WebView2

ChatGPT Windows 客户端依赖：

```
Microsoft Edge WebView2 Runtime
```

检查：

```powershell
winget list Microsoft.EdgeWebView2
```

---

## 4. 检查代理

如果使用：

- Clash
- Kumiryo TUN
- 系统代理

测试时关闭代理。

---

# 五、StateRepository .new 文件

可能出现：

```
StateRepository-Machine.srd.new
StateRepository-Deployment.srd.new
*.wal.new
*.shm.new
```

这些属于数据库备份文件。

建议：

不要急着删除。

目录：

```
C:\ProgramData\Microsoft\Windows\AppRepository
```

通常由 TrustedInstaller 管理，即使管理员也可能无法直接删除。

---

# 六、最终验证

检查：

```powershell
Get-AppxPackage -AllUsers OpenAI.Codex
```

检查启动：

```powershell
Get-StartApps | findstr /i "Codex ChatGPT"
```

检查安装目录：

```powershell
dir "C:\Program Files\WindowsApps" -Force | findstr /i "OpenAI"
```

---

# 七、经验总结

不要迁移：

```
AppData\Local\Packages
WindowsApps
ProgramData\Microsoft\Windows\AppRepository
```

这些目录包含：

- AppX 注册信息
- 权限
- 数据库
- AppContainer 信息

建议迁移：

```
项目目录
下载目录
Git仓库
模型缓存
```

微软商店应用的系统目录不要手动搬家，否则 Windows 很容易进入“我知道哪里坏了，但我不告诉你”的经典状态。
