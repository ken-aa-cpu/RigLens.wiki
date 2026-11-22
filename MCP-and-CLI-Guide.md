# MCP Server、CLI 與 Booster 進階用法

RigLens 不只是一個視窗編輯器——所有底層讀寫、網格生成、品質檢查與渲染都可以在 **無視窗環境（Headless）** 下由腳本或 AI 代理透過命令列與 MCP 協定執行。

---

## 1. `riglens-mcp.exe` 命令列範例

```powershell
# 查看模型節點、貼圖與參數結構 JSON
riglens-mcp info character.inp

# 建立內建範例 VTuber 模型並存成 .inp
riglens-mcp new --out sample_vtuber.inp --sample

# 匯入分層 PSD 並啟用輪廓追蹤 + Delaunay + 自動綁定
riglens-mcp import-psd character.psd --out character.inp --delaunay

# 對現有 .inp 執行語意自動綁定
riglens-mcp auto-rig character.inp --out character_rigged.inp

# 執行 10 點審計與自動修復
riglens-mcp audit character_rigged.inp
riglens-mcp auto-fix character_rigged.inp --out character_fixed.inp

# 輸出 3x3 參數掃描縮圖表（可用來肉眼檢視 Yaw-Pitch 是否拉破圖）
riglens-mcp render-grid character_fixed.inp --param "Head:: Yaw-Pitch" --out head_grid.png --wireframe

# 輸出 X 光診斷圖與動畫 GIF / 序列圖
riglens-mcp diagnostic character_fixed.inp --out xray.png
riglens-mcp gif character_fixed.inp --out idle.gif --frames 24 --fps 15

# 格式轉換（格式中立 IR .rigjson / .psd / .inp）
riglens-mcp formats
riglens-mcp export character_fixed.inp --out character.rigjson --pretty
riglens-mcp export-psd character_fixed.inp --out exported_layers.psd
```

---

## 2. AI 代理連線（MCP Server / JSON-RPC 2.0）

支援 Claude / Antigravity / Cursor / 其他相容 MCP 的用戶端透過 stdio 呼叫（`mcp --watch` 可即時將編輯寫回磁碟）：

```json
{
  "mcpServers": {
    "riglens": {
      "command": "path/to/riglens-mcp.exe",
      "args": ["mcp", "--sample", "--watch", "live.inp"]
    }
  }
}
```

同時開啟桌面編輯器監聽同一份 `live.inp`（雙向熱重載）：
```powershell
riglens-editor.exe live.inp --watch live.inp
```

查看全部支援的工具指令名稱：
```powershell
riglens-mcp commands
```

亦可使用內建伴隨客戶端連接其他支援 MCP 的外部工具（例如相容編輯器）：
```powershell
riglens-mcp mcp-connect path\to\external-mcp-server.exe --call puppet_info
```

---

## 3. `riglens-booster.exe` GPU 協作處理器

`riglens-booster` 提供獨立的 120Hz 物理補強、VTube Studio Port 8001 WebSocket 參數注入、DX11 Spout2 視訊串接與 `wgpu` 2D 畫面特效管線：

```powershell
# 列出系統目前可用的 Spout2 Sender
riglens-booster list-spout

# 執行離線 GPU 特效壓測（測試 2x 超解析 + Frame Generation）
riglens-booster gpu-bench --width 1280 --height 720 --frames 20 --upscale 2.0 --frame-gen 2

# 實戰橋接 Spout 畫面
riglens-booster run --spout-in VTubeStudioSpout --spout-out RigLensBooster --upscale 1.5 --frame-gen 2
```

在 `riglens-editor` 的右側 **Booster** 分頁與工具列 **Booster FX** 按鈕中，也能直接測試和調整軟體物理、2.5D SDF 輪廓光與動態粒子等特效強度。
