# 🔑 MIRROR_TOKEN 权限配置指南

本系统需要访问上游公开 API、自动创建镜像子仓库、推送 Git 源码/Wiki 以及推送多架构 Docker 镜像至 `ghcr.io`，因此必须配置具备完整作用域的 **Personal Access Token (Classic)**。

---

### 1. 生成 Token 步骤
1. 点击 GitHub 右上角头像 ➔ **`Settings`** ➔ 左侧最底部 **`Developer settings`**。
2. 选择 **`Personal access tokens`** ➔ **`Tokens (classic)`** ➔ **`Generate new token (classic)`**。
3. **Expiration（有效期）**：建议选择 `No expiration`（永不过期），避免定时任务因 Token 过期中断。
4. **勾选以下 4 个核心权限（缺一不可）**：
   - ✅ **`repo`**（全选）：用于自动创建镜像子仓库、同步源码与 Release 附件。
   - ✅ **`workflow`**：用于工作流自我更新状态账本 `sync_state.json`。
   - ✅ **`write:packages`**：用于将多架构 Docker 镜像推送至 `ghcr.io`。
   - ✅ **`read:packages`**：用于查询镜像摘要（Digest）进行增量比对。

---

### 2. 写入仓库密钥
1. 回到本仓库主页 ➔ **`Settings`** ➔ **`Secrets and variables`** ➔ **`Actions`**。
2. 点击 **`New repository secret`**。
3. **Name** 严格填写：`MIRROR_TOKEN`（全大写）。
4. **Secret** 粘贴刚生成的 `ghp_...` 字符串并保存。
