# Notification API & Web Admin (Flask + MySQL + FCM)

- **Nama:** Anom Rizqi
- **NIM:** 1124160146

Backend Python Flask yang terhubung ke database MySQL (`kampus_notif`) dan Firebase Cloud Messaging (FCM HTTP v1) untuk melayani Web Admin serta aplikasi mobile Flutter.

---

## Struktur Project

```text
notification_api/
├── app.py                        # Entry point Flask, registrasi blueprint & error handler
├── config.py                     # Load konfigurasi dari file .env
├── db.py                         # Koneksi MySQL (PyMySQL) & fungsi helper query
├── auth.py                       # Autentikasi X-API-Key (admin) & Bearer Firebase Token (mobile)
├── fcm.py                        # Pengiriman push notifikasi ke FCM HTTP v1
├── responses.py                  # Format response JSON standar {success, message, data}
├── routes/
│   ├── admin_api.py              # Endpoint REST API untuk Web Admin (/api/...)
│   ├── mobile_api.py             # Endpoint REST API untuk Flutter (/api/me/...)
│   ├── web.py                    # Routing halaman HTML Web Admin
│   └── helpers.py                # Validasi & formatting data
├── templates/
│   ├── base.html                 # Layout utama & navbar input API Key
│   ├── send.html                 # Halaman utama kirim notifikasi (/)
│   ├── users.html                # Halaman kelola data user (/users)
│   ├── devices.html              # Halaman daftar device & FCM token (/devices)
│   └── history.html              # Halaman riwayat notifikasi (/history)
├── static/
│   ├── api.js                    # Helper fetch API dari browser
│   └── style.css                 # Styling tampilan Web Admin
├── img/                          # Dokumentasi screenshot hasil pengujian
├── schema.sql                    # Struktur tabel database kampus_notif
├── seed.sql                      # Data awal / dummy user
├── requirements.txt              # Daftar library Python
├── day10.postman_collection.json # Koleksi pengujian endpoint di Postman
├── Dockerfile                    # Konfigurasi image Flask
├── docker-compose.yml            # Setup container MySQL + Flask API
└── .env.example                  # Contoh konfigurasi environment
```

---

## Cara Menjalankan

### 1. Persiapan Database (MySQL / Laragon)
1. Nyalakan **MySQL** di Laragon (*Start All*).
2. Import `schema.sql` dan `seed.sql` lewat HeidiSQL / phpMyAdmin atau terminal:
   ```bash
   mysql -u root < schema.sql
   mysql -u root < seed.sql
   ```

### 2. Konfigurasi `.env` & Firebase
1. Salin `.env.example` menjadi `.env`:
   ```bash
   copy .env.example .env
   ```
2. Isi `ADMIN_API_KEY` dan sesuaikan koneksi database MySQL di `.env`.
3. Taruh file `service-account.json` dari Firebase Console di dalam folder project ini.

### 3. Install Dependency & Jalankan Server
```bash
python -m venv venv
venv\Scripts\activate
pip install -r requirements.txt
python app.py
```
Buka `http://localhost:5000` di browser, isi **API Key** di kanan atas, lalu klik **Simpan**.

### Alternatif: Docker Compose
```bash
copy .env.example .env
docker compose up --build
```

---

## Ringkasan Endpoint API

| Akses | Header Auth | Endpoint | Fungsi |
|---|---|---|---|
| Publik | - | `GET /api/health` | Cek status server |
| Web Admin | `X-API-Key` | `GET /api/stats` | Statistik jumlah user, device, dan notifikasi |
| Web Admin | `X-API-Key` | `GET/PUT/DELETE /api/users[/<id>]` | Lihat, ubah, atau hapus data user |
| Web Admin | `X-API-Key` | `GET/DELETE /api/devices[/<id>]` | Lihat atau hapus device (FCM token) |
| Web Admin | `X-API-Key` | `GET/POST /api/notifications` | Riwayat & kirim push notifikasi |
| Flutter | `Authorization: Bearer <token>` | `POST /api/me/login` | Sinkronisasi akun saat login Firebase |
| Flutter | `Authorization: Bearer <token>` | `GET/PUT /api/me` | Lihat & update profil sendiri |
| Flutter | `Authorization: Bearer <token>` | `POST/DELETE /api/me/devices` | Simpan / hapus FCM token HP |
| Flutter | `Authorization: Bearer <token>` | `GET/PATCH /api/me/notifications` | Inbox notifikasi & tandai sudah dibaca |

---

## Hasil Pengujian

### 1. Cek Data User & Device di Web Admin (`/users` & `/devices`)

Setelah server Flask jalan di `http://localhost:5000` dan API Key disimpan, data dari database MySQL langsung tampil di menu **Data User**. Total ada **6 user**, dan akun **Anom Rizqi** (`anomrizki745@gmail.com` · NIM `1124160146`) tercatat punya **1 device**.

![Data User](img/users.jpg)

Di menu **Device** (`http://localhost:5000/devices`), HP yang terdaftar (**Android Poco**) beserta potongan FCM token (`dMVfeFlAQpWJ19cHLyVD...`) dan waktu aktifnya juga langsung muncul.

![Device Terdaftar](img/devices.png)

---

### 2. Kirim Notifikasi dari Web Admin (`/`)

Pengujian kirim notifikasi dari halaman utama Web Admin ke akun sendiri dengan mengisi:

- **Kirim ke:** Satu user — `Anom Rizqi — anomrizki745@gmail.com · 1 device`
- **Judul:** `buka cepet penting!!!1`
- **Isi Pesan:** `Notifikasi dari Web Admin`
- **URL Gambar:** gambar lampiran opsional
- **Data Tambahan:** `kategori=pengumuman`

![Kirim Notifikasi](img/send_notif.png)

---

### 3. Riwayat Notifikasi (`/history`) & Tampilan Masuk di HP

Di menu **Riwayat** (`http://localhost:5000/history`), pengiriman notifikasi ke `anomrizki745@gmail.com` tercatat berhasil dengan status Push FCM **`1 ok`**.

![Riwayat Notifikasi](img/history.jpg)

Push notifikasi beserta gambar langsung muncul di HP (aplikasi `flutterday6`):

<p>
  <img src="img/notif_hp.jpg" alt="Notifikasi masuk di HP" width="320">
</p>

---

### 4. Pengujian Endpoint di Postman

Koleksi request (`day10.postman_collection.json`) di workspace Postman untuk menguji operasi `GET`, `POST`, `PUT`, dan `DELETE`:

![Postman Collection](img/postman.png)
