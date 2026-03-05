# 🔐 HTTPS and TLS

#security #https #tls #encryption

> 📍 **You are here:** Phase 3 — Step 2 of 4 | [[Learning Path|← Back to Learning Path]]
> **Previous:** [[01 - Security Overview]] | **Next:** [[03 - CSRF Attacks]]

**Related:** [[01 - Security Overview]] | [[01 - Foundations/03 - Cookies and Sessions]]

---

## Why HTTPS Is Not Optional

Without HTTPS, every cookie, password, and form submission travels as readable plaintext. Anyone on the same network (coffee shop WiFi, ISP) can intercept it.

```
Without HTTPS — anyone sniffing the network sees:
  POST /login
  Cookie: session=abc123
  Body: email=alice@test.com&password=Secret123

With HTTPS — they see:
  ∂£©ƒ∞§¶†∑≈çÁÍ™£™∫ (encrypted gibberish)
```

---

## HTTPS Is NOT Automatic

> **Common misconception:** "HTTPS comes by default"

**It does not.** Your Laravel dev server runs HTTP:
```
http://127.0.0.1:8000  ← no encryption
```

HTTPS requires you to:
1. Obtain an SSL/TLS certificate
2. Configure your web server (Nginx/Apache)
3. Force redirects from HTTP to HTTPS
4. Configure session cookies to require HTTPS
5. Set up auto-renewal

---

## Setting Up HTTPS in Production

### Step 1: Get a Certificate (Free with Let's Encrypt)
```bash
# Using Certbot
sudo certbot --nginx -d yourdomain.com
```

### Step 2: Configure Nginx
```nginx
server {
    listen 443 ssl http2;
    server_name yourdomain.com;
    
    ssl_certificate /etc/letsencrypt/live/yourdomain.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/yourdomain.com/privkey.pem;
    
    # Redirect HTTP to HTTPS
    if ($scheme = http) {
        return 301 https://$server_name$request_uri;
    }
}
```

### Step 3: Configure Laravel
```env
# .env in production
APP_URL=https://yourdomain.com
SESSION_SECURE_COOKIE=true
```

```php
// app/Providers/AppServiceProvider.php
public function boot(): void
{
    if ($this->app->environment('production')) {
        URL::forceScheme('https');
    }
}
```

---

## HSTS (HTTP Strict Transport Security)

HSTS tells browsers: "Only ever connect to this site over HTTPS. Don't even try HTTP."

```php
// Middleware or response header
$response->headers->set(
    'Strict-Transport-Security', 
    'max-age=31536000; includeSubDomains'
);
```

This prevents protocol downgrade attacks.

---

## Local HTTPS with Laragon

Laragon can generate self-signed certificates for local development:
- Right-click Laragon → SSL → Enable SSL for your site
- Your browser will warn about self-signed cert (expected in dev)
- Accept the warning to test HTTPS behavior locally

---

## The `Secure` Cookie Flag

```php
// config/session.php
'secure' => env('SESSION_SECURE_COOKIE', null),
// null = auto-detect based on request scheme
// true = ALWAYS require HTTPS (set this in production)
```

With `Secure` flag: browser will never send the cookie over HTTP. Even if you accidentally link to an HTTP URL, the session won't travel.

---
> 📍 **You are here:** Phase 3 — Step 2 of 4 | [[Learning Path|← Back to Learning Path]]
> **Previous:** [[01 - Security Overview]] | **Next:** [[03 - CSRF Attacks]]
## See Also

- [[Security Overview]] — where HTTPS fits in the defense layers
- [[01 - Foundations/Cookies and Sessions]] — Secure cookie flag
