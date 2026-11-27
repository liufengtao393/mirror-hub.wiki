# 🏠 OmniMirror Hub · Wiki 首頁

> 全自動 · 高容錯 · 斷點續傳的開源數位資產容災與多源鏡像總控引擎

> 語言 / Language：[简体中文](Home) · **繁體中文** · [English](Home-EN) · [日本語](Home-JA) · [한국어](Home-KO)

OmniMirror Hub 是一套運行在 GitHub Actions 上的**全量漸進式容災總控系統**。它把上游倉庫的**原始碼、Wiki、全量 Release 二進位、多架構容器鏡像**持續沉澱為你可控的鏡像資產，並在上游刪庫、附件被清理、超大檔案超限、鏡像拉取受限等場景下提供自動兜底與全網救援。

---

## 系統全景架構

```mermaid
flowchart TD
    A["觸發入口：定時 / 手動 / 清單變更"] --> B["repos.txt + sync_state.json"]
    B --> C{"全域併發鎖"}
    C --> D["原始碼 & Wiki<br/>clone + push 雙成功門控"]
    C --> E["Release<br/>基準分流 · 1.9GB 分卷 · 校驗"]
    C --> F["容器鏡像<br/>Token · tags/list · imagetools"]
    E --> G["兜底<br/>404 救援 / 歸檔"]
    D --> H["safe_jq 原子寫帳本 + 提交"]
    E --> H
    F --> H
    G --> H
```

---

## 六大核心能力

| # | 能力 | 關鍵實現 |
| :--- | :--- | :--- |
| 1 | **雙軌制調度** | `baseline_time` 分界；追新無上限，歷史按 `BATCH_SIZE` 漸進 |
| 2 | **1.9GB 分卷** | `split -b 1900M -d -a 3`，自動寫入 `cat` / `copy /b` 還原說明 |
| 3 | **數學校驗** | `release_is_complete` 按資產名 + 位元組大小推算分卷數 N |
| 4 | **Anti-404** | 區分 403/429 與 404；已入庫資產絕對保護；全網救援 + 絕版歸檔 |
| 5 | **跨源鏡像** | 匿名 Bearer Token + `/v2/.../tags/list` + Buildx Imagetools |
| 6 | **工程韌性** | 全域併發鎖、`safe_jq` 原子寫、5h 熔斷、5h40m 紅線、保活 |

---

## 狀態帳本一目了然

每個項目在 `sync_state.json` 中維護獨立的生命週期：

- `baseline_time` — 首次建檔時間，追新/歷史分界
- `synced_releases` — 已通過完整性校驗並歸檔的 Release Tag
- `failed_releases` — 瞬時失敗佇列，兜底任務重試
- `archived_dead` — 全網確認絕版的歸檔記錄
- `synced_images` — 鏡像 Tag → `{digest, sync_time}`

完整欄位說明 → [故障排查與維運（中文）](Troubleshooting-and-Maintenance)

---

## 文件導覽

| 文件 | 內容 |
| :--- | :--- |
| [📘 說明手冊](Help-TW) | 快速開始與文件索引 |
| [⚙️ 配置指南（中文）](Configuration-Guide) | `repos.txt`、密鑰權限、調度參數 |
| [🏗️ 架構與演算法（中文）](Architecture-and-Algorithms) | 雙軌調度、分卷數學、Anti-404 |
| [🚑 故障解答](Troubleshooting-TW) | 排查與恢復 |

---

## 設計哲學

1. **永不丟進度** — 所有狀態原子落盤並提交，任何中斷都可斷點續傳。
2. **永不誤判** — 完成 = 資產名級校驗，不是「檔案存在」。
3. **永不誤刪** — 已入庫資產絕對保護，僅刪除可重建的殘缺 Release。
4. **永不失控** — 全域併發鎖 + 時間熔斷 + 配額規避。
