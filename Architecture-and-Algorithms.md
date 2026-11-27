# 🏗️ 架构与算法

本页深入解析双轨调度、1.9GB 分卷数学校验、Anti-404 救援，以及保证长周期稳定的工程机制。

---

## 1. 双轨制并发调度

### 1.1 基准线 `baseline_time`

项目首次被处理时，脚本锁定一个 UTC 时间戳写入账本：

```
baseline_time = 首次建档时刻（UTC ISO8601）
```

它把全部 Release 分成两类：

| 轨道 | 判定 | 行为 |
| :--- | :--- | :--- |
| **追新轨道** | `published_at > baseline_time` | 无数量上限，发现即刻搬运 |
| **历史轨道** | `published_at <= baseline_time` | 每项目每轮最多 `BATCH_SIZE` 个（默认 15） |

> 时间字段优先取 `published_at`，为空时回退 `created_at`；非 ISO 格式一律按历史处理，避免 `"null" > "2026-..."` 之类的字符串误判。

### 1.2 为什么这样设计

GitHub API 认证请求上限约 **5000 次/小时**。一个大仓库可能有上千个 Release，全量瞬时拉取既超配额又超时。双轨制把“必须及时”的新版本与“可以慢慢来”的历史版本解耦：

- 新版本：数量少、时效要求高 → 不限量；
- 历史版本：数量大、时效低 → 限流渐进 → 长周期 100% 归档。

### 1.3 首次建档的去重

首次锁定 `baseline_time` 时，会先读取目标仓库已有的 Release Tag 写入 `synced_releases`，避免把已存在的版本当成历史重新搬运。

---

## 2. 突破 2GB：分卷与数学校验

### 2.1 触发阈值

GitHub Release 单文件上限 2GiB。脚本以 **1900MiB（1900 × 1024 × 1024 字节）** 为阈值：

```bash
find release_assets -maxdepth 1 -type f -size +1900M -print0
```

超过则执行：

```bash
split -b 1900M -d -a 3 "<file>" "<file>.part_"
```

生成 `file.part_000`、`file.part_001`…，并在 Release 说明中写入还原命令：

- Linux/macOS：`cat file.part_* > file`
- Windows CMD：`copy /b file.part_* file`

### 2.2 `release_is_complete` 校验算法

目标 Release “存在”不等于“完整”。`gh release create` 会先创建空 Release 再逐个上传附件，中途超时就会留下半成品。校验逻辑：

1. 读取**源端**每个资产的名字与字节大小；
2. 读取**目标端**已有资产名集合；
3. 对源端每个资产：
   - 若目标端存在同名文件 → 通过；
   - 若大小 > 1900MiB，按公式计算分卷数：

     ```
     PARTS = ceil(size / (1900 × 1024 × 1024))
     ```

     要求目标端存在 `name.part_000 … name.part_{N-1}` 全部 N 个分卷 → 通过；
   - 否则判定**不完整**。

返回值三态：

| 返回值 | 含义 | 处理 |
| :--- | :--- | :--- |
| `0` | 完整 | 直接回填 `synced_releases`，不下载 |
| `1` | 不完整 | 删除半成品 Release 后重新下载重建 |
| `2` | 无法确认（如源端读取失败） | **保守跳过，不删除** |

> 为什么不用“资产数量对比”？因为自动分卷会把 1 个源文件变成 N 个目标文件，数量天然不等，按数量判断会无限删建。必须按“名字 + 分卷数”校验。

### 2.3 创建失败清理

若 `gh release create` 返回失败，脚本会：

```bash
gh release delete "$TAG" --repo "$DST_REPO" --yes
```

确保下一轮从干净状态重试，不会残留“已存在”的半成品。

### 2.4 预发布语义保持

重建时若外部未提供有效 `pre` 标记，会反查源端 `isPrerelease`，避免把 alpha/rc 错误地建成正式版。

---

## 3. Anti-404 与全网救援

### 3.1 区分瞬时限流与真实删除

| HTTP | 含义 | 处理 |
| :--- | :--- | :--- |
| `404` | 仓库/版本确实不存在 | 进入救援或归档 |
| `403` / `429` / `5xx` | 限流或服务异常 | 本轮跳过，保留队列下轮重试 |
| 超时 | 网络问题 | 同上 |

只有确认 `404` 才触发救援，避免把限流误判成“删库”而错误放弃。

### 3.2 已入库资产的绝对保护

若源端 `404`，但**目标仓库已存在**该 Release：

- 不再校验（源端不可读）；
- **保留现状并回填 `synced_releases`**；
- **绝不归档为绝版、绝不删除**。

这防止“上游已删但本地镜像完好”的历史资产被误判丢失。

### 3.3 全网救援

确认源端 `404` 且目标端缺失时：

1. 用仓库名搜索全网高星同名仓库 / Fork（`search/repositories`）；
2. 逐个检查是否有该 Tag 的 Release；
3. 找到则从备份库搬运；
4. 全部失败才写入 `archived_dead`（记录归档时间与原因）。

### 3.4 局限说明

若某仓库从建库起就是 404（从未成功建档），脚本拿不到 tag 列表，无法枚举应救援的版本——这类场景只能人工按备份库补录。`repo_dead` 仅作标记，每轮仍会复核，**不做永久跳过**，以便仓库恢复后自动继续。

---

## 4. 源码 / Wiki 镜像

采用 `git clone --mirror` + `git push --mirror`：

- **双成功门控**：只有 clone 与 push 都返回 0，才更新 `last_repo_push`；
- 任何一步失败（含超时）都不更新，下轮自动重试；
- Wiki 镜像为尽力而为，失败不阻塞源码标记；
- `push --mirror` 是“完全一致”语义：上游删除的分支/Tag 会同步删除。若你在镜像仓库手工加过内容，请勿使用 mirror 语义或改用手工同步。

为支持增量提交状态，checkout 使用 `fetch-depth: 0`，避免浅克隆下 `git pull --rebase` 失败。

---

## 5. 跨源容器镜像

### 5.1 Tag 发现

| 源类型 | 方式 |
| :--- | :--- |
| Docker Hub（无点的 `owner/repo`） | `hub.docker.com/v2/repositories/<repo>/tags` |
| 其它 Registry（含点，如 `ghcr.io`、`lscr.io`） | 先请求 `<host>/token` 换匿名 Bearer Token，再查 `/v2/<repo>/tags/list` |

拿不到 Tag 列表时回退为 `latest`、`stable`，不会中断。

### 5.2 Digest 比对与透传

- 用 `docker buildx imagetools inspect` 取远端 Manifest Digest（超时 150s），与账本 `synced_images[tag].digest` 比对；
- 有变化则 `docker buildx imagetools create -t ghcr.io/<owner>/<target>:<tag> <src>:<tag>`；
- 该操作复制 Manifest 与 Blob，**不重新编译**，天然保留 `amd64` / `arm64` / `armv7` 多架构。

---

## 6. 工程韧性

### 6.1 原子账本 `safe_jq`

所有账本更新都先写 `tmp.json`，校验成功后再 `mv` 覆盖：

```
jq 过滤 → tmp.json → 校验非空且合法 → mv 覆盖
```

避免并发/中断导致 `sync_state.json` 半截损坏。损坏时自动备份为 `.bak` 并重置为空账本。

### 6.2 并发锁

```yaml
concurrency:
  group: ${{ github.workflow }}
  cancel-in-progress: false
```

同一工作流串行执行，杜绝两个写账本任务同时跑。

### 6.3 时间熔断

| 阈值 | 作用 |
| :--- | :--- |
| `18000s`（5h） | 主循环优雅暂停，保存进度，进入兜底 |
| `20400s`（5h40m） | 全局红线，强制收尾提交 |
| `355min` | Job 级兜底（高于红线，正常不会触发） |

### 6.4 保活

每轮写入 `.github/.last_run`，防止仓库 60 天无活动被 GitHub 停用定时任务。

### 6.5 域名动态拼接

`ghcr.io`、`github.com`、`api.github.com`、`hub.docker.com` 均通过 `printf` 动态拼接，规避部分网络/代理对明文 URL 的截断。修改脚本时请保留该写法。

---

继续阅读：[配置指南](Configuration-Guide) · [故障排查与运维](Troubleshooting-and-Maintenance)
