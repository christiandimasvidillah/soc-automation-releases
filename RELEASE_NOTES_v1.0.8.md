# SOC Automation v1.0.8 — Release Notes (Gemini · Antigravity Edition)

**Release Date:** 2026-12-09 · **Epoch:** 2 · **Stage:** GA Patch

## What's New
1. **Unified Stack Control (`socctl.py stack` & TUI Hub 2)**
   - Added `soc_automation/stack_control.py` and `socctl.py stack {status,start-all,stop-all,restart-all,enable-all,disable-all,sync-units,service}` as a single source of truth for all managed `systemd --user` services (`soc-master`, `soc-viewer`, `soc-playbook-miner`, `soc-human-disposition-reconcile`, plus optional/legacy visibility).
   - Added **Unified Stack Control** at the top of TUI **Hub 2: Service & Operating Mode Control**, including 1-click **Off-Shift Shutdown (Graceful Stop ALL + Disable Auto-Start)**, single-service control, and live `Linger` + WSL2 keep-alive PID status.
2. **Native Systemd Supervision for Core Runtime & Web Console**
   - Upgraded `start_all_services.py`, `graceful_stop_all.py`, `socctl.py dashboard stop`, and `service_status.py` to support `soc-master.service` and `soc-viewer.service` natively under `systemd --user` (with automatic `tmux` fallback where systemd is absent) and report `UnitFileState` (`enabled`/`disabled`).
3. **Hardened Windows Native System Tray & WSL2 Keep-Alive (`install_windows_launcher.ps1`)**
   - Fixed WSL2 keep-alive exit-code `-1` (`WSL_E_DISTRO_NOT_FOUND`) by using `--exec /usr/bin/sleep infinity`, removing conflicting stdin redirection on the keep-alive process, adding automatic default-distro fallback, and logging lifecycle events to `%LOCALAPPDATA%\SOCAutomation\tray.log`.
   - Connected tray **Start Automation Stack** and **Graceful ALL** actions to `socctl.py stack`, and added **Off-Shift Stop & Disable Auto-Start (Exit Tray)** to the tray context menu.
