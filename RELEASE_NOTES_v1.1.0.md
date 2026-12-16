# SOC Automation v1.1.0 (Gemini · Antigravity Edition)

## Highlights
- **Assignee Takeover Toggle & 2-Layer Analyst Guard (`jira_assignee_takeover`)**: Adds the `jira_assignee_takeover` feature flag (default `OFF`) to `feature_control.py` backed by a 2-layer race-safe guard in `worker_manager.py` and `jira_client.py`, automatically skipping Jira tickets already owned by another analyst unless explicitly toggled `ON` from TUI or Telegram.
- **Unified Shift Auto-Start Lifecycle (`stack_control.py` & `start_all_services.py`)**: Aligns `Start All` and `Restart All` across TUI, `socctl` CLI, and Telegram Control Panel to automatically enable `systemd --user` auto-start (`ALL_ENABLED`), while `Stop All` disables auto-start (`ALL_DISABLED`) for clean Off-Shift posture.
- **Telegram Control Panel & Exception-Only Watchdog v3.3 (`scripts/soc_control_bot.py`)**: Consolidates the remote control bot into the main repository with a mobile-friendly `4 × 2` inline grid, live `Takeover: ON/OFF` toggle, direct `socctl.py stack` execution, `httpx` token log suppression, and `systemd`-state-aware Watchdog alerts (silent during `OFF_SHIFT`, single alert on crash/OOM).
- **Gemini Fallback Rotation Hygiene (`config.py` & `gemini_manager.py`)**: Removes retired `gemini-4-argon` (`404 NOT_FOUND`) from the active fallback list so all 18 configured models remain `AVAILABLE`.
