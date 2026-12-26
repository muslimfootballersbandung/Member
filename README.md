# Muslim Footballers Bandung

Aplikasi jadwal main, daftar ikut, pembagian tim, skor, peringkat, dan rekrut member.
Halaman di GitHub Pages, data di Firebase (Firestore). Tambahkan `?demo` di akhir alamat untuk mencoba tanpa menyentuh data asli.

## Pasang pertama kali

1. Buka aplikasi dengan `#pasang` di akhir alamat, lalu buat kata sandi admin.
2. Tekan **Salin aturan**, tempel di Firebase (Firestore > Rules) menggantikan isi lama, lalu Publish.
3. Tekan **Periksa lagi**.

Syarat di Firebase: login **Email/Password** aktif (Authentication > Sign-in method).

## Link untuk dibagikan

- Member baru: akhiri alamat dengan `#gabung`
- Member lama, daftar ulang: akhiri alamat dengan `#ulang`

## Kata sandi admin

Semua admin memakai satu kata sandi. Ganti lewat Admin > Ganti kata sandi.
Kalau lupa: di Firebase, Authentication > Users, hapus akun `admin@mfbgd-35746.firebaseapp.com`, lalu segera buat lagi lewat `#pasang`. Data event dan anggota tidak ikut terhapus.

Alamat akun itu dan nilai `konfigurasi` boleh publik. Yang melindungi data adalah kata sandi dan `firestore.rules`. Jangan menyimpan kata sandi di repo ini.

## Data

| Koleksi | Isi | Bisa dibaca |
|---|---|---|
| `event` | Jadwal, peserta, tim, skor, gol, assist | Semua orang |
| `info/anggota`, `foto`, `statistik` | Nama, posisi, nomor, foto, peringkat per tahun | Semua orang |
| `calon`, `usul`, `rahasia` | Nomor WhatsApp pendaftar, daftar ulang dan usulan profil, level dan nomor WhatsApp member | Admin |

Anggota boleh menambah nama baru dan daftar atau batal sampai main dimulai. Selebihnya hanya admin.
Peringkat dihitung ulang setiap kali admin membuka aplikasi atau mengubah hasil.

## Berkas

| Berkas | Isi |
|---|---|
| `index.html` | Seluruh aplikasi. Perubahan di `main` terbit otomatis |
| `firestore.rules` | Aturan keamanan database. Harus ditempel manual di Firebase |
