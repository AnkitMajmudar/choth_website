---
name: architecture
description: >
  Use this skill whenever the user asks about system architecture
  documentation (`docs/03-system-architecture.md`) or Architecture Decision
  Records (`docs/adr/`) — including request/data flow, directory structure,
  auth flow, error handling, logging, caching, image storage, API design,
  authorization, scalability, or any major technical decision (framework,
  database, queue driver, hosting, storage, auth approach). Also trigger
  whenever a code change introduces a new architectural pattern or a choice
  that would be expensive to reverse later. Shares repo layout, document
  template, style guide, and guardrails with the `documentation` skill —
  read that skill first if this is a fresh session.
---

# Architecture Skill

## Scope

Owns two things:
1. `docs/03-system-architecture.md` — how the application is put together.
2. `docs/adr/` — a permanent log of *why* major technical decisions were made.

Follows the shared AI Guardrails, Stack Detection, Universal Document
Template, and Documentation Style Guide defined in the `documentation`
skill — don't restate the stack version here, link to `docs/README.md`.

---

## `03-system-architecture.md` Contents

Using the Universal Document Template (Purpose / Overview / Details / Notes / Future Enhancements / Revision History), the Details section should cover:

- Architecture style — request flow through layers (e.g. Browser → Routes → Controllers → Services → Repositories where beneficial → Models → Database). Use a Mermaid diagram, not just prose.
- Directory structure (high-level, not a full file tree dump)
- Request lifecycle
- Authentication flow
- Error handling conventions
- Logging strategy
- Caching strategy
- Image/file storage approach
- API design conventions (REST vs. other, versioning, response shape)
- Validation approach
- Authorization approach
- Future scalability notes

Don't go deeper than this in Phase 1 — full API endpoint documentation belongs in a later `05-api-reference.md` (see `documentation` skill's "Growing the Doc Set"), not here.

---

## Architecture Decision Records (ADRs)

Create an ADR whenever the project commits to something expensive to reverse: frontend framework, database engine, queue driver, image storage, hosting/deployment target, auth approach, API style, caching layer, etc.

File: `docs/adr/000N-<short-title>.md`, numbered sequentially, never renumbered or deleted. Mark superseded ADRs `Status: Superseded by 000N` rather than removing them.

Template:

```text
# 000N - <Decision Title>

## Status
Proposed | Accepted | Superseded by 000N

## Context
What problem or fork in the road prompted this decision?

## Decision
What was chosen.

## Alternatives Considered
What else was on the table and why it lost.

## Consequences
What this makes easier, harder, or locks in going forward.
```

Log the ADR at the time the decision is made, not retroactively — if you're generating code that embodies an architectural decision that isn't recorded yet, write the ADR in the same pass.

---

## Maintenance Mode Triggers

| Trigger | Action |
|---|---|
| New architectural decision (queue driver, caching layer, API style, hosting change, etc.) | Write an ADR AND update the relevant section of `03-system-architecture.md`, cross-linking to the ADR |
| A previously accepted decision is reversed or replaced | Mark the old ADR `Superseded by 000N`, write the new ADR, update `03-system-architecture.md` |
| New auth method, error-handling convention, or logging change | Update the relevant subsection in `03-system-architecture.md`, add a Revision History row |

## Guardrails Specific to This Skill

- Never assume a technology choice that hasn't been confirmed (e.g. don't document "uses Redis for caching" unless that's actually true of the repo).
- Don't write an ADR for routine/reversible decisions — reserve them for choices that are genuinely expensive to change later. When in doubt, ask the user whether it's ADR-worthy.
- Cross-link `03-system-architecture.md` sections to the ADR that justified them, so a reader can find the "why" behind the "what."
