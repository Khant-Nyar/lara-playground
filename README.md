# Laravel + Filament Playground

A modern Laravel 12 application with Filament v4 admin panel for testing and practice purposes.

## 🚀 Tech Stack

-   **Framework**: Laravel 12 (PHP 8.2+)
-   **Admin Panel**: Filament v4
-   **Testing**: Pest PHP (function-based testing)
-   **Frontend**: Vite + Tailwind CSS 4.0
-   **Database**: SQLite (development)
-   **Code Style**: Laravel Pint

## 📋 Prerequisites

-   PHP 8.2 or higher
-   Composer
-   Node.js & npm
-   Git

## ⚡ Quick Start

### 1. Clone and Setup

```bash
git clone https://github.com/Khant-Nyar/lara-playground.git
cd lara-playground
composer run setup
```

### 2. Start Development

```bash
# Starts server, queue, logs, and Vite concurrently
composer run dev
```

### 3. Access the Application

-   **Main App**: http://localhost:8000
-   **Admin Panel**: http://localhost:8000/admin

## 🧪 Testing & Practice

### Running Tests

```bash
# Run all tests (clears config first)
composer run test

# Run specific test files
php artisan test --filter ExampleTest

# Run tests with coverage
php artisan test --coverage
```

### Test Structure

This project uses **Pest PHP** with function-based syntax:

```php
// Feature Test Example
test('user can access homepage', function () {
    $response = $this->get('/');
    $response->assertStatus(200);
});

// Unit Test Example
test('user factory creates valid user', function () {
    $user = User::factory()->create();
    expect($user->email)->toContain('@');
    expect($user->password)->not->toBeEmpty();
});
```

### Practice Areas

#### 🎯 Laravel Fundamentals

-   **Models & Relationships**: Practice in `app/Models/`
-   **Migrations**: Create in `database/migrations/`
-   **Factories & Seeders**: Use `database/factories/` and `database/seeders/`
-   **Routes**: Add to `routes/web.php`
-   **Controllers**: Create in `app/Http/Controllers/`

#### 🎯 Filament Admin Panel

-   **Resources**: Create CRUD interfaces
-   **Widgets**: Build dashboard components
-   **Custom Pages**: Add admin functionality
-   **Forms & Tables**: Practice form building

#### 🎯 Testing Scenarios

-   **Feature Tests**: HTTP requests, authentication, CRUD operations
-   **Unit Tests**: Model methods, helper functions, calculations
-   **Database Tests**: Factories, relationships, queries
-   **Filament Tests**: Admin panel functionality

## 📁 Key Directories

```
app/
├── Models/           # Eloquent models
├── Http/Controllers/ # Controllers (add as needed)
└── Providers/Filament/ # Filament panel providers

database/
├── factories/        # Model factories for testing
├── migrations/       # Database schema
└── seeders/         # Database seeders

tests/
├── Feature/         # Integration tests
└── Unit/           # Unit tests

resources/
├── views/          # Blade templates
├── css/           # Stylesheets
└── js/            # JavaScript
```

## 🛠️ Development Commands

```bash
# Database
php artisan migrate                 # Run migrations
php artisan migrate:fresh --seed   # Fresh migration with seeding
php artisan tinker                 # Interactive shell

# Filament
php artisan make:filament-resource Post    # Create resource
php artisan make:filament-page Settings    # Create page
php artisan make:filament-widget StatsWidget # Create widget
php artisan make:filament-user             # Create admin user

# Code Quality
./vendor/bin/pint                  # Format code
php artisan test                   # Run tests

# Assets
npm run dev                        # Development build
npm run build                      # Production build
```

## 🎯 Practice Exercises

### Beginner

1. Create a `Post` model with migration and factory
2. Add CRUD routes for posts
3. Write Pest tests for post creation
4. Create a Filament resource for posts

### Intermediate

1. Add relationships (User -> Posts)
2. Create custom validation rules
3. Build API endpoints with tests
4. Add Filament widgets and custom pages

### Advanced

1. Implement job queues with testing
2. Add file uploads with S3 integration
3. Create custom Filament form components
4. Build comprehensive test suites

## 📚 Learning Resources

-   [Laravel Documentation](https://laravel.com/docs)
-   [Filament Documentation](https://filamentphp.com/docs)
-   [Pest PHP Documentation](https://pestphp.com/docs)
-   [Tailwind CSS v4](https://tailwindcss.com/docs)

## 🐛 Troubleshooting

### Common Issues

-   **Database locked**: Delete `database/database.sqlite` and run migrations
-   **Asset build fails**: Run `npm install` then `npm run build`
-   **Tests failing**: Run `php artisan config:clear` first

### Getting Help

-   Check the `.github/copilot-instructions.md` for AI coding guidance
-   Review test examples in `tests/` directory
-   Use `php artisan tinker` for quick experimentation

## 📄 License

This project is open-sourced software licensed under the [MIT license](https://opensource.org/licenses/MIT).
