# lara13

A web application built with **Laravel 13**, **Livewire 4**, **Flux UI**, **Laravel Fortify** (including passkey support), and **Tailwind CSS v4**.

---

## Requirements

Make sure your environment has the following installed before setting up the project:

- **PHP** `>= 8.3` (PHP `8.4` recommended) with required Laravel extensions (`bcmath`, `ctype`, `fileinfo`, `json`, `mbstring`, `openssl`, `pdo`, `pdo_sqlite` or `pdo_mysql`, `tokenizer`, `xml`)
- **Composer** `2.x`
- **Node.js** `>= 22` and **npm**
- **Git**
- **Database**: SQLite (configured by default), or MySQL / PostgreSQL

---

## Quick Start (Recommended)

This repository includes a `composer setup` script that automates dependency installation, `.env` creation, application key generation, database migrations, and asset building.

```bash
# 1. Clone the repository
git clone https://github.com/Hscox/lara13.git
cd lara13

# 2. Run automated setup
composer setup

# 3. Start the development environment
composer dev
```

Once running, open your browser at **http://localhost:8000**.

> **Note:** If `composer setup` reports a missing SQLite database file on your system, create it first with `touch database/database.sqlite` and re-run `php artisan migrate`.

---

## Manual Installation

If you want to configure your database (such as MySQL or PostgreSQL) or other environment variables before running migrations, follow these steps instead:

### 1. Clone the repository

```bash
git clone https://github.com/Hscox/lara13.git
cd lara13
```

### 2. Install PHP & JavaScript dependencies

```bash
composer install
npm install
```

### 3. Configure environment variables

Copy the example environment file and generate an application key:

```bash
cp .env.example .env
php artisan key:generate
```

Open `.env` and update settings for your environment (e.g., `APP_URL`, database credentials, mail settings):

- **Using SQLite (default):**
  ```env
  DB_CONNECTION=sqlite
  ```
  Create the SQLite database file if it does not exist:
  ```bash
  touch database/database.sqlite
  ```

- **Using MySQL / MariaDB:**
  ```env
  DB_CONNECTION=mysql
  DB_HOST=127.0.0.1
  DB_PORT=3306
  DB_DATABASE=your_database
  DB_USERNAME=your_username
  DB_PASSWORD=your_password
  ```

### 4. Run database migrations (and optional seeding)

```bash
php artisan migrate
```

To seed a default test user (`test@example.com` / `password`):

```bash
php artisan db:seed
```

### 5. Build frontend assets

```bash
npm run build
```

---

## Running the Application

### Development

Start all development services (Laravel server, queue worker, Pail logs, and Vite dev server) with one command:

```bash
composer dev
```

Or run the backend and frontend servers in separate terminals:

```bash
php artisan serve
npm run dev
```

### Production Deployment

When deploying to a staging or production server:

1. Point your web server's document root (Nginx / Apache) to the `public/` directory.
2. Set production values in `.env`:
   ```env
   APP_ENV=production
   APP_DEBUG=false
   APP_URL=https://your-domain.com
   ```
3. Install dependencies without dev packages, build assets, migrate, and cache configuration:
   ```bash
   composer install --no-dev --optimize-autoloader
   npm ci
   npm run build
   php artisan migrate --force
   php artisan optimize
   ```
4. Ensure `storage/` and `bootstrap/cache/` are writable by your web server user.

---

## Testing & Code Quality

| Command | Description |
| --- | --- |
| `composer test` | Run all checks: config clear, Pint formatting check, PHPStan analysis, and Pest test suite |
| `php artisan test` | Run the Pest test suite only |
| `composer lint` | Format PHP code with Laravel Pint |
| `composer lint:check` | Check PHP formatting without modifying files |
| `composer types:check` | Run static analysis with PHPStan / Larastan |

---

## Tech Stack

- **Backend:** Laravel 13, Livewire 4, Laravel Fortify
- **Frontend:** Livewire Flux UI, Tailwind CSS v4, Vite Plus
- **Quality & Testing:** Pest 5, Larastan (PHPStan), Laravel Pint

---

## License

This project is open-sourced software licensed under the [MIT license](https://opensource.org/licenses/MIT).

