# 🏠 Laravel Learning Vault — Dashboard

> *"We both strive for accuracy. Either of us can be wrong, and we correct each other through reasoning, evidence, and experiments."*

---

## 🚀 Start Here

> **New to the vault?** Don't browse randomly.
> Open [[Learning Path]] first — it tells you the exact order to read every note, what to build, and how to know when you're ready to advance.

---

## 🎯 Current Status

| Metric | Value |
|--------|-------|
| 📅 Course Start | 2025 |
| 🔥 Current Streak | Track manually |
| ✅ Modules Completed | 7 / 12 |
| 🏗️ Projects Built | SecureNotes App |
| 📈 Level | Intermediate |

---

## 🗺️ Vault Navigation

| Section | Link | Status |
|---------|------|--------|
| 🌐 Web Foundations | [[01 - Foundations/HTTP Fundamentals]] | ✅ Done |
| 🍪 Cookies & Sessions | [[01 - Foundations/Cookies and Sessions]] | ✅ Done |
| 🔒 Security Principles | [[03 - Security/Security Overview]] | ✅ Done |
| ⚡ Laravel Core | [[02 - Laravel Core/Laravel Architecture]] | ✅ Done |
| 🔑 Authentication | [[04 - Authentication/Authentication Overview]] | ✅ Done |
| 🛡️ Authorization | [[05 - Authorization/Authorization Overview]] | ✅ Done |
| 🗄️ Database & Eloquent | [[06 - Database & Eloquent/Eloquent ORM]] | ✅ Done |
| 🏗️ Building SecureNotes | [[07 - Building SecureNotes/Project Overview]] | ✅ Done |
| 🚀 Advanced Concepts | [[08 - Advanced Concepts/Advanced Overview]] | 🔄 Next |
| 🎯 Goals & Roadmap | [[09 - Goals & Roadmap/Learning Goals]] | 📋 Review |

---

## ⚡ Quick Reference Cards

- [[10 - References & Cheatsheets/Laravel Artisan Commands]]
- [[10 - References & Cheatsheets/Security Checklist]]
- [[10 - References & Cheatsheets/HTTP Status Codes]]
- [[10 - References & Cheatsheets/Blade Syntax Reference]]
- [[10 - References & Cheatsheets/Eloquent Quick Reference]]

---

## 🧠 Core Concepts You've Mastered

```
HTTP Protocol         ████████████ 100%
Cookies & Sessions    ████████████ 100%
CSRF Protection       ████████████ 100%
XSS Prevention        ████████████ 100%
Password Hashing      ████████████ 100%
Laravel Routing       ████████████ 100%
Middleware Pipeline   ████████████ 100%
Eloquent ORM          ████████████ 100%
Authentication        ████████████ 100%
Authorization/Policies █████████░░  85%
Database Design       ████████████ 100%
REST APIs             ██████░░░░░░  50%
```

---

## 📓 Recent Study Notes

- [[04 - Authentication/Password Hashing]] — bcrypt, rainbow tables, why cost factor matters
- [[03 - Security/CSRF Attacks]] — token validation, the 419 error
- [[03 - Security/XSS Attacks]] — why XSS defeats CSRF
- [[05 - Authorization/Policies and Gates]] — who can do what
- [[06 - Database & Eloquent/Relationships]] — belongs to, has many, many-to-many

---

## 🚧 What To Build Next

1. **REST API** — add API routes to SecureNotes, use Sanctum tokens
2. **Email Verification** — tie into the `email_verified_at` column you already have
3. **Rate Limiting** — protect auth endpoints from brute force
4. **Background Jobs** — send emails asynchronously via queues
5. **Testing** — write Feature tests for auth and CRUD

---

## 💡 Key Insight To Never Forget

> **Nothing "comes by default" that you don't verify and configure.**
> HTTPS is not automatic. HttpOnly can be disabled. CSRF can be excluded.
> A developer who understands security configures it deliberately — not accidentally.

---

## 🔗 Learning Path

> Full step-by-step sequence with checkpoints → [[Learning Path]]

Quick summary:
```
Foundations → Laravel Core → Security → Auth → Authorization
    → Database & Eloquent → SecureNotes Project → Advanced
```

---

*Vault maintained as a living document — update after each study session.*
