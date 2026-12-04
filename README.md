# NexusCRM

NexusCRM is a role-aware customer relationship management system for small sales teams. It provides a customer directory, a lead pipeline, activity logging, follow-up task tracking, reports, and admin-managed user accounts.

## Features

- Authentication with Laravel Breeze; public registration is disabled.
- Three roles: Admin, Manager, and Sales Staff.
- Role-based visibility:
  - Staff see only records assigned to them.
  - Managers and admins see all records.
  - User management is admin-only.
- Customer directory with create, read, update, delete, search, status filters, and detail pages with timelines.
- Lead pipeline with create, read, update, delete, search, status/priority/assignee filters, inline status changes, and transactional lead-to-customer conversion.
- Activity logging from customer and lead detail pages.
- Follow-up tasks with due dates, completion, reopening, and a completed-task edit lock.
- Reports for customer status, lead status, pipeline value, follow-up completion, user activity, and follow-up status.
- Chart.js doughnut and bar charts bundled locally through Vite; no CDN assets.
- Responsive Tailwind interface with reusable Blade components.

## Tech stack

- PHP 8.2 / Laravel 12
- Laravel Breeze (Blade)
- Tailwind CSS 3 with PostCSS
- Alpine.js
- Chart.js 4
- MySQL / MariaDB via XAMPP
- Vite

## Setup

Prerequisites: PHP 8.2+, Composer, Node/npm, and MySQL running (for example through the XAMPP control panel).

1. Clone the repository and install PHP dependencies:

   ```bash
   composer install
   ```

2. Install front-end dependencies:

   ```bash
   npm install
   ```

3. Create the environment file and application key:

   ```bash
   cp .env.example .env
   php artisan key:generate
   ```

4. Create a MySQL database named `crm_db`, then confirm the database settings in `.env`:

   ```dotenv
   DB_CONNECTION=mysql
   DB_HOST=127.0.0.1
   DB_PORT=3306
   DB_DATABASE=crm_db
   DB_USERNAME=root
   DB_PASSWORD=
   ```

5. Run the migrations and demo seed data:

   ```bash
   php artisan migrate --seed
   ```

6. Build the front-end assets:

   ```bash
   npm run build
   ```

7. Start the development server:

   ```bash
   php artisan serve
   ```

   When using `php artisan serve`, set `APP_URL=http://127.0.0.1:8000` in `.env`.

## Demo accounts

The demo data uses sample Philippine customers, local businesses, and deal values in pesos. The application timezone is `Asia/Manila`.

All seeded accounts use the password `password`.

| Role | Name | Email |
| --- | --- | --- |
| Admin | Maria Santos | `admin@crm.test` |
| Manager | Jose Ramirez | `manager@crm.test` |
| Sales Staff | Carlo Mendoza | `staff1@crm.test` |
| Sales Staff | Angela Reyes | `staff2@crm.test` |
| Sales Staff | Paolo Dela Cruz | `staff3@crm.test` |

## Application structure

- `routes/web.php`: grouped, named CRM routes; no `Route::resource()`.
- `app/Http/Controllers/`: one controller per CRM module.
- `app/Http/Requests/`: Form Request validation and business rules.
- `app/Policies/`: authorization for records, users, and completed follow-ups.
- `app/Models/`: Eloquent models with role-visibility and filter scopes.
- `app/Enums/`: roles, statuses, priorities, and activity types.
- `app/Rules/`: reusable validation rules such as record visibility.
- `app/Support/FormOptions.php`: centralized dropdown and filter options.
- `resources/views/`: Blade pages, components, and layouts.
- `resources/js/charts.js`: Chart.js initialization.
- `database/seeders/`: demo users and realistic CRM records.

## Verification

The following commands pass on a clean checkout with MySQL running:

```bash
.\vendor\bin\pint --test
php artisan route:list
php artisan migrate:fresh --seed
php artisan view:cache
php artisan test
npm run build
```

Final test result: **37 passed, 114 assertions**.

HTTP smoke tests were also completed against seeded MySQL data as Admin, Manager, and Staff. All expected pages returned `200`, and non-admin access to `/users` returned `403`.

## Screenshots

Screenshots are stored in [`docs/screenshots`](docs/screenshots).

| File | Description |
| --- | --- |
| `01-login.png` | Login page with demo credentials |
| `02-dashboard.png` | Admin dashboard with metrics, chart, tasks, and activity feed |
| `03-customers.png` | Customer directory with search and filters |
| `04-customer-detail.png` | Customer detail page with timeline and follow-ups |
| `05-leads.png` | Lead pipeline list |
| `06-lead-detail.png` | Lead detail with conversion and status controls |
| `07-follow-ups.png` | Follow-up task queue |
| `08-reports.png` | Reporting dashboard |
| `09-users.png` | Admin-only user management |
| `10-profile.png` | Profile settings |
| `11-staff-dashboard.png` | Staff-role dashboard |
| `12-staff-customers.png` | Staff-scoped customer list |
| `13-mobile-dashboard.png` | Responsive mobile dashboard |
