# 🛠️ 常见报错与排查指南

### Q1：某些 Docker 镜像没有同步成功？
* **原因 1**：源镜像架构受限或上游私有仓库需要鉴权。
* **原因 2**：`MIRROR_TOKEN` 缺少 `write:packages` 权限，导致无法写入你的 `ghcr.io` 个人命名空间。

### Q2：如何强制重新搬运某个已经记录在账本里的版本？
1. 打开仓库根目录的 `sync_state.json` 点击编辑。
2. 在对应项目的 `synced_releases` 数组中删掉该版本号字符串（注意保持 JSON 逗号格式合法）。
3. 顺手把 `history_completed` 改为 `false`，保存后下次运行即会自动重新补齐。
