<div align="center">

<h1>📘 MIRROR HUB 核心技术手册</h1>
<p><strong>状态机契约 • 动态时间熔断模型 • 流式二进制分卷 • 404 全网救援协议</strong></p>

<p>
  <b>简体中文</b> &nbsp;•&nbsp;
  <a href="./Home-zh-TW">繁體中文</a> &nbsp;•&nbsp;
  <a href="./Home-en">English</a> &nbsp;•&nbsp;
  <a href="./Home-ja">日本語</a> &nbsp;•&nbsp;
  <a href="./Home-ko">한국어</a>
</p>

</div>

---

### 1. Release 生命周期状态机 (FSM)

系统通过根目录下的 `sync_state.json` 维护每个仓库的有限状态机（FSM），彻底杜绝重复搬运与死循环：

```mermaid
stateDiagram-v2
    [*] --> Pending: 扫描上游 API 获取全量 Tag
    Pending --> Synced: 校验通过 & 资产上传成功
    Pending --> Failed: 网络波动 / timeout(124) 熔断
    Failed --> Synced: 兜底任务 3 次重试成功
    Failed --> Rescued: 上游 HTTP 404 -> 全网高星库抢救成功
    Rescued --> Synced: 补录至已同步账本
    Failed --> ArchivedDead: 确认 HTTP 404 且全网无备份
    ArchivedDead --> [*]: 永久跳过，释放算力
    Synced --> [*]
```

---

### 2. 状态账本数据契约 (`sync_state.json` Schema)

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

### 3. 三层时间熔断数学模型 (Circuit Breaker Model)

为绝对规避 GitHub Actions 单 Job `21600s`（6 小时）强杀限制，流水线引入全局单调时钟 `T_start = WORKFLOW_START_EPOCH`：

1. **主流程软熔断 (`T_main = 18000s` / 5.0h)**：
   在**仓库外层循环**、**Release 内层循环**、**Docker Tag 内层循环**三个探针点实时评估 `T_now - T_start > 18000`。一旦触发，置位 `TIMEOUT_TRIGGERED=1`，原子提交当前项目进度后立即退出主流程。
2. **动态传输窗口 (`REM_SEC`)**：
   单次资产下载与上传不再使用死板的固定超时，而是实时计算剩余安全预算：`REM_SEC = T_limit - (T_now - T_start)`。若 `REM_SEC < 60`，直接拒绝启动新传输；若传输被 `timeout` 掐断（退出码 `124`），立即销毁临时目录 `release_assets` 并记入 `failed_releases`，**严禁上传残缺二进制文件**。
3. **兜底任务硬红线 (`T_rescue = 20400s` / 5.67h)**：
   压轴救援任务一旦触及 `20400s` 立即熔断所有重试循环，强行留出最后 `1200s`（20 分钟）用于执行 `git pull --rebase --autostash` 乐观锁变基与最终状态推送。
