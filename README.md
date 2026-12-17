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
- **Previous Release (v1.3.0):** https://github.com/christiandimasvidillah/soc-automation-releases/releases/tag/v1.3.0
- **Previous Epoch 1 Stable (v5.33.3):** https://github.com/christiandimasvidillah/soc-automation-releases/releases/tag/v5.33.3
- **Documentation:** https://christiandimasvidillah.github.io/soc-automation-docs/

## v1.4.0 Highlights (*Gemini · Antigravity Edition · Epoch 2*)

- **Automated Shift Scheduler (`soc_automation/shift_scheduler.py` & `socctl.py schedule`)**: Stdlib-only CSV-driven shift scheduler (`shared/shift_schedule.csv`) supporting lead-in warm-up (`5m`), graceful drain (`15m`), `HARD_STOP` (`stop-all --disable-autostart`) or `SOFT_IDLE` (`mode idle`), strictly edge-triggered once per shift with `systemd --user` 1-minute timer (`soc-shift-scheduler.timer`).
- **Decoupled Post-Shift Automation Hook**: Executes an optional user-configured local script once per finished shift (`+20m` delay) with standardized shift environment variables (`SOC_SHIFT_START`, `SOC_SHIFT_END`, `SOC_SHIFT_LABEL`).
- **Read-Only Schedule Observability**: Exposes `/api/schedule`, adds a `Shift Scheduler` card to the Web SIEM Console Health view, and displays shift status in the Telegram Control Panel (`soc-control-bot`).

> **Previous Release Highlights & Full Changelog:**  
> Complete chronological highlights for earlier versions (`v1.3.0`, `v1.2.0`, `v1.1.0`, `v1.0.x`, `v0.x`, and Epoch 1 `v5.x`) are maintained in the official bilingual documentation:  
> - **Version History (English):** https://christiandimasvidillah.github.io/soc-automation-docs/en/version-history.html  
> - **Riwayat Versi (Bahasa Indonesia):** https://christiandimasvidillah.github.io/soc-automation-docs/id/version-history.html  
> - **All GitHub Releases & Release Notes:** https://github.com/christiandimasvidillah/soc-automation-releases/releases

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
