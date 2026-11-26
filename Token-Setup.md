# 🔑 MIRROR_TOKEN 权限配置指南

为确保引擎能够自动创建目标仓库、禁用子仓库 Actions、推送 Wiki 百科及上传 GHCR 容器镜像，请确保你的 `MIRROR_TOKEN`（Personal Access Token）勾选了以下完整权限：

### 1. Classic Token 所需权限勾选清单
* ✅ **`repo`**（完整仓库控制权：用于自动建库、推送源码及 Releases）
* ✅ **`workflow`**（用于修改或触发工作流权限）
* ✅ **`write:packages`** & **`read:packages`**（核心权限：用于向 `ghcr.io` 推送和校验多架构 Docker 镜像）
* ✅ **`admin:repo_hook`**（可选，用于管理仓库配置）

### 2. 如何配置到主仓库
1. 进入主仓库 `mirror-hub` 的 **Settings** -> **Secrets and variables** -> **Actions**。
2. 点击 **New repository secret**。
3. `Name` 严格填写：`MIRROR_TOKEN`（全大写）。
4. `Secret` 粘贴你生成的 `ghp_...` 密钥并保存。
