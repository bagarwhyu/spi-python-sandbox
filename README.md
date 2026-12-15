# Sandbox Streamlit — RANGKA

Buka `sandbox.html` langsung atau sajikan folder ini lewat server statis. Koneksi internet diperlukan untuk Stlite, Pyodide, parser Python, dan font CDN.

Klik **Contoh** untuk memuat Sapa Teman. Klik **Jalankan** untuk melihat aplikasi; susun komponen dan ubah propertinya di kanvas. Pada layar hingga 480 px, tombol Contoh, Reset, Salin link, dan Unduh .html ada di menu **Menu** pada header. Saat mengetik langsung di editor, mode **Kode manual** mengunci kanvas supaya kode tidak tertimpa. Pilih **Kembali ke kanvas** untuk membuat ulang kode setelah konfirmasi; tersedia pilihan menyalin kode sebelum diganti.

**Baca ke kanvas** memuat Pyodide 0.27.7 dari CDN dan menjalankan parser `ast` Python. Parser mengenali panggilan tingkat atas yang argumennya literal pada komponen palet; statement lain disimpan sebagai kartu **Kode bebas**. Kartu bebas dapat dipindah, dihapus, dan dilihat, sedangkan isinya diedit di editor. Template **Nilai peserta (CRUD)** memuat kode sumber `nilai_crud.py` utuh. Setelah pembacaan kode, sumber tetap persis sama sampai ada perubahan kartu.

Penyimpanan lokal tidak digunakan. Tautan berbagi tetap membawa state melalui URL hash. Unduh `.html` membuat halaman terpisah yang menjalankan kode dengan Stlite.

Batasan: parser hanya memetakan pemanggilan komponen tingkat atas dengan argumen literal yang didukung `ast.literal_eval`; panggilan bertingkat, ekspresi dinamis, dan API Streamlit lain menjadi Kode bebas. Kode bebas tidak dapat diedit melalui kartu. Jalankan kode untuk memeriksa hasilnya.

Di iframe dengan `sandbox="allow-scripts allow-forms allow-modals allow-popups allow-downloads"`, kanvas, mode manual, dan parser tetap bisa dipakai tanpa penyimpanan browser. Stlite sendiri tidak merender di iframe sandbox pada pengujian Chromium; buka halaman sebagai tab biasa atau host statis untuk menjalankan aplikasi.

Uji otomatis: `/usr/bin/python3 sandbox/tests/test_sandbox.py`. Screenshot mode manual dan Kode bebas untuk empat viewport ada di `sandbox/screenshots/`.
