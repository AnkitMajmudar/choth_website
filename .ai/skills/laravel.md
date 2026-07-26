---
name: laravel
description: >
  Use this skill for any Laravel code generation or review — controllers,
  services, repositories, form requests, API resources, policies, events,
  listeners, jobs/queues, observers, notifications, mail, helpers, traits,
  or naming conventions. Trigger whenever the user asks to build or modify
  a Laravel feature, not just when they say "Laravel" explicitly. Read
  `project-context` first for the detected Laravel/PHP version and
  `00-project-principles.md` for the project's non-negotiable rules — this
  skill fills in the Laravel-specific detail underneath those.
---

# Laravel Conventions Skill

## Before writing any code

Confirm the detected Laravel and PHP version (see `documentation` skill's
Stack Detection, or `project-context`) and follow *that* version's
conventions — don't assume the newest Laravel syntax if the repo is on an
older LTS. If a convention below has changed across versions, use the one
that matches the detected version.

---

## Layered Architecture

Standard flow: `Route → Controller → Form Request (validation) → Service (business logic) → Repository (only where it earns its keep) → Model → Database`.

- **Controllers stay thin.** A controller method should read like a table of contents: validate, delegate to a service, return a response. No business logic, no direct query building beyond trivial lookups.
- **Services hold business logic.** One service class per bounded concern (e.g. `OrderService`, `InventoryService`), not one giant `AppService`.
- **Repositories are optional, not default.** Only introduce a repository when there's a real reason (swappable data sources, complex query reuse across services) — don't wrap every model in a repository reflexively; that's ceremony without benefit on a single-database Laravel app.
- **Form Requests** own validation and authorization-at-the-request-level (the `authorize()` method) — don't validate inline in the controller.
- **API Resources** (`JsonResource`) own response shaping — don't return raw models or ad hoc arrays from API endpoints.
- **Policies** own model-level authorization (`can I edit this order`) — call them via `$this->authorize()` or route middleware, not hand-rolled `if` checks scattered through controllers.

## Events, Queues, Jobs, Observers

- Use **Events + Listeners** for side effects that other parts of the app care about but the triggering code shouldn't need to know about (e.g. "order placed" → send confirmation email, decrement inventory).
- Use **Jobs/Queues** for anything slow or unreliable (emails, image processing, third-party API calls) — don't do this synchronously in the request cycle.
- Use **Observers** for model lifecycle hooks that are truly about that model's own data integrity (e.g. auto-generating a slug on `creating`) — not for business logic that belongs in a service.
- Use **Notifications** (not raw `Mail::send`) when a message might go out via multiple channels (mail, database, Slack, etc.), even if only email is used today.

## Naming Conventions

- Controllers: `PascalCase` + `Controller` suffix, singular resource name (`OrderController`, not `OrdersController`) unless the project has already established the plural form — stay consistent with what's already in the repo.
- Services: `PascalCase` + `Service` suffix.
- Form Requests: `PascalCase` + `Request` suffix, verb-first (`StoreOrderRequest`, `UpdateOrderRequest`).
- Resources: `PascalCase` + `Resource` suffix (`OrderResource`).
- Jobs: `PascalCase`, verb-first, no suffix required (`SendOrderConfirmation`).
- Events: past tense (`OrderPlaced`); Listeners: verb-first (`SendOrderConfirmationEmail`).
- Traits: adjective/capability-based, `able` suffix where it fits (`Sluggable`, `HasUuid`).
- Helpers: only introduce global helper functions when a static method on a clearly-named class won't do — prefer the class.

## Testing Conventions (brief — see a dedicated `testing` skill if/when one exists)

- Feature tests exercise the HTTP layer (routes, controllers, middleware, policies) end to end.
- Unit tests exercise a single class in isolation (typically a Service).
- Use factories, not hand-built arrays, for test data.
- Name tests by behavior, not by method (`it_rejects_negative_prices`, not `test_store_method`).

## Guardrails Specific to This Skill

- Don't introduce a new architectural pattern (a repository layer, a new queue driver, a service container binding pattern) without checking whether that's a decision the `architecture` skill should log as an ADR first.
- Don't assume a package (Filament, Livewire, Sanctum, etc.) is in use — detect it from `composer.json` first.
- Match whatever's already established in the repo over what this file prescribes, when the two conflict — this skill is a default for new code, not a mandate to refactor existing working code to match it.
