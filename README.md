# SOC Automation Releases

Official stable installer and incremental-update distribution for the **SOC Automation Platform** cybersecurity portfolio project.

> **Designed, built, and maintained by Dimas Vidillah Christian**

## Current Release Status

| Component | Current version | Status |
|---|---:|---|
| Runtime | v1.4.3 | General Availability / GA (*Gemini · Antigravity Edition* · `epoch: 2`) |
| Manager/TUI | v1.4.3 | Unified Manager/TUI & CLI (*Gemini · Antigravity Edition*) |
| Full Installer | v1.4.3 | Portable verified release (`SOC-Automation-v1.4.3-FULL-INSTALL.zip`) |
| Documentation | Indonesia + English | Synchronized for `v1.4.3` Minor Release on GitHub Pages |

## Download

- **Latest Release (v1.4.3):** https://github.com/christiandimasvidillah/soc-automation-releases/releases/latest
- **Tag v1.4.3:** https://github.com/christiandimasvidillah/soc-automation-releases/releases/tag/v1.4.3
- **Release Notes:** [RELEASE_NOTES_v1.4.3.md](RELEASE_NOTES_v1.4.3.md)
- **Previous Release (v1.4.2):** https://github.com/christiandimasvidillah/soc-automation-releases/releases/tag/v1.4.2
- **Previous Epoch 1 Stable (v5.33.3):** https://github.com/christiandimasvidillah/soc-automation-releases/releases/tag/v5.33.3
- **Documentation:** https://christiandimasvidillah.github.io/soc-automation-docs/

## v1.4.3 Highlights (*Gemini · Antigravity Edition · Epoch 2*)

- **Targeted Assignee Takeover Allowlist (`soc_automation/takeover_policy.py`, `jira_client.py`, `worker_manager.py`, `autofp_service.py`)**: Allows specifying custom target assignees (name/email/`accountId`) persisted atomically with `0600` permissions while strictly limiting takeovers to active workflow statuses (`Open`, `L1 Analysis`, `Waiting for User Confirmation`, `Waiting`) and hard-blocking `Done` and disposition statuses across Layer-1 and Layer-2 guards.
- **TUI Hub `[2]`, `socctl.py takeover` CLI & Telegram `/takeover` Control (`tui/hubs.py`, `socctl.py`, `soc_control_bot.py`)**: Adds interactive target/status management in `soc-tui` and `socctl.py takeover`, live targeted-scope badges, an inline `Target Takeover` button, target-aware ON confirmations, and `/takeover {status,set,on,off,clear,statuses}` Telegram commands behind `_is_authorized()`.

> **Previous Release Highlights & Full Changelog:**  
> Complete chronological highlights for earlier versions (`v1.4.2`, `v1.4.1`, `v1.4.0`, `v1.3.0`, `v1.2.0`, `v1.1.0`, `v1.0.x`, `v0.x`, and Epoch 1 `v5.x`) are maintained in the official bilingual documentation:  
> - **Version History (English):** https://christiandimasvidillah.github.io/soc-automation-docs/en/version-history.html  
> - **Riwayat Versi (Bahasa Indonesia):** https://christiandimasvidillah.github.io/soc-automation-docs/id/version-history.html  
> - **All GitHub Releases & Release Notes:** https://github.com/christiandimasvidillah/soc-automation-releases/releases

## Verified Checksums (v1.4.3)

```text
70df2b26bf98e600341fbc766394e71ef8dc2962e8d63a1ee0876b026f0c8b18  SOC-Automation-v1.4.3-FULL-INSTALL.zip
bb686adc0ce532671b6d9133978b3acfb34f4c9ef855738f8b8b582a838a4cfc  soc-automation-patch-v1.4.3.zip
7571f40113fde2a8a6b950ac8ff0ff4ecef78aabbb64802cfdb4ba5b2da486b2  soc-automation-manager-tui-v1.4.3.zip
```

## Which Package Should I Use?

### New installation

Use `SOC-Automation-v1.4.3-FULL-INSTALL.zip`. Supports both the default installation root (`~/SOC-Automation`) and any custom `--root` directory.

### Existing v5.31.6+ (`epoch: 1`) or v0.x (`epoch: 2`) installation

Apply `soc-automation-patch-v1.4.3.zip` via TUI `[7]` Update Manager / `deploy_manager.py`, and apply `soc-automation-manager-tui-v1.4.3.zip` via:

```text
TUI
→ [7] Release, Backup, Storage Lifecycle & Launcher
→ Apply Manager/TUI update from path
```

## What the Full Installer Contains

- Runtime release files (`v1.4.3` · `epoch: 2`)
- Manager/TUI control plane (`v1.4.3 · Gemini · Antigravity Edition`)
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
