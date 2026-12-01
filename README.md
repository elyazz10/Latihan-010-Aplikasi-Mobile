# Tugas Pemrograman Mobile - Pertemuan 10
**Dasar-Dasar REST API & Backend Notification API (Python Flask + MySQL + FCM HTTP v1)**.

- **Nama:** Ahmad Ilyas
- **NIM:** 1125170130
- **Kelas:** TI25KS
- **Prodi:** Teknik Informatika

---

## Tentang Project
Project ini lanjutan dari aplikasi Flutter kemarin (Firebase Auth & Push Notification FCM). Kalau sebelumnya kirim notifikasi masih harus copy-paste FCM token secara manual, di pertemuan ini dibangun backend REST API pakai **Python Flask** dan database **MySQL (Laragon)** lengkap dengan **Web Admin**. Jadi data user, token device HP, dan riwayat notifikasi semuanya tersimpan rapi di database.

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
