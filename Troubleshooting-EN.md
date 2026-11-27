# 🚑 Troubleshooting

> Language: [简体中文](Troubleshooting) · [繁體中文](Troubleshooting-TW) · **English** · [日本語](Troubleshooting-JA) · [한국어](Troubleshooting-KO)

Overview of troubleshooting. Locate the issue by symptom first, then dive into the detailed runbook.

---

## 1. Quick Diagnosis

| Symptom | Most likely cause | Action |
| :--- | :--- | :--- |
| `docker login` 401 | Token / username mismatch | Verify token ownership; the script derives the login via `gh api user -q .login` |
| `403 / 429` in logs | GitHub API rate limit | No manual action; retried next run; lower `batch_size` |
| Release keeps failing with `already exists` | Legacy partial release | The new verifier deletes and rebuilds; run a historical audit if needed |
| Source never syncs | Invalid source repo or missing read scope | Check column 1 and token scopes |
| Images not updating | Wrong registry path or unchanged tags | Check column 2; non-standard registries fall back to `latest` / `stable` |
| Version archived in `archived_dead` | Source 404 and no public backup found | If misjudged, follow the "Recovery" section below |

---

## 2. Ledger Fields

| Field | Meaning |
| :--- | :--- |
| `baseline_time` | Creation time; the new/history split line |
| `synced_releases` | Verified and archived Release tags |
| `failed_releases` | Transient failure queue, retried by the fallback stage |
| `archived_dead` | Releases confirmed gone network-wide |
| `synced_images` | Image tag → `{digest, sync_time}` |
| `last_repo_push` | Last successful source `pushed_at` |
| `repo_dead` | Source 404 marker (rechecked every run) |
| `history_completed` | Human-readable "history fully archived" flag |

> Only `synced_releases` and `archived_dead` affect skipping; `history_completed` is informational.

---

## 3. Historical "False Success" Audit

If you suspect a legacy run recorded a partial release as complete:

```bash
cp sync_state.json "sync_state.json.bak.$(date +%Y%m%d%H%M%S)"
jq 'with_entries(.value |= (
  .failed_releases = ((.failed_releases // []) + ((.synced_releases // []) | map({"tag": .}))) | unique_by(.tag)
  | .synced_releases = []
  | .history_completed = false
))' sync_state.json > tmp.json && mv tmp.json sync_state.json
```

- Complete releases pass instantly and return to `synced_releases`;
- Partial releases are deleted and rebuilt automatically;
- Unreadable sources are conservatively skipped — never deleted or archived.

---

## 4. Recover from `archived_dead`

```bash
jq 'with_entries(.value |= if (.archived_dead // []) | length > 0
  then .failed_releases = (((.failed_releases // []) + (.archived_dead | map({"tag": .tag}))) | unique_by(.tag))
       | .archived_dead = []
  else . end)' sync_state.json > tmp.json && mv tmp.json sync_state.json
```

---

## 5. Quota & Time

| Limit | Value |
| :--- | :--- |
| REST API | ~5000/hour (authenticated) |
| Main-stage cutoff | 18000s (5h) |
| Global red line | 20400s (5h40m) |
| Job limit | 355 minutes |

To reduce pressure: lower `batch_size`, audit only the projects you need, split large archives across manual runs.

---

## 6. Deep Dive

- [Troubleshooting & Maintenance (full, 中文)](Troubleshooting-and-Maintenance)
- [Ledger field reference](Troubleshooting-and-Maintenance#1-sync_statejson-字段详解)
- [Common issues](Troubleshooting-and-Maintenance#2-常见故障速查)
- [Audit & recovery](Troubleshooting-and-Maintenance#3-历史假成功无损体检)
- [API quota & time](Troubleshooting-and-Maintenance#4-api-配额与时间预算)

---

## 7. Navigation

- [🏠 Wiki Home](Home-EN)
- [📘 Help Manual](Help-EN)
- [⚙️ Configuration Guide (中文)](Configuration-Guide)
- [🏗️ Architecture & Algorithms (中文)](Architecture-and-Algorithms)
- [Repository home](../)
