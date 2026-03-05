# 📖 How To Navigate This Vault

> Read this first. It tells you exactly which file to open next, in which order, and why.

---

## The Rule

**Follow the numbers.** Every folder and every file inside it is numbered. Go in order.
When you finish a file, the "See Also" section at the bottom tells you where to go next.

You do not need to read the whole vault at once. Work through one section at a time, build the code alongside, then move forward.

---

## Full Learning Sequence

This is the exact order to read every note in this vault, from zero to production-capable.

### 📦 Phase 1 — How The Web Actually Works
*Read before touching any Laravel code. These concepts underpin everything.*

| Order | File | Why Read This First |
|-------|------|---------------------|
| 1 | `01 - Foundations` → `01 - HTTP Fundamentals` | Understand DNS, TCP, TLS, requests, responses. Without this, Laravel is magic. |
| 2 | `01 - Foundations` → `02 - Statelessness Problem` | Understand *why* sessions and cookies exist at all. |
| 3 | `01 - Foundations` → `03 - Cookies and Sessions` | Understand the mechanism servers use to remember you. |

**Checkpoint:** Can you explain what happens when you type a URL and press Enter? Can you explain why a server can't tell two requests are from the same person? If yes, continue.

---

### 📦 Phase 2 — Laravel Fundamentals
*Now learn how Laravel wraps HTTP into something you can work with.*

| Order | File | Why Now |
|-------|------|---------|
| 4 | `02 - Laravel Core` → `01 - Laravel Architecture` | Understand the full structure before writing code. |
| 5 | `02 - Laravel Core` → `02 - Request Lifecycle` | See how a request travels through the framework, file by file. |
| 6 | `02 - Laravel Core` → `03 - Middleware Pipeline` | Understand the gatekeeper system that runs before your code. |

**Checkpoint:** Can you trace a request from `public/index.php` to your route handler and back? Can you explain what middleware is and when it runs?

---

### 📦 Phase 3 — Security Foundations
*Learn before building authentication — security concepts must precede implementation.*

| Order | File | Why Now |
|-------|------|---------|
| 7 | `03 - Security` → `01 - Security Overview` | The full attack map and layered defense model. |
| 8 | `03 - Security` → `02 - HTTPS and TLS` | Why no amount of other security matters without this. |
| 9 | `03 - Security` → `03 - CSRF Attacks` | Understand the attack before you use `@csrf`. |
| 10 | `03 - Security` → `04 - XSS Attacks` | Understand why XSS defeats everything else, including CSRF. |

**Checkpoint:** Can you explain the difference between CSRF and XSS? Can you explain why XSS is ranked the highest priority to prevent?

---

### 📦 Phase 4 — Authentication
*Now build login systems with full understanding of what they protect against.*

| Order | File | Why Now |
|-------|------|---------|
| 11 | `04 - Authentication` → `02 - Password Hashing` | Read this before the auth overview — it answers "why not store plaintext?" |
| 12 | `04 - Authentication` → `01 - Authentication Overview` | Registration, login, logout flows explained step by step. |

**Checkpoint:** Can you explain what bcrypt does and why the cost factor matters? Can you trace a login request from form submission to session creation?

---

### 📦 Phase 5 — Authorization
*Authentication tells you who. Authorization tells you what they can do.*

| Order | File | Why Now |
|-------|------|---------|
| 13 | `05 - Authorization` → `01 - Authorization Overview` | Understand Policies vs Gates and when to use each. |
| 14 | `05 - Authorization` → `02 - Policies and Gates` | Full NotePolicy example with real sharing logic. |

**Checkpoint:** Can you explain the difference between authentication and authorization? Can you write a Policy method that checks ownership?

---

### 📦 Phase 6 — Database and Eloquent
*Learn how data is stored, structured, and queried.*

| Order | File | Why Now |
|-------|------|---------|
| 15 | `06 - Database & Eloquent` → `01 - Migrations and Schema` | Version-controlled database schema. |
| 16 | `06 - Database & Eloquent` → `02 - Eloquent ORM` | CRUD, mass assignment protection, query builder. |
| 17 | `06 - Database & Eloquent` → `03 - Relationships` | belongsTo, hasMany, many-to-many pivot tables. |

**Checkpoint:** Can you create a migration, run it, and write Eloquent queries to create, read, update and delete records? Can you eager-load relationships?

---

### 📦 Phase 7 — The SecureNotes Project
*See everything assembled into one real application.*

| Order | File | Why Now |
|-------|------|---------|
| 18 | `07 - Building SecureNotes` → `01 - Project Overview` | Routes, controllers, views, database — the full map. |
| 19 | `07 - Building SecureNotes` → `02 - Note Sharing System` | Many-to-many authorization in practice. |

**Checkpoint:** Can you trace a request to edit a shared note through: route → middleware → controller → policy → model → view → response?

---

### 📦 Phase 8 — Advanced (After Building Something Real)
*Don't rush here. Build a second project first, then come back.*

| Order | File | Why |
|-------|------|-----|
| 20 | `08 - Advanced Concepts` → `00 - Advanced Overview` | Pick which topic to tackle next based on your goals. |
| 21 | `08 - Advanced Concepts` → `01 - REST API Design` | Turn any Laravel app into an API. |
| 22 | `08 - Advanced Concepts` → `02 - JWT Tokens` | Understand token auth vs session auth trade-offs. |
| 23 | `08 - Advanced Concepts` → `03 - Testing in Laravel` | Write tests that catch bugs before production. |
| 24 | `08 - Advanced Concepts` → `04 - Queues and Jobs` | Handle slow tasks asynchronously. |

---

### 📦 Phase 9 — Goals and Planning
*Review your progress and set your next targets.*

| Order | File | When |
|-------|------|------|
| 25 | `09 - Goals & Roadmap` → `01 - Learning Goals` | After each phase. Update the checkboxes. |
| 26 | `09 - Goals & Roadmap` → `02 - Future Goals` | When Phase 7 is complete. Plan what to build next. |

---

### 📦 Reference (Use Anytime)
*Don't read front to back — look things up as needed.*

| File | Use When |
|------|----------|
| `10 - References` → `01 - HTTP Status Codes` | You need to know what a code means |
| `10 - References` → `02 - Security Checklist` | Before deploying anything |
| `10 - References` → `03 - Laravel Artisan Commands` | You forgot a command |
| `10 - References` → `04 - Blade Syntax Reference` | Writing a template |
| `10 - References` → `05 - Eloquent Quick Reference` | Writing a query |

---

## How Long Each Phase Takes

| Phase | Estimated Time | Bottleneck |
|-------|---------------|-----------|
| 1 — Web Foundations | 1–2 days | Concepts take time to absorb |
| 2 — Laravel Core | 1–2 days | Set up Laragon, run the examples |
| 3 — Security | 1 day | Most is reading + understanding |
| 4 — Authentication | 2–3 days | Build the registration and login system |
| 5 — Authorization | 1–2 days | Add policies to your app |
| 6 — Database | 2–3 days | Write migrations, models, queries |
| 7 — SecureNotes | 3–5 days | Build the complete app |
| 8 — Advanced | 2–4 weeks | Each topic is a project unto itself |

---

## Signs You Are Ready To Move On

Don't advance until you can answer these without looking:

**After Phase 1:** What is the difference between a cookie and a session? What does `Set-Cookie` do?

**After Phase 2:** What file does every Laravel request enter through? What is middleware?

**After Phase 3:** How does a CSRF token prevent a cross-site attack? Why does XSS defeat CSRF?

**After Phase 4:** Why is `Hash::check()` used instead of comparing strings? What happens to the session ID when a user logs in?

**After Phase 5:** What is the difference between a Gate and a Policy? When does `$this->authorize()` return a 403?

**After Phase 6:** What is the N+1 problem? How does eager loading solve it?

**After Phase 7:** Can you build a similar app (a task manager, a blog, a contact book) entirely from memory?

---

## Quick Orientation Diagram

```
START
  ↓
01-01 HTTP Fundamentals
  ↓
01-02 Statelessness Problem
  ↓
01-03 Cookies and Sessions
  ↓
02-01 Laravel Architecture
  ↓
02-02 Request Lifecycle
  ↓
02-03 Middleware Pipeline
  ↓
03-01 Security Overview
  ↓
03-02 HTTPS and TLS
  ↓
03-03 CSRF Attacks
  ↓
03-04 XSS Attacks
  ↓
04-02 Password Hashing   ← read before auth overview
  ↓
04-01 Authentication Overview
  ↓
05-01 Authorization Overview
  ↓
05-02 Policies and Gates
  ↓
06-01 Migrations and Schema
  ↓
06-02 Eloquent ORM
  ↓
06-03 Relationships
  ↓
07-01 SecureNotes Project Overview
  ↓
07-02 Note Sharing System
  ↓
[BUILD A SECOND PROJECT]
  ↓
08 Advanced Concepts (pick your order)
  ↓
09 Goals Review
```

---

*This vault is a living document. After each study session, update `09 - Goals & Roadmap` → `01 - Learning Goals` with your progress.*
