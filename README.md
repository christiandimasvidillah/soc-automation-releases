# SOC Automation Releases

Official stable installer and incremental-update distribution for the **SOC Automation Platform** cybersecurity portfolio project.

> **Designed, built, and maintained by Dimas Vidillah Christian**

## Current Release Status

| Component | Current version | Status |
|---|---:|---|
| Runtime | v1.4.0 | General Availability / GA (*Gemini · Antigravity Edition* · `epoch: 2`) |
| Manager/TUI | v1.4.0 | Unified Manager/TUI & CLI (*Gemini · Antigravity Edition*) |
| Full Installer | v1.4.0 | Portable verified release (`SOC-Automation-v1.4.0-FULL-INSTALL.zip`) |
| Documentation | Indonesia + English | Synchronized for `v1.4.0` Minor Release on GitHub Pages |

## Download

- **Latest Release (v1.4.0):** https://github.com/christiandimasvidillah/soc-automation-releases/releases/latest
- **Tag v1.4.0:** https://github.com/christiandimasvidillah/soc-automation-releases/releases/tag/v1.4.0
- **Release Notes:** [RELEASE_NOTES_v1.4.0.md](RELEASE_NOTES_v1.4.0.md)
- **Previous Release (v1.1.0):** https://github.com/christiandimasvidillah/soc-automation-releases/releases/tag/v1.1.0
- **Previous Epoch 1 Stable (v5.33.3):** https://github.com/christiandimasvidillah/soc-automation-releases/releases/tag/v5.33.3
- **Documentation:** https://christiandimasvidillah.github.io/soc-automation-docs/

## v1.4.0 Highlights (*Gemini · Antigravity Edition · Epoch 2*)

- **Automated Shift Scheduler (`soc_automation/shift_scheduler.py` & `socctl.py schedule`)**: Stdlib-only CSV-driven shift scheduler (`shared/shift_schedule.csv`) supporting lead-in warm-up (`5m`), graceful drain (`15m`), `HARD_STOP` (`stop-all --disable-autostart`) or `SOFT_IDLE` (`mode idle`), strictly edge-triggered once per shift with `systemd --user` 1-minute timer (`soc-shift-scheduler.timer`).
- **Decoupled Post-Shift Automation Hook**: Executes an optional user-configured local script once per finished shift (`+20m` delay) with standardized shift environment variables (`SOC_SHIFT_START`, `SOC_SHIFT_END`, `SOC_SHIFT_LABEL`).
- **Read-Only Schedule Observability**: Exposes `/api/schedule`, adds a `Shift Scheduler` card to the Web SIEM Console Health view, and displays shift status in the Telegram Control Panel (`soc-control-bot`).
- **Unified Regression Gate (`scripts/run_regression_suite.py` & `socctl.py verify`)**: Stdlib-only runner combining milestone regression suites (`fast`/`core`/`all`), `release_qualification_gate.py`, and `--scan-only` secret scanning, plus `socctl.py deploy --verify`.
- **Gemini 404 Quarantine Observability (`soc-control-bot` & Web SIEM Console)**: Strictly read-only (`0-write`, CSP-clean) active model and 24-hour 404 quarantine visibility (count + remaining TTL) in both Telegram Control Panel and Web SIEM Console Health view.
- **3-Repo Release Orchestrator (`scripts/release_orchestrator.py`)**: Automates 3-archive builds, `--scan-package` security scans, `updates/applied/` patch restoration with `SHA256SUMS` verification, and mandatory 3-repo GitHub sync audits.
- **24-Hour Auto-Quarantine for Gemini 404 Models (`gemini_manager.py`, `ai_health.py`, `operational_alerts.py`)**: Models returning `404` / `NOT_FOUND` are automatically quarantined for 24 hours (`86400` seconds) in `<SOC_ROOT>/shared/gemini_model_quarantine.json` (atomic `chmod 0600`), excluded from `_discover_models()` and `_ordered_usable_models()` until automatic expiry, surfaced in `ai_health.snapshot(..., read_only=True)` with strictly zero disk writes, and accompanied by 1x sanitized operational alert (`GEMINI_MODEL_QUARANTINED_404`, `dedupe_seconds=86400`) per model per 24h window.
- **Unified Strict Assignee Guard — Option A (`jira_client.py`, `worker_manager.py`, `autofp_service.py`)**: Extracts shared `is_owned_by_other_analyst` and `is_assignee_takeover_allowed` helpers and enforces the assignee guard before `disposition_statuses` in `worker_manager.py` as well as in `autofp_service.poll_once()` (`fields=['key', 'status', 'assignee']`), preventing accidental takeover of another analyst's tickets across Intake, Disposition (`False Incident`, `False Positive`, `Valid Threat`, `Valid Incident`), and Auto-FP (`Waiting`) paths whenever `jira_assignee_takeover=OFF`.

## v1.1.0 Highlights (*Gemini · Antigravity Edition · Epoch 2*)

- **Assignee Takeover Toggle & 2-Layer Analyst Guard (`jira_assignee_takeover`)**: Adds the `jira_assignee_takeover` feature flag (default `OFF`) to `feature_control.py` with a 2-layer race-safe guard in `worker_manager.py` and `jira_client.py` so Jira tickets already assigned to another analyst are skipped automatically unless explicitly enabled via TUI or Telegram.
- **Unified Shift Auto-Start Lifecycle (`stack_control.py` & `start_all_services.py`)**: Aligns `Start All` and `Restart All` across TUI, `socctl` CLI, and Telegram Control Panel to enable `systemd --user` auto-start (`ALL_ENABLED`), while `Stop All` disables auto-start (`ALL_DISABLED`) for clean Off-Shift posture.
- **Telegram Control Panel & Exception-Only Watchdog v3.3 (`scripts/soc_control_bot.py`)**: Consolidates the Telegram remote control bot into the main codebase with a mobile-friendly `4 × 2` button layout, live `Takeover: ON/OFF` toggle, direct `socctl.py stack` execution, `httpx` secret-log redaction, and `systemd`-state-aware Watchdog alerts (silent during `OFF_SHIFT`, single alert on crash/OOM).
- **Gemini Fallback Rotation Hygiene (`config.py` & `gemini_manager.py`)**: Removes retired `gemini-4-argon` (`404 NOT_FOUND`) from the active rotation list so all 18 fallback models remain `AVAILABLE`.

## v1.0.9 (GA Patch) Highlights (*Gemini · Antigravity Edition · Epoch 2*)

- **Stack Health Watchdog, Read-Only Web Stack Telemetry & TUI Polish (`v1.0.9`)**: Adds `soc_automation/stack_watchdog.py` (`socctl.py stack watchdog` + TUI Hub 2) with Off-Shift suppression and sanitized `TELEGRAM_TOPIC_OPS_HEALTH` alerts, surfaces read-only `stack_control` telemetry in Web SIEM Console (`/api/stack` & Health summary card, CSP-clean), fixes TUI row-2 subtitle overlap, and adds unified stdlib regression gate + single-command release orchestrator.

- **Unified Stack Control & Hardened WSL2 Keep-Alive (`v1.0.9`)**: Adds `socctl.py stack` and the Hub 2 **Unified Stack Control** TUI submenu (`Status/Start/Stop/Restart/Enable/Disable ALL`, 1-click **Off-Shift Shutdown**, single-service control, and `sync-units`), upgrades `soc-master` & `soc-viewer` to native `systemd --user`, and hardens `install_windows_launcher.ps1` with `--exec /usr/bin/sleep infinity`, default-distro fallback, `tray.log`, and an Off-Shift tray menu.

- **Autonomous 100% Non-AI Playbook Miner (`soc-playbook-miner.service`)**: Runs scheduled 30-minute pattern discovery (`PLAYBOOK_MINER_INTERVAL_SECONDS=1800`) over strictly sanitized Zone B archives and read-only (`?mode=ro`) SQLite disposition databases, enforcing a 5-layer fail-closed adversarial gate (`>= 10` confirmed FPs, `0` Valid Incident conflicts at both ticket level and HAR rule level, `0` collateral blocker vetoes, and strict process/file/registry/network anchor locks) while queuing approved candidates strictly as inactive `PENDING_APPROVAL` entries (`enabled: false`).
- **100% Interactive Telegram Playbook Approval (`telegram_approval.py`)**: Dispatches sanitized candidate cards (`< 4096` chars, batch-paced) to `TELEGRAM_TOPIC_AUTO_CLOSE` (or optional `TELEGRAM_TOPIC_PLAYBOOK_APPROVAL`) with inline **Aktifkan** (atomic activation + `0600` backup), **Ulas Lagi** (`REVIEW` state + escalated sample threshold), and **Tolak** (`REJECTED` + permanent suppression in `shared/playbook_approval.sqlite3` `0600`), guarded by fail-closed `TELEGRAM_APPROVER_USER_IDS` verification, SHA-256 anti-replay nonces, single-poller `flock`, webhook checks, and transient `HTTP 409` backoff.
- **Unified Runtime, Manager/TUI, CLI & Web Console Telemetry**: Aligns `1.0.9` across Runtime, `socctl.py`, `soc_control_tui.py`, and the strictly read-only Web SIEM Console (`127.0.0.1:8765`), adding `socctl.py playbook {auto-mine,approval-status,send-pending,unsuppress}` and `PENDING_APPROVAL`/`REVIEW`/`REJECTED` counters.

## v1.0.3 (GA Patch) Highlights (*Gemini · Antigravity Edition · Epoch 2*)

- **Live Ticket Processing Queue Hygiene & Dead-PID Guard (`soc_viewer.py`)**: Filters terminal statuses (`COMPLETED`, `DISMISSED`, `FAILED`, `ERROR`, `BLOCKED`, `RETRY_WAIT`, `SIEM_RETRY_WAIT`, `SIEM_RETRY_EXHAUSTED`), terminal reconciliation stages (`HUMAN_RECONCILE_RETRY_WAIT`, etc.) past a 30s grace window, and dead-PID records (`pid >= 2`, age > 60s) in strict read-only (`0-write`) mode, while preserving 30-day `FAILED` audit history.
- **Reconciler Event Emission Fix (`human_analysis_reconciler.py`)**: Fixes `emit_ticket_event(root, ...)` argument forwarding to `TicketEventRecorder(Path(root) / "shared").emit(...)` so completed reconciliations reliably overwrite stale live-state records.
- **Separated Live-State vs 30-Day Audit Retention & Strict CSP**: Promptly evicts stale terminal/failed entries from `ticket_live_state.json` without affecting 30-day `FAILED` audit records in `ticket_events.jsonl`, and removes all inline `style=` attributes from `viewer_static/index.html`.

## v1.0.2 (GA Patch) Highlights (*Gemini · Antigravity Edition · Epoch 2*)

- **19-Model Gemini Fallback Rotation & Thread-Safe Model Tracking**: Expands default Gemini text-analysis fallback rotation to 19 active models with `threading.local()` attribution (`get_last_thread_model_used()`) for concurrent workers.
- **Model-Labeled Telegram Notifications**: Displays the exact Gemini model that analyzed each ticket (`AI Analysis (Gemini) · <model>`) alongside `Playbook (Non-AI)` and `Shared Allowlist (Non-AI)` source labels.
- **Web SIEM Console Per-Model Output Analytics (`/api/ai-models`)**: Adds a read-only `/api/ai-models` endpoint and an interactive **Gemini Model Output Analytics** panel (model dropdown, KPI tiles, SVG charts, and per-model alert table) on the **Overview** tab.
- **Diagnostic Log Inspector Hardening**: Fixes false `ERROR` classification on normal sanitization categories (`EXCEPTION_ID`, `EXCEPTION_LIST_ID`) in `soc_automation/tui/inspector.py`.

## v1.0.0 (General Availability) Highlights (*Gemini · Antigravity Edition · Epoch 2*)

- **Unified Epoch 2 Versioning (`v1.0.0` GA)**: Unifies Runtime, Manager/TUI, and `socctl.py` under one SemVer (`epoch: 2`) with modular `soc_automation/` domain subpackages and atomic cross-epoch upgrade/rollback compatibility with `v5.33.3`.
- **Ground-Up SIEM Security Operations Console (`127.0.0.1:8765`, Pure Read-Only)**: Full-viewport obsidian dark console with 6-view collapsible left rail, KQL/Time bar, 12-column SVG charts, paginated sortable tables, Right Flyout Inspector, strict `read_only=True` (`0` bytes / `0` `.tmp` files written to `SOC_ROOT`), local-first `viewer_static` asset resolution, and `Console v1.0.9 | Runtime ...` footer identity (local Docs Viewer retired in favor of GitHub Pages `soc-automation-docs`).
- **Anti-Lag Split-Pane 7-Hub TUI (`soc_automation/tui/`)**: Achieves `<10 ms` keypress frame latency (`7.5s` TTL cache + `erase()/noutrefresh()/doupdate()`), includes All-in-One `.env` Safe Config Center (`0600`) with live *Test Connection*, stdlib `.env` fallback without `python-dotenv`, Plain-Text `[T]` & Sanitized Copy `[C]` Inspector, Storage Lifecycle pruning, and `scripts/install_windows_launcher.ps1`.
- **Zero-Standing-Raw 3-Zone Security Vault & Deterministic Playbooks**: Enforces `Zone A` (`0700`/`0600`, `O_EXCL|O_NOFOLLOW`, `0s` `try/finally` wipe + `300s` orphan sweep), `Zone A-Q` (`24h` privacy quarantine), `Zone B` (`sanitized/`), and `Zone C` (`events/*.jsonl`), alongside the 100% Non-AI Deterministic Playbook Pattern Miner (`pattern_miner.py`), Telegram 4-Topics routing (`TELEGRAM_TOPIC_*`), and fail-closed privacy & `_classify_fp_decision()` gates.
- **Verified Clean-Install & Upgrade Sandbox**: Passed automated `test_v100_ga_clean_install_and_upgrade.py` and clean-install verification on `Ubuntu-26.04-SOC-Test`.

## Verified Checksums (v1.4.0)

```text
f0c41890d0ee6844a3f6e6565bd666da9fadcc7752437823c513544a3f9922c0  SOC-Automation-v1.4.0-FULL-INSTALL.zip
0c2a253fdb6da94706c2494761f9c3485a72f3f1aed4d9ccc172add1c58bc386  soc-automation-patch-v1.4.0.zip
52e2e747894983348b77fa75859c0cc2ba12734cae686257938c03551084a85b  soc-automation-manager-tui-v1.4.0.zip
```

## Which Package Should I Use?

### New installation

Use `SOC-Automation-v1.4.0-FULL-INSTALL.zip`. Supports both the default installation root (`~/SOC-Automation`) and any custom `--root` directory.

### Existing v5.31.6+ (`epoch: 1`) or v0.x (`epoch: 2`) installation

Apply `soc-automation-patch-v1.4.0.zip` via TUI `[7]` Update Manager / `deploy_manager.py`, and apply `soc-automation-manager-tui-v1.4.0.zip` via:

```text
TUI
→ [7] Release, Backup, Storage Lifecycle & Launcher
→ Apply Manager/TUI update from path
```

## What the Full Installer Contains

- Runtime release files (`v1.4.0` · `epoch: 2`)
- Manager/TUI control plane (`v1.4.0 · Gemini · Antigravity Edition`)
- Root-aware `soc-tui` launcher
- Versioned release layout and atomic `current` symlink
- Python virtual-environment bootstrap (with stdlib fallback for `socctl.py` and `soc_control_tui.py`)
- Bilingual documentation payload (`docs/id/` & `docs/en/`)
- Pure read-only local SIEM Security Operations Console (`127.0.0.1:8765`; documentation is hosted on GitHub Pages `soc-automation-docs`)
- Tests and release-validation metadata

The package does **not** include production credentials, raw SIEM evidence, production databases, audit logs, private keys, or persistent production state.

## Portable Installation

Default root:

```bash
python3 install.py
~/SOC-Automation/manager/soc-tui
```

Custom root:

```bash
python3 install.py --root "$HOME/SOC-Automation-Custom-Test"
~/SOC-Automation-Custom-Test/manager/soc-tui
```

Launcher root resolution order:

1. Explicit `--root`
2. `SOC_AUTOMATION_ROOT`
3. `.installation-root`
4. Launcher location

The curses TUI must be launched directly from an interactive terminal. Pipes and output redirection may cause `cbreak()`/`nocbreak()` errors.

## Release Security Gates

Every published installer must pass:

- release qualification gate (`release_qualification_gate.py`);
- explicit active-file allowlisting;
- fixture-aware secret scanning (`0` findings);
- backup and obsolete-source exclusion;
- production-state exclusion;
- generated installer compilation;
- installed Manager/TUI compilation;
- custom-root installation simulation;
- extracted installer compilation;
- internal `SHA256SUMS` verification;
- manifest integrity;
- ZIP integrity.

## Release Policy

- Never commit binary `.zip` archives into the Git working tree; attach binaries as GitHub Release assets.
- Never replace a published asset with different content under the same name.
- Keep historical releases available.
- Mark only the newest validated Full Installer as **Latest**.
- Publish Indonesian and English documentation with every update.

## Public Portfolio Boundary

This repository is intentionally limited to sanitized release distribution and public-safe metadata. Development workspaces, production configuration, internal endpoints, operational allowlists, raw evidence, databases, logs, and backups remain outside this repository.

## Documentation

Complete operational documentation:

https://christiandimasvidillah.github.io/soc-automation-docs/
