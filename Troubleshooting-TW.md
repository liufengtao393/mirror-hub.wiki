# 🚑 故障解答 · Troubleshooting

> 語言 / Language：[简体中文](Troubleshooting) · **繁體中文** · [English](Troubleshooting-EN) · [日本語](Troubleshooting-JA) · [한국어](Troubleshooting-KO)

本頁是 **故障解答總覽**。先按「現象」快速定位，再進入詳細排查手冊。

---

## 1. 快速診斷

| 現象 | 最可能原因 | 處理 |
| :--- | :--- | :--- |
| `docker login` 401 | Token 與登入使用者名稱不符 | 確認 Token 歸屬；腳本已用 `gh api user -q .login` 動態取得登入名 |
| 日誌出現 `403 / 429` | GitHub API 限流 | 無需人工介入，下輪自動重試；可降低 `batch_size` |
| Release 報 `already exists` 反覆失敗 | 舊版殘留半成品 Release | 新版完整性校驗會刪除重建；必要時做一次歷史體檢 |
| 原始碼一直不同步 | 源倉庫不合法或 Token 無讀權限 | 檢查 `repos.txt` 第一欄與 Token 權限 |
| 鏡像不更新 | Registry 路徑錯誤或 Tag 未變 | 檢查第二欄；非標準 Registry 會回退 `latest` / `stable` |
| 版本被歸檔 `archived_dead` | 源端確認 404 且全網無備份 | 若確認誤判，按下方「恢復」處理 |

---

## 2. 狀態帳本欄位

| 欄位 | 含義 |
| :--- | :--- |
| `baseline_time` | 首次建檔時間，追新/歷史分界 |
| `synced_releases` | 已通過完整性校驗並歸檔的 Release Tag |
| `failed_releases` | 瞬時失敗佇列，兜底任務重試 |
| `archived_dead` | 全網確認絕版的歸檔記錄 |
| `synced_images` | 鏡像 Tag → `{digest, sync_time}` |
| `last_repo_push` | 上次原始碼鏡像成功時的 `pushed_at` |
| `repo_dead` | 原始碼 404 標記（每輪仍複核） |
| `history_completed` | 歷史版本是否全部歸檔（人讀標記） |

> 決定「是否跳過」的只有 `synced_releases` 與 `archived_dead`；`history_completed` 不參與邏輯。

---

## 3. 歷史「假成功」無損體檢

若懷疑舊版把半成品誤記入 `synced_releases`，可臨時回填到 `failed_releases` 觸發複檢：

```bash
cp sync_state.json "sync_state.json.bak.$(date +%Y%m%d%H%M%S)"
jq 'with_entries(.value |= (
  .failed_releases = ((.failed_releases // []) + ((.synced_releases // []) | map({"tag": .}))) | unique_by(.tag)
  | .synced_releases = []
  | .history_completed = false
))' sync_state.json > tmp.json && mv tmp.json sync_state.json
```

- 完整的版本：秒過複檢，回填 `synced_releases`；
- 殘缺版本：自動刪除並重建；
- 源端不可讀：保守跳過，不刪除、不歸檔。

---

## 4. 從 `archived_dead` 恢復

```bash
jq 'with_entries(.value |= if (.archived_dead // []) | length > 0
  then .failed_releases = (((.failed_releases // []) + (.archived_dead | map({"tag": .tag}))) | unique_by(.tag))
       | .archived_dead = []
  else . end)' sync_state.json > tmp.json && mv tmp.json sync_state.json
```

---

## 5. 配額與時間

| 限制 | 值 |
| :--- | :--- |
| REST API | ~5000 次/小時（認證） |
| 主流程熔斷 | 18000s（5h） |
| 全域安全紅線 | 20400s（5h40m） |
| Job 上限 | 355 分鐘 |

降低配額壓力：縮小 `batch_size`、只對必要項目體檢、把大歷史歸檔分散到多次手動觸發。

---

## 6. 深度排查

- [故障排查與維運（完整版，中文）](Troubleshooting-and-Maintenance)
- [狀態帳本欄位詳解](Troubleshooting-and-Maintenance#1-sync_statejson-字段详解)
- [常見故障速查](Troubleshooting-and-Maintenance#2-常见故障速查)
- [無損體檢恢復手冊](Troubleshooting-and-Maintenance#3-历史假成功无损体检)
- [API 配額與時間預算](Troubleshooting-and-Maintenance#4-api-配额与时间预算)

---

## 7. 導覽

- [🏠 Wiki 首頁](Home-TW)
- [📘 說明手冊](Help-TW)
- [⚙️ 配置指南（中文）](Configuration-Guide)
- [🏗️ 架構與演算法（中文）](Architecture-and-Algorithms)
- [返回倉庫首頁](../)
