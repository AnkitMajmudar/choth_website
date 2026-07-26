# AI Engineering Framework

**Framework Version:** 1.0.0
**Compatibility:** tool-agnostic — any AI assistant that can read Markdown
files as instructions (chat-based coding assistants and agentic IDEs alike)
can operate within this framework, provided it can locate and read
`.ai/README.md` and `.ai/skills/`.

This directory is the operating manual for AI-assisted engineering on this
project. It exists so that any AI assistant — in this session, a future
session, or a different tool entirely — can pick up the project with the
same context, conventions, and guardrails a senior engineer on the team
would already carry in their head.

The framework is organized as a set of single-responsibility **skills**,
each owning one concern, and a library of **prompt templates** that turn
those skills into repeatable, consistent requests. Nothing here generates
a finished feature by itself — it exists to make every request for one
consistent, well-scoped, and aligned with how this project (and its
successors) are meant to be built.

---

## Quick Start

For an AI assistant (or a human) opening this repository for the first time:

1. Read this file (`.ai/README.md`) in full.
2. Read `.ai/skills/project-context.md` — nothing else here makes sense without it.
3. Identify the task in front of you.
4. Consult the **Common Task → Skill Map** below to find which skill(s) actually apply — don't read all eight every time.
5. Read only those skills, in the dependency order given in Framework Workflow.
6. Do the work, following that skill's guardrails.
7. If a durable decision or convention emerged, document it in the place the relevant skill specifies — don't leave it only in chat history.

---

## Philosophy

The framework is built on a small number of non-negotiable goals:

- **Separation of responsibilities** — architecture, database design, Laravel conventions, security, and UI are distinct concerns with distinct owners. No single file tries to cover all of them.
- **Single ownership per skill** — every decision has exactly one skill responsible for it. If two skills seem to overlap, that's a defect to fix, not a feature.
- **Reusability** — skills and templates are written to outlive this specific project. A second Laravel project should be able to copy this framework and update only `project-context.md`.
- **Consistency** — the same kind of request produces the same shape of output, whether it's asked for today or six months from now, by this AI or another.
- **Maintainability** — small, focused files are easier to correct than one large one. Fixing a rule means editing one file, not searching through prose.
- **Scalability** — the framework grows by adding a new skill or template with a clear boundary, not by inflating an existing file past the point anyone can hold it in their head.
- **Documentation-first development** — decisions and structure are written down before (or as) code is written, not reconstructed from the code afterward.
- **AI-assisted software engineering** — the framework assumes an AI assistant is doing much of the drafting, and is designed to constrain and guide that assistant rather than trust it to infer the right conventions each time.

---

## Directory Structure

```text
.ai/
├── README.md              ← this file — entry point and navigation map
├── skills/                ← standing conventions; how the project should be built
│   ├── project-context.md
│   ├── documentation.md
│   ├── architecture.md
│   ├── database.md
│   ├── laravel.md
│   ├── security.md
│   ├── ui-design.md
│   └── prompt-generator.md
└── templates/              ← reusable prompt templates; how work should be requested
    ├── README.md
    └── ...
```

- **`skills/`** holds the framework's *conventions* — durable rules about what the project is, how it's documented, how it's architected, and how code in it should look. These change infrequently and deliberately.
- **`templates/`** holds the framework's *requests* — reusable prompts that invoke those conventions consistently for recurring tasks (a new feature, a bug fix, a code review). These are expected to grow over time as new recurring tasks are identified. Owned entirely by `prompt-generator.md`.

**Note on stack details:** this README deliberately does not list PHP,
Laravel, or frontend versions. `documentation.md`'s Stack Detection step
derives those from `composer.json`/`package.json` and records them once in
`docs/README.md` and `project-context.md`. Restating a version number here
would just be a second place for it to go stale — read those two files for
the current stack.

---

## Framework Workflow

Before acting on any non-trivial request, an AI assistant should consume
context in this order, stopping once it has what the task needs:

```text
project-context
      ↓
documentation
      ↓
architecture
      ↓
database
      ↓
laravel
      ↓
security
      ↓
ui-design
      ↓
prompt-generator (if the task is about creating/using a reusable prompt)
```

**Why this order:** each layer answers a narrower question than the one
before it, and later layers depend on earlier ones being correct.
`project-context` establishes *what this project even is* — nothing else
makes sense without it. `documentation` establishes how decisions get
recorded, so that anything discovered while working through the later
layers has somewhere to go. `architecture` and `database` establish the
structural shape of the system before `laravel` prescribes how individual
units of code within that shape should look. `security` applies across
whatever is being built, so it comes after the shape is known but before
implementation detail. `ui-design` only matters once there's a frontend
surface to render. `prompt-generator` sits last because it's a meta-layer —
it packages the other seven into reusable requests, so it only needs to be
consulted once the underlying convention it's templating is understood.

A request rarely needs the full chain. A database-only question needs
`project-context → documentation → architecture → database` and can stop
there; a pure styling question can skip straight to `ui-design` after
`project-context`. The order is a dependency order, not a mandatory
checklist for every task.

---

## Skill Responsibilities

| Skill | Owns |
|---|---|
| **`project-context.md`** | The ground truth about the project itself: what it is, who it's for, business goals, scope boundaries, current sprint, known limitations. Read first in any new session — every other skill assumes this is already known. |
| **`documentation.md`** | The `docs/` folder's shared structure: repo layout, universal document template, style guide, quality rules, and the guardrails every other documentation-producing skill inherits. Orchestrates `architecture.md` and `database.md` for their specific documents. |
| **`architecture.md`** | `docs/03-system-architecture.md` and `docs/adr/` — how the system is structured, and a permanent record of *why* major technical decisions were made. |
| **`database.md`** | `docs/04-database-design.md` — the design-level description of tables, relationships, indexes, and constraints, kept separate from actual migration code. |
| **`laravel.md`** | Laravel-specific code conventions: layered architecture, naming, events/queues/observers, and testing conventions — the rules that shape how code is written once architecture and database design are settled. |
| **`security.md`** | Non-negotiable security defaults — CSRF, XSS, SQL injection, auth, rate limiting, file uploads — applied to every relevant piece of code by default, not only when asked. |
| **`ui-design.md`** | The design system: tokens, core components, responsiveness, accessibility, and dark mode — applied within whatever frontend stack the project actually uses. |
| **`prompt-generator.md`** | The entire lifecycle of reusable prompt templates in `.ai/templates/`: designing, versioning, validating, and preventing duplication. Never generates application code itself. |

For the full rules of any skill, read that skill's file — this table exists
for navigation, not as a substitute.

### Out of Scope, By Skill

Single ownership only works if each skill's boundary is stated as clearly
as its responsibility. None of the following is ambiguous or up for
interpretation:

- **`project-context`** — ❌ does not define coding conventions or architecture itself; it points to the skills that do.
- **`documentation`** — ❌ does not write architecture or database content directly; it orchestrates the `architecture` and `database` skills for that.
- **`architecture`** — ❌ does not design database schema (that's `database`), does not define Laravel code conventions (that's `laravel`).
- **`database`** — ❌ does not write migrations or application code; it's a design document only.
- **`laravel`** — ❌ does not decide architectural patterns from scratch (defers to `architecture`), does not set security rules (defers to `security`).
- **`security`** — ❌ does not decide business logic or feature scope; it applies to whatever is being built, it doesn't define what's being built.
- **`ui-design`** — ❌ does not choose the frontend framework (detected via `documentation`'s Stack Detection); it governs the design system within whatever framework is in use.
- **`prompt-generator`** — ❌ does not write application code, does not execute the templates it creates, does not duplicate rules already owned by another skill.

### Common Task → Skill Map

| Need | Read (in order) |
|---|---|
| New feature | `project-context` → `architecture` → `database` (if data changes) → `laravel` → `security` → `ui-design` (if it has a UI) |
| New database table | `project-context` → `database` |
| UI-only change | `project-context` → `ui-design` |
| Security review | `security` |
| Architecture decision | `architecture` |
| New or updated documentation | `documentation` (orchestrates `architecture`/`database` as needed) |
| New or updated reusable prompt | `prompt-generator` |
| Onboarding to the project cold | `project-context` → this README |

This table is a shortcut, not a replacement for the dependency order in
Framework Workflow — when a task is unusual enough that it isn't listed,
fall back to that full order.

---

## Request Lifecycle

Skills describe *what the conventions are*. This section describes the
*process* an AI assistant should follow to apply them to any given
request:

1. **Understand the goal.** Restate the request in terms of what outcome is wanted, not just the literal words used.
2. **Determine which skill(s) own the task**, using the Common Task → Skill Map or the Framework Workflow dependency order.
3. **Read only the required skills** — resist reading everything "to be safe"; over-reading dilutes focus as much as under-reading causes mistakes.
4. **Produce a plan before generating code or documents**, especially for anything touching more than one skill's territory.
5. **Generate the implementation, document, or template**, following the constraints and guardrails of every skill involved.
6. **Validate the result against those same skills** before considering the task done — each skill's own validation/guardrail sections are the checklist.
7. **Update documentation** if the work involved an architectural decision, a schema change, a new convention, or anything else a future session would need to know — per the relevant skill's Maintenance Mode rules.

A request that skips step 6 or 7 isn't finished, even if the code works.

---

## AI Operating Principles

These apply across the whole framework, regardless of which skill is
active:

- **Determine ownership before making a change.** Identify which skill governs the thing being touched before editing it. If ownership is unclear, that's a framework gap to raise, not a reason to guess.
- **Never duplicate a responsibility.** If two skills or templates seem to say the same thing, one of them should link to the other instead of restating it.
- **Documentation is the source of truth.** When code and docs disagree, treat that as a bug to reconcile in the same session — not a reason to trust the code over the doc or vice versa by default.
- **Prefer updating an existing artifact over creating a new one.** A new skill, template, or document file is justified only when the responsibility is genuinely distinct from everything that exists.
- **Follow project conventions over generic defaults.** Where a skill's guidance and this project's established code disagree, match the project unless a change is explicitly being requested.
- **Keep changes modular and maintainable.** Small, scoped edits to the right file beat large edits that touch many concerns at once.

---

## Prompt Templates

`.ai/templates/` holds reusable prompt templates for recurring tasks —
feature generation, bug fixes, code review, migrations, deployments, and
more. Instead of composing a large prompt from scratch each time (and
getting inconsistent results), a template captures the inputs,
instructions, and expected output for that recurring task once, so it can
be reused with different inputs across features and across projects.

The entire lifecycle of these templates — creation, versioning, review,
deduplication, and organization — is owned by `prompt-generator.md`. No
other skill should create or modify a file under `.ai/templates/`
directly; route that work through the Prompt Generator skill.

---

## Versioning

The framework itself evolves like any engineering asset:

- **Skills** change when a convention changes — a new architectural pattern, a Laravel upgrade, a revised security requirement. Each change should be deliberate and, where it reverses or replaces a prior convention, noted rather than silently overwritten.
- **Templates** carry their own semantic version (`MAJOR.MINOR.PATCH`) as defined in `prompt-generator.md` — patch for wording, minor for backward-compatible additions, major for breaking changes to required inputs or structure.
- **Backward compatibility** is preserved wherever practical: a skill update should extend or correct existing guidance rather than invalidate work already done under the old guidance. When a change is genuinely breaking (e.g. an architectural decision is reversed), it is recorded as a superseding ADR, not a silent rewrite.
- **Maintenance philosophy**: the framework favors small, frequent, well-scoped updates over large periodic rewrites — the same principle each individual skill applies to the artifacts it owns.

---

## Contribution Guidelines

**Adding a new skill** is justified when a responsibility is genuinely
distinct from every existing skill's ownership — e.g. a new domain like
testing strategy or deployment/DevOps that doesn't fit inside `laravel.md`
or `architecture.md` without overloading them. Before adding one, check
whether the need can be met by extending an existing skill instead. A new
skill should follow the same structure as the existing ones (YAML
frontmatter, clear scope, guardrails, maintenance rules) and must be
registered in the Skill Responsibilities table above and the directory
structure listing.

**Adding a new prompt template** goes through `prompt-generator.md`'s
duplicate-prevention process — search existing templates first, extend a
close match instead of creating a near-duplicate, and follow the Universal
Prompt Template structure it defines.

**Improving documentation** (this file, a skill, or a template) should
preserve history rather than erase it — note what changed and why, the
same discipline the framework asks of `docs/` itself.

---

## Future Evolution

The framework is expected to grow in two ways: new skills as new domains
of the project mature (testing strategy, deployment/DevOps, API design are
likely future candidates), and a larger template library as more recurring
tasks are identified. Growth should stay additive and boundary-respecting —
each new skill or template earns a narrow, clearly stated ownership rather
than expanding an existing file's scope. A framework that has ten
well-bounded skills is healthier than one that has three sprawling ones.
When in doubt about whether something is a new addition or belongs inside
an existing skill, the ownership test in AI Operating Principles above is
the tiebreaker.

---

## Conclusion

This framework exists to make AI-assisted development on this project —
and on whatever project reuses it next — consistent, maintainable, and
documentation-driven rather than improvised fresh each session. Every
skill and template here is a standing decision the team doesn't have to
re-make: an AI assistant working within this framework should be able to
produce the same quality of result a careful human engineer would,
because the conventions, boundaries, and guardrails that engineer would
apply are already written down.