# 🚦 Policies and Gates

#authorization #policies #gates #laravel

> 📍 **You are here:** Phase 5 — Step 2 of 2 | [[Learning Path|← Back to Learning Path]]
> **Previous:** [[01 - Authorization Overview]] | **Next:** [[06 - Database & Eloquent/01 - Migrations and Schema]]

**Related:** [[01 - Authorization Overview]] | [[06 - Database & Eloquent/02 - Eloquent ORM]]

---

## Gates (Simple Checks)

Gates are closures that define authorization logic without a model.

```php
// app/Providers/AppServiceProvider.php
use Illuminate\Support\Facades\Gate;

public function boot(): void
{
    Gate::define('admin-only', function (User $user) {
        return $user->is_admin === true;
    });

    Gate::define('view-analytics', function (User $user) {
        return $user->role === 'manager' || $user->is_admin;
    });
}
```

```php
// Using gates
if (Gate::allows('admin-only')) {
    // show admin panel
}

Gate::authorize('admin-only');  // throws 403 if denied
```

---

## Full Policy Example: SecureNotes NotePolicy

```php
<?php

namespace App\Policies;

use App\Models\Note;
use App\Models\User;

class NotePolicy
{
    /**
     * Can user list notes? (Any authenticated user can list their own)
     */
    public function viewAny(User $user): bool
    {
        return true;
    }

    /**
     * Can user view this specific note?
     */
    public function view(User $user, Note $note): bool
    {
        // Owner can view
        if ($note->user_id === $user->id) {
            return true;
        }

        // Shared users can view
        return $note->sharedWith()->where('user_id', $user->id)->exists();
    }

    /**
     * Can user create notes? (Any authenticated user)
     */
    public function create(User $user): bool
    {
        return true;
    }

    /**
     * Can user update this note?
     */
    public function update(User $user, Note $note): bool
    {
        // Owner can always update
        if ($note->user_id === $user->id) {
            return true;
        }

        // Shared users need 'write' permission
        return $note->sharedWith()
            ->where('user_id', $user->id)
            ->where('permission', 'write')
            ->exists();
    }

    /**
     * Can user delete this note? (Owner only)
     */
    public function delete(User $user, Note $note): bool
    {
        return $note->user_id === $user->id;
    }

    /**
     * Can user share this note? (Owner only)
     */
    public function share(User $user, Note $note): bool
    {
        return $note->user_id === $user->id;
    }
}
```

---

## Policy Methods Reference

```php
// In controllers
$this->authorize('view', $note);           // throws 403 if denied
$this->authorize('create', Note::class);   // no model instance needed

// Check without throwing
$allowed = $request->user()->can('update', $note);
$denied  = $request->user()->cannot('delete', $note);

// Gate facade
Gate::allows('view', $note);
Gate::denies('update', $note);
Gate::authorize('delete', $note);

// Multiple policies at once
Gate::any(['update', 'delete'], $note);    // allowed if ANY passes
Gate::check(['update', 'delete'], $note);  // true if ALL pass
```

---

## Policy Before Hook

```php
class NotePolicy
{
    /**
     * Runs before all other policy methods.
     * If it returns non-null, that value is used.
     */
    public function before(User $user, string $ability): bool|null
    {
        if ($user->is_admin) {
            return true;  // admins can do anything
        }

        return null;  // defer to normal policy methods
    }
}
```

---

## Instagram-Style Authorization Matrix

From the course project — demonstrates complex real-world authorization:

```
VIEW POST:
  Public post        → Anyone can view ✓
  Followers-only     → Only followers + owner ✓
  Private post       → Only owner ✓

LIKE POST:
  Can view post      → Can like ✓
  Cannot view post   → Cannot like ✗

EDIT POST:
  Owner only         → Can edit ✓
  Anyone else        → Cannot edit ✗

DELETE COMMENT:
  Comment author     → Can delete ✓
  Post owner         → Can delete any comment on own post ✓
  Anyone else        → Cannot delete ✗

FOLLOW USER:
  Any user           → Can follow ✓
  Yourself           → Cannot follow ✗
```

---
> 📍 **You are here:** Phase 5 — Step 2 of 2 | [[Learning Path|← Back to Learning Path]]
> **Previous:** [[01 - Authorization Overview]] | **Next:** [[06 - Database & Eloquent/01 - Migrations and Schema]]
## See Also

- [[Authorization Overview]] — concepts and simpler examples
- [[07 - Building SecureNotes/Note Sharing System]] — policies in action
