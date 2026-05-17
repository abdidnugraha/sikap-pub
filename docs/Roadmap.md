# Roadmap Sistem E-Kinerja

Dokumen ini berisi pencapaian pengembangan sistem saat ini dan gambaran tentang visi perbaikan dan penambahan fitur pada masa mendatang.

## Status Saat Ini (Versi 1.0)
Sistem **E-Kinerja v1.0** telah beroperasi dengan lancar dalam menjalankan *core-business* pencatatan log harian. Fitur yang sepenuhnya fungsional:
- Perekaman jurnal kinerja secara *real-time*.
- Fitur *Copy Yesterday* untuk pekerjaan monoton/repetitif.
- Implementasi RBAC dan *Recursive Hierarchical Permissions* untuk atasan dan bawahan.
- *Dynamic Routing* penandatanganan PDF & Excel (Dompdf & PhpSpreadsheet).
- Integrasi *Groq AI (Llama-3)* untuk analisis sentimen kinerja bulanan secara instan.

## Short-Term Goals (Fase 1: Optimasi UI/UX & Stabilitas)
Fokus pada perbaikan pengalaman pengguna dan manajemen kesalahan:
- **Responsive Layout Polish**: Penyempurnaan tampilan pada perangkat *mobile* khususnya pada tabel data yang besar (perbaikan fungsi *horizontal-scroll*).
- **Notifikasi Sistem (Toast/SweetAlert)**: Memperkaya *feedback* visual jika inputan tidak valid atau ketika pengiriman data (AJAX) sukses dilakukan.
- **Peningkatan Prompt AI**: Mempertajam *Prompt Engineering* Llama-3 agar analisis AI bisa lebih terukur, misalnya menghasilkan nilai persentase kedisiplinan dan poin-poin saran berbentuk *bullet*.
- **Bug Squashing**: Penanganan masalah *edge-cases* seperti penginputan waktu yang tumpang tindih.

## Mid-Term Goals (Fase 2: Integrasi Lanjutan)
Fokus pada otomasi dan interkonektivitas ekosistem instansi:
- **Integrasi Mesin Presensi (Fingerprint/Face-Recog)**: Menyambungkan API absensi harian dengan sistem jurnal ini. Jika user absen, jadwal jurnal disesuaikan secara otomatis.
- **Automated Email Reports**: Secara rutin mengirimkan rangkuman Excel (beserta ulasan Groq AI) ke *email* pimpinan setiap tanggal 1 awal bulan tanpa perlu intervensi manual.
- **SSO (Single Sign-On)**: Implementasi OAuth2 atau integrasi dengan *Active Directory (LDAP)* agar pengguna tidak perlu mengingat password baru khusus aplikasi ini.
- **Pemisahan Jurnal Khusus & Lembur**: Membuat tipe jurnal *Overtime* dengan warna dan perhitungan terpisah pada halaman Laporan.

## Long-Term Vision (Fase 3: Smart HR Dashboard)
Visi panjang untuk mengubah aplikasi dari sekadar pencatatan menjadi aplikasi strategis (Bussiness Intelligence):
- **Advanced BI Dashboards**: Menerapkan *chart* interaktif (Apache ECharts/Chart.js) untuk perbandingan produktivitas tahunan antar-divisi.
- **Prediktif Analisis (AI Lanjutan)**: Menjadikan AI tidak hanya menganalisis apa yang sudah terjadi, melainkan juga memprediksi tren performa dan menyarankan alokasi tugas yang paling efisien untuk bulan berikutnya.
- **Progressive Web App (PWA)**: Mengubah sistem E-Kinerja ini menjadi PWA utuh yang dapat diunduh (terinstal) sebagai aplikasi natif di ponsel Android/iOS pegawai untuk mobilitas tingkat tinggi.
