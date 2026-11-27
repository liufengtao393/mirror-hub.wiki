# 🚑 故障排查与运维

本页覆盖状态账本字段、常见故障、历史“假成功”的无损体检恢复、限流应对与日常核对清单。

---

## 1. `sync_state.json` 字段详解

账本结构为 `项目名 → 状态对象`：

```json
{
  "n8n": {
    "gh_src": "n8n-io/n8n",
    "docker_src": "docker.n8n.io/n8nio/n8n",
    "baseline_time": "2025-01-01T00:00:00Z",
    "synced_releases": ["n8n@1.80.0"],
    "failed_releases": [{ "tag": "n8n@1.79.0", "pre": "false" }],
    "archived_dead": [],
    "synced_images": {
      "latest": { "digest": "sha256:...", "sync_time": "2025-01-02 06:10:00 UTC" }
    },
    "last_repo_push": "2025-01-02T05:50:00Z",
    "history_completed": false
  }
}
```

| 字段 | 类型 | 含义 |
| :--- | :--- | :--- |
| `gh_src` | string | GitHub 源仓库（`owner/repo` 或 `none`） |
| `docker_src` | string | 容器镜像源（或 `none`） |
| `baseline_time` | string | 首次建档时间，追新/历史分界 |
| `synced_releases` | string[] | 已通过完整性校验并归档的 Release Tag |
| `failed_releases` | `{tag, pre}[]` | 瞬时失败队列，兜底任务重试 |
| `archived_dead` | `{tag, archived_at, reason}[]` | 全网确认绝版的归档 |
| `synced_images` | `{tag: {digest, sync_time}}` | 镜像 Tag 的最新 digest |
| `last_repo_push` | string | 上次源码镜像成功时的 `pushed_at` |
| `repo_dead` | bool | 源仓库确认 404 的标记（每轮仍复核） |
| `history_completed` | bool | 历史版本是否全部归档（人读标记，不参与逻辑） |
| `last_sync_time` | string | 最近一次成功同步时间 |

> 关键认知：**决定“是否跳过”的只有 `synced_releases` 与 `archived_dead`**；`history_completed` 仅用于展示，不会阻止后续同步。

---

## 2. 常见故障速查

### 2.1 docker login 401

- 原因：`MIRROR_TOKEN` 所属账号与登录用户名不一致。
- 处理：脚本已用 `gh api user -q .login` 动态取登录名，失败回退 `github.repository_owner`。若仍 401，确认 Token 是否过期或缺 `write:packages`。

### 2.2 403 / 429 限流

- 现象：日志出现 `HTTP 403/429`，部分版本留在 `failed_releases`。
- 处理：无需人工干预，下轮自动重试；可降低 `batch_size`，或错峰手动触发。

### 2.3 Release 报 `already exists` 反复失败

- 原因：旧版残留的半成品 Release（空壳/少附件）。
- 处理：新版 `release_is_complete` 会自动识别并删除重建；若仍卡住，见第 3 节体检。

### 2.4 源码一直不同步

- 检查：`gh_src` 是否为合法 `owner/repo`；Token 是否有读权限；
- 大仓库 clone 超时会自动下轮重试，**失败不会被误记为成功**（双成功门控）。

### 2.5 镜像不更新

- 检查 `docker_src` 路径；手动检查 digest 是否变化；
- 若 Registry 非 Docker Hub/GHCR 且不支持匿名 `/token`，Tag 列表会回退为 `latest`/`stable`。

### 2.6 某个版本被归档到 `archived_dead` 但其实存在

- 可能是旧版误判。新版已加“目标已存在则保护”规则。
- 需要恢复时，把该 Tag 从 `archived_dead` 移除并加入 `failed_releases`，下轮会重新校验：

```bash
jq 'with_entries(.value |= if (.archived_dead // []) | length > 0
  then .failed_releases = (((.failed_releases // []) + (.archived_dead | map({"tag": .tag}))) | unique_by(.tag))
       | .archived_dead = []
  else . end)' sync_state.json > tmp.json && mv tmp.json sync_state.json
```

---

## 3. 历史“假成功”无损体检

### 3.1 背景

旧版在 `gh release create` 上传附件中途超时时，目标仓库会留下半成品 Release；旧逻辑“已存在即跳过”，会把残缺版本误记入 `synced_releases`。这类版本此后**永远不会被再次检查**。

新版 `release_is_complete` 能精确识别半成品，但前提是这些 Tag 重新进入待检队列。因此需要一次性把 `synced_releases` 临时移到 `failed_releases` 触发复检。

### 3.2 全量体检

```bash
cp sync_state.json "sync_state.json.bak.$(date +%Y%m%d%H%M%S)"
jq '
  with_entries(.value |= (
    .failed_releases = (
      ((.failed_releases // []) + ((.synced_releases // []) | map({"tag": .})))
      | unique_by(.tag)
    )
    | .synced_releases = []
    | .history_completed = false
  ))
' sync_state.json > tmp.json && mv tmp.json sync_state.json
```

### 3.3 定向体检（推荐先做）

只检查大文件、易超时项目，节省 API 配额：

```bash
cp sync_state.json "sync_state.json.bak.$(date +%Y%m%d%H%M%S)"
jq --argjson list '["minio-last-full-ui","siyuan","cherry-studio","facefusion"]' '
  with_entries(
    .key as $k
    | if ($list | index($k)) then
        .value |= (
          .failed_releases = (
            ((.failed_releases // []) + ((.synced_releases // []) | map({"tag": .})))
            | unique_by(.tag)
          )
          | .synced_releases = []
          | .history_completed = false
        )
      else . end
  )
' sync_state.json > tmp.json && mv tmp.json sync_state.json
```

### 3.4 复检行为

| 版本状态 | 行为 |
| :--- | :--- |
| 完整 | `release_is_complete` 快速返回 0，回填 `synced_releases`，不下载、不上传 |
| 半成品 | 删除残缺 Release，重新下载并创建 |
| 源端不可读 | 保守跳过，保留队列，下一轮继续 |

### 3.5 注意

- 每条完整版本约消耗 **2 次 API 调用**；大规摸体检建议分批（主流程按 `BATCH_SIZE`，兜底任务不限量但受时间红线约束）。
- 迁移时**不要**硬编码 `pre`：脚本会在 `pre` 无效时自动反查源端 `isPrerelease`。
- 体检期间若源端恰好 404，已存在的目标 Release 会被保护，不会误归档。

---

## 4. API 配额与时间预算

| 限制 | 值 | 说明 |
| :--- | :--- | :--- |
| REST API | ~5000 次/小时（认证） | 分页拉 Release、资产校验、镜像 digest 均消耗 |
| Job 时长 | 355 分钟 | 高于内部红线 |
| 主流程熔断 | 18000s | 5h |
| 全局红线 | 20400s | 5h40m |

**降低配额压力的手段：**

1. 缩小 `batch_size`；
2. 只对必要项目做体检；
3. 大型历史归档分散到多次手动触发；
4. 不要频繁重置 `synced_releases`（会重复消耗校验调用）。

---

## 5. 日常核对清单

- [ ] `Actions` 最近运行是否成功（绿勾）；
- [ ] `sync_state.json` 是否被正常提交（有 `chore(sync)` 记录）；
- [ ] `failed_releases` 是否长期堆积（持续失败需人工介入）；
- [ ] `archived_dead` 是否有异常增长（疑似误判时按 2.6 恢复）；
- [ ] `.github/.last_run` 是否更新（防止 60 天停用）；
- [ ] 镜像仓库 Tag 与上游是否同步。

---

## 6. 如何验证某个 Release 是否完整

```bash
# 源端资产名与大小
gh release view "<TAG>" --repo "<SRC_REPO>" --json assets -q '.assets[] | "\(.name)\t\(.size)"'

# 目标端资产名
gh release view "<TAG>" --repo "<OWNER>/<TARGET>" --json assets -q '.assets[].name'
```

对每个 > 1900MiB 的源资产，确认目标端存在 `name.part_000 … name.part_{N-1}`（N = ceil(size / 1900MiB)），或存在原始同名文件。

---

## 7. 紧急处置

| 场景 | 操作 |
| :--- | :--- |
| 账本疑似损坏 | 保留 `sync_state.json.bak`，脚本会自动重置空账本；或用备份恢复 |
| 需要停止全部同步 | `Actions` → 对应工作流 → `Disable workflow` |
| 需要重跑某项目 | 手动 `workflow_dispatch` 并确保该项目在 `repos.txt` 中 |
| 误删了目标 Release | 从 `synced_releases` 移除对应 Tag，下轮自动重建 |

---

返回：[首页](Home) · [配置指南](Configuration-Guide) · [架构与算法](Architecture-and-Algorithms)
