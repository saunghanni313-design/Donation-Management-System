# Charity Donation Management System

A plain PHP and MySQL application for publishing charity information, recording donation pledges, and verifying donations through an auditable administrator workspace.

The application records donation information and the donor's intended payment method. It does not connect to a payment gateway or transfer money.

## Main features

### Public website

- Browse partner foundations and charity news.
- Submit a donation pledge for a selected foundation.
- Use Cash, Wavepay, or Kpay as the intended payment method.
- Enter an 11-digit phone number using Myanmar or Arabic numerals.
- Receive a unique reference such as `DON-00000042`.
- Store every new donation with `Pending` status until an administrator verifies it.

### Administrator workspace

- Secure administrator login and controlled account registration.
- Dashboard with verified totals, donor counts, status counts, and recent donations.
- Searchable and paginated donation ledger.
- Donation detail page with verification notes and complete status history.
- Searchable donor directory.
- Reports grouped by foundation, payment method, and month.
- Foundation and charity-news content management.
- Administrator audit log for important changes.
- Validated JPEG, PNG, GIF, and WebP uploads up to 2 MB.

## Technology

- PHP 8.2 or later recommended
- MySQL 8.0 or a compatible MariaDB release
- `mysqli` with mysqlnd support
- HTML5, CSS3, and vanilla JavaScript
- Apache/XAMPP or PHP's built-in development server

There is no framework, Composer dependency, Node.js dependency, or build step. Font Awesome is loaded from a CDN, so icons require an internet connection.

## Clean installation

1. Import [`database/schema.sql`](database/schema.sql) using phpMyAdmin or the MySQL command line. It creates the `dmssystem` database and all seven required tables.
2. Configure database access using environment variables. The defaults match a typical local XAMPP installation.

   | Variable | Default | Purpose |
   | --- | --- | --- |
   | `DMS_DB_HOST` | `localhost` | Database server |
   | `DMS_DB_PORT` | `3306` | Database port |
   | `DMS_DB_USER` | `root` | Database user |
   | `DMS_DB_PASS` | empty | Database password |
   | `DMS_DB_NAME` | `dmssystem` | Database name |
   | `DMS_ADMIN_INVITE_CODE` | empty | Optional initial invite code |
   | `DMS_TRUST_PROXY_HEADERS` | `false` | Trust proxy IP headers only behind a trusted proxy |

   PowerShell example:

   ```powershell
   $env:DMS_DB_USER = 'root'
   $env:DMS_DB_PASS = 'your-local-password'
   $env:DMS_DB_NAME = 'dmssystem'
   ```

3. Start the application from the project root:

   ```powershell
   php -S localhost:8000
   ```

4. Open <http://localhost:8000/index.php>.
5. Visit <http://localhost:8000/signup.php> to create the first administrator.
6. Sign in at <http://localhost:8000/adlogin.php>.

The application creates `data/` and `uploads/` when needed. The web-server process must have permission to write to both directories.

## Project structure

```text
├── app/
│   ├── AdminAuditService.php       Administrator identity and audit writes
│   ├── AuditViewService.php        Audit labels and record links
│   ├── DonationAdminService.php    Donation rules, filters, references, and donors
│   ├── UploadService.php           Image validation and storage
│   ├── helpers.php                 Shared validation, escaping, and formatting
│   └── partials.php                Shared public navigation and admin sidebar
├── css/                            Page and administrator-workspace styles
├── data/                           Runtime invite and login-throttle state
├── database/
│   ├── schema.sql                  Clean-install database schema
│   ├── migrations/v1.1.1.sql       Optional upgrade script for an older database
│   └── verify_live_database.php     Optional rollback-only integration check
├── image/                          Version-controlled website images
├── js/                             Donation and news browser behavior
├── tests/run.php                   Dependency-free regression tests
├── uploads/                        Runtime administrator uploads
├── index.php                       Public home page
├── about.php                       Foundation information
├── news.php                        Public charity news
├── donate.php                      Donation form
├── addashboard.php                 Administrator dashboard
├── donation_ledger.php             Searchable donation ledger
├── donation_detail.php             Verification and status history
├── donor.php                       Donor directory
├── reports.php                     Donation reports
├── audit_log.php                   Administrator audit history
├── config.php                      Sessions, environment settings, and database connection
└── README.md                       Installation and project documentation
```

Root-level PHP files are direct web routes or form-processing handlers. The project intentionally does not use a routing framework.

## Database design

The database contains seven tables:

- `admin`
- `donors`
- `foundations`
- `news`
- `donations`
- `donation_status_history`
- `admin_audit_logs`

`donations` is the central transaction table. It links donors and foundations while preserving the submitted donor details. Status changes are stored separately in `donation_status_history`, and broader administrator actions are stored in `admin_audit_logs`.

## Verification

Run the regression tests:

```powershell
php tests/run.php
```

Check PHP syntax across the source tree:

```powershell
$failed = $false
Get-ChildItem -Recurse -File -Filter *.php | ForEach-Object {
    php -l $_.FullName
    if ($LASTEXITCODE -ne 0) { $failed = $true }
}
if ($failed) { exit 1 }
```

For a configured test database, the optional integration check is:

```powershell
php database/verify_live_database.php
```

It rolls back its test writes.

## Security notes

- Passwords are stored using PHP password hashing.
- State-changing forms use POST and CSRF protection.
- Administrator pages require an authenticated session and use a 15-minute inactivity timeout.
- Login attempts are throttled by account and IP address.
- Dynamic output is escaped before rendering.
- User-provided SQL values are handled with prepared statements.
- Multi-record donation and audit operations use database transactions.
- Uploaded images are validated by size and detected image type.
- Database credentials are read from environment variables.

For production, use HTTPS, a least-privilege database account, restricted filesystem permissions, and a proper backup policy.

## Submission and privacy

Do not include the following in a source-code submission:

- `.git/`
- `.vscode/`
- `data/*.json`
- `uploads/`
- database backups containing real records
- generated presentation, document, PDF, or temporary build folders

Only `database/schema.sql` should be used to provide a clean database installation. Do not submit database dumps containing administrator hashes, donor details, phone numbers, or donation records.
