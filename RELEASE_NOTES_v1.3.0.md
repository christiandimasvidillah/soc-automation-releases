# SOC Automation v1.3.0 — Observability & Release Engineering Hardening

## Highlights

- **Unified Regression Suite (`scripts/run_regression_suite.py` & `socctl.py verify`)**: Adds a stdlib-only test runner combining milestone regression suites (`fast`/`core`/`all`), `release_qualification_gate.py`, and `build_full_local_installer.py --scan-only` into a single JSON report, plus an optional `socctl.py deploy --verify` pre-deploy gate.
- **Gemini 404 Quarantine Observability (`scripts/soc_control_bot.py` & Web SIEM Console)**: Surfaces active preferred model and 24-hour Gemini 404 quarantine telemetry (count + remaining TTL) strictly read-only (`0-write`, CSP-clean) directly inside the Telegram Control Panel dashboard and the Web SIEM Console Health view.
- **3-Repo Release Orchestrator (`scripts/release_orchestrator.py`)**: Adds a stdlib-only orchestrator to build and security-scan all 3 release packages (`FULL-INSTALL`, `patch`, `manager-tui`), restore deployed patch archives from `updates/applied/` with `SHA256SUMS` validation, and audit mandatory 3-repository GitHub synchronization (`soc-automation-releases`, `soc-automation-docs`, `christiandimasvidillah`).
