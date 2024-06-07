# Requirements
- PHP 8.X
- Composer 2.X
- Node.js 20.X

# Install dependencies
On root path. Follow this command.
```bash
composer install
```
```bash
npm i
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

# Build static assets on development build
On root path. Follow this command.
```bash
npm run dev
```

# Run project
On root path. Follow this command.
```bash
php artisan serve
```