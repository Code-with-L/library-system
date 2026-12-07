# Campus Library

Library management system for **MMUST**. Students search the catalogue, request books and track loans and fines. Librarians manage copies, requests, issuing, returns and fines. Administrators manage accounts and settings.

PHP 8 + MySQL/MariaDB with PDO. No framework, no Composer, no Node build step. Runs on shared hosting (InfinityFree) with private files outside the web root.

## Features

- Catalogue search by title, author or ISBN, category filter, covers, book details
- Borrow requests, librarian approval, issuing and returns
- Automatic overdue fines, settlement and history
- Student registration with MMUST registration numbers and school selection
- Profiles, password changes, optional email verification and TOTP MFA
- Dashboards with live catalogue, circulation and fine stats
- Admin: users, categories, books, copies, activity log, settings
- Security: prepared statements, CSRF on every POST, escaped output, hashed passwords, role guards, secure sessions, audit log, upload allowlist

## Requirements

- PHP 8.1+
- MySQL 8.x or MariaDB 10.6+
- PHP extensions: `pdo_mysql`, `mbstring`, `fileinfo`
- Apache with `.htaccess` support

## Structure

```
config/       configuration and PDO connection (private)
database/     schema and migrations (private)
includes/     shared PHP: auth, catalogue, circulation, helpers, UI
public/       web root - upload the CONTENTS of this folder
storage/      runtime logs (private)
releases/     deployment ZIP packages
data/         catalogue SQL/CSV imports
PRODUCTION_DEPLOYMENT_GUIDE.md
```

The release ZIPs place the private folders under `htdocs/_private/`. Never upload `.dev/`.

## Local development

Docker is optional, for local development only.

```powershell
cd .dev
docker compose up -d --build
```

Then open http://localhost:8090/. MariaDB is exposed on port 3307.

Import the schema:

```powershell
Get-Content -Raw '..\database\database.sql' |
  docker compose exec -T db sh -c 'mariadb -uroot -p"$MARIADB_ROOT_PASSWORD" campus_library'
```

Local demo accounts (remove before any public deployment):

| Role | Email | Password |
| --- | --- | --- |
| Admin | `admin@campus.test` | `Admin123!` |
| Librarian | `librarian@campus.test` | `Librarian123!` |
| Student | `student@campus.test` | `Student123!` |

The first administrator is normally created at `/setup-admin.php` with the configured `SETUP_TOKEN`.

## Deployment

See [PRODUCTION_DEPLOYMENT_GUIDE.md](PRODUCTION_DEPLOYMENT_GUIDE.md).

Current release: `releases/campus-library-infinityfree-v58.zip`. Upload it into `htdocs/`, extract there, overwrite, then hard-refresh once.

## License

Private project. Not licensed for redistribution.
