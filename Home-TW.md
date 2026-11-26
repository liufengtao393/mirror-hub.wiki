<p align="center">
  <a href="./Home">🇨🇳 简体中文</a> | <b>🇹🇼 繁體中文</b> | <a href="./Home-EN">🇺🇸 English</a> | <a href="./Home-JA">🇯🇵 日本語</a> | <a href="./Home-KO">🇰🇷 한국어</a>
</p>

# 📖 OmniMirror Sync Engine 官方技術百科

歡迎來到 **OmniMirror Sync Engine** 知識庫！本 Wiki 詳細記錄了自動化映像容災系統的底層工作流、金鑰安全設定、狀態機資料結構以及異常自癒機制。

---

## 🏗️ 系統執行全生命週期架構

每次 GitHub Actions 排程引擎啟動後，嚴格按照以下 **4 個階段** 閉環執行：

```text
[1. 初始化階段] ──> 讀取 repos.txt 清單 & 載入 sync_state.json 帳本
       │
[2. 雙軌主迴圈] ──> 原始碼/Wiki 按 pushed_at 差分複製
       │            ├── 基準時間【之後】新增 Release ──> 零配額無條件秒級追新
       │            ├── 基準時間【之前】歷史 Release ──> 按 BATCH_SIZE 漸進補齊
       │            └── Docker 映像檔 ──> 比對 SHA256 Digest 指紋，僅變更時推送
       │
[3. 熔斷與落盤] ──> 單專案原子提交存檔 / 滿 5h20m 優雅煞車防逾時
       │
[4. 壓軸兜底區] ──> 失敗佇列重試 3 次 ──> 確認 HTTP 404 觸發全網映像打撈救援
```

---

## 🚀 快速導覽

* 👉 **第一步**：前往 [Token 权限与密钥配置](./Token-Setup) 確認 `MIRROR_TOKEN` 權限是否完整（決定能否自動建庫、推送 Wiki 和推送 GHCR 映像檔）。
* 👉 **第二步**：前往 [状态账本与 404 救援机制](./Ledger-and-Rescue) 了解如何審計 `sync_state.json` 帳本進度。
* 👉 **第三步**：遇到問題請查閱 [常见报错与排查指南](./Troubleshooting)。
