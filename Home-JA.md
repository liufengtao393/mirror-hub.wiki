<div align="center">

<h1>📘 MIRROR HUB コア技術マニュアル</h1>
<p><strong>状態機械コントラクト • 動的タイムアウト遮断 • バイナリ分割 • 404 全網救済プロトコル</strong></p>

<p>
  <a href="./Home">简体中文</a> &nbsp;•&nbsp;
  <a href="./Home-zh-TW">繁體中文</a> &nbsp;•&nbsp;
  <a href="./Home-en">English</a> &nbsp;•&nbsp;
  <b>日本語</b> &nbsp;•&nbsp;
  <a href="./Home-ko">한국어</a>
</p>

</div>

---

### 1. Release ライフサイクル状態機械 (FSM)

ルートディレクトリの `sync_state.json` により各リポジトリの有限状態機械（FSM）を管理し、冪等性を保証します：

```mermaid
stateDiagram-v2
    [*] --> Pending: 上流 API から全タグをページネーション取得
    Pending --> Synced: 検証完了 & アセットアップロード成功
    Pending --> Failed: ネットワーク変動 / timeout(124) 遮断
    Failed --> Synced: 救済タスク 3回リトライ成功
    Failed --> Rescued: 上流 HTTP 404 -> 公開ミラーから救出成功
    Rescued --> Synced: 同期済み台帳へ記録
    Failed --> ArchivedDead: HTTP 404 確定 & 公開バックアップなし
    ArchivedDead --> [*]: 永久スキップし計算資源を解放
    Synced --> [*]
```

---

### 2. 状態台帳データコントラクト (`sync_state.json` Schema)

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

### 3. 3層タイムアウト遮断モデル (Circuit Breaker Model)

GitHub Actions の `21600s`（6時間）強制終了制限を回避するため、単調増加クロック `T_start = WORKFLOW_START_EPOCH` で全工程を制御します：

1. **メインループソフト遮断 (`T_main = 18000s` / 5.0h)**：
   **外層リポジトリループ**、**内層リリースループ**、**Dockerタグループ**の3箇所で `T_now - T_start > 18000` を常時監視し、到達時に進捗を即時コミットして終了します。
2. **動的転送ウィンドウ (`REM_SEC`)**：
   固定タイムアウトではなく残り安全時間 `REM_SEC = T_limit - (T_now - T_start)` を動的計算。`timeout`（終了コード `124`）で中断された場合は一時ディレクトリを即座に破棄し、**不完全なファイルのアップロードを厳禁**します。
3. **救済タスクハード制限 (`T_rescue = 20400s` / 5.67h)**：
   到達時に全リトライを停止し、`git pull --rebase --autostash` と最終コミット用に `1200s`（20分）を確実に確保します。
