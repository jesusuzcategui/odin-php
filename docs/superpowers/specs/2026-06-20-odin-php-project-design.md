# ODIN PHP — Project Design Spec
Date: 2026-06-20

---

## 1. Overview

Personal ERP and business management platform. 30–40 users: internal collaborators + external clients.

---

## 2. Tech Stack

| Layer | Technology |
|-------|-----------|
| Backend | Laravel 13 (PHP 8.4) |
| Frontend | Livewire 3 + Alpine.js + Tailwind CSS v4 |
| Database | PostgreSQL 17 |
| Auth & ACL | Spatie Laravel Permission |
| Architecture | Modular monolith (`nwidart/laravel-modules`) |
| IMAP client | `webklex/laravel-imap` |
| CalDAV client | `sabre/dav` (PHP client) |
| CalDAV server | Radicale (on VPS) |
| PDF Generation | `spatie/laravel-pdf` |
| Audit log | `spatie/laravel-activitylog` |
| TOTP | `pragmarx/google2fa-laravel` + `bacon/bacon-qr-code` |
| Cache / Queue / Sessions | Redis |
| Queue monitoring | Laravel Horizon |
| Error tracking (dev) | Laravel Telescope |
| Error tracking (prod) | Sentry |
| Dev environment | Podman Compose |
| Production | Docker Compose + Coolify |

---

## 3. Architecture

Modular monolith. Each module is self-contained: routes, controllers, Livewire components, models, services, migrations.

**Layer rules:**
- Controllers / Livewire: HTTP layer only. No business logic.
- Services: All business logic lives here.
- Models: Eloquent only. Relationships and scopes.
- Inter-module communication: via Service classes only. Never import another module's internals directly.

---

## 4. MVP Scope

Modules in development order:

| Order | Module | Status |
|-------|--------|--------|
| 1 | `Users` | MVP |
| 2 | `Mail` | MVP |
| 3 | `Calendar` | MVP |
| — | `Projects` | Post-MVP |
| — | `Billing` | Post-MVP |

---

## 5. Module: Users

### 5.1 Access Control

- **Spatie Laravel Permission:** many-to-many roles. User can have multiple roles simultaneously.
- **`acl_module_overrides`:** Joomla-style per-module permission overrides per role.

**Base roles:**

| Role | MVP Access |
|------|-----------|
| `SuperAdmin` | Full access — users, roles, all modules |
| `Editor` | Own Mail accounts + own Calendar + shared calendars |
| `Client` | Calendar only — view booked appointment slots |
| `Limited` | Custom minimal access via `acl_module_overrides` |

### 5.2 User Registration & Onboarding

- Public `/register` route: **disabled**.
- Only SuperAdmin creates users.
- Invitation flow:
  1. Admin creates user (name, email, role)
  2. System sends invitation email with temporary link
  3. User clicks link → sets own password
  4. Uses Laravel native `password_reset_tokens` table (no custom table)

### 5.3 Two-Factor Auth (TOTP)

- Standard TOTP (RFC 6238) — compatible with Google Authenticator, Bitwarden, Authy, and any TOTP app
- **Not mandatory.** Persistent recommendation banner shown in dashboard until user activates 2FA.
- Config stored in `otp_config jsonb` column on `users` table
- Structure: `{ enabled: bool, secret: string, backup_codes: string[] }`

**Libraries:**
- `pragmarx/google2fa-laravel` — TOTP secret generation + code verification
- `bacon/bacon-qr-code` — QR code generation for setup

**Activation flow:**
1. User opens Settings → Security → Enable 2FA
2. ODIN generates TOTP secret → displays QR code
3. User scans QR with authenticator app
4. User enters first 6-digit code to confirm setup
5. ODIN stores secret in `otp_config.secret`, sets `otp_config.enabled = true`
6. Backup codes generated and shown once — user must save them

---

## 6. Module: Mail

### 6.1 Architecture

- IMAP/SMTP to external VPS mail server (not Gmail, not Outlook)
- Each user configures their own mail accounts
- Postgres = local cache of emails. IMAP server = source of truth.
- PHP library: `webklex/laravel-imap`
- SMTP: Laravel native mail driver

### 6.2 Sync Strategy

MVP: Laravel Scheduler polls IMAP every 5 minutes + manual "Sync now" button in UI.
No IMAP IDLE (real-time push) in MVP — too complex.

Sync flow:
```
Scheduler → Queue Job per account → webklex IMAP fetch → diff UIDs → INSERT new → UPDATE read/deleted flags
```

### 6.3 Spam Detection

Not implemented in ODIN. VPS mail server runs SpamAssassin.
ODIN syncs the `Spam`/`Junk` IMAP folder as `folder = 'Spam'`.
No extra column needed — folder name carries the signal.

### 6.4 Schema Changes vs Current SCHEMA.md

Add `folder` column to `mail_messages`:

| Column | Type | Notes |
|--------|------|-------|
| `folder` | `varchar(50) default 'INBOX'` | `INBOX`, `Sent`, `Drafts`, `Trash`, `Spam` |

### 6.5 Calendar Integration

- Email with `.ics` attachment → "Add to Calendar" button → `CalendarService::createFromICS()`
- Create calendar event with attendees → `MailService::sendInvite()` → sends `.ics` via SMTP

---

## 7. Module: Calendar

### 7.1 Architecture

**Radicale (VPS) + ODIN UI layer:**

| Component | Role |
|-----------|------|
| Radicale | CalDAV server — stores events. Phone/desktop sync natively via CalDAV. |
| `sabre/dav` PHP client | ODIN reads/writes to Radicale |
| ODIN | Rich UI, sharing management, REST API, Mail integration |

Radicale = dumb storage. ODIN = intelligent layer.

### 7.2 Features

- Multiple calendars per user (personal, work, etc.)
- Share calendars between ODIN users with permissions (view / edit)
- Events with full timezone support
- REST API for external integrations (website free/busy)
- Bidirectional Mail ↔ Calendar integration

### 7.3 Timezone Strategy

- All timestamps stored in UTC (`timestamptz` in Postgres)
- Carbon handles timezone conversion server-side
- iCal `VTIMEZONE` standard used in Radicale/CalDAV exchange
- Frontend converts UTC → user's local timezone for display

### 7.4 REST API

Versioned: `/api/v1/`

**Authentication:** API key in `Authorization: Bearer <key>` header.

**MVP endpoint:**
```
GET /api/v1/calendar/freebusy?from=2026-06-20&to=2026-06-27
Authorization: Bearer odin_live_xxxxxxxxxxxx
```

Returns JSON array of busy time blocks in UTC.

### 7.5 API Key Management

Users generate and manage API keys from ODIN Settings UI.

**Behavior:**
- Key shown **once** at creation — only SHA-256 hash stored
- Named keys ("Mi web personal")
- Scoped to specific endpoints
- Revocable (soft disable via `is_active`) or deletable
- Optional expiration date

**MVP scope:** `calendar:freebusy` only. Expands as more API endpoints are added.

### 7.6 New Schema Tables

#### `calendar_shares`

| Column | Type | Notes |
|--------|------|-------|
| `id` | `bigserial PK` | |
| `calendar_radicale_id` | `varchar(255)` | Radicale calendar identifier |
| `owner_id` | `bigint FK → users.id` | |
| `shared_with_id` | `bigint FK → users.id` | |
| `permission` | `varchar(10)` | `view`, `edit` |
| `created_at` | `timestamptz` | |
| `updated_at` | `timestamptz` | |

**Unique constraint:** `(calendar_radicale_id, shared_with_id)`

#### `api_keys`

| Column | Type | Notes |
|--------|------|-------|
| `id` | `bigserial PK` | |
| `user_id` | `bigint FK → users.id` | |
| `name` | `varchar(100)` | label for the key |
| `key_hash` | `varchar(255)` | SHA-256 hash — never store plain |
| `scopes` | `jsonb` | `["calendar:freebusy"]` |
| `last_used_at` | `timestamptz null` | |
| `expires_at` | `timestamptz null` | null = no expiration |
| `is_active` | `boolean default true` | |
| `created_at` | `timestamptz` | |
| `updated_at` | `timestamptz` | |

---

## 8. Observability & Cross-Cutting Concerns

### 8.1 Request Logging

Every HTTP request gets a UUID injected by middleware. Stored in `request_logs` for audit and debugging.

**Middleware behavior:**
- Generates `X-Request-ID` UUID
- Injects into response headers
- Logs to `request_logs` table asynchronously (via queue to avoid slowing requests)

#### `request_logs`

| Column | Type | Notes |
|--------|------|-------|
| `id` | `uuid PK` | the request ID itself |
| `user_id` | `bigint null FK → users.id` | null for unauthenticated |
| `method` | `varchar(10)` | GET, POST, etc. |
| `path` | `text` | request path |
| `status_code` | `smallint` | HTTP response code |
| `duration_ms` | `integer` | response time |
| `ip_address` | `inet` | client IP |
| `created_at` | `timestamptz` | |

### 8.2 Audit Log (Business Actions)

Who did what to which record. Uses `spatie/laravel-activitylog` — auto-generates `activity_log` table.

Logged automatically on: user created/updated/deleted, role assigned/revoked, permission override changed, API key created/revoked, calendar shared/unshared, mail account added/removed.

Each log entry links back to `request_logs.id` via `properties->request_id` for full traceability.

### 8.3 Queue & Cache

- **Redis:** sessions, cache, and all queues (Mail sync, request log writes, invite emails)
- **Laravel Horizon:** queue monitoring dashboard (worker status, failed jobs, throughput)

### 8.4 File Storage

Mail attachments and future uploads.

- **MVP:** Local disk (`storage/app/attachments`) — simple, no external dependency
- **Post-MVP:** MinIO (S3-compatible, self-hosted) for scalability

`storage_path` column on `mail_attachments` stores relative path — driver swap is transparent.

### 8.5 Search

- **MVP:** PostgreSQL full-text search (`tsvector` columns + GIN indexes) — zero extra infrastructure
- **Post-MVP:** Laravel Scout + Meilisearch if full-text search needs ranking or cross-module results

### 8.6 Rate Limiting

Laravel native Rate Limiter on all `/api/v1/` routes. Default: 60 requests/minute per API key.
Configurable per key via `api_keys.scopes` if needed.

### 8.7 System Notifications

Laravel Notifications with two channels:
- **Database** — in-app notification bell (unread count in header)
- **Email** — for critical events (new invite, 2FA enabled/disabled, API key created)

### 8.8 Health Check

```
GET /api/v1/health
```

Returns: DB connectivity, Redis connectivity, queue worker status. Used by Coolify for container health checks. No auth required.

### 8.9 Error Tracking

| Environment | Tool |
|-------------|------|
| Development | Laravel Telescope (local only, never in production) |
| Production | Sentry (exception tracking + performance) |

---

## 10. Frontend Design

Inspired by Twenty CRM: minimal, monochrome, data-dense.

### Layout — Desktop
- Sidebar: expandable rail (collapsed = icons only, expanded = icons + labels)
- Toggle persisted in user preferences
- Header: page title + global search + notifications + primary action

### Layout — Mobile
- Bottom navigation bar (4–5 primary icons)
- Secondary actions via bottom sheet/drawer

### PWA
- `manifest.json` + Service Worker (offline shell)
- Install prompt for mobile + desktop
- Status bar + splash screen in monochrome palette

### Typography
- Font: Satoshi (Fontshare)
- Icons: Lucide

### Color Palette
| Token | Value |
|-------|-------|
| `primary` | `#000000` |
| `secondary` | `#FFFFFF` |
| `neutral-*` | Gray scale |
| `danger` | `#EF4444` |

### Component Architecture (Atomic Design)
- Blade components = Atoms + Molecules (stateless)
- Livewire components = Organisms + Pages (stateful)

---

## 11. Infrastructure

| Service | Location |
|---------|----------|
| ODIN app | Coolify (Docker) |
| PostgreSQL 17 | Coolify (Docker) |
| Redis | Coolify (Docker) |
| Laravel Horizon | Coolify (Docker, same app container) |
| Mail server (IMAP/SMTP) | Personal VPS |
| Radicale (CalDAV) | Personal VPS |

---

## 12. Decisions Log

| Decision | Rationale |
|----------|-----------|
| Radicale as CalDAV storage | Phone/desktop sync from day 1, no custom protocol code |
| sabre/dav PHP client | Standard library, works with Radicale |
| Scheduler sync for Mail (5 min) | Simple, reliable. IMAP IDLE deferred post-MVP |
| Spam via IMAP folder | VPS already runs SpamAssassin, no re-implementation needed |
| Laravel `password_reset_tokens` for invitations | No custom table needed |
| TOTP via `pragmarx/google2fa-laravel` | RFC 6238 standard — works with all authenticator apps, no vendor lock-in |
| 2FA non-mandatory with recommendation banner | UX balance — push adoption without blocking access |
| API versioned at `/api/v1/` | Safe to evolve without breaking consumers |
| API keys SHA-256 hashed | Never expose raw key in storage |
| UTC everywhere + Carbon | Single source of timezone truth |
| Request ID via middleware | Every request traceable end-to-end |
| Request logs written async (queue) | No latency added to HTTP responses |
| `spatie/laravel-activitylog` | Zero boilerplate audit trail, same Spatie ecosystem |
| Redis for queues + cache + sessions | Single fast store, no separate services |
| PostgreSQL full-text search for MVP | Zero extra infrastructure vs Scout/Meilisearch |
| Local disk storage for MVP attachments | Simple, `storage_path` abstracts driver |
| Telescope dev only, Sentry prod | Telescope too verbose for production |
