# Fitur Utama E-Kinerja

Aplikasi E-Kinerja dirancang sebagai platform pelaporan aktivitas pegawai yang efisien. Berikut adalah rincian fungsionalitas dan fitur utama yang ditawarkan oleh aplikasi ini.

## 1. Jurnal Harian (Logbook)
Fitur inti tempat pegawai mencatatkan setiap pekerjaan yang dilakukan dari waktu ke waktu.
- **Input Cepat**: Pengguna menentukan tanggal, waktu mulai, waktu selesai, kategori, serta deskripsi pekerjaan harian.
- **Salin Kemarin (Copy Yesterday)**: Sebuah fitur utilitas cepat yang memungkinkan pegawai menduplikasi seluruh kegiatan pada hari kemarin ke hari ini. Fitur ini sangat bermanfaat untuk pekerja dengan rutinitas harian yang identik (contoh: Shift, Teknisi Lapangan, dsb).
- **History & Auto-Complete Suggestion**: Ketika pengguna mengetik rincian jurnal, sistem akan menawarkan *history* kegiatan yang sering mereka lakukan melalui metode AJAX.

## 2. Pelaporan Dinamis (Dynamic Reporting)
Laporan aktivitas dapat dicetak secara akurat pada periode tertentu dengan validasi keamanan ketat.
- **Hierarchical Signatures (Tanda Tangan Bertingkat)**:
  - Dokumen laporan PDF maupun Excel yang dicetak akan otomatis menyesuaikan *footer* tanda tangan.
  - Alur tanda tangan mencakup: Pegawai (Pembuat), Atasan Langsung (Pemeriksa), dan Pimpinan Tertinggi (Mengetahui).
  - Jika pegawai tersebut tidak memiliki atasan atau atasannya adalah sang pimpinan secara langsung, kolom tanda tangan menyesuaikan agar tidak terjadi redudansi (hanya Kanan dan Kiri).
- **Export to PDF & Excel**: Didukung oleh engine `Dompdf` (untuk pencetakan presisi) dan `PhpSpreadsheet` (untuk analisis raw data).

## 3. Monitoring Kinerja & Analisis AI
Pemantauan dan supervisi dilakukan dengan pendekatan transparan namun terjaga sesuai rantai komando.
- **Recursive Monitoring**:
  - Admin & Pimpinan dapat melihat daftar jurnal *seluruh* karyawan.
  - Karyawan dengan posisi "Atasan" dapat memantau jurnal milik seluruh staf bawahan vertikal di bawahnya tanpa perlu role admin.
- **Analisis Kinerja Cerdas (Groq AI Integration)**:
  - Modul Monitoring dilengkapi kemampuan kecerdasan buatan terintegrasi dengan **Groq API (Llama 3)**.
  - Atasan cukup menekan satu tombol, dan AI akan merangkum seluruh kegiatan jurnal harian bawahan (berupa sentimen capaian kinerja, rekomendasi perbaikan, atau apresiasi prestasi) berdasarkan data mentah jurnal bulan tersebut.

## 4. Manajemen Kategori Pekerjaan
Setiap entri jurnal harian diklasifikasikan ke dalam kategori kegiatan tertentu.
- Admin atau user dapat mengelola klasifikasi tugas (contoh: Tugas Pokok, Administrasi, Rapat, Eksternal).
- Kategori ini bermanfaat pada filter dan rekapitulasi pada saat evaluasi akhir tahun/bulan.

## 5. Dashboard, Statistik & Motivasi Harian
Landing page setelah pengguna melakukan *login*.
- **Live Statistics**: Menampilkan ringkasan grafik dan angka capaian (berapa jam yang telah dihabiskan, dan rasio pekerjaan per kategori pada bulan berjalan).
- **Daily Quotes Module**: Sistem motivasi berupa kutipan harian acak yang tampil di beranda untuk membangun iklim budaya kerja yang positif.

## 6. Pengaturan Global (System Settings)
Memungkinkan administrator untuk menyesuaikan informasi inti tanpa menyentuh *source code*.
- **Identitas Instansi**: Pengaturan kop surat untuk PDF dan Excel (Nama Instansi, Alamat, dll).
- **Identitas Pimpinan Utama**: Mendefinisikan NIP dan Nama Pimpinan Instansi secara global yang akan otomatis disuntikkan pada seluruh formulir laporan.
