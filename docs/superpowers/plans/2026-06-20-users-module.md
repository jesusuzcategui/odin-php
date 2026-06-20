# Users Module — Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Build the Users module — auth, roles/ACL (Spatie), TOTP 2FA, invitation flow, user management UI, and cross-cutting request logging.

**Architecture:** Modular monolith via `nwidart/laravel-modules`. `app/Models/User.php` stays at Laravel's default path (auth guard compatibility). Module-specific models (AclModuleOverride, RequestLog) live in `Modules/Users/`. All business logic in Services. Livewire 3 for UI. Request logs written async via Redis queue.

**Tech Stack:** Laravel 13, PHP 8.4, Livewire 3, Tailwind CSS v4, PostgreSQL 17, Redis 7, nwidart/laravel-modules, spatie/laravel-permission, spatie/laravel-activitylog, pragmarx/google2fa-laravel, bacon/bacon-qr-code.

## Global Constraints

- All `composer` / `php artisan` commands: `podman-compose run --rm app <cmd>`
- All `npm` commands: `podman-compose run --rm vite <cmd>`
- PHP 8.4 — use `readonly` properties, named arguments where clear
- Laravel 13 — middleware in `bootstrap/app.php`, not `Http/Kernel.php`
- Livewire 3 — `#[Validate]` attribute, `wire:model.live`
- Tailwind v4 — CSS-first config (`@import "tailwindcss"` in CSS, no `tailwind.config.js`)
- PostgreSQL 17 — `$table->jsonb()` for JSON columns
- All timestamps UTC
- No public `/register` route — admin invites users only

---

## File Map

**Modified:**
- `compose.yml` — add Redis service, fix app environment vars
- `docker/Dockerfile.dev` — add `redis` PHP ext
- `laravel/.env` — fix DB (sqlite→pgsql), Redis, queue, session, cache
- `laravel/database/migrations/0001_01_01_000000_create_users_table.php` — add lastname, is_active, otp_config, meta
- `laravel/app/Models/User.php` — add HasRoles, LogsActivity, casts
- `laravel/database/factories/UserFactory.php` — add new fields
- `laravel/bootstrap/app.php` — register RequestLogger + TwoFactorMiddleware

**Created — Module:**
```
laravel/Modules/Users/
├── app/
│   ├── Http/
│   │   ├── Controllers/AuthController.php
│   │   ├── Controllers/InvitationController.php
│   │   ├── Middleware/RequestLogger.php
│   │   └── Middleware/TwoFactorMiddleware.php
│   ├── Jobs/WriteRequestLog.php
│   ├── Livewire/
│   │   ├── Auth/LoginForm.php
│   │   ├── Auth/TwoFactorChallenge.php
│   │   ├── Users/UserList.php
│   │   ├── Users/UserCreate.php
│   │   └── Users/UserEdit.php
│   ├── Models/
│   │   ├── AclModuleOverride.php
│   │   └── RequestLog.php
│   ├── Notifications/UserInvitationNotification.php
│   ├── Providers/UsersServiceProvider.php
│   └── Services/
│       ├── InvitationService.php
│       └── TotpService.php
├── database/
│   ├── migrations/
│   │   ├── 2026_06_20_000001_create_acl_module_overrides_table.php
│   │   └── 2026_06_20_000002_create_request_logs_table.php
│   └── seeders/
│       ├── RolesAndPermissionsSeeder.php
│       └── SuperAdminSeeder.php
├── resources/views/
│   ├── layouts/
│   │   ├── auth.blade.php
│   │   └── app.blade.php
│   └── livewire/
│       ├── auth/login-form.blade.php
│       ├── auth/two-factor-challenge.blade.php
│       ├── auth/invitation.blade.php
│       └── users/
│           ├── user-list.blade.php
│           ├── user-create.blade.php
│           └── user-edit.blade.php
├── routes/web.php
└── module.json
```

**Created — Tests:**
```
laravel/tests/Modules/Users/
├── UserModelTest.php
├── RolesSeederTest.php
├── RequestLoggerTest.php
├── AuthTest.php
├── TotpServiceTest.php
├── InvitationTest.php
└── UserManagementTest.php
```

---

### Task 1: Fix Infrastructure — PostgreSQL + Redis

**Files:**
- Modify: `compose.yml`
- Modify: `docker/Dockerfile.dev`
- Modify: `laravel/.env`

**Interfaces:**
- Produces: working PostgreSQL + Redis connections; `QUEUE_CONNECTION=redis`

- [ ] **Step 1: Replace compose.yml**

```yaml
services:
  app:
    build:
      context: .
      dockerfile: docker/Dockerfile.dev
    volumes:
      - ./laravel:/var/www/html
    ports:
      - "8000:8000"
    depends_on:
      - db
      - redis
    dns:
      - 8.8.8.8
      - 1.1.1.1
    command: php artisan serve --host=0.0.0.0 --port=8000

  vite:
    build:
      context: .
      dockerfile: docker/Dockerfile.dev
    volumes:
      - ./laravel:/var/www/html
    ports:
      - "5173:5173"
    command: npm run dev -- --host

  db:
    image: postgres:17-alpine
    ports:
      - "5432:5432"
    environment:
      POSTGRES_DB: ${DB_DATABASE}
      POSTGRES_USER: ${DB_USERNAME}
      POSTGRES_PASSWORD: ${DB_PASSWORD}
    volumes:
      - pgdata:/var/lib/postgresql/data

  redis:
    image: redis:7-alpine
    ports:
      - "6379:6379"
    volumes:
      - redisdata:/data

volumes:
  pgdata:
  redisdata:
```

- [ ] **Step 2: Replace docker/Dockerfile.dev**

```dockerfile
FROM php:8.4-cli-alpine

RUN apk add --no-cache \
        nodejs npm \
        libpq-dev \
        unzip \
        autoconf \
        g++ \
        make \
    && docker-php-ext-install pdo_pgsql \
    && pecl install redis \
    && docker-php-ext-enable redis \
    && apk del autoconf g++ make

COPY --from=composer:latest /usr/bin/composer /usr/bin/composer

WORKDIR /var/www/html
```

- [ ] **Step 3: Replace laravel/.env**

```ini
APP_NAME=ODIN
APP_ENV=local
APP_KEY=base64:WgONJuSjHvCuGd6cFYYcPNu7GZvQiotFDNerpso0PlI=
APP_DEBUG=true
APP_URL=http://localhost:8000

APP_LOCALE=en
APP_FALLBACK_LOCALE=en
APP_FAKER_LOCALE=en_US

APP_MAINTENANCE_DRIVER=file

BCRYPT_ROUNDS=12

LOG_CHANNEL=stack
LOG_STACK=single
LOG_DEPRECATIONS_CHANNEL=null
LOG_LEVEL=debug

DB_CONNECTION=pgsql
DB_HOST=db
DB_PORT=5432
DB_DATABASE=odin
DB_USERNAME=odin
DB_PASSWORD=12345678

SESSION_DRIVER=redis
SESSION_LIFETIME=120
SESSION_ENCRYPT=false
SESSION_PATH=/
SESSION_DOMAIN=null

BROADCAST_CONNECTION=log
FILESYSTEM_DISK=local
QUEUE_CONNECTION=redis

CACHE_STORE=redis

REDIS_CLIENT=phpredis
REDIS_HOST=redis
REDIS_PORT=6379

MAIL_MAILER=log
MAIL_SCHEME=null
MAIL_HOST=127.0.0.1
MAIL_PORT=2525
MAIL_USERNAME=null
MAIL_FROM_ADDRESS="noreply@odin.local"
MAIL_FROM_NAME="${APP_NAME}"

SUPER_ADMIN_EMAIL=admin@odin.local
SUPER_ADMIN_PASSWORD=changeme123

VITE_APP_NAME="${APP_NAME}"
```

- [ ] **Step 4: Rebuild and start containers**

```bash
podman-compose down && podman-compose build --no-cache && podman-compose up -d
```

Expected: 4 services start — app, vite, db, redis. No errors.

- [ ] **Step 5: Verify PostgreSQL**

```bash
podman-compose run --rm app php artisan tinker --execute="echo DB::connection()->getPdo() ? 'DB OK' : 'FAIL';"
```

Expected: `DB OK`

- [ ] **Step 6: Verify Redis**

```bash
podman-compose run --rm app php artisan tinker --execute="echo app('redis')->ping();"
```

Expected: `PONG`

- [ ] **Step 7: Commit**

```bash
git add compose.yml docker/Dockerfile.dev laravel/.env
git commit -m "chore: fix pgsql + add Redis to dev environment"
```

---

### Task 2: Install Packages

**Files:**
- Modify: `laravel/composer.json` (via composer)

**Interfaces:**
- Produces: all packages importable in subsequent tasks

- [ ] **Step 1: Install nwidart/laravel-modules**

```bash
podman-compose run --rm app composer require nwidart/laravel-modules
```

- [ ] **Step 2: Install Spatie packages**

```bash
podman-compose run --rm app composer require spatie/laravel-permission spatie/laravel-activitylog
```

- [ ] **Step 3: Install TOTP + QR**

```bash
podman-compose run --rm app composer require pragmarx/google2fa-laravel bacon/bacon-qr-code
```

- [ ] **Step 4: Publish configs and migrations**

```bash
podman-compose run --rm app php artisan vendor:publish --provider="Nwidart\Modules\LaravelModulesServiceProvider"
podman-compose run --rm app php artisan vendor:publish --provider="Spatie\Permission\PermissionServiceProvider"
podman-compose run --rm app php artisan vendor:publish --provider="Spatie\Activitylog\ActivitylogServiceProvider" --tag="activitylog-migrations"
podman-compose run --rm app php artisan vendor:publish --provider="PragmaRX\Google2FALaravel\ServiceProvider"
```

Expected: `config/modules.php`, `config/permission.php`, `config/google2fa.php`, Spatie migrations created.

- [ ] **Step 5: Verify packages**

```bash
podman-compose run --rm app composer show | grep -E "nwidart|spatie|pragmarx|bacon"
```

Expected: 5 packages listed.

- [ ] **Step 6: Commit**

```bash
git add laravel/composer.json laravel/composer.lock laravel/config/
git commit -m "chore(users): install nwidart, spatie permission/activitylog, google2fa, bacon-qr-code"
```

---

### Task 3: Scaffold Users Module

**Files:**
- Create: `laravel/Modules/Users/` (via artisan)
- Modify: `laravel/Modules/Users/app/Providers/UsersServiceProvider.php`

**Interfaces:**
- Produces: `Modules\Users\` namespace resolves; module loads on boot; Livewire components registered

- [ ] **Step 1: Create module**

```bash
podman-compose run --rm app php artisan module:make Users
```

- [ ] **Step 2: Verify module loads**

```bash
podman-compose run --rm app php artisan module:list
```

Expected: `Users` listed as `Enabled`.

- [ ] **Step 3: Replace UsersServiceProvider**

Replace `laravel/Modules/Users/app/Providers/UsersServiceProvider.php`:

```php
<?php

namespace Modules\Users\Providers;

use Illuminate\Support\ServiceProvider;
use Livewire\Livewire;
use Modules\Users\Livewire\Auth\LoginForm;
use Modules\Users\Livewire\Auth\TwoFactorChallenge;
use Modules\Users\Livewire\Users\UserCreate;
use Modules\Users\Livewire\Users\UserEdit;
use Modules\Users\Livewire\Users\UserList;

class UsersServiceProvider extends ServiceProvider
{
    public function boot(): void
    {
        $this->loadMigrationsFrom(module_path('Users', 'database/migrations'));
        $this->loadViewsFrom(module_path('Users', 'resources/views'), 'users');
        $this->loadRoutesFrom(module_path('Users', 'routes/web.php'));

        Livewire::component('users.auth.login-form', LoginForm::class);
        Livewire::component('users.auth.two-factor-challenge', TwoFactorChallenge::class);
        Livewire::component('users.users.user-list', UserList::class);
        Livewire::component('users.users.user-create', UserCreate::class);
        Livewire::component('users.users.user-edit', UserEdit::class);
    }
}
```

- [ ] **Step 4: Commit**

```bash
git add laravel/Modules/
git commit -m "feat(users): scaffold Users module + ServiceProvider with Livewire registration"
```

---

### Task 4: Migrations

**Files:**
- Modify: `laravel/database/migrations/0001_01_01_000000_create_users_table.php`
- Create: `laravel/Modules/Users/database/migrations/2026_06_20_000001_create_acl_module_overrides_table.php`
- Create: `laravel/Modules/Users/database/migrations/2026_06_20_000002_create_request_logs_table.php`

**Interfaces:**
- Produces: tables `users`, `password_reset_tokens`, `sessions`, `roles`, `permissions`, `model_has_roles`, `model_has_permissions`, `role_has_permissions`, `acl_module_overrides`, `request_logs`, `activity_log`

- [ ] **Step 1: Replace users migration**

Replace `laravel/database/migrations/0001_01_01_000000_create_users_table.php`:

```php
<?php

use Illuminate\Database\Migrations\Migration;
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\Schema;

return new class extends Migration
{
    public function up(): void
    {
        Schema::create('users', function (Blueprint $table) {
            $table->id();
            $table->string('name', 100);
            $table->string('lastname', 100)->default('');
            $table->string('email', 255)->unique();
            $table->string('password', 255);
            $table->boolean('is_active')->default(true);
            $table->jsonb('otp_config')->nullable();
            $table->jsonb('meta')->nullable();
            $table->rememberToken();
            $table->timestamps();
        });

        Schema::create('password_reset_tokens', function (Blueprint $table) {
            $table->string('email')->primary();
            $table->string('token');
            $table->timestamp('created_at')->nullable();
        });

        Schema::create('sessions', function (Blueprint $table) {
            $table->string('id')->primary();
            $table->foreignId('user_id')->nullable()->index();
            $table->string('ip_address', 45)->nullable();
            $table->text('user_agent')->nullable();
            $table->longText('payload');
            $table->integer('last_activity')->index();
        });
    }

    public function down(): void
    {
        Schema::dropIfExists('sessions');
        Schema::dropIfExists('password_reset_tokens');
        Schema::dropIfExists('users');
    }
};
```

- [ ] **Step 2: Create acl_module_overrides migration**

Create `laravel/Modules/Users/database/migrations/2026_06_20_000001_create_acl_module_overrides_table.php`:

```php
<?php

use Illuminate\Database\Migrations\Migration;
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\Schema;

return new class extends Migration
{
    public function up(): void
    {
        Schema::create('acl_module_overrides', function (Blueprint $table) {
            $table->id();
            $table->foreignId('role_id')->constrained('roles')->cascadeOnDelete();
            $table->string('module', 50);
            $table->string('permission', 50);
            $table->boolean('granted');
            $table->timestamps();

            $table->unique(['role_id', 'module', 'permission']);
        });
    }

    public function down(): void
    {
        Schema::dropIfExists('acl_module_overrides');
    }
};
```

- [ ] **Step 3: Create request_logs migration**

Create `laravel/Modules/Users/database/migrations/2026_06_20_000002_create_request_logs_table.php`:

```php
<?php

use Illuminate\Database\Migrations\Migration;
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\Schema;

return new class extends Migration
{
    public function up(): void
    {
        Schema::create('request_logs', function (Blueprint $table) {
            $table->uuid('id')->primary();
            $table->foreignId('user_id')->nullable()->constrained('users')->nullOnDelete();
            $table->string('method', 10);
            $table->text('path');
            $table->smallInteger('status_code');
            $table->integer('duration_ms');
            $table->ipAddress('ip_address');
            $table->timestamp('created_at');
        });
    }

    public function down(): void
    {
        Schema::dropIfExists('request_logs');
    }
};
```

- [ ] **Step 4: Run migrations**

```bash
podman-compose run --rm app php artisan migrate:fresh
```

Expected: all tables created without errors. Spatie tables (`roles`, `permissions`, etc.) and `activity_log` appear in output.

- [ ] **Step 5: Verify key tables**

```bash
podman-compose run --rm app php artisan tinker --execute="
\$tables = DB::select(\"SELECT tablename FROM pg_tables WHERE schemaname='public' ORDER BY tablename\");
echo implode(', ', array_column(\$tables, 'tablename'));
"
```

Expected output includes: `acl_module_overrides`, `activity_log`, `permissions`, `request_logs`, `roles`, `sessions`, `users`.

- [ ] **Step 6: Commit**

```bash
git add laravel/database/migrations/ laravel/Modules/Users/database/migrations/
git commit -m "feat(users): migrations — users (full schema), acl_module_overrides, request_logs"
```

---

### Task 5: Models

**Files:**
- Modify: `laravel/app/Models/User.php`
- Modify: `laravel/database/factories/UserFactory.php`
- Create: `laravel/Modules/Users/app/Models/AclModuleOverride.php`
- Create: `laravel/Modules/Users/app/Models/RequestLog.php`
- Create: `laravel/tests/Modules/Users/UserModelTest.php`

**Interfaces:**
- Produces:
  - `User::factory()->create()` → User with lastname, is_active, otp_config
  - `$user->assignRole('SuperAdmin')` / `$user->hasRole('SuperAdmin')` → works
  - `$user->otp_config` → array|null (auto-cast)
  - `AclModuleOverride::isGranted(int, string, string)` → bool|null
  - `RequestLog::create([...])` → RequestLog (uuid PK)

- [ ] **Step 1: Write failing test**

Create `laravel/tests/Modules/Users/UserModelTest.php`:

```php
<?php

namespace Tests\Modules\Users;

use App\Models\User;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Spatie\Permission\Models\Role;
use Tests\TestCase;

class UserModelTest extends TestCase
{
    use RefreshDatabase;

    public function test_user_can_be_created_with_all_schema_fields(): void
    {
        $user = User::factory()->create([
            'name'      => 'Jesus',
            'lastname'  => 'Uzcategui',
            'email'     => 'jesus@odin.test',
            'is_active' => true,
        ]);

        $this->assertDatabaseHas('users', ['email' => 'jesus@odin.test', 'lastname' => 'Uzcategui']);
        $this->assertTrue($user->is_active);
        $this->assertNull($user->otp_config);
    }

    public function test_user_can_have_role(): void
    {
        Role::create(['name' => 'SuperAdmin', 'guard_name' => 'web']);
        $user = User::factory()->create();
        $user->assignRole('SuperAdmin');

        $this->assertTrue($user->hasRole('SuperAdmin'));
    }

    public function test_otp_config_casts_to_array(): void
    {
        $user = User::factory()->create([
            'otp_config' => ['enabled' => true, 'secret' => 'ABC123', 'backup_codes' => []],
        ]);

        $fresh = $user->fresh();
        $this->assertIsArray($fresh->otp_config);
        $this->assertTrue($fresh->otp_config['enabled']);
    }

    public function test_inactive_factory_state(): void
    {
        $user = User::factory()->inactive()->create();
        $this->assertFalse($user->is_active);
    }
}
```

- [ ] **Step 2: Run — verify fail**

```bash
podman-compose run --rm app php artisan test tests/Modules/Users/UserModelTest.php
```

Expected: FAIL — `lastname` column missing or `HasRoles` trait not found.

- [ ] **Step 3: Replace app/Models/User.php**

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Factories\HasFactory;
use Illuminate\Foundation\Auth\User as Authenticatable;
use Illuminate\Notifications\Notifiable;
use Spatie\Activitylog\LogOptions;
use Spatie\Activitylog\Traits\LogsActivity;
use Spatie\Permission\Traits\HasRoles;

class User extends Authenticatable
{
    use HasFactory, Notifiable, HasRoles, LogsActivity;

    protected $fillable = [
        'name',
        'lastname',
        'email',
        'password',
        'is_active',
        'otp_config',
        'meta',
    ];

    protected $hidden = [
        'password',
        'remember_token',
    ];

    protected function casts(): array
    {
        return [
            'is_active'  => 'boolean',
            'otp_config' => 'array',
            'meta'       => 'array',
            'password'   => 'hashed',
        ];
    }

    public function getActivitylogOptions(): LogOptions
    {
        return LogOptions::defaults()
            ->logOnly(['name', 'lastname', 'email', 'is_active'])
            ->logOnlyDirty();
    }
}
```

- [ ] **Step 4: Replace database/factories/UserFactory.php**

```php
<?php

namespace Database\Factories;

use Illuminate\Database\Eloquent\Factories\Factory;
use Illuminate\Support\Facades\Hash;

class UserFactory extends Factory
{
    public function definition(): array
    {
        return [
            'name'      => fake()->firstName(),
            'lastname'  => fake()->lastName(),
            'email'     => fake()->unique()->safeEmail(),
            'password'  => Hash::make('password'),
            'is_active' => true,
            'otp_config' => null,
            'meta'      => null,
        ];
    }

    public function inactive(): static
    {
        return $this->state(['is_active' => false]);
    }
}
```

- [ ] **Step 5: Run — verify pass**

```bash
podman-compose run --rm app php artisan test tests/Modules/Users/UserModelTest.php
```

Expected: 4 tests PASS.

- [ ] **Step 6: Create AclModuleOverride model**

Create `laravel/Modules/Users/app/Models/AclModuleOverride.php`:

```php
<?php

namespace Modules\Users\Models;

use Illuminate\Database\Eloquent\Model;
use Spatie\Permission\Models\Role;

class AclModuleOverride extends Model
{
    protected $fillable = ['role_id', 'module', 'permission', 'granted'];

    protected function casts(): array
    {
        return ['granted' => 'boolean'];
    }

    public function role()
    {
        return $this->belongsTo(Role::class);
    }

    public static function isGranted(int $roleId, string $module, string $permission): ?bool
    {
        return static::where('role_id', $roleId)
            ->where('module', $module)
            ->where('permission', $permission)
            ->value('granted');
    }
}
```

- [ ] **Step 7: Create RequestLog model**

Create `laravel/Modules/Users/app/Models/RequestLog.php`:

```php
<?php

namespace Modules\Users\Models;

use Illuminate\Database\Eloquent\Model;

class RequestLog extends Model
{
    public $incrementing = false;
    protected $keyType   = 'string';
    public $timestamps   = false;

    protected $fillable = [
        'id', 'user_id', 'method', 'path',
        'status_code', 'duration_ms', 'ip_address', 'created_at',
    ];

    protected function casts(): array
    {
        return ['created_at' => 'datetime'];
    }
}
```

- [ ] **Step 8: Commit**

```bash
git add laravel/app/Models/User.php laravel/database/factories/UserFactory.php laravel/Modules/Users/app/Models/ laravel/tests/Modules/Users/UserModelTest.php
git commit -m "feat(users): User model with HasRoles + LogsActivity; AclModuleOverride + RequestLog models"
```

---

### Task 6: Roles & Permissions Seeder

**Files:**
- Create: `laravel/Modules/Users/database/seeders/RolesAndPermissionsSeeder.php`
- Create: `laravel/Modules/Users/database/seeders/SuperAdminSeeder.php`
- Create: `laravel/tests/Modules/Users/RolesSeederTest.php`

**Interfaces:**
- Produces:
  - Roles: `SuperAdmin`, `Editor`, `Client`, `Limited` in DB
  - Permissions: `users.*`, `mail.*`, `calendar.*` (11 total)
  - SuperAdmin: all permissions; Client: `calendar.view` only

- [ ] **Step 1: Write failing test**

Create `laravel/tests/Modules/Users/RolesSeederTest.php`:

```php
<?php

namespace Tests\Modules\Users;

use Illuminate\Foundation\Testing\RefreshDatabase;
use Modules\Users\Database\Seeders\RolesAndPermissionsSeeder;
use Spatie\Permission\Models\Role;
use Tests\TestCase;

class RolesSeederTest extends TestCase
{
    use RefreshDatabase;

    public function test_base_roles_are_created(): void
    {
        $this->seed(RolesAndPermissionsSeeder::class);

        foreach (['SuperAdmin', 'Editor', 'Client', 'Limited'] as $role) {
            $this->assertDatabaseHas('roles', ['name' => $role]);
        }
    }

    public function test_superadmin_has_all_permissions(): void
    {
        $this->seed(RolesAndPermissionsSeeder::class);

        $role = Role::findByName('SuperAdmin');
        foreach (['users.view', 'users.create', 'mail.view', 'calendar.view'] as $perm) {
            $this->assertTrue($role->hasPermissionTo($perm));
        }
    }

    public function test_client_has_only_calendar_view(): void
    {
        $this->seed(RolesAndPermissionsSeeder::class);

        $client = Role::findByName('Client');
        $this->assertTrue($client->hasPermissionTo('calendar.view'));
        $this->assertFalse($client->hasPermissionTo('users.view'));
        $this->assertFalse($client->hasPermissionTo('mail.view'));
    }

    public function test_editor_has_mail_and_calendar_not_users(): void
    {
        $this->seed(RolesAndPermissionsSeeder::class);

        $editor = Role::findByName('Editor');
        $this->assertTrue($editor->hasPermissionTo('mail.view'));
        $this->assertTrue($editor->hasPermissionTo('calendar.view'));
        $this->assertFalse($editor->hasPermissionTo('users.create'));
    }
}
```

- [ ] **Step 2: Run — verify fail**

```bash
podman-compose run --rm app php artisan test tests/Modules/Users/RolesSeederTest.php
```

Expected: FAIL — class not found.

- [ ] **Step 3: Create RolesAndPermissionsSeeder**

Create `laravel/Modules/Users/database/seeders/RolesAndPermissionsSeeder.php`:

```php
<?php

namespace Modules\Users\Database\Seeders;

use Illuminate\Database\Seeder;
use Spatie\Permission\Models\Permission;
use Spatie\Permission\Models\Role;
use Spatie\Permission\PermissionRegistrar;

class RolesAndPermissionsSeeder extends Seeder
{
    private const PERMISSIONS = [
        'users.view', 'users.create', 'users.edit', 'users.delete',
        'mail.view', 'mail.create', 'mail.delete',
        'calendar.view', 'calendar.create', 'calendar.edit', 'calendar.delete',
    ];

    public function run(): void
    {
        app(PermissionRegistrar::class)->forgetCachedPermissions();

        foreach (self::PERMISSIONS as $permission) {
            Permission::firstOrCreate(['name' => $permission, 'guard_name' => 'web']);
        }

        Role::firstOrCreate(['name' => 'SuperAdmin', 'guard_name' => 'web'])
            ->syncPermissions(self::PERMISSIONS);

        Role::firstOrCreate(['name' => 'Editor', 'guard_name' => 'web'])
            ->syncPermissions([
                'mail.view', 'mail.create', 'mail.delete',
                'calendar.view', 'calendar.create', 'calendar.edit', 'calendar.delete',
            ]);

        Role::firstOrCreate(['name' => 'Client', 'guard_name' => 'web'])
            ->syncPermissions(['calendar.view']);

        Role::firstOrCreate(['name' => 'Limited', 'guard_name' => 'web']);
    }
}
```

- [ ] **Step 4: Run — verify pass**

```bash
podman-compose run --rm app php artisan test tests/Modules/Users/RolesSeederTest.php
```

Expected: 4 tests PASS.

- [ ] **Step 5: Create SuperAdminSeeder**

Create `laravel/Modules/Users/database/seeders/SuperAdminSeeder.php`:

```php
<?php

namespace Modules\Users\Database\Seeders;

use App\Models\User;
use Illuminate\Database\Seeder;
use Illuminate\Support\Facades\Hash;

class SuperAdminSeeder extends Seeder
{
    public function run(): void
    {
        $user = User::firstOrCreate(
            ['email' => env('SUPER_ADMIN_EMAIL', 'admin@odin.local')],
            [
                'name'      => 'Admin',
                'lastname'  => 'ODIN',
                'password'  => Hash::make(env('SUPER_ADMIN_PASSWORD', 'changeme123')),
                'is_active' => true,
            ]
        );

        $user->syncRoles(['SuperAdmin']);
    }
}
```

- [ ] **Step 6: Run seeders in dev**

```bash
podman-compose run --rm app php artisan db:seed --class="Modules\\Users\\Database\\Seeders\\RolesAndPermissionsSeeder"
podman-compose run --rm app php artisan db:seed --class="Modules\\Users\\Database\\Seeders\\SuperAdminSeeder"
```

Expected: no errors.

- [ ] **Step 7: Commit**

```bash
git add laravel/Modules/Users/database/seeders/ laravel/tests/Modules/Users/RolesSeederTest.php
git commit -m "feat(users): roles/permissions seeder (SuperAdmin, Editor, Client, Limited) + SuperAdmin seeder"
```

---

### Task 7: Request Logging Middleware

**Files:**
- Create: `laravel/Modules/Users/app/Jobs/WriteRequestLog.php`
- Create: `laravel/Modules/Users/app/Http/Middleware/RequestLogger.php`
- Modify: `laravel/bootstrap/app.php`
- Create: `laravel/tests/Modules/Users/RequestLoggerTest.php`

**Interfaces:**
- Produces:
  - Every HTTP response has `X-Request-ID: <uuid>` header
  - `WriteRequestLog` dispatched to queue on every request
  - Job writes to `request_logs` table

- [ ] **Step 1: Write failing test**

Create `laravel/tests/Modules/Users/RequestLoggerTest.php`:

```php
<?php

namespace Tests\Modules\Users;

use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Facades\Queue;
use Modules\Users\Jobs\WriteRequestLog;
use Tests\TestCase;

class RequestLoggerTest extends TestCase
{
    use RefreshDatabase;

    public function test_response_has_x_request_id_header(): void
    {
        $response = $this->get('/up');

        $response->assertHeader('X-Request-ID');
        $this->assertMatchesRegularExpression(
            '/^[0-9a-f]{8}-[0-9a-f]{4}-4[0-9a-f]{3}-[89ab][0-9a-f]{3}-[0-9a-f]{12}$/i',
            $response->headers->get('X-Request-ID')
        );
    }

    public function test_write_request_log_job_is_dispatched(): void
    {
        Queue::fake();

        $this->get('/up');

        Queue::assertPushed(WriteRequestLog::class, function (WriteRequestLog $job) {
            return $job->data['method'] === 'GET'
                && isset($job->data['id'])
                && isset($job->data['duration_ms']);
        });
    }
}
```

- [ ] **Step 2: Run — verify fail**

```bash
podman-compose run --rm app php artisan test tests/Modules/Users/RequestLoggerTest.php
```

Expected: FAIL — no `X-Request-ID` header.

- [ ] **Step 3: Create WriteRequestLog job**

Create `laravel/Modules/Users/app/Jobs/WriteRequestLog.php`:

```php
<?php

namespace Modules\Users\Jobs;

use Illuminate\Contracts\Queue\ShouldQueue;
use Illuminate\Foundation\Queue\Queueable;
use Modules\Users\Models\RequestLog;

class WriteRequestLog implements ShouldQueue
{
    use Queueable;

    public function __construct(public readonly array $data) {}

    public function handle(): void
    {
        RequestLog::create($this->data);
    }
}
```

- [ ] **Step 4: Create RequestLogger middleware**

Create `laravel/Modules/Users/app/Http/Middleware/RequestLogger.php`:

```php
<?php

namespace Modules\Users\Http\Middleware;

use Closure;
use Illuminate\Http\Request;
use Illuminate\Support\Str;
use Modules\Users\Jobs\WriteRequestLog;
use Symfony\Component\HttpFoundation\Response;

class RequestLogger
{
    public function handle(Request $request, Closure $next): Response
    {
        $requestId = Str::uuid()->toString();
        $startTime = microtime(true);

        $request->headers->set('X-Request-ID', $requestId);

        $response = $next($request);

        $response->headers->set('X-Request-ID', $requestId);

        WriteRequestLog::dispatch([
            'id'          => $requestId,
            'user_id'     => auth()->id(),
            'method'      => $request->method(),
            'path'        => $request->path(),
            'status_code' => $response->getStatusCode(),
            'duration_ms' => (int) ((microtime(true) - $startTime) * 1000),
            'ip_address'  => $request->ip(),
            'created_at'  => now(),
        ]);

        return $response;
    }
}
```

- [ ] **Step 5: Register middleware in bootstrap/app.php**

```php
<?php

use Illuminate\Foundation\Application;
use Illuminate\Foundation\Configuration\Exceptions;
use Illuminate\Foundation\Configuration\Middleware;
use Illuminate\Http\Request;
use Modules\Users\Http\Middleware\RequestLogger;

return Application::configure(basePath: dirname(__DIR__))
    ->withRouting(
        web: __DIR__.'/../routes/web.php',
        commands: __DIR__.'/../routes/console.php',
        health: '/up',
    )
    ->withMiddleware(function (Middleware $middleware): void {
        $middleware->append(RequestLogger::class);
    })
    ->withExceptions(function (Exceptions $exceptions): void {
        $exceptions->shouldRenderJsonWhen(
            fn (Request $request) => $request->is('api/*'),
        );
    })->create();
```

- [ ] **Step 6: Run — verify pass**

```bash
podman-compose run --rm app php artisan test tests/Modules/Users/RequestLoggerTest.php
```

Expected: 2 tests PASS.

- [ ] **Step 7: Commit**

```bash
git add laravel/Modules/Users/app/Http/Middleware/RequestLogger.php laravel/Modules/Users/app/Jobs/ laravel/bootstrap/app.php laravel/tests/Modules/Users/RequestLoggerTest.php
git commit -m "feat(users): request logging middleware — UUID per request, async queue write to request_logs"
```

---

### Task 8: Authentication — Login & Logout

**Files:**
- Create: `laravel/Modules/Users/routes/web.php`
- Create: `laravel/Modules/Users/app/Http/Controllers/AuthController.php`
- Create: `laravel/Modules/Users/resources/views/layouts/auth.blade.php`
- Create: `laravel/Modules/Users/resources/views/layouts/app.blade.php`
- Create: `laravel/Modules/Users/resources/views/livewire/auth/login-form.blade.php`
- Create: `laravel/tests/Modules/Users/AuthTest.php`

**Interfaces:**
- Produces:
  - `GET /login` → login form (guest only)
  - `POST /login` → authenticates; inactive users rejected; TOTP-enabled users redirected to two-factor
  - `POST /logout` → clears session, redirects `/login`
  - `GET /dashboard` → protected, redirects to login if guest

- [ ] **Step 1: Write failing auth test**

Create `laravel/tests/Modules/Users/AuthTest.php`:

```php
<?php

namespace Tests\Modules\Users;

use App\Models\User;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Tests\TestCase;

class AuthTest extends TestCase
{
    use RefreshDatabase;

    public function test_login_page_renders(): void
    {
        $this->get('/login')->assertOk();
    }

    public function test_valid_credentials_authenticate(): void
    {
        $user = User::factory()->create(['email' => 'test@odin.test']);

        $this->post('/login', ['email' => 'test@odin.test', 'password' => 'password'])
            ->assertRedirect('/dashboard');

        $this->assertAuthenticatedAs($user);
    }

    public function test_invalid_credentials_return_error(): void
    {
        User::factory()->create(['email' => 'test@odin.test']);

        $this->post('/login', ['email' => 'test@odin.test', 'password' => 'wrong'])
            ->assertSessionHasErrors('email');
    }

    public function test_inactive_user_cannot_login(): void
    {
        User::factory()->inactive()->create(['email' => 'inactive@odin.test']);

        $this->post('/login', ['email' => 'inactive@odin.test', 'password' => 'password'])
            ->assertSessionHasErrors('email');

        $this->assertGuest();
    }

    public function test_logout_clears_session(): void
    {
        $this->actingAs(User::factory()->create());

        $this->post('/logout')->assertRedirect('/login');
        $this->assertGuest();
    }

    public function test_dashboard_requires_auth(): void
    {
        $this->get('/dashboard')->assertRedirect('/login');
    }
}
```

- [ ] **Step 2: Run — verify fail**

```bash
podman-compose run --rm app php artisan test tests/Modules/Users/AuthTest.php
```

Expected: FAIL — routes not registered.

- [ ] **Step 3: Create module routes**

Create `laravel/Modules/Users/routes/web.php`:

```php
<?php

use Illuminate\Support\Facades\Route;
use Modules\Users\Http\Controllers\AuthController;
use Modules\Users\Http\Controllers\InvitationController;

Route::middleware('guest')->group(function () {
    Route::get('/login', fn () => view('users::livewire.auth.login-form'))->name('login');
    Route::post('/login', [AuthController::class, 'store'])->name('login.store');
    Route::get('/invitation/{token}', [InvitationController::class, 'show'])->name('invitation.show');
    Route::post('/invitation/{token}', [InvitationController::class, 'store'])->name('invitation.store');
});

Route::middleware('auth')->group(function () {
    Route::post('/logout', [AuthController::class, 'destroy'])->name('logout');
    Route::get('/two-factor', fn () => view('users::livewire.auth.two-factor-challenge'))->name('auth.two-factor');
    Route::post('/two-factor', [AuthController::class, 'verifyTwoFactor'])->name('auth.two-factor.verify');
    Route::get('/dashboard', fn () => 'Dashboard — coming soon')->name('dashboard');
    Route::get('/users', fn () => view('users::livewire.users.user-list'))->name('users.index');
    Route::get('/users/create', fn () => view('users::livewire.users.user-create'))->name('users.create');
    Route::get('/users/{user}/edit', fn () => view('users::livewire.users.user-edit'))->name('users.edit');
    Route::get('/settings/two-factor', fn () => 'TOTP setup — coming soon')->name('users.settings.two-factor');
});
```

- [ ] **Step 4: Create AuthController**

Create `laravel/Modules/Users/app/Http/Controllers/AuthController.php`:

```php
<?php

namespace Modules\Users\Http\Controllers;

use App\Http\Controllers\Controller;
use Illuminate\Http\Request;
use Illuminate\Support\Facades\Auth;
use Modules\Users\Services\TotpService;

class AuthController extends Controller
{
    public function store(Request $request)
    {
        $credentials = $request->validate([
            'email'    => 'required|email',
            'password' => 'required',
        ]);

        if (!Auth::attempt($credentials, $request->boolean('remember'))) {
            return back()->withErrors(['email' => 'These credentials do not match our records.']);
        }

        if (!Auth::user()->is_active) {
            Auth::logout();
            return back()->withErrors(['email' => 'Your account has been deactivated.']);
        }

        if (Auth::user()->otp_config['enabled'] ?? false) {
            session(['two_factor_pending' => true]);
            return redirect()->route('auth.two-factor');
        }

        $request->session()->regenerate();
        return redirect()->intended(route('dashboard'));
    }

    public function destroy(Request $request)
    {
        Auth::logout();
        $request->session()->invalidate();
        $request->session()->regenerateToken();
        return redirect()->route('login');
    }

    public function verifyTwoFactor(Request $request)
    {
        $request->validate(['code' => 'required|digits:6']);

        $user    = Auth::user();
        $service = app(TotpService::class);

        if (!$service->verifyCode($user->otp_config['secret'], $request->code)) {
            return back()->withErrors(['code' => 'Invalid authentication code.']);
        }

        session()->forget('two_factor_pending');
        $request->session()->regenerate();
        return redirect()->intended(route('dashboard'));
    }
}
```

- [ ] **Step 5: Create auth layout**

Create `laravel/Modules/Users/resources/views/layouts/auth.blade.php`:

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>{{ config('app.name') }}</title>
    @vite(['resources/css/app.css', 'resources/js/app.js'])
    @livewireStyles
</head>
<body class="bg-white min-h-screen flex items-center justify-center">
    <div class="w-full max-w-sm px-6">
        <div class="mb-8 text-center">
            <span class="text-2xl font-semibold tracking-tight">ODIN</span>
        </div>
        {{ $slot }}
    </div>
    @livewireScripts
</body>
</html>
```

- [ ] **Step 6: Create app layout**

Create `laravel/Modules/Users/resources/views/layouts/app.blade.php`:

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>{{ config('app.name') }}</title>
    @vite(['resources/css/app.css', 'resources/js/app.js'])
    @livewireStyles
</head>
<body class="bg-white min-h-screen">

    @auth
        @unless(auth()->user()->otp_config['enabled'] ?? false)
            <div class="bg-neutral-900 text-white text-xs px-4 py-3 flex items-center justify-between">
                <span>
                    Secure your account — enable two-factor authentication in
                    <a href="{{ route('users.settings.two-factor') }}" class="underline">Settings</a>.
                </span>
            </div>
        @endunless
    @endauth

    <div class="flex min-h-screen">
        <main class="flex-1 overflow-auto p-8">
            {{ $slot }}
        </main>
    </div>

    @livewireScripts
</body>
</html>
```

- [ ] **Step 7: Create login view**

Create `laravel/Modules/Users/resources/views/livewire/auth/login-form.blade.php`:

```html
<x-users::layouts.auth>
    <form method="POST" action="{{ route('login.store') }}">
        @csrf

        @if ($errors->has('email'))
            <div class="mb-4 text-sm text-red-500">{{ $errors->first('email') }}</div>
        @endif

        <div class="mb-4">
            <label class="block text-xs font-medium uppercase tracking-wide mb-1" for="email">Email</label>
            <input id="email" type="email" name="email" value="{{ old('email') }}"
                required autofocus
                class="w-full border border-neutral-200 rounded px-3 py-2 text-sm focus:outline-none focus:border-black">
        </div>

        <div class="mb-6">
            <label class="block text-xs font-medium uppercase tracking-wide mb-1" for="password">Password</label>
            <input id="password" type="password" name="password" required
                class="w-full border border-neutral-200 rounded px-3 py-2 text-sm focus:outline-none focus:border-black">
        </div>

        <button type="submit"
            class="w-full bg-black text-white text-sm font-medium py-2 rounded hover:bg-neutral-800">
            Sign in
        </button>
    </form>
</x-users::layouts.auth>
```

- [ ] **Step 8: Run tests — verify pass**

```bash
podman-compose run --rm app php artisan test tests/Modules/Users/AuthTest.php
```

Expected: 6 tests PASS.

- [ ] **Step 9: Commit**

```bash
git add laravel/Modules/Users/routes/ laravel/Modules/Users/app/Http/Controllers/AuthController.php laravel/Modules/Users/resources/views/layouts/ laravel/Modules/Users/resources/views/livewire/auth/login-form.blade.php laravel/tests/Modules/Users/AuthTest.php
git commit -m "feat(users): login/logout with inactive guard + authenticated app layout with 2FA banner"
```

---

### Task 9: TOTP — 2FA Setup & Verification

**Files:**
- Create: `laravel/Modules/Users/app/Services/TotpService.php`
- Create: `laravel/Modules/Users/app/Http/Middleware/TwoFactorMiddleware.php`
- Create: `laravel/Modules/Users/resources/views/livewire/auth/two-factor-challenge.blade.php`
- Modify: `laravel/bootstrap/app.php`
- Create: `laravel/tests/Modules/Users/TotpServiceTest.php`

**Interfaces:**
- Produces:
  - `TotpService::generateSecret()` → string (base32)
  - `TotpService::getQrCodeUrl(User $user, string $secret)` → string (otpauth:// URL)
  - `TotpService::verifyCode(string $secret, string $code)` → bool
  - `TotpService::generateBackupCodes()` → array (8 strings)
  - `TotpService::enable(User, string, array)` → void
  - `TotpService::disable(User)` → void
  - `TotpService::isEnabled(User)` → bool

- [ ] **Step 1: Write failing test**

Create `laravel/tests/Modules/Users/TotpServiceTest.php`:

```php
<?php

namespace Tests\Modules\Users;

use App\Models\User;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Modules\Users\Services\TotpService;
use Tests\TestCase;

class TotpServiceTest extends TestCase
{
    use RefreshDatabase;

    private TotpService $service;

    protected function setUp(): void
    {
        parent::setUp();
        $this->service = app(TotpService::class);
    }

    public function test_generates_valid_base32_secret(): void
    {
        $secret = $this->service->generateSecret();
        $this->assertNotEmpty($secret);
        $this->assertMatchesRegularExpression('/^[A-Z2-7]+=*$/', $secret);
    }

    public function test_generates_otpauth_qr_url(): void
    {
        $user   = User::factory()->create(['email' => 'test@odin.test']);
        $secret = $this->service->generateSecret();
        $url    = $this->service->getQrCodeUrl($user, $secret);

        $this->assertStringContainsString('otpauth://totp/', $url);
        $this->assertStringContainsString($secret, $url);
    }

    public function test_enable_sets_otp_config(): void
    {
        $user   = User::factory()->create();
        $secret = $this->service->generateSecret();
        $codes  = $this->service->generateBackupCodes();

        $this->service->enable($user, $secret, $codes);

        $fresh = $user->fresh();
        $this->assertTrue($fresh->otp_config['enabled']);
        $this->assertEquals($secret, $fresh->otp_config['secret']);
        $this->assertCount(8, $fresh->otp_config['backup_codes']);
    }

    public function test_disable_clears_otp_config(): void
    {
        $user = User::factory()->create([
            'otp_config' => ['enabled' => true, 'secret' => 'ABC', 'backup_codes' => []],
        ]);

        $this->service->disable($user);

        $this->assertFalse($user->fresh()->otp_config['enabled']);
    }

    public function test_is_enabled_returns_correct_state(): void
    {
        $on  = User::factory()->create(['otp_config' => ['enabled' => true, 'secret' => 'X', 'backup_codes' => []]]);
        $off = User::factory()->create(['otp_config' => null]);

        $this->assertTrue($this->service->isEnabled($on));
        $this->assertFalse($this->service->isEnabled($off));
    }
}
```

- [ ] **Step 2: Run — verify fail**

```bash
podman-compose run --rm app php artisan test tests/Modules/Users/TotpServiceTest.php
```

Expected: FAIL — `TotpService` not found.

- [ ] **Step 3: Create TotpService**

Create `laravel/Modules/Users/app/Services/TotpService.php`:

```php
<?php

namespace Modules\Users\Services;

use App\Models\User;
use Illuminate\Support\Str;
use PragmaRX\Google2FA\Google2FA;

class TotpService
{
    public function __construct(private readonly Google2FA $google2fa) {}

    public function generateSecret(): string
    {
        return $this->google2fa->generateSecretKey();
    }

    public function getQrCodeUrl(User $user, string $secret): string
    {
        return $this->google2fa->getQRCodeUrl(
            config('app.name'),
            $user->email,
            $secret
        );
    }

    public function verifyCode(string $secret, string $code): bool
    {
        return (bool) $this->google2fa->verifyKey($secret, $code);
    }

    public function generateBackupCodes(): array
    {
        return array_map(fn () => strtoupper(Str::random(10)), range(1, 8));
    }

    public function enable(User $user, string $secret, array $backupCodes): void
    {
        $user->update([
            'otp_config' => [
                'enabled'      => true,
                'secret'       => $secret,
                'backup_codes' => $backupCodes,
            ],
        ]);
    }

    public function disable(User $user): void
    {
        $user->update([
            'otp_config' => ['enabled' => false, 'secret' => null, 'backup_codes' => []],
        ]);
    }

    public function isEnabled(User $user): bool
    {
        return (bool) ($user->otp_config['enabled'] ?? false);
    }
}
```

- [ ] **Step 4: Run — verify pass**

```bash
podman-compose run --rm app php artisan test tests/Modules/Users/TotpServiceTest.php
```

Expected: 5 tests PASS.

- [ ] **Step 5: Create TwoFactorMiddleware**

Create `laravel/Modules/Users/app/Http/Middleware/TwoFactorMiddleware.php`:

```php
<?php

namespace Modules\Users\Http\Middleware;

use Closure;
use Illuminate\Http\Request;
use Symfony\Component\HttpFoundation\Response;

class TwoFactorMiddleware
{
    public function handle(Request $request, Closure $next): Response
    {
        if (
            auth()->check()
            && (auth()->user()->otp_config['enabled'] ?? false)
            && session('two_factor_pending')
            && !$request->routeIs('auth.two-factor')
            && !$request->routeIs('auth.two-factor.verify')
            && !$request->routeIs('logout')
        ) {
            return redirect()->route('auth.two-factor');
        }

        return $next($request);
    }
}
```

- [ ] **Step 6: Register TwoFactorMiddleware in bootstrap/app.php**

Add import and append after `RequestLogger`:

```php
<?php

use Illuminate\Foundation\Application;
use Illuminate\Foundation\Configuration\Exceptions;
use Illuminate\Foundation\Configuration\Middleware;
use Illuminate\Http\Request;
use Modules\Users\Http\Middleware\RequestLogger;
use Modules\Users\Http\Middleware\TwoFactorMiddleware;

return Application::configure(basePath: dirname(__DIR__))
    ->withRouting(
        web: __DIR__.'/../routes/web.php',
        commands: __DIR__.'/../routes/console.php',
        health: '/up',
    )
    ->withMiddleware(function (Middleware $middleware): void {
        $middleware->append(RequestLogger::class);
        $middleware->append(TwoFactorMiddleware::class);
    })
    ->withExceptions(function (Exceptions $exceptions): void {
        $exceptions->shouldRenderJsonWhen(
            fn (Request $request) => $request->is('api/*'),
        );
    })->create();
```

- [ ] **Step 7: Create 2FA challenge view**

Create `laravel/Modules/Users/resources/views/livewire/auth/two-factor-challenge.blade.php`:

```html
<x-users::layouts.auth>
    <p class="text-sm text-neutral-500 mb-6 text-center">
        Enter the 6-digit code from your authenticator app.
    </p>

    <form method="POST" action="{{ route('auth.two-factor.verify') }}">
        @csrf

        @if ($errors->has('code'))
            <div class="mb-4 text-sm text-red-500">{{ $errors->first('code') }}</div>
        @endif

        <div class="mb-6">
            <label class="block text-xs font-medium uppercase tracking-wide mb-1" for="code">
                Authentication Code
            </label>
            <input id="code" type="text" name="code" inputmode="numeric"
                maxlength="6" autofocus autocomplete="one-time-code"
                class="w-full border border-neutral-200 rounded px-3 py-2 text-sm text-center tracking-widest focus:outline-none focus:border-black">
        </div>

        <button type="submit"
            class="w-full bg-black text-white text-sm font-medium py-2 rounded hover:bg-neutral-800">
            Verify
        </button>
    </form>
</x-users::layouts.auth>
```

- [ ] **Step 8: Run full auth tests — no regression**

```bash
podman-compose run --rm app php artisan test tests/Modules/Users/
```

Expected: all tests PASS.

- [ ] **Step 9: Commit**

```bash
git add laravel/Modules/Users/app/Services/TotpService.php laravel/Modules/Users/app/Http/Middleware/TwoFactorMiddleware.php laravel/Modules/Users/resources/views/livewire/auth/two-factor-challenge.blade.php laravel/bootstrap/app.php laravel/tests/Modules/Users/TotpServiceTest.php
git commit -m "feat(users): TOTP 2FA — TotpService, challenge middleware, verify flow"
```

---

### Task 10: Invitation Flow

**Files:**
- Create: `laravel/Modules/Users/app/Services/InvitationService.php`
- Create: `laravel/Modules/Users/app/Notifications/UserInvitationNotification.php`
- Create: `laravel/Modules/Users/app/Http/Controllers/InvitationController.php`
- Create: `laravel/Modules/Users/resources/views/livewire/auth/invitation.blade.php`
- Create: `laravel/tests/Modules/Users/InvitationTest.php`

**Interfaces:**
- Produces:
  - `InvitationService::invite(string $email, string $role)` → User (is_active=false, role assigned, token created, notification sent)
  - `InvitationService::findUserByToken(string $token)` → User|null (null if expired >24h)
  - `InvitationService::complete(string $token, string $password)` → User|null (activates, deletes token)

- [ ] **Step 1: Write failing test**

Create `laravel/tests/Modules/Users/InvitationTest.php`:

```php
<?php

namespace Tests\Modules\Users;

use App\Models\User;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Facades\Notification;
use Modules\Users\Database\Seeders\RolesAndPermissionsSeeder;
use Modules\Users\Notifications\UserInvitationNotification;
use Modules\Users\Services\InvitationService;
use Tests\TestCase;

class InvitationTest extends TestCase
{
    use RefreshDatabase;

    private InvitationService $service;

    protected function setUp(): void
    {
        parent::setUp();
        $this->seed(RolesAndPermissionsSeeder::class);
        $this->service = app(InvitationService::class);
    }

    public function test_invite_creates_inactive_user_with_role(): void
    {
        Notification::fake();

        $user = $this->service->invite('new@odin.test', 'Editor');

        $this->assertDatabaseHas('users', ['email' => 'new@odin.test', 'is_active' => false]);
        $this->assertTrue($user->hasRole('Editor'));
    }

    public function test_invite_sends_invitation_notification(): void
    {
        Notification::fake();

        $user = $this->service->invite('new@odin.test', 'Editor');

        Notification::assertSentTo($user, UserInvitationNotification::class);
    }

    public function test_invite_stores_token_in_password_reset_tokens(): void
    {
        Notification::fake();

        $this->service->invite('new@odin.test', 'Editor');

        $this->assertDatabaseHas('password_reset_tokens', ['email' => 'new@odin.test']);
    }

    public function test_complete_activates_user_and_deletes_token(): void
    {
        Notification::fake();

        $this->service->invite('new@odin.test', 'Editor');

        $token = \DB::table('password_reset_tokens')
            ->where('email', 'new@odin.test')
            ->value('token');

        $user = $this->service->complete($token, 'newpassword123');

        $this->assertNotNull($user);
        $this->assertTrue($user->is_active);
        $this->assertDatabaseMissing('password_reset_tokens', ['email' => 'new@odin.test']);
    }

    public function test_invitation_page_renders(): void
    {
        Notification::fake();

        $this->service->invite('new@odin.test', 'Editor');

        $token = \DB::table('password_reset_tokens')
            ->where('email', 'new@odin.test')
            ->value('token');

        $this->get("/invitation/{$token}")->assertOk();
    }

    public function test_expired_token_returns_404(): void
    {
        $this->get('/invitation/invalid-token-xyz')->assertNotFound();
    }
}
```

- [ ] **Step 2: Run — verify fail**

```bash
podman-compose run --rm app php artisan test tests/Modules/Users/InvitationTest.php
```

Expected: FAIL — `InvitationService` not found.

- [ ] **Step 3: Create UserInvitationNotification**

Create `laravel/Modules/Users/app/Notifications/UserInvitationNotification.php`:

```php
<?php

namespace Modules\Users\Notifications;

use Illuminate\Notifications\Messages\MailMessage;
use Illuminate\Notifications\Notification;

class UserInvitationNotification extends Notification
{
    public function __construct(private readonly string $token) {}

    public function via(object $notifiable): array
    {
        return ['mail'];
    }

    public function toMail(object $notifiable): MailMessage
    {
        return (new MailMessage)
            ->subject('You have been invited to ODIN')
            ->greeting('Hello!')
            ->line('You have been invited to access ODIN.')
            ->action('Set your password', route('invitation.show', ['token' => $this->token]))
            ->line('This link expires in 24 hours.')
            ->line('If you did not expect this invitation, ignore this email.');
    }
}
```

- [ ] **Step 4: Create InvitationService**

Create `laravel/Modules/Users/app/Services/InvitationService.php`:

```php
<?php

namespace Modules\Users\Services;

use App\Models\User;
use Illuminate\Support\Facades\DB;
use Illuminate\Support\Str;
use Modules\Users\Notifications\UserInvitationNotification;

class InvitationService
{
    public function invite(string $email, string $role): User
    {
        $user = User::firstOrCreate(
            ['email' => $email],
            [
                'name'      => explode('@', $email)[0],
                'lastname'  => '',
                'password'  => Str::random(40),
                'is_active' => false,
            ]
        );

        $user->syncRoles([$role]);

        $token = Str::random(64);

        DB::table('password_reset_tokens')->upsert(
            ['email' => $email, 'token' => $token, 'created_at' => now()],
            ['email'],
            ['token', 'created_at']
        );

        $user->notify(new UserInvitationNotification($token));

        return $user;
    }

    public function findUserByToken(string $token): ?User
    {
        $record = DB::table('password_reset_tokens')
            ->where('token', $token)
            ->where('created_at', '>=', now()->subHours(24))
            ->first();

        return $record ? User::where('email', $record->email)->first() : null;
    }

    public function complete(string $token, string $password): ?User
    {
        $user = $this->findUserByToken($token);

        if (!$user) {
            return null;
        }

        $user->update([
            'password'  => $password,
            'is_active' => true,
        ]);

        DB::table('password_reset_tokens')->where('email', $user->email)->delete();

        return $user;
    }
}
```

- [ ] **Step 5: Create InvitationController**

Create `laravel/Modules/Users/app/Http/Controllers/InvitationController.php`:

```php
<?php

namespace Modules\Users\Http\Controllers;

use App\Http\Controllers\Controller;
use Illuminate\Http\Request;
use Modules\Users\Services\InvitationService;

class InvitationController extends Controller
{
    public function __construct(private readonly InvitationService $service) {}

    public function show(string $token)
    {
        if (!$this->service->findUserByToken($token)) {
            abort(404, 'Invalid or expired invitation link.');
        }

        return view('users::livewire.auth.invitation', compact('token'));
    }

    public function store(Request $request, string $token)
    {
        $request->validate(['password' => 'required|min:8|confirmed']);

        $user = $this->service->complete($token, $request->password);

        if (!$user) {
            return back()->withErrors(['token' => 'Invalid or expired invitation link.']);
        }

        return redirect()->route('login')->with('status', 'Password set. You can now sign in.');
    }
}
```

- [ ] **Step 6: Create invitation view**

Create `laravel/Modules/Users/resources/views/livewire/auth/invitation.blade.php`:

```html
<x-users::layouts.auth>
    <p class="text-sm text-neutral-500 mb-6 text-center">Set your password to get started.</p>

    <form method="POST" action="{{ route('invitation.store', $token) }}">
        @csrf

        <div class="mb-4">
            <label class="block text-xs font-medium uppercase tracking-wide mb-1" for="password">Password</label>
            <input id="password" type="password" name="password" required minlength="8"
                class="w-full border border-neutral-200 rounded px-3 py-2 text-sm focus:outline-none focus:border-black">
            @error('password') <p class="text-xs text-red-500 mt-1">{{ $message }}</p> @enderror
        </div>

        <div class="mb-6">
            <label class="block text-xs font-medium uppercase tracking-wide mb-1" for="password_confirmation">Confirm Password</label>
            <input id="password_confirmation" type="password" name="password_confirmation" required
                class="w-full border border-neutral-200 rounded px-3 py-2 text-sm focus:outline-none focus:border-black">
        </div>

        <button type="submit"
            class="w-full bg-black text-white text-sm font-medium py-2 rounded hover:bg-neutral-800">
            Set Password
        </button>
    </form>
</x-users::layouts.auth>
```

- [ ] **Step 7: Run — verify pass**

```bash
podman-compose run --rm app php artisan test tests/Modules/Users/InvitationTest.php
```

Expected: 6 tests PASS.

- [ ] **Step 8: Commit**

```bash
git add laravel/Modules/Users/app/Services/InvitationService.php laravel/Modules/Users/app/Notifications/ laravel/Modules/Users/app/Http/Controllers/InvitationController.php laravel/Modules/Users/resources/views/livewire/auth/invitation.blade.php laravel/tests/Modules/Users/InvitationTest.php
git commit -m "feat(users): invitation flow — invite by email, set password, activate account"
```

---

### Task 11: User Management UI

**Files:**
- Create: `laravel/Modules/Users/app/Livewire/Users/UserList.php`
- Create: `laravel/Modules/Users/app/Livewire/Users/UserCreate.php`
- Create: `laravel/Modules/Users/app/Livewire/Users/UserEdit.php`
- Create: `laravel/Modules/Users/resources/views/livewire/users/user-list.blade.php`
- Create: `laravel/Modules/Users/resources/views/livewire/users/user-create.blade.php`
- Create: `laravel/Modules/Users/resources/views/livewire/users/user-edit.blade.php`
- Create: `laravel/tests/Modules/Users/UserManagementTest.php`

**Interfaces:**
- Consumes: `InvitationService::invite(string, string)` from Task 10; `User::with('roles')->paginate()`; `Role::pluck('name')`
- Produces:
  - `UserList`: search + paginated table of users with roles and status
  - `UserCreate`: form dispatches `user-created` event on success
  - `UserEdit`: updates name, lastname, role, is_active

- [ ] **Step 1: Write failing test**

Create `laravel/tests/Modules/Users/UserManagementTest.php`:

```php
<?php

namespace Tests\Modules\Users;

use App\Models\User;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Facades\Notification;
use Livewire\Livewire;
use Modules\Users\Database\Seeders\RolesAndPermissionsSeeder;
use Modules\Users\Livewire\Users\UserCreate;
use Modules\Users\Livewire\Users\UserEdit;
use Modules\Users\Livewire\Users\UserList;
use Modules\Users\Notifications\UserInvitationNotification;
use Tests\TestCase;

class UserManagementTest extends TestCase
{
    use RefreshDatabase;

    protected function setUp(): void
    {
        parent::setUp();
        $this->seed(RolesAndPermissionsSeeder::class);
    }

    public function test_users_index_requires_auth(): void
    {
        $this->get('/users')->assertRedirect('/login');
    }

    public function test_user_list_shows_users(): void
    {
        $admin = User::factory()->create();
        $admin->assignRole('SuperAdmin');

        Livewire::actingAs($admin)
            ->test(UserList::class)
            ->assertSee($admin->email);
    }

    public function test_user_create_invites_user(): void
    {
        Notification::fake();

        $admin = User::factory()->create();
        $admin->assignRole('SuperAdmin');

        Livewire::actingAs($admin)
            ->test(UserCreate::class)
            ->set('name', 'New')
            ->set('lastname', 'User')
            ->set('email', 'invited@odin.test')
            ->set('role', 'Editor')
            ->call('save')
            ->assertDispatched('user-created');

        $this->assertDatabaseHas('users', ['email' => 'invited@odin.test']);
        Notification::assertSentTo(
            User::where('email', 'invited@odin.test')->first(),
            UserInvitationNotification::class
        );
    }

    public function test_user_create_validates_required_fields(): void
    {
        $admin = User::factory()->create();
        $admin->assignRole('SuperAdmin');

        Livewire::actingAs($admin)
            ->test(UserCreate::class)
            ->set('email', 'not-an-email')
            ->call('save')
            ->assertHasErrors(['name', 'lastname', 'email', 'role']);
    }

    public function test_user_edit_updates_name_and_role(): void
    {
        $admin  = User::factory()->create();
        $target = User::factory()->create(['name' => 'Old']);
        $admin->assignRole('SuperAdmin');
        $target->assignRole('Editor');

        Livewire::actingAs($admin)
            ->test(UserEdit::class, ['user' => $target])
            ->set('name', 'Updated')
            ->set('role', 'Client')
            ->call('save');

        $this->assertEquals('Updated', $target->fresh()->name);
        $this->assertTrue($target->fresh()->hasRole('Client'));
    }
}
```

- [ ] **Step 2: Run — verify fail**

```bash
podman-compose run --rm app php artisan test tests/Modules/Users/UserManagementTest.php
```

Expected: FAIL — Livewire components not found.

- [ ] **Step 3: Create UserList component**

Create `laravel/Modules/Users/app/Livewire/Users/UserList.php`:

```php
<?php

namespace Modules\Users\Livewire\Users;

use App\Models\User;
use Livewire\Component;
use Livewire\WithPagination;

class UserList extends Component
{
    use WithPagination;

    public string $search = '';

    public function render()
    {
        $users = User::with('roles')
            ->when(
                $this->search,
                fn ($q) => $q->where('email', 'like', "%{$this->search}%")
                    ->orWhere('name', 'like', "%{$this->search}%")
            )
            ->paginate(20);

        return view('users::livewire.users.user-list', compact('users'))
            ->layout('users::layouts.app');
    }
}
```

- [ ] **Step 4: Create UserCreate component**

Create `laravel/Modules/Users/app/Livewire/Users/UserCreate.php`:

```php
<?php

namespace Modules\Users\Livewire\Users;

use Livewire\Attributes\Validate;
use Livewire\Component;
use Modules\Users\Services\InvitationService;
use Spatie\Permission\Models\Role;

class UserCreate extends Component
{
    #[Validate('required|min:2|max:100')]
    public string $name = '';

    #[Validate('required|min:2|max:100')]
    public string $lastname = '';

    #[Validate('required|email|unique:users,email')]
    public string $email = '';

    #[Validate('required|exists:roles,name')]
    public string $role = '';

    public function save(InvitationService $service): void
    {
        $this->validate();
        $service->invite($this->email, $this->role);
        $this->dispatch('user-created');
        $this->reset();
        session()->flash('status', "Invitation sent to {$this->email}");
    }

    public function render()
    {
        return view('users::livewire.users.user-create', [
            'roles' => Role::pluck('name'),
        ])->layout('users::layouts.app');
    }
}
```

- [ ] **Step 5: Create UserEdit component**

Create `laravel/Modules/Users/app/Livewire/Users/UserEdit.php`:

```php
<?php

namespace Modules\Users\Livewire\Users;

use App\Models\User;
use Livewire\Attributes\Validate;
use Livewire\Component;
use Spatie\Permission\Models\Role;

class UserEdit extends Component
{
    public User $user;

    #[Validate('required|min:2|max:100')]
    public string $name = '';

    #[Validate('required|min:2|max:100')]
    public string $lastname = '';

    #[Validate('required|exists:roles,name')]
    public string $role = '';

    public bool $is_active = true;

    public function mount(User $user): void
    {
        $this->user      = $user;
        $this->name      = $user->name;
        $this->lastname  = $user->lastname;
        $this->role      = $user->roles->first()?->name ?? '';
        $this->is_active = $user->is_active;
    }

    public function save(): void
    {
        $this->validate();

        $this->user->update([
            'name'      => $this->name,
            'lastname'  => $this->lastname,
            'is_active' => $this->is_active,
        ]);

        $this->user->syncRoles([$this->role]);
        session()->flash('status', 'User updated.');
    }

    public function render()
    {
        return view('users::livewire.users.user-edit', [
            'roles' => Role::pluck('name'),
        ])->layout('users::layouts.app');
    }
}
```

- [ ] **Step 6: Create user-list view**

Create `laravel/Modules/Users/resources/views/livewire/users/user-list.blade.php`:

```html
<div>
    <div class="flex items-center justify-between mb-6">
        <h1 class="text-2xl font-semibold">Users</h1>
        <a href="{{ route('users.create') }}"
            class="bg-black text-white text-sm font-medium px-4 py-2 rounded hover:bg-neutral-800">
            Invite user
        </a>
    </div>

    <input wire:model.live.debounce.300ms="search" type="text"
        placeholder="Search by name or email…"
        class="w-full border border-neutral-200 rounded px-3 py-2 text-sm mb-4 focus:outline-none focus:border-black">

    <table class="w-full text-sm">
        <thead>
            <tr class="border-b border-neutral-100 text-xs uppercase tracking-wide text-neutral-500">
                <th class="text-left py-3 pr-4">Name</th>
                <th class="text-left py-3 pr-4">Email</th>
                <th class="text-left py-3 pr-4">Role</th>
                <th class="text-left py-3">Status</th>
                <th class="py-3"></th>
            </tr>
        </thead>
        <tbody>
            @foreach ($users as $user)
            <tr class="border-b border-neutral-50 hover:bg-neutral-50">
                <td class="py-3 pr-4 font-medium">{{ $user->name }} {{ $user->lastname }}</td>
                <td class="py-3 pr-4 text-neutral-500">{{ $user->email }}</td>
                <td class="py-3 pr-4">{{ $user->roles->pluck('name')->join(', ') ?: '—' }}</td>
                <td class="py-3">
                    @if ($user->is_active)
                        <span class="border border-neutral-300 text-xs px-2 py-0.5 rounded">Active</span>
                    @else
                        <span class="border border-neutral-200 text-neutral-400 text-xs px-2 py-0.5 rounded">Inactive</span>
                    @endif
                </td>
                <td class="py-3 text-right">
                    <a href="{{ route('users.edit', $user) }}" class="text-xs text-neutral-500 hover:text-black">Edit</a>
                </td>
            </tr>
            @endforeach
        </tbody>
    </table>

    <div class="mt-4">{{ $users->links() }}</div>
</div>
```

- [ ] **Step 7: Create user-create view**

Create `laravel/Modules/Users/resources/views/livewire/users/user-create.blade.php`:

```html
<div class="max-w-lg">
    <h1 class="text-2xl font-semibold mb-6">Invite User</h1>

    @if (session('status'))
        <div class="mb-4 text-sm text-green-600">{{ session('status') }}</div>
    @endif

    <div class="mb-4">
        <label class="block text-xs font-medium uppercase tracking-wide mb-1">First Name</label>
        <input wire:model="name" type="text"
            class="w-full border border-neutral-200 rounded px-3 py-2 text-sm focus:outline-none focus:border-black">
        @error('name') <p class="text-xs text-red-500 mt-1">{{ $message }}</p> @enderror
    </div>

    <div class="mb-4">
        <label class="block text-xs font-medium uppercase tracking-wide mb-1">Last Name</label>
        <input wire:model="lastname" type="text"
            class="w-full border border-neutral-200 rounded px-3 py-2 text-sm focus:outline-none focus:border-black">
        @error('lastname') <p class="text-xs text-red-500 mt-1">{{ $message }}</p> @enderror
    </div>

    <div class="mb-4">
        <label class="block text-xs font-medium uppercase tracking-wide mb-1">Email</label>
        <input wire:model="email" type="email"
            class="w-full border border-neutral-200 rounded px-3 py-2 text-sm focus:outline-none focus:border-black">
        @error('email') <p class="text-xs text-red-500 mt-1">{{ $message }}</p> @enderror
    </div>

    <div class="mb-6">
        <label class="block text-xs font-medium uppercase tracking-wide mb-1">Role</label>
        <select wire:model="role"
            class="w-full border border-neutral-200 rounded px-3 py-2 text-sm focus:outline-none focus:border-black">
            <option value="">Select role…</option>
            @foreach ($roles as $roleName)
                <option value="{{ $roleName }}">{{ $roleName }}</option>
            @endforeach
        </select>
        @error('role') <p class="text-xs text-red-500 mt-1">{{ $message }}</p> @enderror
    </div>

    <button wire:click="save"
        class="bg-black text-white text-sm font-medium px-6 py-2 rounded hover:bg-neutral-800">
        Send Invitation
    </button>
</div>
```

- [ ] **Step 8: Create user-edit view**

Create `laravel/Modules/Users/resources/views/livewire/users/user-edit.blade.php`:

```html
<div class="max-w-lg">
    <h1 class="text-2xl font-semibold mb-6">Edit User</h1>

    @if (session('status'))
        <div class="mb-4 text-sm text-green-600">{{ session('status') }}</div>
    @endif

    <div class="mb-4">
        <label class="block text-xs font-medium uppercase tracking-wide mb-1">First Name</label>
        <input wire:model="name" type="text"
            class="w-full border border-neutral-200 rounded px-3 py-2 text-sm focus:outline-none focus:border-black">
        @error('name') <p class="text-xs text-red-500 mt-1">{{ $message }}</p> @enderror
    </div>

    <div class="mb-4">
        <label class="block text-xs font-medium uppercase tracking-wide mb-1">Last Name</label>
        <input wire:model="lastname" type="text"
            class="w-full border border-neutral-200 rounded px-3 py-2 text-sm focus:outline-none focus:border-black">
        @error('lastname') <p class="text-xs text-red-500 mt-1">{{ $message }}</p> @enderror
    </div>

    <div class="mb-4">
        <label class="block text-xs font-medium uppercase tracking-wide mb-1">Role</label>
        <select wire:model="role"
            class="w-full border border-neutral-200 rounded px-3 py-2 text-sm focus:outline-none focus:border-black">
            @foreach ($roles as $roleName)
                <option value="{{ $roleName }}" @selected($roleName === $role)>{{ $roleName }}</option>
            @endforeach
        </select>
        @error('role') <p class="text-xs text-red-500 mt-1">{{ $message }}</p> @enderror
    </div>

    <div class="mb-6 flex items-center gap-3">
        <input wire:model="is_active" id="is_active" type="checkbox" class="rounded border-neutral-300">
        <label for="is_active" class="text-sm">Active</label>
    </div>

    <button wire:click="save"
        class="bg-black text-white text-sm font-medium px-6 py-2 rounded hover:bg-neutral-800">
        Save Changes
    </button>
</div>
```

- [ ] **Step 9: Run — verify pass**

```bash
podman-compose run --rm app php artisan test tests/Modules/Users/UserManagementTest.php
```

Expected: 5 tests PASS.

- [ ] **Step 10: Run full test suite**

```bash
podman-compose run --rm app php artisan test
```

Expected: all tests PASS, no regressions.

- [ ] **Step 11: Commit**

```bash
git add laravel/Modules/Users/app/Livewire/ laravel/Modules/Users/resources/views/livewire/users/ laravel/tests/Modules/Users/UserManagementTest.php
git commit -m "feat(users): user management UI — list with search, invite form, edit with role assignment"
```

---

## Self-Review

**Spec coverage:**

| Requirement (from spec) | Task |
|------------------------|------|
| `users` table — lastname, is_active, otp_config jsonb, meta jsonb | Task 4 |
| Spatie many-to-many roles (no role_id FK) | Task 5 (HasRoles), Task 6 |
| `acl_module_overrides` table + model | Task 4, Task 5 |
| `request_logs` UUID PK + async queue write | Task 4, Task 7 |
| `spatie/laravel-activitylog` on User | Task 5 (`LogsActivity`) |
| `password_reset_tokens` for invitations | Task 10 |
| TOTP via `pragmarx/google2fa-laravel` | Task 9 |
| 8 backup codes | Task 9 `TotpService::generateBackupCodes()` |
| 2FA non-mandatory + persistent banner | Task 8 (app layout banner) |
| Admin-only user creation via invitation | Task 10 + Task 11 |
| Base roles: SuperAdmin, Editor, Client, Limited | Task 6 |
| Request log written async (Redis queue) | Task 7 |
| Redis for queue + session + cache | Task 1 |

**Placeholder scan:** None. All steps have exact code or exact commands.

**Type consistency:**
- `InvitationService::invite(string $email, string $role)` — defined Task 10 Step 4, used in Task 11 Step 4 ✅
- `WriteRequestLog` constructor `public readonly array $data` — matches `Queue::assertPushed` check in test ✅
- `RequestLog::create([...])` — model `$fillable` includes all dispatched keys (`id`, `user_id`, `method`, `path`, `status_code`, `duration_ms`, `ip_address`, `created_at`) ✅
- `TotpService::enable(User, string, array)` — defined Task 9 Step 3, used in Task 9 test ✅
- `AclModuleOverride::isGranted(int, string, string)` — defined Task 5 Step 6, signature consistent ✅
