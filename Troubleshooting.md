# 🚑 故障解答 · Troubleshooting

> 语言 / Language：**简体中文** · [繁體中文](Troubleshooting-TW) · [English](Troubleshooting-EN) · [日本語](Troubleshooting-JA) · [한국어](Troubleshooting-KO)

本页是 **故障解答总览**。先按「现象」快速定位，再进入详细排查手册。

---

## 1. 快速诊断

| 现象 | 最可能原因 | 处理 |
| :--- | :--- | :--- |
| `docker login` 401 | Token 与登录用户名不匹配 | 确认 Token 归属；脚本已用 `gh api user -q .login` 动态取登录名 |
| 日志出现 `403 / 429` | GitHub API 限流 | 无需人工干预，下轮自动重试；可降低 `batch_size` |
| Release 报 `already exists` 反复失败 | 旧版残留半成品 Release | 新版完整性校验会删除重建；必要时做一次历史体检 |
| 源码一直不同步 | 源仓库不合法或 Token 无读权限 | 检查 `repos.txt` 第一列与 Token 权限 |
| 镜像不更新 | Registry 路径错误或 Tag 未变化 | 检查第二列；非标准 Registry 会回退 `latest`/`stable` |
| 版本被归档 `archived_dead` | 源端确认 404 且全网无备份 | 若确认误判，按下方「恢复」处理 |

---

## 2. 状态账本字段

| 字段 | 含义 |
| :--- | :--- |
| `baseline_time` | 首次建档时间，追新/历史分界 |
| `synced_releases` | 已通过完整性校验并归档的 Release Tag |
| `failed_releases` | 瞬时失败队列，兜底任务重试 |
| `archived_dead` | 全网确认绝版的归档记录 |
| `synced_images` | 镜像 Tag → `{digest, sync_time}` |
| `last_repo_push` | 上次源码镜像成功时的 `pushed_at` |
| `repo_dead` | 源码 404 标记（每轮仍复核） |
| `history_completed` | 历史版本是否全部归档（人读标记） |

> 决定「是否跳过」的只有 `synced_releases` 与 `archived_dead`；`history_completed` 不参与逻辑。

---

## 3. 历史「假成功」无损体检

若怀疑旧版把半成品误记入 `synced_releases`，可临时回填到 `failed_releases` 触发复检：

```bash
cp sync_state.json "sync_state.json.bak.$(date +%Y%m%d%H%M%S)"
jq 'with_entries(.value |= (
  .failed_releases = ((.failed_releases // []) + ((.synced_releases // []) | map({"tag": .}))) | unique_by(.tag)
  | .synced_releases = []
  | .history_completed = false
))' sync_state.json > tmp.json && mv tmp.json sync_state.json
```

- 完整的版本：秒过复检，回填 `synced_releases`；
- 残缺版本：自动删除并重建；
- 源端不可读：保守跳过，不删除、不归档。

---

## 4. 从 `archived_dead` 恢复

```bash
jq 'with_entries(.value |= if (.archived_dead // []) | length > 0
  then .failed_releases = (((.failed_releases // []) + (.archived_dead | map({"tag": .tag}))) | unique_by(.tag))
       | .archived_dead = []
  else . end)' sync_state.json > tmp.json && mv tmp.json sync_state.json
```

---

## 5. 配额与时间

| 限制 | 值 |
| :--- | :--- |
| REST API | ~5000 次/小时（认证） |
| 主流程熔断 | 18000s（5h） |
| 全局安全红线 | 20400s（5h40m） |
| Job 上限 | 355 分钟 |

降低配额压力：缩小 `batch_size`、只对必要项目体检、把大历史归档分散到多次手动触发。

---

## 6. 深度排查

- [故障排查与运维（完整版）](Troubleshooting-and-Maintenance)
- [状态账本字段详解](Troubleshooting-and-Maintenance#1-sync_statejson-字段详解)
- [常见故障速查](Troubleshooting-and-Maintenance#2-常见故障速查)
- [无损体检恢复手册](Troubleshooting-and-Maintenance#3-历史假成功无损体检)
- [API 配额与时间预算](Troubleshooting-and-Maintenance#4-api-配额与时间预算)

---

## 7. 导航

- [🏠 Wiki 首页](Home)
- [📘 帮助手册](Help)
- [⚙️ 配置指南](Configuration-Guide)
- [🏗️ 架构与算法](Architecture-and-Algorithms)
- [返回仓库首页](../)
