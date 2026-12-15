# 🔐 Laravel JWT Auth & Todo REST API

Backend REST API berbasis Laravel yang mengimplementasikan autentikasi berbasis token menggunakan **JSON Web Token (JWT)** untuk mengamankan *endpoint* manajemen *Todo*.

## ✨ Fitur Utama
* **Autentikasi JWT (`AuthController.php`):** Registrasi pengguna, login untuk mendapatkan *access token*, pengecekan profil, serta logout/invalidasi token.
* **Endpoint Terproteksi (`TodoController.php`):** Pengelolaan data *Todo* yang hanya dapat diakses oleh pengguna terautentikasi menggunakan *Bearer Token*.
* **Arsitektur RESTful:** Pemisahan *routing* API (`routes/api.php`), *middleware* autentikasi, dan konfigurasi JWT (`config/jwt.php`).

## 🛠️ Tech Stack
* **Framework:** Laravel (PHP)
* **Autentikasi:** JWT Auth (`config/jwt.php`)
* **Database:** MySQL *(sesuaikan jika memakai SQLite/PostgreSQL)*
* **Tools Testing:** Postman / Insomnia

## 🚀 Cara Menjalankan Proyek (Lokal)

### Prasyarat
* PHP >= 8.1
* Composer
* MySQL / XAMPP / Laragon

### Langkah Instalasi
1. *Clone* repositori ini:
   ```bash
   git clone [https://github.com/](https://github.com/)[username-github]/[nama-repo].git
   cd [nama-repo]
