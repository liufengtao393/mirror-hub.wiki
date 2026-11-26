<p align="center">
  <b>🇨🇳 简体中文</b> | <a href="./Home-TW">🇹🇼 繁體中文</a> | <a href="./Home-EN">🇺🇸 English</a> | <a href="./Home-JA">🇯🇵 日本語</a> | <a href="./Home-KO">🇰🇷 한국어</a>
</p>

# 📖 OmniMirror Sync Engine 官方技术百科

欢迎来到 **OmniMirror Sync Engine** 知识库！本 Wiki 详细记录了自动化镜像容灾系统的底层工作流、密钥安全配置、状态机数据结构以及异常自愈机制。

---

## 🏗️ 系统运行全生命周期架构

每次 GitHub Actions 调度引擎启动后，严格按照以下 **4 个阶段** 闭环执行：

```text
[1. 初始化阶段] ──> 读取 repos.txt 清单 & 加载 sync_state.json 账本
       │
[2. 双轨主循环] ──> 源码/Wiki 按 pushed_at 差分克隆
       │            ├── 基准时间【之后】新增 Release ──> 零配额无条件秒级追新
       │            ├── 基准时间【之前】历史 Release ──> 按 BATCH_SIZE 渐进补齐
       │            └── Docker 镜像 ──> 比对 SHA256 Digest 指纹，仅变更时推送
       │
[3. 熔断与落盘] ──> 单项目原子提交存档 / 满 5h20m 优雅刹车防超时
       │
[4. 压轴兜底区] ──> 失败队列重试 3 次 ──> 确认 HTTP 404 触发全网镜像打捞救援
```

---

## 🚀 快速导航

* 👉 **第一步**：前往 [Token 权限与密钥配置](./Token-Setup) 确认 `MIRROR_TOKEN` 权限是否完整（决定能否自动建库、推送 Wiki 和推送 GHCR 镜像）。
* 👉 **第二步**：前往 [状态账本与 404 救援机制](./Ledger-and-Rescue) 了解如何审计 `sync_state.json` 账本进度。
* 👉 **第三步**：遇到问题请查阅 [常见报错与排查指南](./Troubleshooting)。
