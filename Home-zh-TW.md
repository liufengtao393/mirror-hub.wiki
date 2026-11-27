<div align="center">

<h1>📘 MIRROR HUB 核心技術手冊</h1>
<p><strong>狀態機契約 • 動態時間熔斷模型 • 串流二進位分卷 • 404 全網救援協議</strong></p>

<p>
  <a href="./Home">简体中文</a> &nbsp;•&nbsp;
  <b>繁體中文</b> &nbsp;•&nbsp;
  <a href="./Home-en">English</a> &nbsp;•&nbsp;
  <a href="./Home-ja">日本語</a> &nbsp;•&nbsp;
  <a href="./Home-ko">한국어</a>
</p>

</div>

---

### 1. Release 生命週期狀態機 (FSM)

系統透過根目錄下的 `sync_state.json` 維護每個倉庫的有限狀態機，徹底杜絕重複搬運與無窮迴圈：

```mermaid
stateDiagram-v2
    [*] --> Pending: 掃描上游 API 取得全量 Tag
    Pending --> Synced: 校驗通過 & 資產上傳成功
    Pending --> Failed: 網路波動 / timeout(124) 熔斷
    Failed --> Synced: 兜底任務 3 次重試成功
    Failed --> Rescued: 上游 HTTP 404 -> 全網高星庫搶救成功
    Rescued --> Synced: 補錄至已同步帳本
    Failed --> ArchivedDead: 確認 HTTP 404 且全網無備份
    ArchivedDead --> [*]: 永久跳過，釋放算力
    Synced --> [*]
```

---

### 2. 狀態帳本資料契約 (`sync_state.json` Schema)

```json
{
  "dify": {
    "gh_src": "dify-ai/dify",
    "docker_src": "langgenius/dify-api",
    "last_repo_push": "2026-11-26T04:00:00Z",
    "baseline_time": "2026-11-01T00:00:00Z",
    "history_completed": false,
    "synced_releases": ["v0.10.0", "v0.9.9"],
    "failed_releases": [
      { "tag": "v0.8.5", "pre": "false" }
    ],
    "archived_dead": [
      { "tag": "v0.1.0-alpha", "archived_at": "2026-11-26 04:12:00 UTC", "reason": "Confirmed HTTP 404 & no public mirror" }
    ],
    "synced_images": {
      "latest": { "digest": "sha256:9f86d08...", "sync_time": "2026-11-26 04:15:00 UTC" }
    }
  }
}
```

---

### 3. 三層時間熔斷數學模型

為絕對規避 GitHub Actions 單次 Job `21600s`（6 小時）強殺限制，流水線引入全域單調時鐘 `T_start = WORKFLOW_START_EPOCH`：

1. **主流程軟熔斷 (`T_main = 18000s` / 5.0h)**：在**倉庫外層迴圈**、**Release 內層迴圈**、**Docker Tag 內層迴圈**三個探針點即時評估 `T_now - T_start > 18000`，觸發後原子提交當前進度並退出。
2. **動態傳輸視窗 (`REM_SEC`)**：即時計算剩餘安全預算 `REM_SEC = T_limit - (T_now - T_start)`。若傳輸被 `timeout` 掐斷（退出碼 `124`），立即銷毀暫存目錄並記入失敗佇列，**嚴禁上傳殘缺檔案**。
3. **兜底任務硬紅線 (`T_rescue = 20400s` / 5.67h)**：觸及紅線立即終止重試，保留最後 `1200s`（20 分鐘）執行 `git pull --rebase --autostash` 與最終狀態推送。
