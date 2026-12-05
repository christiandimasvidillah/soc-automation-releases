# Catatan Rilis SOC Automation v1.0.2 (GA Patch) · Gemini · Antigravity Edition

- **Versi Terpadu (`epoch: 2`)**: `1.0.2` (*General Availability Patch*)
- **Baseline Sebelumnya**: `1.0.1` (`epoch: 2`)
- **Edisi**: *Gemini · Antigravity Edition* · *Architected by Dimas Vidillah Christian*

## Ringkasan Penyempurnaan (`v1.0.2`)

1. **Ekspansi Fallback Model Gemini (15 -> 19 Model) & Pelacakan Model Thread-Safe**
   - Menambahkan 4 model analisis teks stabil (`gemini-3.1-flash-lite-preview`, `gemini-2.5-pro`, `gemini-2.5-flash`, dan `gemini-2.5-flash-lite`) ke `FALLBACK_FLASH_MODELS` di `gemini_manager.py` untuk memperbesar kapasitas rotasi saat terjadi `HTTP 429` atau `HTTP 503`.
   - Menambahkan pelacakan model aktif per-thread berbasis `threading.local()` (`get_last_thread_model_used()`) agar akurat pada eksekusi paralel (`AI_MAX_WORKERS >= 2`).

2. **Telemetri Model Aktif pada Notifikasi Telegram & Event Pipeline**
   - Merekam `model_id` pada event `GEMINI_ANALYSIS` dan `PROCESSING_COMPLETE` di `ticket_events.jsonl` melalui `ticket_processor.py`.
   - Menampilkan model Gemini yang berhasil menganalisis tiket secara langsung pada baris `Source` notifikasi Telegram (`AI Analysis (Gemini) · <model>`).

3. **Web SIEM Console: Analitik Output per Model Gemini (`/api/ai-models`)**
   - Menambahkan endpoint *read-only* `/api/ai-models` di `soc_viewer.py` dengan sanitasi penuh (`secrets_disclosed: false`).
   - Menambahkan panel **Gemini Model Output Analytics** pada tab **Overview** (`viewer_static/index.html` & `app.js`) dilengkapi *dropdown* pilih model, 4 KPI ringkas, grafik SVG perbandingan/rincian output (*False Positive* vs *Waiting* vs *Failed/Blocked*), dan tabel alert per model.

4. **Perbaikan False ERROR pada Diagnostic Log Inspector**
   - Memperbaiki deteksi kata kunci `EXCEPTION` di `soc_automation/tui/inspector.py` menggunakan batas kata (`\bEXCEPTION\b`) serta menghentikan blok *multiline* pada awal timestamp `HH:MM:SS` sehingga kategori sanitasi normal (`EXCEPTION_ID`, `EXCEPTION_LIST_ID`) tidak lagi memicu `ERROR` palsu.
   - Diverifikasi melalui `tests/test_inspector_log_false_error.py` dan `tests/test_v102_model_telemetry_and_dashboard.py`.
