# SOC Automation v1.4.1 — TUI Shift Scheduler Menu & Atomic CSV Import

## Highlights

- **TUI Hub `[2]` Shift Scheduler Submenu (`soc_automation/tui/hubs.py`)**: Adds an interactive *Shift Scheduler & CSV Schedule Import* menu directly inside `soc-tui` to inspect active/next shifts, import a new `schedule.csv` by pasting a Windows or WSL file path, toggle the scheduler ON/OFF, switch off-shift policies (`HARD_STOP` ↔ `SOFT_IDLE`), run dry-run previews, and install/sync the `systemd --user` 1-minute timer.
- **Fail-Closed Atomic CSV Import & Merge (`shift_scheduler.py` & `socctl.py schedule import`)**: Automatically normalizes Windows Explorer *Copy as path* strings (`"D:\..."` → `/mnt/d/...`), validates headers and row timestamps before touching production state, supports chronological deduplicated **`merge`** (ideal for monthly rollovers) or **`replace`** modes, writes `0600` pre-import backups to `shared/backups/`, and atomically updates `shared/shift_schedule.csv` (`0600`).
