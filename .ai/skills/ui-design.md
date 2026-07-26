---
name: ui-design
description: >
  Use this skill whenever generating or reviewing UI — pages, components,
  forms, navigation, layout, or styling. Trigger for any frontend work,
  not just when the user explicitly asks about "design." Covers typography,
  spacing, color/design tokens, component conventions, responsiveness,
  accessibility, and dark mode. Read `project-context` / the
  `documentation` skill's Stack Detection first to confirm the actual
  frontend framework and CSS approach in use before applying anything here.
---

# UI Design Skill

## Before generating any UI

Detect the actual frontend stack — don't assume Blade views just because
this is a Laravel app. Check `package.json` for React/Vue/Inertia/Livewire,
and `tailwind.config.*` for the CSS approach. Apply the rules below within
whatever component model the repo already uses (React components if
Inertia+React, Blade components/partials if Blade, etc.) — this skill
governs the *design system*, not which templating approach to use.

---

## Design Tokens

Don't hardcode raw values (`#3B82F6`, `16px`) scattered through components.
Define them once — as Tailwind theme config if using Tailwind, or as CSS
custom properties otherwise — and reference the token everywhere:

- **Color**: a small named palette (primary, secondary, accent, success, warning, danger, neutral scale) — not every shade Tailwind ships with.
- **Typography**: a defined type scale (e.g. `xs/sm/base/lg/xl/2xl/3xl`) and a max of 2 font families (one for headings if it differs from body).
- **Spacing**: stick to the framework's spacing scale (Tailwind's 4px-based scale) rather than arbitrary pixel values.
- **Breakpoints**: use the framework's defaults unless the project has a documented reason to deviate — don't invent one-off breakpoints per component.

## Core Components

Keep a consistent, reusable version of each of these rather than rebuilding per page: buttons (primary/secondary/destructive/ghost variants), form inputs (text/select/checkbox/radio with consistent error-state styling), cards, navbar, footer, modal/dialog, toast/alert, pagination, empty states, loading states.

If the project uses a component library (shadcn/ui, Filament for admin, etc.), extend and theme it rather than building parallel one-off components that drift from it.

## Layout & Responsiveness

- Design mobile-first; verify every new page/component at the smallest supported breakpoint, not just desktop.
- Use the framework's grid/flex utilities consistently — don't mix approaches (e.g. CSS Grid in one component, floats in another) without reason.
- Icons: pick one icon set for the project (e.g. lucide) and stick to it — don't mix icon libraries.

## Accessibility (not optional)

- Every interactive element is keyboard-reachable and has a visible focus state.
- Every form input has an associated, programmatically-linked label — placeholder text is not a substitute for a label.
- Color is never the only signal for state (e.g. error fields also get an icon/text, not just a red border).
- Images have meaningful `alt` text; decorative images get empty `alt=""`.
- Maintain sufficient color contrast for text against its background (WCAG AA as a baseline).

## Dark Mode

If the project supports dark mode, every new token/component must define both light and dark values at the time it's created — don't ship a component in light mode only and leave dark mode as a follow-up.
If the project does not yet support dark mode, don't add it speculatively without being asked — that's a scope decision, not a default.

## Component Naming

- Match the naming convention already established in the repo's component directory. If none exists yet, use `PascalCase` file and component names, grouped by domain (`components/checkout/`, `components/admin/`) rather than by component type.

## Guardrails Specific to This Skill

- Don't invent brand colors, logos, or visual identity choices that haven't been confirmed by the user/client — ask, don't guess, on anything visually "branded."
- Don't add animation/motion beyond simple transitions unless asked — flashy motion is a scope decision, not a default.
- If an existing page doesn't follow these conventions, don't silently restyle it as a side effect of an unrelated change — flag the inconsistency and let the user decide whether it's worth a dedicated pass.
