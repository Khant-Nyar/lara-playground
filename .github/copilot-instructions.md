# Laravel 12 Project Instructions

## Architecture Overview

This is a Laravel 12 application using:

-   **Testing**: Pest PHP (not PHPUnit) - use Pest syntax with `test()` and `expect()` functions
-   **Frontend**: Vite + Tailwind CSS 4.0 with Laravel Vite plugin
-   **Database**: SQLite (check `database/database.sqlite` file)
-   **PHP**: Requires PHP 8.2+

## Key Development Workflows

### Setup & Development

```bash
# Full project setup (includes npm install & build)
composer run setup

# Start development environment (runs server, queue, logs, and vite concurrently)
composer run dev

# Run tests (clears config first)
composer run test
```

### Testing Patterns

-   Use **Pest syntax**: `test('description', function() { ... })` not PHPUnit classes
-   Feature tests in `tests/Feature/` use `$this->get()` for HTTP requests
-   Unit tests use `expect($value)->toBeTrue()` style assertions
-   Tests extend `Tests\TestCase` via `pest()->extend()` in `tests/Pest.php`

## Project-Specific Conventions

### File Organization

-   Models: `app/Models/` with standard Eloquent patterns (`HasFactory`, `Notifiable`)
-   Controllers: `app/Http/Controllers/` (currently empty - add as needed)
-   Routes: Simple closure-based routes in `routes/web.php`
-   Views: Blade templates in `resources/views/`

### Frontend Integration

-   CSS/JS entry points: `resources/css/app.css` and `resources/js/app.js`
-   Vite config includes Laravel plugin with hot reload and Tailwind CSS 4.0
-   Build assets with `npm run build`, develop with `npm run dev`

### Database Patterns

-   Migrations use anonymous classes: `return new class extends Migration`
-   Default User model includes proper casting and hidden attributes
-   Factory and seeder namespaces: `Database\Factories\`, `Database\Seeders\`

## Development Tools

-   **Laravel Pint**: Code formatting (included in dev dependencies)
-   **Laravel Sail**: Docker environment (available but not required)
-   **Laravel Pail**: Log viewing (included in `composer run dev`)
-   **Concurrently**: Runs multiple dev processes simultaneously

## Common Gotchas

-   Use `composer run dev` not separate artisan/npm commands for development
-   Pest tests don't use class-based structure - use function-based `test()` calls
-   Tailwind CSS 4.0 syntax may differ from v3 - check latest docs
-   Queue worker runs with `--tries=1` in development mode
