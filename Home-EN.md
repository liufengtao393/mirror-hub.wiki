# 📖 Mirror Hub Architecture & Operations Guide

## 1. Dual-Track State Machine (`sync_state.json`)
The system tracks the exact lifecycle of every repository via `sync_state.json` in the root directory:
- `baseline_time`: The UTC timestamp recorded when a project is first indexed, separating new releases from historical backfills.
- `synced_releases`: List of mirrored tags, protected by dual deduplication (state ledger check + live destination API check).
- `failed_releases`: Queue of tags that failed due to transient network errors or timeouts, automatically retried during the final rescue step.
- `archived_dead`: Tags confirmed to return `HTTP 404` with no available public mirrors across GitHub, skipped in future runs to save compute time.
- `history_completed`: Automatically set to `true` once all pre-baseline releases are mirrored with zero pending failures.

## 2. Three-Tier Timeout Circuit Breakers
To prevent GitHub Actions from forcefully terminating jobs at the 6-hour mark, three safeguards are enforced:
1. **5-Hour Main Loop Cutoff (`18000s`)**: Checked inside every repository, release, and Docker tag loop. Saves current progress immediately upon triggering.
2. **5h 40m Rescue Cutoff (`20400s`)**: Halts retry attempts in the rescue job, reserving 20 minutes for `git pull --rebase` and state commits.
3. **Dynamic Transfer Timeouts**: Download and upload `timeout` limits scale dynamically with remaining safe execution time, allowing huge files to finish without breaching global limits.

## 3. FAQ & Troubleshooting
- **Why are some files named `.part_000`?**: GitHub enforces a strict 2GB limit per release asset. Files exceeding `1900MB` are automatically split, with merge instructions appended to the release body.
- **How to speed up historical backfills?**: Go to `Actions -> Run workflow` and increase `batch_size` (e.g., to `50`) to mirror more historical releases per run.
