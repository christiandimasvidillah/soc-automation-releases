# SOC Automation v1.0.6 Release Notes (GA Patch) · Gemini · Antigravity Edition

- **Unified Version (`epoch: 2`)**: `1.0.6` (*General Availability Patch*)
- **Previous Baseline**: `1.0.5` (`epoch: 2`)
- **Edition**: *Gemini · Antigravity Edition* · *Architected by Dimas Vidillah Christian*

## Summary of Improvements (`v1.0.6`)

1. **7-Hub TUI Latency Optimization (`app.py`, `header_bar.py`, `hubs.py`, `inspector.py`)**
   - **Non-Blocking Telemetry Header (`header_bar.py`)**: Moves Inspector badge collection onto a background daemon thread with stale-while-revalidate caching and adds `mtime_ns`-keyed caching for `.env` key fingerprint lookups, reducing TTL-expired header refresh latency from ~`770 ms` down to **`~1.4 ms`**.
   - **Backward-Seek Tail & Per-File Cache in Incident Inspector (`inspector.py`)**: Replaces full-file log reads (`read_text()`) with bounded backward chunk seeks (`_read_tail_lines()`) and `(inode, size, mtime_ns)` per-log-file caching, cutting Incident Inspector load time from ~`1,298 ms` down to tens of milliseconds (cold) and under **`5 ms`** (warm).
   - **Incremental Live Queue & Parallel Dashboard (`hubs.py`, `app.py`)**: Adds incremental byte-offset caching to `ticket_jira_statuses()` (`~0.1 ms` when idle), runs `service_status.py` and `ai_health.py` concurrently in Dashboard, removes redundant form screen flushes, and configures `curses.set_escdelay(25)` for instant `Esc` responsiveness.

2. **Unified Version Parity & Full Verification**
   - Synchronizes **`1.0.6`** across Runtime (`VERSION`, `RELEASE.json`, `version.py`, `playbook_engine.py`), Manager/TUI (`socctl.py`, `soc_control_tui.py`), and the strictly read-only (`0-write`) Web SIEM Console (`soc_viewer.py` + `viewer_static/` on `127.0.0.1:8765`).
   - Verified via `py_compile -W error::SyntaxWarning`, `test_cli_tui_release_v5320.py`, `test_v105_jira_backfill_and_12_rules.py`, `test_v104_auto_playbook_miner_and_telegram_approval.py`, `release_qualification_gate.py`, and release archive secret scans (`0` findings).
