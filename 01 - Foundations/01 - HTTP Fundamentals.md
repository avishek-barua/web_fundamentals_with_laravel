# 🌐 HTTP Fundamentals

#foundations #http #protocol

> 📍 **You are here:** Phase 1 — Step 1 of 3 | [[Learning Path|← Back to Learning Path]]
> **Next file:** [[02 - Statelessness Problem]]

**Related:** [[03 - Cookies and Sessions]] | [[02 - Statelessness Problem]] | [[02 - Laravel Core/01 - Laravel Architecture]]

---

## What Is HTTP?

HTTP (HyperText Transfer Protocol) is the language browsers and servers use to communicate. It is **stateless** — each request is completely independent and knows nothing about previous requests.

---

## The Full Journey of a Web Request

When you type `https://example.com/notes` and hit Enter:

### 1. DNS Resolution

```
Your browser: "I need the IP for example.com"
DNS Server:   "That's 93.184.216.34"
```

**Mental model:** DNS is a phone book. Domain names are human-friendly labels for IP addresses. Every request starts with this lookup (unless cached).

> **Double-check:** DNS results are cached at multiple levels — browser, OS, router, ISP. A cached result means no DNS lookup happens. This is why DNS changes can take time to propagate.

---

### 2. TCP Connection (Three-Way Handshake)

```
Browser → Server:  SYN   ("Hello, I want to connect")
Server  → Browser: SYN-ACK ("OK, I'm ready")
Browser → Server:  ACK   ("Great, let's talk")
```

**Why TCP?** HTTP needs a *reliable* connection. TCP guarantees packets arrive in order and resends lost packets. HTTP/3 uses QUIC instead of TCP — worth knowing as modern infrastructure moves that way.

---

### 3. TLS Handshake (HTTPS only)

```
Browser → Server:  "Here are encryption methods I support"
Server  → Browser: "Use this one. Here's my certificate"
Browser:           *verifies certificate against trusted CAs*
Both:              *agree on shared encryption keys*
```

**Why?** Plain HTTP sends everything as readable text. Anyone on the same network can intercept it. TLS encrypts everything — attackers see gibberish.

> **Important:** TLS certificates must be obtained, configured, and renewed. They are NOT automatic.

---

### 4. HTTP Request Structure

```http
GET /notes HTTP/1.1
Host: example.com
User-Agent: Mozilla/5.0 (Windows NT 10.0; Win64; x64)
Accept: text/html,application/xhtml+xml
Accept-Language: en-US,en;q=0.9
Cookie: session_id=abc123xyz
```

| Part | Meaning |
|------|---------|
| `GET` | HTTP method — asking for data |
| `/notes` | Path / resource |
| `HTTP/1.1` | Protocol version |
| Headers | Key-value metadata |
| Body | Empty for GET; contains data for POST |

**HTTP Methods:**

| Method | Purpose | Has Body? |
|--------|---------|-----------|
| `GET` | Retrieve data | No |
| `POST` | Submit/create data | Yes |
| `PUT` | Replace a resource | Yes |
| `PATCH` | Partial update | Yes |
| `DELETE` | Remove a resource | No |

> **HTML forms only support GET and POST.** Laravel uses a hidden `_method` field to simulate PUT/PATCH/DELETE — this is called *method spoofing*.

---

### 5. HTTP Response Structure

```http
HTTP/1.1 200 OK
Content-Type: text/html; charset=UTF-8
Content-Length: 1234
Set-Cookie: session_id=xyz789; HttpOnly; Secure
Cache-Control: no-cache

<!DOCTYPE html>
<html>...
```

| Part | Meaning |
|------|---------|
| Status line | Protocol + status code + text |
| Response headers | Metadata about the response |
| Empty line | Separator between headers and body |
| Body | Actual content (HTML, JSON, image...) |

---

## Common Status Codes

| Code | Meaning |
|------|---------|
| `200 OK` | Success |
| `201 Created` | Resource was created |
| `301 Moved Permanently` | Permanent redirect |
| `302 Found` | Temporary redirect |
| `400 Bad Request` | Client sent bad data |
| `401 Unauthorized` | Not authenticated |
| `403 Forbidden` | Authenticated but not authorized |
| `404 Not Found` | Resource doesn't exist |
| `419 Page Expired` | CSRF token mismatch (Laravel-specific) |
| `422 Unprocessable Entity` | Validation failed |
| `500 Internal Server Error` | Server-side bug |

---

## Corrected Misconception

> ❌ "Response headers carry credentials and body carries data"

✅ **Correct model:**
- **Request headers** carry credentials (e.g., `Cookie: session_id=abc123`)
- **Response headers** tell browser what to do (`Set-Cookie`, `Content-Type`, `Location`)
- **Response body** carries the main content (HTML, JSON)
- **Request body** carries data you send (form submissions, file uploads)

**Headers = metadata. Body = payload.**

---

## Inspecting Real HTTP Traffic

```bash
# View full request/response with curl
curl -v http://127.0.0.1:8000/hello

# The browser does the exact same thing
# DevTools → Network tab → click any request
```

---
> 📍 **You are here:** Phase 1 — Step 1 of 3 | [[Learning Path|← Back to Learning Path]]
> **Next file:** [[02 - Statelessness Problem]]
## See Also

- [[Cookies and Sessions]] — how state is maintained across stateless requests
- [[03 - Security/HTTPS and TLS]] — deeper dive on encryption
- [[10 - References & Cheatsheets/HTTP Status Codes]]
