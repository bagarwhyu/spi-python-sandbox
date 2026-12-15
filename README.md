# Sandbox Streamlit — RANGKA

**RANGKA / contoh awal** untuk latihan menyusun aplikasi Streamlit di browser. Buka `sandbox.html` langsung atau sajikan folder ini lewat server statis; koneksi internet diperlukan untuk memuat Stlite, Python (Pyodide), dan font CDN.

Klik **Contoh** untuk memuat Sapa Teman, lalu **Jalankan** (atau Ctrl/Cmd+Enter). Tambahkan komponen lewat palet, pilih item untuk mengubah properti, dan gunakan panah untuk menyusun urutan. **Salin link** membagikan state dan kode di URL hash; **Unduh .html** membuat halaman HTML yang menjalankan kode melalui CDN Stlite.

Sudah ada: palet sembilan komponen, properti, kode Python yang dibuat dari kanvas, blok logika yang dipertahankan saat kanvas berubah, pratinjau Stlite, template, reset, tautan berbagi, dan ekspor HTML.

Belum ada: penyimpanan cloud/Sheets, akun, dukungan semua paket Python, serta drag-and-drop. Stlite/Pyodide berjalan di browser dan membutuhkan jaringan.

Uji iframe dengan persis `sandbox="allow-scripts allow-forms allow-modals allow-popups allow-downloads"` pada Chromium: dokumen utama tetap berjalan dan tes tidak menemukan pesan console error atau request gagal, tetapi aplikasi Stlite **tidak merender** di iframe. Setelah 45 detik, status halaman menampilkan `Python dimuat. Menjalankan kode…`; elemen `.stApp` tetap `data-test-script-state="initial"` dan `data-test-connection-state="INITIAL"` serta konten Streamlit tidak tampil. Buka halaman dari tab/top-level atau hosting statis seperti GitHub Pages atau Cloudflare Pages untuk menjalankannya; jangan membungkusnya dalam iframe sandbox tanpa `allow-same-origin`.

Skrip verifikasi tersedia di `tests/test_sandbox.py`; screenshot viewport disimpan di `screenshots/`.
