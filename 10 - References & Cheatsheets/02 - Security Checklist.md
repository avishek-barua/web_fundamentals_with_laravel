# 🔒 Security Checklist

#reference #security #checklist

**Related:** [[03 - Security/Security Overview]] | [[03 - Security/CSRF Attacks]] | [[03 - Security/XSS Attacks]]

---

## Before Every Deploy: Run This Checklist

### ✅ Input & Output Security

```
[ ] All user input displayed using Blade {{ }} (auto-escapes)
[ ] Never use {!! !!} unless content is pre-sanitized with HTMLPurifier
[ ] File uploads: validate mime type AND file extension
[ ] File uploads: store outside public directory, serve via controller
[ ] SQL: use Eloquent or parameterized queries (never string concat in SQL)
[ ] Validate all inputs with explicit rules
```

### ✅ HTTPS

```
[ ] SSL/TLS certificate installed and valid
[ ] HTTP redirects to HTTPS (301)
[ ] SESSION_SECURE_COOKIE=true in .env
[ ] APP_URL starts with https://
[ ] HSTS header configured
[ ] Certificate auto-renewal set up (Let's Encrypt / certbot)
```

### ✅ CSRF

```
[ ] @csrf in every POST/PUT/DELETE form
[ ] VerifyCsrfToken middleware active on web routes
[ ] API routes excluded (use Sanctum/JWT instead)
[ ] AJAX requests include X-CSRF-TOKEN header
```

### ✅ Cookies

```
[ ] SESSION_HTTP_ONLY=true (verify, don't assume)
[ ] SESSION_SECURE_COOKIE=true (in production)
[ ] SESSION_SAME_SITE=lax (or strict for high security)
[ ] Never disable HttpOnly for debugging in production
```

### ✅ Authentication

```
[ ] Passwords hashed with Hash::make() (bcrypt)
[ ] Never store plaintext passwords
[ ] Rate limiting on /login: Route::throttle('5,1')
[ ] Session regenerated on login: $request->session()->regenerate()
[ ] Session invalidated on logout
[ ] "Remember me" tokens hashed in database
[ ] Account enumeration prevented (same error for wrong email AND wrong password)
```

### ✅ Authorization

```
[ ] Every protected action calls $this->authorize() or Gate::authorize()
[ ] Policies cover: view, create, update, delete
[ ] Never rely on hidden form fields for ownership (always check in controller)
[ ] 403 returned (not 200) for unauthorized actions
```

### ✅ Environment

```
[ ] APP_DEBUG=false in production
[ ] APP_ENV=production
[ ] .env file not accessible from web (check web server config)
[ ] Sensitive keys not in version control
[ ] composer audit run (check for known vulnerabilities)
[ ] Dependencies up to date
```

### ✅ Headers

```
[ ] X-Frame-Options: SAMEORIGIN (prevent clickjacking)
[ ] X-Content-Type-Options: nosniff
[ ] Content-Security-Policy configured
[ ] Referrer-Policy: strict-origin-when-cross-origin
```

---

## Quick Security Status Check

```bash
# Check for known vulnerabilities in dependencies
composer audit

# Verify .env is not exposed
curl -I https://yourdomain.com/.env
# Should return 403 or 404, NOT 200

# Check APP_DEBUG is off
# Look for "Whoops" error pages in production → BAD
```

---

## See Also

- [[03 - Security/Security Overview]] — the layered defense model
- [[03 - Security/CSRF Attacks]] — why @csrf matters
- [[03 - Security/XSS Attacks]] — why {{ }} matters
