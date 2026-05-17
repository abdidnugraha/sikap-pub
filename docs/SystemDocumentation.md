# System Documentation

**E-Kinerja** adalah Sistem Jurnal Kinerja Harian yang dikembangkan menggunakan **CodeIgniter 4**. Dokumen ini menjelaskan arsitektur dasar, skema database utama, manajemen otorisasi (RBAC), dan dependensi utama yang mendukung fungsionalitas sistem.

## 1. Arsitektur Sistem (MVC)

Aplikasi ini menggunakan pola arsitektur **Model-View-Controller (MVC)** standar yang diimplementasikan di dalam framework CodeIgniter 4.

- **Controllers**: Terletak di direktori `app/Controllers/`. Mengatur alur logika (seperti validasi, penentuan hierarki/RBAC, dan integrasi library). Modul utama meliputi `Auth.php`, `Dashboard.php`, `Jurnal.php`, `Laporan.php`, dan `Monitoring.php`.
- **Models**: Terletak di `app/Models/`. Berfungsi melakukan query langsung ke database. `UserModel.php` dan `JurnalModel.php` mengandung metode kompleks untuk membaca struktur hierarki bawahan dan menarik riwayat kinerja harian.
- **Views**: Terletak di `app/Views/`. Menyediakan antarmuka interaktif berbasis Bootstrap. Template dasar (Layouting) dikelola dengan konsep templating CodeIgniter 4 (`$this->extend`).

## 2. Skema Database Utama

Database utama dirancang untuk merekam aktivitas secara relasional dengan tabel referensi untuk hierarki organisasi dan pengaturan sistem.

### `users`
Tabel yang menyimpan kredensial dan struktur hierarki (struktur rantai komando).
- `id`: Primary key.
- `username`: NIP/NIK (untuk login dan tanda tangan).
- `nama_lengkap`, `jabatan`: Identitas untuk laporan.
- `role`: Peran otorisasi sistem (`admin`, `pimpinan`, `karyawan`).
- `atasan_id`: *Self-referencing foreign key* (menunjuk ke `id` di tabel `users`). Field inilah yang membentuk rantai hierarki (Atasan -> Bawahan).

### `jurnal_harian`
Tabel transaksional utama yang menyimpan catatan pekerjaan.
- `id`: Primary key.
- `user_id`: Foreign key ke tabel `users`.
- `kategori_id`: Foreign key ke jenis/kategori pekerjaan.
- `tanggal`, `jam_mulai`, `jam_selesai`: Periode aktivitas.
- `uraian_kegiatan`: Detail pekerjaan.
- `output`: Hasil kerja (dokumen, aplikasi, dsb).

### `kategori_kegiatan`
Referensi kategori untuk memudahkan filtering (seperti Administrasi, IT, Rapat, dsb).
- Terhubung dengan `jurnal_harian`.

### `pengaturan`
Tabel untuk konfigurasi sistem dan identitas instansi.
- Menyimpan identitas kepala/pimpinan tertinggi instansi yang akan digunakan secara otomatis pada penandatanganan Laporan PDF/Excel.
- Termasuk penentuan opsi absensi jam atau pengaturan spesifik lainnya.

## 3. Keamanan & Otorisasi (RBAC & Hierarki)

Keamanan akses dalam aplikasi E-Kinerja sangat bertumpu pada **Hierarki Dinamis**.

- **Role-Based Access Control (RBAC)**: Terdapat 3 role utama.
  1. `admin`: Memiliki akses tak terbatas (konfigurasi, manajemen user, pantau semua).
  2. `pimpinan`: Memiliki akses pemantauan (monitoring dan laporan) seluruh organisasi secara menyeluruh, tetapi umumnya tidak melakukan manajemen pengaturan teknis sistem.
  3. `karyawan`: Secara default hanya bisa memantau dan mencetak laporan milik dirinya sendiri, **KECUALI** jika ia juga ditunjuk sebagai atasan.

- **Dynamic Hierarchical Routing (`atasan_id`)**:
  - Jika seorang Karyawan (A) memiliki bawahan (B dan C), maka Karyawan A bertindak sebagai Supervisor/Atasan.
  - Pada Controller `Monitoring` dan `Laporan`, terdapat logika *Recursive Query* di `UserModel->getBawahanIds()`.
  - Supervisor berhak melihat aktivitas, laporan, dan evaluasi AI khusus untuk jaring bawahannya secara otomatis tanpa perlu mengubah role-nya menjadi pimpinan.

## 4. Dependensi Utama (Libraries)

Aplikasi ini sangat bergantung pada beberapa library pihak ketiga:

1. **Dompdf (`dompdf/dompdf`)**: 
   - Digunakan pada controller `Laporan.php`. Bertanggung jawab atas konversi tampilan HTML (berisi matriks jurnal harian) menjadi dokumen PDF dengan format legal (F4/A4) dan peletakan tanda tangan multi-tier.
2. **PhpSpreadsheet (`phpoffice/phpspreadsheet`)**: 
   - Digunakan untuk ekspor laporan berformat Excel (`.xlsx`), sehingga administrator atau atasan dapat melakukan perhitungan lanjutan.
3. **Groq API**:
   - Diimplementasikan dalam modul `Monitoring.php`. Melakukan parsing dan pengiriman data rekapan harian (Prompt Engineering) melalui API Endpoint secara cURL ke Llama-3 milik Groq.
   - Hasilnya dirender langsung di halaman untuk memberikan umpan balik, sentimen aktivitas, atau resume otomatis kinerja secara real-time.
