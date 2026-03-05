# 🚀 Advanced Concepts Overview

#advanced #roadmap

> 📍 **You are here:** Phase 8 — Entry point | [[Learning Path|← Back to Learning Path]]
> **Previous:** Build your second project first. Then pick any file in this section.

**Related:** [[01 - REST API Design]] | [[02 - JWT Tokens]] | [[03 - Testing in Laravel]] | [[04 - Queues and Jobs]]

---

## You've Mastered the Core

By completing the SecureNotes project, you understand:
- How HTTP actually works
- Session-based authentication
- CSRF and XSS protection
- Eloquent ORM and relationships
- Authorization with Policies
- Database design and migrations

**Now: expand from "it works" to "production-grade."**

---

## Advanced Topics Map

```
Where you are:
  Session-based web app (SecureNotes) ✅

Next steps:
  ┌─────────────────────────────────────┐
  │  REST APIs + Sanctum               │  ← Most immediately useful
  │  Testing (Feature + Unit)          │  ← Professional requirement
  │  Email + Queues                    │  ← Every real app needs this
  │  JWT Tokens                        │  ← SPAs and mobile apps
  │  Service / Repository Pattern      │  ← Code architecture
  │  Events + Listeners                │  ← Decoupled architecture
  │  Caching (Redis)                   │  ← Performance
  │  Broadcasting (WebSockets)         │  ← Real-time features
  └─────────────────────────────────────┘
```

---

## Quick Descriptions

| Topic | What You'll Learn | Why It Matters |
|-------|------------------|---------------|
| [[REST API Design]] | Stateless APIs, resource conventions, API versioning | Every modern app needs an API |
| [[JWT Tokens]] | Token-based auth, stateless vs stateful, pros/cons | Mobile apps, SPAs, microservices |
| [[Testing in Laravel]] | Feature tests, unit tests, mocking | Catch bugs before production |
| [[Queues and Jobs]] | Async processing, email, notifications | Performance, user experience |
| [[Caching Strategies]] | Redis, cache tags, invalidation | Scale under load |
| [[Service Pattern]] | Service classes, repository pattern | Maintainable codebases |

---

## Recommended Learning Order

### Phase 1: Immediate (1-2 weeks)
1. **REST APIs with Sanctum** — Add API routes to SecureNotes
2. **Feature Testing** — Test your auth and CRUD flows

### Phase 2: Core Skills (1 month)
3. **Email + Queues** — Send verification emails asynchronously
4. **Form Request Classes** — Extract validation from controllers
5. **API Resources** — Format JSON responses consistently

### Phase 3: Professional (2-3 months)
6. **Service Pattern** — Refactor business logic out of controllers
7. **Caching** — Cache expensive queries
8. **Events & Listeners** — Decouple side effects
9. **Broadcasting** — Real-time notifications

---
> 📍 **You are here:** Phase 8 — Entry point | [[Learning Path|← Back to Learning Path]]
> **Previous:** Build your second project first. Then pick any file in this section.
## See Also

- [[JWT Tokens]] — token auth deep dive
- [[REST API Design]] — building APIs
- [[Testing in Laravel]] — writing tests
- [[09 - Goals & Roadmap/Learning Goals]] — your personal roadmap
