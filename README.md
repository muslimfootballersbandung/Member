# Muslim Footballers Bandung

Aplikasi open list event, pembagian tim, skor, peringkat pemain, dan rekrut member. Halaman di GitHub Pages, data di Firebase (Firestore).
Selama `apiKey` di bagian atas skrip `index.html` masih kosong, aplikasi berjalan dalam mode demo. Tambahkan `?demo` di akhir alamat untuk mencoba tanpa menyentuh data asli.

## Pasang Firebase

1. Buka https://console.firebase.google.com dan buat proyek baru. Paket gratis (Spark) cukup, Google Analytics tidak perlu.
2. **Firestore Database** > Create database > lokasi `asia-southeast2 (Jakarta)` > production mode.
3. **Authentication** > Sign-in method > aktifkan **Google** dan **Email/Password**. Di Settings > Authorized domains, tambahkan alamat situs, misalnya `muslimfootballersbandung.github.io`. Lalu di tab Users, tambahkan akun admin dan salin **User UID**-nya.
4. **Firestore** > tab Rules: tempel isi `firestore.rules`, ganti `GANTI_DENGAN_UID_ADMIN` dengan UID tadi, lalu Publish.
5. **Project settings** > Your apps > ikon web `</>` > daftarkan aplikasi, lalu salin `apiKey`, `authDomain`, `projectId`, dan `appId` ke `konfigurasi` di `index.html`.

Nilai konfigurasi itu boleh publik. Yang melindungi data adalah `firestore.rules`. Jangan pernah menyimpan kata sandi admin di repo ini.

## Saat aturan berubah

Kode di `index.html` terbit otomatis, tetapi `firestore.rules` tidak. Kalau menu Admin menampilkan "Aturan Firebase perlu diperbarui", tekan **Salin aturan** (UID terisi otomatis), tempel di Firebase, lalu Publish.

## Data

| Koleksi | Isi | Bisa dibaca |
|---|---|---|
| `event` | Jadwal, peserta, tim, skor, gol, assist | Semua orang |
| `info/anggota`, `foto`, `statistik` | Nama, posisi, nomor, foto, peringkat per tahun | Semua orang |
| `calon`, `usul`, `rahasia`, `admin` | Nomor WhatsApp pendaftar, usulan profil, level pemain, daftar admin | Admin |

Peringkat dihitung ulang setiap kali admin membuka menu Admin atau mengubah hasil.

## Terbitkan di GitHub Pages

Settings > Pages > Source: Deploy from a branch > pilih `main` dan `/ (root)` > Save.
Di paket GitHub gratis, repo harus publik.

## Berkas

| Berkas | Isi |
|---|---|
| `index.html` | Seluruh aplikasi: tampilan, aturan open list, Firebase, dan mode demo |
| `firestore.rules` | Aturan keamanan database, ditempel manual di Firebase Console |
