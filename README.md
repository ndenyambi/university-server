# University Server

> Note: this repo's Laravel app lives under `server/`; `client/` is currently empty.

The Laravel API backend for a university student management system — registration, authentication, course registration, CA/exam score uploads, fee payments, SMS/email notifications, and PDF result generation.

## What it does

This is the backend for [University-client](https://github.com/ndenyambi/University-client), a React student portal. It handles student registration and login (via Sanctum), serves faculty/department/course data, accepts CA and exam score uploads (as spreadsheets), generates PDF results and receipts, sends SMS notifications (via Vonage/Nexmo) and email, and processes fee payments.

## Tech stack

- **Laravel 8** (PHP ^7.3/^8.0)
- **Laravel Sanctum** for token/cookie-based API authentication
- **Laravel Passport** (also present — likely evaluated alongside Sanctum, Sanctum is what's actually wired into the routes)
- **barryvdh/laravel-dompdf** and **mpdf/mpdf** for generating PDF results/receipts
- **Vonage (Nexmo) notification channel** for SMS
- **Intervention Image** for image processing (profile photo uploads)
- **Guzzle** for outbound HTTP calls (e.g. payment gateway integration)

## Architecture

```mermaid
flowchart LR
  Client["University-client (React)"] -->|Sanctum auth, REST| API["Laravel API (this repo)"]
  API --> DB[(MySQL)]
  API --> SMS["Vonage/Nexmo SMS"]
  API --> Mail["Email (Gmail route)"]
  API --> PDF["dompdf / mPDF\n(results, receipts)"]
```

## Key endpoints

- `POST /api/register`, `POST /api/login` — student auth
- `GET /api/faculty`, `GET /api/department`, `GET /api/departments/{id}` — academic structure
- `GET /api/ca-courses/{dept_id}`, `POST /api/upload-ca`, `POST /api/upload-exam` — score uploads
- `POST /api/forgot-password` — password reset
- `POST /api/sms`, `POST /api/gmail` — notifications
- Authenticated group (`auth:sanctum`): `/api/courses/{dept_id}`, `/api/user`, `/api/logout`, profile photo and password management

## Local setup

```bash
cd server
composer install
cp .env.example .env
php artisan key:generate
php artisan migrate
php artisan serve
```

## Environment variables

Configure in `.env` (names only — use your own real values):

- `DB_CONNECTION`, `DB_HOST`, `DB_PORT`, `DB_DATABASE`, `DB_USERNAME`, `DB_PASSWORD`
- `MAIL_MAILER`, `MAIL_HOST`, `MAIL_PORT`, `MAIL_USERNAME`, `MAIL_PASSWORD` — for the email/gmail route
- Vonage/Nexmo credentials for the SMS notification channel (check `config/services.php` for the exact keys)

## Deployment

Needs PHP + MySQL, so it isn't static-deployable. It was previously run on a free-tier PHP host; Railway or Render (with a managed MySQL add-on) are reasonable free-tier options for a copy today.

---

Developed by [Nfor Nde Nyambi](https://nde.ndetek.com)
