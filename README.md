# 🐘 WordPress Local Development Setup

Proyek ini adalah instalasi WordPress untuk pengembangan lokal menggunakan **Laragon**.
Tujuannya agar environment pengembangan lebih mudah direplikasi tanpa menyertakan data sensitif.

---

## 🚀 Persyaratan

Sebelum memulai, pastikan sudah terinstal di komputer kamu:

* PHP >= 8.1
* MySQL / MariaDB
* Laragon atau XAMPP
* Git (opsional, untuk clone project)

---

## ⚙️ Langkah Instalasi

### 1. Clone Repository

Clone project ini ke folder `www` (jika pakai Laragon) atau `htdocs` (jika pakai XAMPP):

```bash
git clone https://github.com/FadhlanPutra/GoQurban.git
cd GoQurban
```

---

### 2. Import Database

1. Buka **phpMyAdmin** dari Laragon/XAMPP.
2. Buat database baru, contoh: `goqurban`.
3. Import file `goqurban.sql`.
4. Setelah import database, buat akun admin baru dengan perintah (opsional):
``` sql
INSERT INTO wp_users (...) VALUES (...);
```

---

### 3. Konfigurasi WordPress

1. Duplikat file:

   ```
   wp-config-sample.php → wp-config.php
   ```

2. Edit `wp-config.php`, ubah sesuai database lokal kamu:

   ```php
   define('DB_NAME', 'goqurban');
   define('DB_USER', 'root');
   define('DB_PASSWORD', '');
   define('DB_HOST', 'localhost');
   ```

3. Simpan, lalu pastikan file `wp-config.php` tidak di-commit ke Git (sudah diatur di `.gitignore`).

---

### 4. Jalankan Server Lokal

* Buka **Laragon** atau **XAMPP**, aktifkan Apache & MySQL.
* Akses lewat browser:

  ```
  http://localhost/nama-folder
  ```

Jika tampil halaman WordPress, setup sudah berhasil.

---

> 💡 *Proyek ini dibuat untuk keperluan pembelajaran dan pengembangan lokal. Jangan gunakan kredensial asli atau data sensitif di versi publik.*
