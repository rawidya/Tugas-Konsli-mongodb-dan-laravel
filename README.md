# Student API — Laravel + MongoDB + JWT

REST API untuk mengelola data siswa yang dibangun dengan **Laravel 12**, **MongoDB** (`mongodb/laravel-mongodb`), dan autentikasi **JWT** (`tymon/jwt-auth`). Dibuat sebagai tugas praktikum Konsentrasi Keahlian.

## ✨ Fitur

- **Autentikasi JWT** — register, login, logout, dan endpoint `GET /api/user` untuk mengambil profil.
- **CRUD Students** — list, detail, tambah, ubah, dan hapus data siswa (tersimpan di koleksi MongoDB `students`).
- **Validasi request** — `StoreStudentRequest` dan `UpdateStudentRequest` memvalidasi field `absen`, `name`, `class_id`, `gender` (`L`/`P`), `birthdate`, `address`, dan `nis` (unik).
- **Endpoint terproteksi** — seluruh route students hanya bisa diakses dengan token Bearer yang valid.

## 🧰 Teknologi

- Laravel 12 (PHP 8.2+)
- MongoDB + `mongodb/laravel-mongodb`
- `tymon/jwt-auth` (JWT authentication)
- Laravel Sanctum
- Scramble (dokumentasi API)

## 🔌 API Endpoints

| Method | Endpoint | Auth | Description |
|---|---|---|---|
| `POST` | `/api/register` | — | Registrasi user baru |
| `POST` | `/api/login` | — | Login, mengembalikan JWT token |
| `GET` | `/api/user` | Sanctum | Data user saat ini |
| `POST` | `/api/logout` | JWT | Logout / invalidate token |
| `GET` | `/api/students` | JWT | Ambil semua siswa |
| `POST` | `/api/students` | JWT | Tambah siswa |
| `GET` | `/api/students/{id}` | JWT | Detail siswa |
| `PUT` | `/api/students/{id}` | JWT | Update siswa |
| `DELETE` | `/api/students/{id}` | JWT | Hapus siswa |

Contoh request login:

```bash
curl -X POST http://localhost:8000/api/login \
  -H "Content-Type: application/json" \
  -d '{"email":"user@example.com","password":"password123"}'
```

Gunakan token yang didapat pada request berikutnya:

```bash
curl http://localhost:8000/api/students \
  -H "Authorization: Bearer <TOKEN>"
```

## 🚀 Cara Menjalankan

### Prasyarat

- PHP 8.2+ dan Composer
- MongoDB yang berjalan di `127.0.0.1:27017`
- Ekstensi PHP MongoDB (`pecl install mongodb`, lalu aktifkan `extension=mongodb` di `php.ini`)

### Instalasi

```bash
git clone https://github.com/rawidya/Tugas-Konsli-mongodb-dan-laravel.git
cd Tugas-Konsli-mongodb-dan-laravel

composer install
cp .env.example .env
php artisan key:generate
php artisan jwt:secret
```

Sesuaikan koneksi MongoDB di `.env`:

```env
DB_CONNECTION=mongodb
DB_HOST=127.0.0.1
DB_PORT=27017
DB_DATABASE=laravel_mongodb
DB_USERNAME=
DB_PASSWORD=
```

Jalankan server:

```bash
php artisan serve
```

## 🗂️ Struktur Penting

```
app/
├── Http/Controllers/Api/      # Login, Register, Logout, Students controllers
├── Http/Requests/Api/         # Validasi Store/Update Student
├── Http/Resources/            # studentsResource
└── Models/                    # students, User (MongoDB + JWT)
routes/api.php                 # Definisi endpoint API
```

## 📄 Lisensi

Dibuat untuk keperluan pembelajaran.
