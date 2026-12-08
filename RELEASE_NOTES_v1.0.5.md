# Catatan Rilis SOC Automation v1.0.5 (GA Patch) · Gemini · Antigravity Edition

- **Versi Terpadu (`epoch: 2`)**: `1.0.5` (*General Availability Patch*)
- **Baseline Sebelumnya**: `1.0.4` (`epoch: 2`)
- **Edisi**: *Gemini · Antigravity Edition* · *Architected by Dimas Vidillah Christian*

## Ringkasan Penyempurnaan (`v1.0.5`)

1. **Jira False Positive Backfill & Zero-Standing-Raw SIEM Link Fetch (`jira_fp_backfill.py`)**
   - Menambahkan pipeline backfill berbatas laju (`PLAYBOOK_MINER_JIRA_BACKFILL_BATCH=50`, default 100% Non-AI dengan `PLAYBOOK_MINER_AI_ASSIST=false`) untuk menyinkronkan tiket Jira berstatus `Complete` yang terkonfirmasi `"Analysis result" ~ "False positive"` & `"conclusion[dropdown]" = "False Positive"`.
   - Untuk tiket yang belum ada di Zone B lokal, mengambil JSON SIEM melalui `SiemClient.get_alert()` dan langsung mensanitasinya melalui `PrivacyManager.prepare_payload(..., persist_zone_b=True)` (lease Zone A `0` detik di `try/finally`, nol *standing raw data*), serta menyimpan label & ringkasan `Analysis result` yang telah disanitasi di tabel `jira_fp_backfill` pada `shared/playbook_approval.sqlite3` (`0600`) terhubung ke `load_comprehensive_dispositions()`.
   - Mengekspose sub-perintah `socctl.py playbook backfill-jira`, `socctl.py playbook seed-v105`, integrasi TUI Hub `[5]` (`[P] Playbook Engine Center`), serta metrik `backfill_count` dan `backfill_siem_fetched_count` pada `approval-status` dan Web SIEM Console (`/api/playbooks`).

2. **Penggalian Playbook Lintas-Host 12 Rule Target & Hardening Safety (`auto_miner.py`, `playbook_engine.py`)**
   - Memperbaiki *escaping* regex raw string (`0` `SyntaxWarning` pada `python -W error::SyntaxWarning -m py_compile`) serta memperluas normalisasi lintas-host pada `discover_candidates_from_corpus()` (termasuk direktori versi Platform Windows Defender dan normalisasi aksi DNS `lookup_requested`/`lookup_result`).
   - Menambahkan dukungan `allow_system_signed` ketat di `playbook_engine.py` & `auto_miner.py` (wajib `user.name=SYSTEM` + `process.code_signature.status=trusted` + `subject_name` + `process.executable` non-user-writable) serta penguncian ganda single-user + single-host (`USER_bdfb9aea39e1` + `HOST_17b76d350956`) khusus untuk *noise* `twg-upkeep.vbs`.
   - Mengantrekan kandidat baru terverifikasi `0`-TP & `0`-blocker veto **hanya** ke status `PENDING_APPROVAL` (`enabled=false`, tidak pernah auto-aktif) ke topik Telegram **`489`** (`TELEGRAM_TOPIC_PLAYBOOK_APPROVAL`), sementara pola berisiko tanpa identitas proses atau field ter-tokenisasi `TERM_...` tetap ditahan secara *fail-closed*.

3. **Sinkronisasi Versi & Verifikasi Regresi Menyeluruh**
   - Menyelaraskan versi **`1.0.5`** di Runtime (`VERSION`, `RELEASE.json`, `version.py`, `playbook_engine.py`), Manager/TUI (`socctl.py`, `soc_control_tui.py`), dan Web SIEM Console (`soc_viewer.py` + `viewer_static/`, *strictly read-only* `0-write` pada `127.0.0.1:8765`).
   - Lolos `py_compile -W error::SyntaxWarning`, unit test `test_v105_jira_backfill_and_12_rules.py`, `test_v104_auto_playbook_miner_and_telegram_approval.py`, seluruh suite `test_playbook_*` dan regresi milestone (`v0.0.1`–`v1.0.3`), `release_qualification_gate.py`, `test_v100_ga_clean_install_and_upgrade.py`, serta secret scan seluruh paket rilis (`0` temuan).

---

# SOC Automation v1.0.5 Release Notes (GA Patch) · Gemini · Antigravity Edition

- **Unified Version (`epoch: 2`)**: `1.0.5` (*General Availability Patch*)
- **Previous Baseline**: `1.0.4` (`epoch: 2`)
- **Edition**: *Gemini · Antigravity Edition* · *Architected by Dimas Vidillah Christian*

## Summary of Improvements (`v1.0.5`)

1. **Jira False Positive Backfill & Zero-Standing-Raw SIEM Link Fetch (`jira_fp_backfill.py`)**
   - Introduces a rate-limited backfill pipeline (`PLAYBOOK_MINER_JIRA_BACKFILL_BATCH=50`, 100% Non-AI default with `PLAYBOOK_MINER_AI_ASSIST=false`) syncing completed Jira `SIEM Alert` issues confirmed via `"Analysis result" ~ "False positive"` & `"conclusion[dropdown]" = "False Positive"`.
   - For confirmed FP issues absent from local Zone B storage, fetches alert evidence via `SiemClient.get_alert()` and sanitizes it immediately through `PrivacyManager.prepare_payload(..., persist_zone_b=True)` (`0` second Zone A lease wiped inside `try/finally`), persisting sanitized FP summaries in `jira_fp_backfill` inside `shared/playbook_approval.sqlite3` (`0600`) connected directly to `load_comprehensive_dispositions()`.
   - Exposes `socctl.py playbook backfill-jira`, `socctl.py playbook seed-v105`, TUI Hub `[5]` (`[P] Playbook Engine Center`) actions, and `backfill_count` / `backfill_siem_fetched_count` telemetry in `approval-status` and the Web SIEM Console (`/api/playbooks`).

2. **Cross-Host 12-Rule Playbook Mining & Fail-Closed Hardening (`auto_miner.py`, `playbook_engine.py`)**
   - Converts all regex literals to raw strings (`0` warnings under `python -W error::SyntaxWarning -m py_compile`) and expands host-agnostic normalization in `discover_candidates_from_corpus()` (including Windows Defender Platform version directories and DNS `lookup_requested`/`lookup_result` action clustering).
   - Enforces strict `allow_system_signed` vendor locking in `playbook_engine.py` & `auto_miner.py` (requiring `user.name=SYSTEM` + `process.code_signature.status=trusted` + `subject_name` + non-user-writable `process.executable`) alongside dual single-user + single-host scoping (`USER_bdfb9aea39e1` + `HOST_17b76d350956`) for `twg-upkeep.vbs` scheduled task noise.
   - Registers verified `0`-TP and `0`-collateral-veto candidates strictly as inactive `PENDING_APPROVAL` (`enabled=false`, never auto-activated) routed to Telegram topic **`489`** (`TELEGRAM_TOPIC_PLAYBOOK_APPROVAL`), while keeping unanchored registry changes and `TERM_...` tokenized patterns blocked fail-closed.

3. **Unified Version Parity & Full Verification**
   - Synchronizes **`1.0.5`** across Runtime (`VERSION`, `RELEASE.json`, `version.py`, `playbook_engine.py`), Manager/TUI (`socctl.py`, `soc_control_tui.py`), and the strictly read-only (`0-write`) Web SIEM Console (`soc_viewer.py` + `viewer_static/` on `127.0.0.1:8765`).
   - Verified via `py_compile -W error::SyntaxWarning`, `test_v105_jira_backfill_and_12_rules.py`, `test_v104_auto_playbook_miner_and_telegram_approval.py`, all `test_playbook_*` and milestone regression suites (`v0.0.1`–`v1.0.3`), `release_qualification_gate.py`, `test_v100_ga_clean_install_and_upgrade.py`, and release package secret scans (`0` findings).
