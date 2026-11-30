# Web Pengirim Notifikasi FCM (PHP)

Web buat kirim notifikasi ke aplikasi, pakai FCM HTTP v1 API.
Kodenya dari code backend materi pertemuan 9.

## File service-account.json

File ini wajib ada, tapi jangan di-commit (sudah masuk `.gitignore`).
Cara dapetinnya:

1. Buka Firebase Console, pilih project `myprojectfirebase-11020`.
2. Project Settings > Service accounts > Generate new private key.
3. File JSON yang ke-download, taruh di folder ini (`backend/php/`).

## Cara jalanin

```bash
cd backend/php
php -S localhost:8000
```

Buka `http://localhost:8000`, terus:

1. Pilih "Satu device (FCM Token)".
2. Tempel FCM token dari aplikasi (kartu FCM Token di halaman Home).
3. Isi judul + isi pesan, klik Kirim Notifikasi.

Buat kirim ke semua device, pilih "Topic" terus isi `kelas`.

## Catatan

- File `.htaccess` di folder ini ngeblok file `.json` biar
  `service-account.json` nggak bisa di-download lewat browser (Apache).
- Kalau muncul `File service-account.json tidak ditemukan`, berarti
  file-nya belum ditaruh di folder ini.
