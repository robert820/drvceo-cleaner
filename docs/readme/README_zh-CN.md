<div align="center">

<a href="https://blog.dei3c.com/" target="_blank" rel="noopener noreferrer">
  <img src="https://github.com/user-attachments/assets/2830eb70-512c-4ddb-87ec-5213a6e465b1" alt="得翼科技 | 驱动总裁残留清理工具 (DrvCeo Cleaner)" width="300" />
</a>

<h1>驱动总裁残留清理工具 (DrvCeo Cleaner)</h1>

<p>专为清除驱动总裁（DrvCeo）安装后残留广告、排程与注册表项目设计</p>

<p>
  <a href="../../README.md">繁體中文</a> ·
  <strong>简体中文</strong> ·
  <a href="README_en.md">English</a>
</p>

<p>
  <a href="https://github.com/robert820/drvceo-cleaner/releases/latest"><img src="https://img.shields.io/github/v/release/robert820/drvceo-cleaner?style=flat-square&label=Release" alt="Release" /></a>
  <img src="https://img.shields.io/badge/Platform-Windows-0078D4?style=flat-square" alt="Platform" />
  <a href="../../LICENSE"><img src="https://img.shields.io/badge/License-Freeware-4C1?style=flat-square" alt="License" /></a>
</p>

</div>

> [!NOTE]
> 本软件为闭源免费软件（Freeware），授权条款请见 [LICENSE](../../LICENSE)。

<p align="center"><img src="../../images/應用程式執行畫面.png" alt="驱动总裁残留清理工具 (DrvCeo Cleaner)" width="640" /></p>

## 主要功能

- **强制终止残留行程与服务**：侦测并终止 mcbuilder.exe、DrvCeo.exe、DrvCeox86.exe、DrvCeox64.exe 等后台行程，解除文件锁定。
- **捷径与桌面净化**：巡检 Public Desktop、个人桌面与开始功能表的残留捷径与 DrvCeo2.0 目录；并以 Windows 原生 COM 接口（IShellLinkW）剥离浏览器捷径后方的推广参数，保留原图标与钉选位置。
- **浏览器原则解锁与设置校正**：清除注册表 Policies\Google\Chrome 与 Policies\Microsoft\Edge 的强制原则，并安全校正 Chrome、Edge、Brave、Vivaldi 的 Preferences，不误删书签与密码。
- **暂存与缓存清理**：清理 SysCeo 相关目录、解压缩缓存与 %TEMP%，释放系统碟空间。

## 下载与验证

前往 [GitHub Releases](https://github.com/robert820/drvceo-cleaner/releases/latest) 下载最新版本与查看更新记录。

| 文件 | 大小 | VirusTotal |
| --- | --- | --- |
| `DrvCeoCleaner-v1.0.1.exe` | `7.15 MB`（`7,499,776 bytes`） | [68/70 通过（2 低噪音误报）](https://www.virustotal.com/gui/file/a87f6617fcd05046dd40a42d8fb511c8005e0317199446ae719b88bcf599447e) |

<details><summary><strong>SHA-256 哈希值与验证指令</strong></summary>

`a87f6617fcd05046dd40a42d8fb511c8005e0317199446ae719b88bcf599447e`

```powershell
certutil -hashfile DrvCeoCleaner-v1.0.1.exe SHA256
```

</details>

> 本执行文件未购买商业 EV 代码签名，2026-12-28 VirusTotal 扫描为 68/70 通过（仅 Gridinsoft、Trapmine 两家低噪音启发式误报，一线杀毒全部未检出），建议下载后比对上方 SHA-256 哈希值。

## 更新记录

- **v1.0.1（2026-12-28）**
  - 修复链接 `YY_Thunks_for_Win7.obj` 时主线程退出清理 TLS 引发的关闭闪退（`0xC0000005`），改为使用 `run_gui_thread()` 隔离 Slint 事件循环。
  - 修复 Windows 7 SP1 缺少 `combase.dll` 导致启动即以 `0xC06D007E` 退出的问题（新增 `__pfnDliFailureHook2` 将延迟加载安全导向 `ole32.dll`）。
  - 在 6 台虚拟机（Win10／8.1／8／7 SP1 64 与 32 位）完成 `WM_CLOSE` 2/2 实测，退出码均为 `0x00000000`、Event ID 1000 = `0`。

## 系统需求

| 操作系统 | 支持状态 | 说明 |
| --- | --- | --- |
| Windows 11 / 10 (64-bit) | 核心功能已实测（`v1.0.1` 关闭稳定性 PASS） | 需管理员权限；`v1.0.1` 在 Win10 x64 实测启动与关闭 `0x00000000`／Event ID 1000 = `0`（已修复 `0xC0000005`） |
| Windows 10 (32-bit) / Windows 8.1 / 8 (64/32-bit) | 启动与关闭稳定性已实测（`v1.0.1`） | 2026-12-28 实测启动与关闭 `0x00000000`／Event ID 1000 = `0`（32 位与 Win8.1／8 实际清理流程尚未单独实测） |
| Windows 7 SP1 (64-bit / 32-bit) | 启动与关闭稳定性已实测（`v1.0.1`） | `v1.0.1` 已修复 `combase.dll` 启动兼容性；2026-12-28 在 `win7-64`、`win7-32` 实测启动与关闭 `0x00000000`／Event ID 1000 = `0`（实际清理流程尚未单独实测） |

## 支持与官方专页

- DEI 3C 官方博客（介绍、教程与更新）：[blog.dei3c.com](https://blog.dei3c.com/2026/11/drvceo-cleaner.html)
- 下载与更新记录：[GitHub Releases](https://github.com/robert820/drvceo-cleaner/releases/latest)
- 问题反馈与建议：[GitHub Issues](https://github.com/robert820/drvceo-cleaner/issues)

## 授权与第三方声明

- 授权条款：[LICENSE](../../LICENSE)
- 第三方组件授权声明：[THIRD_PARTY_NOTICES.md](../../THIRD_PARTY_NOTICES.md)

<a href="https://slint.dev/"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/slint-ui/slint/master/logo/MadeWithSlint-logo-dark.svg"><img src="https://raw.githubusercontent.com/slint-ui/slint/master/logo/MadeWithSlint-logo-light.svg" alt="Made with Slint" width="140"></picture></a>
