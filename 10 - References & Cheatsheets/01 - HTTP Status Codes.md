# 📡 HTTP Status Codes

#reference #http #cheatsheet

**Related:** [[01 - Foundations/HTTP Fundamentals]]

---

## 2xx — Success

| Code | Name | Meaning |
|------|------|---------|
| `200` | OK | Request succeeded, response body contains data |
| `201` | Created | Resource was created (after POST) |
| `204` | No Content | Success but no body (after DELETE) |

---

## 3xx — Redirection

| Code | Name | Meaning |
|------|------|---------|
| `301` | Moved Permanently | Resource permanently at new URL (browser caches this) |
| `302` | Found | Temporary redirect (standard `redirect()` in Laravel) |
| `304` | Not Modified | Cached version is still valid |

---

## 4xx — Client Errors

| Code | Name | Meaning | Laravel |
|------|------|---------|---------|
| `400` | Bad Request | Malformed request | `abort(400)` |
| `401` | Unauthorized | Not authenticated (not logged in) | API: not authenticated |
| `403` | Forbidden | Authenticated but not allowed | `abort(403)` |
| `404` | Not Found | Resource doesn't exist | `abort(404)` or `findOrFail()` |
| `405` | Method Not Allowed | Wrong HTTP method for this route | Laravel auto-handles |
| `419` | Page Expired | CSRF token mismatch | **Laravel-specific** |
| `422` | Unprocessable Entity | Validation failed | Laravel validation |
| `429` | Too Many Requests | Rate limited | `throttle` middleware |

---

## 5xx — Server Errors

| Code | Name | Meaning |
|------|------|---------|
| `500` | Internal Server Error | Bug in your code |
| `502` | Bad Gateway | Upstream server error |
| `503` | Service Unavailable | App in maintenance mode |

---

## 401 vs 403: The Crucial Difference

```
401 Unauthorized → "I don't know who you are" → Go login
403 Forbidden    → "I know who you are, but you can't do this" → Access denied

Example:
  Not logged in + try to view /dashboard → 302 redirect to /login (or 401 for APIs)
  Logged in + try to edit someone else's note → 403 Forbidden
```

---

## Laravel Quick Reference

```php
// Return status codes
return response('Not Found', 404);
return response()->json(['error' => 'msg'], 422);

// Abort helpers
abort(403);
abort(404);
abort_if($condition, 403);
abort_unless($condition, 403);

// Redirect
return redirect('/login');             // 302
return redirect()->route('login');     // 302 to named route
return redirect()->away('https://...');// 302 to external URL
```
