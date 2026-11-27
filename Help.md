# 📘 帮助手册 · Help Manual

> 语言 / Language：**简体中文** · [繁體中文](Help-TW) · [English](Help-EN) · [日本語](Help-JA) · [한국어](Help-KO)

本页是 OmniMirror Hub 的**帮助手册总览**，按「从部署到精通」的顺序组织文档入口。所有页面均为 GitHub Wiki Markdown 页面。

---

## 1. 快速开始

| 步骤 | 内容 | 入口 |
| :--- | :--- | :--- |
| ① | 配置访问凭证 `MIRROR_TOKEN` | [配置指南 §1](Configuration-Guide#1-访问凭证-mirror_token) |
| ② | 编写同步清单 `repos.txt` | [配置指南 §2](Configuration-Guide#2-repostxt-格式) |
| ③ | 触发工作流（定时 / 手动） | [快速开始](Home) |

> 最小可用配置：一个拥有 `repo`、`workflow`、`write:packages` 权限的 Secret，加一份四列清单即可。

---

## 2. 配置指南

- **密钥权限**：`MIRROR_TOKEN` 的 Classic / Fine-grained 两种最小权限写法；
- **清单四列**：`GitHub源仓库 | 容器镜像源 | 目标仓库名 | 镜像拉取最近Tag数`；
- **典型场景**：源码+镜像+Release、纯镜像、纯源码、Docker Hub 官方镜像、同源多产物拆分；
- **调度参数**：`batch_size`、主流程熔断、全局安全红线。

完整内容 → [配置指南](Configuration-Guide)

---

## 3. 架构与算法

| 主题 | 一句话说明 |
| :--- | :--- |
| 双轨调度 | `baseline_time` 分界：追新无上限，历史按 `BATCH_SIZE` 渐进 |
| 1.9GB 分卷 | `split -b 1900M` 切割，自动生成 `cat` / `copy /b` 还原说明 |
| 数学校验 | `release_is_complete` 按资产名 + 字节数推算分卷数 N |
| Anti-404 | 区分 `403/429` 与 `404`，已入库资产绝对保护，全网救援 |
| 跨源镜像 | 匿名 Bearer Token + `/v2/.../tags/list` + Buildx Imagetools |
| 工程韧性 | `concurrency` 锁、`safe_jq` 原子写、时间熔断、保活 |

完整内容 → [架构与算法](Architecture-and-Algorithms)

---

## 4. 进阶用法

- **分卷还原**：超过 `1.9GB` 的文件如何用 `cat` / `copy /b` 合并；
- **状态账本**：`baseline_time`、`synced_releases`、`failed_releases`、`archived_dead`、`synced_images` 等字段含义；
- **历史体检**：把 `synced_releases` 临时回填到 `failed_releases`，触发完整性复检；
- **熔断机制**：18000s 主流程熔断、20400s 全局红线、60 天保活。

详见 [故障解答](Troubleshooting) 与 [故障排查与运维](Troubleshooting-and-Maintenance)。

---

## 5. 文档导航

- [🏠 Wiki 首页](Home)
- [⚙️ 配置指南](Configuration-Guide)
- [🏗️ 架构与算法](Architecture-and-Algorithms)
- [🚑 故障解答](Troubleshooting)
- [🛠️ 故障排查与运维](Troubleshooting-and-Maintenance)
- [返回仓库首页](../)
