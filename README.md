# Tugas Pemrograman Mobile - Pertemuan 10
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
Selain 5 user contoh bawaan dari `seed.sql`, saya menambahkan data user atas nama sendiri (**Ahmad Ilyas**, NIM `1125170130`, email `kcelyaz@test.com`) beserta `firebase_uid` dari akun Firebase ke tabel `users`.

![Tabel Users di HeidiSQL](screenshots/db_users.jpg)

Setelah itu, perangkat HP saya (**Vivo V30E**) beserta FCM token dari aplikasi Flutter kemarin dihubungkan ke `user_id` milik Ahmad Ilyas di tabel `devices`.

![Tabel Devices di HeidiSQL](screenshots/db_devices.jpg)

---

### 2. Cek Data User di Web Admin (`/users`)
Setelah server Flask dijalankan di `http://localhost:5000` dan API Key disimpan, data dari database MySQL langsung tampil di menu **Data User**. Akun **Ahmad Ilyas** sudah muncul dengan keterangan **1 device** terdaftar.

![Data User di Web Admin](screenshots/web_data_user.jpg)

---

### 3. Kirim Notifikasi dari Web Admin (`/`)
Pengujian kirim notifikasi dari halaman utama Web Admin dengan mengisi:
- **Kirim ke:** Satu user — `Ahmad Ilyas (kcelyaz@test.com · 1 device)`
- **Judul:** `INFO DARURAT!!!!!`
- **Isi Pesan:** `HIHUUUUUU PRANKKK EAKK`
- **URL Gambar:** Link gambar banner
- **Data Tambahan:** `kategori=pengumuman`

![Form Kirim Notifikasi Web Admin](screenshots/web_kirim_notif.jpg)

---

### 4. Bukti Request & Response (`POST /api/notifications`)
Begitu tombol **Kirim Notifikasi** ditekan, Web Admin memanggil endpoint `POST /api/notifications`.
- Pada bagian **Request**, terlihat payload JSON dikirim ke `target_type: "user"` dengan `user_id: 11`.
- Pada bagian **Response**, server mengembalikan `success: true` dengan pesan `"Notifikasi disimpan & dikirim"`, `recipient_count: 1`, `sent_count: 1`, `failed_count: 0`, dan `status: 200` dari FCM ke `kcelyaz@test.com`.

![Request dan Response Pengiriman Notifikasi](screenshots/web_request_response.jpg)

---

### 5. Notifikasi Berhasil Masuk ke HP (Vivo V30E)
Notifikasi yang dikirim dari Web Admin langsung masuk secara real-time di status bar HP Android lengkap dengan judul, isi pesan, dan gambarnya.

<p align="center">
  <img src="screenshots/hp_notif_masuk.jpg" width="300" alt="Notifikasi Masuk di HP">
</p>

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
