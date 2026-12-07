# Catatan Rilis SOC Automation v1.0.3 (GA Patch) · Gemini · Antigravity Edition

- **Versi Terpadu (`epoch: 2`)**: `1.0.3` (*General Availability Patch*)
- **Baseline Sebelumnya**: `1.0.2` (`epoch: 2`)
- **Edisi**: *Gemini · Antigravity Edition* · *Architected by Dimas Vidillah Christian*

## Ringkasan Penyempurnaan (`v1.0.3`)

1. **Kebersihan Antrean Live (`ACTIVE IN-FLIGHT QUEUE`) & Guard Dead-PID di `soc_viewer.py`**
   - Menambahkan penyaringan `_is_live_queue_visible()` pada `ticket_snapshot()` untuk menyaring entri berstatus terminal/non-aktif (`COMPLETED`, `DISMISSED`, `FAILED`, `ERROR`, `BLOCKED`, `RETRY_WAIT`, `SIEM_RETRY_WAIT`, `SIEM_RETRY_EXHAUSTED`) serta stage terminal rekonsiliasi (`HUMAN_RECONCILE_RETRY_WAIT`, `HUMAN_RECONCILE_RETRY_EXHAUSTED`, `HUMAN_DISPOSITION_BLOCKED`, `HUMAN_RECONCILE_COMPLETED`, `PROCESSING_COMPLETE`, `JIRA_TERMINAL_RECONCILIATION`) setelah jendela tenggang 30 detik.
   - Menambahkan pemeriksaan *liveness* PID secara *read-only* (`0-write`) melalui `soc_status.alive(pid)` sehingga entri antrean dari proses worker/CLI lama yang sudah mati (`pid >= 2`, umur > 60 detik) tidak mengotori tabel **Live Ticket Processing**.
   - Menyelaraskan metrik `active_in_flight` di `overview_snapshot()` dengan filter antrean aktif sembari mempertahankan seluruh jejak historis `FAILED` (30 hari) di tab *Retained Pipeline History*, *Discover*, dan *Inspector*.

2. **Perbaikan Emisi Event `human_analysis_reconciler.py`**
   - Memperbaiki *signature* wrapper `emit_ticket_event(root, ticket_key, stage, status, **details)` di `human_analysis_reconciler.py` agar memanggil `TicketEventRecorder(Path(root) / "shared").emit(...)` secara tepat tanpa `TypeError` terselubung.
   - Rekonsiliasi status manusia yang berhasil (`COMPLETED`) kini menimpa state lama `HUMAN_RECONCILE_RETRY_WAIT` pada `ticket_live_state.json` secara otomatis dan terisolasi per `root`.

3. **Pemisahan Retensi *Live State* vs *Audit History* & Kepatuhan CSP Ketat**
   - Memperbarui `TicketEventRecorder._update_live()` (`runtime_events.py`) dan menambahkan `keep_live_event()` di `ticket_history_retention.py` agar entri `ticket_live_state.json` yang sudah terminal/gagal otomatis dipangkas melewati jendela singkat tanpa mengurangi retensi audit 30 hari di `ticket_events.jsonl`.
   - Menghilangkan sisa atribut `style=` inline pada panel model AI di `viewer_static/index.html` dengan memindahkannya ke kelas CSS di `viewer_static/app.css` agar 100% patuh terhadap kebijakan `Content-Security-Policy` (`style-src 'self'`).
   - Diverifikasi melalui `tests/test_v103_live_queue_and_reconciler_hygiene.py`, seluruh 8+ modul test regresi milestone, `release_qualification_gate.py`, dan pemindaian rahasia paket rilis (`0` temuan).
