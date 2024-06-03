# Requirements
- PHP 8.X
- Composer

# Install dependencies
On root path. Follow this command.
```bash
composer install
```

# Setup environment configuration
Make a copy of `.env.example` file.
Run the following command after that.
```bash
php artisan key:generate
```

If you want to change to another database engine like `mysql` you can change `DB_CONNECTION` to `sqlite`, `mariadb`, `pgsql` or `sqlsrv`.

# Run migrations
On root path. Run the following command.
```bash
php artisan migrate
```