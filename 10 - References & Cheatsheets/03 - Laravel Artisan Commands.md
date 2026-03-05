# ⚡ Laravel Artisan Commands

#reference #artisan #cheatsheet

---

## Project Setup
```bash
composer create-project laravel/laravel my-app
cd my-app
php artisan serve              # dev server at http://127.0.0.1:8000
php artisan key:generate       # generate APP_KEY
```

## Database
```bash
php artisan migrate                     # run pending migrations
php artisan migrate:rollback            # undo last batch
php artisan migrate:rollback --step=3   # undo 3 batches
php artisan migrate:fresh               # drop all + re-migrate
php artisan migrate:fresh --seed        # + run seeders
php artisan migrate:status              # show migration status

php artisan make:migration create_notes_table
php artisan make:migration add_user_id_to_posts_table

php artisan db:seed                     # run all seeders
php artisan db:seed --class=UserSeeder  # specific seeder
```

## Generators
```bash
php artisan make:controller NoteController
php artisan make:controller NoteController --resource  # with CRUD methods
php artisan make:controller Api/NoteController --api   # API controller

php artisan make:model Note
php artisan make:model Note -m          # with migration
php artisan make:model Note -mfc        # with migration, factory, controller

php artisan make:middleware EnsureAdmin
php artisan make:policy NotePolicy --model=Note
php artisan make:request StoreNoteRequest  # form request class
php artisan make:resource NoteResource
php artisan make:job SendWelcomeEmail
php artisan make:event UserRegistered
php artisan make:listener SendWelcomeEmail --event=UserRegistered
php artisan make:mail WelcomeMail
php artisan make:seeder UsersTableSeeder
php artisan make:factory NoteFactory
php artisan make:test NoteTest
php artisan make:test NoteTest --unit
```

## Routes
```bash
php artisan route:list                  # list all routes
php artisan route:list --name=note      # filter by name
php artisan route:cache                 # cache routes (production)
php artisan route:clear                 # clear route cache
```

## Cache
```bash
php artisan cache:clear
php artisan config:clear
php artisan config:cache                # cache config (production)
php artisan view:clear
php artisan optimize                    # cache config + routes + views
php artisan optimize:clear              # clear all caches
```

## Queue
```bash
php artisan queue:work                  # start worker
php artisan queue:work --once           # process one job
php artisan queue:failed                # list failed jobs
php artisan queue:retry all             # retry all failed
php artisan queue:flush                 # delete all failed
php artisan queue:table                 # create jobs migration
```

## Tinker (Interactive REPL)
```bash
php artisan tinker

# Inside tinker:
User::all()
User::find(1)
User::factory()->create()
Hash::make('password')
Auth::attempt(['email' => 'test@test.com', 'password' => 'test'])
```

## Testing
```bash
php artisan test
php artisan test --filter LoginTest
php artisan test --filter test_user_can_login
php artisan test --coverage
```
