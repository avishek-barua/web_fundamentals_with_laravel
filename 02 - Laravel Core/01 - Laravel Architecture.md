# ⚡ Laravel Architecture

#laravel #architecture #mvc

> 📍 **You are here:** Phase 2 — Step 1 of 3 | [[Learning Path|← Back to Learning Path]]
> **Previous:** [[01 - Foundations/03 - Cookies and Sessions]] | **Next:** [[02 - Request Lifecycle]]

**Related:** [[02 - Request Lifecycle]] | [[03 - Middleware Pipeline]] | [[01 - Foundations/01 - HTTP Fundamentals]]

---

## What Laravel Actually Is

Laravel is not magic — it is a collection of components that make working with HTTP easier:

| Component | What It Does |
|-----------|-------------|
| **Router** | Maps incoming URLs to PHP code |
| **Request Object** | Wraps the raw HTTP request in a convenient PHP object |
| **Response Object** | Wraps your output into a proper HTTP response |
| **Middleware Pipeline** | Runs code before/after your route handler |
| **Service Container** | Manages class dependencies (dependency injection) |
| **Eloquent ORM** | Translates database tables into PHP objects |
| **Blade** | Templating engine for generating HTML |
| **Session/Cookie Manager** | Abstracts session storage |

> **Key principle:** Laravel doesn't change HTTP. It makes HTTP easier to work with.

---

## MVC Pattern in Laravel

```
HTTP Request
     ↓
  Router
     ↓
Controller    ←→   Model (Eloquent — talks to database)
     ↓
   View (Blade — renders HTML)
     ↓
HTTP Response
```

| Layer | Responsibility | Laravel Implementation |
|-------|---------------|----------------------|
| **Model** | Data + business logic | Eloquent models in `app/Models/` |
| **View** | Presentation / HTML | Blade templates in `resources/views/` |
| **Controller** | Coordinate request/response | Classes in `app/Http/Controllers/` |

---

## The Entry Point: `public/index.php`

Every single HTTP request enters Laravel through this one file:

```php
<?php

use Illuminate\Http\Request;

define('LARAVEL_START', microtime(true));

// Load all packages
require __DIR__.'/../vendor/autoload.php';

// Create the application
$app = require_once __DIR__.'/../bootstrap/app.php';

// Handle the request
$kernel = $app->make(Illuminate\Contracts\Http\Kernel::class);
$response = $kernel->handle(
    $request = Request::capture()
);

// Send the response
$response->send();

// Terminate (run "after" middleware)
$kernel->terminate($request, $response);
```

**This is the front controller pattern.** One entry point → route everything internally.

---

## Directory Structure (What Matters)

```
securenotes/
├── app/
│   ├── Http/
│   │   ├── Controllers/     ← Your controllers
│   │   └── Middleware/      ← Custom middleware
│   ├── Models/              ← Eloquent models
│   └── Policies/            ← Authorization policies
├── bootstrap/
│   └── app.php              ← Application bootstrap + middleware config
├── config/
│   ├── session.php          ← Session configuration
│   ├── auth.php             ← Auth guards and providers
│   └── database.php         ← Database connections
├── database/
│   └── migrations/          ← Database schema changes
├── public/
│   └── index.php            ← ← ← EVERY REQUEST ENTERS HERE
├── resources/
│   └── views/               ← Blade templates
├── routes/
│   ├── web.php              ← Browser routes (sessions, CSRF)
│   └── api.php              ← API routes (token auth, stateless)
└── .env                     ← Environment config (NEVER commit this)
```

---

## Service Container

The service container is Laravel's dependency injection system. When you type-hint a class in a constructor or method, Laravel automatically creates and injects it.

```php
// Laravel sees Request $request → automatically injects the current HTTP request
public function store(Request $request)
{
    // $request is already populated with the incoming HTTP data
}
```

**Facades** are shortcuts to the container:
```php
Auth::user()      // same as app('auth')->user()
Route::get(...)   // same as app('router')->get(...)
Hash::make(...)   // same as app('hash')->make(...)
```

> Facades look like static calls but they're not. They're proxies to objects in the container. You can swap implementations without changing your code.

---

## Artisan CLI

```bash
php artisan serve              # Start dev server
php artisan make:controller    # Generate a controller
php artisan make:model         # Generate a model
php artisan make:migration     # Generate a migration
php artisan make:middleware    # Generate middleware
php artisan make:policy        # Generate a policy
php artisan migrate            # Run pending migrations
php artisan migrate:rollback   # Undo last migration
php artisan route:list         # List all routes
php artisan tinker             # Interactive PHP REPL
```

---
> 📍 **You are here:** Phase 2 — Step 1 of 3 | [[Learning Path|← Back to Learning Path]]
> **Previous:** [[01 - Foundations/03 - Cookies and Sessions]] | **Next:** [[02 - Request Lifecycle]]
## See Also

- [[Request Lifecycle]] — detailed flow of a request through Laravel
- [[Middleware Pipeline]] — how requests are filtered/modified
- [[06 - Database & Eloquent/Eloquent ORM]] — how models work
- [[10 - References & Cheatsheets/Laravel Artisan Commands]]
