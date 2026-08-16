# Project Principles

## Purpose

This document defines the non-negotiable engineering rules for the
Cloth Web project. Every piece of code, every architectural choice,
and every review decision is measured against these principles. A
developer (or AI assistant) joining the project should read this
after [`project-context.md`](../.ai/skills/project-context.md) and
[`docs/README.md`](README.md) — those two files establish *what* the
project is and what stack it runs on; this one establishes *how* it
should be built.

## Overview

The principles below are not aspirational — they describe how code
in this project is expected to look and behave starting now. They are
organized into seven areas: engineering philosophy, coding
conventions, architectural conventions, quality standards,
development workflow, git conventions, and documentation conventions.

Each principle traces to one of:

- a confirmed decision recorded in
  [`project-context.md`](../.ai/skills/project-context.md),
- a convention defined in the project's AI Engineering Framework
  skills (`laravel.md`, `architecture.md`, `security.md`,
  `ui-design.md`),
- or a standard convention of the detected framework version (see
  [`docs/README.md`](README.md) for the current stack).

No principle here was invented — each is sourced, and the source is
cited.

## Details

### Engineering Principles

These are the overarching values that everything else derives from.
When two approaches are both reasonable, these principles are the
tiebreaker.

**Thin controllers, rich services.** A controller method should read
like a table of contents: accept the request, delegate to a service,
return the response. Business logic — calculations, multi-step
workflows, conditional branching on domain rules — belongs in a
dedicated service class, not in the controller. This keeps
controllers short enough to review at a glance and makes business
logic independently testable without booting the HTTP layer.
*(Source: `laravel.md`)*

**Explicit over implicit.** Validation lives in Form Request classes,
not inline in controllers. Authorization lives in Policy classes, not
scattered `if` checks. Mass assignment is governed by explicit
`$fillable` arrays, never by an empty `$guarded`. When behavior is
visible in a named, dedicated class, it's discoverable by search,
testable in isolation, and reviewable without reading the caller.
*(Source: `laravel.md`, `security.md`)*

**Security by default, not by request.** CSRF protection, XSS
escaping, SQL injection prevention via parameter binding,
authorization checks, and rate limiting are applied to every piece of
code at the time it's written — they are not a follow-up pass, not a
nice-to-have, and not conditional on the feature seeming
"security-sensitive." A checkout form and a profile update form get
the same treatment.
*(Source: `security.md`)*

**Single responsibility per layer.** Each layer in the application
has one job: routes declare endpoints, controllers orchestrate, Form
Requests validate, services hold logic, repositories abstract data
access, models represent data, and the database stores it. Mixing
concerns — validation in controllers, business logic in models,
presentation logic in services — creates code that resists testing,
resists reading, and resists change.
*(Source: `architecture.md`, `laravel.md`)*

**Convention over invention.** Follow Laravel's established
conventions and the patterns already present in the repository before
creating new ones. A custom solution needs to justify itself against
the standard one — not the reverse. When the framework provides a
mechanism (notifications over raw mail, policies over inline auth
checks, form requests over manual validation), use it.
*(Source: `laravel.md`)*

**Documentation is a deliverable.** A feature is not finished when
the code works. It's finished when the documentation reflects what
was built — architecture docs updated, decisions recorded, schema
changes logged. Undocumented decisions become invisible to the next
session, the next developer, or the same developer in three months.
*(Source: `documentation.md`)*

**Data integrity at the database level.** Every foreign key
relationship is enforced by the database, not just by application
code. Every column used in WHERE clauses, JOINs, or ordering has an
index. Constraints (uniqueness, not-null, foreign keys) are the
database's job — the application validates for user experience, the
database enforces for correctness.
*(Source: `architecture.md`, standard Laravel convention)*

---

### Coding Conventions

These are the language- and framework-level style rules that govern
how code looks. For the detected framework version, see
[`docs/README.md`](README.md).

**Code style: PSR-12 via Laravel Pint.** Laravel Pint is already
installed (see `composer.json` `require-dev`). It enforces PSR-12
formatting automatically. Run Pint before committing. Disagreements
about style are settled by Pint's output, not by personal preference.

**Naming conventions** follow Laravel community standards. The goal
is that a developer can predict a class's filename and purpose from
its name alone:

| Artifact | Convention | Example |
|---|---|---|
| Controller | PascalCase, singular, `Controller` suffix | `OrderController` |
| Service | PascalCase, `Service` suffix | `OrderService` |
| Form Request | PascalCase, verb-first, `Request` suffix | `StoreOrderRequest` |
| API Resource | PascalCase, `Resource` suffix | `OrderResource` |
| Job | PascalCase, verb-first | `SendOrderConfirmation` |
| Event | Past tense | `OrderPlaced` |
| Listener | Verb-first | `SendOrderConfirmationEmail` |
| Policy | PascalCase, `Policy` suffix | `OrderPolicy` |
| Trait | Capability-based, `-able` where it fits | `Sluggable`, `HasUuid` |
| Observer | PascalCase, `Observer` suffix | `OrderObserver` |

*(Source: `laravel.md`)*

**Prefer class methods over global helpers.** Global helper functions
are a last resort. A static or instance method on a clearly-named
class is searchable, autoloadable, and testable in ways a global
function is not.
*(Source: `laravel.md`)*

**Match the repo, not the rule.** Where these conventions and the
existing codebase disagree, match what the repo already does — these
rules are defaults for new code, not a mandate to refactor working
code into compliance. Consistency within the repo wins.
*(Source: `laravel.md`)*

---

### Architectural Conventions

These are structural rules about where code lives and how layers
interact. For the confirmed architectural decisions, see the
Confirmed Decisions table in
[`project-context.md`](../.ai/skills/project-context.md).

**Layered request flow.** Every request moves through the same
sequence of layers:

```text
Route → Controller → Form Request → Service → Repository → Model → Database
```

A layer only talks to the layer directly below it. Controllers never
call repositories directly; services never return HTTP responses.
*(Source: `architecture.md`, `laravel.md`; architecture confirmed as
MVC + Service Layer in
[`project-context.md`](../.ai/skills/project-context.md))*

**Repository pattern.** This project uses repositories to abstract
data access from services. Repositories encapsulate query logic so
that services express business intent ("find active products in this
category") without embedding query builder calls. This is a
confirmed project decision (see
[`project-context.md`](../.ai/skills/project-context.md) §Confirmed
Decisions), not the Laravel default.
*(Source: `project-context.md` Confirmed Decisions)*

**Form Requests own validation and request-level authorization.**
Every endpoint that accepts user input has a dedicated Form Request
class. The `authorize()` method handles request-level authorization
("is this user allowed to attempt this action at all"); record-level
authorization ("can this user touch *this specific record*") belongs
in a Policy.
*(Source: `laravel.md`, `security.md`)*

**Events and Listeners for cross-cutting side effects.** When an
action triggers side effects that other parts of the system care
about (e.g. "order placed" → send email, decrement inventory), use
Events + Listeners rather than calling those side effects directly
from the service. This keeps the triggering code unaware of its
downstream consumers.
*(Source: `laravel.md`)*

**Jobs and Queues for slow or unreliable operations.** Anything that
would make the user wait — sending email, processing images, calling
third-party APIs — goes through a queued job, not the synchronous
request cycle.
*(Source: `laravel.md`)*

**Observers for model lifecycle only.** Observers are reserved for
hooks that are genuinely about a model's own data integrity
(auto-generating a slug on `creating`, for example) — not for
business logic that belongs in a service.
*(Source: `laravel.md`)*

**Notifications over raw Mail.** Use Laravel's Notification system
even if only email is needed today. Notifications scale to multiple
channels (database, Slack, SMS) without refactoring the sending code.
*(Source: `laravel.md`)*

---

### Quality Standards

These define what "done" means. Code that works but doesn't meet
these standards is not finished.

**Testing expectations:**

- Feature tests exercise the HTTP layer end to end — routes,
  controllers, middleware, policies.
- Unit tests exercise a single class in isolation, typically a
  Service.
- Use factories (not hand-built arrays) for test data.
- Name tests by behavior: `it_rejects_negative_prices`, not
  `test_store_method`.

*(Source: `laravel.md`)*

**Security walkthrough on every endpoint.** Every new form or
endpoint that accepts user input receives an explicit check against
the security defaults before it's considered done:

- CSRF token present on every state-changing request
- No unescaped user output (`{{ }}` in Blade, never `{!! !!}` for
  user content)
- Eloquent parameter binding — never interpolated raw user input
- Explicit `$fillable` on every model accepting request data
- Authorization check on every record-level action (ownership/role)
- Rate limiting on abuse-prone endpoints (login, checkout, search)
- File uploads validated by MIME type AND extension, max size
  enforced, server-generated filenames
- Password hashing via Laravel's default hasher, never plaintext
- Session cookies `httpOnly` and `secure` in production, session
  regenerated on login/logout

*(Source: `security.md`)*

**Accessibility as a baseline, not a stretch goal:**

- Every interactive element is keyboard-reachable with a visible
  focus state.
- Every form input has a programmatically-linked label — placeholder
  text is not a substitute.
- Color is never the only signal for state (error fields also get
  text or an icon, not just a red border).
- Maintain WCAG AA color contrast for text against its background.
- Images get meaningful `alt` text; decorative images get `alt=""`.

*(Source: `ui-design.md`)*

**UI quality standards.** The project's confirmed UI preferences are
documented in
[`project-context.md`](../.ai/skills/project-context.md) §Project
Preferences. The following quality standards enforce those
preferences:

- Design mobile-first; verify every page at the smallest supported
  breakpoint, not just desktop.
- Use design tokens (CSS custom properties or Tailwind theme config)
  for colors, typography, and spacing — no hardcoded raw values
  scattered through components.
- Maintain a consistent set of reusable core components (buttons,
  form inputs, cards, modals, alerts, pagination, loading states,
  empty states) rather than rebuilding per page.
- Stick to one icon set for the entire project.
- Use the framework's grid/flex utilities consistently — don't mix
  layout approaches without reason.

*(Source: `ui-design.md`, `project-context.md` §Project Preferences)*

---

### Development Workflow

This is the sequence work moves through on this project, whether the
developer is human or AI-assisted.

1. **Understand the goal.** Restate the request in terms of the
   desired outcome, not the literal words.
2. **Determine ownership.** Identify which skill(s) govern the work
   using the framework's Common Task → Skill Map.
3. **Read the required context.** Read only the skills and docs
   needed — over-reading dilutes focus as much as under-reading
   causes mistakes.
4. **Plan before generating.** Especially for anything touching more
   than one skill's territory, produce a plan before writing code or
   documents.
5. **Build the implementation.** Follow the constraints and
   guardrails of every involved skill.
6. **Validate the result.** Check the work against each involved
   skill's own validation section — this is the checklist, not
   intuition.
7. **Update documentation.** If the work involved an architectural
   decision, a schema change, a new convention, or anything a future
   session would need to know, update the relevant doc in the same
   session.

A request that skips step 6 or 7 is not finished, even if the code
works.

*(Source: `.ai/README.md` §Request Lifecycle)*

---

### Git Conventions

**Branch-based workflow.** Development happens on feature branches
created from `master`. Each branch represents a single logical unit
of work — a feature, a fix, or a documentation milestone.

**Atomic commits.** Each commit represents one coherent change.
Documentation commits are separate from code commits when they are
produced in distinct approval steps (per the `documentation` skill's
bootstrap-mode rule: "commit each doc individually as it's
approved").

**Commit messages.** Use clear, imperative-mood messages that
describe what the commit does: "Add order validation rules" rather
than "I added some validation."

> **Note:** Detailed branching strategy (release branches, tagging,
> PR review requirements) is not yet formalized. These conventions
> cover the minimum needed for the current documentation and early
> development phases. A more detailed strategy will be documented
> when the project reaches a stage where it's needed.

---

### Documentation Conventions

These rules govern how the project's `docs/` directory is maintained.
For the full specification, see the `documentation` skill in
[`.ai/skills/documentation.md`](../.ai/skills/documentation.md).

**Universal Document Template.** Every file in `docs/` (except
`docs/README.md` and ADRs) follows this section order:

```text
# <Title>
## Purpose
## Overview
## Details
## Notes
## Future Enhancements
## Revision History
```

ADRs follow a separate template defined in the `architecture` skill.

**Revision History is mandatory.** Every time a document is updated,
a row is added to its Revision History table (`Date | Change |
Reason`). History is never silently rewritten or deleted.

**No duplication across documents.** If information is owned by
another document, link to it rather than restating it. Two copies of
the same fact means two places for it to go stale — exactly what
this principle exists to prevent.

**Business and technical documentation stay separate in tone.** A
stakeholder and a developer should each be able to read only their
half. Business documents (overview, requirements) don't include
implementation detail; technical documents (architecture, database
design) don't repeat business justification.

**Diagrams over prose.** When describing a flow, a relationship, or
a structure, use a Mermaid diagram instead of a paragraph of prose.

**Style rules:**

- Markdown only, ATX headings (`#`), max depth H4.
- Wrap prose at roughly 100 characters per line.
- Bullets for enumerations, tables for structured/comparable data.
- Use fenced Mermaid code blocks for diagrams where they'd help.

*(Source: `documentation.md`)*

## Notes

- The security principles listed here are non-negotiable defaults
  drawn from the `security` skill. They apply automatically to every
  piece of code — they do not need to be re-requested per feature.
- The repository pattern is a confirmed project decision, not a
  Laravel default. See
  [`project-context.md`](../.ai/skills/project-context.md)
  §Confirmed Decisions for the rationale.
- Dark mode is not currently in scope. If added in the future, every
  new component must define both light and dark token values at
  creation time (per `ui-design.md`).
- Authentication starter kit and payment gateway are pending
  decisions (see
  [`project-context.md`](../.ai/skills/project-context.md) §Open
  Questions). Principles governing those integrations will be added
  to this document once those decisions are finalized.

## Future Enhancements

- **Testing strategy document:** detailed coverage expectations, test
  data conventions, and CI integration will be defined in a future
  `docs/07-testing-strategy.md` once the codebase has testable
  features.
- **Performance targets:** specific Lighthouse scores, page load
  budgets, and database query limits will be defined once the first
  user-facing pages are built and measurable.
- **API conventions:** if the project exposes an API beyond its own
  frontend, response shape and versioning conventions will be
  documented in a future `docs/05-api-reference.md`.
- **Detailed git strategy:** branching model, tagging, and PR
  review requirements will be formalized when the project moves
  beyond solo development.

## Revision History

| Date | Change | Reason |
|---|---|---|
| 2026-07-26 | Initial creation | Documentation bootstrap — Phase 1 |
