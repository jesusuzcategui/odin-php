# ODIN PHP
> Personal ERP and business management platform.

Built with Laravel, Livewire, and PostgreSQL.

## Objective

A web platform to manage my personal business operations. Covers email, calendar, project management, client relations, and billing — all in one place.

## Access Control System

The platform uses a Joomla-style ACL: roles inherit permissions from parent roles and can override them per module. This allows fine-grained control without duplicating role definitions.

### Base Roles

- **SuperAdmin** — Full system access, including user and role management.
- **Editor** — Can write and soft-delete data within assigned modules.
- **Client** — External user (business client). Can only access their own projects, contracts, and billing information.
- **Limited** — Internal user with read-only or restricted access to specific modules.

Custom roles can be created inheriting from any base role, with per-module permission overrides.

---

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Backend | Laravel 13 (PHP 8.4) |
| Frontend | Livewire 3 + Alpine.js + Tailwind CSS v4 |
| Database | PostgreSQL 17 |
| Auth & ACL | Spatie Laravel Permission |
| Architecture | Modular monolith (`nwidart/laravel-modules`) |
| PDF Generation | `spatie/laravel-pdf` |
| Dev environment | Podman Compose |
| Production | Docker Compose + Coolify |

---

## Documentation

- [Database Schema](docs/SCHEMA.md)

---

## Architecture

Modular monolith using `nwidart/laravel-modules`. Each ERP module is self-contained with its own routes, controllers, Livewire components, models, services, and migrations.

```
Modules/
├── Users/
│   ├── Http/Controllers/
│   ├── Livewire/
│   ├── Models/
│   ├── Services/
│   ├── database/migrations/
│   └── routes/
├── Mail/
├── Calendar/
├── Projects/
└── Billing/
```

### Layer rules

- **Controllers / Livewire** — HTTP layer only. No business logic.
- **Services** — All business logic lives here.
- **Models** — Eloquent only. No logic beyond relationships and scopes.
- Modules communicate through Service classes, never by importing another module's internals directly.

---

## Frontend Design

Inspired by Twenty CRM: minimal, monochrome, data-dense without visual noise.

### Branding

- **Logo:** Geometric mark (two vertical bars + square bracket form). Black on white / white on black.
- **Name:** ODIN

### Layout — Desktop

- **Sidebar:** Expandable vertical navigation (left).
  - Collapsed: icon-only, narrow rail.
  - Expanded: icon + label, wider panel.
  - Toggle persisted in user preferences.
- **Main area:** White content panel with section header + content grid.
- **Header bar:** Page title (left) + global search + notifications + primary action button (right).

### Layout — Mobile

- **No sidebar.** Replaced by a bottom navigation bar (app-style).
- Bottom bar shows 4–5 primary module icons.
- Secondary actions accessible via sheet/drawer from bottom.
- Header simplified: logo + notifications only.

### PWA

The app is installable as a Progressive Web App on mobile and desktop.

- Web App Manifest (`manifest.json`) with app name, icons, theme color, display mode `standalone`.
- Service Worker for offline shell (navigation cached, data requests network-first).
- iOS/Android home screen install + desktop browser install via browser prompt.
- Splash screen and status bar styled to match the monochrome palette.

### Color Palette

| Token | Value | Usage |
|-------|-------|-------|
| `primary` | `#000000` | Buttons, active states, headings |
| `secondary` | `#FFFFFF` | Backgrounds, inverted text |
| `neutral-*` | Gray scale | Borders, muted text, hover states |
| `danger` | `#EF4444` (red-500) | Destructive actions only |

No accent colors. Hierarchy communicated through weight and spacing, not color.

### Typography

Font: **Satoshi** (via [Fontshare](https://www.fontshare.com/fonts/satoshi)) — loaded via CSS `@import`.

| Role | Size | Weight |
|------|------|--------|
| Headline | `text-2xl` | `font-semibold` |
| Body | `text-sm` | `font-normal` |
| Label | `text-xs` | `font-medium` uppercase tracking-wide |

### Icons

**Lucide** (`lucide` package). No custom SVGs unless unavoidable.

### Component Architecture — Atomic Design

Maps to Blade + Livewire:

```
resources/views/components/        ← Blade (Atoms + Molecules)
├── ui/
│   ├── button.blade.php           # Primary, Secondary, Outlined, Inverted variants
│   ├── badge.blade.php            # Status badges (outlined style)
│   ├── input.blade.php
│   ├── icon.blade.php             # Lucide wrapper
│   └── avatar.blade.php
├── card/
│   ├── stat.blade.php             # KPI card (value + label + trend)
│   └── alert.blade.php           # Alert/notification card
└── table/
    ├── table.blade.php
    ├── row.blade.php
    └── cell.blade.php

Modules/*/resources/views/
└── livewire/                      ← Livewire (Organisms + Pages)
    ├── dashboard.blade.php
    ├── index.blade.php
    └── ...
```

**Rule:** Atoms and Molecules are stateless Blade components. State lives in Livewire Organisms only.

### Design Tokens in Tailwind

```js
// tailwind.config.js
theme: {
  extend: {
    fontFamily: {
      sans: ['Satoshi', 'sans-serif'],
    },
    colors: {
      primary: '#000000',
      secondary: '#FFFFFF',
    }
  }
}
```

---

## Roadmap

### Module: Users & Access Control

Manage users, roles, and permissions.

- Create and assign roles with inherited permissions
- Override permissions per module per role
- Audit log of permission changes

### Module: Mail

Connect to external email accounts via IMAP/SMTP (hosted on personal VPS).

- **Compose:** WYSIWYG editor, file attachments
- **Inbox:** List and read emails from configured accounts
- **Management:** Archive, delete, and organize emails per account
- Each user manages only their own configured accounts (isolated access)

### Module: Calendar

Connect to external calendar servers (CalDAV).

- View, create, and manage events
- Jitsi integration for video meeting links on events
- Exposed API with per-user API keys for external integrations

### Module: Projects

Central hub for project and task management, similar to Asana.

**Submodule: Clients**

Manage business clients and their associated documents.

- Client profile (contact info, notes)
- Contracts (upload, status tracking)
- Budgets and invoices (PDF generation, payment status: pending / paid / overdue)

**Submodule: Projects**

- Title, scope, sprint planning, execution dates
- Kanban board with list view toggle
- Visibility control (public within org / private / client-accessible)

**Tickets (Tasks)**

- Title, description
- Created by, assigned to
- Created date, due date
- Time tracking with timer
- Comments thread

**Comments**

- Author, created date, updated date
- Rich text description

Access to tickets and project details is permission-based. Clients can view projects and tickets they have been explicitly granted access to.

### Module: Billing

- Create and manage invoices and budget proposals
- PDF generation (`spatie/laravel-pdf`)
- Payment status tracking (pending / paid / overdue)
- Client-facing read access to their own invoices

> Payment gateway (Stripe / Mercado Pago) to be added in a later phase if needed.

---

## Future Modules

- **Nextcloud integration** — File storage and sharing
- **OnlyOffice integration** — Document editing
- **Live Chat** — Real-time messaging between users and clients
- **Flow Diagram Builder** — Visual workflow and process diagrams

---

## PWA Roadmap

| Phase | Task |
|-------|------|
| 1 | `manifest.json` — name, icons (192/512px), `display: standalone`, theme `#000000` |
| 2 | Service Worker — cache app shell (layout, fonts, icons), network-first for data |
| 3 | Install prompt — intercept `beforeinstallprompt`, show custom install button in UI |
| 4 | Mobile bottom nav — responsive layout swap (sidebar → bottom bar) via Tailwind breakpoints |
| 5 | Offline page — branded fallback when network unavailable |
| 6 | Push notifications — Laravel + web-push for alerts and reminders |
