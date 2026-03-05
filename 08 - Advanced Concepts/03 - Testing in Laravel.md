# 🧪 Testing in Laravel

#advanced #testing #phpunit #tdd

**Related:** [[REST API Design]] | [[04 - Authentication/Authentication Overview]]

---

## Why Test?

```
Without tests:
  "It works on my machine" → deploy → breaks in production
  Changing one thing breaks something else silently

With tests:
  Change anything → run tests → instantly know if you broke something
  Ship with confidence
```

---

## Two Types of Tests

| Type | Tests | Speed | Example |
|------|-------|-------|---------|
| **Unit** | Single class/method in isolation | Fast | "Does Hash::make() return a hash?" |
| **Feature** | Full HTTP request through the app | Slower | "Does POST /login create a session?" |

Feature tests are more valuable for most Laravel apps.

---

## Feature Test: Registration

```php
// tests/Feature/Auth/RegistrationTest.php

<?php

namespace Tests\Feature\Auth;

use Tests\TestCase;
use Illuminate\Foundation\Testing\RefreshDatabase;

class RegistrationTest extends TestCase
{
    use RefreshDatabase;  // Reset database between tests

    public function test_registration_creates_user(): void
    {
        $response = $this->post('/register', [
            'name'                  => 'Alice',
            'email'                 => 'alice@test.com',
            'password'              => 'password123',
            'password_confirmation' => 'password123',
        ]);

        $response->assertRedirect('/dashboard');
        $this->assertDatabaseHas('users', ['email' => 'alice@test.com']);
    }

    public function test_duplicate_email_is_rejected(): void
    {
        \App\Models\User::factory()->create(['email' => 'alice@test.com']);

        $response = $this->post('/register', [
            'name'                  => 'Alice 2',
            'email'                 => 'alice@test.com',
            'password'              => 'password123',
            'password_confirmation' => 'password123',
        ]);

        $response->assertSessionHasErrors('email');
    }
}
```

---

## Feature Test: Authentication

```php
class AuthenticationTest extends TestCase
{
    use RefreshDatabase;

    public function test_user_can_login_with_correct_credentials(): void
    {
        $user = User::factory()->create([
            'password' => Hash::make('password123'),
        ]);

        $response = $this->post('/login', [
            'email'    => $user->email,
            'password' => 'password123',
        ]);

        $response->assertRedirect('/dashboard');
        $this->assertAuthenticatedAs($user);
    }

    public function test_wrong_password_is_rejected(): void
    {
        $user = User::factory()->create();

        $response = $this->post('/login', [
            'email'    => $user->email,
            'password' => 'wrongpassword',
        ]);

        $this->assertGuest();
        $response->assertSessionHasErrors('email');
    }
}
```

---

## Feature Test: Authorization

```php
class NoteAuthorizationTest extends TestCase
{
    use RefreshDatabase;

    public function test_user_cannot_edit_others_note(): void
    {
        $alice = User::factory()->create();
        $bob   = User::factory()->create();
        $note  = Note::factory()->create(['user_id' => $alice->id]);

        // Bob tries to edit Alice's note
        $response = $this->actingAs($bob)->put("/notes/{$note->id}", [
            'title'   => 'Hacked!',
            'content' => 'Bob was here',
        ]);

        $response->assertStatus(403);
        $this->assertDatabaseHas('notes', ['title' => $note->title]); // unchanged
    }

    public function test_owner_can_edit_their_note(): void
    {
        $alice = User::factory()->create();
        $note  = Note::factory()->create(['user_id' => $alice->id]);

        $response = $this->actingAs($alice)->put("/notes/{$note->id}", [
            'title'   => 'Updated Title',
            'content' => 'Updated content',
        ]);

        $response->assertRedirect();
        $this->assertDatabaseHas('notes', ['title' => 'Updated Title']);
    }
}
```

---

## Factories

Factories generate test data quickly:

```php
// database/factories/NoteFactory.php
class NoteFactory extends Factory
{
    public function definition(): array
    {
        return [
            'user_id' => User::factory(),  // creates a user automatically
            'title'   => $this->faker->sentence(),
            'content' => $this->faker->paragraphs(3, true),
        ];
    }
}

// Usage in tests
$note  = Note::factory()->create();               // one note, auto-user
$notes = Note::factory()->count(5)->create();     // five notes
$note  = Note::factory()->for($user)->create();   // note for specific user
```

---

## Running Tests

```bash
php artisan test                    # run all tests
php artisan test --filter LoginTest # run specific test class
php artisan test --filter test_user_can_login  # run specific test method
php artisan test --coverage         # show code coverage
```

---

## Common Assertions

```php
// HTTP responses
$response->assertStatus(200);
$response->assertStatus(403);
$response->assertRedirect('/login');
$response->assertSessionHasErrors('email');
$response->assertSessionHas('success');
$response->assertJson(['id' => 1]);

// Database
$this->assertDatabaseHas('users', ['email' => 'test@test.com']);
$this->assertDatabaseMissing('users', ['email' => 'test@test.com']);
$this->assertDatabaseCount('notes', 5);

// Auth
$this->assertAuthenticated();
$this->assertGuest();
$this->assertAuthenticatedAs($user);
```

---

## See Also

- [[REST API Design]] — testing APIs
- [[Advanced Overview]] — where testing fits in your growth
