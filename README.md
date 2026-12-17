# SOC Automation Releases

Official stable installer and incremental-update distribution for the **SOC Automation Platform** cybersecurity portfolio project.

> **Designed, built, and maintained by Dimas Vidillah Christian**

## Current Release Status

| Component | Current version | Status |
|---|---:|---|
| Runtime | v1.4.1 | General Availability / GA (*Gemini · Antigravity Edition* · `epoch: 2`) |
| Manager/TUI | v1.4.1 | Unified Manager/TUI & CLI (*Gemini · Antigravity Edition*) |
| Full Installer | v1.4.1 | Portable verified release (`SOC-Automation-v1.4.1-FULL-INSTALL.zip`) |
| Documentation | Indonesia + English | Synchronized for `v1.4.1` Minor Release on GitHub Pages |

## Download

- **Latest Release (v1.4.1):** https://github.com/christiandimasvidillah/soc-automation-releases/releases/latest
- **Tag v1.4.1:** https://github.com/christiandimasvidillah/soc-automation-releases/releases/tag/v1.4.1
- **Release Notes:** [RELEASE_NOTES_v1.4.1.md](RELEASE_NOTES_v1.4.1.md)
- **Previous Release (v1.4.0):** https://github.com/christiandimasvidillah/soc-automation-releases/releases/tag/v1.4.0
- **Previous Epoch 1 Stable (v5.33.3):** https://github.com/christiandimasvidillah/soc-automation-releases/releases/tag/v5.33.3
- **Documentation:** https://christiandimasvidillah.github.io/soc-automation-docs/

## v1.4.1 Highlights (*Gemini · Antigravity Edition · Epoch 2*)

- **TUI Hub `[2]` Shift Scheduler Submenu (`soc_automation/tui/hubs.py`)**: Adds an interactive *Shift Scheduler & CSV Schedule Import* menu directly inside `soc-tui` to inspect active/next shifts, import `schedule.csv` by pasting a Windows or WSL path, toggle the scheduler ON/OFF, switch off-shift policies (`HARD_STOP` ↔ `SOFT_IDLE`), run dry-run previews, and install/sync `soc-shift-scheduler.timer`.
- **Fail-Closed Atomic CSV Import & Merge (`shift_scheduler.py` & `socctl.py schedule import`)**: Automatically normalizes Windows Explorer *Copy as path* strings (`"D:\..."` → `/mnt/d/...`), validates headers and timestamps before touching production state, supports chronological deduplicated **`merge`** (ideal for monthly rollovers) or **`replace`** modes, writes `0600` backups to `shared/backups/`, and atomically updates `shared/shift_schedule.csv` (`0600`).

> **Previous Release Highlights & Full Changelog:**  
> Complete chronological highlights for earlier versions (`v1.4.0`, `v1.3.0`, `v1.2.0`, `v1.1.0`, `v1.0.x`, `v0.x`, and Epoch 1 `v5.x`) are maintained in the official bilingual documentation:  
> - **Version History (English):** https://christiandimasvidillah.github.io/soc-automation-docs/en/version-history.html  
> - **Riwayat Versi (Bahasa Indonesia):** https://christiandimasvidillah.github.io/soc-automation-docs/id/version-history.html  
> - **All GitHub Releases & Release Notes:** https://github.com/christiandimasvidillah/soc-automation-releases/releases

## Verified Checksums (v1.4.1)

```text
69c0f0741a9ad94cff62bbaa76bfbdc88f72e465108928b512cd8812e9786e1f  SOC-Automation-v1.4.1-FULL-INSTALL.zip
14577a0d3581589a71b5148a359778735f5b9e6c8f6c7cc11adae7dd638c68bf  soc-automation-patch-v1.4.1.zip
1fb9d786159282616332dcde4cc993d23b83994c912d6dc510a00e4a3bd34600  soc-automation-manager-tui-v1.4.1.zip
```

## Which Package Should I Use?

### New installation

Use `SOC-Automation-v1.4.1-FULL-INSTALL.zip`. Supports both the default installation root (`~/SOC-Automation`) and any custom `--root` directory.

### Existing v5.31.6+ (`epoch: 1`) or v0.x (`epoch: 2`) installation

Apply `soc-automation-patch-v1.4.1.zip` via TUI `[7]` Update Manager / `deploy_manager.py`, and apply `soc-automation-manager-tui-v1.4.1.zip` via:

```text
TUI
→ [7] Release, Backup, Storage Lifecycle & Launcher
→ Apply Manager/TUI update from path
```

## What the Full Installer Contains

- Runtime release files (`v1.4.1` · `epoch: 2`)
- Manager/TUI control plane (`v1.4.1 · Gemini · Antigravity Edition`)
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
