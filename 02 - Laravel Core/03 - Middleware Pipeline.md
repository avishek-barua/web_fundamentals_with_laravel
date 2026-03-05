# 🔧 Middleware Pipeline

#laravel #middleware #http #security

> 📍 **You are here:** Phase 2 — Step 3 of 3 | [[Learning Path|← Back to Learning Path]]
> **Previous:** [[02 - Request Lifecycle]] | **Next:** [[03 - Security/01 - Security Overview]]

**Related:** [[02 - Request Lifecycle]] | [[01 - Laravel Architecture]] | [[04 - Authentication/01 - Authentication Overview]]

---

## What Is Middleware?

Middleware is code that runs **before or after** your route handler. It's a pipeline — the request passes through each layer in sequence.

**Mental model:** Airport security. Before you reach your gate (route), you pass through check-in, security screening, and boarding — each step can approve or reject you.

---

## Built-In Laravel Middleware

| Middleware | What It Does |
|------------|-------------|
| `auth` | Redirect to login if not authenticated |
| `guest` | Redirect to dashboard if already authenticated |
| `verified` | Require email verification |
| `throttle:60,1` | Rate limit: 60 requests per minute |
| `VerifyCsrfToken` | Reject POST/PUT/DELETE without valid CSRF token |
| `StartSession` | Load session from storage |
| `ShareErrorsFromSession` | Make validation errors available in views |
| `TrimStrings` | Strip whitespace from all input |
| `ConvertEmptyStrings` | Turn empty strings to null |

---

## Using Middleware on Routes

```php
// Single route
Route::get('/dashboard', [DashboardController::class, 'index'])
    ->middleware('auth');

// Multiple middleware
Route::get('/admin', [AdminController::class, 'index'])
    ->middleware(['auth', 'verified']);

// Group
Route::middleware('auth')->group(function () {
    Route::get('/dashboard', ...);
    Route::resource('notes', NoteController::class);
});
```

---

## Creating Custom Middleware

```bash
php artisan make:middleware EnsureUserIsAdmin
```

```php
// app/Http/Middleware/EnsureUserIsAdmin.php
<?php

namespace App\Http\Middleware;

use Closure;
use Illuminate\Http\Request;

class EnsureUserIsAdmin
{
    public function handle(Request $request, Closure $next)
    {
        // Before the route runs:
        if (!$request->user() || !$request->user()->is_admin) {
            abort(403, 'Admin access required.');
        }

        // Pass to next middleware/route
        $response = $next($request);

        // After the route runs (optional):
        // $response->headers->set('X-Admin-Access', 'true');

        return $response;
    }
}
```

---

## The Pipeline in Detail

```php
// Conceptually, the pipeline is like nested function calls:

function middleware1($request, $next) {
    // BEFORE: check something
    $response = $next($request);  // calls middleware2, then your route
    // AFTER: modify response
    return $response;
}

function middleware2($request, $next) {
    $response = $next($request);
    return $response;
}

function yourRoute($request) {
    return response('Hello');
}
```

---

## When Middleware Rejects a Request

```php
// Option 1: Redirect
if (!Auth::check()) {
    return redirect('/login');
}

// Option 2: Abort with HTTP error
abort(403, 'Forbidden');
abort(404);

// Option 3: Return response directly
return response()->json(['error' => 'Unauthorized'], 401);
```

---

## The `auth` Middleware Under the Hood

When you add `->middleware('auth')` to a route:

```
Request arrives
    ↓
auth middleware checks: is there a valid session?
    ↓ YES                  ↓ NO
Route runs          Redirect to /login
```

**What "valid session" means:**
1. Cookie `laravel_session=xyz` present
2. Session record `xyz` exists in storage
3. Session has `auth.id` key
4. User with that ID exists in database

If any step fails → redirect to login.

---

## Global vs Route Middleware

```php
// bootstrap/app.php — applies to ALL requests
->withMiddleware(function (Middleware $middleware) {
    $middleware->append(MyGlobalMiddleware::class);
})

// routes/web.php — applies to specific routes
Route::middleware('auth')->group(...)
```

---

> 📍 **You are here:** Phase 2 — Step 3 of 3 | [[Learning Path|← Back to Learning Path]]
> **Previous:** [[02 - Request Lifecycle]] | **Next:** [[03 - Security/01 - Security Overview]]
## See Also

- [[Request Lifecycle]] — where middleware fits in the full flow
- [[03 - Security/CSRF Attacks]] — VerifyCsrfToken middleware
- [[04 - Authentication/Authentication Overview]] — auth middleware
