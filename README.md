# SOC Automation Releases

Official stable installer and incremental-update distribution for the **SOC Automation Platform** cybersecurity portfolio project.

> **Designed, built, and maintained by Dimas Vidillah Christian**

## Current Release Status

| Component | Current version | Status |
|---|---:|---|
| Runtime | v1.0.2 | General Availability / GA (*Gemini · Antigravity Edition* · `epoch: 2`) |
| Manager/TUI | v1.0.2 | Unified Manager/TUI & CLI (*Gemini · Antigravity Edition*) |
| Full Installer | v1.0.2 | Portable verified release (`SOC-Automation-v1.0.2-FULL-INSTALL.zip`) |
| Documentation | Indonesia + English | Synchronized for `v1.0.2` GA Patch on GitHub Pages |

## Download

- **Latest Release (v1.0.2 GA Patch):** https://github.com/christiandimasvidillah/soc-automation-releases/releases/latest
- **Tag v1.0.2:** https://github.com/christiandimasvidillah/soc-automation-releases/releases/tag/v1.0.2
- **Release Notes:** [RELEASE_NOTES_v1.0.2.md](RELEASE_NOTES_v1.0.2.md)
- **Previous Epoch 1 Stable (v5.33.3):** https://github.com/christiandimasvidillah/soc-automation-releases/releases/tag/v5.33.3
- **Documentation:** https://christiandimasvidillah.github.io/soc-automation-docs/

## v1.0.2 (GA Patch) Highlights (*Gemini · Antigravity Edition · Epoch 2*)

- **19-Model Gemini Fallback Rotation & Thread-Safe Model Tracking**: Expands default Gemini text-analysis fallback rotation to 19 active models with `threading.local()` attribution (`get_last_thread_model_used()`) for concurrent workers.
- **Model-Labeled Telegram Notifications**: Displays the exact Gemini model that analyzed each ticket (`AI Analysis (Gemini) · <model>`) alongside `Playbook (Non-AI)` and `Shared Allowlist (Non-AI)` source labels.
- **Web SIEM Console Per-Model Output Analytics (`/api/ai-models`)**: Adds a read-only `/api/ai-models` endpoint and an interactive **Gemini Model Output Analytics** panel (model dropdown, KPI tiles, SVG charts, and per-model alert table) on the **Overview** tab.
- **Diagnostic Log Inspector Hardening**: Fixes false `ERROR` classification on normal sanitization categories (`EXCEPTION_ID`, `EXCEPTION_LIST_ID`) in `soc_automation/tui/inspector.py`.

## v1.0.0 (General Availability) Highlights (*Gemini · Antigravity Edition · Epoch 2*)

- **Unified Epoch 2 Versioning (`v1.0.0` GA)**: Unifies Runtime, Manager/TUI, and `socctl.py` under one SemVer (`epoch: 2`) with modular `soc_automation/` domain subpackages and atomic cross-epoch upgrade/rollback compatibility with `v5.33.3`.
- **Ground-Up SIEM Security Operations Console (`127.0.0.1:8765`, Pure Read-Only)**: Full-viewport obsidian dark console with 6-view collapsible left rail, KQL/Time bar, 12-column SVG charts, paginated sortable tables, Right Flyout Inspector, strict `read_only=True` (`0` bytes / `0` `.tmp` files written to `SOC_ROOT`), local-first `viewer_static` asset resolution, and `Console v1.0.2 | Runtime ...` footer identity (local Docs Viewer retired in favor of GitHub Pages `soc-automation-docs`).
- **Anti-Lag Split-Pane 7-Hub TUI (`soc_automation/tui/`)**: Achieves `<10 ms` keypress frame latency (`7.5s` TTL cache + `erase()/noutrefresh()/doupdate()`), includes All-in-One `.env` Safe Config Center (`0600`) with live *Test Connection*, stdlib `.env` fallback without `python-dotenv`, Plain-Text `[T]` & Sanitized Copy `[C]` Inspector, Storage Lifecycle pruning, and `scripts/install_windows_launcher.ps1`.
- **Zero-Standing-Raw 3-Zone Security Vault & Deterministic Playbooks**: Enforces `Zone A` (`0700`/`0600`, `O_EXCL|O_NOFOLLOW`, `0s` `try/finally` wipe + `300s` orphan sweep), `Zone A-Q` (`24h` privacy quarantine), `Zone B` (`sanitized/`), and `Zone C` (`events/*.jsonl`), alongside the 100% Non-AI Deterministic Playbook Pattern Miner (`pattern_miner.py`), Telegram 4-Topics routing (`TELEGRAM_TOPIC_*`), and fail-closed privacy & `_classify_fp_decision()` gates.
- **Verified Clean-Install & Upgrade Sandbox**: Passed automated `test_v100_ga_clean_install_and_upgrade.py` and clean-install verification on `Ubuntu-26.04-SOC-Test`.

## Verified Checksums (v1.0.2)

```text
81f90d6f2cebe187e0b949c63e3ad13f2130646842dc5e4a18ae7f6dc82230eb  SOC-Automation-v1.0.2-FULL-INSTALL.zip
931ef7260c01bdac67bf2c6cb321b6d323bf13055a6bfeabd971bf682ad9a17b  soc-automation-patch-v1.0.2.zip
ce64e385e50fa0444030298e8051723b3b0911d9d989020f5f03bec1e4ad1632  soc-automation-manager-tui-v1.0.2.zip
```

## Which Package Should I Use?

### New installation

Use `SOC-Automation-v1.0.2-FULL-INSTALL.zip`. Supports both the default installation root (`~/SOC-Automation`) and any custom `--root` directory.

### Existing v5.31.6+ (`epoch: 1`) or v0.x (`epoch: 2`) installation

Apply `soc-automation-patch-v1.0.2.zip` via TUI `[7]` Update Manager / `deploy_manager.py`, and apply `soc-automation-manager-tui-v1.0.2.zip` via:

```text
TUI
→ [7] Release, Backup, Storage Lifecycle & Launcher
→ Apply Manager/TUI update from path
```

## What the Full Installer Contains

- Runtime release files (`v1.0.2` · `epoch: 2`)
- Manager/TUI control plane (`v1.0.2 · Gemini · Antigravity Edition`)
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
