# 🔒 Security Overview

#security #overview

> 📍 **You are here:** Phase 3 — Step 1 of 4 | [[Learning Path|← Back to Learning Path]]
> **Previous:** [[02 - Laravel Core/03 - Middleware Pipeline]] | **Next:** [[02 - HTTPS and TLS]]

**Related:** [[02 - HTTPS and TLS]] | [[03 - CSRF Attacks]] | [[04 - XSS Attacks]] | [[04 - Authentication/02 - Password Hashing]]

---

## Security Is Layered

No single measure protects everything. Real security requires multiple overlapping layers.

```
Layer 1: Prevent XSS in the first place
  → Input validation, output escaping, Content Security Policy
  → THE MOST IMPORTANT LAYER — XSS bypasses everything else

Layer 2: Limit XSS damage if it happens
  → HttpOnly (can't steal session cookie via JS)
  → Secure flag (HTTPS only)
  → SameSite attribute

Layer 3: Prevent CSRF attacks
  → CSRF tokens
  → SameSite=Lax cookies (modern browsers)

Layer 4: Encrypt network traffic
  → HTTPS (prevents interception)
  → HSTS (force HTTPS)
```

---

## The Attack Matrix

```
ATTACK: evil.com tries to read socialnetwork.com cookies
  → JavaScript: document.cookie
  → Protection: Same-Origin Policy ✅ BLOCKS

ATTACK: evil.com makes a request to socialnetwork.com
  → Cookie auto-included: YES (browser behavior)
  → Protection: CSRF tokens ✅ BLOCKS (missing token)

ATTACK: XSS injected on socialnetwork.com
  → Read session cookie: HttpOnly ✅ BLOCKS
  → Read CSRF token from DOM: ✗ NO PROTECTION
  → Make authenticated requests: ✗ NO PROTECTION (has token + session)

ATTACK: Network interception (WiFi sniffing)
  → HTTP: ✗ Everything readable
  → HTTPS: ✅ Encrypted gibberish
```

---

## The Correct Security Priority (As A Developer)

### 1. Input Sanitization (Highest Priority)
XSS bypasses ALL other protections. You must prevent it first.

```php
// VULNERABLE
return "<h1>Hello {$request->input('name')}</h1>";

// SAFE — Blade auto-escapes
return view('greeting', ['name' => $request->input('name')]);
// In blade: <h1>Hello {{ $name }}</h1>
```

### 2. HTTPS
Without HTTPS, cookies travel as plaintext. HttpOnly and CSRF tokens become useless.

### 3. CSRF Tokens
Prevents cross-site request forgery. Always `@csrf` in forms.

### 4. HttpOnly Cookies
Defense-in-depth if XSS somehow occurs. Usually enabled by default — verify it.

---

## Real-World Breach Examples

| Breach | Cause | Result |
|--------|-------|--------|
| Equifax 2017 | Unpatched Apache Struts XSS | 147M records stolen |
| British Airways 2018 | XSS skimmer injected | £20M fine, 380K customers |
| Zoom 2019 | HTTP localhost server | Cameras activated without permission |

---

## Production Security Checklist

```
[ ] Input Sanitization
    [ ] All user input escaped in output
    [ ] Using Blade {{ }} for HTML output
    [ ] SQL queries use parameterized statements (Eloquent handles this)
    [ ] File uploads validated and stored safely

[ ] HTTPS Configuration
    [ ] SSL/TLS certificate installed
    [ ] HTTP redirects to HTTPS (301)
    [ ] SESSION_SECURE_COOKIE=true in production
    [ ] HSTS header enabled
    [ ] Certificate auto-renewal configured

[ ] CSRF Protection
    [ ] @csrf in all POST/PUT/DELETE forms
    [ ] VerifyCsrfToken middleware active on web routes
    [ ] APIs use token auth instead (excluded from CSRF)

[ ] Cookie Security
    [ ] HttpOnly enabled (verify config/session.php)
    [ ] Secure flag enabled in production
    [ ] SameSite=Lax or Strict

[ ] Authentication
    [ ] Passwords hashed with bcrypt/argon2
    [ ] Rate limiting on login endpoint
    [ ] Account enumeration prevention
    [ ] Session regenerated on login

[ ] Additional
    [ ] Security headers (X-Frame-Options, CSP)
    [ ] Regular dependency updates
    [ ] Error logging (not showing stack traces to users)
```

---
> 📍 **You are here:** Phase 3 — Step 1 of 4 | [[Learning Path|← Back to Learning Path]]
> **Previous:** [[02 - Laravel Core/03 - Middleware Pipeline]] | **Next:** [[02 - HTTPS and TLS]]
## See Also

- [[CSRF Attacks]] — detailed breakdown
- [[XSS Attacks]] — detailed breakdown
- [[HTTPS and TLS]] — configuring encryption
- [[04 - Authentication/Password Hashing]] — why bcrypt
