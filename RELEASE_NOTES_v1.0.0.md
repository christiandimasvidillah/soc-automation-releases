# SOC Automation v1.0.0 (General Availability) Release Notes · Gemini · Antigravity Edition

- **Unified Version (`epoch: 2`)**: `1.0.0` (*General Availability / GA*)
- **Edition**: `Gemini · Antigravity Edition`
- **Architect**: `Dimas Vidillah Christian`
- **Official Documentation**: https://christiandimasvidillah.github.io/soc-automation-docs/
- **Production Baseline Status**: Verified clean-install and cross-epoch upgrade on `Ubuntu-26.04-SOC-Test` (`PASS`); promoted to public **General Availability (`Latest`)** while keeping `/home/soc/SOC-Automation` untouched and preserving atomic rollback compatibility with `v5.33.3`.

---

## Final GA Refinements (`v1.0.0`)

1. **Local-First `viewer_static` Resolution in `soc_viewer.py`**:
   - Reversed the `viewer_static` directory lookup order in `resolve_viewer_static_dir()` and `soc_viewer.main()` to ALWAYS prioritize `Path(__file__).resolve().parent / "viewer_static"` first, falling back to `SOC_ROOT/current/viewer_static` only when the local `viewer_static` directory is absent. This prevents older release UI assets from loading when running a newer viewer binary against an older `SOC_ROOT`.
2. **Consistent Web SIEM Console Footer Identity**:
   - Updated the left navigation rail footer label across `viewer_static/index.html` and `viewer_static/app.js` from `TUI v...` to **`Console v1.0.0 | Runtime ...`** (backed by `console_version` in `/api/overview`) to match the Web SIEM Security Operations Console context, while the curses terminal interface continues displaying `TUI v1.0.0 | Runtime ...`.
3. **Automated Clean-Install & Upgrade Sandbox Verification (`test_v100_ga_clean_install_and_upgrade.py`)**:
   - Verifies local-first `static_dir` precedence over stale `SOC_ROOT/current/viewer_static`, clean-install layout via `SOC-Automation-v1.0.0-FULL-INSTALL.zip`, cross-epoch upgrade from `v5.33.3` to `v1.0.0`, `0600` `.env` permissions, direct import and execution of `socctl.py` and `soc_control_tui.py` via `/usr/bin/python3` without a virtual environment, and zero disk writes across all `soc_viewer.py` `GET` endpoints.

---

## Complete Architectural Journey (`v0.0.1` -> `v1.0.0` GA)

- **`v0.0.1` — Epoch 2 Foundation**: Unified Runtime, Manager/TUI, and `socctl.py` under one semantic version (`epoch: 2`), modularized `soc_automation/` into 12 domain subpackages, eliminated 100% of duplicate `manager/` vs `release/` files alongside legacy clutter, introduced `packaging/prune_dist.py`, and enabled seamless cross-epoch upgrades and rollbacks (`5.33.3` <-> `0.x`/`1.0.0`).
- **`v0.2.0` — Zero-Standing-Raw 3-Zone Security Vault**: Enforced 3-zone isolation (`Zone A` `shared/staging/raw_siem/`, `0700`/`0600`, `O_EXCL|O_NOFOLLOW`, `0s` `try/finally` wipe + `300s` orphan crash sweep; `Zone A-Q` `24h` privacy quarantine; `Zone B` `sanitized/` + `safe_intake_signals`; `Zone C` `events/*.jsonl`), permanently retiring plaintext `hash_audit_*.csv` logs.
- **`v0.4.0` — Public Hygiene & Brand Scrub Gate**: Permanently retired the local runtime Docs Viewer (`soc_docs_server.py` / `docs_static/` / port `8766`), consolidated documentation on GitHub Pages (`soc-automation-docs`), enforced fail-closed `.env` lookups for organization identifiers without hardcoded fallbacks, standardized test fixtures on RFC 2606 synthetic domains (`corp.example.invalid`), migrated default `tmux` supervision to `soc-antigravity`, and modularized `cloud_collab_allowlist`.
- **`v0.6.0` — Modular 7-Hub TUI, Config Center & Windows Native Launcher**: Decomposed the TUI into 7 modular hubs under `soc_automation/tui/` with a *Persistent Telemetry Header Bar*, **All-in-One `.env` Safe Config Center (`0600`)** + live *Test Connection*, *Error/Warning/Failed Inspector* (`[T]` Plain-Text & `[C]` Sanitized Copy via `clip.exe`), *Storage Lifecycle* pruning, and `scripts/install_windows_launcher.ps1`.
- **`v0.8.0` — Anti-Lag Split-Pane TUI, 100% Non-AI Playbooks & Telegram 4-Topics**: Achieved `<10 ms` keypress frame latency via `7.5s` TTL caching (`[R]` refresh) + `erase()/noutrefresh()/doupdate()`, added stdlib `.env` fallback without `python-dotenv`, delivered the **100% Non-AI Deterministic Playbook Pattern Miner (`pattern_miner.py`)**, and verified **Telegram 4-Topics** (`TELEGRAM_TOPIC_*`).
- **`v0.9.0` -> `v1.0.0` GA — Ground-Up SIEM Console & Pure Read-Only Viewer**: Rebuilt the local SIEM Security Operations Console from scratch (`127.0.0.1:8765`, full-viewport obsidian dark shell, 6-view collapsible left rail, KQL/Time bar, 12-column SVG charts, paginated sortable tables, Right Flyout Inspector), enforced strict `read_only=True` (`0` bytes / `0` `.tmp` files written to `SOC_ROOT`), prioritized local `viewer_static` assets, standardized `Console v1.0.0 | Runtime ...`, and achieved a 100% passing test and sandbox verification suite.

---

## Upgrade Guide from `v5.33.3` (`epoch: 1`) to `v1.0.0` (`epoch: 2`)

1. **Verify Package Checksums**: Download `soc-automation-patch-v1.0.0.zip`, `soc-automation-manager-tui-v1.0.0.zip`, and their `.sha256` sidecars, then verify digests with `sha256sum -c`.
2. **Confirm Safe State**: Ensure `in_flight == 0` (either via `IDLE_NON_MUTATING` mode while online or cleanly stopped services). Persistent state (`shared/.env` `0600`, `shared/audit_logs/`, `shared/ticket_locks.sqlite3`, `shared/control/`) is never overwritten.
3. **Apply Runtime Patch (`epoch: 1 -> 2`)**:
   - Use TUI (`[7] Release, Backup, Storage Lifecycle & Launcher` -> `Dry-run` then `Deploy`), **or**
   - CLI: `python3 manager/deploy_manager.py --root ~/SOC-Automation deploy --package updates/incoming/soc-automation-patch-v1.0.0.zip --timeout 300` (or `local_release_manager.py apply`). The transition proceeds atomically without `--force` and writes a `0600` pre-deploy backup in `shared/backups/`.
4. **Update Manager/TUI**: Apply `soc-automation-manager-tui-v1.0.0.zip` to update `socctl.py`, `soc_control_tui.py`, and `soc-tui` to `1.0.0`.
5. **Post-Upgrade Verification & Rollback**: Check `python3 manager/socctl.py --root ~/SOC-Automation status` (`Version: 1.0.0`, `epoch: 2`), `privacy status` (`CLEAN`), and `dashboard start`. Instant atomic rollback to `5.33.3` remains supported via `rollback --to 5.33.3`.

---

## Security & Fail-Closed Verification Summary

- **Fail-Closed Privacy & Decision Gates Intact**: `PrivacyManager`, `sanitize_ai_output()`, `STATUS_ASSIGNEE_CONFIRMED`, and `_classify_fp_decision()` remain strictly enforced. On `MANUAL REVIEW REQUIRED`, the Jira `Analysis Result` custom field is never written or updated (the ticket stays in `Waiting for User Confirmation`, with sanitized Telegram notification only).
- **Zero-Write & Loopback Lock Viewer**: `soc_viewer.py` binds exclusively to `127.0.0.1:8765`, rejects HTTP mutations (`405`), and writes zero bytes to `SOC_ROOT` across every `GET` endpoint.
- **Qualification & Secret Scans**: Passes `py_compile` across all `.py` modules, 100% of unit and regression tests (`0` failures), `release_qualification_gate.py` (`PASS`), and source + package secret scans (`0` findings).
