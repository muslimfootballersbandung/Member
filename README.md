# Komunitas Bola

Aplikasi open list event dan rekrut member. Halaman di GitHub Pages, data di Firebase (Firestore).
Selama `apiKey` di bagian atas skrip `index.html` masih kosong, aplikasi berjalan dalam mode demo.

## Pasang Firebase

1. Buka https://console.firebase.google.com dan buat proyek baru. Paket gratis (Spark) cukup, Google Analytics tidak perlu.
2. **Firestore Database** > Create database > lokasi `asia-southeast2 (Jakarta)` > production mode.
3. **Authentication** > Sign-in method > aktifkan **Email/Password**. Lalu di tab Users, tambahkan akun admin dan salin **User UID**-nya.
4. **Firestore** > tab Rules: tempel isi `firestore.rules`, ganti `GANTI_DENGAN_UID_ADMIN` dengan UID tadi, lalu Publish.
5. **Project settings** > Your apps > ikon web `</>` > daftarkan aplikasi, lalu salin `apiKey`, `authDomain`, `projectId`, dan `appId` ke `konfigurasi` di `index.html`.

Nilai konfigurasi itu boleh publik. Yang melindungi data adalah `firestore.rules`. Jangan pernah menyimpan kata sandi admin di repo ini.

## Terbitkan di GitHub Pages

Settings > Pages > Source: Deploy from a branch > pilih `main` dan `/ (root)` > Save.
Di paket GitHub gratis, repo harus publik.

## Berkas

| Berkas | Isi |
|---|---|
| `index.html` | Seluruh aplikasi: tampilan, aturan open list, Firebase, dan mode demo |
| `firestore.rules` | Aturan keamanan database, ditempel manual di Firebase Console |
