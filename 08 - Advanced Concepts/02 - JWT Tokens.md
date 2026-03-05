# 🎫 JWT Tokens

#advanced #jwt #api #authentication

**Related:** [[REST API Design]] | [[04 - Authentication/Authentication Overview]] | [[01 - Foundations/Statelessness Problem]]

---

## JWT vs Session Authentication

| | Sessions | JWT |
|--|---------|-----|
| **State on server** | Yes (session storage) | No (stateless) |
| **Token location** | Cookie (auto-sent) | Authorization header / localStorage |
| **Revocation** | Instant (delete session) | Hard (wait for expiry) |
| **Scales across servers** | Needs shared storage | Easy (any server can verify) |
| **Best for** | Traditional web apps | APIs, SPAs, mobile apps |

---

## JWT Structure

A JWT is three Base64-encoded JSON objects joined by dots:

```
eyJhbGciOiJIUzI1NiJ9.eyJ1c2VyX2lkIjoxfQ.signature
     HEADER                  PAYLOAD           SIGNATURE
```

**Decoded:**
```json
Header:  { "alg": "HS256", "typ": "JWT" }
Payload: { "user_id": 1, "exp": 1234567890, "iat": 1234500000 }
```

**The signature** is created by signing Header + Payload with a secret key. Any modification to Header or Payload invalidates the signature.

---

## The Verification Flow

```
Client sends:  Authorization: Bearer eyJhbGci...

Server:
  1. Split token into header.payload.signature
  2. Recreate expected signature: HMAC(header + payload, secret_key)
  3. Compare: expected == received?
  4. YES → trust the payload contents
  5. Check exp (expiry) → not expired?
  6. Extract user_id → user is authenticated
```

**No database lookup needed** — this is why JWTs are "stateless."

---

## The Revocation Problem

```
User logs out → you delete JWT from localStorage
But the token is still valid until expiry!

If attacker stole the token, they can still use it.
```

**Solutions:**
1. Short expiry (15 minutes) + refresh tokens
2. Token denylist in Redis/database (loses stateless benefit)
3. Use Sanctum (Laravel's token system) which stores tokens in DB

---

## Laravel Sanctum (Recommended)

Sanctum is Laravel's first-party API token system. Unlike raw JWT:
- Tokens stored in database → can be revoked instantly
- Simple to set up
- Works for both SPAs and mobile apps

```bash
composer require laravel/sanctum
php artisan vendor:publish --provider="Laravel\Sanctum\SanctumServiceProvider"
php artisan migrate
```

```php
// User model
use Laravel\Sanctum\HasApiTokens;

class User extends Authenticatable
{
    use HasApiTokens;
}
```

**Issuing a token:**
```php
// On login
$token = $user->createToken('mobile-app')->plainTextToken;

// Response
return response()->json([
    'token' => $token,
    'user'  => $user,
]);
```

**Using a token:**
```http
GET /api/notes
Authorization: Bearer 1|abc123xyz...
```

**Protecting routes:**
```php
// routes/api.php
Route::middleware('auth:sanctum')->group(function () {
    Route::apiResource('notes', NoteController::class);
});
```

**Revoking tokens:**
```php
// Logout (revoke current token)
$request->user()->currentAccessToken()->delete();

// Revoke all tokens (force logout everywhere)
$request->user()->tokens()->delete();
```

---

## When To Use What

| Scenario | Use |
|---------|-----|
| Traditional web app with Blade views | Session auth |
| Vue/React SPA with Laravel backend | Sanctum (cookie mode) |
| Mobile app | Sanctum (token mode) |
| Third-party API integration | Laravel Passport (OAuth2) |
| Microservices | JWT or Passport |

---

## See Also

- [[REST API Design]] — building the API that uses tokens
- [[04 - Authentication/Authentication Overview]] — session-based auth
- [[01 - Foundations/Statelessness Problem]] — why stateless matters
