# yayasan-sekolah

Web app for student registration and payment workflow for a school foundation.

## Features
- Online registration with document uploads
- Admin confirmation workflow
- Registration payment with installments
- Payment confirmation and status tracking
- User and admin login

## Tech stack
- PHP (no framework)
- MySQL/MariaDB
- Bootstrap, custom assets

## Setup
1. Import `psb.sql` into MySQL.
2. Update DB config in `koneksi/koneksi.php` (uses database `psb`).
3. If you use `koneksi.php` in root, align its database name (`koetwakno`) with your setup.
4. Serve the folder with Apache/Nginx.
5. Open `index.php`.

## Sample accounts
- User: anggitprayogo@gmail.com / test
- Admin: admin@gmail.com / 12345678

## Notes
- `README.txt` describes the registration and payment flow in detail.
