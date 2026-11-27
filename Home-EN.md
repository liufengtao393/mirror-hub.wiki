# 馃彔 OmniMirror Hub 路 Wiki Home

> Fully automated 路 fault-tolerant 路 resumable open-source asset disaster recovery and multi-source mirror engine

> Language: [绠€浣撲腑鏂嘳(Home) 路 [绻侀珨涓枃](Home-TW) 路 **English** 路 [鏃ユ湰瑾瀅(Home-JA) 路 [頃滉淡鞏碷(Home-KO)

OmniMirror Hub is a **full-coverage progressive disaster-recovery control system** running on GitHub Actions. It continuously archives upstream **source code, Wiki, full Release binaries, and multi-arch container images** into your own controllable mirror, with automatic fallback and cross-repo rescue.

---

## System Architecture

```mermaid
flowchart TD
    A["Triggers: cron / dispatch / manifest change"] --> B["repos.txt + sync_state.json"]
    B --> C{"Global concurrency lock"}
    C --> D["Source & Wiki<br/>clone + push dual-success gate"]
    C --> E["Releases<br/>baseline split 路 1.9GB chunking 路 verify"]
    C --> F["Images<br/>token 路 tags/list 路 imagetools"]
    E --> G["Fallback<br/>404 rescue / archive"]
    D --> H["safe_jq ledger + commit"]
    E --> H
    F --> H
    G --> H
```

---

## Six Core Capabilities

| # | Capability | Key implementation |
| :--- | :--- | :--- |
| 1 | **Dual-track scheduling** | `baseline_time` split; new releases unlimited, history by `BATCH_SIZE` |
| 2 | **1.9GB chunking** | `split -b 1900M -d -a 3` plus generated `cat` / `copy /b` restore notes |
| 3 | **Mathematical verification** | `release_is_complete` derives chunk count N from asset name + size |
| 4 | **Anti-404** | Distinguishes 403/429 from 404; archived assets protected; cross-repo rescue |
| 5 | **Cross-registry** | Anonymous Bearer Token + `/v2/.../tags/list` + Buildx Imagetools |
| 6 | **Engineering resilience** | concurrency lock, `safe_jq`, 5h cutoff, 5h40m red line, keep-alive |

---

## Ledger at a Glance

Each project keeps an independent lifecycle in `sync_state.json`:

- `baseline_time` 鈥?creation time, the new/history split line
- `synced_releases` 鈥?verified and archived Release tags
- `failed_releases` 鈥?transient failures, retried by the fallback stage
- `archived_dead` 鈥?releases confirmed gone across the whole network
- `synced_images` 鈥?image tag 鈫?`{digest, sync_time}`

Full field reference 鈫?[Troubleshooting & Maintenance (涓枃)](Troubleshooting-and-Maintenance)

---

## Documentation

| Doc | Contents |
| :--- | :--- |
| [馃摌 Help Manual](Help-EN) | Quick start and documentation index |
| [鈿欙笍 Configuration Guide (涓枃)](Configuration-Guide) | `repos.txt`, token scopes, scheduling |
| [馃彈锔?Architecture & Algorithms (涓枃)](Architecture-and-Algorithms) | dual-track, chunk math, Anti-404 |
| [馃殤 Troubleshooting](Troubleshooting-EN) | diagnosis and recovery |

---

## Design Philosophy

1. **Never lose progress** 鈥?every state is persisted atomically and committed; any interruption resumes cleanly.
2. **Never misjudge** 鈥?"done" means asset-level verification, not mere existence.
3. **Never delete wrongly** 鈥?archived assets are protected; only rebuildable partial releases are removed.
4. **Never run out of control** 鈥?concurrency lock, time cutoff, quota-aware pacing.
