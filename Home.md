# 歡迎來到 RigLens Wiki

> **實驗版提醒 / Experimental Preview Notice**
>
> RigLens 目前處於 **實驗性預覽版（Experimental Preview）** 階段。我們剛完成大量核心修復、原生檔案總管匯入、雙模式工作區與專案保護機制，但實戰環境中仍可能有未預期的邊界狀況。
>
> **遇到任何問題、Bug、破圖或操作手感建議，請不要吝嗇你的反饋！**
> 歡迎直接到 [GitHub Issues](https://github.com/ken-aa-cpu/RigLens/issues) 回報，幫助我們把 RigLens 打磨得更好。

---

## RigLens 是什麼？ / What is RigLens?

**RigLens** 是一套以 **Rust** 撰寫、獨立運作的 2D VTuber 角色綁定與模型檢查工具組（採用 BSD-2-Clause 開源授權）。
它包含桌面端雙模式編輯器、無頭審計 / PSD 自動綁定管線、以及可接軌 AI 代理的 MCP Server 與 GPU 協作加速器。

> 獨立專案聲明：RigLens 與 Inochi2D、nijigenerate、nijilive、nijiexpose 或 Live2D 官方無隸屬關係，文中所有第三方形狀/檔案名稱僅用於說明格式相容性。

---

## 套件成員 / RigLens Suite

| 工具 | 執行檔 | 主要用途 |
| :--- | :--- | :--- |
| **RigLens Editor** | `riglens-editor.exe` | 原生桌面編輯器：歡迎介面、PSD 保護專案區、`Quick` / `Pro` 雙模式舞台、即時物理、X 光診斷、時間軸與多語系介面 |
| **RigLens MCP** | `riglens-mcp.exe` | 無頭 CLI 與 JSON-RPC 2.0 MCP Server：純 Rust PSD 讀寫、約束 Delaunay 網格、自動綁定、10 點品質審計與自動修復 |
| **RigLens Booster** | `riglens-booster.exe` | 雙通道 GPU 協作處理器：120Hz 物理補強、VTube Studio Port 8001、DX11 Spout2、XPBD 軟體物理、JFA 2.5D 輪廓光與 2D 超解析度 |

---

## Wiki 目錄 / Documentation Index

1. [[快速上手（下載與介面導覽）|Quick-Start]]
2. [[保護型專案與備份區 (Vault) 機制|Protected-Project-Vault]]
3. [[PSD 匯入規範與自動綁定 / 品質審計|PSD-Import-and-Auto-Rig]]
4. [[Quick 快速模式與 Pro 專業模式操作指南|Quick-and-Pro-Modes]]
5. [[MCP Server、CLI 與 Booster 進階用法|MCP-and-CLI-Guide]]
6. [[常見問題與問題反饋指南|FAQ-and-Feedback]]

---

## 相關連結 / Links

- **下載實驗版 / Releases**：[GitHub Releases](https://github.com/ken-aa-cpu/RigLens/releases)
- **問題回報 / Feedback & Bugs**：[GitHub Issues](https://github.com/ken-aa-cpu/RigLens/issues)
- **原始碼 / Repository**：[ken-aa-cpu/RigLens](https://github.com/ken-aa-cpu/RigLens)
- **開發贊助 / Support**：[Ko-fi](https://ko-fi.com/kenaa45519)
