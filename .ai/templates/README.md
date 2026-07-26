# AI Prompt Template Library

Reusable prompt templates exist because the same kinds of requests come up
over and over across a project's lifetime — a new feature, a bug fix, a
code review, a migration — and re-typing a fresh prompt for each one, from
memory, produces a slightly different result every time. A template
captures the inputs, instructions, and expected output for a recurring
task once, so it can be reused with different specifics but the same
shape of request and the same shape of result.

This matters more for AI-assisted work than for human-to-human requests.
An AI assistant has no memory of how it phrased a similar request last
week; without a template, consistency depends entirely on the person
writing the prompt remembering to include the same considerations every
time. A template removes that dependency — the considerations are already
built into the request.

This document is the **user guide** for the template library: what lives
here, how templates are organized, how they change over time, and how to
find or add one. It does not define the rules for *building* a template —
that ownership belongs to `.ai/skills/prompt-generator.md`. Read this file
to use the library; read that skill to maintain it.

---

## Purpose

The template library exists to deliver:

- **Reusable prompts** — write the request once, reuse it with different inputs indefinitely.
- **Consistency** — the same category of task produces a comparably structured, comparably scoped result no matter who (or which AI session) requests it.
- **Reduced duplication** — one template per recurring task, not a slightly different hand-written prompt every time the task recurs.
- **Faster workflows** — starting from a template is faster than composing a request from scratch and faster than re-explaining project context every time.
- **Maintainability** — fixing or improving how a recurring task is requested means editing one file, not correcting the same mistake in every future prompt.
- **Version control** — templates change deliberately and traceably, the same as any other engineering asset, instead of drifting silently.

---

## Directory Structure

```text
templates/
├── README.md          ← this file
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

- **`README.md`** is the guide you're reading — it orients a person or an AI assistant to the library as a whole. It is not a template itself and is not versioned like one.
- **Every other file** is one reusable prompt template, named for the single recurring task it covers (see Naming Conventions below). Each template is self-contained: reading it should tell you what it's for, what it needs, and what a good result looks like, without needing to read any other template first.

The library is intentionally flat — no subfolders by category. Category is
recorded inside each template (see Template Categories below), which
keeps the directory simple to scan while still letting templates be
grouped conceptually.

---

## Template Lifecycle

```text
Draft
  ↓
Review
  ↓
Approved
  ↓
Released
  ↓
Deprecated
```

- **Draft** — a new template, or a proposed rewrite of an existing one. Not yet reliable enough to depend on; expect its structure or wording to still change.
- **Review** — the draft is checked against the Standard Template Structure, Best Practices, and Anti-Patterns below (and against the validation rules in `prompt-generator.md`). This is where duplication against an existing template is ruled out.
- **Approved** — the template has passed review and is considered correct, but hasn't necessarily been used in anger yet.
- **Released** — the template is in active use. This is the normal, expected state for most of the library most of the time.
- **Deprecated** — the template has been superseded (by a newer version, or by a different template that covers its job better) and should no longer be used for new requests.

**Deprecated templates are never deleted.** A deprecated template may
represent work that referenced it, may explain why an approach was
abandoned, and remains useful history the same way a superseded ADR does
in `docs/adr/`. Mark it clearly as deprecated (in its frontmatter and at
the top of the file, with a pointer to its replacement if one exists) and
leave it in place.

---

## Template Categories

Every template belongs to exactly one category, recorded in its
frontmatter:

| Category | Covers |
|---|---|
| **Development** | Feature generation, CRUD, APIs, auth, authorization, payments, notifications, services, controllers, validation |
| **Documentation** | Requirements, architecture, database, deployment, and API-reference documentation requests |
| **Review** | Code review, security review, UI review, architecture review, database review, accessibility review |
| **Maintenance** | Bug fixes, refactoring, optimization, migrations, upgrades |
| **Planning** | Sprint planning, feature breakdown, task breakdown, requirement analysis, risk analysis |
| **DevOps** | Docker, deployment, CI/CD, monitoring, logging, caching |

A template that doesn't fit cleanly into one of these is a signal to check
whether it's really a new category or a variant of an existing template —
new categories should be rare.

---

## Standard Template Structure

Every template in this directory follows the same section structure, so
that reading any one of them teaches you how to read all of them. At a
glance, a template contains: a title, its purpose, when to reach for it,
required and optional inputs, the instructions themselves, constraints on
what it must not do, what a good result looks like, worked examples, notes
on edge cases, and a version history.

The authoritative definition of this structure — including the exact
frontmatter fields and formatting — lives in `prompt-generator.md`. This
guide only tells you that the structure exists and why it's consistent;
refer to that skill before authoring or editing a template.

---

## Naming Conventions

Template filenames are short, lowercase, kebab-case, and name the task —
not the tool, not the technology, not a vague category:

| Good | Why |
|---|---|
| `feature.md` | Names the recurring task directly |
| `bugfix.md` | Unambiguous |
| `code-review.md` | Hyphenated, specific |
| `migration.md` | Task-focused, not "database-stuff.md" |

Avoid names that are vague enough to invite scope creep into the file
(`misc.md`, `helpers.md`, `general.md`) — a template's name should make it
obvious whether a given request belongs in it or needs a template of its
own.

---

## Versioning

Every template carries a semantic version (`MAJOR.MINOR.PATCH`) in its own
frontmatter:

| Change type | When to use it |
|---|---|
| **PATCH** | Wording or clarity fixes that don't change what the template asks for or produces |
| **MINOR** | A new optional input, expanded instructions, or an added example — backward compatible with existing usage |
| **MAJOR** | Required inputs changed, instructions restructured, or the template's purpose shifted — anything that would break a saved or scripted use of the previous version |

Every version bump is logged in that template's own Version History
section — a version number without a corresponding history entry is
incomplete, not just under-documented.

---

## Template Discovery

Before creating a new template, the library must be searched for anything
that already covers the request — creating a near-duplicate is treated as
a mistake, not a shortcut.

1. Check this file's Directory Structure list and the Template Categories table for anything covering the same recurring task.
2. If a close match exists, use it. If it's close but not quite right, extend or version-bump it rather than starting a parallel file.
3. Only create a new template once it's confirmed the responsibility is genuinely distinct from every existing one.

This discovery step is not optional busywork — a library with three
near-identical "generate a feature" templates is worse than no library at
all, because it reintroduces the inconsistency the library exists to
prevent.

---

## Best Practices

- **Single responsibility** — one template, one recurring task.
- **Reusable** — written so it works across different features and, ideally, different projects using this same framework.
- **Placeholder-driven** — inputs are `{{placeholders}}`, not real project data.
- **Framework-aware** — instructions defer to the relevant skill's conventions rather than restating or contradicting them.
- **Free of project-specific values** — no real table names, client names, or business rules baked into the instructions themselves (they belong in Examples, clearly marked as illustrative).
- **Easy to maintain** — a stranger should be able to update one section without needing to understand the whole file.
- **Small and focused** — if a template is growing hard to review at a glance, that's a sign it's covering more than one responsibility.

---

## Anti-Patterns

Avoid these — each one undermines the reason the library exists:

- **Duplicated templates** covering the same recurring task with slightly different wording.
- **Hardcoded business rules** or real project data inside a template's instructions.
- **Mixing multiple responsibilities** in one template (e.g. a template that both generates a feature and reviews it for security).
- **Generating application code from within a template's own definition** — a template requests work; it is not itself the deliverable.
- **Ignoring an existing template** and writing a fresh one-off prompt for a task that's already covered.
- **Ignoring project conventions** — a template that contradicts `project-context.md` or any other skill's rules is a defect, not a stylistic choice.

---

## Relationship with Skills

Skills and templates are not the same kind of artifact, and neither
replaces the other:

- **Skills define conventions** — the standing rules for how this project is architected, documented, coded, secured, and designed.
- **Templates invoke those conventions** — a reusable, consistent way of *asking* for work that respects those rules, without restating them.
- **Templates never replace skills.** If a template's instructions and a skill's rules ever disagree, the skill is correct and the template needs fixing — not the other way around.
- **Skills remain the source of truth.** When in doubt about what's correct, the relevant skill in `.ai/skills/` decides; this template library only decides how a request for that work is phrased.

---

## Future Growth

The library should grow the same way the skills do: deliberately, and only
when there's a genuine gap.

- **Prefer improving an existing template** — a wording fix, a new optional input, an added example — over creating a new one.
- **Create a new template only when a genuinely new recurring task appears** — not for a one-off request, and not as a slightly different phrasing of something already covered.
- As new categories of recurring work emerge (testing, API design, DevOps maturing beyond today's needs), expect new templates within the existing category list before expecting a new category.

A healthy library is judged by how rarely it needs a new file, not by how
large it grows.

---

## Conclusion

The template library turns recurring requests into reusable engineering
assets rather than disposable prompts typed fresh each time. Every
template here represents a decision, already made once, about how a
certain kind of work should be asked for — consistently, without
project-specific noise, and without contradicting the conventions the
skills define. Use what exists before writing something new, improve
before you duplicate, and treat a template with the same care you'd give
any other piece of the codebase.
