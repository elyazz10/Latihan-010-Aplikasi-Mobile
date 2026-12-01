# Tugas Aplikasi Mobile - Pertemuan 10
**Dasar-Dasar REST API & Backend Notification API (Python Flask + MySQL + FCM HTTP v1)**.

- **Nama:** Ahmad Ilyas
- **NIM:** 1125170130
- **Kelas:** TI25KS
- **Prodi:** Teknik Informatika

---

## Tentang Project
Project ini lanjutan dari aplikasi Flutter kemarin (Firebase Auth & Push Notification FCM). Kalau sebelumnya kirim notifikasi masih harus copas FCM token secara manual, dsini dibuat backend REST API pakai **Python Flask** dan database **MySQL (Laragon)** lengkap dengan **Web Admin**. Jadi data user, token device HP, dan riwayat notifikasi semuanya tersimpan rapi di database.

---

## Latihan Dasar HTTP Request di Postman
File export hasil praktik dasar API menggunakan API publik `https://jsonplaceholder.typicode.com` ada di [pertemuan 10.postman_collection.json](pertemuan%2010.postman_collection.json).

Di dalam collection tersebut ada 6 request yang dicoba:
- **get daftar data** (`GET /posts`) — mengambil seluruh daftar data posts (status `200 OK`).
- **get 1 data** (`GET /posts/1`) — mengambil 1 data spesifik berdasarkan ID lewat path parameter.
- **get dengan filter** (`GET /posts?userId=1`) — memfilter data menggunakan query parameter `userId=1`.
- **post membuat data** (`POST /posts`) — mengirim body JSON untuk membuat data baru (status `201 Created`).
- **put** (`PUT /posts/1`) — mengubah isi data pada resource `/posts/1` dengan body JSON baru (`200 OK`).
- **delete** (`DELETE /posts/1`) — menghapus data pada resource `/posts/1` (`200 OK`).

---

## Alur Pengujian & Bukti Screenshot

### 1. Tambah Data User & Hubungkan Device di MySQL (HeidiSQL)
Selain 5 user contoh bawaan dari `seed.sql`, saya menambahkan 2 user baru ke tabel `users`:
- **Ahmad Ilyas** (`id: 11`, NIM `1125170130`, email `kcelyaz@test.com`) beserta `firebase_uid` dari akun Firebase saya.
- **Maharani kusuma dewi** (`id: 13`, NIM `1124160211`, email `kusumatest@gmail.com`) untuk sekalian uji coba kirim notifikasi ke device teman.

![Tabel Users di HeidiSQL](screenshots/db_users.jpg)

Setelah itu, kedua HP dihubungkan ke tabel `devices` lewat kolom `user_id`:
- **Vivo V30E** (`user_id: 11`) — HP saya sendiri yang terinstall aplikasi Flutter dari project Firebase ini.
- **Infinix** (`user_id: 13`) — HP teman untuk bahan uji coba kirim ke token lain.

![Tabel Devices di HeidiSQL](screenshots/db_devices.jpg)

---

### 2. Cek Data User & Device di Web Admin (`/users` & `/devices`)
Setelah server Flask jalan di `http://localhost:5000` dan API Key disimpan, data dari database MySQL langsung tampil di menu **Data User**. Sekarang total ada **7 user**, dan akun **Ahmad Ilyas** serta **Maharani kusuma dewi** sama-sama tercatat punya **1 device**.

![Data User di Web Admin](screenshots/web_data_user.jpg)

Di menu **Device** (`http://localhost:5000/devices`), kedua HP yang terdaftar (**Vivo V30E** dan **Infinix**) beserta potongan FCM token dan platform-nya juga langsung muncul.

![Device Terdaftar di Web Admin](screenshots/web_devices.jpg)

---

### 3. Kirim Notifikasi dari Web Admin (`/`)
Pengujian kirim notifikasi dari halaman utama Web Admin ke akun sendiri dengan mengisi:
- **Kirim ke:** Satu user — `Ahmad Ilyas (kcelyaz@test.com · 1 device)`
- **Judul:** `INFO DARURAT!!!!!`
- **Isi Pesan:** `HIHUUUUUU PRANKKK EAKK`
- **URL Gambar:** https://i.ibb.co.com/wNySQfsv/Whats-App-Image-2026-12-01-at-19-53-31.jpg
- **Data Tambahan:** `kategori=pengumuman`

![Form Kirim Notifikasi Web Admin](screenshots/web_kirim_notif.jpg)

---

### 4. Bukti Request & Response Berhasil (`POST /api/notifications`)
Begitu tombol **Kirim Notifikasi** ditekan, Web Admin memanggil endpoint `POST /api/notifications`.
- Pada bagian **Request**, payload JSON dikirim ke `target_type: "user"` dengan `user_id: 11`.
- Pada bagian **Response**, server mengembalikan `success: true` dengan pesan `"Notifikasi disimpan & dikirim"`, `recipient_count: 1`, `sent_count: 1`, `failed_count: 0`, dan `status: 200` dari FCM ke `kcelyaz@test.com`.

![Request dan Response Pengiriman Notifikasi](screenshots/web_request_response.jpg)

---

### 5. Notifikasi Berhasil Masuk ke HP (Vivo V30E)
Notifikasi yang dikirim dari Web Admin langsung masuk secara real-time di status bar HP Vivo V30E lengkap dengan judul, isi pesan, dan gambarnya.

<p align="center">
  <img src="screenshots/hp_notif_masuk.jpg" width="300" alt="Notifikasi Masuk di HP">
</p>

---

### 6. Uji Coba Kirim ke Token Beda Project Firebase (Error `403 SENDER_ID_MISMATCH`)
Saya juga sempat mencoba kirim notifikasi ke user kedua (**Maharani kusuma dewi**, `user_id: 13`, HP Infinix) dari Web Admin dengan judul `TEST` dan isi pesan `WOI`.

![Form Kirim Notifikasi ke User Kedua](screenshots/web_kirim_notif_gagal.jpg)

Pas dicek di panel **Response**, notifikasinya tetap kesimpan di database, tapi pengiriman push FCM-nya gagal (`sent_count: 0`, `failed_count: 1`) dengan status **`403 PERMISSION_DENIED`** dan kode error **`SENDER_ID_MISMATCH`**.

![Response Error 403 SENDER_ID_MISMATCH](screenshots/web_response_mismatch.jpg)

**Kenapa bisa gagal?**  
Ternyata token FCM dari HP Infinix tersebut diambil dari aplikasi dengan **project Firebase yang berbeda**, sedangkan `service-account.json` di backend ini cuma punya izin ngirim ke aplikasi yang satu project Firebase (`flutter-projectse1-74942`). Jadi biar bisa tembus `200 OK`, HP penerima harus install APK yang nyambung ke project Firebase yang sama.

---

## Ringkasan Endpoint Backend
- **Umum (tanpa header):** `GET /api/health` untuk cek status server.
- **Admin API (header `X-API-Key`):**
  - `GET /api/stats` — ringkasan jumlah user, device, dan notifikasi.
  - `GET / PUT / DELETE /api/users` — kelola data user (support filter `search`, `prodi`, `role`, `angkatan`).
  - `GET /api/prodi` — daftar prodi untuk dropdown.
  - `GET / DELETE /api/devices` — daftar & hapus device terdaftar.
  - `GET / POST /api/notifications` — kirim notifikasi ke FCM sekaligus simpan riwayat ke database.
- **Mobile API (header `Authorization: Bearer <Firebase ID Token>`):**
  - `POST /api/me/login`, `GET / PUT /api/me`, `POST / DELETE /api/me/devices`, `GET /api/me/notifications`, `PATCH /api/me/notifications/<id>/read` (untuk integrasi aplikasi Flutter di pertemuan selanjutnya).

---

## Cara Menjalankan

1. Jalankan MySQL di **Laragon** (*Start All*), lalu import database `schema.sql` dan `seed.sql` lewat HeidiSQL atau terminal:
   ```bash
   mysql -u root < schema.sql
   mysql -u root < seed.sql
   ```
2. Salin `.env.example` menjadi `.env`, lalu isi `ADMIN_API_KEY`.
3. Pastikan file `service-account.json` dari Firebase sudah ditaruh di folder `notification_api/`.
4. Buat virtual environment, install dependensi, dan jalankan server:
   ```bash
   python -m venv venv
   venv\Scripts\activate
   pip install -r requirements.txt
   python app.py
   ```
5. Buka browser ke `http://localhost:5000`, masukkan API Key yang ada di `.env` pada kotak pojok kanan atas, lalu klik **Simpan**.
