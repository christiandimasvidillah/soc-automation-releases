# Catatan Rilis SOC Automation v1.0.4 (GA Patch) · Gemini · Antigravity Edition

- **Versi Terpadu (`epoch: 2`)**: `1.0.4` (*General Availability Patch*)
- **Baseline Sebelumnya**: `1.0.3` (`epoch: 2`)
- **Edisi**: *Gemini · Antigravity Edition* · *Architected by Dimas Vidillah Christian*

## Ringkasan Penyempurnaan (`v1.0.4`)

1. **Autonomous 100% Non-AI Playbook Miner (`soc-playbook-miner.service`)**
   - Menjalankan penggalian pola berulang secara terjadwal setiap `30 menit` (`PLAYBOOK_MINER_INTERVAL_SECONDS=1800`) tanpa panggilan LLM/Gemini menggunakan berkas Zone B `*_sanitized.json` tersanitasi dan inspeksi SQLite *read-only* (`?mode=ro`).
   - Menerapkan verifikasi adversarial **5-lapisan *fail-closed*** dengan ambang default `>= 10` False Positive terkonfirmasi analis (`PLAYBOOK_MINER_MIN_FP=10`, batas keras `5`), **`0` konflik Valid Incident** baik pada level tiket maupun level rule di `human_analysis_reconcile.sqlite3`, pencegahan *collateral blocker veto*, pengikatan konteks kategori proses/file/registry/network, serta penolakan aturan `high`/`critical` dan field ter-tokenisasi.
   - Setiap kandidat baru hanya disimpan sebagai `PENDING_APPROVAL` (`enabled: false`) dan tidak pernah aktif otomatis.
   - Menonaktifkan (`DISABLED`) `pb-mined-edc5788f2b` beserta backup `0600` ke `shared/backups/` dan mengantrekan 5 kandidat awal terverifikasi aman ke `PENDING_APPROVAL`.

2. **Alur Persetujuan Interaktif 100% via Telegram (`telegram_approval.py`)**
   - Mengirimkan kartu kandidat playbook tersanitasi (< 4096 karakter, jeda ringan antar batch) ke topik `TELEGRAM_TOPIC_AUTO_CLOSE` (atau *override* opsional `TELEGRAM_TOPIC_PLAYBOOK_APPROVAL`) dengan 3 tombol inline:
     - **Aktifkan**: promosi atomik ke `ACTIVE`, pembuatan backup `0600` pada `shared/backups/`, dan pembaruan status kartu.
     - **Ulas Lagi**: memindahkan kandidat ke `REVIEW`, mengirim penjelasan bukti tambahan ke *thread* kartu, dan mengevaluasi ulang saat sampel FP baru terkumpul.
     - **Tolak**: memindahkan ke `REJECTED` serta menyimpan fingerprint pada `suppressed_signatures` di `shared/playbook_approval.sqlite3` (`0600`) agar tidak dikirim ulang.
   - Pengamanan ketat poller & otorisasi: *fail-closed* saat `TELEGRAM_APPROVER_USER_IDS` di `shared/.env` kosong/tidak terdaftar (dengan *hot-reload* otomatis), nonce anti-replay SHA-256 transaksional (`BEGIN IMMEDIATE`), *single-poller exclusive lock* via `fcntl.flock` (`shared/control/telegram_getupdates.lock`), pemeriksaan `getWebhookInfo` terhadap konflik `HTTP 409` dengan *backoff* lembut (`2s..30s`), serta `answerCallbackQuery` cepat yang aman terhadap kedaluwarsa (`query is too old`).

3. **Integrasi Runtime, CLI/TUI, Web SIEM Console & Pengujian**
   - Sinkronisasi versi terpadu **`1.0.4`** di Runtime, `socctl.py`, `soc_control_tui.py`, dan Web SIEM Console (`127.0.0.1:8765`, tetap *strictly read-only* `0-write`).
   - Penambahan sub-perintah `socctl.py playbook {auto-mine,approval-status,send-pending,unsuppress}`, tampilan antrean `PENDING_APPROVAL` / `REVIEW` / `REJECTED` pada ringkasan Playbook TUI & Web Console, dan visibilitas status `soc-playbook-miner.service` di `service_status.py`.
   - Lolos `py_compile`, unit test `test_v104_auto_playbook_miner_and_telegram_approval.py` (`118` pemeriksaan), seluruh test regresi milestone, `release_qualification_gate.py`, `test_v100_ga_clean_install_and_upgrade.py`, dan secret scan seluruh paket rilis (`0` temuan).

---

# SOC Automation v1.0.4 Release Notes (GA Patch) · Gemini · Antigravity Edition

- **Unified Version (`epoch: 2`)**: `1.0.4` (*General Availability Patch*)
- **Previous Baseline**: `1.0.3` (`epoch: 2`)
- **Edition**: *Gemini · Antigravity Edition* · *Architected by Dimas Vidillah Christian*

## Summary of Improvements (`v1.0.4`)

1. **Autonomous 100% Non-AI Playbook Miner (`soc-playbook-miner.service`)**
   - Runs scheduled pattern discovery every `30 minutes` (`PLAYBOOK_MINER_INTERVAL_SECONDS=1800`) without any LLM/Gemini calls using strictly sanitized Zone B `*_sanitized.json` records and read-only (`?mode=ro`) SQLite disposition stores.
   - Enforces a **5-layer fail-closed adversarial gate** requiring `>= 10` analyst-confirmed False Positives (`PLAYBOOK_MINER_MIN_FP=10`, hard floor `5`), **`0` Valid Incident conflicts** at both ticket level and HAR rule level, zero collateral blocker vetoes, strict event-category behavioral bindings (process/file/registry/network), and rejection of `high`/`critical` severities or tokenized fields.
   - Stores new candidates strictly as inactive `PENDING_APPROVAL` (`enabled: false`) entries — never auto-activating playbooks without explicit human approval.
   - Disables legacy mismatched playbook `pb-mined-edc5788f2b` (after `0600` backup in `shared/backups/`) and seeds 5 verified-safe initial candidates into `PENDING_APPROVAL`.

2. **100% Interactive Telegram Approval Workflow (`telegram_approval.py`)**
   - Dispatches privacy-sanitized candidate cards (< 4096 chars, batch-paced) to `TELEGRAM_TOPIC_AUTO_CLOSE` (or optional override `TELEGRAM_TOPIC_PLAYBOOK_APPROVAL`) with three inline actions:
     - **Aktifkan** (*Activate*): atomic promotion to `ACTIVE`, mandatory `0600` backup under `shared/backups/`, and card message confirmation update.
     - **Ulas Lagi** (*Review Again*): transitions to `REVIEW`, replies with expanded historical verification details, and raises target FP collection threshold for re-evaluation.
     - **Tolak** (*Reject*): transitions to `REJECTED` and records the canonical fingerprint into `suppressed_signatures` inside `shared/playbook_approval.sqlite3` (`0600`) to prevent notification spam.
   - Hardened poller and authorization controls: fail-closed check against `TELEGRAM_APPROVER_USER_IDS` in `shared/.env` (hot-reloaded dynamically without service restarts), transactional anti-replay callback nonces (`BEGIN IMMEDIATE`), single-poller `fcntl.flock` exclusivity (`shared/control/telegram_getupdates.lock`), active webhook check with transient HTTP `409` exponential backoff (`2s..30s`), and immediate `answerCallbackQuery` acknowledgment tolerant of expired queries.

3. **Runtime, CLI/TUI, Web SIEM Console & Verification Parity**
   - Synchronized unified version **`1.0.4`** across Runtime, `socctl.py`, `soc_control_tui.py`, and the strictly read-only (`0-write`) Web SIEM Console (`127.0.0.1:8765`).
   - Added `socctl.py playbook {auto-mine,approval-status,send-pending,unsuppress}`, `PENDING_APPROVAL` / `REVIEW` / `REJECTED` snapshot counters in Playbook TUI & Web Console, and `soc-playbook-miner.service` monitoring in `service_status.py`.
   - Verified via `py_compile`, `test_v104_auto_playbook_miner_and_telegram_approval.py` (`118` checks), all milestone regression suites, `release_qualification_gate.py`, `test_v100_ga_clean_install_and_upgrade.py`, and release package secret scans (`0` findings).
