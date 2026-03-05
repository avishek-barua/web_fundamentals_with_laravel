# 🔑 Authentication Overview

#authentication #auth #security

> 📍 **You are here:** Phase 4 — Step 2 of 2 | [[Learning Path|← Back to Learning Path]]
> **Previous:** [[02 - Password Hashing]] | **Next:** [[05 - Authorization/01 - Authorization Overview]]

**Related:** [[02 - Password Hashing]] | [[05 - Authorization/01 - Authorization Overview]] | [[02 - Laravel Core/03 - Middleware Pipeline]]

---

## Authentication vs Authorization

| Concept | Question | Example |
|---------|---------|---------|
| **Authentication** | *Who are you?* | Verify username + password → issue session |
| **Authorization** | *What can you do?* | Can this user delete this note? |

Authentication always comes first. You can't authorize someone you haven't identified.

---

## The Authentication Flow

```
User submits login form
        ↓
Validate credentials (email + password exists in DB?)
        ↓
Hash::check(plaintext_password, stored_hash)
        ↓
     MATCH?
   ↙         ↘
  NO          YES
  ↓            ↓
Return error  Store user_id in session
              Regenerate session ID (security!)
              Redirect to dashboard
```

---

## Laravel Auth Facade

```php
use Illuminate\Support\Facades\Auth;

// Attempt login (returns true/false)
$success = Auth::attempt([
    'email' => $email,
    'password' => $password,   // automatically hashes and compares
]);

// With "remember me"
Auth::attempt(['email' => $email, 'password' => $password], $remember);

// Manual login (if you already have the user object)
Auth::login($user);
Auth::login($user, $remember = true);

// Check if authenticated
if (Auth::check()) { ... }

// Get current user
$user = Auth::user();
$user = auth()->user();

// Get current user ID
$userId = Auth::id();

// Logout
Auth::logout();
$request->session()->invalidate();
$request->session()->regenerateToken();
```

---

## Registration Flow

```php
public function register(Request $request)
{
    // 1. Validate input
    $validated = $request->validate([
        'name'     => 'required|string|max:255',
        'email'    => 'required|email|unique:users',
        'password' => 'required|min:8|confirmed',
    ]);

    // 2. Create user with hashed password
    $user = User::create([
        'name'     => $validated['name'],
        'email'    => $validated['email'],
        'password' => Hash::make($validated['password']),
    ]);

    // 3. Log in immediately
    Auth::login($user);

    // 4. Redirect
    return redirect('/dashboard');
}
```

---

## Login Flow

```php
public function login(Request $request)
{
    $credentials = $request->validate([
        'email'    => 'required|email',
        'password' => 'required',
    ]);

    if (Auth::attempt($credentials, $request->boolean('remember'))) {
        $request->session()->regenerate();  // CRITICAL: prevent session fixation
        return redirect()->intended('/dashboard');
    }

    return back()->withErrors([
        'email' => 'The provided credentials do not match our records.',
    ])->onlyInput('email');
}
```

---

## Logout Flow

```php
public function logout(Request $request)
{
    Auth::logout();
    $request->session()->invalidate();       // Delete session data
    $request->session()->regenerateToken();  // New CSRF token
    return redirect('/login');
}
```

**Why three steps?**
1. `logout()` — removes auth from session
2. `invalidate()` — destroys the entire session (prevents session fixation)
3. `regenerateToken()` — ensures old CSRF tokens are invalid

---

## Remember Me Functionality

When user checks "Remember Me":
1. A long-lived token is stored in `remember_token` column
2. A persistent cookie (not a session cookie) is issued
3. When session expires, Laravel checks this cookie and auto-logs in

```php
// In migration (already included in default users table)
$table->rememberToken();  // VARCHAR(100) NULL

// When logging in
Auth::attempt($credentials, $request->boolean('remember'));
```

---

## Protecting Routes

```php
// Single route
Route::get('/dashboard', fn() => view('dashboard'))->middleware('auth');

// Group
Route::middleware('auth')->group(function () {
    Route::get('/dashboard', [DashboardController::class, 'index']);
    Route::resource('notes', NoteController::class);
});
```

When unauthenticated user hits a protected route:
1. `auth` middleware runs
2. No valid session found
3. Redirect to named route `login`
4. After login, `redirect()->intended()` sends them back to original URL

---
> 📍 **You are here:** Phase 4 — Step 2 of 2 | [[Learning Path|← Back to Learning Path]]
> **Previous:** [[02 - Password Hashing]] | **Next:** [[05 - Authorization/01 - Authorization Overview]]
## See Also

- [[Password Hashing]] — why you never store plaintext passwords
- [[Session Management]] — how auth state is maintained
- [[05 - Authorization/Authorization Overview]] — what comes after auth
- [[02 - Laravel Core/Middleware Pipeline]] — the `auth` middleware
