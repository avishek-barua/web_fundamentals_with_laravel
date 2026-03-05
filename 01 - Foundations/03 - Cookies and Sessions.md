# 🍪 Cookies and Sessions

#foundations #cookies #sessions #state

> 📍 **You are here:** Phase 1 — Step 3 of 3 | [[Learning Path|← Back to Learning Path]]
> **Previous:** [[02 - Statelessness Problem]] | **Next:** [[02 - Laravel Core/01 - Laravel Architecture]]

**Related:** [[01 - HTTP Fundamentals]] | [[02 - Statelessness Problem]] | [[04 - Authentication/01 - Authentication Overview]]

---

## The Core Problem

HTTP is stateless. Two requests from the same browser look identical to the server — there's no way to tell they're from the same person without extra mechanisms.

```
Request 1: GET /login    → Server sees: anonymous request
Request 2: GET /dashboard → Server sees: another anonymous request
```

Cookies + Sessions together solve this.

---

## Cookies

A cookie is a small piece of data stored **in the browser**, sent automatically with every request to the matching domain.

### How It Works

**First visit:**
```http
Server → Browser:
  HTTP/1.1 200 OK
  Set-Cookie: session_id=random123abc; HttpOnly; Secure; SameSite=Lax
```

**Browser saves this automatically.**

**Every subsequent request:**
```http
Browser → Server:
  GET /dashboard
  Cookie: session_id=random123abc
```

The browser includes the cookie automatically — you don't write code to send it.

---

### Cookie Attributes

| Attribute | What It Does |
|-----------|-------------|
| `HttpOnly` | JavaScript **cannot** read this cookie. Protects against XSS cookie theft. |
| `Secure` | Cookie only sent over HTTPS. Never sent over plain HTTP. |
| `SameSite=Lax` | Cookie not sent on cross-site POST requests. Defends against CSRF. |
| `SameSite=Strict` | Cookie never sent on cross-site requests at all. |
| `Expires=date` | When cookie expires. Without this → session cookie (deleted on browser close). |
| `Domain=` | Which domain can receive this cookie. |
| `Path=` | Which URL paths the cookie applies to. |

---

### Session Cookies vs Persistent Cookies

| Type | Lifetime | Storage |
|------|----------|---------|
| **Session cookie** | Until browser closes | Browser memory |
| **Persistent cookie** | Until `Expires` date | Browser disk storage |

> **Your original misconception:** "Cookie is temporary and session is for long-term use."
> 
> ✅ **Correction:** Cookie *lifetime* is independent from server-side session lifetime. You can have a persistent cookie pointing to a short-lived server session, or vice versa.

---

## Sessions

A session is data stored **on the server**, identified by an ID that travels in a cookie.

### The Two-Part System

```
BROWSER                          SERVER
┌─────────────────┐              ┌──────────────────────────┐
│ Cookie:         │  ──────────> │ Session Storage:         │
│ sess_id=abc123  │  Every req   │ abc123 => {              │
│                 │  includes    │   user_id: 42,           │
└─────────────────┘  this       │   cart: [...]            │
                                 │ }                        │
                                 └──────────────────────────┘
```

### Where Sessions Can Be Stored

| Driver | Pros | Cons |
|--------|------|------|
| `file` | Simple, no setup | Slow for high traffic, can't scale horizontally |
| `database` | Queryable, visible | Adds DB load |
| `redis` | Fast, scalable | Requires Redis setup |
| `cookie` | No server storage | Data visible to user (encrypted but limited) |
| `memcached` | Fast | Data lost on restart |

**Laravel config:** `config/session.php` → `'driver'`

---

### Session Lifecycle in Laravel

```
1. Request arrives with Cookie: laravel_session=xyz789
2. Laravel reads session driver, looks up xyz789
3. Deserializes session data → PHP array
4. Your code reads/writes: session('key'), $request->session()->put(...)
5. At end of request, session data serialized and saved back
6. If session ID regenerated (on login), new Set-Cookie sent
```

---

## Laravel Session Configuration

```php
// config/session.php — key settings to know

'driver' => env('SESSION_DRIVER', 'database'),  // where data lives

'lifetime' => env('SESSION_LIFETIME', 120),      // minutes before expiry

'expire_on_close' => env('SESSION_EXPIRE_ON_CLOSE', false), // session cookie behavior

'encrypt' => env('SESSION_ENCRYPT', false),      // encrypt session payload

'http_only' => env('SESSION_HTTP_ONLY', true),   // HttpOnly flag

'secure' => env('SESSION_SECURE_COOKIE', null),  // Secure flag (null = auto-detect HTTPS)

'same_site' => env('SESSION_SAME_SITE', 'lax'),  // SameSite attribute
```

> ⚠️ **These are not truly "default."** You can override any of these in `.env`. As a developer, you must verify production config explicitly.

---

## Working with Sessions in Laravel

```php
// Store data
$request->session()->put('key', 'value');
session(['key' => 'value']);

// Retrieve data
$value = $request->session()->get('key');
$value = session('key', 'default_if_missing');

// Flash data (only available on next request — for success messages)
$request->session()->flash('success', 'Saved!');
return redirect()->with('success', 'Saved!');  // shorthand

// Remove data
$request->session()->forget('key');

// Regenerate session ID (do this on login — prevents session fixation)
$request->session()->regenerate();

// Invalidate entire session (do this on logout)
$request->session()->invalidate();
```

---

## What Happens On Login (Auth::login)

```
1. Verify credentials
2. Store user_id in session: session(['auth.id' => 42])
3. Regenerate session ID (prevent session fixation attack)
4. Send new Set-Cookie with new session ID
```

**Why regenerate?** If an attacker obtained the pre-login session ID, regenerating it on login makes that stolen ID useless.

---

## What Happens On Logout

```
1. Invalidate session (delete all session data + session record)
2. Regenerate CSRF token
3. Redirect to login
```

---
> 📍 **You are here:** Phase 1 — Step 3 of 3 | [[Learning Path|← Back to Learning Path]]
> **Previous:** [[02 - Statelessness Problem]] | **Next:** [[02 - Laravel Core/01 - Laravel Architecture]]
## See Also

- [[HTTP Fundamentals]] — how cookies travel in headers
- [[Statelessness Problem]] — why this all exists
- [[03 - Security/XSS Attacks]] — how cookies can be stolen
- [[03 - Security/CSRF Attacks]] — how cookies are abused cross-site
