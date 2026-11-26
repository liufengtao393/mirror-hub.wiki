<div align="center">

<h1>📘 MIRROR HUB TECHNICAL MANUAL</h1>
<p><strong>State Machine Contract • Dynamic Circuit Breaker • Binary Chunking • 404 Rescue Protocol</strong></p>

<p>
  <a href="./Home">简体中文</a> &nbsp;•&nbsp;
  <a href="./Home-zh-TW">繁體中文</a> &nbsp;•&nbsp;
  <b>English</b> &nbsp;•&nbsp;
  <a href="./Home-ja">日本語</a> &nbsp;•&nbsp;
  <a href="./Home-ko">한국어</a>
</p>

</div>

---

### 1. Release Lifecycle State Machine (FSM)

The engine maintains a deterministic Finite State Machine via `sync_state.json` in the repository root to guarantee idempotency:

```mermaid
stateDiagram-v2
    [*] --> Pending: Paginate Upstream Release API
    Pending --> Synced: Verified & Uploaded
    Pending --> Failed: Network Error / timeout(124)
    Failed --> Synced: Rescue Job 3x Retry Succeeded
    Failed --> Rescued: Upstream HTTP 404 -> Public Mirror Found
    Rescued --> Synced: Recorded in Ledger
    Failed --> ArchivedDead: Confirmed HTTP 404 & No Public Mirror
    ArchivedDead --> [*]: Permanently Skipped
    Synced --> [*]
```

---

### 2. Ledger Data Contract (`sync_state.json` Schema)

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

### 3. Three-Tier Circuit Breaker Model

To strictly prevent GitHub Actions from killing jobs at the `21600s` (6-hour) hard limit, a global monotonic clock `T_start = WORKFLOW_START_EPOCH` governs all steps:

1. **Main Loop Soft Cutoff (`T_main = 18000s` / 5.0h)**:
   Evaluated continuously inside **outer repo loops**, **inner release loops**, and **Docker tag loops**. Upon breach, `TIMEOUT_TRIGGERED=1` commits current progress atomically before exiting.
2. **Dynamic Transfer Window (`REM_SEC`)**:
   Instead of static timeouts, asset transfers compute remaining safe budget dynamically: `REM_SEC = T_limit - (T_now - T_start)`. If `timeout` terminates a download with exit code `124`, `release_assets` is purged immediately to prevent corrupted partial uploads.
3. **Rescue Hard Cutoff (`T_rescue = 20400s` / 5.67h)**:
   Halts all retry loops at `20400s`, reserving a guaranteed `1200s` (20-minute) window for `git pull --rebase --autostash` conflict resolution and final ledger push.
