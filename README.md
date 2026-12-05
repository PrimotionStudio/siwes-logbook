# Digital SIWES Logbook

A PHP/MySQL web app for managing SIWES (Student Industrial Work Experience Scheme) logbooks (students, supervisors, lecturers, and admin).

## Requirements

- PHP 8.x (with `mysqli`)
- MySQL or MariaDB
- A web server (Apache with `mod_rewrite`, or PHP's built-in server)

## Setup (local)

1. **Create the database and import the schema**

   ```bash
   mariadb -u root -p -e "CREATE DATABASE IF NOT EXISTS logbook;"
   mariadb -u root -p logbook < db/logbook.sql
   ```

2. **Configure database credentials**

   The app reads credentials from `required/sql.php`. By default it uses:

   - host: `localhost`
   - user: `logbook`
   - password: `logbook123`
   - database: `logbook`

   You can override these with environment variables: `DB_HOST`, `DB_USER`, `DB_PASS`, `DB_NAME`.

   To create the default local user in MariaDB/MySQL:

   ```sql
   CREATE USER IF NOT EXISTS 'logbook'@'localhost' IDENTIFIED BY 'logbook123';
   GRANT ALL PRIVILEGES ON logbook.* TO 'logbook'@'localhost';
   FLUSH PRIVILEGES;
   ```

3. **Run the app**

   Using PHP's built-in server (from the project root):

   ```bash
   php -S localhost:8000 router.php
   ```

   Then open http://localhost:8000

   > `router.php` emulates the `.htaccess` extensionless-URL rewrite for the built-in server. If you use Apache, enable `mod_rewrite` and point the document root at this folder instead.

## Seeded demo accounts

The SQL dump includes demo accounts (passwords from the original dump are hashed). If you imported the bundled dump as-is, reset passwords as needed from the database. For a local setup you can set a password with:

```bash
php -r '$h=password_hash("your-password", PASSWORD_DEFAULT); $c=mysqli_connect("localhost","logbook","logbook123","logbook"); $s=mysqli_prepare($c,"UPDATE users SET password=? WHERE email=?"); $email="admin@gmail.com"; mysqli_stmt_bind_param($s,"ss",$h,$email); mysqli_stmt_execute($s); echo "ok\n";'
```

Demo accounts in the dump: `admin@gmail.com` (admin), `lecturer@gmail.com` (lecturer), `supervisor@gmail.com` (supervisor), `student1@gmail.com` (student).
