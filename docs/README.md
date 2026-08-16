# Cloth Web — Project Documentation

## Purpose

This is the canonical entry point for all project documentation. A
developer (or AI assistant) arriving at this project for the first
time should start here, then follow the links to whichever document
covers their task.

## Overview

Cloth Web is a single-vendor clothing eCommerce website built with
Laravel. For the full project description, business model, audience,
scope, and goals, see
[`.ai/skills/project-context.md`](../.ai/skills/project-context.md).

## Current Stage

**Greenfield — Documentation Phase.** Laravel has been initialized;
no feature code exists yet. Documentation is being bootstrapped
before implementation begins.

---

## Repository Structure

```text
Cloth_web/
├── .ai/                    ← AI Engineering Framework (skills, templates)
│   ├── README.md           ← framework entry point
│   ├── skills/             ← standing conventions (8 skills)
│   └── templates/          ← reusable prompt templates
├── app/                    ← Laravel application code
│   ├── Http/
│   ├── Models/
│   └── Providers/
├── bootstrap/
├── config/
├── database/               ← migrations, factories, seeders
├── docs/                   ← project documentation (this folder)
├── public/
├── resources/
│   ├── css/
│   ├── js/
│   └── views/              ← Blade templates
├── routes/
├── storage/
├── tests/
├── composer.json
├── package.json
├── vite.config.js
└── README.md               ← repo root README
```

---

## Technology Stack

Detected from the repository on 2026-07-26:

| Component | Version / Value | Source |
|---|---|---|
| PHP | ^8.2 (runtime: 8.2.12) | `composer.json` (`require.php`), `php --version` |
| Laravel | ^12.0 (runtime: 12.64.0) | `composer.json` (`require.laravel/framework`), `php artisan --version` |
| Frontend | Blade templates | `resources/views/` |
| CSS | Tailwind CSS ^4.0.0 | `package.json` (`devDependencies.tailwindcss`) |
| Build tool | Vite ^7.0.7 | `package.json` (`devDependencies.vite`) |
| Vite plugin | laravel-vite-plugin ^2.0.0 | `package.json` |
| Tailwind plugin | @tailwindcss/vite ^4.0.0 | `package.json` |
| Database (target) | MySQL | Confirmed by owner (see `project-context.md`) |
| Database (current) | MySQL | `.env` (`DB_CONNECTION=mysql`, `DB_DATABASE=cloth_web`) |
| Session driver | database | `.env` (`SESSION_DRIVER=database`) |
| Queue driver | database | `.env` (`QUEUE_CONNECTION=database`) |
| Cache driver | database | `.env` (`CACHE_STORE=database`) |
| Filesystem | local | `.env` (`FILESYSTEM_DISK=local`) |
| Testing | PHPUnit ^11.5.50 | `composer.json` (`require-dev`) |
| Linting | Laravel Pint ^1.24 | `composer.json` (`require-dev`) |
| Authentication | *Pending Decision* | — |
| Payment gateway | *Pending Decision* | — |
| Admin dashboard | *Pending Decision* | — |

> **Note:** The database is currently configured as MySQL, matching the
> target architecture confirmed in `project-context.md`.

---

## Documentation Structure

```text
docs/
├── README.md                       ← this file (entry point, stack, structure)
├── 00-project-principles.md        ← engineering conventions
├── 01-project-overview.md          ← business overview
├── 02-requirements.md              ← functional & non-functional requirements
├── 03-system-architecture.md       ← system architecture (owned by architecture skill)
├── 04-database-design.md           ← database design (owned by database skill)
├── 05-ui-design.md                 ← UI design system and specifications (owned by ui-design skill)
├── 06-implementation-plan.md       ← execution roadmap (owned by documentation skill)
└── adr/                            ← Architecture Decision Records
    ├── 0001-laravel-monolith.md
    ├── 0002-mvc-and-service-layer.md
    ├── 0003-server-rendered-with-progressive-enhancement.md
    ├── 0004-redis-infrastructure.md
    └── 0005-mysql-persisted-cart.md
```

Documents marked **[PLANNED]** do not yet exist. They will be created
during the Documentation and Architecture milestones, following the
order specified in the `documentation` skill.

### Document Numbering Convention

- All documents under `docs/` use sequential two-digit numbering:
  `0N-kebab-case-title.md`.
- No gaps or duplicates in numbering.
- New documents receive the next sequential number.
- ADRs use their own sequential numbering under `docs/adr/`:
  `000N-short-title.md`.

### Future Documents

Additional documents will be added as the project matures:

- `06-deployment.md` — once a deployment target is chosen
- `07-testing-strategy.md` — test conventions and coverage
- `08-third-party-integrations.md` — payment, mail, storage providers
- `09-api-reference.md` — once endpoints are stable

Each new document is registered in this index when created.

---

## Documentation Ownership

| Document | Owning Skill |
|---|---|
| `docs/README.md` | `documentation` |
| `docs/00-project-principles.md` | `documentation` |
| `docs/01-project-overview.md` | `documentation` |
| `docs/02-requirements.md` | `documentation` |
| `docs/03-system-architecture.md` | `architecture` |
| `docs/04-database-design.md` | `database` |
| `docs/05-ui-design.md` | `ui-design` |
| `docs/06-implementation-plan.md` | `documentation` |
| `docs/adr/*` | `architecture` |
| `.ai/skills/project-context.md` | `project-context` |

Each document has exactly one owning skill. To modify a document,
follow the conventions of its owning skill.

---

## Single Source of Truth Policy

- Every piece of information is recorded in exactly one document.
- Other documents link to the owning document rather than restating
  the information.
- When documentation and code disagree, treat that as a bug to
  reconcile — not a reason to trust one over the other by default.

| Information | Owned By |
|---|---|
| Project identity, scope, audience, goals | `project-context.md` |
| Technology stack (canonical versions) | `docs/README.md` (this file) |
| Engineering conventions | `docs/00-project-principles.md` |
| Business overview and timeline | `docs/01-project-overview.md` |
| Requirements (functional, non-functional) | `docs/02-requirements.md` |
| System architecture | `docs/03-system-architecture.md` |
| Database design | `docs/04-database-design.md` |
| UI design system and specifications | `docs/05-ui-design.md` |
| Implementation plan and roadmap | `docs/06-implementation-plan.md` |
| Architecture decisions | `docs/adr/` |
| Business rules | `project-context.md` |

---

## Documentation Workflow

Every document in `docs/` follows the Universal Document Template
defined in the `documentation` skill:

```text
# <Title>

## Purpose
## Overview
## Details
## Notes
## Future Enhancements
## Revision History
```

Exceptions: this README (which uses its own structure) and ADRs
(which use the template defined in the `architecture` skill).

### How to Update Documentation

1. Identify which document owns the information being changed
   (see Documentation Ownership table above).
2. Read the owning skill's Maintenance Mode triggers.
3. Make the update within the existing document — do not create a new
   file unless the responsibility is genuinely distinct.
4. Add a row to the document's Revision History table.
5. If the change affects multiple documents, update all of them in the
   same pass.

---

## AI Engineering Framework

This project uses an AI Engineering Framework to guide AI-assisted
development. The framework lives in `.ai/` and provides:

- **Skills** — standing conventions for architecture, database,
  Laravel code, security, UI design, and documentation.
- **Templates** — reusable prompt templates for recurring tasks.

Entry point: [`.ai/README.md`](../.ai/README.md)

Project context: [`.ai/skills/project-context.md`](../.ai/skills/project-context.md)

---

## Revision History

| Date | Change | Reason |
|---|---|---|
| 2026-07-26 | Initial creation | Documentation bootstrap — Phase 1 |
| 2026-08-15 | Synchronize DB state | Update current database from SQLite to MySQL to match `.env` |
| 2026-08-15 | Register ADRs | Document index updated with ADRs 0001-0005 |
| 2026-08-15 | Database Design | Document index updated to reflect completion of 04-database-design.md |
| 2026-08-16 | UI Design | Document index updated to reflect completion of 05-ui-design.md |
| 2026-08-16 | Implementation Plan | Document index updated with 06-implementation-plan.md |
