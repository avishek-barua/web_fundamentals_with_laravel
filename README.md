# Laravel Learning Vault

An Obsidian vault built from a real apprenticeship-style learning session covering Laravel, HTTP fundamentals, web security, authentication, authorization, and database design — from zero to a working full-stack application.

> *"We both strive for accuracy. Either of us can be wrong, and we correct each other through reasoning, evidence, and experiments."*

---

## What This Is

This is not a tutorial dump. It is a structured knowledge base built around **understanding why things work**, not just how to make them work. Every note explains trade-offs, corrects common misconceptions, and connects implementation details back to HTTP protocol behavior, browser behavior, and security implications.

The vault covers everything needed to build production-grade Laravel web applications — starting from how DNS resolution works and ending with REST APIs, JWT tokens, testing, and background jobs.

---

## Requirements

- [Obsidian](https://obsidian.md) (free) — open the `laravel-vault/` folder as a vault
- No plugins required — works with Obsidian's built-in features out of the box

---

## How To Use It

**Start with `00 - Dashboard/Learning Path.md`.**

That file contains the exact reading order, phase-by-phase checkpoints, and self-quiz questions to confirm you're ready to advance. Do not browse randomly — the notes are numbered and sequenced deliberately.

Each note has a breadcrumb at the top:

```
📍 You are here: Phase 2 — Step 1 of 3 | ← Back to Learning Path
Previous: [file] | Next: [file]
```

Follow the arrows.

---

## Vault Structure

```
laravel-vault/
│
├── 00 - Dashboard/
│   ├── Dashboard.md          ← Status tracker, quick nav, progress overview
│   └── Learning Path.md      ← START HERE — full ordered reading sequence
│
├── 01 - Foundations/
│   ├── 01 - HTTP Fundamentals.md
│   ├── 02 - Statelessness Problem.md
│   └── 03 - Cookies and Sessions.md
│
├── 02 - Laravel Core/
│   ├── 01 - Laravel Architecture.md
│   ├── 02 - Request Lifecycle.md
│   └── 03 - Middleware Pipeline.md
│
├── 03 - Security/
│   ├── 01 - Security Overview.md
│   ├── 02 - HTTPS and TLS.md
│   ├── 03 - CSRF Attacks.md
│   └── 04 - XSS Attacks.md
│
├── 04 - Authentication/
│   ├── 01 - Authentication Overview.md
│   └── 02 - Password Hashing.md
│
├── 05 - Authorization/
│   ├── 01 - Authorization Overview.md
│   └── 02 - Policies and Gates.md
│
├── 06 - Database & Eloquent/
│   ├── 01 - Migrations and Schema.md
│   ├── 02 - Eloquent ORM.md
│   └── 03 - Relationships.md
│
├── 07 - Building SecureNotes/
│   ├── 01 - Project Overview.md
│   └── 02 - Note Sharing System.md
│
├── 08 - Advanced Concepts/
│   ├── 00 - Advanced Overview.md
│   ├── 01 - REST API Design.md
│   ├── 02 - JWT Tokens.md
│   ├── 03 - Testing in Laravel.md
│   └── 04 - Queues and Jobs.md
│
├── 09 - Goals & Roadmap/
│   ├── 01 - Learning Goals.md
│   └── 02 - Future Goals.md
│
└── 10 - References & Cheatsheets/
    ├── 01 - HTTP Status Codes.md
    ├── 02 - Security Checklist.md
    ├── 03 - Laravel Artisan Commands.md
    ├── 04 - Blade Syntax Reference.md
    └── 05 - Eloquent Quick Reference.md
```

---

## Learning Path Summary

The vault is organized into 9 phases. Read them in order.

| Phase | Section | What You Learn |
|-------|---------|---------------|
| 1 | Foundations | DNS, TCP, TLS, HTTP request/response, cookies, sessions, statelessness |
| 2 | Laravel Core | MVC, request lifecycle, middleware pipeline, service container |
| 3 | Security | Attack surface overview, HTTPS, CSRF, XSS — before writing auth code |
| 4 | Authentication | Password hashing (bcrypt), registration, login, session management |
| 5 | Authorization | Policies, Gates, ownership checks, permission levels |
| 6 | Database & Eloquent | Migrations, ORM, relationships, many-to-many pivot tables |
| 7 | SecureNotes Project | Complete app: CRUD notes, sharing with read/write permissions |
| 8 | Advanced Concepts | REST APIs, JWT/Sanctum, feature testing, queues |
| 9 | Goals & Roadmap | Progress tracking, next projects, future learning targets |

Full step-by-step sequence with checkpoints is in `00 - Dashboard/Learning Path.md`.

---

## What Gets Built

**SecureNotes** — a collaborative note-taking application:

- User registration and login (bcrypt passwords, session auth)
- Create, read, update, delete notes
- Share notes with other users at `read` or `write` permission level
- Route protection via middleware
- Authorization via Laravel Policies
- CSRF protection on all forms
- Many-to-many pivot table for the sharing system

The app deliberately covers every major web security concept: CSRF tokens, HttpOnly cookies, session regeneration on login, mass assignment protection, and authorization checks on every mutation.

---

## Topics Covered

**Web Fundamentals**
- DNS resolution, TCP handshake, TLS handshake
- HTTP request and response structure
- Status codes (200, 301, 302, 401, 403, 404, 419, 422)
- Statelessness and how sessions solve it
- Cookie attributes: HttpOnly, Secure, SameSite, Expires

**Laravel**
- Laravel 11 architecture and directory structure
- Front controller pattern (`public/index.php`)
- Routing: web routes, API routes, resource routes, route model binding
- Controllers, views (Blade), models (Eloquent)
- Service container and facades
- Middleware: built-in, custom, global vs route-level
- Artisan CLI

**Security**
- Layered defense model
- CSRF: how the attack works, how tokens prevent it, the 419 error
- XSS: reflected, stored, DOM-based; why XSS defeats CSRF
- HTTPS: TLS configuration, HSTS, Secure cookie flag
- HttpOnly: what it protects against, what it doesn't
- Same-Origin Policy vs CSRF
- Real-world breach examples (Equifax, British Airways, Zoom)

**Authentication**
- bcrypt: salt, cost factor, why MD5/SHA1 are wrong for passwords
- `Hash::make()` and `Hash::check()`
- `Auth::attempt()`, `Auth::login()`, `Auth::logout()`
- Session fixation and why session ID is regenerated on login
- Remember Me tokens
- The `auth` middleware

**Authorization**
- Authentication vs authorization
- Gates (simple closures) vs Policies (model-bound classes)
- `$this->authorize()`, `Gate::allows()`, `@can` in Blade
- 403 vs 404 — the information hiding trade-off
- Complex multi-user authorization (ownership + shared permissions)

**Database & Eloquent**
- Migrations: creating tables, modifying tables, rollback
- Column types, modifiers, indexes, foreign keys, cascade deletes
- Eloquent CRUD, mass assignment protection, `$fillable`
- Query builder: where, orderBy, paginate, aggregate methods
- Relationships: `belongsTo`, `hasMany`, `belongsToMany`
- Pivot tables with extra columns (`withPivot`)
- Eager loading and the N+1 problem
- Soft deletes

**Advanced**
- REST API design: resource URLs, HTTP verbs, versioning
- API Resources for consistent JSON formatting
- Laravel Sanctum for token-based authentication
- JWT: structure, verification, the revocation problem
- Feature testing with `RefreshDatabase`, `actingAs`, assertions
- Model factories for test data
- Queues and background jobs: `ShouldQueue`, dispatch, workers

---

## References (Use Anytime)

The `10 - References & Cheatsheets/` folder contains lookup-style notes you don't need to read front to back:

- **HTTP Status Codes** — what every code means and when Laravel returns it
- **Security Checklist** — run before every production deploy
- **Laravel Artisan Commands** — every command grouped by category
- **Blade Syntax Reference** — directives, loops, forms, auth, components
- **Eloquent Quick Reference** — CRUD, querying, relationships, pivots, scopes

---

## Background

This vault was built from a long-form conversational learning session using an apprenticeship approach: building the SecureNotes application from scratch while consistently asking "why does this work?", challenging incorrect assumptions, and tracing every abstraction back to the underlying HTTP or security concept it represents.

The learner started with no knowledge of DNS, TCP, cookies, or sessions. By the end of the session they had designed a complete social media database schema including visibility rules, follower relationships, and a multi-condition authorization matrix — independently, without prompting.

---

## License

This vault is shared for personal educational use. Feel free to fork it, adapt it, and build on it.
\# Laravel Learning Vault



An Obsidian vault built from a real apprenticeship-style learning session covering Laravel, HTTP fundamentals, web security, authentication, authorization, and database design — from zero to a working full-stack application.



> \*"We both strive for accuracy. Either of us can be wrong, and we correct each other through reasoning, evidence, and experiments."\*



---



\## What This Is



This is not a tutorial dump. It is a structured knowledge base built around \*\*understanding why things work\*\*, not just how to make them work. Every note explains trade-offs, corrects common misconceptions, and connects implementation details back to HTTP protocol behavior, browser behavior, and security implications.



The vault covers everything needed to build production-grade Laravel web applications — starting from how DNS resolution works and ending with REST APIs, JWT tokens, testing, and background jobs.



---



\## Requirements



\- \[Obsidian](https://obsidian.md) (free) — open the `laravel-vault/` folder as a vault

\- No plugins required — works with Obsidian's built-in features out of the box



---



\## How To Use It



\*\*Start with `00 - Dashboard/Learning Path.md`.\*\*



That file contains the exact reading order, phase-by-phase checkpoints, and self-quiz questions to confirm you're ready to advance. Do not browse randomly — the notes are numbered and sequenced deliberately.



Each note has a breadcrumb at the top:



```

📍 You are here: Phase 2 — Step 1 of 3 | ← Back to Learning Path

Previous: \[file] | Next: \[file]

```



Follow the arrows.



---



\## Vault Structure



```

laravel-vault/

│

├── 00 - Dashboard/

│   ├── Dashboard.md          ← Status tracker, quick nav, progress overview

│   └── Learning Path.md      ← START HERE — full ordered reading sequence

│

├── 01 - Foundations/

│   ├── 01 - HTTP Fundamentals.md

│   ├── 02 - Statelessness Problem.md

│   └── 03 - Cookies and Sessions.md

│

├── 02 - Laravel Core/

│   ├── 01 - Laravel Architecture.md

│   ├── 02 - Request Lifecycle.md

│   └── 03 - Middleware Pipeline.md

│

├── 03 - Security/

│   ├── 01 - Security Overview.md

│   ├── 02 - HTTPS and TLS.md

│   ├── 03 - CSRF Attacks.md

│   └── 04 - XSS Attacks.md

│

├── 04 - Authentication/

│   ├── 01 - Authentication Overview.md

│   └── 02 - Password Hashing.md

│

├── 05 - Authorization/

│   ├── 01 - Authorization Overview.md

│   └── 02 - Policies and Gates.md

│

├── 06 - Database \& Eloquent/

│   ├── 01 - Migrations and Schema.md

│   ├── 02 - Eloquent ORM.md

│   └── 03 - Relationships.md

│

├── 07 - Building SecureNotes/

│   ├── 01 - Project Overview.md

│   └── 02 - Note Sharing System.md

│

├── 08 - Advanced Concepts/

│   ├── 00 - Advanced Overview.md

│   ├── 01 - REST API Design.md

│   ├── 02 - JWT Tokens.md

│   ├── 03 - Testing in Laravel.md

│   └── 04 - Queues and Jobs.md

│

├── 09 - Goals \& Roadmap/

│   ├── 01 - Learning Goals.md

│   └── 02 - Future Goals.md

│

└── 10 - References \& Cheatsheets/

&nbsp;   ├── 01 - HTTP Status Codes.md

&nbsp;   ├── 02 - Security Checklist.md

&nbsp;   ├── 03 - Laravel Artisan Commands.md

&nbsp;   ├── 04 - Blade Syntax Reference.md

&nbsp;   └── 05 - Eloquent Quick Reference.md

```



---



\## Learning Path Summary



The vault is organized into 9 phases. Read them in order.



| Phase | Section | What You Learn |

|-------|---------|---------------|

| 1 | Foundations | DNS, TCP, TLS, HTTP request/response, cookies, sessions, statelessness |

| 2 | Laravel Core | MVC, request lifecycle, middleware pipeline, service container |

| 3 | Security | Attack surface overview, HTTPS, CSRF, XSS — before writing auth code |

| 4 | Authentication | Password hashing (bcrypt), registration, login, session management |

| 5 | Authorization | Policies, Gates, ownership checks, permission levels |

| 6 | Database \& Eloquent | Migrations, ORM, relationships, many-to-many pivot tables |

| 7 | SecureNotes Project | Complete app: CRUD notes, sharing with read/write permissions |

| 8 | Advanced Concepts | REST APIs, JWT/Sanctum, feature testing, queues |

| 9 | Goals \& Roadmap | Progress tracking, next projects, future learning targets |



Full step-by-step sequence with checkpoints is in `00 - Dashboard/Learning Path.md`.



---



\## What Gets Built



\*\*SecureNotes\*\* — a collaborative note-taking application:



\- User registration and login (bcrypt passwords, session auth)

\- Create, read, update, delete notes

\- Share notes with other users at `read` or `write` permission level

\- Route protection via middleware

\- Authorization via Laravel Policies

\- CSRF protection on all forms

\- Many-to-many pivot table for the sharing system



The app deliberately covers every major web security concept: CSRF tokens, HttpOnly cookies, session regeneration on login, mass assignment protection, and authorization checks on every mutation.



---



\## Topics Covered



\*\*Web Fundamentals\*\*

\- DNS resolution, TCP handshake, TLS handshake

\- HTTP request and response structure

\- Status codes (200, 301, 302, 401, 403, 404, 419, 422)

\- Statelessness and how sessions solve it

\- Cookie attributes: HttpOnly, Secure, SameSite, Expires



\*\*Laravel\*\*

\- Laravel 11 architecture and directory structure

\- Front controller pattern (`public/index.php`)

\- Routing: web routes, API routes, resource routes, route model binding

\- Controllers, views (Blade), models (Eloquent)

\- Service container and facades

\- Middleware: built-in, custom, global vs route-level

\- Artisan CLI



\*\*Security\*\*

\- Layered defense model

\- CSRF: how the attack works, how tokens prevent it, the 419 error

\- XSS: reflected, stored, DOM-based; why XSS defeats CSRF

\- HTTPS: TLS configuration, HSTS, Secure cookie flag

\- HttpOnly: what it protects against, what it doesn't

\- Same-Origin Policy vs CSRF

\- Real-world breach examples (Equifax, British Airways, Zoom)



\*\*Authentication\*\*

\- bcrypt: salt, cost factor, why MD5/SHA1 are wrong for passwords

\- `Hash::make()` and `Hash::check()`

\- `Auth::attempt()`, `Auth::login()`, `Auth::logout()`

\- Session fixation and why session ID is regenerated on login

\- Remember Me tokens

\- The `auth` middleware



\*\*Authorization\*\*

\- Authentication vs authorization

\- Gates (simple closures) vs Policies (model-bound classes)

\- `$this->authorize()`, `Gate::allows()`, `@can` in Blade

\- 403 vs 404 — the information hiding trade-off

\- Complex multi-user authorization (ownership + shared permissions)



\*\*Database \& Eloquent\*\*

\- Migrations: creating tables, modifying tables, rollback

\- Column types, modifiers, indexes, foreign keys, cascade deletes

\- Eloquent CRUD, mass assignment protection, `$fillable`

\- Query builder: where, orderBy, paginate, aggregate methods

\- Relationships: `belongsTo`, `hasMany`, `belongsToMany`

\- Pivot tables with extra columns (`withPivot`)

\- Eager loading and the N+1 problem

\- Soft deletes



\*\*Advanced\*\*

\- REST API design: resource URLs, HTTP verbs, versioning

\- API Resources for consistent JSON formatting

\- Laravel Sanctum for token-based authentication

\- JWT: structure, verification, the revocation problem

\- Feature testing with `RefreshDatabase`, `actingAs`, assertions

\- Model factories for test data

\- Queues and background jobs: `ShouldQueue`, dispatch, workers



---



\## References (Use Anytime)



The `10 - References \& Cheatsheets/` folder contains lookup-style notes you don't need to read front to back:



\- \*\*HTTP Status Codes\*\* — what every code means and when Laravel returns it

\- \*\*Security Checklist\*\* — run before every production deploy

\- \*\*Laravel Artisan Commands\*\* — every command grouped by category

\- \*\*Blade Syntax Reference\*\* — directives, loops, forms, auth, components

\- \*\*Eloquent Quick Reference\*\* — CRUD, querying, relationships, pivots, scopes



---



\## Background



This vault was built from a long-form conversational learning session using an apprenticeship approach: building the SecureNotes application from scratch while consistently asking "why does this work?", challenging incorrect assumptions, and tracing every abstraction back to the underlying HTTP or security concept it represents.



The learner started with no knowledge of DNS, TCP, cookies, or sessions. By the end of the session they had designed a complete social media database schema including visibility rules, follower relationships, and a multi-condition authorization matrix — independently, without prompting.



---



\## License



This vault is shared for personal educational use. Feel free to fork it, adapt it, and build on it.

