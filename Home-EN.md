# 🏠 OmniMirror Hub · Wiki Home

> Fully automated · fault-tolerant · resumable open-source asset disaster recovery and multi-source mirror engine

> Language: [简体中文](Home) · [繁體中文](Home-TW) · **English** · [日本語](Home-JA) · [한국어](Home-KO)

OmniMirror Hub is a **full-coverage progressive disaster-recovery control system** running on GitHub Actions. It continuously archives upstream **source code, Wiki, full Release binaries, and multi-arch container images** into your own controllable mirror, with automatic fallback and cross-repo rescue.

---

## System Architecture

```mermaid
flowchart TD
    A["Triggers: cron / dispatch / manifest change"] --> B["repos.txt + sync_state.json"]
    B --> C{"Global concurrency lock"}
    C --> D["Source & Wiki<br/>clone + push dual-success gate"]
    C --> E["Releases<br/>baseline split · 1.9GB chunking · verify"]
    C --> F["Images<br/>token · tags/list · imagetools"]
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

- `baseline_time` — creation time, the new/history split line
- `synced_releases` — verified and archived Release tags
- `failed_releases` — transient failures, retried by the fallback stage
- `archived_dead` — releases confirmed gone across the whole network
- `synced_images` — image tag → `{digest, sync_time}`

Full field reference → [Troubleshooting & Maintenance (中文)](Troubleshooting-and-Maintenance)

---

## Documentation

| Doc | Contents |
| :--- | :--- |
| [📘 Help Manual](Help-EN) | Quick start and documentation index |
| [⚙️ Configuration Guide (中文)](Configuration-Guide) | `repos.txt`, token scopes, scheduling |
| [🏗️ Architecture & Algorithms (中文)](Architecture-and-Algorithms) | dual-track, chunk math, Anti-404 |
| [🚑 Troubleshooting](Troubleshooting-EN) | diagnosis and recovery |

---

## Design Philosophy

1. **Never lose progress** — every state is persisted atomically and committed; any interruption resumes cleanly.
2. **Never misjudge** — "done" means asset-level verification, not mere existence.
3. **Never delete wrongly** — archived assets are protected; only rebuildable partial releases are removed.
4. **Never run out of control** — concurrency lock, time cutoff, quota-aware pacing.
