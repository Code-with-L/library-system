# Campus Library Management System

A library management system built for **Masinde Muliro University of Science and Technology (MMUST)**. Students search the catalogue, request books, and track loans and fines; librarians manage copies, requests, issuing, returns and fines; administrators manage accounts and settings.

Built with native PHP 8 and MySQL/MariaDB using PDO. No frameworks, Composer packages or Node.js build step. Designed for shared hosting (InfinityFree) with private application files outside the web root.

![Catalogue on a Samsung S21](SCREENSHOTS/01-catalogue-S21.png)

## Features

- **Catalogue** — search by title, author or ISBN; category filter; large cover images; book detail pages with publisher, year and availability
- **Borrowing** — student requests, librarian approval, issuing and returns with due dates
- **Fines** — automatic overdue fines, settlement and history
- **Accounts** — student self-registration with MMUST registration numbers and school selection, profile editing, password changes, optional email verification and TOTP MFA
- **Dashboards** — live catalogue, circulation and fine statistics for each role
- **Admin & settings** — user management, categories, books, copies, activity log, library settings
- **Security** — prepared statements, CSRF tokens on every POST, escaped output, hashed passwords, role guards, secure sessions, audit log, upload allowlist

## Requirements

- PHP **8.1+**
- MySQL 8.x or MariaDB 10.6+
- PHP extensions: `pdo_mysql`, `mbstring`, `fileinfo`
- Apache with `.htaccess` support (or equivalent directory-protection rules)

## Folder structure

```text
campus-library/
├── config/             Configuration and PDO connection (private)
├── database/           Schema and migrations (private)
├── includes/           Shared PHP: auth, catalogue, circulation, helpers, UI
├── public/             Web root — upload the CONTENTS of this folder
│   ├── assets/         CSS, JavaScript, images
│   ├── account/        Profile and MFA
│   ├── admin/          Administrator pages
│   ├── staff/          Librarian pages
│   ├── student/        Student dashboard and fines
│   ├── catalogue/      Book details, requests, history
│   └── uploads/covers/ Book cover images
├── storage/logs/       Runtime log (private)
├── docs/               Operational guides
├── releases/           Deployment ZIP packages
├── data/               Catalogue SQL/CSV imports
├── SCREENSHOTS/        UI previews
├── PRODUCTION_DEPLOYMENT_GUIDE.md
└── README.md
```

`config/`, `database/`, `includes/` and `storage/` stay outside the web root. The release ZIPs place them under `htdocs/_private/` with deny-all `.htaccess` files. Never upload `.dev/`.

## Local development

Docker is optional and only for local development:

```powershell
cd .dev
docker compose up -d --build
```

Open <http://localhost:8090/>. MariaDB is exposed on port `3307`.

Import the schema:

```powershell
Get-Content -Raw '..\database\database.sql' |
  docker compose exec -T db sh -c 'mariadb -uroot -p"$MARIADB_ROOT_PASSWORD" campus_library'
```

Local demo accounts (remove them before any public deployment):

| Role | Email | Password |
| --- | --- | --- |
| Admin | `admin@campus.test` | `Admin123!` |
| Librarian | `librarian@campus.test` | `Librarian123!` |
| Student | `student@campus.test` | `Student123!` |

The first administrator is normally created through `/setup-admin.php` using the configured `SETUP_TOKEN`.

## Deployment

See [PRODUCTION_DEPLOYMENT_GUIDE.md](PRODUCTION_DEPLOYMENT_GUIDE.md) for the full manual upload procedure, checksums and post-upload verification.

The current release is `releases/campus-library-infinityfree-v58.zip`. Upload it into `htdocs/`, extract there, overwrite existing files, then hard-refresh once.

## Documentation

- [Deployment guide](PRODUCTION_DEPLOYMENT_GUIDE.md)
- [Docs index](docs/README.md)
- [Database deployment](docs/DATABASE_DEPLOYMENT.md)
- [Configuration](docs/PRODUCTION_CONFIGURATION.md)
- [Security checklist](docs/PRODUCTION_SECURITY_CHECKLIST.md)
- [Testing](docs/TESTING.md)
- [UI screenshots](SCREENSHOTS/PREVIEW.html)

## License

Private project. Not licensed for redistribution.
