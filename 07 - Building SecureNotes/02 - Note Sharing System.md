# 🔗 Note Sharing System

#project #authorization #many-to-many #securenotes

> 📍 **You are here:** Phase 7 — Step 2 of 2 | [[Learning Path|← Back to Learning Path]]
> **Previous:** [[01 - Project Overview]] | **Next:** Build a second project, then → [[08 - Advanced Concepts/00 - Advanced Overview]]

**Related:** [[01 - Project Overview]] | [[06 - Database & Eloquent/03 - Relationships]] | [[05 - Authorization/02 - Policies and Gates]]

---

## Design Decision

Two permission levels: `read` (view only) and `write` (can edit).
Owner always has full access.

---

## The Pivot Table

```php
// Migration: create_note_user_table
Schema::create('note_user', function (Blueprint $table) {
    $table->id();
    $table->foreignId('note_id')->constrained()->cascadeOnDelete();
    $table->foreignId('user_id')->constrained()->cascadeOnDelete();
    $table->enum('permission', ['read', 'write'])->default('read');
    $table->timestamps();

    $table->unique(['note_id', 'user_id']);  // one share per note-user pair
});
```

---

## Model Relationships

```php
// Note.php
public function user(): BelongsTo
{
    return $this->belongsTo(User::class);
}

public function sharedWith(): BelongsToMany
{
    return $this->belongsToMany(User::class, 'note_user')
                ->withPivot('permission')
                ->withTimestamps();
}

// User.php
public function notes(): HasMany
{
    return $this->hasMany(Note::class);
}

public function sharedNotes(): BelongsToMany
{
    return $this->belongsToMany(Note::class, 'note_user')
                ->withPivot('permission')
                ->withTimestamps();
}
```

---

## NoteController: Sharing Actions

```php
// Show share page
public function share(Note $note)
{
    $this->authorize('share', $note);

    $sharedUsers = $note->sharedWith;
    $availableUsers = User::where('id', '!=', auth()->id())
        ->whereNotIn('id', $sharedUsers->pluck('id'))
        ->get();

    return view('notes.share', compact('note', 'sharedUsers', 'availableUsers'));
}

// Grant access
public function grantAccess(Request $request, Note $note)
{
    $this->authorize('share', $note);

    $validated = $request->validate([
        'user_id'    => 'required|exists:users,id',
        'permission' => 'required|in:read,write',
    ]);

    // Can't share with yourself
    if ($validated['user_id'] == auth()->id()) {
        return back()->withErrors(['user_id' => 'Cannot share with yourself.']);
    }

    $note->sharedWith()->syncWithoutDetaching([
        $validated['user_id'] => ['permission' => $validated['permission']]
    ]);

    return back()->with('success', 'Access granted!');
}

// Revoke access
public function revokeAccess(Request $request, Note $note)
{
    $this->authorize('share', $note);

    $note->sharedWith()->detach($request->user_id);

    return back()->with('success', 'Access revoked!');
}
```

---

## Authorization Logic

```php
// NotePolicy.php
public function view(User $user, Note $note): bool
{
    if ($note->user_id === $user->id) return true;
    return $note->sharedWith()->where('user_id', $user->id)->exists();
}

public function update(User $user, Note $note): bool
{
    if ($note->user_id === $user->id) return true;
    return $note->sharedWith()
        ->where('user_id', $user->id)
        ->where('permission', 'write')
        ->exists();
}

public function delete(User $user, Note $note): bool
{
    return $note->user_id === $user->id;  // owner only
}

public function share(User $user, Note $note): bool
{
    return $note->user_id === $user->id;  // owner only
}
```

---

## Dashboard: Showing Both Owned and Shared Notes

```php
// DashboardController.php or route closure
public function index()
{
    $ownedNotes  = auth()->user()->notes()->latest()->get();
    $sharedNotes = auth()->user()->sharedNotes()->latest()->get();

    return view('dashboard', compact('ownedNotes', 'sharedNotes'));
}
```

```blade
{{-- Show permission badge on shared notes --}}
@foreach($sharedNotes as $note)
    <span class="badge-{{ $note->pivot->permission }}">
        {{ ucfirst($note->pivot->permission) }}
    </span>
@endforeach
```

---
> 📍 **You are here:** Phase 7 — Step 2 of 2 | [[Learning Path|← Back to Learning Path]]
> **Previous:** [[01 - Project Overview]] | **Next:** Build a second project, then → [[08 - Advanced Concepts/00 - Advanced Overview]]
## See Also

- [[Project Overview]] — full application context
- [[06 - Database & Eloquent/Relationships]] — pivot table patterns
- [[05 - Authorization/Policies and Gates]] — full NotePolicy
