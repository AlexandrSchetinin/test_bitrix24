# AGENTS.md

## Cursor Cloud specific instructions

### Project Overview

This repository contains the **public document root layer** of a Bitrix24 on-premise (self-hosted) portal. It is NOT a standalone application — the Bitrix core framework (`/bitrix/` directory) is gitignored and must be installed separately. The custom code lives in:

- `/local/php_interface/init.php` — event handler registration
- `/local/php_interface/include/block-update-lead/crm_deal_handler.php` — CRM deal handler that blocks field editing on deals sourced from "Выставка" (Trade Show)
- All other directories (`crm/`, `calendar/`, `tasks/`, etc.) are standard Bitrix24 page templates

### Technology Stack

- **PHP 8.2+** (required by Bitrix24 core)
- **Apache 2.4** with `mod_rewrite` enabled
- **MariaDB 10.11** (MySQL-compatible)
- **Bitrix24 Business Edition** (core framework in `/bitrix/`, gitignored)

### Starting Services

Services must be started in this order:

1. `sudo mariadbd --user=mysql &` (or `sudo service mariadb start`)
2. `sudo service apache2 start`

The site is served at `http://localhost/` with document root at `/workspace`.

### Database

- Host: `localhost`, Database: `bitrix24`, User: `bitrix`, Password: `bitrix_pass`
- Configuration lives in `/workspace/bitrix/.settings.php` and `/workspace/bitrix/php_interface/dbconn.php`

### Linting / Syntax Checks

There is no dedicated linter config in this repo. Use PHP's built-in syntax checker:

```
php -l /workspace/local/php_interface/init.php
php -l /workspace/local/php_interface/include/block-update-lead/crm_deal_handler.php
```

### Key Gotchas

- The `X-Powered-CMS: Bitrix Site Manager (DEMO)` header and HTTP 500 status on some pages are normal in DEMO mode — pages still render correctly in the browser.
- The `/bitrix/` and `/upload/` directories are owned by `www-data:www-data`; if you re-download or re-extract the core, you must re-apply permissions: `sudo chown -R www-data:www-data /workspace/bitrix/ /workspace/upload`.
- Apache virtual host config is at `/etc/apache2/sites-available/bitrix24.conf` with `AllowOverride All` for `.htaccess` support.
- Admin credentials: login `admin`, password `admin123!`.
- Short PHP open tags (`<?`) are enabled — this is required by some Bitrix template files.
