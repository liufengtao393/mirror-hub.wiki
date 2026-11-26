<p align="center">
  <a href="./Home">🇨🇳 简体中文</a> | <a href="./Home-TW">🇹🇼 繁體中文</a> | <b>🇺🇸 English</b> | <a href="./Home-JA">🇯🇵 日本語</a> | <a href="./Home-KO">🇰🇷 한국어</a>
</p>

# 📖 OmniMirror Sync Engine Official Wiki

Welcome to the **OmniMirror Sync Engine** knowledge base! This Wiki documents the underlying orchestration workflow, token security setup, state machine data schemas, and self-healing disaster recovery mechanisms.

---

## 🏗️ System Execution Lifecycle

Every time the GitHub Actions orchestration engine triggers, it strictly executes the following **4-phase closed loop**:

```text
[1. Initialization] ──> Load repos.txt manifest & parse sync_state.json ledger
       │
[2. Dual-Track Loop] ──> On-demand Git/Wiki mirror via pushed_at diff
       │               ├── Releases AFTER baseline_time  ──> Zero-quota instant fast-track
       │               ├── Releases BEFORE baseline_time ──> Progressive backfill by BATCH_SIZE
       │               └── Docker Images ──> Verify SHA256 Digest, push only on changes
       │
[3. Circuit Breaker] ──> Per-project atomic commit / graceful exit at 5h20m to prevent timeout
       │
[4. Final Fallback]  ──> Retry failed queue 3x ──> Trigger network-wide 404 rescue salvage
```

---

## 🚀 Quick Navigation

* 👉 **Step 1**: Visit [Token Setup](./Token-Setup) to verify `MIRROR_TOKEN` permissions (required for auto-repo creation, Wiki mirroring, and GHCR pushes).
* 👉 **Step 2**: Visit [Ledger and 404 Rescue](./Ledger-and-Rescue) to audit progress inside `sync_state.json`.
* 👉 **Step 3**: Check [Troubleshooting](./Troubleshooting) for common error resolution and manual overrides.
