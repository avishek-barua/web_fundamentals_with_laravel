# 🎨 Blade Syntax Reference

#reference #blade #views #cheatsheet

**Related:** [[02 - Laravel Core/Laravel Architecture]] | [[03 - Security/XSS Attacks]]

---

## Output

```blade
{{ $variable }}           {{-- Escaped (safe) — use for ALL user data --}}
{!! $variable !!}         {{-- Unescaped (dangerous) — only for pre-sanitized HTML --}}
{{ $variable ?? 'default' }}  {{-- With null coalescing default --}}
```

---

## Control Flow

```blade
@if($condition)
    ...
@elseif($other)
    ...
@else
    ...
@endif

@unless($condition)
    {{-- runs when condition is FALSE --}}
@endunless
```

---

## Loops

```blade
@foreach($items as $item)
    {{ $item->name }}
@endforeach

@foreach($items as $item)
    @if($loop->first) First item! @endif
    @if($loop->last) Last item! @endif
    {{ $loop->index }}      {{-- 0-based index --}}
    {{ $loop->iteration }}  {{-- 1-based iteration --}}
    {{ $loop->count }}      {{-- total items --}}
@endforeach

@forelse($items as $item)
    {{ $item->name }}
@empty
    <p>No items found.</p>
@endforelse

@for($i = 0; $i < 10; $i++)
    {{ $i }}
@endfor
```

---

## Forms

```blade
{{-- Always include in POST/PUT/DELETE forms --}}
<form method="POST" action="/notes">
    @csrf

    {{-- For PUT/DELETE (HTML forms only support GET/POST) --}}
    @method('PUT')
    @method('DELETE')
    
    <input type="text" name="title" value="{{ old('title') }}">
    
    @error('title')
        <div class="error">{{ $message }}</div>
    @enderror
</form>
```

---

## Session

```blade
@if(session('success'))
    <div class="alert">{{ session('success') }}</div>
@endif

@if($errors->any())
    @foreach($errors->all() as $error)
        <div class="error">{{ $error }}</div>
    @endforeach
@endif
```

---

## Authorization

```blade
@auth
    <p>You are logged in as {{ auth()->user()->name }}</p>
@endauth

@guest
    <a href="/login">Login</a>
@endguest

@can('update', $note)
    <a href="{{ route('notes.edit', $note) }}">Edit</a>
@endcan

@cannot('delete', $note)
    <p>You cannot delete this.</p>
@endcannot
```

---

## Components and Layouts

```blade
{{-- Layout file: resources/views/layouts/app.blade.php --}}
<html>
<body>
    <nav>...</nav>
    @yield('content')   {{-- Slot for child content --}}
</body>
</html>

{{-- Child view --}}
@extends('layouts.app')

@section('content')
    <h1>My Page</h1>
@endsection
```

---

## Includes and Components

```blade
{{-- Include a partial --}}
@include('partials.nav')
@include('partials.nav', ['user' => auth()->user()])

{{-- Include if exists --}}
@includeIf('partials.optional')

{{-- Blade Components (modern approach) --}}
<x-alert type="error" :message="$error" />
```

---

## Useful Helpers

```blade
{{ route('notes.show', $note) }}       {{-- Named route URL --}}
{{ url('/notes') }}                    {{-- Absolute URL --}}
{{ asset('css/app.css') }}             {{-- Asset URL from /public --}}

{{ Str::limit($text, 100) }}           {{-- Truncate text --}}
{{ $note->created_at->diffForHumans() }}  {{-- "2 hours ago" --}}
{{ $note->created_at->format('Y-m-d') }}  {{-- Formatted date --}}
```

---

## Comments

```blade
{{-- This is a Blade comment — NOT sent to browser --}}
<!-- This is HTML comment — visible in source -->
```
