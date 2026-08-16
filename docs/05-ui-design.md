# UI Design

## Purpose

This document defines the Cloth Web Design System and the design of
every user-facing page required by
[`02-requirements.md`](02-requirements.md). It is the authoritative
design reference for implementation — the bridge between approved
requirements/architecture and the Blade/Tailwind code that will
follow.

This is a design document. It defines visual language, tokens,
components, page layouts, responsive behavior, accessibility rules,
and interaction patterns. It does not contain implementation code,
and it does not reopen approved architecture or database decisions.

## Overview

The design is organized as: Design System first (principles, tokens,
layout, accessibility, components), then shells (Customer and Admin),
then individual pages, then cross-cutting states and interaction
patterns, then validation audits. Customer and Admin share one Design
System — they may have structurally different shells, but every
token, component, and pattern comes from the same foundation.

**One product → one design system → two experiences → many pages →
one consistent visual language.**

## Details

### Design Principles

These principles govern every design decision, in priority order:

1. **Usability over polish.** Every element must be immediately
   understandable. Never sacrifice clarity for visual effect.
2. **Clarity over cleverness.** Labels, hierarchy, and navigation
   must be self-explanatory. If a user needs instructions, the design
   has failed.
3. **Accessible by default.** WCAG 2.2 AA is the baseline, not a
   stretch goal. Color is never the only signal. Every interactive
   element has a visible focus state. Every form has visible labels.
4. **Consistent through the design system.** No page invents its own
   buttons, cards, spacing, colors, or typography. Every element
   references the shared system.
5. **Mobile-first genuinely.** Designs start at the smallest supported
   viewport (320px) and enhance upward. Mobile is not a shrunk
   desktop layout.
6. **Performance-conscious.** No unnecessary animation, decorative
   motion, autoplay, parallax, or heavy visual effects. Transitions
   are limited to state changes (hover, focus, active) and are
   functional, not decorative.
7. **Market-familiar, original in identity.** Use proven eCommerce UX
   conventions so users never need to learn unfamiliar patterns. The
   visual identity — typography, color, spacing, component styling —
   is original to Cloth Web.

*(Sources: [`project-context.md`](../.ai/skills/project-context.md)
§Project Preferences; [`00-project-principles.md`](00-project-principles.md)
§Quality Standards)*

---

### Visual Direction

Cloth Web's visual identity is defined as: **minimal, modern,
professional, restrained.** The aesthetic communicates trust and
quality without visual excess.

- **Neutral-dominant palette** — backgrounds, surfaces, and text use
  cool neutral tones. A single brand accent provides visual
  hierarchy for primary actions, active states, and key indicators.
- **Generous whitespace** — content breathes. Dense layouts are
  avoided on the customer storefront; the admin interface is
  appropriately compact but never cramped.
- **Flat with subtle depth** — elevation is communicated through
  restrained shadows, not gradients or skeuomorphism. Only
  meaningful elevation differences (cards, dropdowns, dialogs) use
  shadows.
- **No decorative animation** — state transitions (hover, focus) use
  brief, functional transitions. No autoplay carousels, parallax,
  background motion, or animation-for-effect.
- **Typographic hierarchy** — size, weight, and spacing establish
  visual hierarchy. Color is used sparingly for emphasis.
- **Consistent density** — the customer storefront is visually
  spacious; the admin interface is compact but readable. Both use
  the same spacing scale at different density levels.

---

### Design Tokens

#### Color System

All colors are defined as semantic tokens with a clear purpose. Each
token has a role — no excess colors exist.

**Structural colors** (design-system decisions, not brand-dependent):

| Token | Value | Purpose | Contrast on White |
|---|---|---|---|
| `background` | `#FFFFFF` | Page background | — |
| `surface` | `#F8FAFC` | Slightly recessed areas, alternating rows | — |
| `surface-elevated` | `#FFFFFF` + shadow-sm | Cards, elevated panels | — |
| `text-primary` | `#1E293B` | Primary body text, headings | ≈ 12.6:1 ✓ |
| `text-secondary` | `#475569` | Secondary text, descriptions | ≈ 7.2:1 ✓ |
| `text-muted` | `#64748B` | Metadata, captions, timestamps | ≈ 4.7:1 ✓ |
| `border` | `#E2E8F0` | Default borders, dividers | — |
| `border-strong` | `#CBD5E1` | Emphasized borders, input borders | — |
| `disabled-bg` | `#F1F5F9` | Disabled element backgrounds | — |
| `disabled-text` | `#94A3B8` | Disabled text (WCAG exempts disabled) | ≈ 3.1:1 (exempt) |
| `overlay` | `#000000` at 50% opacity | Dialog/modal backdrop | — |

**Semantic state colors** (structural — always paired with icon + text):

| Token | Foreground | Background | Icon | Contrast (fg on white) |
|---|---|---|---|---|
| `success` | `#15803D` | `#F0FDF4` | Checkmark (✓) | ≈ 5.1:1 ✓ |
| `warning` | `#92400E` | `#FEFCE8` | Triangle (⚠) | ≈ 7.1:1 ✓ |
| `error` | `#B91C1C` | `#FEF2F2` | Circle-X (✕) | ≈ 5.7:1 ✓ |
| `info` | `#1D4ED8` | `#EFF6FF` | Info circle (ℹ) | ≈ 5.1:1 ✓ |

**Focus indicator:**

| Token | Value | Purpose |
|---|---|---|
| `focus-ring` | `#2563EB` | Visible keyboard focus ring (2px, 2px offset) |

**Brand-dependent colors** — `Pending Owner Review`:

| Token | Purpose | Status |
|---|---|---|
| `primary` | Primary brand color — CTAs, links, active nav, selected states | Pending Owner Review |
| `primary-hover` | Hover state for primary elements | Derived from `primary` — pending |
| `primary-active` | Active/pressed state | Derived from `primary` — pending |
| `primary-subtle` | Light tint for selected backgrounds, soft highlights | Derived from `primary` — pending |

> **Design system note:** The structural design system (layouts,
> components, spacing, typography, accessibility, responsive behavior)
> is fully defined without the brand color. Once the owner confirms
> the primary brand color, the `primary-*` tokens are populated and
> every component that references them inherits the brand identity
> consistently across the entire product. No per-page color adjustment
> is needed.

**Dark mode** is not in current scope per
[`00-project-principles.md`](00-project-principles.md) §Notes. If
added in the future, every token above must define a dark-mode
counterpart at the time of introduction.

#### Typography

**Font family:** System font stack — no external font dependency.

```
font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto,
             'Helvetica Neue', Arial, sans-serif;
```

This is a structural decision (fastest possible loading, no network
dependency, consistent across platforms). A branded web font (e.g.,
Inter, Plus Jakarta Sans) may be introduced with owner approval —
marked as `Pending Owner Review`.

**Type scale:**

| Token | Size | Weight | Line Height | Usage |
|---|---|---|---|---|
| `display` | 1.875rem (30px) | 700 | 1.2 | Page hero headings (home, confirmation) |
| `heading-1` | 1.5rem (24px) | 700 | 1.25 | Page titles |
| `heading-2` | 1.25rem (20px) | 600 | 1.3 | Section headings |
| `heading-3` | 1.125rem (18px) | 600 | 1.35 | Subsection headings, card titles |
| `body` | 1rem (16px) | 400 | 1.5 | Body text |
| `body-medium` | 1rem (16px) | 500 | 1.5 | Emphasized body text |
| `small` | 0.875rem (14px) | 400 | 1.4 | Labels, form text, table cells |
| `small-medium` | 0.875rem (14px) | 500 | 1.4 | Button text, nav items, active labels |
| `caption` | 0.75rem (12px) | 400 | 1.4 | Metadata, timestamps, helper text |
| `price-large` | 1.5rem (24px) | 700 | 1.2 | Product detail price |
| `price-standard` | 1.125rem (18px) | 600 | 1.2 | Product card price, cart line price |
| `price-small` | 0.875rem (14px) | 600 | 1.2 | Subtotals, minor pricing |

Customer and admin share the identical type scale. The admin interface
may use `small` more frequently for information density, but the same
tokens apply.

#### Spacing Scale

Based on a 4px base unit. No arbitrary values outside this scale.

| Token | Value | Common Usage |
|---|---|---|
| `space-0` | 0 | — |
| `space-1` | 0.25rem (4px) | Tight inner padding, icon-to-text gap |
| `space-2` | 0.5rem (8px) | Input padding, badge padding |
| `space-3` | 0.75rem (12px) | Small component spacing |
| `space-4` | 1rem (16px) | Standard component spacing, card padding |
| `space-5` | 1.25rem (20px) | Section inner spacing |
| `space-6` | 1.5rem (24px) | Card padding (desktop), section gaps |
| `space-8` | 2rem (32px) | Section spacing |
| `space-10` | 2.5rem (40px) | Major section gaps |
| `space-12` | 3rem (48px) | Page section spacing |
| `space-16` | 4rem (64px) | Top-level section spacing |

#### Border Radius

| Token | Value | Usage |
|---|---|---|
| `radius-none` | 0 | — |
| `radius-sm` | 0.25rem (4px) | Badges, small chips |
| `radius-md` | 0.375rem (6px) | Buttons, inputs, cards |
| `radius-lg` | 0.5rem (8px) | Dialogs, large panels |
| `radius-full` | 9999px | Avatars, circular buttons, pill badges |

#### Shadows

Restrained — only for meaningful elevation differences.

| Token | Value | Usage |
|---|---|---|
| `shadow-none` | none | Flat elements |
| `shadow-sm` | `0 1px 2px 0 rgba(0,0,0,0.05)` | Cards, elevated surfaces |
| `shadow-md` | `0 4px 6px -1px rgba(0,0,0,0.1)` | Dropdowns, popovers |
| `shadow-lg` | `0 10px 15px -3px rgba(0,0,0,0.1)` | Dialogs, modals |

---

### Layout System

#### Content Container

| Property | Value | Rationale |
|---|---|---|
| Max width | 1280px | Comfortable reading/browsing on wide screens without over-stretching content |
| Page gutters (compact) | `space-4` (16px) each side | Prevents content from touching viewport edges on mobile |
| Page gutters (wide) | `space-6` (24px) each side | Wider gutters on desktop for breathing room |
| Centering | Horizontal auto-margin | Container is always centered within the viewport |

**Full-width exceptions:** The customer header/navigation spans the
full viewport width; its inner content is constrained to the
container max-width. Admin sidebar extends full-height outside the
content container.

#### Grid System

Product grids, card layouts, and multi-column forms use a flexible
grid. Column count is determined by content needs and viewport width.

| Context | Compact (< 768px) | Standard (768–1023px) | Expanded (≥ 1024px) |
|---|---|---|---|
| Product grid | 2 columns | 3 columns | 4 columns |
| Category cards | 2 columns | 3 columns | 4 columns |
| Admin card grid | 1 column | 2 columns | 3–4 columns |
| Form fields | 1 column | 2 columns where logical | 2 columns where logical |
| Checkout layout | Single column | Two columns (form + summary) | Two columns (form + summary) |

Grid gap: `space-4` on compact, `space-6` on standard/expanded.

#### Responsive Strategy

Responsive behavior is driven by content and usability needs — the
following transitions occur at the viewport widths where the layout
genuinely needs to change.

**Transition 1: 768px** (Compact → Standard)

This transition addresses the point where horizontal space becomes
sufficient for side-by-side layouts:

- Customer navigation: mobile menu → horizontal desktop navigation
- Product detail: stacked (image above info) → side-by-side
- Product grid: 2 columns → 3 columns
- Data tables: card/list presentation → full table
- Checkout: stacked → two-column (form + summary)
- Forms: single-column → multi-column where appropriate
- Filters: mobile drawer/overlay → visible sidebar
- Search: icon-trigger → visible search input in header

**Transition 2: 1024px** (Standard → Expanded)

This transition addresses desktop-width content and admin sidebar:

- Admin sidebar: overlay/collapsible → fixed visible sidebar
- Product grid: 3 columns → 4 columns
- Content area reaches comfortable density with sidebar present
- Admin data views gain additional horizontal space

**Minimum supported width:** 320px (per NFR-002).

**Touch targets:** All interactive elements maintain a minimum
44×44px touch target area on compact viewports.

---

### Accessibility Strategy

Accessibility is embedded in the design system — not a separate
checklist. The target is **WCAG 2.2 Level AA** for both customer and
admin interfaces.

#### Color and Contrast

**Contrast requirements met by token selection:**
- Normal text (< 18pt): ≥ 4.5:1 — `text-primary` (12.6:1),
  `text-secondary` (7.2:1), `text-muted` (4.7:1) all pass.
- Large text (≥ 18pt bold or ≥ 24pt): ≥ 3:1 — all text tokens pass.
- Semantic foreground colors on white: `success` (5.1:1), `warning`
  (7.1:1), `error` (5.7:1), `info` (5.1:1) all pass normal-text
  threshold.
- Disabled elements are exempt from contrast requirements per WCAG.

**Color is never the sole signal:** Every important state combines
color with at least one additional cue:

| State | Color | Additional Cue |
|---|---|---|
| Error | `error` red | ✕ icon + error message text |
| Success | `success` green | ✓ icon + success message text |
| Warning | `warning` amber | ⚠ icon + warning message text |
| Info | `info` blue | ℹ icon + info message text |
| Selected variant | `primary` highlight | Border change + checkmark icon |
| Out of stock | `text-muted` | Strikethrough + "Out of Stock" label |
| Active nav item | `primary` color | Bold weight + bottom/left border |
| Disabled | `disabled-text` | Reduced opacity + cursor change |
| Order status | Status color | Status label text + status icon |
| Coupon valid/invalid | Success/Error color | ✓/✕ icon + validation text |
| Required field | — | Asterisk (*) + "Required" label |
| Focus | `focus-ring` | 2px visible ring offset |

#### Color-Vision Deficiency Strategy

The design is evaluated against protanopia, deuteranopia, and
tritanopia to ensure functionality without normal color perception:

- **Red-green confusion** (protanopia/deuteranopia): Error vs. success
  states are distinguished by icon shape (✕ vs. ✓) and label text
  ("Error" vs. "Success"), not by color alone.
- **Blue-yellow confusion** (tritanopia): Warning vs. info states are
  distinguished by icon shape (⚠ vs. ℹ) and label text.
- **Product color variants:** Every color swatch displays its color
  name as a text label. Selection is indicated by border + checkmark,
  not by color perception. Unavailability is indicated by
  strikethrough + "Unavailable" text, not color dimming alone.
- **Order status indicators:** Each status has a unique label plus a
  unique icon, not just a colored dot. A user who cannot perceive
  status colors can still read "Shipped" and see a truck icon.
- **Inventory indicators:** "In Stock" / "Low Stock" / "Out of Stock"
  are always textual labels, never color-only dots.

#### Keyboard Navigation

- Every interactive element (links, buttons, inputs, selects,
  checkboxes, radios, tabs, dialog controls, table row actions) is
  reachable via Tab key.
- The focus ring (`focus-ring` token, 2px solid, 2px offset) is
  clearly visible on all surfaces — light backgrounds, card surfaces,
  and overlay backgrounds.
- Focus order follows visual layout order — no unexpected jumps.
- Dialogs trap focus while open; closing returns focus to the
  triggering element.
- Dropdown menus support arrow-key navigation.
- Escape closes open menus, dropdowns, and dialogs.

#### Form Accessibility

- Every input has a visible `<label>` element — placeholder text is
  supplementary, never a label replacement.
- Required fields are indicated with an asterisk (*) and the word
  "Required" (or equivalent SR text), not color alone.
- Validation errors appear directly adjacent to the invalid input,
  with `error` color + ✕ icon + error message text.
- Error messages are programmatically associated with their input
  (via `aria-describedby` or equivalent).
- Success feedback (e.g., "Address saved") uses `success` color +
  ✓ icon + text.
- Disabled inputs are visually distinguished (reduced contrast,
  `disabled-bg`) and programmatically disabled.
- Form groups (e.g., variant selectors, address fields) use
  appropriate grouping.

---

### Shared Component Library

Components are defined once and used consistently across customer
and admin. No per-page component redesign is permitted.

#### Buttons

**Purpose:** Trigger actions — submissions, navigation, confirmations,
deletions.

| Variant | Background | Text | Border | Usage |
|---|---|---|---|---|
| Primary | `primary` | White | None | Main CTAs: Add to Cart, Place Order, Save |
| Secondary | Transparent | `text-primary` | `border-strong` | Secondary actions: Cancel, Reset, View |
| Destructive | `error` bg | White | None | Dangerous actions: Delete, Remove |
| Ghost | Transparent | `text-secondary` | None | Tertiary actions: text links, dismiss |
| Disabled | `disabled-bg` | `disabled-text` | None | Any button when action unavailable |

**States:** Default, Hover (slight darkening), Active (further
darkening), Focus (focus-ring), Loading (spinner icon replaces text),
Disabled.

**Sizes:** Default (14px text, `space-2` vertical / `space-4`
horizontal padding), Small (12px text, reduced padding for admin
compact contexts).

**Radius:** `radius-md`.

**Accessibility:** Button text describes the action. Icon-only buttons
include `aria-label`. Focus ring visible.

#### Form Inputs

**Purpose:** Collect user text, email, password, and multiline input.

**Anatomy:** Visible label above → input field → helper text or
error message below.

**States:**
- Default: `border-strong` border, `background` fill
- Focus: `focus-ring` ring, `border-strong` border
- Error: `error` border, ✕ icon, error message in `error` color
- Disabled: `disabled-bg` fill, `disabled-text`, not focusable
- Filled: Same as default, with user-entered text

**Radius:** `radius-md`. **Typography:** `small` for input text.

#### Select

**Purpose:** Single selection from a list.

**Anatomy:** Label above → select field with chevron → helper/error
below. Same states as form inputs.

#### Checkbox and Radio

**Purpose:** Multi-select (checkbox) or single-select (radio).

**Anatomy:** Visual indicator + label text, same row.

**States:** Unchecked, Checked (with checkmark/dot using `primary`
color + visible mark), Disabled, Focus.

**Accessibility:** Label is clickable/tappable. Focus ring on the
indicator element.

#### Badge

**Purpose:** Status labels, counts, category tags.

| Variant | Background | Text |
|---|---|---|
| Neutral | `surface` | `text-secondary` |
| Success | `success` bg | `success` text |
| Warning | `warning` bg | `warning` text |
| Error | `error` bg | `error` text |
| Info | `info` bg | `info` text |

**Radius:** `radius-sm` (rectangular) or `radius-full` (pill).

**Typography:** `caption`, `small-medium` weight.

#### Alert

**Purpose:** Persistent contextual messages — errors, warnings,
success confirmations, informational notices.

**Anatomy:** Icon + message text + optional dismiss action, within a
colored background strip.

| Variant | Background | Border | Icon | Text Color |
|---|---|---|---|---|
| Success | `success` bg | `success` left border | ✓ | `success` fg |
| Warning | `warning` bg | `warning` left border | ⚠ | `warning` fg |
| Error | `error` bg | `error` left border | ✕ | `error` fg |
| Info | `info` bg | `info` left border | ℹ | `info` fg |

**Accessibility:** Icon + text + color — never color alone.

#### Toast / Feedback

**Purpose:** Transient feedback for completed actions — "Item added to
cart," "Address saved," "Product updated."

**Behavior:** Appears at the top of the viewport, auto-dismisses
after ~5 seconds, includes manual dismiss.

**Anatomy:** Same variant system as Alert (Success/Error/Warning/Info),
but overlaid and temporary.

**Accessibility:** Announced to screen readers via live region.

#### Card

**Purpose:** Content container with subtle elevation.

**Anatomy:** Background (`surface-elevated`), `shadow-sm`, `radius-md`,
`space-4` padding (compact) / `space-6` padding (standard+).

**Variants:** Default (content card), Interactive (hover state with
slightly increased shadow — used for product cards, clickable items).

#### Product Card

**Purpose:** Display a product in a grid listing.

**Anatomy (vertical stack):**
1. Product image (aspect ratio maintained, fills card width)
2. Product name (`heading-3` or `body-medium`)
3. Price (`price-standard`)
4. Stock indicator (text label: "In Stock" / "Out of Stock")
5. Wishlist toggle (heart icon with accessible label)

**States:**
- Default, Hover (subtle shadow increase)
- Out of stock: image at reduced opacity, "Out of Stock" badge
  overlay, add-to-cart disabled
- In wishlist: filled heart icon

**Accessibility:** Card is a link to product detail. Wishlist toggle
is a separate focusable button with `aria-label` ("Add to
wishlist" / "Remove from wishlist"). Stock state is textual.

#### Price Display

**Purpose:** Consistent currency formatting throughout.

**Format:** `₹X,XX,XXX` (INR with Indian numbering — lakhs/crores).
All prices are displayed in Indian Rupees (₹) per project assumptions.

**Variants:**
- Regular price: `price-standard`, `text-primary`
- Discounted original: `price-small`, `text-muted`, strikethrough
- Cart line total: `price-standard`, `body-medium` weight
- Order total: `price-large`, `heading-1` weight

#### Breadcrumbs

**Purpose:** Navigation trail showing the user's current position.

**Anatomy:** Home > Category > Subcategory > Current Page. Separator:
"/" or ">". Last item is not a link.

**Accessibility:** Wrapped in `<nav aria-label="Breadcrumb">`.

#### Pagination

**Purpose:** Navigate multi-page listings.

**Anatomy:** Previous button, page numbers (with ellipsis for gaps),
Next button. Current page is visually distinct (bold, `primary`
background if brand color available, otherwise `border-strong`
underline).

**Accessibility:** Current page indicated with `aria-current="page"`.

#### Data Table

**Purpose:** Structured data display in admin and order views.

**Anatomy:** Header row → data rows → optional footer/pagination.

**States:** Default, Hover row highlight (`surface`), Selected row
(if applicable), Empty state ("No items found" message).

**Responsive behavior:** At compact viewports (< 768px), tables
transform to a card/list presentation where each row becomes a
stacked card with label-value pairs. Header row is hidden; labels
are repeated per card.

**Accessibility:** Proper `<table>`, `<thead>`, `<th scope>`,
`<tbody>` structure. Responsive card view maintains label-value
association.

#### Dialog / Modal

**Purpose:** Overlay for confirmations, critical inputs, and focused
tasks.

**Anatomy:** Overlay backdrop (`overlay` token), centered dialog
panel (`surface-elevated`, `shadow-lg`, `radius-lg`), title, content,
action buttons.

**Confirmation variant:** Title + message + Confirm (Primary or
Destructive) + Cancel (Secondary) buttons.

**Responsive:** On compact viewports, dialogs expand to near
full-width with bottom-anchoring for reachability.

**Accessibility:** Focus trapped within dialog. Escape closes. Focus
returns to trigger on close. Title serves as dialog label.

#### Loading States

**Purpose:** Indicate content is being loaded.

**Variants:**
- **Skeleton:** Gray pulsing rectangles matching the content's
  expected layout (product card skeleton, table row skeleton).
- **Spinner:** Small circular indicator for inline actions (button
  loading state).

**Accessibility:** `aria-busy="true"` on loading containers.
Screen reader announcement when loading completes.

#### Empty States

**Purpose:** Display when a list or container has no items.

**Anatomy:** Centered icon + message text + optional action button.

**Examples:**
- Empty cart: Shopping bag icon + "Your cart is empty" + "Continue
  Shopping" button
- Empty wishlist: Heart icon + "Your wishlist is empty" + "Browse
  Products" button
- No search results: Search icon + "No products found for '[query]'"
  + "Clear search" link
- No orders: Package icon + "You haven't placed any orders yet" +
  "Start Shopping" button
- Admin empty list: Appropriate icon + "No [items] yet" + "Create
  [Item]" button

#### Error States

**Purpose:** Display when an operation fails or a page cannot load.

**Page-level errors** (404, 403, 500): Branded error pages — Cloth
Web header/footer, centered error icon + error title + helpful
message + navigation options. Never expose stack traces, framework
errors, SQL errors, or debug information.

**Inline errors:** Alert component (Error variant) with specific
error message.

| Error Page | Title | Message | Action |
|---|---|---|---|
| 404 | Page not found | "The page you're looking for doesn't exist." | "Go to Home" |
| 403/401 | Access denied | "You don't have permission to view this page." | "Go to Home" / "Log in" |
| 500 | Something went wrong | "We're experiencing an issue. Please try again." | "Go to Home" / "Retry" |
| Payment failure | Payment unsuccessful | "Your payment could not be processed." | "Try Again" / "Return to Cart" |

---

### Customer Shell

The Customer Shell wraps every customer-facing page. It provides
consistent brand presence, navigation, and utility access.

**Header (full width, content constrained):**

```text
┌──────────────────────────────────────────────────┐
│  [Logo/Brand]   [Nav: Categories]   [Search] [♡ Wishlist] [👤 Account] [🛒 Cart (count)] │
└──────────────────────────────────────────────────┘
```

- **Logo/Brand:** `Pending Owner Review` — text treatment or
  logo mark. Links to home.
- **Category navigation:** Top-level categories as horizontal links.
  Subcategories appear on hover/click as a dropdown. On compact
  viewports, moves to mobile menu.
- **Search:** On expanded viewports, visible input in header. On
  compact viewports, search icon triggers an expandable search
  overlay.
- **Utility icons:** Wishlist (heart), Account (user), Cart (bag/cart
  with item count badge). Each has an accessible label.

**Mobile navigation (compact < 768px):**

- Hamburger menu icon in header
- Opens full-height slide-in panel from left
- Contains: category navigation (expandable subcategories), account
  links, wishlist link
- Search remains accessible via header search icon
- Cart icon remains visible in header

**Main content area:** Constrained to max-width container. Page
content renders here.

**Footer (full width, content constrained):**

- Minimal footer with copyright, essential links (if any static pages
  are added in the future)
- On compact viewports, footer links stack vertically

**Notifications/Toasts:** Toast messages appear at the top center,
above all content, auto-dismiss after 5 seconds.

---

### Admin Shell

The Admin Shell wraps every admin page. It provides efficient
navigation and workspace organization.

**Structure:**

```text
┌────────────────────────────────────────────────┐
│  [Logo]    [Admin Title]         [Admin User ▼] │
├──────────┬─────────────────────────────────────┤
│ Sidebar  │  Page Title + Breadcrumbs           │
│          │─────────────────────────────────────│
│ Dashboard│  Main Content Area                  │
│ Products │                                     │
│ Categories│                                    │
│ Orders   │                                     │
│ Customers│                                     │
│ Inventory│                                     │
│ Coupons  │                                     │
│          │                                     │
│ ──────── │                                     │
│ Storefront→                                    │
│ Logout   │                                     │
└──────────┴─────────────────────────────────────┘
```

**Sidebar (expanded ≥ 1024px):**
- Fixed left sidebar, `surface` background
- Navigation items with icons + labels
- Active item: `primary` left border + bold text (or `primary`
  background tint if brand color available)
- Sections: main nav items, divider, utility items (View Storefront,
  Logout)

**Sidebar (compact < 1024px):**
- Collapsed or hidden. Opened via hamburger icon in header.
- Overlay panel with same content.

**Page header:**
- Page title (`heading-1`) + breadcrumbs
- Primary action button aligned right (e.g., "Add Product")

**Content area:** Constrained within remaining width, scrollable.
Cards and tables use full available width.

**Typography, colors, spacing, buttons, forms, cards, tables, badges,
alerts, dialogs, and focus styles** are identical to the customer
experience — sourced from the same design token system.

---

### Customer Pages

Every page below uses the Customer Shell. Components reference the
shared library above. No page invents custom elements.

#### Home / Storefront

**Purpose:** Entry point. Category discovery, featured product
browsing, search entry.

**User goal:** Quickly find products to browse — by category, by
search, or by featured selection.

**Information hierarchy:**
1. Category navigation (via header)
2. Hero/banner area — seasonal/featured messaging (simple static
   image + text overlay or text-only banner; no carousel)
3. Featured categories section (category card grid)
4. Featured/new products section (product card grid)

**Layout:** Full-width hero, constrained content sections below.
Product grid per responsive grid table.

**Responsive:** Hero image scales down; category cards stack to 2-col
on compact. Product grid follows grid rules.

**SEO:** Single `<h1>` for the page. Category links are crawlable
`<a>` elements.

**States:**
- Loading: Skeleton placeholders for product cards
- Error: "Unable to load products" alert with retry option

#### Category Listing

**Purpose:** Browse products within a selected category.

**User goal:** See all products in this category, with navigation
to subcategories.

**Information hierarchy:**
1. Breadcrumbs (Home > Category)
2. Category title (`heading-1`) + optional description
3. Subcategory links/chips (if applicable)
4. Sort control (dropdown: "Newest," "Price: Low to High," "Price:
   High to Low")
5. Product grid
6. Pagination

**Layout:** Breadcrumbs → title → subcategories → sort/filter bar →
product grid → pagination. All within content container.

**Responsive:** Product grid follows grid rules. Sort control
is a dropdown on all viewports.

**States:**
- Loading: Product card skeletons
- Empty: "No products in this category" empty state
- Subcategory empty: Same empty state treatment

#### Search Results

**Purpose:** Display products matching a keyword search (FR-009).

**User goal:** Find specific products by name or description.

**Information hierarchy:**
1. Search query echo ("Results for '[query]'")
2. Results count
3. Product grid
4. Pagination

**Layout:** Same structure as category listing, minus subcategory
chips.

**Interaction:** Search is submitted via the header search input.
Results page is a standard server-rendered page.

**States:**
- Loading: Product card skeletons
- Empty: "No products found for '[query]'" empty state with
  suggestions ("Check spelling" / "Try broader terms" / "Browse
  categories")

#### Product Detail

**Purpose:** Full product information, variant selection, add to cart
(FR-008, FR-010, FR-015).

**User goal:** Evaluate the product and purchase it.

**Information hierarchy:**
1. Breadcrumbs (Home > Category > Product Name)
2. Image gallery (primary)
3. Product name (`heading-1`)
4. Price (`price-large`)
5. Stock availability (text label)
6. Variant selectors (size, color)
7. Quantity selector
8. Add to Cart button (Primary) / Wishlist button (Secondary/icon)
9. Product description (`body`)

**Image gallery:**
- Primary image displayed large
- Thumbnail strip below (or beside on wide viewports)
- Clicking a thumbnail swaps the primary image
- On compact: horizontal scrollable thumbnails below primary image

**Variant selection — size:**
- Button group (S, M, L, XL, etc.)
- Selected: `primary` border + bold (or checkmark if brand color
  pending)
- Unavailable/out-of-stock: muted text + strikethrough + disabled,
  with "Unavailable" tooltip/text

**Variant selection — color:**
- Color swatches with text label below each swatch
- Selected: visible border change + checkmark overlay
- Unavailable: swatch with diagonal line overlay + "Unavailable"
  text
- **Accessibility:** Every swatch has an accessible name (the color
  name). Selection state is indicated by border + checkmark, never
  color perception alone. A user who cannot distinguish swatch colors
  can still read the color name label.

**Responsive:** On compact viewports, image gallery stacks above
product info. Thumbnails become horizontally scrollable strip. On
standard/expanded, side-by-side (image left, info right).

**States:**
- Loading: Skeleton for image + info sections
- Product not found: 404 error page
- Inactive product: Not reachable via storefront navigation (handled
  at data access level per architecture); if URL accessed directly,
  shows 404
- Variant out of stock: Variant selector shows unavailable state;
  Add to Cart remains enabled for other variants
- All variants out of stock: Add to Cart disabled, "Currently
  Unavailable" message

#### Cart

**Purpose:** Review items before checkout (FR-018).

**User goal:** Verify items, quantities, and total before proceeding.

**Information hierarchy:**
1. Page title ("Shopping Cart") + item count
2. Cart items list
3. Each item: image thumbnail, product name (linked), variant,
   unit price, quantity control, line total, remove button
4. Cart summary: subtotal
5. "Proceed to Checkout" button (Primary)
6. "Continue Shopping" link (Ghost)

**Quantity control:** Stepper (−/+ buttons around a numeric display).
Quantity cannot go below 1 (remove instead). Quantity cannot exceed
stock.

**Interaction:** Quantity changes and item removal update the cart
without a full page reload (progressive enhancement candidate —
technology unspecified). Price totals update accordingly.

**Responsive:** On compact viewports, cart items stack as cards
(image + name + variant stacked, price + quantity + remove as a
row below). On wider viewports, horizontal layout per item.

**States:**
- Loading: Skeleton for cart items
- Empty cart: Empty state (bag icon + "Your cart is empty" +
  "Continue Shopping" button)
- Item unavailable (product deactivated/deleted since adding):
  Alert on affected item + "This item is no longer available" +
  remove option
- Stock insufficient: Warning on affected item + "Only X available"

#### Checkout

**Purpose:** Complete the purchase (FR-020–FR-025).

**User goal:** Enter shipping, apply discount, review, and pay —
quickly and confidently.

**Information hierarchy:**
1. Page title ("Checkout")
2. Shipping address section
3. Coupon section
4. Order summary section
5. Payment section
6. "Place Order" button (Primary)

**Shipping address (FR-020):**
- If saved addresses exist: selectable card list + "Use a different
  address" expansion
- New address form: full address fields (recipient name, phone,
  address lines, city, state, postal code, country)
- Required fields marked with asterisk + "Required"

**Coupon (FR-021):**
- Text input + "Apply" button (Secondary)
- Valid coupon: Success alert with coupon code and discount amount
  displayed
- Invalid/expired coupon: Error alert with message
- Applied discount reflected in order summary

**Order summary (FR-022):**
- Compact item list (name, variant, qty, line total)
- Subtotal
- Discount (if coupon applied, shown as negative)
- Total (prominent, `price-large`)
- Shipping address summary

**Payment (FR-023):**
- Payment section appearance depends on the pending payment gateway
  decision. The design provides a clearly labeled "Payment" section
  with space for the gateway's UI (redirect or embedded form).
- Payment provider remains `Pending Decision` — this section will be
  refined once the provider is selected.

**Responsive:** On compact viewports, all sections stack vertically
in order. On standard/expanded, two-column layout: left column
(shipping + coupon + payment), right column (order summary — sticky
on scroll).

**States:**
- Loading: Skeleton for saved addresses
- Validation errors: Inline per field (error border + ✕ icon +
  message)
- Coupon invalid: Error alert below coupon input
- Coupon valid: Success alert below coupon input
- Stock depleted at checkout: Error alert listing affected items +
  "Return to Cart" action
- Payment failure: Error alert with message + "Try Again" option
- Processing: "Place Order" button shows loading spinner, disabled

#### Order Confirmation

**Purpose:** Confirm successful order (FR-024).

**User goal:** See confirmation that the order was placed, with a
reference number and summary.

**Information hierarchy:**
1. Success icon (✓) + "Order Confirmed" (`display` heading)
2. Order reference number (prominent, copyable)
3. Order summary (items, quantities, totals)
4. Shipping address
5. "View Order Details" link
6. "Continue Shopping" button

**States:** This page appears only after successful payment. No
error states on this page.

#### Order History

**Purpose:** List all past orders (FR-026).

**User goal:** Find a specific order, check status.

**Information hierarchy:**
1. Page title ("My Orders")
2. Order list, sorted most recent first
3. Each order: reference number, date, total, status badge
4. Pagination

**Responsive:** On compact viewports, each order is a card. On
standard/expanded, a data table.

**States:**
- Loading: Skeleton rows/cards
- Empty: "No orders yet" empty state + "Start Shopping" button

#### Order Detail

**Purpose:** Full order information with status tracking (FR-027,
FR-028).

**User goal:** Check order status, review what was ordered.

**Information hierarchy:**
1. Breadcrumbs (My Orders > Order #[reference])
2. Order reference + date
3. Status indicator (current status badge + status timeline)
4. Order items list (name, variant, qty, unit price, line total)
5. Price summary (subtotal, discount, total)
6. Shipping address
7. Payment status

**Status timeline:** Vertical timeline showing status progression
(Confirmed → Preparing → Shipped → Delivered), with the current
status highlighted. Each step shows the date/time it occurred. Uses
icon + text label + color, consistent with accessibility strategy.

**Responsive:** Timeline stacks vertically on all viewports. Items
list follows table/card responsive pattern.

#### Wishlist

**Purpose:** View and manage saved products (FR-011–FR-014).

**User goal:** Review saved items, add to cart or remove.

**Information hierarchy:**
1. Page title ("My Wishlist") + item count
2. Product grid (same product card as catalog, with additional
   actions)
3. Per item: "Add to Cart" button + "Remove" button

**Interaction:** "Add to Cart" prompts variant selection if the
product has variants (either inline or via navigation to product
detail). "Remove" removes immediately (progressive enhancement
candidate).

**Responsive:** Product grid follows grid rules.

**States:**
- Loading: Product card skeletons
- Empty: "Your wishlist is empty" empty state + "Browse Products"
  button
- Product unavailable: Card shows "No longer available" badge +
  "Remove" option only

#### Registration

**Purpose:** Create a customer account (FR-001).

**User goal:** Sign up quickly.

**Information hierarchy:**
1. Page title ("Create Account")
2. Name input
3. Email input
4. Password input (with strength indicator or requirements listed)
5. "Create Account" button (Primary)
6. "Already have an account? Log in" link

**Layout:** Centered single-column form, narrow max-width (~400px).

**States:**
- Validation errors: Inline per field
- Email already registered: Error on email field ("An account with
  this email already exists")
- Success: Redirect to authenticated experience (or confirmation
  message)

#### Login

**Purpose:** Authenticate a customer (FR-002).

**User goal:** Log in quickly.

**Information hierarchy:**
1. Page title ("Log In")
2. Email input
3. Password input
4. "Log In" button (Primary)
5. "Forgot password?" link
6. "Don't have an account? Register" link

**Layout:** Centered single-column form, narrow max-width (~400px).

**States:**
- Validation errors: Inline per field
- Invalid credentials: Generic error alert ("Invalid email or
  password") — never reveals which field was wrong
- Success: Redirect to previously intended page or home

#### Password Reset

**Purpose:** Reset forgotten password (FR-004).

**User goal:** Regain account access.

**Flow — two pages:**
1. **Request page:** Email input + "Send Reset Link" button →
   success message ("If an account exists with this email, you'll
   receive a reset link")
2. **Reset page:** New password input + Confirm password input +
   "Reset Password" button → success message + redirect to login

**Layout:** Centered single-column form, narrow max-width (~400px).

**Security UX:** The request page does not confirm or deny whether
the email exists (prevents enumeration).

#### Profile

**Purpose:** View and update account information (FR-005).

**User goal:** Update name, email, or password.

**Information hierarchy:**
1. Page title ("My Profile")
2. Profile information section (name, email — editable form)
3. Change password section (separate form: current password, new
   password, confirm new password)
4. "Save" buttons per section

**Layout:** Single-column form sections within content container.

**States:**
- Validation errors: Inline per field
- Success: Toast ("Profile updated successfully")
- Email change with duplicate: Error on email field

#### Saved Addresses

**Purpose:** Manage shipping addresses (FR-006).

**User goal:** Add, edit, or remove saved addresses.

**Information hierarchy:**
1. Page title ("Saved Addresses")
2. Address card grid (each card: address summary, "Edit" / "Delete"
   actions, "Default" badge if applicable)
3. "Add New Address" button (Primary)

**Address form** (add/edit): Full address fields in a dialog or
dedicated form section.

**Responsive:** Address cards in 1-column on compact, 2-column on
standard/expanded.

**States:**
- Loading: Skeleton cards
- Empty: "No saved addresses" empty state + "Add Address" button
- Delete confirmation: Confirmation dialog
- Success: Toast ("Address saved" / "Address deleted")

---

### Admin Pages

Every page below uses the Admin Shell. Components reference the
shared library.

#### Admin Dashboard

**Purpose:** Operational overview (FR-046).

**User goal:** Quickly assess store status — recent orders, low stock,
key metrics.

**Information hierarchy:**
1. Summary metric cards (total orders, total customers, total
   products, total revenue — `heading-2` numbers with `caption`
   labels)
2. Recent orders table (last 5–10, with reference, customer, total,
   status, date)
3. Low stock alerts (products/variants approaching zero stock)

**Layout:** Metric cards in a horizontal grid (4-col expanded, 2-col
standard, 1-col compact). Tables below.

**States:**
- Loading: Skeleton metric cards + table rows
- No recent orders: "No orders yet" in the orders section

#### Product Management

**List page:**

**Purpose:** View, filter, and manage all products (FR-029–FR-031).

**Information hierarchy:**
1. Page title ("Products") + "Add Product" button (Primary)
2. Filter/search bar (search by name, filter by status: All/Active/
   Inactive)
3. Products table (columns: image thumbnail, name, price, status
   badge, stock summary, actions)
4. Pagination

**Actions per row:** Edit (link to edit page), Toggle Active/Inactive
(with confirmation dialog).

**Responsive:** Table → card presentation on compact viewports.

**Create / Edit page:**

**Purpose:** Create or edit a product (FR-029, FR-030, FR-032,
FR-033).

**Information hierarchy:**
1. Page title ("Add Product" / "Edit Product") + breadcrumbs
2. Product information section: Name, slug (auto-generated), description
   (textarea), price (numeric input, displayed in ₹), active/inactive
   toggle
3. Category assignment: Multi-select checkboxes from available
   categories (enforces BC-02 — at least one required)
4. Images section (FR-032): Upload area, image list with sort-order
   drag/thumbnail reorder, delete per image. Lowest sort order =
   primary display image.
5. Variants section (FR-033): Variant list table (size, color, SKU,
   stock quantity, actions). "Add Variant" button opens inline form
   or dialog.
6. "Save" button (Primary)

**Validation:**
- Name required
- Price required, ≥ 0
- At least one category required (alert if attempting to save without)
- Each variant's stock quantity ≥ 0

**States:**
- Validation errors: Inline per field, summary alert at top
- Success: Toast ("Product saved") + redirect to list
- Image upload: Progress indicator, error per failed upload

#### Category Management

**Purpose:** Create, edit, delete, and organize categories (FR-034–
FR-036).

**Information hierarchy:**
1. Page title ("Categories") + "Add Category" button
2. Category list/tree (showing hierarchy — parent > child)
3. Each item: name, slug, product count, parent, actions (Edit,
   Delete)

**Create/Edit:** Dialog or inline form with: name, slug
(auto-generated), description, parent category (select, nullable).

**Delete:** Confirmation dialog. If the category is the sole category
for any product (BC-02 enforcement), show warning and prevent
deletion.

**States:**
- Empty: "No categories yet" + "Add Category" button
- Delete blocked: Warning alert explaining which products would
  be left without a category

#### Order Management

**List page:**

**Purpose:** View and filter all orders (FR-037).

**Information hierarchy:**
1. Page title ("Orders")
2. Filter bar (by status: All/Pending/Confirmed/Preparing/Shipped/
   Delivered/Cancelled)
3. Orders table (reference, customer name, date, total, status badge,
   actions)
4. Pagination

**Detail page (FR-038, FR-039):**

**Purpose:** View order details and update status.

**Information hierarchy:**
1. Page title ("Order #[reference]") + breadcrumbs
2. Status section: Current status badge + "Update Status" dropdown/
   button → selects next valid status
3. Customer information (name, email)
4. Shipping address (from order JSON snapshot)
5. Order items table (product name, variant, quantity, unit price,
   line total — all from snapshots)
6. Price summary (subtotal, discount, total)
7. Payment status
8. Status history timeline (chronological log)

**Status update interaction:** Dropdown or button group to advance
status. Confirmation dialog before committing. Status history
updates immediately after confirmation.

**States:**
- Loading: Skeleton
- Status update success: Toast ("Order status updated")
- Status update failure: Error alert

#### Customer Management

**List page (FR-040):**

**Purpose:** View registered customers.

**Information hierarchy:**
1. Page title ("Customers")
2. Search/filter bar
3. Customers table (name, email, registration date, order count)
4. Pagination

**Detail page (FR-041):**

**Purpose:** View customer profile and order history.

**Information hierarchy:**
1. Customer name + email + registration date
2. Customer's order history (same table format as order list, filtered
   to this customer)

#### Inventory Management

**Purpose:** View and update stock levels (FR-042, FR-043).

**Information hierarchy:**
1. Page title ("Inventory")
2. Filter/search (search by product name, filter by stock status:
   All/In Stock/Low Stock/Out of Stock)
3. Inventory table (product name, variant (size/color), SKU, current
   stock, actions)
4. Inline stock update: Editable quantity field per row with "Save"
   action
5. Pagination

**Low stock threshold:** Defined at application level — the design
displays stock quantity and visually highlights low-stock rows
(Warning badge when stock ≤ threshold, Error badge when stock = 0).

**States:**
- Loading: Skeleton table
- Empty: "No variants found" empty state
- Update success: Toast ("Stock updated")
- Invalid quantity (negative): Inline validation error

#### Coupon Management

**Purpose:** Create and manage discount coupons (FR-044, FR-045).

**Information hierarchy:**
1. Page title ("Coupons") + "Add Coupon" button
2. Coupons table (code, type badge (Fixed/Percentage), value,
   expiration, status badge (Active/Inactive/Expired), actions)
3. Pagination

**Create/Edit:** Dialog or form page with: code, type (radio:
Fixed/Percentage), value (numeric), expiration date (date input,
optional), active toggle.

**Validation:**
- Code required, unique
- Value ≥ 0
- If percentage, application logic handles range validation

**States:**
- Empty: "No coupons yet" + "Add Coupon" button
- Delete/deactivate: Confirmation dialog
- Success: Toast ("Coupon saved" / "Coupon deactivated")

---

### State System

States are consistent across the entire product. Every page follows
these patterns.

#### Loading States

- **Page load:** Skeleton placeholders matching the expected content
  layout. Product grids show product card skeletons. Tables show row
  skeletons. Forms show field skeletons.
- **Inline action:** Button shows spinner icon, becomes disabled.
  Text changes to "Saving..." / "Adding..." / "Updating..."
- **No blocking spinners** that cover the entire page — always show
  skeleton content or localized indicators.

#### Empty States

Consistent pattern: centered icon + heading + description +
action button. Every list/grid/table that can be empty has a
designed empty state. See the Empty States component above for
examples.

#### Error States

- **Validation errors:** Inline per field (red border + ✕ icon +
  error text below the field) + summary alert at top of form if
  multiple errors.
- **Action errors:** Toast or inline alert with error message.
- **Page errors:** Branded error pages (404, 403, 500) — see
  Error States component above.
- **Network/timeout errors:** Alert ("Something went wrong. Please
  try again.") with retry option.

All error messages are user-friendly — never expose technical details.

#### Success and Confirmation States

- **Form submission:** Toast message ("Product saved," "Address
  added," "Order placed successfully").
- **Destructive action:** Confirmation dialog BEFORE the action,
  success toast AFTER.
- **Order placement:** Dedicated confirmation page (see Order
  Confirmation).

#### Validation States

- **Real-time (optional, progressive enhancement):** Validation
  feedback as the user completes a field (e.g., email format check).
  Technology-unspecified — described as a behavioral goal.
- **On submit:** Full server-side validation. All errors displayed
  simultaneously with the form re-rendered showing errors.
- **Visual pattern:** Always the same — `error` border + ✕ icon +
  error message text adjacent to the field.

---

### Progressive Enhancement Patterns

The following interactions are candidates for partial updates without
full page reload. This section describes **behavioral goals only** —
no specific frontend technology (Livewire, Alpine.js, fetch/AJAX) is
selected during this phase.

| Interaction | Behavioral Goal |
|---|---|
| Add to Cart | Immediate feedback (toast); cart count updates in header; page context preserved |
| Cart quantity change | Quantities and totals update without page reload |
| Cart item removal | Item removed, totals recalculate, without page reload |
| Wishlist toggle | Heart icon toggles; feedback toast; page context preserved |
| Coupon application | Discount applied/rejected with immediate feedback in order summary |
| Product filtering/sorting | Product grid updates without full page reload; filter state preserved |
| Search suggestions | Dropdown appears as user types (if implemented) |
| Admin inline stock update | Stock quantity saved inline without page reload |
| Admin status change | Status updates and history refreshes without page reload |
| Form validation feedback | Error/success feedback appears without full page reload |

**Fallback:** All interactions must function correctly with a full
page reload as the baseline. Progressive enhancement improves the
experience but is never required for functionality.

---

### Cross-Page Consistency Review

| Element | Customer | Admin | Consistent? |
|---|---|---|---|
| Typography scale | System font, same tokens | System font, same tokens | ✓ |
| Color tokens | Same token set | Same token set | ✓ |
| Spacing scale | Same 4px-based scale | Same scale, denser usage | ✓ |
| Buttons | Same variants/states | Same variants/states | ✓ |
| Form inputs | Same anatomy/states | Same anatomy/states | ✓ |
| Cards | Same elevation/radius | Same elevation/radius | ✓ |
| Tables | Same structure | Same structure | ✓ |
| Badges | Same variant system | Same variant system | ✓ |
| Alerts | Same icon+text+color | Same icon+text+color | ✓ |
| Dialogs | Same overlay/structure | Same overlay/structure | ✓ |
| Status indicators | Icon+text+color | Icon+text+color | ✓ |
| Breadcrumbs | Same pattern | Same pattern | ✓ |
| Pagination | Same pattern | Same pattern | ✓ |
| Focus states | Same focus-ring | Same focus-ring | ✓ |
| Loading states | Skeletons | Skeletons | ✓ |
| Empty states | Icon+text+action | Icon+text+action | ✓ |
| Error pages | Branded, same design | Branded, same design | ✓ |
| Toasts | Same component | Same component | ✓ |
| Responsive behavior | Same breakpoints | Same breakpoints (+ sidebar) | ✓ |

**No page invents unique styling.** All elements trace to the shared
component library and design tokens.

---

### Responsive Audit

| Element | Compact (< 768px) | Standard (768–1023px) | Expanded (≥ 1024px) |
|---|---|---|---|
| Customer nav | Mobile menu (hamburger) | Horizontal nav | Horizontal nav |
| Search | Icon trigger → overlay | Visible in header | Visible in header |
| Product grid | 2 columns | 3 columns | 4 columns |
| Product detail | Stacked (image above info) | Side-by-side | Side-by-side |
| Image gallery thumbs | Horizontal scroll strip | Strip or vertical column | Vertical column beside main |
| Cart items | Stacked cards | Horizontal layout | Horizontal layout |
| Checkout | Single column | Two columns (form + summary) | Two columns |
| Data tables | Card/list presentation | Full table | Full table |
| Admin sidebar | Hidden (hamburger overlay) | Hidden (hamburger overlay) | Fixed visible sidebar |
| Forms | Single column | Multi-column where logical | Multi-column where logical |
| Dialogs | Near full-width, bottom-anchored | Centered, constrained | Centered, constrained |
| Footer | Stacked links | Horizontal layout | Horizontal layout |
| Touch targets | ≥ 44×44px | ≥ 44×44px | Standard |
| Page gutters | 16px | 24px | 24px |
| Category cards | 2 columns | 3 columns | 4 columns |
| Address cards | 1 column | 2 columns | 2 columns |
| Admin metric cards | 1 column | 2 columns | 4 columns |

**Minimum supported width:** 320px. All layouts are verified usable
at this width.

---

### Accessibility Audit

*Note: This audit represents design-level validation, confirming the documented design criteria meet the WCAG 2.2 AA target. It is not proof of final implementation compliance; actual accessibility testing will occur during implementation and QA.*

| Requirement | Design Validation | Design Strategy |
|---|---|---|
| Normal text contrast ≥ 4.5:1 | Design Validated | `text-primary` 12.6:1, `text-secondary` 7.2:1, `text-muted` 4.7:1 |
| Large text contrast ≥ 3:1 | Design Validated | All heading tokens exceed 3:1 |
| Semantic colors on white ≥ 4.5:1 | Design Validated | Success 5.1:1, Warning 7.1:1, Error 5.7:1, Info 5.1:1 |
| Color never sole signal | Design Validated | Every state uses icon + text + color |
| Error states accessible | Design Validated | Icon + message + color, associated with input |
| Success states accessible | Design Validated | Icon + message + color |
| Status indicators | Design Validated | Label text + icon + color, never color-only dots |
| Selected variant indicator | Design Validated | Border + checkmark, never color alone |
| Color swatch identification | Design Validated | Text name label under each swatch |
| Out-of-stock indication | Design Validated | Text label + strikethrough, not dimming alone |
| Focus states visible | Design Validated | 2px focus-ring on all interactive elements |
| Form labels present | Design Validated | Visible `<label>` on every input |
| Required fields indicated | Design Validated | Asterisk + "Required" text |
| Validation errors accessible | Design Validated | `aria-describedby` association |
| Keyboard navigation | Design Validated | All elements Tab-reachable, dialogs trap focus |
| Dialog focus management | Design Validated | Focus trapped in open dialog, returned on close |
| Image alt text | Design Validated | Meaningful alt for product images, empty for decorative |
| Breadcrumb semantics | Design Validated | `<nav aria-label="Breadcrumb">` |
| CVD: error vs. success | Design Validated | Differentiated by icon shape (✕ vs ✓) + text |
| CVD: warning vs. info | Design Validated | Differentiated by icon shape (⚠ vs ℹ) + text |
| CVD: product variants | Design Validated | Text name labels, non-color selection cue |
| CVD: order status | Design Validated | Unique text labels + unique icons per status |
| CVD: inventory | Design Validated | Text labels (In Stock / Low Stock / Out of Stock) |
| Consistent across customer + admin | Design Validated | Same token, component, and accessibility system |

---

### Market UX Audit

| Convention | Cloth Web Approach | Market Standard? |
|---|---|---|
| Global navigation | Header with categories, search, account, cart | ✓ Standard |
| Category browsing | Category pages with product grids | ✓ Standard |
| Subcategory navigation | Links/chips on category page | ✓ Standard |
| Search | Header search input, results page | ✓ Standard |
| Product cards | Image, name, price, wishlist, stock | ✓ Standard |
| Product detail | Image gallery + info, variant selection | ✓ Standard |
| Variant selection | Button group (size) + labeled swatches (color) | ✓ Standard |
| Price display | INR format, prominent positioning | ✓ Standard |
| Stock indicators | Text labels (In Stock / Out of Stock) | ✓ Standard |
| Wishlist | Heart icon toggle, dedicated wishlist page | ✓ Standard |
| Cart | Dedicated page, quantity controls, totals | ✓ Standard |
| Checkout | Address → Coupon → Summary → Payment → Confirmation | ✓ Standard |
| Order confirmation | Success page with reference number | ✓ Standard |
| Order history | Chronological list with status badges | ✓ Standard |
| Order detail | Items, status timeline, totals, address | ✓ Standard |
| Account management | Profile, addresses, orders in account section | ✓ Standard |
| Auth flow | Register, login, password reset (standard forms) | ✓ Standard |
| Admin dashboard | Metric cards + recent activity | ✓ Standard |
| Admin CRUD | List → Create/Edit → Detail pattern | ✓ Standard |
| Admin tables | Filterable, sortable, paginated | ✓ Standard |
| Mobile navigation | Hamburger menu → slide-in panel | ✓ Standard |
| Responsive product grid | 2→3→4 columns by viewport | ✓ Standard |
| No cloning of specific site | Original tokens, spacing, styling | ✓ Original |

---

### Performance Audit

| Concern | Design Decision |
|---|---|
| Unnecessary animation | None. Only functional transitions (hover, focus, active). No autoplay, parallax, decorative motion. |
| Layout shift | Skeletons match expected content dimensions. Image containers have defined aspect ratios. |
| Image strategy | Product images served at appropriate sizes per viewport. Lazy loading for below-fold images. |
| Font loading | System font stack — no external font request, no FOUT/FOIT. |
| Component complexity | Simple HTML structures. No deep nesting or unnecessary wrapper elements. |
| Progressive enhancement | Frequent interactions are designed so that partial updates can be used where appropriate, reducing unnecessary full-page navigation while preserving full-page request fallback. |
| Content density | Storefront: spacious. Admin: appropriately compact. Neither is excessively dense or sparse. |
| Client-side dependency | Minimal — server-rendered pages with targeted interactivity. No heavy JS framework bundle. |

## Notes

- The `primary` brand color tokens are `Pending Owner Review`. The
  structural design system is fully functional without them — once
  confirmed, the brand color propagates through all `primary-*` tokens
  automatically. No per-page adjustment is needed.
- Font family is a system font stack by default. A branded web font
  may be introduced with owner approval — marked as `Pending Owner
  Review`.
- Logo/brand mark treatment is `Pending Owner Review`. The header
  reserves space for it; the exact treatment depends on owner
  direction.
- Icon set selection is `Pending Owner Review`. The design references
  icons by function (checkmark, heart, cart, search, etc.), not by
  a specific library. Lucide is a candidate (lightweight, MIT-
  licensed, excellent coverage) but requires owner confirmation.
- Dark mode is excluded from initial scope per
  [`00-project-principles.md`](00-project-principles.md) §Notes.
- Payment gateway UI is pending the gateway decision. The checkout
  design provides a clearly labeled payment section that will be
  refined once the provider is selected.
- The admin dashboard approach (Filament vs. custom Blade) is a
  pending decision. The design describes the UX, layout, and
  components needed; the implementation approach will not change
  the design-system foundation.
- No pages beyond those required by `02-requirements.md` were
  designed. Static/informational pages (About, Contact, FAQ,
  Policies) are not in scope.

## Future Enhancements

- **Branded web font** — if a specific typeface is selected, add it
  to the typography tokens and define a loading strategy (preload,
  font-display: swap) to avoid performance regression.
- **Dark mode** — if added, every token must define both light and
  dark values. Component library and both shells must support the
  toggle.
- **Advanced filtering** — if filtering by price range, color, size
  is added (future enhancement per `02-requirements.md`), design a
  filter sidebar/drawer component using existing design tokens.
- **Product reviews** — if reviews are added, design a review card,
  star rating component, and review form using existing tokens.
- **Guest checkout** — if added, modify checkout flow to support
  inline address entry without requiring account creation.
- **Staff RBAC** — if staff roles are added (FR-047), design
  permission-based sidebar navigation and restricted admin views.
- **Real-time order updates** — if added, design a notification
  badge/indicator using existing badge and toast components.

## Revision History

| Date | Change | Reason |
|---|---|---|
| 2026-08-16 | Initial creation | Design Phase — complete UI design system and page specifications |
| 2026-08-16 | Maintenance update | Clarify progressive-enhancement wording and distinguish design-level accessibility validation from implementation compliance |
