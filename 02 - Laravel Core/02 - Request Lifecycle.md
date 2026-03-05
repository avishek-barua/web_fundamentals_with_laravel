# 🔄 Request Lifecycle in Laravel

#laravel #http #request #middleware

> 📍 **You are here:** Phase 2 — Step 2 of 3 | [[Learning Path|← Back to Learning Path]]
> **Previous:** [[01 - Laravel Architecture]] | **Next:** [[03 - Middleware Pipeline]]

**Related:** [[01 - Laravel Architecture]] | [[03 - Middleware Pipeline]] | [[01 - Foundations/01 - HTTP Fundamentals]]

---

## The Complete Journey

```
HTTP Request arrives at server
        ↓
public/index.php
        ↓
Bootstrap application (bootstrap/app.php)
        ↓
HTTP Kernel created
        ↓
┌──────────────────────────────┐
│     MIDDLEWARE PIPELINE      │
│  TrustProxies                │
│  HandleCors                  │
│  PreventRequestsDuringMaint. │
│  ValidatePostSize            │
│  TrimStrings                 │
│  ConvertEmptyStrings         │
│  StartSession ←── Cookie read, session loaded here
│  ShareErrorsFromSession      │
│  VerifyCsrfToken ←── CSRF checked here
│  SubstituteBindings          │
└──────────────────────────────┘
        ↓
Router matches URL → Controller/Closure
        ↓
Your code runs
        ↓
Response created
        ↓
Middleware pipeline (in reverse — "after" middleware)
        ↓
Session saved
        ↓
Response sent to browser
        ↓
Kernel::terminate() runs
```

---

## The Request Object

Laravel wraps the raw HTTP request in `Illuminate\Http\Request`:

```php
public function store(Request $request)
{
    // Input data
    $request->input('name');        // any input (GET or POST)
    $request->get('name');          // GET parameter
    $request->post('name');         // POST parameter
    $request->all();                // all input as array
    $request->only(['name', 'email']); // specific fields only
    $request->except(['password']); // all except these

    // Request metadata
    $request->method();             // GET, POST, PUT, DELETE...
    $request->url();                // full URL
    $request->path();               // just the path
    $request->ip();                 // client IP address
    $request->userAgent();          // browser/client string
    $request->header('Accept');     // specific header

    // Session
    $request->session()->get('key');
    $request->session()->put('key', 'value');

    // Auth
    $request->user();               // currently authenticated user
}
```

---

## The Response

```php
// Plain text/HTML
return 'Hello World';
return response('Hello', 200);

// View (Blade template)
return view('dashboard', ['user' => $user]);

// JSON (for APIs)
return response()->json(['key' => 'value']);

// Redirect
return redirect('/login');
return redirect()->route('login');
return redirect()->back();

// With data flashed to session
return redirect('/dashboard')->with('success', 'Done!');

// With errors
return back()->withErrors($validator)->withInput();
```

---

## Route Types

```php
// routes/web.php — browser routes (has session, CSRF middleware)
Route::get('/path', [Controller::class, 'method']);
Route::post('/path', [Controller::class, 'method']);
Route::put('/path/{id}', [Controller::class, 'method']);
Route::delete('/path/{id}', [Controller::class, 'method']);

// Named routes (use in views: route('name'))
Route::get('/dashboard', fn() => view('dashboard'))->name('dashboard');

// Route groups (apply middleware to multiple routes)
Route::middleware('auth')->group(function () {
    Route::get('/dashboard', [DashboardController::class, 'index']);
    Route::resource('notes', NoteController::class);
});

// Resource routes (creates all 7 CRUD routes at once)
Route::resource('notes', NoteController::class);
// Equivalent to:
// GET    /notes           → index
// GET    /notes/create    → create
// POST   /notes           → store
// GET    /notes/{note}    → show
// GET    /notes/{note}/edit → edit
// PUT    /notes/{note}    → update
// DELETE /notes/{note}    → destroy
```

---

## Route Model Binding

When you type-hint a model in a route method, Laravel automatically fetches it from the database:

```php
// Without binding
Route::get('/notes/{id}', function ($id) {
    $note = Note::findOrFail($id);  // manual
});

// With binding (automatic)
Route::get('/notes/{note}', function (Note $note) {
    // $note is already fetched! 404 if not found.
});

// In controller
public function show(Note $note)
{
    // $note already resolved from URL
    return view('notes.show', compact('note'));
}
```

---
> 📍 **You are here:** Phase 2 — Step 2 of 3 | [[Learning Path|← Back to Learning Path]]
> **Previous:** [[01 - Laravel Architecture]] | **Next:** [[03 - Middleware Pipeline]]
## See Also

- [[Laravel Architecture]] — overall structure
- [[Middleware Pipeline]] — what runs before your code
- [[10 - References & Cheatsheets/Laravel Artisan Commands]]
