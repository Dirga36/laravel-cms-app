# Laravel CMS App

A full-stack **Content Management System** built with **Laravel 11**. Users can write and publish blog posts with rich text, organize them into categories, and share them publicly on a discovery feed.

> UI language: Bahasa Indonesia

---

## Features

- **Authentication** — Register, log in, email verification, password reset (Laravel Breeze)
- **Post Management** — Create, edit, delete blog posts with a rich text editor (Quill.js) and thumbnail upload
- **Category Management** — Organize posts by custom categories
- **Public Discovery Feed** — Anyone can browse all published posts without an account
- **User Profiles** — Update name/email, change password, delete account
- **Role System** — `ADMIN` and `READER` roles (AdminMiddleware in place for future access control)
- **Dark Mode** — Toggle available across all pages
- **Responsive UI** — Tailwind CSS + Flowbite components

---

## Tech Stack

| Layer | Technology |
|---|---|
| Framework | Laravel 11 |
| Language | PHP 8.2+ |
| Authentication | Laravel Breeze |
| Database | SQLite (default) · MySQL supported |
| Frontend CSS | Tailwind CSS 4 + Flowbite |
| Reactive JS | Alpine.js 3 |
| Rich Text | Quill.js 2 |
| HTTP Client | Axios |
| Build Tool | Vite 6 |
| Testing | Pest 3 |
| Code Style | Laravel Pint |

---

## Database Schema

```
users
  id · name · email · password · role (ADMIN|READER)
  email_verified_at · remember_token · timestamps

categories
  id · name · user_id → users · timestamps

posts
  id · title · content (longText) · thumbnail
  user_id → users · category_id → categories · timestamps
```

**Relationships:**
- A **User** has many **Posts** and many **Categories**
- A **Category** has many **Posts**
- A **Post** belongs to one **User** and one **Category**

---

## Project Structure

```
app/
  Http/
    Controllers/          # PostController, CategoryController, ProfileController
    Middleware/           # AdminMiddleware
    Requests/             # Form validation (Login, ProfileUpdate)
  Models/                 # User, Post, Category
database/
  migrations/             # users, categories, posts, cache, jobs
  factories/              # UserFactory, PostFactory, CategoryFactory
  seeders/                # UserSeeder, CategorySeeder, PostSeeder
resources/
  views/
    admin/post_CRUD/      # Post list, create, edit pages
    admin/category_CRUD/  # Category list, create, edit pages
    auth/                 # Login, register, password reset
    profile/              # Profile edit
    layouts/              # app, guest, focus layouts
    welcome.blade.php     # Landing page
    dashboard.blade.php   # User dashboard
    discover.blade.php    # Public post feed
    read.blade.php        # Single post view
routes/
  web.php                 # Main routes
  auth.php                # Auth routes
tests/
  Feature/ · Unit/        # Pest test suite
```

---

## Getting Started

### Prerequisites

- [PHP 8.2+](https://www.php.net/)
- [Composer 2.8+](https://getcomposer.org)
- [Node.js 20.x](https://nodejs.org)

### 1. Install dependencies

```bash
npm install
composer install
```

### 2. Create and configure the `.env` file

```bash
# Linux / macOS
cp .env.example .env

# Windows
copy .env.example .env
```

**SQLite (default — no extra config needed):**
```env
DB_CONNECTION=sqlite
```

**MySQL (optional):**
```env
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=laravel_cms
DB_USERNAME=root
DB_PASSWORD=your_password
```

### 3. Generate the application key

```bash
php artisan key:generate
```

### 4. Run database migrations

```bash
php artisan migrate
```

### 5. Start development servers

```bash
# Terminal 1 — PHP server
php artisan serve

# Terminal 2 — Vite frontend (hot reload)
npm run dev
```

Open [http://127.0.0.1:8000](http://127.0.0.1:8000) in your browser.

### 6. Seed sample data (optional)

```bash
php artisan migrate:fresh --seed --seeder=UserSeeder
php artisan db:seed --class=CategorySeeder
php artisan db:seed --class=PostSeeder
```

### Build for production

```bash
npm run build
```

---

## Running Tests

```bash
php artisan test
```
