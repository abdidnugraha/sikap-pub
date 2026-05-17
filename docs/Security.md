# 🛡️ Benteng Keamanan (Security)

Aplikasi E-Kinerja bukan sekedar aplikasi rekap biasa. Karena menyimpan data internal yang konfidensial, kami membungkusnya dengan perlindungan tingkat tinggi ala CodeIgniter 4.

> [!IMPORTANT]  
> Tidak ada aplikasi yang 100% aman, namun penerapan *best-practice* di bawah ini telah mengeliminasi 99% serangan umum.

## 1. 🚦 *The Bouncer*: Route Filters
Semua area sensitif dijaga ketat oleh *Middleware* (`auth` filter).
- **Coba tebak URL?** 👉 Langsung ditendang ke halaman Login!
- **User biasa akses `/users`?** 👉 Tembok akses ditutup (*Access Denied*).

## 2. 🔐 Kriptografi Password
Masa lalu `MD5` sudah mati! Aplikasi ini menggunakan fungsi bawaan PHP terbaru:
```php
password_hash($password, PASSWORD_DEFAULT);
```
Bahkan pembuat aplikasi pun tidak akan tahu apa *password* pegawainya.

## 3. 🛑 Anti *Maling Data* (CSRF & XSS)
| Tipe Serangan | Perlindungan Kami |
| :--- | :--- |
| **CSRF** | Setiap formulir dibekali token unik `<?= csrf_field() ?>`. Jika *hacker* mengirim formulir dari web lain, server akan menolak mentah-mentah! |
| **XSS** | Input usil berisi `<script>alert('hack')</script>` akan mati kutu karena fungsi render menggunakan `esc($text)`. |

## 4. 🚷 Data Isolation (Isolasi Ketat)
Di model Jurnal, semua kueri *Update* dan *Delete* diikat kuat dengan ID Session pengguna.
> [!NOTE]  
> Pegawai A **TIDAK MUNGKIN** bisa menghapus atau melihat jurnal rahasia Pegawai B walau mencoba main curang di parameter URL.

## 5. 🔑 Brankas API Key
Kunci rahasia untuk memanggil AI (GROQ) tidak pernah nongkrong di *source code*. Semuanya dikunci di brankas file `.env` yang tidak akan ikut ter-*upload* jika aplikasi dibagikan.
