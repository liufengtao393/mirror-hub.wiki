# 📘 說明手冊 · Help Manual

> 語言 / Language：[简体中文](Help) · **繁體中文** · [English](Help-EN) · [日本語](Help-JA) · [한국어](Help-KO)

本頁是 OmniMirror Hub 的**說明手冊總覽**，按「從部署到精通」的順序組織文件入口。

---

## 1. 快速開始

| 步驟 | 內容 | 入口 |
| :--- | :--- | :--- |
| ① | 配置存取憑證 `MIRROR_TOKEN` | [配置指南 §1（中文）](Configuration-Guide#1-访问凭证-mirror_token) |
| ② | 編寫同步清單 `repos.txt` | [配置指南 §2（中文）](Configuration-Guide#2-repostxt-格式) |
| ③ | 觸發工作流（定時 / 手動） | [快速開始](Home-TW) |

> 最小可用配置：一個擁有 `repo`、`workflow`、`write:packages` 權限的 Secret，加一份四欄清單即可。

---

## 2. 配置指南

- **密鑰權限** — Classic / Fine-grained 兩種最小權限寫法；
- **清單四欄** — `GitHub 源倉庫 | 容器鏡像源 | 目標倉庫名 | 鏡像保留 Tag 數`；
- **典型場景** — 原始碼 + 鏡像 + Release、純鏡像、純原始碼、Docker Hub 官方鏡像、同源多產物拆分；
- **調度參數** — `batch_size`、主流程熔斷、全域安全紅線。

完整內容 → [配置指南（中文）](Configuration-Guide)

---

## 3. 架構與演算法

| 主題 | 一句話說明 |
| :--- | :--- |
| 雙軌調度 | `baseline_time` 分界：追新無上限，歷史按 `BATCH_SIZE` 漸進 |
| 1.9GB 分卷 | `split -b 1900M` 切割，自動生成還原說明 |
| 數學校驗 | `release_is_complete` 按資產名 + 位元組數推算分卷數 N |
| Anti-404 | 區分 `403/429` 與 `404`，已入庫資產絕對保護，全網救援 |
| 跨源鏡像 | 匿名 Bearer Token + `/v2/.../tags/list` + Buildx Imagetools |
| 工程韌性 | 併發鎖、`safe_jq` 原子寫、時間熔斷、保活 |

完整內容 → [架構與演算法（中文）](Architecture-and-Algorithms)

---

## 4. 進階用法

- **分卷還原** — 超過 `1.9GB` 的檔案用 `cat` / `copy /b` 合併；
- **狀態帳本** — `baseline_time`、`synced_releases`、`failed_releases`、`archived_dead`、`synced_images`；
- **歷史體檢** — 把 `synced_releases` 臨時回填到 `failed_releases` 觸發複檢；
- **熔斷機制** — 18000s 主流程熔斷、20400s 全域紅線、60 天保活。

詳見 [故障解答](Troubleshooting-TW) 與 [故障排查與維運（中文）](Troubleshooting-and-Maintenance)。

---

## 5. 文件導覽

- [🏠 Wiki 首頁](Home-TW)
- [⚙️ 配置指南（中文）](Configuration-Guide)
- [🏗️ 架構與演算法（中文）](Architecture-and-Algorithms)
- [🚑 故障解答](Troubleshooting-TW)
- [🛠️ 故障排查與維運（中文）](Troubleshooting-and-Maintenance)
- [返回倉庫首頁](../)
