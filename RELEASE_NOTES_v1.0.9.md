# SOC Automation v1.0.9 (Gemini · Antigravity Edition)

## Highlights
- **TUI Viewer Subheader Polish (`app.py`)**: Fixes row-2 text overlap where pagination (`Lines X-Y / Z`) overwrote the frame title by forwarding the subtitle directly into `self.frame(title, subtitle)`.
- **Read-Only Unified Stack Telemetry in Web SIEM Console (`127.0.0.1:8765`)**: Exposes read-only `stack_control` telemetry via `/api/services` and `/api/stack` and renders a CSP-clean **Unified Stack Control** summary card (Core Active count, Auto-Start posture, Linger, and WSL2 Keep-Alive PIDs) in the Health view with zero writes to `SOC_ROOT`.
- **Stack Health Watchdog (`stack_watchdog.py`)**: Adds `socctl.py stack watchdog` and a TUI Hub 2 menu action to detect unexpected core unit downtime or systemd `NRestarts` loops, suppress false alarms during deliberate Off-Shift mode, and dispatch sanitized alerts to `TELEGRAM_TOPIC_OPS_HEALTH` via `OperationalAlertManager`.
- **Release Engineering & Unified Regression Gate**: Adds stdlib-only `scripts/run_regression_suite.py`, single-command `scripts/release_orchestrator.py`, and fixes `build_full_local_installer.py --output` to accept both `.zip` file paths and directories cleanly.
