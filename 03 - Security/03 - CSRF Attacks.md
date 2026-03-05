# 🛡️ CSRF Attacks

#security #csrf #attacks

> 📍 **You are here:** Phase 3 — Step 3 of 4 | [[Learning Path|← Back to Learning Path]]
> **Previous:** [[02 - HTTPS and TLS]] | **Next:** [[04 - XSS Attacks]]

**Related:** [[01 - Security Overview]] | [[04 - XSS Attacks]] | [[01 - Foundations/03 - Cookies and Sessions]]

---

## What Is CSRF?

**Cross-Site Request Forgery** — an attacker tricks your browser into making an authenticated request to a site you're already logged into, without your knowledge.

---

## The Attack Scenario

**Setup:**
- Alice is logged into `socialnetwork.com` (cookie: `session=abc123`)
- Alice visits `evil.com`

**Attack:**
```html
<!-- On evil.com — invisible to Alice -->
<form action="https://socialnetwork.com/delete-account" method="POST">
  <input type="hidden" name="confirm" value="yes">
</form>
<script>document.forms[0].submit();</script>
```

**What happens:**
```
POST /delete-account
Host: socialnetwork.com
Cookie: session=abc123  ← Browser auto-includes this!
Body: confirm=yes
```

The browser automatically includes Alice's cookies because the request targets `socialnetwork.com`.

---

## Why Cookies Are Auto-Sent

This is fundamental browser behavior. The Same-Origin Policy prevents JavaScript on `evil.com` from **reading** `socialnetwork.com` cookies — but it does NOT prevent the browser from **sending** them automatically.

```
Same-Origin Policy protects: READING cookies from another domain
Does NOT protect: Browser auto-sending cookies on cross-site requests
```

---

## How CSRF Tokens Defend Against This

**The key insight:** The attacker can make your browser send a request, but they cannot see the contents of `socialnetwork.com`'s pages — so they can't know the CSRF token.

**Token flow:**
```
1. Server generates random token: abc789
2. Stores it in session: session['_token'] = 'abc789'
3. Puts it in form as hidden field:
   <input type="hidden" name="_token" value="abc789">

4. User submits form → _token=abc789 sent in body

5. Server compares:
   session['_token'] == request['_token']?
   abc789 == abc789 ✓ → Allow
```

**Attacker's problem:**
```
Attacker form submits without _token
Server checks: no token → 419 Page Expired → REJECT
```

---

## Laravel's Implementation

```blade
{{-- Always include in every POST/PUT/DELETE form --}}
<form method="POST" action="/delete-account">
    @csrf
    {{-- Generates: <input type="hidden" name="_token" value="xyz..."> --}}
    <button type="submit">Delete Account</button>
</form>
```

```php
// For AJAX requests — include in headers
// JavaScript:
fetch('/api/action', {
    method: 'POST',
    headers: {
        'X-CSRF-TOKEN': document.querySelector('meta[name="csrf-token"]').content
    }
});
```

```html
<!-- In your layout's <head> -->
<meta name="csrf-token" content="{{ csrf_token() }}">
```

---

## When to Exclude from CSRF

API routes that use token-based authentication (Sanctum/JWT) don't need CSRF because:
1. They don't use cookies for auth
2. They use Authorization header with Bearer token
3. Browsers can't set custom Authorization headers cross-site

```php
// bootstrap/app.php
->withMiddleware(function (Middleware $middleware) {
    $middleware->validateCsrfTokens(except: [
        'api/*',  // API routes use Sanctum/JWT instead
    ]);
})
```

---

## The 419 Error

When you see `419 | Page Expired` in Laravel, it means:
- CSRF token missing from request
- CSRF token expired (session expired, then you submitted old form)
- CSRF token mismatch

**Fix:**
1. Add `@csrf` to your form
2. If token expired, just refresh the page and resubmit
3. Check session config isn't too short

---

## CSRF vs XSS

| Attack | What It Does | Token Protects? |
|--------|-------------|-----------------|
| CSRF | Makes browser send a request you didn't intend | ✅ Yes |
| XSS | Injects malicious JS into your page | ✅ Partially (can't read HttpOnly cookie but CAN read token from DOM) |

**XSS bypasses CSRF:** If an attacker can run JS on your domain, they can read the CSRF token from the DOM and use it in a forged request. This is why preventing XSS is the highest priority.

---
> 📍 **You are here:** Phase 3 — Step 3 of 4 | [[Learning Path|← Back to Learning Path]]
> **Previous:** [[02 - HTTPS and TLS]] | **Next:** [[04 - XSS Attacks]]
## See Also

- [[Security Overview]] — full attack matrix
- [[XSS Attacks]] — why XSS defeats CSRF
- [[01 - Foundations/Cookies and Sessions]] — SameSite attribute
