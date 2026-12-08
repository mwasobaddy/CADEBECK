# Cadebeck HRM

HR, attendance, leave and payroll software for small and mid-sized organisations. The public site and the staff application run from this repository.

Live: [cadebeckhr.com](https://www.cadebeckhr.com)

## What it does

- **Employee records.** Branches, departments, designations, locations, contract types and employee documents.
- **Attendance.** Clock in and clock out, plus an attendance management view for administrators.
- **Leave.** Staff apply for leave, managers approve it, and administrators see all leave or only their own.
- **Payroll.** Monthly runs with basic pay, allowances, overtime, bonuses, loans and repayments. PAYE, NHIF and NSSF deductions are calculated per run. Payslips are generated as PDFs and kept in each employee's history.
- **Recruitment.** Job adverts, a public careers page, applications, vetting and CV download.
- **Wellbeing.** Staff check-in responses and reports for administrators.
- **Access control.** Roles and permissions, a platform staff area for provisioning client organisations, and an audit trail.
- **Localisation.** Language switching and translated interface strings.

## Multi-tenancy

The application serves several client organisations from one installation.

`Client` is the tenant model. Client records carry a `client_id`, and `spatie/laravel-multitenancy` resolves the current client for each request. Platform staff, such as System Admins and Developers, sit outside any client and use a separate area to create and manage clients.

The test suite includes model isolation tests, client provisioning tests, permission visibility tests and system administrator tests, so tenant separation is checked rather than assumed.

## Stack

- Laravel 12, PHP 8.2, MySQL (SQLite for local development)
- Livewire 3 with Volt and Flux UI
- Tailwind CSS 4 and Vite
- `spatie/laravel-multitenancy` and `spatie/laravel-permission`
- Dompdf for payslips, OpenSpout for spreadsheet import and export
- Pest for tests

## Getting started

Requirements: PHP 8.2, Composer, Node 20 or newer, and MySQL or SQLite.

```bash
composer install
cp .env.example .env
php artisan key:generate
php artisan migrate --seed
npm install
npm run build
composer run dev
```

Set `APP_URL`, the `DB_*` values and mail settings in `.env`. `APP_LAUNCHED` and `PREVIEW_TOKEN` control the public showcase and the under-construction gate.

## Tests

```bash
composer test
```

The suite covers authentication, client provisioning, tenant isolation, permissions, payroll notifications and wellbeing response scoping.

## Notes and limitations

- Payroll calculations cover the Kenyan statutory deductions modelled in the payroll schema. Tax rules change, so the rates should be reviewed before each payroll cycle.
- There is no public demo account. Access is provisioned per client organisation.
- The marketing site and the application share one codebase, which keeps deployment simple but couples public and internal routes.

## Author

Kelvin Mwangi Wanjohi, Nairobi, Kenya.

- Email: kelvinramsiel@gmail.com
- LinkedIn: [linkedin.com/in/kelvin-mwangi-wanjohi](https://www.linkedin.com/in/kelvin-mwangi-wanjohi)
- GitHub: [github.com/mwasobaddy](https://github.com/mwasobaddy)
