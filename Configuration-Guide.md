# ⚙️ 配置指南

本页覆盖 `repos.txt` 的全部字段、`MIRROR_TOKEN` 权限、调度参数以及典型场景配置。

---

## 1. 访问凭证 `MIRROR_TOKEN`

在仓库 **Settings → Secrets and variables → Actions → New repository secret** 添加：

| Secret | 必填 | 权限要求 | 说明 |
| :--- | :--- | :--- | :--- |
| `MIRROR_TOKEN` | ✅ | `repo`、`workflow`、`write:packages` | 创建镜像仓库、推送源码/Wiki、发布 Release、推送容器镜像 |

> **重要**：GHCR 登录用户名会通过 `gh api user -q .login` 动态获取（失败回退 `github.repository_owner`）。请确保该 Token 属于你要推送的目标账号/组织。

### Token 最少权限建议

- **Classic PAT**
  - `repo`（读写，用于创建与推送镜像仓库、发布 Release）
  - `workflow`（如仓库内有需要触发/修改工作流）
  - `write:packages`（推送到 GHCR）
- **Fine-grained PAT**
  - 目标仓库 Contents: Read/Write
  - Packages: Read/Write
  - 如涉及组织仓库，需组织授权

---

## 2. `repos.txt` 格式

每行一个项目，四列用 `|` 分隔：

```text
GitHub源仓库 | 容器镜像源 | 目标仓库名 | 镜像拉取最近Tag数
```

| 列 | 名称 | 必填 | 说明 |
| :--- | :--- | :--- | :--- |
| 1 | GitHub 源仓库 | 是 | `owner/repo`；纯镜像项目写 `none`；单段名（如 `postgres`）视为无源码 |
| 2 | 容器镜像源 | 是 | Docker Hub 为 `owner/repo`；其他为 `registry.host/owner/repo`；不需要镜像写 `none` |
| 3 | 目标仓库名 | 是 | 镜像仓库名；必须唯一 |
| 4 | 最近 Tag 数 | 否 | 默认 5；控制从 Registry 拉取的镜像 Tag 数量（非历史 Release 数） |

支持规则：

- 以 `#` 开头为注释；
- 空行忽略；
- 列两端空格自动裁剪；
- 第 4 列非数字时回退为 `5`。

---

## 3. 典型场景

### 3.1 源码 + 镜像 + Release 全量镜像

```text
n8n-io/n8n | docker.n8n.io/n8nio/n8n | n8n | 10
```

### 3.2 纯镜像项目（无源码）

```text
none | langgenius/dify-web | dify-web | 15
```

### 3.3 纯源码项目（不同步镜像）

```text
siyuan-note/siyuan | none | siyuan | 0
```

### 3.4 官方镜像（Docker Hub）

```text
none | postgres | postgres | 5
```

> 第一列写 `none` 或单段名；镜像源为单段名时自动走 Docker Hub API。

### 3.5 多来源并存

```text
langgenius/dify    | langgenius/dify-api | dify-api | 15
none               | langgenius/dify-web | dify-web | 15
```

一个上游项目可拆成多行，分别对应不同的镜像产物。

---

## 4. 调度与参数

| 项 | 值 | 说明 |
| :--- | :--- | :--- |
| 定时 | `06:00 UTC`、`18:00 UTC` | 每日两次自动巡检 |
| 手动 | `workflow_dispatch` | 可传 `batch_size` |
| `batch_size` | 默认 `15` | 每项目每轮补齐的历史 Release 数（仅历史轨道受限） |
| 主流程熔断 | `18000s`（5h） | 到时保存进度进入兜底 |
| 全局红线 | `20400s`（5h40m） | 到时强制收尾提交 |

### `batch_size` 建议

- 小项目 / 首次全量：`30~50`；
- 大仓库（含大附件）：`5~15`，避免单轮下载超时；
- 想尽快归档：可在多轮手动触发，逐步推进。

---

## 5. 名称与路径规则

- **目标仓库名** 不能重复，否则会互相覆盖 Release / 镜像 Tag；
- **GHCR 包名** 由目标仓库名转小写得到（如 `Dify-Web` → `dify-web`）；
- **源码镜像** 采用 `--mirror` 语义，目标仓库会与上游 ref 完全一致（上游删除的分支/Tag 同步清除）。

---

## 6. 环境变量与内部约定

工作流内部依赖以下环境变量（已在 YAML 中配置，一般无需改动）：

| 变量 | 来源 | 用途 |
| :--- | :--- | :--- |
| `GH_TOKEN` | `secrets.MIRROR_TOKEN` | `gh` 与 git 认证 |
| `OWNER` | `github.repository_owner` | 目标仓库/镜像命名空间 |
| `BATCH_SIZE` | `inputs.batch_size` 或默认 `15` | 历史轨道上限 |

> 域名（`ghcr.io`、`github.com`、`api.github.com`、`hub.docker.com`）在脚本中通过 `printf` 动态拼接，用于规避部分网络/代理对明文 URL 的截断，请勿改成硬编码字符串。

---

## 7. 常见配置错误

| 现象 | 原因 | 处理 |
| :--- | :--- | :--- |
| docker login 401 | Token 不属于当前登录账号 | 用 `gh api user -q .login` 或确认 `MIRROR_TOKEN` 归属 |
| 源码 / Release 都不同步 | 第一列不是 `owner/repo` 且不是 `none` | 修正为合法 GitHub 仓库或 `none` |
| 镜像完全不更新 | 第二列写错或为 `none` | 校正 Registry 路径 / Tag |
| 历史一直补不完 | `batch_size` 太小 / 项目太多 | 提高 `batch_size` 或多次手动触发 |
| 报 `already exists` 且卡住 | 旧版残留半成品 Release | 参考[故障排查](Troubleshooting-and-Maintenance)触发复检 |

---

继续阅读：[架构与算法](Architecture-and-Algorithms) · [故障排查与运维](Troubleshooting-and-Maintenance)
