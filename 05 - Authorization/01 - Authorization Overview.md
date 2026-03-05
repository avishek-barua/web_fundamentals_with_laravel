# 🛡️ Authorization Overview

#authorization #policies #gates

> 📍 **You are here:** Phase 5 — Step 1 of 2 | [[Learning Path|← Back to Learning Path]]
> **Previous:** [[04 - Authentication/01 - Authentication Overview]] | **Next:** [[02 - Policies and Gates]]

**Related:** [[02 - Policies and Gates]] | [[04 - Authentication/01 - Authentication Overview]] | [[06 - Database & Eloquent/03 - Relationships]]

---

## Authentication vs Authorization

```
Authentication: "Who are you?"     → verified by login session
Authorization:  "What can you do?" → enforced by policies/gates
```

You can be authenticated but unauthorized:
- Logged in ✅ but trying to edit someone else's note ❌

---

## Two Tools in Laravel

| Tool | When To Use |
|------|------------|
| **Gates** | Simple, ad-hoc checks not tied to a model |
| **Policies** | Complex rules tied to a specific model class |

For most apps, **Policies** are the right choice.

---

## Policies

A Policy is a PHP class that groups authorization logic for a model.

```bash
php artisan make:policy NotePolicy --model=Note
```

```php
// app/Policies/NotePolicy.php
class NotePolicy
{
    // Can this user view this note?
    public function view(User $user, Note $note): bool
    {
        return $note->user_id === $user->id;
    }

    // Can this user update this note?
    public function update(User $user, Note $note): bool
    {
        return $note->user_id === $user->id;
    }

    // Can this user delete this note?
    public function delete(User $user, Note $note): bool
    {
        return $note->user_id === $user->id;
    }

    // Can any authenticated user create a note?
    public function create(User $user): bool
    {
        return true;  // any logged-in user can create
    }
}
```

---

## Registering Policies

Laravel 11 auto-discovers policies that follow naming conventions:
- Model: `Note` → Policy: `NotePolicy` ✅ auto-discovered

Manual registration (if needed) in `AppServiceProvider`:
```php
Gate::policy(Note::class, NotePolicy::class);
```

---

## Using Policies in Controllers

```php
// Option 1: $this->authorize() — throws 403 if denied
public function edit(Note $note)
{
    $this->authorize('update', $note);
    return view('notes.edit', compact('note'));
}

// Option 2: Gate::allows() / Gate::denies()
if (Gate::allows('update', $note)) {
    // allowed
}

// Option 3: $user->can() / $user->cannot()
if (auth()->user()->can('delete', $note)) {
    $note->delete();
}
```

---

## Using Policies in Blade Views

```blade
{{-- Show edit button only if user can edit --}}
@can('update', $note)
    <a href="{{ route('notes.edit', $note) }}">Edit</a>
@endcan

@cannot('delete', $note)
    <p>You cannot delete this note.</p>
@endcannot
```

---

## Resource Controller + Policy Mapping

| Controller Method | Policy Method |
|------------------|---------------|
| `index()` | `viewAny()` |
| `show()` | `view()` |
| `create()` | `create()` |
| `store()` | `create()` |
| `edit()` | `update()` |
| `update()` | `update()` |
| `destroy()` | `delete()` |

---

## Authorization with Shared Notes

More complex: a note can be owned by one user and shared with others at different permission levels.

```php
public function view(User $user, Note $note): bool
{
    // Owner can always view
    if ($note->user_id === $user->id) {
        return true;
    }

    // Check if shared with this user
    return $note->sharedWith()
        ->where('user_id', $user->id)
        ->exists();
}

public function update(User $user, Note $note): bool
{
    // Owner can always edit
    if ($note->user_id === $user->id) {
        return true;
    }

    // Shared user needs 'write' permission
    return $note->sharedWith()
        ->where('user_id', $user->id)
        ->where('permission', 'write')
        ->exists();
}
```

---

## The 403 vs 404 Dilemma

When a user tries to access a resource they're not authorized for, should you return:
- `403 Forbidden` — you're authenticated but not allowed
- `404 Not Found` — pretend the resource doesn't exist

**Security consideration:** Returning 403 reveals the resource exists. For sensitive resources, returning 404 leaks less information. For UX, 403 is more helpful (user knows to request access).

```php
// Abort with 403
$this->authorize('view', $note);

// Abort with 404 (information hiding)
abort_if(!$note->isVisibleTo($user), 404);
```

---
> 📍 **You are here:** Phase 5 — Step 1 of 2 | [[Learning Path|← Back to Learning Path]]
> **Previous:** [[04 - Authentication/01 - Authentication Overview]] | **Next:** [[02 - Policies and Gates]]
## See Also

- [[Policies and Gates]] — more detailed policy examples
- [[04 - Authentication/Authentication Overview]] — must authenticate before authorizing
- [[07 - Building SecureNotes/Note Sharing System]] — real authorization example
