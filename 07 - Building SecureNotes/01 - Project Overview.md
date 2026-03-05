# 🏗️ SecureNotes — Project Overview

#project #securenotes #laravel

> 📍 **You are here:** Phase 7 — Step 1 of 2 | [[Learning Path|← Back to Learning Path]]
> **Previous:** [[06 - Database & Eloquent/03 - Relationships]] | **Next:** [[02 - Note Sharing System]]

**Related:** [[02 - Note Sharing System]] | [[04 - Authentication/01 - Authentication Overview]] | [[05 - Authorization/02 - Policies and Gates]]

---

## What We Built

A collaborative note-taking app that covers every major web development concept:

| Feature | Concepts Demonstrated |
|---------|---------------------|
| User Registration | Validation, password hashing, session creation |
| Login / Logout | Auth::attempt, session regeneration, CSRF |
| CRUD Notes | Eloquent, resource controllers, policies |
| Note Sharing | Many-to-many, pivot tables, permission levels |
| Route Protection | Middleware, redirects, 403 vs 404 |

---

## Architecture

```
Routes (routes/web.php)
    ↓
Middleware (auth, CSRF)
    ↓
Controllers
  ├── AuthController      — register, login, logout
  └── NoteController      — CRUD + share
         ↓
Models (Eloquent)
  ├── User               — auth, relationships
  └── Note               — ownership, sharing
         ↓
Views (Blade)
  ├── auth/register.blade.php
  ├── auth/login.blade.php
  ├── dashboard.blade.php
  └── notes/
       ├── index.blade.php
       ├── create.blade.php
       ├── show.blade.php
       ├── edit.blade.php
       └── share.blade.php
```

---

## Route Map

```php
// Public routes (no auth required)
GET  /register  → AuthController@showRegister
POST /register  → AuthController@register
GET  /login     → AuthController@showLogin
POST /login     → AuthController@login

// Auth required
POST /logout    → AuthController@logout
GET  /dashboard → DashboardController@index

// Notes resource (all require auth)
GET    /notes              → NoteController@index
GET    /notes/create       → NoteController@create
POST   /notes              → NoteController@store
GET    /notes/{note}       → NoteController@show
GET    /notes/{note}/edit  → NoteController@edit
PUT    /notes/{note}       → NoteController@update
DELETE /notes/{note}       → NoteController@destroy
GET    /notes/{note}/share → NoteController@share
POST   /notes/{note}/share → NoteController@grantAccess
```

---

## Database Schema

```sql
users
  id, name, email (unique), email_verified_at, password, 
  remember_token, created_at, updated_at

notes
  id, user_id (FK → users), title, content,
  created_at, updated_at

note_user (pivot)
  id, note_id (FK → notes), user_id (FK → users),
  permission ENUM('read','write'), created_at, updated_at
  UNIQUE(note_id, user_id)

sessions
  id, user_id, ip_address, user_agent, payload, last_activity
```

---

## Key Security Decisions

### Password Hashing
```php
'password' => Hash::make($validated['password'])  // bcrypt, cost=12
```

### CSRF on Every Form
```blade
<form method="POST">
    @csrf
```

### Authorization Checks
```php
// Controllers verify ownership before any action
public function edit(Note $note)
{
    $this->authorize('update', $note);
    ...
}
```

### Session Regeneration on Login
```php
Auth::login($user);
$request->session()->regenerate();  // prevent session fixation
```

---

## What "Production Ready" Would Add

1. Email verification on registration
2. Password reset via email
3. Rate limiting on login (`throttle:5,1`)
4. HTTPS configuration
5. Content Security Policy headers
6. Error logging (Sentry/Bugsnag)
7. Automated tests

---
> 📍 **You are here:** Phase 7 — Step 1 of 2 | [[Learning Path|← Back to Learning Path]]
> **Previous:** [[06 - Database & Eloquent/03 - Relationships]] | **Next:** [[02 - Note Sharing System]]
## See Also

- [[Note Sharing System]] — the many-to-many authorization
- [[04 - Authentication/Authentication Overview]] — the login flow
- [[05 - Authorization/Policies and Gates]] — NotePolicy
