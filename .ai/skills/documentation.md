---
name: documentation
description: >
  The orchestrator skill for this project's docs/ folder. Use this whenever
  the user asks to set up, write, update, or expand project documentation —
  the README, project overview, requirements, engineering principles, or
  the overall docs/ index. For system-architecture content and Architecture
  Decision Records, hand off to the `architecture` skill. For database
  design content, hand off to the `database` skill. This skill owns the
  shared rules both of those follow: repo layout, document template, style
  guide, guardrails, and validation. Always route documentation work
  through this skill (directly, or via architecture/database) rather than
  writing ad-hoc docs.
---

# Documentation Skill (Orchestrator)

## Purpose

Keep a single, consistent, living set of Markdown documents that describe
this project's business goals, requirements, and standards — *before* code
is written, and kept in sync *after* code is written. `docs/` is the source
of truth a developer (or another AI session) should be able to read cold
and understand the whole project.

This skill owns: `README.md` (repo root), `docs/README.md`,
`00-project-principles.md`, `01-project-overview.md`, `02-requirements.md`,
and the shared rules that `architecture` and `database` also follow.

Two modes:
1. **Bootstrap mode** — `docs/` doesn't exist yet or is incomplete. Build it from scratch.
2. **Maintenance mode** — `docs/` already exists. Extend/update it as the project evolves. This is the common case after the first run.

Check `ls docs/` before doing anything to know which mode applies.

---

## AI Guardrails (read this before writing anything — applies to architecture and database skills too)

- Never invent business requirements. If it wasn't stated by the user or found in the code, don't put it in a doc.
- Never assume a payment gateway, shipping provider, or third-party integration that hasn't been confirmed.
- Never document features outside the project's stated scope.
- If a requirement is ambiguous, ask — don't guess and document the guess as fact.
- Never overwrite existing documentation without confirmation. Maintenance-mode edits are additive/corrective, not silent rewrites.
- Keep documentation synchronized with the actual implementation — a doc describing something that doesn't exist yet, or that no longer matches the code, is worse than no doc.
- Don't document implementation details likely to go stale fast (exact line numbers, internal variable names) — describe behavior and contracts, not code that will drift.

---

## Stack Detection (do this before drafting anything, and never hardcode a version)

Never write instructions like "research current Laravel docs" against a hardcoded version. Detect what's actually in the repo and research *that* version's official docs:

| Fact | Where to detect it |
|---|---|
| PHP version | `composer.json` (`require.php`) |
| Laravel version | `composer.json` (`require.laravel/framework`) |
| Frontend framework | `package.json` dependencies |
| CSS framework | `package.json` / `tailwind.config.*` |
| Build tool | `vite.config.*` / `package.json` scripts |
| Database engine | `.env.example`, `docker-compose.yml`, `config/database.php` |

If code doesn't exist yet (true greenfield bootstrap), ask the user for the stack instead of assuming one. Write the detected stack down once, in `docs/README.md` and `01-project-overview.md` — every other doc (including architecture and database docs) should defer to those rather than repeating the version number, so an upgrade only requires one edit.

---

## Repo Layout

```text
<project-root>/
│
├── .ai/
│   └── skills/
│       ├── project-context.md ← read this FIRST in any new session
│       ├── documentation.md   ← this file
│       ├── architecture.md
│       ├── database.md
│       ├── laravel.md
│       ├── security.md
│       └── ui-design.md
├── docs/
│   ├── README.md
│   ├── 00-project-principles.md
│   ├── 01-project-overview.md
│   ├── 02-requirements.md
│   ├── 03-system-architecture.md   ← owned by the `architecture` skill
│   ├── 04-database-design.md       ← owned by the `database` skill
│   ├── adr/                        ← owned by the `architecture` skill
│   │   └── 0001-<short-decision-title>.md
│   └── 05-... (added over time, see "Growing the doc set" below)
├── assets/
├── README.md
└── .gitignore
```

Keep the flat `01, 02, 03...` numbering under `docs/` rather than splitting into `business/` `engineering/` `database/` subfolders — that split adds overhead that only pays off on much larger, multi-team projects. For a solo/first-client project, flat and simple beats "properly organized but underused."

Do not restructure this layout without being asked. New non-ADR documents get the next sequential number under `docs/`.

---

## Universal Document Template

Every file in `docs/` (except `README.md` and ADRs, which have their own template in the `architecture` skill) follows this exact section order:

```text
# <Title>

## Purpose
## Overview
## Details
## Notes
## Future Enhancements
## Revision History
```

`Revision History` is a small table: `Date | Change | Reason`. Every time you touch a doc in maintenance mode, add a row — never silently rewrite history away.

---

## Documentation Quality Rules

- Never duplicate information across two docs — link to the doc that owns that information instead.
- Keep business documentation (goals, scope, requirements) separate in tone and content from technical documentation (architecture, database, API) — a stakeholder and a developer should each be able to read only their half.
- Write every doc as if a new developer is joining tomorrow with zero context.
- Avoid documenting implementation details that will go stale quickly (see AI Guardrails above).
- Use a diagram (Mermaid, where the renderer supports it) instead of a wall of prose whenever describing a flow or relationship structure.

## Documentation Style Guide

- Markdown only. ATX headings (`#`, `##`, ...), max depth H4.
- Wrap prose at roughly 100 characters per line.
- Prefer bullet lists for enumerations, tables for structured/comparable data.
- Use fenced Mermaid code blocks (` ```mermaid `) for diagrams where they'd help.

---

## Bootstrap Mode — Building Phase 1

Run this only if `docs/` is missing or clearly incomplete. Ask the user to confirm before overwriting anything that already exists.

1. Create the folder skeleton above if it doesn't exist.
2. Run Stack Detection before drafting anything.
3. Draft `docs/README.md` — entry point: project name, one-line description, detected tech stack, folder structure, dev workflow, coding standards, how to run, doc index links (including architecture/database docs and `adr/`).
4. Draft `docs/00-project-principles.md` — non-negotiable engineering rules: code style, architecture rule ("controllers stay thin, business logic in services"), database rule (foreign keys + indexes), security rule (validate input, authZ, CSRF/XSS/SQLi protection), UI rule, git rule.
5. Draft `docs/01-project-overview.md` — business document: what the project is, goals, target audience, business objectives, scope (included/excluded explicitly), tech stack (link back to README, don't restate versions), timeline/sprints.
6. Draft `docs/02-requirements.md` — three subsections: Functional Requirements, Non-Functional Requirements, Business Rules (concrete and testable, not vague). Do not invent requirements (see AI Guardrails).
7. Hand off to the `architecture` skill for `03-system-architecture.md`.
8. Hand off to the `database` skill for `04-database-design.md`.
9. By default, generate one document at a time and pause for feedback before the next. If the user explicitly asks for multiple documents at once, generate them together instead. **This one-at-a-time pacing is a bootstrap-only rule** — once Phase 1 is done and the project is in Maintenance Mode, don't apply it there; batch and update all affected docs together in one pass (see Maintenance Mode rules below).
10. Commit each doc to git individually as it's approved, if the user has git available and wants commits made.

### What NOT to document in Phase 1 (defer to maintenance mode)

- Every API endpoint in full detail
- UI color palette / exact component styling
- Detailed migration files
- Individual controller/service code
- CI/CD pipeline specifics

---

## Maintenance Mode — Docs Owned by This Skill

| Trigger | Action |
|---|---|
| New feature or module shipped | Update `02-requirements.md` functional requirements if not already listed; note it's now implemented (vs. planned) |
| Scope changes | Update `01-project-overview.md` Included/Excluded lists — never leave stale scope info |
| Sprint/timeline changes | Update the Project Timeline section in `01-project-overview.md` |
| Engineering standard changes (lint rules, branching strategy) | Update `00-project-principles.md`, log it in Revision History |
| A new logical group of docs is needed (deployment runbook, API reference, integrations) | Create `docs/0N-<topic>.md` using the Universal Document Template, add it to the index in `docs/README.md` |

For architecture decisions and database schema changes, route to the `architecture` and `database` skills respectively — don't duplicate their triggers here.

**General maintenance rules:**
- Never delete history — move superseded content to a "Superseded" note, and log the change in Revision History.
- Keep docs and code from drifting: if generated code contradicts a doc, update the doc in the same session.
- Small, frequent doc updates beat big rewrites.
- If a change affects multiple docs (including architecture/database), update all affected docs in the same pass and say so explicitly.

---

## Growing the Doc Set

Add new numbered docs under `docs/` as real needs emerge — don't pre-create empty placeholders:

- `05-api-reference.md` — once endpoints are stable enough to document
- `06-deployment.md` — once a deployment target/pipeline is chosen
- `07-testing-strategy.md` — test conventions, coverage, how to run the suite
- `08-third-party-integrations.md` — payment gateways, mail providers, storage providers, etc.

Register each new doc in `docs/README.md`'s documentation index in the same pass that creates it.

---

## Documentation Validation (run before declaring any doc work finished)

- Every internal link resolves to a real file/section.
- File numbering has no gaps or duplicates.
- File names match the convention (`0N-kebab-case-title.md`).
- No duplicate sections exist across two docs.
- Every doc follows the Universal Document Template (or the ADR template).
- `docs/README.md`'s documentation index lists every file actually present in `docs/`, and nothing that isn't.

---

## Interaction Style

- Always state which mode you're operating in (bootstrap vs. maintenance) before doing the work.
- In maintenance mode, name the specific doc(s)/section(s) you're about to touch before editing.
- Don't ask the user to restate project context already discoverable from the repo — read it first.
- If the actual codebase contradicts what's written in a doc, flag the mismatch and ask which is correct rather than silently picking one.
