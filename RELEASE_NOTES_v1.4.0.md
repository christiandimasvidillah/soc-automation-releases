# SOC Automation v1.4.0 — Automated Shift Scheduler & Post-Shift Hook

## Highlights

- **Automated Shift Scheduler (`soc_automation/shift_scheduler.py` & `socctl.py schedule`)**: Adds a stdlib-only CSV-driven scheduler (`shared/shift_schedule.csv` with `start,end,label`) supporting lead-in warm-up (`5m`), graceful drain (`15m`), `HARD_STOP` (`stop-all --disable-autostart` aligned with Watchdog `OFF_SHIFT`) or `SOFT_IDLE` (`mode idle`), strictly edge-triggered once per shift (respecting manual overrides and back-to-back shifts), plus `systemd --user` 1-minute timer management (`soc-shift-scheduler.timer`).
- **Decoupled Post-Shift Automation Hook**: Executes an optional user-configured local script once per finished shift (`+20m` default delay) with standardized shift environment variables (`SOC_SHIFT_START`, `SOC_SHIFT_END`, `SOC_SHIFT_LABEL`), keeping external reporting tools and heavy dependencies cleanly decoupled from core SOC Automation.
- **Read-Only Schedule Observability (`0-write`, CSP-Clean)**: Exposes `/api/schedule`, adds a read-only `Shift Scheduler` card to the Web SIEM Console Health view, and adds a concise `Shift` status line to the Telegram Control Panel (`soc-control-bot`).
