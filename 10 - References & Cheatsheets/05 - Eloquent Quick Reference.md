# 🗃️ Eloquent Quick Reference

#reference #eloquent #database #cheatsheet

**Related:** [[06 - Database & Eloquent/Eloquent ORM]] | [[06 - Database & Eloquent/Relationships]]

---

## CRUD

```php
// CREATE
$note = Note::create(['title' => 'Test', 'content' => 'Hello']);
$note = new Note(['title' => 'Test']);
$note->user_id = 1;
$note->save();

// READ
Note::find(1);               // null if not found
Note::findOrFail(1);         // 404 if not found
Note::all();                 // all records
Note::first();               // first record
Note::firstOrFail();         // first or 404
Note::firstOrCreate(['email' => 'test@test.com'], ['name' => 'Test']);

// UPDATE
$note->update(['title' => 'New Title']);
$note->title = 'New Title';
$note->save();

// DELETE
$note->delete();
Note::destroy(1);
Note::destroy([1, 2, 3]);
Note::where('user_id', 99)->delete();  // bulk delete
```

---

## Querying

```php
// WHERE
Note::where('user_id', 1)->get();
Note::where('user_id', '!=', 1)->get();
Note::where('user_id', 1)->where('title', 'like', '%hello%')->get();
Note::whereIn('user_id', [1, 2, 3])->get();
Note::whereNull('deleted_at')->get();
Note::whereNotNull('email_verified_at')->get();

// ORDER
Note::orderBy('created_at', 'desc')->get();
Note::latest()->get();        // created_at desc
Note::oldest()->get();        // created_at asc

// LIMIT
Note::limit(10)->get();
Note::take(5)->skip(10)->get();  // pagination manually

// AGGREGATE
Note::count();
Note::where('user_id', 1)->count();
Note::max('views');
Note::min('created_at');
Note::avg('rating');
Note::sum('total');

// PAGINATE
Note::paginate(15);           // returns paginator with links
Note::simplePaginate(15);     // prev/next only (no page numbers)
Note::cursorPaginate(15);     // cursor-based (best for infinite scroll)
```

---

## Relationships Usage

```php
// Access relationship (lazy load)
$note->user;                  // User object
$note->sharedWith;            // Collection of Users

// With constraints
$user->notes()->latest()->limit(5)->get();

// Eager load (prevents N+1)
Note::with('user')->get();
Note::with(['user', 'sharedWith'])->get();
Note::with('user:id,name')->get();  // only load specific columns

// Create via relationship
$user->notes()->create(['title' => 'Test', 'content' => 'Hello']);

// Count without loading
$user->notes()->count();
Note::withCount('sharedWith')->get();  // adds sharedWith_count column
```

---

## Many-to-Many Pivot

```php
// Attach (add to pivot)
$note->sharedWith()->attach($userId, ['permission' => 'read']);
$note->sharedWith()->attach([$userId1, $userId2]);

// Detach (remove from pivot)
$note->sharedWith()->detach($userId);
$note->sharedWith()->detach();  // remove all

// Sync (set exact list, removes others)
$note->sharedWith()->sync([$userId1 => ['permission' => 'read']]);

// Sync without removing existing
$note->sharedWith()->syncWithoutDetaching([$userId => ['permission' => 'write']]);

// Update existing pivot
$note->sharedWith()->updateExistingPivot($userId, ['permission' => 'write']);

// Check pivot data
foreach ($user->sharedNotes as $note) {
    echo $note->pivot->permission;
}
```

---

## Model Scopes

```php
// Define scope in model
public function scopePublished(Builder $query): void
{
    $query->whereNotNull('published_at');
}

public function scopeByUser(Builder $query, int $userId): void
{
    $query->where('user_id', $userId);
}

// Use scope
Note::published()->get();
Note::byUser(1)->latest()->get();
```

---

## Mutators and Accessors (Casts)

```php
// In model
protected $casts = [
    'is_active'    => 'boolean',
    'metadata'     => 'array',     // JSON column auto-decoded
    'published_at' => 'datetime',
    'price'        => 'decimal:2',
];

// Custom accessor (Laravel 9+)
use Illuminate\Database\Eloquent\Casts\Attribute;

protected function title(): Attribute
{
    return Attribute::make(
        get: fn($value) => strtoupper($value),
        set: fn($value) => strtolower($value),
    );
}
```
