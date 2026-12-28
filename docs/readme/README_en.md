<div align="center">

<a href="https://blog.dei3c.com/" target="_blank" rel="noopener noreferrer">
  <img src="https://github.com/user-attachments/assets/2830eb70-512c-4ddb-87ec-5213a6e465b1" alt="DEI 3C | DrvCeo Cleaner" width="300" />
</a>

<h1>DrvCeo Cleaner</h1>

<p>Clean up leftover ads, scheduled tasks, and registry entries from DrvCeo</p>

<p>
  <a href="../../README.md">繁體中文</a> ·
  <a href="README_zh-CN.md">简体中文</a> ·
  <strong>English</strong>
</p>

<p>
  <a href="https://github.com/robert820/drvceo-cleaner/releases/latest"><img src="https://img.shields.io/github/v/release/robert820/drvceo-cleaner?style=flat-square&label=Release" alt="Release" /></a>
  <img src="https://img.shields.io/badge/Platform-Windows-0078D4?style=flat-square" alt="Platform" />
  <a href="../../LICENSE"><img src="https://img.shields.io/badge/License-Freeware-4C1?style=flat-square" alt="License" /></a>
</p>

</div>

> [!NOTE]
> This software is proprietary freeware. See [LICENSE](../../LICENSE) for terms.

<p align="center"><img src="../../images/應用程式執行畫面.png" alt="DrvCeo Cleaner" width="640" /></p>

## Key Features

- **Terminates leftover processes and services**: Detects and ends background processes such as mcbuilder.exe, DrvCeo.exe, DrvCeox86.exe and DrvCeox64.exe, releasing file locks.
- **Shortcut and desktop cleanup**: Sweeps leftover shortcuts on the Public Desktop, personal desktop and Start Menu plus the DrvCeo2.0 folder, and strips promotional arguments from browser shortcuts through the native COM interface (IShellLinkW) while keeping icons and pin positions.
- **Browser policy unlock and profile repair**: Removes forced policies under Policies\Google\Chrome and Policies\Microsoft\Edge and safely repairs Preferences for Chrome, Edge, Brave and Vivaldi without deleting bookmarks or passwords.
- **Cache and temp cleanup**: Cleans SysCeo-related folders, extraction caches and %TEMP% to free system-drive space.

## Download & Verification

Visit [GitHub Releases](https://github.com/robert820/drvceo-cleaner/releases/latest) to download the latest version and view release notes.

| File | Size | VirusTotal |
| --- | --- | --- |
| `DrvCeoCleaner-v1.0.0.exe` | `7.15 MB` | [VirusTotal](https://www.virustotal.com/gui/file/4e23af9badc730908d6bd3c41f6a0aa83fef34c14adf4f99132d62dbb59f4b53) |

<details><summary><strong>SHA-256 Hash and Verification Command</strong></summary>

`4e23af9badc730908d6bd3c41f6a0aa83fef34c14adf4f99132d62dbb59f4b53`

```powershell
certutil -hashfile DrvCeoCleaner-v1.0.0.exe SHA256
```

</details>

## System Requirements

| OS | Support | Notes |
| --- | --- | --- |
| Windows 11 / 10 (64-bit) | Core verified (known close crash) | Administrator privileges required; current `v1.0.0` runs on Win10/8.1/8 (64/32-bit), but triggers `0xC0000005` on window close (tracked for fix) |
| Windows 10 (32-bit) / Windows 8.1 / 8 (64/32-bit) | Known close crash | Launches normally, triggers `0xC0000005` on close (tracked for fix) |
| Windows 7 SP1 (64-bit / 32-bit) | Unsupported (`v1.0.0` launch crash) | Fails at startup with `0xC06D007E` (`KERNELBASE.dll`) |

## Support & Official Page

- DEI 3C official blog (overview, guides and updates): [blog.dei3c.com](https://blog.dei3c.com/2026/11/drvceo-cleaner.html)
- Downloads and release notes: [GitHub Releases](https://github.com/robert820/drvceo-cleaner/releases/latest)
- Issues: [GitHub Issues](https://github.com/robert820/drvceo-cleaner/issues)

## License & Third-Party Notices

- License: [LICENSE](../../LICENSE)
- Third-Party Notices: [THIRD_PARTY_NOTICES.md](../../THIRD_PARTY_NOTICES.md)

<a href="https://slint.dev/"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/slint-ui/slint/master/logo/MadeWithSlint-logo-dark.svg"><img src="https://raw.githubusercontent.com/slint-ui/slint/master/logo/MadeWithSlint-logo-light.svg" alt="Made with Slint" width="140"></picture></a>
