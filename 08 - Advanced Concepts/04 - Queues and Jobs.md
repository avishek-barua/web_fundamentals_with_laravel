# ⚡ Queues and Background Jobs

#advanced #queues #async #jobs

**Related:** [[Advanced Overview]] | [[REST API Design]]

---

## Why Queues?

Some tasks are slow and shouldn't make the user wait:

```
Without queues:
  User registers → send welcome email (200ms) → redirect
  User waits 200ms+ for email to send

With queues:
  User registers → queue email job → redirect (instant)
  Email sends in background within seconds
```

Other use cases: image processing, PDF generation, API calls to slow services, bulk notifications.

---

## Core Concepts

| Concept | Meaning |
|---------|---------|
| **Job** | A PHP class representing one unit of work |
| **Queue** | A list of jobs waiting to be processed |
| **Worker** | A process that picks up and executes jobs |
| **Driver** | Where the queue is stored (Redis, database, SQS) |

---

## Creating a Job

```bash
php artisan make:job SendWelcomeEmail
```

```php
// app/Jobs/SendWelcomeEmail.php
<?php

namespace App\Jobs;

use App\Models\User;
use Illuminate\Bus\Queueable;
use Illuminate\Contracts\Queue\ShouldQueue;
use Illuminate\Foundation\Bus\Dispatchable;
use Illuminate\Queue\InteractsWithQueue;

class SendWelcomeEmail implements ShouldQueue
{
    use Dispatchable, InteractsWithQueue, Queueable;

    public int $tries = 3;            // retry up to 3 times on failure
    public int $timeout = 60;         // fail if takes longer than 60s

    public function __construct(
        public User $user             // automatically serialized/deserialized
    ) {}

    public function handle(): void
    {
        // This runs in the background
        Mail::to($this->user)->send(new WelcomeMail($this->user));
    }

    public function failed(\Throwable $exception): void
    {
        // Called if job fails after all retries
        Log::error("Welcome email failed for user {$this->user->id}");
    }
}
```

---

## Dispatching Jobs

```php
// In controller — dispatch to queue (background)
SendWelcomeEmail::dispatch($user);

// Dispatch with delay
SendWelcomeEmail::dispatch($user)->delay(now()->addMinutes(5));

// Dispatch to specific queue
SendWelcomeEmail::dispatch($user)->onQueue('emails');

// Dispatch synchronously (useful for testing)
SendWelcomeEmail::dispatchSync($user);
```

---

## Queue Configuration

```env
# .env
QUEUE_CONNECTION=database  # or redis, sqs, sync
```

```bash
# Create jobs table (for database driver)
php artisan queue:table
php artisan migrate
```

---

## Running the Worker

```bash
# Process jobs (keeps running)
php artisan queue:work

# Process one job and exit
php artisan queue:work --once

# In production, use Supervisor to keep worker running
```

---

## Laravel Horizon (Redis Queue Dashboard)

For production Redis queues, Horizon provides a beautiful dashboard:

```bash
composer require laravel/horizon
php artisan horizon:install
php artisan horizon
```

---

## See Also

- [[Advanced Overview]] — context for queues in your roadmap
- [[REST API Design]] — keep API responses fast with queues
