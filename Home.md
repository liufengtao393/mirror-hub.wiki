# 🏠 OmniMirror Hub · Wiki 首页

> 全自动 · 高容错 · 断点续传的开源数字资产容灾与多源镜像总控引擎

> 语言 / Language：**简体中文** · [繁體中文](Home-TW) · [English](Home-EN) · [日本語](Home-JA) · [한국어](Home-KO)

OmniMirror Hub 是一套运行在 GitHub Actions 上的**全量渐进式容灾总控系统**。它把上游仓库的**源码、Wiki、全量 Release 二进制、多架构容器镜像**持续沉淀为你可控的镜像资产，并在上游删库、附件被清理、超大文件超限、镜像拉取受限等场景下提供自动兜底与全网救援。

---

## 系统全景架构

```mermaid
flowchart TD
    subgraph ENTRY["触发入口"]
        A1["定时 06:00 / 18:00 UTC"]
        A2["workflow_dispatch<br/>batch_size 参数"]
        A3["push: repos.txt 变更"]
    end

    A1 --> B["读取 repos.txt + sync_state.json"]
    A2 --> B
    A3 --> B

    B --> C{"逐项目调度<br/>concurrency 全局锁"}

    subgraph SOURCE["源码 / Wiki 轨道"]
        C --> D["git clone --mirror"]
        D --> D1{"Clone 成功?"}
        D1 -- 否 --> D2["不更新 last_repo_push<br/>下轮重试"]
        D1 -- 是 --> D3["git push --mirror"]
        D3 --> D4{"Push 成功?"}
        D4 -- 是 --> D5["更新 last_repo_push<br/>双成功门控"]
        D4 -- 否 --> D2
    end

    subgraph RELEASE["Release 双轨轨道"]
        C --> E["分页拉取源 Release 列表"]
        E --> F{"published_at > baseline_time ?"}
        F -- 是 --> F1["追新轨道<br/>无上限即时搬运"]
        F -- 否 --> F2["历史轨道<br/>每轮 BATCH_SIZE 个"]
        F1 --> G{"单文件 > 1.9GB ?"}
        F2 --> G
        G -- 是 --> G1["split -b 1900M 分卷<br/>生成还原说明"]
        G -- 否 --> G2["原样下载"]
        G1 --> H["release_is_complete 校验"]
        G2 --> H
    end

    subgraph IMAGE["容器镜像轨道"]
        C --> I["解析 Registry<br/>Docker Hub / GHCR / LSCR"]
        I --> I1["匿名 Bearer Token<br/>/v2/&lt;repo&gt;/tags/list"]
        I1 --> I2["digest 比对"]
        I2 --> I3["buildx imagetools create<br/>多架构透传"]
    end

    subgraph FALLBACK["压轴兜底与救援"]
        H --> J["failed_releases 队列"]
        J --> K{"HTTP 404 ?"}
        K -- 否 --> K1["保留队列<br/>下轮重试"]
        K -- 是 --> K2{"目标端已存在?"}
        K2 -- 是 --> K3["绝对保护<br/>回填 synced"]
        K2 -- 否 --> K4["全网高星同名镜像 / Fork 救援"]
        K4 --> K5{"找到备份?"}
        K5 -- 是 --> K6["恢复入 synced_releases"]
        K5 -- 否 --> K7["归档 archived_dead"]
    end

    D5 --> L["safe_jq 原子写账本"]
    H --> L
    I3 --> L
    K3 --> L
    K6 --> L
    K7 --> L
    L --> M["git commit + push<br/>[skip ci]"]
```

---

## 六大核心能力

| # | 能力 | 关键实现 |
| :--- | :--- | :--- |
| 1 | **双轨制调度** | `baseline_time` 分界；追新无上限，历史按 `BATCH_SIZE` 渐进 |
| 2 | **1.9GB 分卷** | `split -b 1900M -d -a 3`，自动写入 `cat` / `copy /b` 还原说明 |
| 3 | **数学校验** | `release_is_complete` 按资产名 + 字节大小推算分卷数 N，识别半成品 |
| 4 | **Anti-404** | 区分 403/429 与 404；已入库资产绝对保护；全网救援 + 绝版归档 |
| 5 | **跨源镜像** | 匿名 Bearer Token + `/v2/.../tags/list` + Buildx Imagetools 多架构透传 |
| 6 | **工程韧性** | 全局 concurrency 锁、`safe_jq` 原子写、5h 熔断、5h40m 红线、保活 |

---

## 状态账本一目了然

每个项目在 `sync_state.json` 中维护独立的生命周期：

```
{
  "n8n": {
    "gh_src": "n8n-io/n8n",
    "docker_src": "docker.n8n.io/n8nio/n8n",
    "baseline_time": "2025-01-01T00:00:00Z",
    "synced_releases": ["n8n@1.80.0", "..."],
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

详细字段解释见 [故障排查与运维](Troubleshooting-and-Maintenance)。

---

## 文档导航

| 文档 | 内容 |
| :--- | :--- |
| [⚙️ 配置指南](Configuration-Guide) | `repos.txt` 全场景、密钥权限、调度参数 |
| [🏗️ 架构与算法](Architecture-and-Algorithms) | 双轨调度、分卷数学、Anti-404 深度解析 |
| [🚑 故障排查与运维](Troubleshooting-and-Maintenance) | 账本字段、无损体检恢复、限流应对 |

---

## 设计哲学

1. **永不丢进度**：所有状态落盘 `sync_state.json`，原子写入 + 提交；任何中断都可断点续传。
2. **永不误判**：完成 = 资产名级校验，不是“文件存在”；绝版 = 确认 404 且目标无存档。
3. **永不误删**：已入库资产绝对保护；半成品仅删除可重建的残缺 Release。
4. **永不失控**：全局并发锁 + 时间熔断 + 配额规避，长周期稳定推进。
