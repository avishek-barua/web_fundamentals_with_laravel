# 🔗 Eloquent Relationships

#laravel #eloquent #database #relationships

> 📍 **You are here:** Phase 6 — Step 3 of 3 | [[Learning Path|← Back to Learning Path]]
> **Previous:** [[02 - Eloquent ORM]] | **Next:** [[07 - Building SecureNotes/01 - Project Overview]]

**Related:** [[02 - Eloquent ORM]] | [[01 - Migrations and Schema]]

---

## Types of Relationships

| Relationship | Example | FK Location |
|-------------|---------|-------------|
| `belongsTo` | Note belongs to User | `notes.user_id` |
| `hasMany` | User has many Notes | `notes.user_id` |
| `hasOne` | User has one Profile | `profiles.user_id` |
| `belongsToMany` | Note shared with many Users | Pivot table |
| `hasManyThrough` | Country has many Posts through Users | — |

---

## belongsTo / hasMany

```php
// Note belongs to a User
// app/Models/Note.php
class Note extends Model
{
    public function user(): BelongsTo
    {
        return $this->belongsTo(User::class);
        // Convention: looks for user_id column in notes table
    }
}

// User has many Notes
// app/Models/User.php
class User extends Model
{
    public function notes(): HasMany
    {
        return $this->hasMany(Note::class);
        // Convention: looks for user_id column in notes table
    }
}
```

**Usage:**
```php
$note = Note::find(1);
$owner = $note->user;             // User object
echo $owner->name;

$user = User::find(1);
$notes = $user->notes;            // Collection of Note objects
$notes = $user->notes()->latest()->get();  // with query constraints
```

---

## Many-to-Many (belongsToMany)

Used for the SecureNotes sharing system: a note can be shared with many users, and a user can have many notes shared with them.

**Pivot table migration:**
```php
Schema::create('note_user', function (Blueprint $table) {
    $table->id();
    $table->foreignId('note_id')->constrained()->cascadeOnDelete();
    $table->foreignId('user_id')->constrained()->cascadeOnDelete();
    $table->enum('permission', ['read', 'write'])->default('read');
    $table->timestamps();

    $table->unique(['note_id', 'user_id']); // no duplicate shares
});
```

**Models:**
```php
// Note.php
public function sharedWith(): BelongsToMany
{
    return $this->belongsToMany(User::class, 'note_user')
                ->withPivot('permission')    // include pivot column
                ->withTimestamps();
}

// User.php
public function sharedNotes(): BelongsToMany
{
    return $this->belongsToMany(Note::class, 'note_user')
                ->withPivot('permission')
                ->withTimestamps();
}
```

**Usage:**
```php
// Attach (share)
$note->sharedWith()->attach($userId, ['permission' => 'read']);

// Update permission
$note->sharedWith()->updateExistingPivot($userId, ['permission' => 'write']);

// Detach (unshare)
$note->sharedWith()->detach($userId);

// Sync (set exact list)
$note->sharedWith()->sync([$userId1 => ['permission' => 'read']]);

// Access pivot data
foreach ($note->sharedWith as $user) {
    echo $user->pivot->permission;  // 'read' or 'write'
}

// Check if shared
$note->sharedWith()->where('user_id', $userId)->exists();
```

---

## Eager Loading (N+1 Problem)

**The N+1 Problem:**
```php
// SLOW — 1 query to get notes + N queries for each note's user
$notes = Note::all();
foreach ($notes as $note) {
    echo $note->user->name;  // Query per note!
}

// FAST — 2 queries total (eager loading)
$notes = Note::with('user')->get();
foreach ($notes as $note) {
    echo $note->user->name;  // No extra queries
}
```

**Nested eager loading:**
```php
Note::with(['user', 'sharedWith'])->get();
Note::with('user.profile')->get();
```

---

## Foreign Key Conventions

Laravel assumes:
- `user_id` → references `users.id`
- `note_id` → references `notes.id`
- `[model_name]_id` → references `[model_name]s.id`

Override if needed:
```php
$this->belongsTo(User::class, 'author_id', 'id');
//                model        FK column    local key
```

---

## Cascade Deletes

When a note is deleted, automatically delete related records:

```php
// Migration
$table->foreignId('user_id')
      ->constrained()
      ->cascadeOnDelete();  // DELETE shares when note deleted
```

---
> 📍 **You are here:** Phase 6 — Step 3 of 3 | [[Learning Path|← Back to Learning Path]]
> **Previous:** [[02 - Eloquent ORM]] | **Next:** [[07 - Building SecureNotes/01 - Project Overview]]
## See Also

- [[Eloquent ORM]] — querying and CRUD
- [[Migrations and Schema]] — creating tables with FKs
- [[07 - Building SecureNotes/Note Sharing System]] — many-to-many in action
