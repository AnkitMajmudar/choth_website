---
name: prompt-generator
description: >
  Use this skill whenever the user asks to create, update, review, refactor,
  organize, version, or improve a reusable AI prompt template — anything
  under `.ai/templates/`. Also trigger it before writing a large one-off
  prompt for a recurring task (feature generation, code review, bug fix,
  migration, deployment, etc.) — check whether a template already covers
  it before writing the prompt from scratch. This skill NEVER generates
  application code itself; it only produces the *prompt templates* that
  other sessions later use to request code, docs, or reviews. Read
  `project-context` first, then whichever domain skill the template
  concerns (`documentation`, `architecture`, `database`, `laravel`,
  `security`, `ui-design`) before drafting a template for that domain.
---

# Prompt Generator Skill

## Purpose

Reusable prompt templates are engineering assets, the same way a shared
component or a service class is — write once, reuse across features and
across projects, instead of re-typing a large prompt from memory every
time and getting slightly different results each time. This skill owns
the entire lifecycle of those templates: designing them, updating them,
reviewing them, refactoring duplicates away, organizing them, versioning
them, validating their quality, and keeping them in sync with the
project's actual standards.

**This skill does not write application code, and does not itself execute
the templates it creates.** It is a template factory and librarian, not a
developer. If a request is actually "build feature X," that's the
`laravel`/`architecture`/`database`/`ui-design` skills' job — this skill's
job is only to have (or create) the *template* that would be used to ask
for that.

---

## Scope

Owns `.ai/templates/` — every reusable prompt template file and the index
that lists them. Does not own `.ai/skills/` (the skills themselves) or
`docs/` (the project documentation skills own that).

```text
.ai/
├── skills/
│   ├── project-context.md
│   ├── documentation.md
│   ├── architecture.md
│   ├── database.md
│   ├── laravel.md
│   ├── security.md
│   ├── ui-design.md
│   └── prompt-generator.md   ← this file
└── templates/
    ├── README.md             ← index of every template, kept current by this skill
    ├── feature.md
    ├── bugfix.md
    ├── refactor.md
    ├── code-review.md
    ├── migration.md
    ├── testing.md
    ├── deployment.md
    ├── documentation.md
    ├── architecture.md
    ├── database.md
    ├── security.md
    └── ui.md
```

**Naming note:** several template filenames intentionally match skill
filenames in spirit (e.g. `templates/security.md` alongside
`skills/security.md`) because they cover the same domain from different
angles — the skill is the standing convention, the template is the
reusable prompt for invoking work in that domain. They are different
files with different jobs. Never confuse or merge them, and never let a
template silently duplicate content that belongs in its matching skill —
link to the skill instead of restating its rules.

Keep `.ai/templates/` flat, same reasoning as the `documentation` skill's
choice to keep `docs/` flat rather than nested by category: for a
solo/first-framework build, one flat list beats a `development/`,
`review/`, `maintenance/` folder tree that's underused. Category is
recorded as metadata in each template's frontmatter instead (see below).
Revisit this only if the template count genuinely outgrows a flat list.

---

## Dependency Order

Never draft a template in isolation. Before creating or substantially
revising a template, read in this order, stopping once you have what the
template needs:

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
draft the template
```

A template that ignores this and hardcodes assumptions instead of
deferring to those skills is a validation failure (see below).

---

## Prompt Categories

Every template's frontmatter declares exactly one category:

- **development** — feature generation, CRUD, APIs, auth, authorization, payments, notifications, services, controllers, validation
- **documentation** — requirements, architecture, database, deployment, API reference docs
- **review** — code review, security review, UI review, architecture review, database review, accessibility review
- **maintenance** — bug fix, refactoring, optimization, migration, upgrades
- **planning** — sprint planning, feature breakdown, task breakdown, requirement analysis, risk analysis
- **devops** — Docker, deployment, CI/CD, monitoring, logging, caching

If a new template doesn't fit one of these cleanly, that's a signal to
ask the user whether it's really a new category or a variant of an
existing template — don't invent a seventh category casually.

---

## Universal Prompt Template Structure

Every file under `.ai/templates/` (except `README.md`) uses this exact
shape. Consistency here matters as much as it does for `docs/`.

```markdown
---
name: <template-name>
category: development | documentation | review | maintenance | planning | devops
version: 1.0.0
description: One line — what this template is for and when to reach for it.
---

# <Title>

## Purpose
Why this template exists; what recurring task it replaces.

## When To Use
Concrete triggers — what request from a user should make you reach for this.

## Required Inputs
Placeholders that MUST be filled in before use, e.g. `{{feature_name}}`, `{{table_name}}`.

## Optional Inputs
Placeholders with sensible defaults if omitted.

## Instructions
The actual reusable prompt body, written with placeholders — not project-specific
values. This is the part that gets copied/sent to an AI session.

## Constraints
What the template must NOT do (e.g. "never generate migrations here — hand off to
the database skill").

## Expected Output
What a good result looks like — format, structure, or shape of the response.

## Examples
One or two filled-in examples showing placeholders replaced with realistic (not
real client) values.

## Notes
Edge cases, gotchas, related templates.

## Version History
| Version | Date | Change |
|---|---|---|
| 1.0.0 | YYYY-MM-DD | Initial version |
```

---

## Validation Rules (every template must pass all of these)

- Single responsibility — one template does one job; a template that tries to cover both "feature generation" and "code review" gets split.
- No duplicated logic — if two templates share a large instructional block, extract the shared part into whichever domain skill owns it and have both templates reference it.
- No hardcoded project data — no real table names, real client names, real business rules baked into the Instructions section. Use placeholders (`{{table_name}}`, `{{feature_name}}`) and put concrete values only in Examples.
- Reusable across features within the project, and ideally across future projects using this same framework.
- Framework-aware — instructions defer to `laravel`/`architecture`/`database`/`security`/`ui-design` conventions rather than re-stating or contradicting them.
- Deterministic — given the same filled-in inputs, the template should point toward the same kind of output every time, not leave so much open that results vary wildly.
- Follows project conventions as recorded in `project-context` and `00-project-principles.md`.
- Easy to maintain — a stranger should be able to update one section without needing to understand the whole template.

---

## Duplicate Prevention (run before creating anything new)

1. Search `.ai/templates/README.md` and the existing template files for anything covering the same trigger/category.
2. If a close match exists, **extend or version-bump that template instead of creating a new one.** Creating a near-duplicate is a validation failure, not a shortcut.
3. Only create a new file when the responsibility is genuinely distinct from every existing template.

---

## Versioning

- Every template carries a `version` field in its frontmatter (semver: `MAJOR.MINOR.PATCH`).
- **PATCH** — wording/clarity fixes that don't change behavior.
- **MINOR** — new optional input, expanded instructions, added example — backward compatible.
- **MAJOR** — required inputs changed, instructions restructured, or the template's purpose shifted — anything that would break a saved/scripted use of the old version.
- Every version bump gets a row in that template's own Version History table — never bump the number without logging why.
- Never delete an old Version History row, even across major bumps.

---

## Maintenance Rules

| Trigger | Action |
|---|---|
| Architecture changes (new ADR, pattern change) | Review all `development`/`review` templates that reference architecture conventions |
| Laravel version changes | Review all templates that reference Laravel-specific syntax or package conventions |
| Security rules change | Review `security` review template and any `development` templates covering auth/payments/uploads |
| Documentation standards change | Review `documentation`-category templates for structural drift |
| Project conventions change (`project-context`, `00-project-principles.md`) | Review any affected templates project-wide, not just the obvious ones — check the index |
| A template is used and produces a bad/inconsistent result | Treat that as a bug in the template, not the AI session that used it — fix the template |

After any of the above, update `.ai/templates/README.md` if the set of templates or their descriptions changed.

---

## Guardrails

- Never create a duplicate template — always run Duplicate Prevention first.
- Never overwrite an existing template without confirmation; version-bump instead of silently rewriting.
- Never hardcode business logic, real data, or client-specific values into a template's Instructions section.
- Never assume a technology, package, or pattern — defer to the domain skill (`laravel`, `database`, etc.) or `project-context` for the real answer.
- **Never generate application code from this skill.** If asked to "just build the feature," redirect to the appropriate domain skill; this skill only produces or maintains the template that would be used to request that.
- Never duplicate a responsibility already owned by another skill (e.g. don't restate `security` skill rules inside a template — reference them).
- Prefer improving an existing template over creating a new one.
- Keep templates modular, reusable, and maintainable — if a template is getting long enough that one person can't easily update a section without re-reading the whole thing, split it.
