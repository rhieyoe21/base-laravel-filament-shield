# Base Aplikasi Laravel 13 & Filament 5

Base aplikasi dibangun menggunakan **Laravel 13** dan **Filament 5**.

## Tech Stack

| Layer         | Teknologi                           |
| ------------- | ----------------------------------- |
| Framework     | Laravel 13                          |
| Admin Panel   | Filament 5                          |
| Authorization | Filament Shield (Spatie Permission) |
| Database      | SQLite (default) / MySQL            |
| Frontend      | Tailwind CSS 4, Vite 8              |
| Testing       | Pest 4                              |
| PHP           | 8.3+                                |

## Fitur

- **Admin Panel** — Dashboard administrasi berbasis Filament di `/admin`
- **Manajemen Role & Permission** — Kontrol akses granular menggunakan Filament Shield
- **Autentikasi** — Sistem login terintegrasi Filament
- **Locale Indonesia** — Timezone `Asia/Jakarta`, locale `id`

## Persyaratan

- PHP >= 8.3
- Composer
- Node.js & NPM
- SQLite (bawaan) atau MySQL/MariaDB

## Instalasi

```bash
# Clone repository
git clone <repository-url> sks
cd sks

# Install dependencies & setup otomatis
composer run setup
```

Perintah `composer run setup` akan secara otomatis:

1. Install dependency PHP (`composer install`)
2. Copy `.env.example` → `.env` (jika belum ada)
3. Generate application key
4. Jalankan migrasi database
5. Install dependency NPM
6. Build asset frontend

### Setup Manual

```bash
# Install dependency PHP
composer install

# Copy konfigurasi environment
cp .env.example .env

# Generate application key
php artisan key:generate

# Jalankan migrasi
php artisan migrate

# Install dependency NPM & build asset
npm install
npm run build
```

## Menjalankan Aplikasi

```bash
# Jalankan server development (Laravel + Queue + Vite sekaligus)
composer run dev
```

Perintah ini menjalankan tiga proses secara bersamaan:

- **Server** — `php artisan serve` di `http://localhost:8000`
- **Queue** — `php artisan queue:listen`
- **Vite** — Hot module replacement untuk asset frontend

Akses admin panel di: `http://localhost:8000/admin`

## Testing

```bash
# Jalankan semua test
composer run test

# Atau langsung dengan artisan
php artisan test --compact

# Filter test tertentu
php artisan test --compact --filter=NamaTest
```

## Struktur Proyek

```
sks/
├── app/
│   ├── Filament/          # Resource, Page, & Widget Filament
│   ├── Http/Controllers/  # Controller
│   ├── Models/            # Eloquent Model
│   ├── Policies/          # Authorization Policy
│   └── Providers/
│       └── Filament/      # AdminPanelProvider
├── database/
│   ├── factories/         # Model Factory
│   ├── migrations/        # Database Migration
│   └── seeders/           # Database Seeder
├── resources/
│   ├── css/               # Stylesheet (Tailwind CSS)
│   ├── js/                # JavaScript
│   └── views/             # Blade Template
├── routes/
│   └── web.php            # Route definisi
└── tests/                 # Pest Test
```

## Konfigurasi

Salin `.env.example` ke `.env` dan sesuaikan:

| Variable        | Default            | Keterangan      |
| --------------- | ------------------ | --------------- |
| `APP_NAME`      | `Laravel`          | Nama aplikasi   |
| `APP_URL`       | `http://localhost` | URL aplikasi    |
| `APP_LOCALE`    | `id`               | Bahasa default  |
| `APP_TIMEZONE`  | `Asia/Jakarta`     | Zona waktu      |
| `DB_CONNECTION` | `sqlite`           | Driver database |

## Code Style

Proyek ini menggunakan [Laravel Pint](https://laravel.com/docs/pint) untuk memastikan konsistensi code style:

```bash
# Format semua file PHP yang berubah
vendor/bin/pint --dirty
```

## Lisensi

Proyek ini bersifat privat dan tidak untuk distribusi publik.
