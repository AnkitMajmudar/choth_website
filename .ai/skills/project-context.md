---
name: project-context
description: >
  ALWAYS read this skill first, before any other skill in .ai/skills/, at
  the start of a new session or whenever you're unsure what this project
  is, who it's for, or what stage it's at. It answers the questions every
  other skill assumes are already known: what the project is, the business
  model, target audience, goals, out-of-scope items, tech stack, coding
  conventions, current sprint, known limitations, and upcoming milestones.
  The `documentation`, `architecture`, and `database` skills all defer to
  this file rather than repeating this information — if something here
  goes stale, fix it here, not in the other skills.
---

# Project Context Skill

## Purpose

Every other skill in `.ai/skills/` assumes the AI already knows this
project. It won't, if the session is new, if it's a different AI tool
entirely, or if it's six months from now. This file is what a competent
developer would want handed to them on day one — read it before touching
`docs/`, before generating code, before answering "should we do X or Y."

This file is a **snapshot that gets updated**, not a one-time write. Treat
stale answers here as a bug: if you notice one of these answers no longer
matches reality, flag it and update this file in the same session (per the
AI Guardrails in the `documentation` skill — don't overwrite silently,
confirm significant changes with the user first).

---

## What This Project Is

- A single-vendor clothing eCommerce website that allows customers to
  browse, search, and purchase clothing items online through a complete
  shopping experience — from product discovery through checkout and order
  tracking.
- **Owner:** personal project (not client work).
- **Business model:** direct-to-consumer online retail — revenue comes
  from selling clothing products to end customers via the website.

## Target Audience

- **Primary — Customers:** end users who browse, search, add items to
  cart, and purchase clothing through the storefront.
- **Secondary — Store Administrator:** the owner, managing products,
  categories, orders, and site content through an admin dashboard.
- **Future — Staff:** additional team members with limited admin roles
  (not in initial scope; planned for later).

## Goals

1. Professional, responsive UI that feels polished on all devices.
2. Fast, frictionless shopping experience (browse → cart → checkout).
3. Secure checkout and payment processing.
4. Easy product and order management for the administrator.
5. Scalable architecture that supports growth without major rewrites.

## Scope Boundaries

- **In scope:**
  - User authentication (registration, login, password reset)
  - Product categories and subcategories
  - Products with images and descriptions
  - Product variants (size, color, etc.)
  - Wishlist
  - Shopping cart
  - Checkout flow
  - Order management (customer-side and admin-side)
  - Payment processing — *Status: Pending Decision* (gateway not yet
    chosen; do not commit to a specific provider)
  - User profile and order history
  - Admin dashboard (products, categories, orders, customers)

- **Out of scope — do NOT build these unless explicitly requested:**
  - Multi-vendor / marketplace functionality
  - Auction system
  - Wholesale / B2B pricing
  - Native mobile application
  - Subscription / recurring billing
  - Social login (unless explicitly added later)

## Technology Stack

- **Framework:** Laravel 12.64.0 (initialized)
- **PHP:** 8.2.12
- **Frontend:** Blade templates + Tailwind CSS
- **Database:** MySQL
- **Build tool:** Vite
- **Authentication:** *Status: Pending Decision*
- **Payment gateway:** *Status: Pending Decision*
- **Admin dashboard package:** *Status: Pending Decision*

**Source of truth:** `docs/README.md`

## Coding Conventions

During Documentation Bootstrap:

- Project-wide engineering conventions will be defined in
  `docs/00-project-principles.md`.

Until that document exists:

- Follow the Laravel, Security, and UI Design skills.
- Do not invent project-specific coding conventions.
- Keep documentation synchronized with implementation.

## Current Sprint / Stage

- **Stage:** greenfield — Laravel initialized, no feature code yet.
- **Currently active:** Documentation Phase (bootstrapping `docs/`).
- **Just finished:** Laravel project initialization (v12.64.0).
- **Blocked / pending decision:**
  - Payment gateway selection
  - Authentication starter kit selection
  - Admin dashboard approach (Filament, custom Blade, etc.)

## Known Limitations

- No legacy code or existing constraints to work around.
- Several technology decisions are intentionally deferred (payments,
  auth starter, admin package) — these will be resolved during the
  Architecture phase and recorded as ADRs. Do not assume or commit to
  a choice for any item marked *Status: Pending Decision*.
- Documentation is being built before implementation — do not reference
  code that doesn't exist yet as if it does.

## Upcoming Milestones

1. Documentation (current) — `project-context`, `docs/` bootstrap
2. System Architecture — `03-system-architecture.md`, initial ADRs
3. Database Design — `04-database-design.md`, ER diagram
4. UI Design — design system, component library, page layouts
5. Authentication — registration, login, password reset
6. Product Catalog — categories, products, variants, search
7. Shopping Cart — add/remove/update, persistence
8. Checkout — address, shipping, payment integration
9. Admin Dashboard — product/order/customer management
10. Deployment — hosting, CI/CD, go-live

## Business Rules

- Single vendor only.
- Every product must belong to at least one category.
- Product prices cannot be negative.
- Products cannot be purchased if inactive.
- Orders cannot be modified after successful payment.
- Stock cannot become negative.
- Every customer account uses a unique email address.
- Coupons cannot reduce an order below ₹0.

## Confirmed Decisions

| Area | Decision |
|---|---|
| Frontend | Blade |
| Backend | Laravel |
| Database | MySQL |
| CSS | Tailwind CSS |
| Architecture | MVC + Service Layer |
| Storage | Local |
| Repository Pattern | Yes |

## Open Questions

| Area | Status |
|---|---|
| Payment Gateway | Pending Decision |
| Admin Dashboard | Pending Decision |
| Email Service | Pending Decision |
| Hosting | Pending Decision |
| Image Optimization | Pending Decision |
| Shipping Provider | Pending Decision |

## Project Preferences

- Minimal modern UI
- Mobile-first
- No unnecessary animations
- Professional enterprise appearance
- Fast page loading
- Reusable components

---

## Guardrails Specific to This Skill

- This file describes reality, not aspiration — don't write "goals" or "scope" that haven't actually been confirmed by the user.
- When starting a new client project from this framework, this is the ONE file that gets rewritten from scratch; `documentation`, `architecture`, and `database` skills should carry over largely unchanged.
- If another skill's guidance conflicts with something stated here (e.g. a scope boundary), this file wins — it's the ground truth about the project, the other skills are process/format rules.
