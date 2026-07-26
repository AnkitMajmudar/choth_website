---
name: database
description: >
  Use this skill whenever the user asks about database design documentation
  (`docs/04-database-design.md`) — table purposes, columns, relationships,
  indexes, or constraints. Also trigger whenever a migration is added,
  changed, or removed, so the design doc can be kept in sync with the
  actual schema. Shares repo layout, document template, style guide, and
  guardrails with the `documentation` skill — read that skill first if this
  is a fresh session.
---

# Database Skill

## Scope

Owns `docs/04-database-design.md` — the design-level description of the
database, kept separate from the actual migration files. This is a design
doc, not a migration: **never write raw SQL or migration code here.**

Follows the shared AI Guardrails, Stack Detection, Universal Document
Template, and Documentation Style Guide defined in the `documentation`
skill.

---

## `04-database-design.md` Contents

Using the Universal Document Template, the Details section is organized
one subsection per table:

```text
## <Table Name>

### Purpose
What this table stores and why it exists.

### Columns
List of columns (name only, or name + type if useful — not full
migration-level precision).

### Relationships
Belongs to / Has Many / Has One / Many-to-Many, referencing other tables
by name.

### Indexes
Which columns are indexed and why.

### Constraints
Foreign keys, uniqueness, not-null rules that matter for understanding
the data model.
```

Prefer a Mermaid ER-style diagram at the top of the doc summarizing
table relationships at a glance, with the per-table detail below it.

---

## Maintenance Mode Triggers

| Trigger | Action |
|---|---|
| New migration adds a table | Add a new `## <Table Name>` subsection with Purpose/Columns/Relationships/Indexes/Constraints, add a Revision History row |
| Migration modifies an existing table (adds/drops a column, changes a relationship, adds an index) | Update the relevant subsection in place — don't leave the old version alongside the new; log the change in Revision History |
| A table is dropped/deprecated | Move its subsection to a "Deprecated Tables" note at the bottom rather than deleting it outright, and log why in Revision History |

## Guardrails Specific to This Skill

- Never invent a column, relationship, or constraint that isn't actually in the migrations — this doc describes what exists, not what might be nice to have.
- If the user asks for a new table to be *designed* before any migration exists, that's fine — but mark it clearly as "Planned" in the Purpose section until the migration lands, then update the note once it's built.
- If a migration is discovered that contradicts this doc (e.g. a foreign key exists in code but isn't documented, or vice versa), flag the mismatch and reconcile in the same session rather than picking one silently.
- No raw SQL, ever — describe the design, not the implementation syntax.
