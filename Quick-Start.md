# 快速上手 / Quick Start

## 1. 取得預編譯版本（Windows x64）

1. 前往 [GitHub Releases](https://github.com/ken-aa-cpu/RigLens/releases) 下載最新的 `RigLens-windows-x64.zip`。
2. 解壓縮至任意資料夾。請確認解壓後的目錄內同時保有 `locales/` 資料夾（包含 `en.json`、`zh-TW.json`、`ja.json`），再執行 `riglens-editor.exe`。
3. 如欲自行從原始碼建置（需先安裝 Rust 工具鏈）：
   ```powershell
   cargo build --release -p riglens-editor -p riglens-mcp -p riglens-booster
   ```

---

## 2. 歡迎介面與語系設定（Welcome Screen & i18n）

不帶參數直接開啟 `riglens-editor.exe` 時，會優先顯示 **歡迎介面**：

- **右上角語言選單**：可切換 `繁體中文`、`English`、`日本語`。切換後會自動寫入設定檔 `settings.json`，下次啟動自動套用。
  - 若執行檔旁邊（或原始碼工作區的 `riglens-editor/locales/`）放有自訂 `<lang>.json` 語系檔，RigLens 會在啟動時自動載入或覆寫對應翻譯文字。
- **四個主要入口**：
  1. **匯入 PSD（建立保護專案）**：呼叫系統原生檔案總管挑選 `.psd`（先驗證可解析後建立專案，並將原始 `.psd` 完整備份至 `vault/`）。
  2. **開啟檔案（無專案模式）**：呼叫原生檔案總管直接開啟 `.inp` / `.inx` / `.psd` / `.rigjson` 測試或檢視，不建立專案資料夾。
  3. **新建範例模型**：直接載入內建可互動的 Sample VTuber 測試模型。
  4. **備份區 (Vault)**：一鍵開啟所有保護專案的根目錄，方便隨時取回任何專案的原始備份 PSD。
- **現有保護專案列表**：下方會列出本機已建立的保護專案與是否含有 `[vault PSD]` 備份標記，可一鍵**開啟**或直接**打開該專案資料夾**。

---

## 3. 範例模型授權與測試

如果你想測試真實的公開模型，可由 [Inochi2D/example-models](https://github.com/Inochi2D/example-models) 下載 `Midori.inx` 或 `Aka.inx`（CC BY 4.0 授權），透過 **開啟檔案（無專案模式）** 開啟，或放入 `assets/example-models/` 後從選單的 `Example Models` 載入。

---

## 4. 基礎舞台視角與預覽操作

- **縮放畫布**：滑鼠滾輪
- **平移視角**：中鍵拖曳，或按 `H` 切換抓手工具（Hand Pan）後左鍵拖曳
- **置中重設視角**：按 `Z`
- **測試 2.5D 動態**：點擊工具列 **Pose 2.5D (`P`)** 直接在舞台上拖曳；或使用右側參數面板的 2D XY 搖桿（**+Y 向上代表抬頭 / 視線向上**，雙擊 XY 面板可重設回預設值）。
- **開啟物理 / 待機動畫**：在上方捷徑列勾選 **即時物理（Live Phys）** 或點擊 **播放待機（Play Idle） / 空白鍵 `Space`**。
