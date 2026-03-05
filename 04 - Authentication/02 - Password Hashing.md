# 🔐 Password Hashing

#security #authentication #passwords #bcrypt

> 📍 **You are here:** Phase 4 — Step 1 of 2 (read this before the Auth Overview) | [[Learning Path|← Back to Learning Path]]
> **Previous:** [[03 - Security/04 - XSS Attacks]] | **Next:** [[01 - Authentication Overview]]

**Related:** [[01 - Authentication Overview]] | [[03 - Security/01 - Security Overview]]

---

## Why You NEVER Store Plaintext Passwords

If your database is breached:
```
Plaintext: password123  → Attacker immediately has user's password
Hashed:    $2y$12$abc...  → Attacker has to crack it (very hard if done right)
```

Users reuse passwords across sites. A breach of your site could compromise their bank account.

---

## Hashing vs Encryption

| | Hashing | Encryption |
|--|---------|-----------|
| **Reversible?** | No | Yes (with key) |
| **Use for passwords** | ✅ Yes | ❌ Never |
| **Use for data you need back** | ❌ No | ✅ Yes |
| **Examples** | bcrypt, argon2 | AES-256 |

**Why not encryption?** If your encryption key is stolen, all passwords are compromised. With hashing, there's no key to steal.

---

## How bcrypt Works

```
Input:    "Secret123"
Salt:     random_bytes (generated per password)
Cost:     12 (number of rounds = 2^12 = 4,096 iterations)

Process:  hash(hash(hash(...4096 times...))) + salt

Output:   "$2y$12$randomsalt.../somehashedvalue..."
```

The output always starts with `$2y$12$` — this encodes the algorithm and cost factor.

### The Cost Factor

```
Cost 12 → ~250ms to hash
Cost 13 → ~500ms to hash (doubles each increment)
Cost 14 → ~1,000ms to hash

For an attacker with fast hardware, trying 1 billion guesses/second:
  Cost 12 → 250ms × 1B guesses = 277 days to crack one hash
```

**The cost factor makes brute-force impractical.**

---

## Why Simple Hashes Are Not Enough

```
MD5/SHA1 are NOT for passwords:
  - No salt → Rainbow table attacks
  - Too fast → Millions of guesses per second
  - MD5("password") = always "5f4dcc3b5aa..." → Lookup tables trivial
```

**Rainbow tables:** Precomputed databases of hash → plaintext pairs. Bcrypt defeats this because each password gets a unique random salt, so precomputing is impossible.

---

## Laravel Implementation

```php
use Illuminate\Support\Facades\Hash;

// Hashing a password (on registration)
$hashed = Hash::make('Secret123');
// Returns: $2y$12$abc...xyz (different every time, even for same input)

// Verifying a password (on login)
if (Hash::check('Secret123', $storedHash)) {
    // Password matches!
}

// Laravel's Auth::attempt() does Hash::check() internally
Auth::attempt(['email' => $email, 'password' => $plaintext]);
```

---

## Configuring bcrypt Cost

```php
// config/hashing.php
'bcrypt' => [
    'rounds' => env('BCRYPT_ROUNDS', 12),  // default: 12
],
```

```env
# .env
BCRYPT_ROUNDS=12  # Increase to 13-14 on faster servers
```

**Rule of thumb:** Choose the highest cost that keeps hashing under 350ms on your production server.

---

## Checking if Hash Needs Rehash

As servers get faster, you should increase the cost factor over time. Laravel supports rehashing on login:

```php
if (Hash::needsRehash($user->password)) {
    $user->password = Hash::make($request->password);
    $user->save();
}
```

---

## Argon2 (Alternative)

Laravel also supports argon2id, which is considered slightly more secure and memory-hard:

```env
HASHING_DRIVER=argon2id
```

bcrypt is still fine for most applications. argon2id is better when your threat model includes attackers with specialized hardware.

---
> 📍 **You are here:** Phase 4 — Step 1 of 2 (read this before the Auth Overview) | [[Learning Path|← Back to Learning Path]]
> **Previous:** [[03 - Security/04 - XSS Attacks]] | **Next:** [[01 - Authentication Overview]]
## See Also

- [[Authentication Overview]] — full registration and login flow
- [[03 - Security/Security Overview]] — layered defense
