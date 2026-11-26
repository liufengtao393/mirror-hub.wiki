# 📒 状态账本 (`sync_state.json`) 与 404 救援机制

### 1. 账本字段全解析

```json
{
  "n8n": {
    "gh_src": "n8n-io/n8n",
    "docker_src": "docker.n8n.io/n8nio/n8n",
    "baseline_time": "2026-11-25T18:00:00Z",
    "history_completed": false,
    "synced_releases": ["n8n@1.70.0", "n8n@1.69.2"],
    "synced_images": {
      "latest": {
        "digest": "sha256:9f86d081884c7d659a2feaa0c55ad015...",
        "sync_time": "2026-11-25 18:05:12 UTC"
      }
    },
    "failed_releases": [],
    "archived_dead": []
  }
}
```

### 2. 三级防丢失容灾机制

1. **常规失败队列 (`failed_releases`)**：网络波动导致下载或推送中断时，版本进入此队列，在任务末尾的压轴阶段自动重试 3 次；若仍未成功，保留至下一轮继续尝试。
2. **全网公开备份打捞**：当上游明确返回 `HTTP 404`（原作者删库或撤回版本）时，引擎自动检索 GitHub 全站高星 Fork 或镜像仓库，若存在同名 Release 则自动抢救拉取。
3. **绝版历史归档 (`archived_dead`)**：确认全网无任何可用备份后，自动移出重试队列并归档记录，防止死循环消耗 CI 资源。
