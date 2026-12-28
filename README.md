<div align="center">

<a href="https://blog.dei3c.com/" target="_blank" rel="noopener noreferrer">
  <img src="https://github.com/user-attachments/assets/2830eb70-512c-4ddb-87ec-5213a6e465b1" alt="得翼科技 | 驅動總裁殘留清理工具 (DrvCeo Cleaner)" width="300" />
</a>

<h1>驅動總裁殘留清理工具 (DrvCeo Cleaner)</h1>

<p>專為清除驅動總裁（DrvCeo）安裝後殘留廣告、排程與登錄檔項目設計</p>

<p>
  <strong>繁體中文</strong> ·
  <a href="docs/readme/README_zh-CN.md">简体中文</a> ·
  <a href="docs/readme/README_en.md">English</a>
</p>

<p>
  <a href="https://github.com/robert820/drvceo-cleaner/releases/latest"><img src="https://img.shields.io/github/v/release/robert820/drvceo-cleaner?style=flat-square&label=Release" alt="Release" /></a>
  <img src="https://img.shields.io/badge/Platform-Windows-0078D4?style=flat-square" alt="Platform" />
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-Freeware-4C1?style=flat-square" alt="License" /></a>
</p>

</div>

> [!NOTE]
> 本軟體為閉源免費軟體（Freeware），授權條款請見 [LICENSE](LICENSE)。

<p align="center"><img src="images/應用程式執行畫面.png" alt="驅動總裁殘留清理工具 (DrvCeo Cleaner)" width="640" /></p>

## 主要功能

- **強制終止殘留行程與服務**：偵測並終止 mcbuilder.exe、DrvCeo.exe、DrvCeox86.exe、DrvCeox64.exe 等後台行程，解除檔案鎖定。
- **捷徑與桌面淨化**：巡檢 Public Desktop、個人桌面與開始功能表的殘留捷徑與 DrvCeo2.0 目錄；並以 Windows 原生 COM 介面（IShellLinkW）剝離瀏覽器捷徑後方的推廣參數，保留原圖示與釘選位置。
- **瀏覽器原則解鎖與設定校正**：清除登錄檔 Policies\Google\Chrome 與 Policies\Microsoft\Edge 的強制原則，並安全校正 Chrome、Edge、Brave、Vivaldi 的 Preferences，不誤刪書籤與密碼。
- **暫存與快取清理**：清理 SysCeo 相關目錄、解壓縮快取與 %TEMP%，釋放系統碟空間。

## 下載與驗證

前往 [GitHub Releases](https://github.com/robert820/drvceo-cleaner/releases/latest) 下載最新版本與查看更新紀錄。

| 檔案 | 大小 | VirusTotal |
| --- | --- | --- |
| `DrvCeoCleaner-v1.0.1.exe` | `7.15 MB`（`7,499,776 bytes`） | [68/70 通過（2 低噪音誤報）](https://www.virustotal.com/gui/file/a87f6617fcd05046dd40a42d8fb511c8005e0317199446ae719b88bcf599447e) |

<details><summary><strong>SHA-256 雜湊值與驗證指令</strong></summary>

`a87f6617fcd05046dd40a42d8fb511c8005e0317199446ae719b88bcf599447e`

```powershell
certutil -hashfile DrvCeoCleaner-v1.0.1.exe SHA256
```

</details>

> 本執行檔未購買商業 EV 程式碼簽章，2026-12-28 VirusTotal 掃描為 68/70 通過（僅 Gridinsoft、Trapmine 兩家低噪音啟發式誤報，一線防毒全數未檢出），建議下載後比對上方 SHA-256 雜湊值。

## 更新紀錄

- **v1.0.1（2026-12-28）**
  - 修正連結 `YY_Thunks_for_Win7.obj` 時於主執行緒退出清理 TLS 引發的關閉閃退（`0xC0000005`），改以 `run_gui_thread()` 隔離 Slint 事件迴圈。
  - 修正 Windows 7 SP1 缺少 `combase.dll` 導致啟動即以 `0xC06D007E` 閃退的問題（新增 `__pfnDliFailureHook2` 將延遲載入安全導向 `ole32.dll`）。
  - 於 6 台 VM（Win10／8.1／8／7 SP1 64 與 32 位元）完成 `WM_CLOSE` 2/2 實測，結束碼皆為 `0x00000000`、Event ID 1000 = `0`。

## 系統需求

| 作業系統 | 支援狀態 | 說明 |
| --- | --- | --- |
| Windows 11 / 10 (64-bit) | 核心功能已實測（`v1.0.1` 關閉穩定性 PASS） | 需系統管理員權限；`v1.0.1` 於 Win10 x64 實測啟動與關閉 `0x00000000`／Event ID 1000 = `0`（已修復 `0xC0000005`） |
| Windows 10 (32-bit) / Windows 8.1 / 8 (64/32-bit) | 啟動與關閉穩定性已實測（`v1.0.1`） | 2026-12-28 實測啟動與關閉 `0x00000000`／Event ID 1000 = `0`（32 位元與 Win8.1／8 實際清理流程尚未單獨實測） |
| Windows 7 SP1 (64-bit / 32-bit) | 啟動與關閉穩定性已實測（`v1.0.1`） | `v1.0.1` 已修正 `combase.dll` 啟動相容性；2026-12-28 於 `win7-64`、`win7-32` 實測啟動與關閉 `0x00000000`／Event ID 1000 = `0`（實際清理流程尚未單獨實測） |

## 常見問題

<details>
<summary>Windows SmartScreen 顯示「已保護您的電腦」怎麼辦？</summary>

因獨立開發者工具未購買商業 EV 程式碼簽章，首次執行可能觸發 SmartScreen 警告。請點擊「**其他資訊**」→「**仍要執行**」，並確認檔案 SHA-256 與上方驗證表一致。

</details>

## 支援與官方專頁

- DEI 3C 官方部落格（介紹、教學與更新）：[blog.dei3c.com](https://blog.dei3c.com/2026/11/drvceo-cleaner.html)
- 下載與更新紀錄：[GitHub Releases](https://github.com/robert820/drvceo-cleaner/releases/latest)
- 問題回報與建議：[GitHub Issues](https://github.com/robert820/drvceo-cleaner/issues)

## 授權與第三方聲明

- 授權條款：[LICENSE](LICENSE)
- 第三方元件授權聲明：[THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)

<a href="https://slint.dev/"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/slint-ui/slint/master/logo/MadeWithSlint-logo-dark.svg"><img src="https://raw.githubusercontent.com/slint-ui/slint/master/logo/MadeWithSlint-logo-light.svg" alt="Made with Slint" width="140"></picture></a>
