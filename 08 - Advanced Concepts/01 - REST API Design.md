# 🌐 REST API Design

#advanced #api #rest #json

**Related:** [[JWT Tokens]] | [[02 - Laravel Core/Request Lifecycle]] | [[06 - Database & Eloquent/Eloquent ORM]]

---

## REST Principles

**REST** (Representational State Transfer) is an architectural style for APIs:

1. **Stateless** — each request contains all needed info (no session)
2. **Resource-based URLs** — nouns, not verbs
3. **HTTP methods** — use GET/POST/PUT/PATCH/DELETE meaningfully
4. **Uniform interface** — consistent structure

---

## URL Design

```
✅ GOOD — Resource-based
GET    /api/notes           → list all notes
POST   /api/notes           → create a note
GET    /api/notes/5         → get note #5
PUT    /api/notes/5         → replace note #5
PATCH  /api/notes/5         → partial update note #5
DELETE /api/notes/5         → delete note #5

GET    /api/notes/5/shares  → list shares for note #5
POST   /api/notes/5/shares  → share note #5

❌ BAD — Action-based
GET  /api/getNotes
POST /api/createNote
GET  /api/deleteNote?id=5
```

---

## API Routes in Laravel

```php
// routes/api.php — stateless, no session, no CSRF
Route::middleware('auth:sanctum')->group(function () {
    Route::apiResource('notes', NoteController::class);
    // Creates:
    // GET    /api/notes
    // POST   /api/notes
    // GET    /api/notes/{note}
    // PUT    /api/notes/{note}
    // DELETE /api/notes/{note}
});
```

---

## API Controllers

```php
<?php

namespace App\Http\Controllers\Api;

use App\Http\Controllers\Controller;
use App\Http\Resources\NoteResource;
use App\Models\Note;
use Illuminate\Http\Request;

class NoteController extends Controller
{
    public function index()
    {
        $notes = auth()->user()->notes()->latest()->get();
        return NoteResource::collection($notes);
    }

    public function store(Request $request)
    {
        $validated = $request->validate([
            'title'   => 'required|string|max:255',
            'content' => 'required|string',
        ]);

        $note = auth()->user()->notes()->create($validated);

        return new NoteResource($note);
    }

    public function show(Note $note)
    {
        $this->authorize('view', $note);
        return new NoteResource($note);
    }

    public function update(Request $request, Note $note)
    {
        $this->authorize('update', $note);

        $validated = $request->validate([
            'title'   => 'sometimes|string|max:255',
            'content' => 'sometimes|string',
        ]);

        $note->update($validated);
        return new NoteResource($note);
    }

    public function destroy(Note $note)
    {
        $this->authorize('delete', $note);
        $note->delete();
        return response()->noContent();  // 204 No Content
    }
}
```

---

## API Resources (JSON Formatting)

Control exactly what JSON is returned — never expose unintended fields:

```php
// app/Http/Resources/NoteResource.php
class NoteResource extends JsonResource
{
    public function toArray(Request $request): array
    {
        return [
            'id'         => $this->id,
            'title'      => $this->title,
            'content'    => $this->content,
            'created_at' => $this->created_at->toISOString(),
            'updated_at' => $this->updated_at->toISOString(),
            'owner'      => [
                'id'   => $this->user->id,
                'name' => $this->user->name,
            ],
        ];
        // Note: password, remember_token, etc. are NOT included
    }
}
```

---

## Standard Response Formats

```php
// Success — single resource
return new NoteResource($note);
// { "data": { "id": 1, "title": "..." } }

// Success — collection
return NoteResource::collection($notes);
// { "data": [...], "links": {...}, "meta": {...} }

// Created
return new NoteResource($note);
// Status: 201 Created (set automatically on POST if you return resource)

// No content (delete)
return response()->noContent();
// Status: 204, empty body

// Error
return response()->json(['message' => 'Unauthorized'], 401);
return response()->json(['message' => 'Not Found'], 404);
return response()->json([
    'message' => 'Validation failed',
    'errors'  => $validator->errors()
], 422);
```

---

## API Versioning

```php
// routes/api.php
Route::prefix('v1')->group(function () {
    Route::apiResource('notes', V1\NoteController::class);
});

Route::prefix('v2')->group(function () {
    Route::apiResource('notes', V2\NoteController::class);
});

// URLs: /api/v1/notes, /api/v2/notes
```

---

## Testing Your API

```bash
# With curl
curl -X GET http://localhost:8000/api/notes \
  -H "Authorization: Bearer YOUR_TOKEN" \
  -H "Accept: application/json"

# POST with JSON body
curl -X POST http://localhost:8000/api/notes \
  -H "Authorization: Bearer YOUR_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"title": "Test", "content": "Hello"}'
```

---

## See Also

- [[JWT Tokens]] — authentication for APIs
- [[Testing in Laravel]] — testing API endpoints
- [[02 - Laravel Core/Request Lifecycle]] — api.php vs web.php
