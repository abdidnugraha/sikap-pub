# Alur Kerja (Workflow) Sistem E-Kinerja

Dokumen ini mendeskripsikan secara langkah demi langkah bagaimana sistem E-Kinerja digunakan oleh berbagai tingkatan pengguna dalam rutinitas institusi/perusahaan.

## 1. Alur Operasional Harian (Daily Operations)
Ini adalah alur rutinitas harian yang dilakukan oleh setiap pengguna (Pegawai/Karyawan).
1. **Login & Dashboard**: Pegawai melakukan *login* dengan kredensialnya. Tampil halaman dashboard yang menyajikan persentase penyelesaian jam kerja (berdasarkan ketentuan 7.5 jam kerja/hari) serta rekapitulasi kategori kerja bulan tersebut.
2. **Input Jurnal**: 
   - Pegawai menuju menu "Jurnal Kinerja".
   - Jika aktivitasnya berulang dari hari sebelumnya, pegawai dapat langsung menggunakan tombol "Salin dari Kemarin".
   - Jika aktivitas baru, pegawai menekan "Input Baru", mengisi jam mulai/selesai, kategori, uraian tugas, dan output. Bantuan *autocomplete* riwayat akan muncul ketika mereka mengetik uraian.
3. **Penyimpanan**: Aktivitas tersimpan secara *real-time* ke database dan tampil di matriks tabel jurnal pribadi mereka.

## 2. Alur Supervisi dan Monitoring AI (Supervisory Workflow)
Alur ini dijalankan oleh Atasan Langsung, Admin, atau Pimpinan (Leader).
1. **Navigasi ke Monitoring**: Atasan mengakses menu "Monitoring".
2. **Pemilihan Staf**: Tampil *dropdown* yang secara dinamis hanya berisi bawahan yang berada di bawah komandonya (hierarki vertikal). Atasan memilih staf yang ingin dipantau.
3. **Filter Periode**: Memilih bulan dan tahun kinerja.
4. **Validasi & Pemantauan**: Tabel memuat seluruh jurnal pegawai yang dipilih pada bulan tersebut.
5. **Generate AI Analysis (Llama 3)**:
   - Atasan dapat menekan tombol "Generate Analisis AI".
   - Sistem merangkum seluruh kegiatan jurnal harian bawahan pada tabel tersebut.
   - Dikirim ke endpoint Groq, lalu AI memberikan rangkuman kinerja (misalnya: tingkat kedisiplinan, rekomendasi peningkatan performa).
   - *Review* AI ini digunakan atasan sebagai landasan penilaian bulanan.

## 3. Alur Pelaporan Berjenjang (Hierarchical Reporting Workflow)
Alur ini dijalankan pada setiap akhir bulan untuk pelaporan resmi instansi.
1. **Menu Laporan**: Pengguna menuju menu "Cetak Laporan". Pegawai biasa hanya bisa mencetak laporannya sendiri, sementara Pimpinan/Atasan bisa memilih staf mana yang ingin dicetak.
2. **Pemilihan Format Export**:
   - Jika membutuhkan pembubuhan stempel & tanda tangan resmi, pilih **Cetak PDF**.
   - Jika membutuhkan pengolahan data mentah (raw data) untuk audit internal/penggajian, pilih **Export Excel**.
3. **Routing Tanda Tangan Otomatis**:
   - Sistem mengevaluasi `atasan_id` dari pegawai tersebut.
   - Posisi Kanan: Tanda Tangan Pegawai Pembuat Jurnal.
   - Posisi Kiri: Tanda Tangan Atasan Langsung.
   - Posisi Tengah Bawah: Tanda Tangan Pimpinan Utama Instansi (diambil dari pengaturan global).
   - *Kondisional*: Jika atasan langsungnya **adalah** sang pimpinan utama, maka format akan terkompresi otomatis menjadi dua (kiri-kanan) untuk mencegah tanda tangan ganda dari orang yang sama.
4. **Dokumen Final**: PDF berformat F4 terunduh dan siap didistribusikan ke divisi HR atau kepegawaian.
