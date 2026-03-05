# 🔄 The Statelessness Problem

#foundations #http #state

> 📍 **You are here:** Phase 1 — Step 2 of 3 | [[Learning Path|← Back to Learning Path]]
> **Previous:** [[01 - HTTP Fundamentals]] | **Next:** [[03 - Cookies and Sessions]]

**Related:** [[01 - HTTP Fundamentals]] | [[03 - Cookies and Sessions]]

---

## HTTP Is Stateless By Design

Each HTTP request is a completely isolated event. The server has no memory of previous requests — every request arrives as if from a stranger.

```
Request 1: GET /login   (user types credentials)
Request 2: GET /profile (who sent this? no idea.)
```

This was a deliberate design choice. Statelessness makes HTTP:
- Simpler to implement
- Easier to scale (any server can handle any request)
- More resilient (no shared state to corrupt)

---

## The Problem This Creates

Real applications need to know *who* is making a request:
- Show the right user's data
- Allow access to protected pages
- Maintain a shopping cart
- Remember login state

---

## Three Ways to Solve It

### Option 1: Cookies + Server Sessions (Traditional)
Browser stores a session ID → server stores the actual data.
- ✅ Data is server-side (more secure)
- ✅ Works without JavaScript
- ❌ Doesn't scale across multiple servers without shared session storage
- **This is what Laravel uses by default**

### Option 2: JWTs (JSON Web Tokens)
Server signs a token containing user data → browser stores it → sends with every request.
- ✅ Stateless on the server (no session storage needed)
- ✅ Works across multiple servers easily
- ❌ Can't invalidate tokens before expiry without a denylist
- ❌ Token theft is permanent until expiry
- **Used in APIs and SPAs**

### Option 3: URL Parameters
Append session ID to every URL: `/profile?sess=abc123`
- ✅ Simple
- ❌ Session IDs visible in browser history, server logs, Referer headers
- ❌ Easy to accidentally share (paste URL = share session)
- **Never use this for authentication**

---

## Why Cookies Won

Cookies are the right tool because:
1. Browser sends them automatically (no JS required)
2. Scoped to domain (won't be sent to other sites accidentally)
3. Can be made HttpOnly (inaccessible to JavaScript)
4. Can be made Secure (HTTPS only)
5. Session data stays on the server

---
> 📍 **You are here:** Phase 1 — Step 2 of 3 | [[Learning Path|← Back to Learning Path]]
> **Previous:** [[01 - HTTP Fundamentals]] | **Next:** [[03 - Cookies and Sessions]]
## See Also

- [[Cookies and Sessions]] — the full mechanism
- [[HTTP Fundamentals]] — the stateless protocol
- [[08 - Advanced Concepts/JWT Tokens]] — the stateless alternative
