# SOC Automation v1.0.7 Release Notes (GA Patch) · Gemini · Antigravity Edition

- **Unified Version (`epoch: 2`)**: `1.0.7` (*General Availability Patch*)
- **Previous Baseline**: `1.0.6` (`epoch: 2`)
- **Edition**: *Gemini · Antigravity Edition* · *Architected by Dimas Vidillah Christian*

## Summary of Improvements (`v1.0.7`)

1. **Windows Native System Tray Controller & WSL Keep-Alive (`scripts/install_windows_launcher.ps1`)**
   - Upgrades the Windows Native Launcher (`SOC Automation TUI.lnk` on Desktop and Start Menu) to deploy a portable **System Tray Controller** (`%LOCALAPPDATA%\SOCAutomation\soc-tray.ps1` + `soc-tray-launcher.vbs` launched silently through `wscript.exe`).
   - Maintains a hidden WSL2 keep-alive session (`sleep infinity` with 5-second auto-recovery) so closing the `soc-tui` terminal window with **`X`** no longer triggers WSL2 auto-shutdown or stops active shift workers (`SocMaster`, `blue`/`green`, `soc-playbook-miner`, and Web SIEM Console).
   - Provides single-instance mutex protection (double-clicking the tray icon or Desktop shortcut re-opens the TUI without duplicate tray icons) plus right-click controls: **Open SOC Automation TUI**, **Open Web SIEM Console (`127.0.0.1:8765`)**, **Start Automation Stack (Workers & Services)**, **Check Live Status**, **Exit Tray (Release WSL Keep-Alive)**, and **Stop Automation & Exit Tray (Graceful ALL)** with a 90-second drain timeout including `socctl.py dashboard stop`.
   - Fully parameterized via `-DistroName`, `-SocRoot`, and `-NoTray` (for direct `wt.exe -> wsl.exe -> soc-tui` shortcuts), with in-memory `.ico` loading to prevent file-locking errors during upgrades.

2. **Unified Version Parity, Docs & Full Regression Verification**
   - Synchronizes **`1.0.7`** across Runtime (`VERSION`, `RELEASE.json`, `version.py`, `playbook_engine.py`), Manager/TUI (`socctl.py`, `soc_control_tui.py`, `hubs.py`), the strictly read-only Web SIEM Console (`soc_viewer.py` + `viewer_static/`), and the Windows Native Launcher.
   - Verified via `py_compile -W error::SyntaxWarning`, the new `test_v107_windows_tray_launcher.py` suite (including live `powershell.exe -DryRun` validation), `test_v060_modular_tui_config_and_launcher.py`, `test_cli_tui_release_v5320.py`, `test_v105_jira_backfill_and_12_rules.py`, `test_v104_auto_playbook_miner_and_telegram_approval.py`, `release_qualification_gate.py`, and release package secret scans (`0` findings).
