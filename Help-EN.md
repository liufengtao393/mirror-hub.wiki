# 📘 Help Manual

> Language: [简体中文](Help) · [繁體中文](Help-TW) · **English** · [日本語](Help-JA) · [한국어](Help-KO)

Overview of OmniMirror Hub documentation, ordered from deployment to mastery. All pages are GitHub Wiki Markdown pages.

---

## 1. Quick Start

| Step | What | Entry |
| :--- | :--- | :--- |
| ① | Create the `MIRROR_TOKEN` secret | [Config Guide §1 (中文)](Configuration-Guide#1-访问凭证-mirror_token) |
| ② | Write the `repos.txt` manifest | [Config Guide §2 (中文)](Configuration-Guide#2-repostxt-格式) |
| ③ | Run the workflow (cron / manual) | [Quick start](Home-EN) |

> Minimum viable setup: one Secret with `repo`, `workflow`, `write:packages`, plus a four-column manifest.

---

## 2. Configuration

- **Token scopes** — classic and fine-grained minimal permission sets;
- **Manifest columns** — `GitHub source | container image source | target repo | recent tags to keep`;
- **Typical scenarios** — source + image + releases, image only, source only, Docker Hub official images, split outputs of one project;
- **Scheduling** — `batch_size`, main-stage cutoff, global red line.

Full content → [Configuration Guide (中文)](Configuration-Guide)

---

## 3. Architecture & Algorithms

| Topic | One-liner |
| :--- | :--- |
| Dual-track | `baseline_time` split: new unlimited, history by `BATCH_SIZE` |
| 1.9GB chunking | `split -b 1900M`, auto-generated restore notes |
| Verification | `release_is_complete` derives chunk count N |
| Anti-404 | 403/429 vs 404; archived assets protected; cross-repo rescue |
| Cross-registry | anonymous Bearer Token + `/v2/.../tags/list` + imagetools |
| Resilience | concurrency lock, `safe_jq`, time cutoff, keep-alive |

Full content → [Architecture & Algorithms (中文)](Architecture-and-Algorithms)

---

## 4. Advanced

- **Restoring chunks** — merge with `cat` (Linux/macOS) or `copy /b` (Windows);
- **Ledger** — `baseline_time`, `synced_releases`, `failed_releases`, `archived_dead`, `synced_images`;
- **Historical audit** — move `synced_releases` back into `failed_releases` to trigger re-verification;
- **Cutoff** — 18000s main stage, 20400s global red line, 60-day keep-alive.

See [Troubleshooting](Troubleshooting-EN) and [Troubleshooting & Maintenance (中文)](Troubleshooting-and-Maintenance).

---

## 5. Navigation

- [🏠 Wiki Home](Home-EN)
- [⚙️ Configuration Guide (中文)](Configuration-Guide)
- [🏗️ Architecture & Algorithms (中文)](Architecture-and-Algorithms)
- [🚑 Troubleshooting](Troubleshooting-EN)
- [🛠️ Troubleshooting & Maintenance (中文)](Troubleshooting-and-Maintenance)
- [Repository home](../)
