<div align="center">
  <img src="https://img.shields.io/badge/CodeIgniter-DD4814?style=for-the-badge&logo=codeigniter&logoColor=white" alt="CodeIgniter 4" />
  <img src="https://img.shields.io/badge/PHP-777BB4?style=for-the-badge&logo=php&logoColor=white" alt="PHP" />
  <img src="https://img.shields.io/badge/MySQL-005C84?style=for-the-badge&logo=mysql&logoColor=white" alt="MySQL" />
  <img src="https://img.shields.io/badge/Bootstrap-563D7C?style=for-the-badge&logo=bootstrap&logoColor=white" alt="Bootstrap" />
</div>

<h1 align="center">E-Kinerja</h1>

<h4 align="center">
  Sistem Jurnal Kinerja Harian & Laporan Evaluasi Berbasis CodeIgniter 4
</h4>

<p align="center">
  <a href="#-tentang-proyek">Tentang</a> •
  <a href="#-fitur-unggulan">Fitur Unggulan</a> •
  <a href="#-arsitektur--teknologi">Arsitektur & Teknologi</a> •
  <a href="#-dokumentasi">Dokumentasi</a> •
  <a href="#-instalasi">Instalasi</a>
</p>

---

## 🚀 Tentang Proyek
**E-Kinerja** adalah aplikasi berbasis web yang dirancang untuk memudahkan instansi atau perusahaan dalam memantau, mencatat, dan mengevaluasi kinerja harian pegawai secara real-time. Dibangun menggunakan CodeIgniter 4, aplikasi ini memfasilitasi pelaporan tugas sehari-hari yang akurat serta menyediakan sistem tanda tangan laporan hierarkis untuk mempermudah birokrasi pengesahan.

## ✨ Fitur Unggulan

- **✍️ Daily Logbook**: Pencatatan aktivitas dengan dukungan riwayat *auto-complete*.
- **⏱️ Salin Kemarin (Copy Yesterday)**: Mengisi jurnal secepat kilat untuk pekerjaan yang sifatnya repetitif dengan satu klik.
- **📈 Dynamic Hierarchical Reporting**: Cetak laporan PDF/Excel otomatis dengan *routing* tanda tangan multi-jenjang (Pegawai -> Atasan Langsung -> Pimpinan Tertinggi).
- **🤖 AI Performance Analysis**: Terintegrasi langsung dengan **Groq API (Llama 3)** untuk memberikan rangkuman kualitas dan kuantitas kinerja bawahan secara otomatis (berbasis NLP).
- **🔒 Role-Based Access & Recursive Monitoring**: Staf pengawas (*Supervisor/Atasan*) hanya dapat memantau staf di garis komandonya tanpa bisa melihat divisi lain, sementara Admin/Pimpinan memiliki *Helicopter View*.

## 🛠 Arsitektur & Teknologi

E-Kinerja menggunakan pola arsitektur **Model-View-Controller (MVC)** yang solid, didukung oleh sejumlah pustaka kelas industri:

- **Framework**: CodeIgniter 4
- **Database**: MySQL (MariaDB)
- **Frontend**: Bootstrap 5, AJAX / jQuery
- **Library PDF**: Dompdf (Render Dokumen Legal F4)
- **Library Excel**: PhpSpreadsheet (Export Raw Data)
- **Kecerdasan Buatan**: Groq API (Llama-3 LLM)

## 📚 Dokumentasi

Silakan telusuri folder `docs/` untuk memahami cara kerja sistem di tingkat yang lebih dalam:

- 🏗️ [**System Documentation**](docs/SystemDocumentation.md) - Arsitektur, Skema Tabel, RBAC & Dependensi.
- ⚙️ [**Features**](docs/Features.md) - Rincian dan *breakdown* kapabilitas fungsional aplikasi.
- 🔄 [**Workflow**](docs/Workflow.md) - Alur operasional operasional Harian, Supervisi, hingga Pelaporan.
- 🗺️ [**Roadmap**](docs/Roadmap.md) - Status terkini serta visi pengembangan jangka pendek hingga panjang.

## 💻 Instalasi

Ikuti langkah-langkah di bawah ini untuk menjalankan aplikasi secara lokal (XAMPP / Laragon):

1. **Clone Repository**
   ```bash
   git clone https://github.com/username/kinerja.git
   cd kinerja
   ```

2. **Instalasi Dependencies (Composer)**
   Pastikan Anda sudah memasang [Composer](https://getcomposer.org/).
   ```bash
   composer install
   ```

3. **Konfigurasi Database (.env)**
   *Copy* file `env` bawaan CI4 menjadi `.env`.
   ```bash
   cp env .env
   ```
   Buka file `.env`, sesuaikan nama database dan URL (jika perlu). Jangan lupa set mode `development` agar error mudah dilacak.
   ```env
   CI_ENVIRONMENT = development

   database.default.hostname = localhost
   database.default.database = db_ekinerja
   database.default.username = root
   database.default.password = 
   database.default.DBDriver = MySQLi
   
   # GROQ AI CONFIG
   GROQ_API_KEY = gsk_masukkan_api_key_anda_disini
   ```

4. **Import Database**
   Buat database baru (misalnya `db_ekinerja`) di phpMyAdmin.
   Lalu import file `db_ekinerja.sql` yang berada di *root folder* ke dalam database tersebut.

5. **Jalankan Aplikasi**
   ```bash
   php spark serve
   ```
   Aplikasi dapat diakses melalui `http://localhost:8080/`.

---
<div align="center">
  <sub>Dibangun dengan ❤️ & ☕ untuk penyederhanaan birokrasi kinerja.</sub>
</div>
