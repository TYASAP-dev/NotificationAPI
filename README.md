Notification API & Web Admin

Backend REST API dan Web Admin berbasis Python Flask, MySQL, dan Firebase Cloud Messaging (FCM) untuk mengelola pengguna, token perangkat, dan pengiriman push notification.

Cara Menjalankan

Database MySQL (Laragon):
Jalankan MySQL lalu import schema.sql dan seed.sql ke database kampus_notif.

Firebase Service Account:
Simpan file service-account.json dari Firebase Console di folder root notification_api/.

Konfigurasi Environment:

cp .env.example .env


Isi ADMIN_API_KEY di dalam file .env.

Install Library & Jalankan Server:

python -m venv venv
.\venv\Scripts\Activate.ps1
pip install -r requirements.txt
python app.py


Akses Web Admin di http://localhost:5000.

Dokumentasi Pengujian

1. Tampilan Web Admin
![Web Admin](notification_api/screenshoot/WebAdmin.png)

2. Pengiriman Notifikasi Berhasil
![Web Admin Berhasil](notification_api/screenshoot/WebAdmin-Berhasil.png)

3. Notifikasi Masuk di Aplikasi Android
![Aplikasi Android](notification_api/screenshoot/Aplikasi.jpeg)
