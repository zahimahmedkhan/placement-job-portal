# Job & Application Tracker Portal
Laravel 13, Vue 3, Inertia, Tailwind, MySQL.

## Setup
Requires PHP 8.3+, Composer, Node 22+, MySQL.

```bash
git clone https://github.com/zahimahmedkhan/placement-job-portal.git
cd placement-job-portal
composer install
npm install
copy .env.example .env
php artisan key:generate
php artisan migrate
npm run build
php artisan serve
```

Set your MySQL password in `.env` if you have one. On Mac/Linux, use `cp` instead of `copy`.