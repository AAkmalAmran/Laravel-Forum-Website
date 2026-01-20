# Sistem Aspirasi & Forum Diskusi Mahasiswa (U-Voice)

Repository ini berisi aplikasi web berbasis Laravel yang dirancang sebagai wadah bagi mahasiswa untuk menyampaikan aspirasi, berdiskusi dalam forum terbuka, serta mendapatkan berita terkini seputar kampus. Sistem ini memfasilitasi komunikasi dua arah antara mahasiswa dan administrator kampus.

## Anggota Kelompok 1 (SI4708)

| No | Nama | NIM |
| :--- | :--- | :--- |
| 1 | **Ahmad Akmal Amran** | 102022300010 |
| 2 | **Rahmania Anggraini** | 102022300034 |
| 3 | **Raafi Naufal Fadhillah** | 102022300053 |
| 4 | **Hanif Irsaddul Fikri** | 102022300072 |
| 5 | **Annisa Fatimatus Zahro** | 102022330350 |

## Fitur & Karakteristik

Aplikasi ini memiliki dua hak akses utama (**Admin** dan **Mahasiswa**) dengan fitur-fitur sebagai berikut:

### 1. Modul Autentikasi & Keamanan
* **Login & Register:** Dilengkapi dengan validasi **Google reCAPTCHA** untuk mencegah spam.
* **Role-Based Access Control (RBAC):** Middleware memisahkan akses antara Admin dan Mahasiswa.

### 2. Modul Aspirasi
* **Mahasiswa:** Dapat membuat (Create) dan melihat (Read) aspirasi yang diajukan.
* **Admin:** Memiliki kontrol penuh untuk melihat, menghapus, dan **memperbarui status aspirasi** (Pending, Diproses, Selesai).
* **Komentar:** Diskusi interaktif pada setiap aspirasi.

### 3. Modul Forum Diskusi
* **Voting System:** Fitur **Upvote** dan **Downvote** untuk menaikkan topik populer.
* **Interaksi:** Mahasiswa dapat membuat topik diskusi baru dan berinteraksi melalui komentar.

### 4. Modul Berita & Informasi
* **Berita Kampus:** Integrasi informasi terkini (mendukung integrasi API eksternal seperti CNN ID).
* **Komentar Berita:** Mahasiswa dapat berdiskusi pada kolom komentar berita.

### 5. Manajemen User (Admin)
* Admin dapat memantau dan menghapus pengguna yang melanggar aturan komunitas.

## Daftar Operasi CRUD

| Fitur | Create (Buat) | Read (Lihat) | Update (Ubah) | Delete (Hapus) | Keterangan |
| --- | --- | --- | --- | --- | --- |
| **Aspirasi** | (Mhs) | (All) | (Status oleh Admin) | (Admin) | Admin kelola status |
| **Forum** | (Mhs) | (All) | - | (Owner) | Termasuk Upvote/Downvote |
| **Komentar** | (All) | (All) | - | (Owner/Admin) | Pada Berita & Aspirasi |
| **Profil** | - | (Mhs) | (Mhs) | (Mhs) | Edit data diri |
| **Users** | (Register) | (Admin) | - | (Admin) | Admin manajemen user |
| **Berita** | (Admin) | (All) | (Admin) | (Admin) | Resource Controller |

## Cara Menjalankan Project

Ikuti langkah-langkah berikut untuk menjalankan proyek di komputer lokal:

### 1. Persiapan Lingkungan

Pastikan Anda telah menginstal:

* PHP >= 8.1
* Composer
* MySQL

### 2. Instalasi

```bash
# Clone repository
git clone https://github.com/AAkmalAmran/student-aspiration-forum-system.git

# Masuk ke direktori
cd student-aspiration-forum-system

# Install dependency PHP
composer install

```

### 3. Konfigurasi Environment

Salin file `.env.example` menjadi `.env` dan atur konfigurasi database serta reCAPTCHA.

```bash
cp .env.example .env

```

**Penting:** Buka file `.env` dan isi bagian berikut:

```env
DB_DATABASE=nama_database_anda
DB_USERNAME=root
DB_PASSWORD=

APP_LOCALE=id

# Konfigurasi reCAPTCHA (Dapatkan key dari Google)
NOCAPTCHA_SITEKEY=your_site_key
NOCAPTCHA_SECRET=your_secret_key

```

### 4. Setup Database

```bash
# Generate App Key
php artisan key:generate

# Migrasi dan Seed data awal (User dummy, dll)
php artisan migrate:fresh --seed

```

### 5. Link Storage & Run

```bash
# Menghubungkan folder storage gambar ke public
php artisan storage:link

# Jalankan server
php artisan serve

```

Akses aplikasi di: `http://localhost:8000`

## Kredit API & Library

* **Security:** [no-captcha](https://github.com/anhskohbo/no-captcha) (Google reCAPTCHA)
* **News Data:** [CNN Indonesia API](https://github.com/rizki4106/cnnindonesia-news-api)
