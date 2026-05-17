# 🧪 Laboratorium Pengujian (QA Checklist)

Gunakan daftar *Black-Box Testing* ini sebelum merilis pembaruan (*deployment*) agar bos tidak ngamuk!

## 🛡️ A. Pintu Gerbang (Otentikasi)
- [ ] 🟢 **Akses Masuk:** Login dengan kredensial benar sukses masuk.
- [ ] 🔴 **Ditolak:** Login dengan sandi *ngawur* ditendang balik beserta pesan error.
- [ ] 🔄 **Ganti Sandi:** Profil -> Ganti Password berjalan mulus.
- [ ] 🚪 **Keluar:** Tombol Logout sukses mematikan sesi (*session destroyed*).
- [ ] 🚷 **Cegat Penyusup:** Buka URL `/jurnal` via *Incognito* tanpa login, pastikan dialihkan ke halaman Login.

## 📝 B. Buku Jurnal (Modul Pegawai)
- [ ] ✍️ **Input Baru:** Kegiatan tersimpan dan durasi terhitung akurat!
- [ ] ⏱️ **Peringatan Waktu:** Menulis kegiatan di jam yang sama dengan kegiatan sebelumnya bakal muncul peringatan *Overlap*.
- [ ] ✏️ **Edit & Revisi:** Typo di deskripsi berhasil diperbaiki.
- [ ] 🗑️ **Hapus Data:** Kegiatan berhasil lenyap dari muka bumi.
- [ ] 🚀 **Sihir Copy-Paste:** Tombol "Salin Kemarin" sukses menarik memori kerja kemarin ke hari ini.

## ✅ C. Modul To-Do List
- [ ] ➕ **Tambah Rencana:** *Item* baru muncul di list.
- [ ] 🎯 **Eksekusi (Mark Done):** Centang *item* -> Muncul pop-up isi waktu -> Sukses pindah ke Jurnal.
- [ ] ❌ **Batal:** *Item* berhasil dihapus.

## 👑 D. Modul Singgasana (Admin Area)
- [ ] 👁️ **Akses Eksklusif:** Akun admin bisa masuk `/users`, akun biasa ditendang!
- [ ] 🎭 **Impersonate:** 
  - [ ] Klik `Login As` sukses ganti wajah.
  - [ ] Klik `Stop Impersonating` sukses balik jadi admin.
- [ ] 🤖 **Tes Kecerdasan Buatan (AI):** Memanggil tombol analisa di `/monitoring` berhasil nyambung ke GROQ API dan memberikan respon teks.
- [ ] 🖨️ **Pabrik Ekspor:** Laporan PDF & Excel Global sukses terunduh tanpa ada cacat/corrupt.
