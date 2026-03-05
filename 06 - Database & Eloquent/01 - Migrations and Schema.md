# 🏗️ Migrations and Schema

#laravel #database #migrations #schema

> 📍 **You are here:** Phase 6 — Step 1 of 3 | [[Learning Path|← Back to Learning Path]]
> **Previous:** [[05 - Authorization/02 - Policies and Gates]] | **Next:** [[02 - Eloquent ORM]]

**Related:** [[02 - Eloquent ORM]] | [[03 - Relationships]]

---

## What Are Migrations?

Migrations are version control for your database. Instead of manually editing tables in phpMyAdmin, you write PHP code that describes the schema change — and can be rolled back.

```bash
php artisan make:migration create_notes_table
php artisan make:migration add_user_id_to_notes_table
```

---

## Creating a Table

```php
<?php

use Illuminate\Database\Migrations\Migration;
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\Schema;

return new class extends Migration
{
    public function up(): void
    {
        Schema::create('notes', function (Blueprint $table) {
            $table->id();                         // BIGINT UNSIGNED AUTO_INCREMENT PK
            $table->foreignId('user_id')          // BIGINT UNSIGNED
                  ->constrained()                 // FK → users.id
                  ->cascadeOnDelete();            // delete notes when user deleted
            $table->string('title');              // VARCHAR(255)
            $table->text('content');              // TEXT
            $table->timestamps();                 // created_at, updated_at
        });
    }

    public function down(): void
    {
        Schema::dropIfExists('notes');
    }
};
```

---

## Column Types Reference

```php
// Integers
$table->id();                    // alias for bigIncrements
$table->integer('count');        // INT
$table->bigInteger('views');     // BIGINT
$table->unsignedBigInteger('user_id');  // BIGINT UNSIGNED

// Strings
$table->string('name');          // VARCHAR(255)
$table->string('code', 10);      // VARCHAR(10)
$table->text('content');         // TEXT
$table->longText('body');        // LONGTEXT

// Booleans
$table->boolean('is_active');    // TINYINT(1)

// Dates/Times
$table->timestamp('verified_at')->nullable();  // TIMESTAMP NULL
$table->timestamps();            // created_at + updated_at
$table->softDeletes();           // deleted_at for soft delete

// Enums
$table->enum('status', ['draft', 'published', 'archived']);

// JSON
$table->json('metadata');

// Relationships
$table->foreignId('user_id')->constrained();
$table->foreignId('user_id')->constrained('users', 'id');  // explicit
```

---

## Column Modifiers

```php
$table->string('bio')->nullable();     // allow NULL
$table->integer('count')->default(0);  // default value
$table->string('email')->unique();     // unique index
$table->integer('age')->unsigned();    // no negative values
```

---

## Running Migrations

```bash
# Run all pending migrations
php artisan migrate

# Rollback last batch
php artisan migrate:rollback

# Rollback N batches
php artisan migrate:rollback --step=3

# Rollback everything and re-run
php artisan migrate:fresh

# With seed data
php artisan migrate:fresh --seed

# Show migration status
php artisan migrate:status
```

---

## The Users Table (Default Laravel)

Understanding what comes built-in:

```php
Schema::create('users', function (Blueprint $table) {
    $table->id();
    $table->string('name');
    $table->string('email')->unique();
    $table->timestamp('email_verified_at')->nullable(); // null = not verified
    $table->string('password');                          // bcrypt hash, not plaintext
    $table->rememberToken();                             // for "remember me" feature
    $table->timestamps();
});
```

---

## Indexes

```php
// In migration
$table->index('user_id');                    // single column index
$table->index(['user_id', 'created_at']);    // composite index
$table->unique(['note_id', 'user_id']);      // unique composite

// Why indexes matter:
// Without index on user_id: full table scan for every query
// With index: direct lookup — milliseconds vs seconds on large tables
```

---

## Modifying Existing Tables

```bash
php artisan make:migration add_permission_to_note_user_table
```

```php
public function up(): void
{
    Schema::table('note_user', function (Blueprint $table) {
        $table->enum('permission', ['read', 'write'])
              ->default('read')
              ->after('user_id');  // column position
    });
}

public function down(): void
{
    Schema::table('note_user', function (Blueprint $table) {
        $table->dropColumn('permission');
    });
}
```

---

## Database Design Principles Learned

From the Instagram-style database design exercise:

```
✅ Entity relationships — Users, posts, follows, likes, comments
✅ Foreign keys — connect related data
✅ Cascade deletes — cleanup when parent deleted
✅ Unique constraints — prevent duplicate follows/likes
✅ Enums — restrict to specific values (visibility)
✅ Indexes — speed up common queries
```

---
> 📍 **You are here:** Phase 6 — Step 1 of 3 | [[Learning Path|← Back to Learning Path]]
> **Previous:** [[05 - Authorization/02 - Policies and Gates]] | **Next:** [[02 - Eloquent ORM]]
## See Also

- [[Eloquent ORM]] — working with the data after tables exist
- [[Relationships]] — foreign keys in practice
