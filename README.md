# SOC Automation Releases

Official stable installer and incremental-update distribution for the **SOC Automation Platform** cybersecurity portfolio project.

> **Designed, built, and maintained by Dimas Vidillah Christian**

## Current Release Status

| Component | Current version | Status |
|---|---:|---|
| Runtime | v5.33.3 | Stable (*Gemini · Antigravity Upgrade*) |
| Manager/TUI | v1.32.3 | Stable cumulative update (*Gemini · Antigravity*) |
| Full Installer | v5.33.3 | Portable verified release (`SOC-Automation-v5.33.3-FULL-INSTALL.zip`) |
| Documentation | Indonesia + English | Synchronized for v5.33.3 / TUI v1.32.3 |

## Download

- **Latest Release (v5.33.3):** https://github.com/christiandimasvidillah/soc-automation-releases/releases/latest
- **Tag v5.33.3:** https://github.com/christiandimasvidillah/soc-automation-releases/releases/tag/v5.33.3
- **Next-Gen Pre-release (v0.6.0 · Epoch 2 · Gemini · Antigravity Edition):** https://github.com/christiandimasvidillah/soc-automation-releases/releases/tag/v0.6.0
- **Documentation:** https://christiandimasvidillah.github.io/soc-automation-docs/

## Next-Gen Preview: v0.6.0 · Gemini · Antigravity Edition (Pre-release · Epoch 2)

> **Note:** `v5.33.3` remains the recommended **Latest** stable production release until `v1.0.0` General Availability. `v0.0.1`–`v0.9.x` are published as verified **Pre-releases** on the `epoch: 2` line.

- **Modular 7-Hub Antigravity TUI (`soc_automation/tui/`) & Persistent Telemetry Header (`v0.6.0`)**: Refactored monolithic `soc_control_tui.py` into focused modules (`theme.py`, `header_bar.py`, `config_center.py`, `inspector.py`, `storage_lifecycle.py`, `hubs.py`, `app.py`) with a thin compatible entrypoint, 3-line Persistent Telemetry Header Bar, and 7 non-overlapping functional hubs.
- **All-in-One Configuration Center (`0600`) & 4 Telegram Forum Topics (`v0.6.0`)**: Unified `.env` editor (`JIRA_*`, `SIEM_*`, `GEMINI_API_KEY`, `TELEGRAM_*` including 4 `TELEGRAM_TOPIC_*` thread IDs, `RAW_QUARANTINE_TTL_HOURS`, storage retention) using masked `getpass` prompts, atomic `0600` persistence, and live **Test Connection** checks.
- **Error/Warning/Failed Inspector & 1-Click Sanitized Copy (`[T]` / `[C]`)**: Border-free Plain-Text viewer toggle (`[T]`) plus `[C]` Troubleshooting Bundle copy scrubbed through privacy sanitization before calling Windows `clip.exe` (with `0600` fallback file).
- **Storage Lifecycle & Windows Native Launcher (`v0.6.0`)**: Automated pruning (`MAX_BACKUP_ARCHIVES=5`, `.before-*` > 7d), `.jsonl.gz` compression, SQLite `incremental_vacuum`, `scripts/install_windows_launcher.ps1` (`wt.exe -> wsl.exe -> soc-tui` with custom `.ico`), and `[W]` Web Dashboard (`127.0.0.1:8765`) launcher.
- **Verified Pre-release Checksums (`v0.6.0`)**:
  - `ec502e5c32b6bc7a99d15b73501fce437ddaf51bee2beced09e239bcd3910ac8  SOC-Automation-v0.6.0-FULL-INSTALL.zip`
  - `16575259023439c439a1b4255bf369143503c1a6a254d080e2a13b1867b4d494  soc-automation-patch-v0.6.0.zip`
  - `a32135f3a473ff70c2240093d91f8ab9f76f5a19184e2733124945129c0639e3  soc-automation-manager-tui-v0.6.0.zip`

## v5.33.3 | TUI v1.32.3 Highlights (*Gemini · Antigravity Patch*)

- **Idle / Non-Mutating Mode (`IDLE_NON_MUTATING` in `feature_control.py`, `socctl.py mode`, & TUI `[F]`)**: Keeps `SocMaster` and `Blue`/`Green` workers online and `healthy`/`ready` for live diagnostics and hot-reload while silencing all mutations across Jira tickets, SIEM alerts, Telegram notifications, `playbook_engine`, `autofp`, and `reconcile` (with one-step `resume` back to the prior active profile).
- **Offline / Stopped-Safe Deploy Mode (`deploy_manager.py`, `socctl.py deploy`)**: Supports atomic `0600`-backed runtime and Manager/TUI upgrades when services are cleanly stopped (`py_compile` + atomic `current` switch + automatic offline rollback without starting services) while preserving strict `in_flight == 0` protection and supervised graceful worker restarts when running.
- **Reasoning-Aware Live Gemini Readiness Probe (`gemini_key_manager.py`)**: Allocates `max_output_tokens=1024` with a `60s` timeout and minimal `thinking_config` (`LOW` / `MINIMAL`) for reasoning-class models (`gemini-4-*`, `gemini-3.1-pro-preview`, `gemini-pro-latest`) during `socctl.py gemini probe --generate`, preventing hidden thinking tokens from exhausting the output budget so healthy reasoning models accurately report `READY` instead of `EMPTY_RESPONSE` (never retrying `429`/`503`/`404`/`401` states).
- **Safe Hidden-Input `GEMINI_API_KEY` Rotation (`socctl.py gemini set-key`)**: Hidden `getpass`/`--stdin` input, strict format validation & optional fail-closed live `--verify`, atomic `0600` `shared/.env` persistence (`fcntl.flock` + `fsync` + `os.replace`), immediate `resolve_live_gemini_api_key()` hot-reload, and 12-hex SHA-256 fingerprint-only audit logs (`secrets_disclosed: false`).
- **Manager/TUI v1.32.3 (`Gemini · Antigravity`)**: Aligns **Gemini API & Model Center** (`[F] Feature Control Center` and `[6] Diagnostics`) and `[P] Playbook Engine Center` with full custom-root portability and all 7 Safe Full Installer gates.

## Verified Checksums (v5.33.3)

```text
7c97f77aadbecc1619db5b5e42ab07391fc7b845a5d1b8cb98f96ab97d180190  SOC-Automation-v5.33.3-FULL-INSTALL.zip
88cf493da8dba1fbbf379887d14105316e9a51f30e1450eb1fa63ca17f527fbf  soc-automation-patch-v5.33.3.zip
ef232c2800e8f9c27404514fcb4c2428a70024c8bc3ea58de1da55e62dd874f5  soc-automation-manager-tui-v1.32.3.zip
```

## Which Package Should I Use?

### New installation

Use `SOC-Automation-v5.33.3-FULL-INSTALL.zip`. Supports both the default installation root (`~/SOC-Automation`) and any custom `--root` directory.

### Existing v5.31.6+ installation

Apply `soc-automation-patch-v5.33.3.zip` via TUI Update Manager / `deploy_manager.py`, and apply `soc-automation-manager-tui-v1.32.3.zip` via:

```text
TUI
→ Update Manager
→ Apply Manager/TUI update from path
```

## What the Full Installer Contains

- Runtime release files (`v5.33.3`)
- Manager/TUI control plane (`v1.32.3 · Gemini · Antigravity`)
- Root-aware `soc-tui` launcher
- Versioned release layout and atomic `current` symlink
- Python virtual-environment bootstrap
- Bilingual documentation payload (`docs/id/` & `docs/en/`)
- Status and Documentation viewers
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
