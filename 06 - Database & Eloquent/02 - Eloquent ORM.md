# 🗄️ Eloquent ORM

#laravel #eloquent #database #orm

> 📍 **You are here:** Phase 6 — Step 2 of 3 | [[Learning Path|← Back to Learning Path]]
> **Previous:** [[01 - Migrations and Schema]] | **Next:** [[03 - Relationships]]

**Related:** [[01 - Migrations and Schema]] | [[03 - Relationships]] | [[02 - Laravel Core/01 - Laravel Architecture]]

---

## What Is an ORM?

**Object-Relational Mapper** — translates between database tables (rows/columns) and PHP objects (classes/properties).

```
database table: users
  | id | name  | email           | password |
  |----|-------|-----------------|---------|
  | 1  | Alice | alice@test.com  | $2y$... |

PHP:  $user = User::find(1);
      $user->name   → "Alice"
      $user->email  → "alice@test.com"
```

---

## Model Basics

```php
// app/Models/Note.php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Model;

class Note extends Model
{
    // Which fields can be mass-assigned (via create() or fill())
    protected $fillable = ['title', 'content', 'user_id'];

    // Alternatively, blacklist approach (not recommended)
    // protected $guarded = [];  // allow everything (dangerous)

    // Cast types automatically
    protected $casts = [
        'created_at' => 'datetime',
        'is_published' => 'boolean',
    ];
}
```

**Convention:** Model `Note` → table `notes`. Model `UserProfile` → table `user_profiles`.

---

## CRUD Operations

```php
// CREATE
$note = Note::create([
    'title'   => 'My Note',
    'content' => 'Hello world',
    'user_id' => auth()->id(),
]);

// READ
$note  = Note::find(1);           // by primary key, null if missing
$note  = Note::findOrFail(1);     // 404 if missing
$notes = Note::all();             // all records (careful with large tables)
$notes = Note::where('user_id', 1)->get();  // filtered

// UPDATE — Option 1
$note->title = 'New Title';
$note->save();

// UPDATE — Option 2
$note->update(['title' => 'New Title']);

// DELETE
$note->delete();
Note::destroy(1);        // by ID
Note::destroy([1, 2, 3]); // multiple IDs
```

---

## Query Builder

```php
// WHERE conditions
Note::where('user_id', 1)->get();
Note::where('user_id', '!=', 1)->get();
Note::where('created_at', '>=', now()->subDays(7))->get();

// Multiple conditions
Note::where('user_id', 1)
    ->where('title', 'like', '%search%')
    ->get();

// OR conditions
Note::where('user_id', 1)
    ->orWhere('is_public', true)
    ->get();

// ORDER
Note::orderBy('created_at', 'desc')->get();
Note::latest()->get();    // shorthand for orderBy created_at desc
Note::oldest()->get();

// LIMIT / PAGINATION
Note::limit(10)->get();
Note::paginate(15);       // paginated results with links

// EXISTENCE
Note::where('user_id', 1)->exists();  // returns bool
Note::where('user_id', 1)->count();   // returns int

// FIRST
Note::where('user_id', 1)->first();        // first result or null
Note::where('user_id', 1)->firstOrFail();  // first or 404
```

---

## Mass Assignment Protection

```php
// $fillable = only these fields can be set via create()/fill()
protected $fillable = ['title', 'content'];

// THIS WORKS:
Note::create(['title' => 'Test', 'content' => 'Hello']);

// THIS IS BLOCKED (user_id not in fillable):
Note::create(['title' => 'Test', 'user_id' => 999]);

// To set non-fillable fields, set directly:
$note = new Note(['title' => 'Test']);
$note->user_id = auth()->id();
$note->save();
```

**Why this matters:** Without protection, a malicious POST request could set `is_admin = true` or `user_id = 1` (admin) on any model.

---

## Soft Deletes

```php
// Migration
$table->softDeletes();  // adds deleted_at column

// Model
use Illuminate\Database\Eloquent\SoftDeletes;

class Note extends Model
{
    use SoftDeletes;
}

// Usage
$note->delete();                  // sets deleted_at, NOT actually deleted
Note::all();                      // does NOT include deleted records
Note::withTrashed()->get();       // includes deleted records
Note::onlyTrashed()->get();       // only deleted records
$note->restore();                 // un-delete
$note->forceDelete();             // actually delete from DB
```

---
> 📍 **You are here:** Phase 6 — Step 2 of 3 | [[Learning Path|← Back to Learning Path]]
> **Previous:** [[01 - Migrations and Schema]] | **Next:** [[03 - Relationships]]
## See Also

- [[Migrations and Schema]] — creating and modifying tables
- [[Relationships]] — belongs to, has many, many-to-many
- [[10 - References & Cheatsheets/Eloquent Quick Reference]]
