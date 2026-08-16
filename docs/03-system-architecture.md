# System Architecture

## Purpose

This document defines how the Cloth Web system is structured to
satisfy the requirements in
[`02-requirements.md`](02-requirements.md). It is the authoritative
architectural blueprint — the bridge between approved requirements and
the implementation that will follow.

This document answers: **how should this system be structured?**

It does not define database schema (that belongs to
`04-database-design.md`), and it does not implement code. Where a
component implies persisted data, this document describes
responsibility and boundary only — never tables, columns, indexes, or
migrations.

For business context and confirmed decisions, see
[`project-context.md`](../.ai/skills/project-context.md). For the
technology stack, see [`docs/README.md`](README.md). For engineering
principles, see
[`00-project-principles.md`](00-project-principles.md).

## Overview

Cloth Web is a server-rendered Laravel monolith serving two audiences
through distinct route groups: a public storefront for customers, and
an administrative dashboard for the store owner. The architecture
follows a layered MVC + Service Layer pattern with selective use of
the Repository Pattern, Blade templates for server-side rendering
with progressive enhancement for interactive components, MySQL as the
sole authoritative persistent data store, and Redis for caching,
session management, and queue processing.

External services — payment gateway, email provider, and shipping
provider — are integrated behind provider-independent boundaries,
allowing specific providers to be selected without restructuring the
application.

## Details

### Architectural Goals

These goals are derived from the approved requirements and
engineering principles. They guide every architectural decision in
this document.

1. **Satisfy the approved requirements.** Every architectural
   component traces to functional or non-functional requirements in
   [`02-requirements.md`](02-requirements.md).
2. **Simple architecture that can evolve.** Prefer the simplest
   structure that satisfies the requirements. Complexity is added
   only when a specific requirement demands it, not by default.
3. **Clear internal boundaries.** Storefront vs. admin, business
   logic vs. data access, application vs. external services — each
   boundary is explicit and documented.
4. **Security by default.** Authorization, validation, and trust
   boundaries are architectural concerns, not implementation
   afterthoughts.
5. **Performance through pragmatism.** Caching, background
   processing, and efficient rendering serve real requirements — not
   hypothetical scale.
6. **Maintainability over cleverness.** A developer joining the
   project should be able to trace any request from route to response
   without surprises.

---

### Architecture Style

*(See [ADR-0001: Laravel Monolith](adr/0001-laravel-monolith.md))*

Cloth Web is a **Laravel monolith** — a single deployable application
that handles storefront, admin, and background processing within one
codebase.

**Why a monolith?** The requirements describe a single-vendor store
with one database, one administrator, and a bounded feature set. A
monolith satisfies every approved requirement while remaining simple
to develop, deploy, test, and reason about. The internal module
boundaries documented below provide logical separation without
operational overhead.

**Why not microservices or distributed architecture?** The system has
a single data store, a single deployment target, and a single
developer. Cross-service communication, distributed transactions, and
independent deployment pipelines would add complexity with no
corresponding benefit at this scale. If a specific module later needs
independent scaling, the clear boundaries here make extraction
feasible — but extraction is not warranted now.

**Why not an SPA or API-first architecture?** The confirmed frontend
is Blade templates with Tailwind CSS. Server-side rendering serves
this project well: simpler development model (no separate frontend
build, no API versioning, no client-state framework), better
baseline SEO (NFR-008 — server-rendered HTML is immediately
crawlable), and faster initial page loads (NFR-001 — no JavaScript
bundle required before content is visible). Where interactive,
reload-free behavior is needed, progressive enhancement techniques
provide it without abandoning server rendering (see Progressive
Enhancement & Partial UI Updates).

---

### System Context

```mermaid
flowchart TD
    Customer["Customer (Browser)"]
    Admin["Administrator (Browser)"]
    App["Cloth Web<br/>Laravel Application"]
    MySQL["MySQL<br/>(Persistent Data Store)"]
    Redis["Redis<br/>(Cache / Session / Queue)"]
    Payment["Payment Gateway<br/>(Pending Decision)"]
    Email["Email Provider<br/>(Pending Decision)"]
    LocalFS["Local Filesystem<br/>(Product Images)"]

    Customer -->|"HTTPS"| App
    Admin -->|"HTTPS"| App
    App -->|"Read/Write"| MySQL
    App -->|"Cache/Session/Queue"| Redis
    App -->|"Payment Operations"| Payment
    App -->|"Notifications"| Email
    App -->|"File I/O"| LocalFS

    style App fill:#dbeafe,stroke:#3b82f6
    style MySQL fill:#dcfce7,stroke:#22c55e
    style Redis fill:#fef3c7,stroke:#f59e0b
    style Payment fill:#fee2e2,stroke:#ef4444
    style Email fill:#fee2e2,stroke:#ef4444
    style LocalFS fill:#f1f5f9,stroke:#94a3b8
```

All user interaction is through the browser over HTTPS. There is no
mobile app, no public API, and no third-party consumers of the
application. The payment gateway and email provider are external
services with pending provider selection — the architecture defines
integration boundaries, not specific providers.

---

### High-Level Architecture

```mermaid
flowchart TD
    subgraph Browser
        CustBrowser["Customer Browser"]
        AdminBrowser["Admin Browser"]
    end

    subgraph LaravelApp["Laravel Application"]
        subgraph Web["Web Layer"]
            Routes["Routes + Middleware"]
            SFControllers["Storefront Controllers"]
            AdminControllers["Admin Controllers"]
            FormRequests["Form Requests"]
        end

        subgraph Business["Business Layer"]
            Services["Services"]
            Events["Events + Listeners"]
            Jobs["Queued Jobs"]
            Notifications["Notifications"]
        end

        subgraph Data["Data Access Layer"]
            Repositories["Repositories (selective)"]
            Models["Eloquent Models"]
        end

        subgraph Contracts["Integration Contracts"]
            PaymentContract["Payment Contract"]
            ShippingContract["Shipping Contract"]
        end
    end

    CustBrowser --> Routes
    AdminBrowser --> Routes
    Routes --> SFControllers
    Routes --> AdminControllers
    SFControllers --> FormRequests
    AdminControllers --> FormRequests
    FormRequests --> Services
    Services --> Repositories
    Services --> Events
    Services --> PaymentContract
    Repositories --> Models
    Events --> Jobs
    Events --> Notifications
    Models --> MySQL["MySQL"]
    Jobs --> Redis["Redis Queue"]
    Notifications --> Email["Email Provider"]
    PaymentContract --> PayGW["Payment Gateway"]

    style LaravelApp fill:#f8fafc,stroke:#cbd5e1
    style MySQL fill:#dcfce7,stroke:#22c55e
    style Redis fill:#fef3c7,stroke:#f59e0b
    style PayGW fill:#fee2e2,stroke:#ef4444
    style Email fill:#fee2e2,stroke:#ef4444
```

---

### Application Layers

*(See [ADR-0002: MVC, Service Layer, and Selective Repositories](adr/0002-mvc-and-service-layer.md))*

The architecture uses a layered approach. The following describes the
**typical** flow for a business operation:

```text
Route → Middleware → Controller
  → Form Request (when input validation or request-level authorization is needed)
  → Service (when business logic or multi-step orchestration is needed)
  → Repository (where data access abstraction provides meaningful value)
  → Model → MySQL
```

**This is not a mandatory pipeline for every request.** Simple
operations — rendering a static page, returning a health check,
displaying a list with no business logic — may legitimately use fewer
layers. The full stack applies where its value is clear.

#### Controller Responsibilities

Controllers orchestrate: they accept the request, delegate to the
appropriate service, and return a response (a Blade view or redirect).

**Controllers do:**
- Accept validated input from Form Requests
- Call service methods to perform business operations
- Return Blade views or redirects
- Handle flash messages for user feedback

**Controllers do not:**
- Contain business logic, conditional branching on domain rules, or
  multi-step workflows
- Build Eloquent queries or call repositories directly
- Validate input (that belongs to Form Requests)
- Format data for display (that belongs to Blade views or
  presenters)

**When a controller can skip layers:** A controller rendering a
simple, non-business-logic page (e.g., a static "about" page, or a
view that receives data directly from a model scope without business
logic) does not need to invoke a service or repository. The principle
is *use the layer when it adds value*, not *always traverse every
layer*.

#### Form Request Responsibilities

Form Requests validate input and perform request-level
authorization.

**Form Requests do:**
- Validate structural correctness of input (types, formats, lengths,
  required fields)
- Perform request-level authorization via `authorize()` — "is this
  user allowed to attempt this type of action?"

**Form Requests do not:**
- Enforce business rules that depend on current database state (that
  belongs to the service layer, which has access to the state)
- Perform record-level authorization — "can this user touch *this
  specific* record?" (that belongs to Policies)

**When a Form Request is not needed:** GET requests that display data
without accepting user input typically do not need a Form Request.
Routes with no input parameters — or parameters validated
sufficiently by route model binding — may not need one.

#### Service Responsibilities

Services hold business logic and orchestrate multi-step operations.

**Services do:**
- Enforce business rules (BC-01–BC-08)
- Coordinate multi-step workflows (e.g., checkout: validate stock →
  calculate total → initiate payment → create order)
- Call repositories for data access
- Call other services when cross-module coordination is needed
- Emit events for decoupled side effects
- Throw domain-specific exceptions for business rule violations

**Services do not:**
- Handle HTTP concerns (read from Request objects, return Response
  objects, render views)
- Build raw Eloquent queries (that belongs to repositories or model
  scopes)
- Send notifications directly (they emit events; listeners handle
  delivery)

**When a service is not needed:** A request that reads data and
renders a view with no business logic, no side effects, and no
multi-step orchestration does not need a service. A controller may
call a repository or model scope directly in simple read-only cases.

#### Repository Responsibilities

Repositories abstract data access from the service layer. Services
express business intent ("find active products in this category")
and repositories translate that into queries.

**Repositories do:**
- Encapsulate query logic for complex, reusable, or multi-faceted
  data access
- Provide a consistent query surface when multiple services need
  the same data
- Hide query implementation details from services

**Repositories do not:**
- Contain business logic
- Return HTTP responses
- Call other repositories directly (cross-module data access goes
  through services)

**When a repository is warranted vs. when it is not:**

The Repository Pattern is a confirmed project direction, but
repositories must not become ceremonial wrappers. A repository earns
its place when:

- The query logic is non-trivial (filtering, searching, sorting,
  combining conditions)
- Multiple services query the same data with shared logic
- The data access pattern is complex enough that embedding it in the
  service would obscure business intent

A repository is likely unnecessary when:

- The data access is a simple find-by-ID or save operation
- Only one service accesses the data, and the query is
  straightforward
- A model scope covers the need without additional abstraction

| Domain | Repository likely warranted? | Rationale |
|---|---|---|
| Product / Catalog | Yes | Complex filtering, search, category scoping, variant lookups, active/inactive scoping |
| Order | Yes | Customer history, admin listing with filters, status-based queries |
| Cart | Yes | Customer-specific retrieval, item management, persistence logic |
| Coupon | Likely | Code lookup, expiration checks, validation queries |
| Category | Possibly | Hierarchical queries (parent/child) may justify encapsulation |
| Wishlist | Possibly | Customer-specific retrieval; evaluate during implementation |
| User / Customer | Unlikely | Standard Eloquent operations typically suffice |
| Inventory | Unlikely | Stock operations are usually simple and model-scoped |

This is guidance for implementation, not a mandate. The
implementation phase should create repositories where they add
clarity and omit them where they would be trivial pass-throughs.

#### Model Responsibilities

Eloquent Models represent data and define relationships.

**Models do:**
- Define relationships (belongsTo, hasMany, etc.)
- Define attribute casting, accessors, and mutators
- Define query scopes for simple, reusable constraints (e.g.,
  `scopeActive`, `scopeForCustomer`)
- Declare explicit `$fillable` for mass assignment protection

**Models do not:**
- Contain business logic or rule enforcement
- Orchestrate multi-step operations
- Handle HTTP or presentation concerns

---

### Module Boundaries

Within the monolith, the application is organized into logical modules
by business domain. Each module owns a vertical slice: its
controllers, form requests, service(s), repository(ies) where
warranted, events, and policies.

Modules communicate through their service layer — one module's
service may call another module's service, but never its repository
or model directly.

| Module | Responsibility | Key Requirements |
|---|---|---|
| **Customer Accounts** | Registration, login, logout, password reset, profile, addresses | FR-001–FR-006 |
| **Catalog** | Categories, subcategories, products, variants, search, product images | FR-007–FR-010, FR-029–FR-036 |
| **Wishlist** | Customer wishlists | FR-011–FR-014 |
| **Cart** | Shopping cart management, persistence | FR-015–FR-019 |
| **Checkout** | Checkout flow, address selection, coupon application, payment orchestration, order creation | FR-020–FR-025 |
| **Order** | Order history, details, status tracking, admin order management | FR-026–FR-028, FR-037–FR-039 |
| **Inventory** | Stock levels, stock updates, stock validation | FR-042–FR-043, BC-06 |
| **Coupon** | Coupon creation, validation, application | FR-021, FR-044–FR-045, BC-08 |
| **Admin Dashboard** | Dashboard overview, customer management | FR-040–FR-041, FR-046 |

**Cross-module interactions** flow through services:

- Checkout calls Inventory (stock validation, FR-025), Coupon
  (discount validation, FR-021), and the Payment contract before
  creating an order.
- Cart calls Catalog to verify product/variant status and pricing
  (FR-015, BC-04).
- Order emits events that Inventory listens to for stock
  adjustments.

---

### Request Lifecycle

A typical storefront request:

```mermaid
sequenceDiagram
    participant B as Browser
    participant R as Router
    participant MW as Middleware
    participant C as Controller
    participant FR as Form Request
    participant S as Service
    participant Repo as Repository
    participant M as Model / MySQL
    participant Cache as Redis Cache

    B->>R: HTTP Request
    R->>MW: Route matched
    MW->>MW: Auth / CSRF / Rate Limit
    MW->>C: Passes middleware
    C->>FR: Validate input (if applicable)
    FR-->>C: Validated data
    C->>S: Delegate to service
    S->>Cache: Check cache (if applicable)
    alt Cache hit
        Cache-->>S: Cached data
    else Cache miss
        S->>Repo: Query through repository
        Repo->>M: Eloquent query → MySQL
        M-->>Repo: Result
        Repo-->>S: Data
        S->>Cache: Store in cache
    end
    S-->>C: Result
    C->>B: Blade view (HTML)
```

Not every request traverses every participant. A simple page render
may skip the Form Request, Service, and Cache steps entirely. The
diagram shows the **maximum** path, not the mandatory one.

---

### Authentication Architecture

Authentication determines **who** the user is. It is a cross-cutting
concern handled by middleware before any controller logic executes.

**Current repository state:** No authentication starter kit is
installed. The repository contains only the default `User` model with
`Notifiable` and `HasFactory` traits, and the default users migration.
The specific authentication package remains a **pending decision**.

**Architectural boundary regardless of provider:**

- Authentication uses Laravel's built-in guard and session system —
  not a custom session or token mechanism.
- Session-based authentication is appropriate for a Blade-rendered
  application where all requests originate from the same domain.
  Token-based or API authentication is not required by the current
  requirements.
- Sessions are backed by Redis in the target architecture.
- Session regeneration occurs on login and logout to prevent session
  fixation.
- The architecture requires two roles: **Customer** and
  **Administrator**. A future **Staff** role (FR-047) is anticipated
  but not in initial scope.
- Role-based middleware enforces route-level access control (e.g.,
  admin routes are inaccessible to customers).
- The chosen authentication package must integrate with the existing
  `User` model and session infrastructure.

**Separation of concerns:** The authentication *architecture* (guards,
sessions, role-based middleware) is defined here. The authentication
*package* (Breeze, Fortify, or equivalent) is a pending decision that
will slot into this architecture without changing it.

---

### Authorization Architecture

Authorization determines **what** an authenticated user is allowed to
do. It operates at two levels:

1. **Request-level** (Form Requests) — "Is this user allowed to
   attempt this type of action?" Handled by `authorize()` on Form
   Request classes. Example: only administrators can access the
   product creation form.

2. **Record-level** (Policies) — "Is this user allowed to act on
   *this specific record*?" Handled by Policy classes. Example:
   Customer A can only view their own orders — not Customer B's
   (FR-027); the administrator can view any order (FR-038).

**Authorization is always server-side.** A hidden button, a disabled
form field, a missing link, or an obfuscated URL is a UX convenience
— never an authorization mechanism. Every request to a protected
resource is independently verified by the server regardless of how
the user arrived at the URL.

The authorization flow for any protected resource:

```text
Request
→ Authentication (who is this user?)
→ Resource Resolution (which resource is being accessed?)
→ Authorization (is this user permitted to perform this action
   on this specific resource?)
→ Business Rule Validation (is the action valid given current state?)
→ Allowed Action
→ Response
```

**No inline authorization.** Controllers do not contain `if
($user->role === 'admin')` checks. Authorization logic lives in
Policies and Form Requests, making it testable, discoverable, and
auditable.

---

### Validation Architecture

All user input is validated through dedicated Form Request classes
before reaching the service layer.

**Two validation tiers:**

1. **Structural validation** (Form Requests) — type, format,
   required/optional, length, allowed values. Catches obviously
   invalid input before the service layer is invoked.

2. **Business rule validation** (Services) — rules that depend on
   current database state. Examples: "this coupon has not expired,"
   "sufficient stock exists for this variant," "this email is not
   already registered." The service layer has access to the current
   state that a stateless Form Request does not.

**Client-side validation is a UX convenience, never a trust
boundary.** Any JavaScript validation in the browser is duplicated
server-side. The server never trusts client-provided values for
prices, discounts, quantities beyond stock, role indicators, or
ownership claims (see Client Trust Boundary).

---

### Business Logic Architecture

Business logic lives in the service layer. The placement rules are
defined in [`00-project-principles.md`](00-project-principles.md)
§Engineering Principles ("thin controllers, rich services").

**One service per bounded concern:** `ProductService`, `CartService`,
`CheckoutService`, `OrderService`, `InventoryService`,
`CouponService`, `WishlistService`, etc. Services are not split by
audience — the same `OrderService` serves both a customer viewing
their order and an admin managing orders. Access control is handled by
the authorization layer, not by duplicating services.

**Event-driven side effects.** When an action triggers consequences
that other parts of the system care about, the service emits an event
rather than calling those side effects directly. The `OrderPlaced`
event might trigger a confirmation notification, a dashboard metric
update, and an analytics record — but `CheckoutService` does not need
to know about any of those consumers.

---

### Customer Application Architecture

The storefront serves all public and authenticated customer pages:
catalog browsing, search, product detail, cart, wishlist, checkout,
and order history.

**Route structure:** Storefront routes share the `web` middleware
stack. Authenticated routes (cart, wishlist, checkout, profile,
orders) add the `auth` middleware. Public routes (catalog, search,
product detail) are accessible without authentication.

**Page rendering:** Every storefront page is a Blade view rendered
server-side. Vite compiles Tailwind CSS and JavaScript assets.
Interactive elements (cart updates, wishlist toggles, filtering) use
progressive enhancement (see Progressive Enhancement & Partial UI
Updates) — they do not require a full page reload but do not
introduce client-side routing.

---

### Administration Architecture

The admin dashboard serves the store owner for product, category,
order, inventory, customer, and coupon management (FR-029–FR-046).

**Route structure:** Admin routes are grouped under a dedicated route
prefix with middleware enforcing authentication and administrator
role authorization. This ensures no admin endpoint is accessible to
customers.

**Admin dashboard approach — pending decision:** The specific
implementation approach (package-based such as Filament, or custom
Blade) remains a pending decision. The architecture accommodates
either:

1. **Package-based** — an admin panel package provides its own
   controllers, views, and routing. Services and repositories are
   shared with the storefront.
2. **Custom Blade** — admin controllers and views are built alongside
   the storefront in a dedicated namespace, sharing the same service
   and repository layers.

In either case, the service and repository layers are shared. An admin
creating a product and a customer viewing a product both ultimately
use the same `ProductService`. Authorization policies — not separate
service classes — control which operations each role can perform.

---

### Product and Catalog Architecture

The catalog is the most read-heavy part of the system. Customers
browse, search, and view products far more frequently than the admin
updates them.

**Key architectural characteristics:**

- **Read-heavy, write-infrequent.** Product data changes only through
  admin operations. Customer-facing reads vastly outnumber writes.
  This makes catalog data a strong candidate for caching (see
  Caching Strategy).
- **Hierarchical categories.** Categories support parent/child
  relationships (FR-034). The architecture must support navigating
  this hierarchy efficiently.
- **Variants as first-class entities.** Each product may have
  multiple variants (size, color) with independent stock levels
  (FR-033). Variant selection is required before adding to cart
  (FR-015).
- **Active/inactive boundary.** Inactive products are invisible to
  customers but visible and editable by the admin (FR-031, BC-04).
  This is enforced at the data access level — storefront queries
  always apply an active-only constraint; admin queries do not.
- **Search.** Keyword search (FR-009) queries product names and
  descriptions. MySQL full-text or LIKE-based search is appropriate
  initially. If search requirements outgrow MySQL's capabilities, a
  dedicated search service can be introduced behind an abstraction
  (see Future Enhancements).

---

### Cart Architecture

*(See [ADR-0005: MySQL-Persisted Shopping Cart](adr/0005-mysql-persisted-cart.md))*

The shopping cart is a stateful, per-customer collection of items that
persists across browser sessions for logged-in customers (FR-019).

**Persistence: MySQL, not Redis or session.**

Cart state is stored in MySQL. This is a deliberate architectural
choice:

- **Persistence across sessions and devices** (FR-019) — the cart
  survives session expiry and Redis flushes.
- **Queryability** — carts are available for future analytics,
  abandoned cart recovery, and admin visibility.
- **Consistency** — cart data is authoritative business state, not
  transient cache. A Redis flush does not destroy customer carts.

Cart items reference a specific product variant. The cart records the
variant and quantity; price is validated against the current product
price at checkout, not frozen at add-to-cart time (ensuring the
customer always pays the current price).

**Business rules enforced at the cart level:**

- Inactive products cannot be added to the cart (BC-04).
- Quantity cannot exceed available stock (FR-016, BC-06) — checked at
  add time and re-validated at checkout.
- The cart is cleared or transitioned after successful order creation.

**Guest cart:** Not in scope. The current requirements require login
before purchase (see
[`02-requirements.md`](02-requirements.md) §Assumptions).

---

### Checkout Architecture

Checkout is the most complex transactional flow in the system,
coordinating multiple modules and an external payment provider. The
critical architectural challenge is that an external payment gateway
and a MySQL database cannot participate in a single ACID
transaction — payment and order creation are inherently two separate
operations that must be coordinated safely.

#### Checkout Flow

```mermaid
flowchart TD
    A["Customer reviews cart"] --> B["Proceed to checkout"]
    B --> C["Select / enter shipping address (FR-020)"]
    C --> D["Apply coupon — optional (FR-021)"]
    D --> E["View order summary (FR-022)"]
    E --> F["Submit checkout"]

    F --> G["Validate cart contents"]
    G --> H["Validate stock for all items (FR-025)"]
    H --> I["Calculate final amount"]
    I --> J["Create pending order/payment state"]
    J --> K["Initiate payment with gateway"]

    K --> L{"Payment Gateway"}
    L -->|"Success callback / redirect"| M["Verify payment authenticity"]
    L -->|"Failure"| N["Show error, allow retry"]
    L -->|"Webhook (async)"| O["Verify webhook signature"]

    M --> P["Idempotent finalization"]
    O --> P
    P --> Q["Atomic MySQL transaction"]

    subgraph AtomicTx["MySQL Transaction"]
        Q --> Q1["Finalize order status"]
        Q1 --> Q2["Deduct inventory"]
        Q2 --> Q3["Finalize payment record"]
        Q3 --> Q4["Clear / transition cart"]
    end

    Q4 --> R["Queue post-order work"]
    R --> S["Return confirmation to customer (FR-024)"]

    R --> T["Send confirmation notification"]
    R --> U["Update dashboard metrics"]

    style L fill:#fee2e2,stroke:#ef4444
    style AtomicTx fill:#dcfce7,stroke:#22c55e
```

#### Key Architectural Concerns

**Pending state before payment.** Before initiating payment with the
external gateway, the system establishes a pending checkout state in
MySQL. This records the customer's intent, the cart contents, the
calculated amount, and a unique checkout/payment reference. If
payment never completes, the pending state serves as a record for
reconciliation.

**External payment boundary.** The payment gateway is outside the
application's transactional control. The system cannot roll back a
successful payment, and cannot guarantee the gateway's response
arrives. The architecture handles this by:

1. Creating a pending state *before* payment.
2. Verifying payment *after* the gateway responds (via redirect
   callback AND/OR webhook).
3. Finalizing the order only after verified payment.

**Idempotent finalization.** The payment gateway may send duplicate
callbacks, or both a redirect and a webhook may arrive for the same
payment. The finalization logic must be idempotent — processing the
same payment confirmation multiple times must produce the same result
as processing it once. The pending checkout state includes a unique
reference that prevents duplicate order creation.

**Webhook handling.** Payment webhooks are asynchronous callbacks from
the gateway. They are exempt from CSRF protection but must verify the
gateway's request signature. Webhooks serve as a secondary
confirmation path — if the redirect callback fails (e.g., customer
closes browser), the webhook can still trigger finalization.

**Atomic finalization.** Once payment is verified, the order
finalization occurs within a single MySQL transaction: order status
changes from pending to confirmed, inventory is deducted, payment
state is finalized, and the cart is cleared. If any step fails, the
transaction rolls back. No partial state is committed.

**Failure scenarios:**

| Scenario | Handling |
|---|---|
| Payment fails at gateway | Customer sees error, can retry. Pending state remains for cleanup. |
| Payment succeeds but finalization fails | Payment reference is preserved in the pending state. Manual reconciliation is possible. The customer is not charged again. |
| Webhook arrives before redirect callback | Idempotent — whoever arrives first finalizes; the second is a no-op. |
| Customer closes browser during payment | Webhook provides the secondary confirmation path. |
| Stock depleted between checkout start and finalization | Finalization re-validates stock within the transaction. If insufficient, the transaction rolls back. The payment reference is preserved for reconciliation/refund. |

**Post-order work.** After successful finalization, post-order tasks
(confirmation notification, dashboard updates) are dispatched as
queued jobs — they do not block the customer's confirmation response.

**Inventory consistency.** Stock is validated twice: once when the
customer submits checkout (to prevent obviously invalid orders), and
again within the finalization transaction (to handle concurrent
purchases). The transactional re-validation is the authoritative
check. Concurrent checkout attempts for the last unit of a variant
are serialized by the database transaction — one succeeds, the other
fails gracefully.

---

### Order Architecture

Orders are the post-purchase core of the system, serving both
customers (viewing history, tracking status) and the administrator
(managing fulfillment).

**Order lifecycle:** An order moves through defined statuses:
`Pending → Confirmed → Preparing → Shipped → Delivered`. Status
transitions are managed by the administrator (FR-039). Customers view
current status but cannot modify orders after payment (BC-05).

**Immutable after payment.** Order contents (items, quantities,
prices, applied discounts) are locked after successful payment
(BC-05). The order records the price and discount at the time of
purchase — a snapshot, not a live reference to the current product
price. If a product's price changes later, existing orders are
unaffected.

**Two-sided access.** Customers see their own orders (FR-026–FR-028).
The administrator sees all orders with filtering and sorting
(FR-037–FR-039). The same service handles both; the authorization
layer (Policies) controls which records each role can access.

---

### Payment Integration Architecture

The payment gateway is a **pending decision**. The architecture
defines a provider-independent boundary.

**Contract-based integration.** The application defines an internal
contract (interface) for payment operations. The specific payment
gateway implements this contract. Switching providers requires
implementing a new adapter — not restructuring the checkout flow.

**Contract responsibilities:**

- Initiate a payment — accept an amount, order reference, and
  customer context; return whatever the gateway needs to proceed
  (redirect URL, embedded form data, etc.)
- Verify a payment — confirm success or failure after the gateway
  responds (redirect or webhook)
- Validate a webhook — verify the gateway's request signature

**What the payment contract does NOT handle:**

- Order creation, stock management, or any business logic — those
  belong to `CheckoutService`.
- Storing sensitive payment credentials — the gateway handles PCI
  scope. The application stores only transaction references (IDs,
  statuses) needed for reconciliation.

---

### Shipping Integration Architecture

The shipping provider is a **pending decision**, and shipping
cost calculation is not detailed in the current requirements (see
[`02-requirements.md`](02-requirements.md) §Assumptions).

**Architectural provision:** If a shipping provider is integrated,
the same contract-based approach used for payments applies — a
provider-independent interface with a provider-specific
implementation. The architecture does not pre-build shipping
infrastructure, but the module boundary structure and contract pattern
make future integration straightforward.

---

### Notification Architecture

The system requires email for password reset (FR-004) and order
confirmation (FR-024). The email service provider is a **pending
decision**.

**Laravel Notifications** are used for all outgoing messages, even
if only email is the channel today. Notifications scale to additional
channels without refactoring the sending code (per
[`00-project-principles.md`](00-project-principles.md)
§Architectural Conventions).

**Queued delivery.** All notification sending is dispatched as queued
jobs, never sent synchronously in the request cycle. This prevents
slow mail delivery from blocking the user's response.

**Provider independence.** Laravel's mail configuration abstracts the
transport. Changing the provider is a configuration change, not an
application change.

**Current repository state:** `.env` is configured with
`MAIL_MAILER=log` — the development default. The target provider will
be configured when the email service decision is made.

---

### File and Image Storage Architecture

Product images are stored on the local filesystem (confirmed
decision). The image optimization strategy is a **pending decision**.

**Public images vs. private files.** The architecture distinguishes
two storage concerns:

1. **Public product images** — intentionally browser-accessible.
   These are served directly via the web server (through the
   `public` disk and storage symlink) without per-request
   authorization. Product images are public content that customers
   are meant to see.

2. **Private files** — if introduced later (e.g., invoices, admin
   exports, customer documents), these are stored outside the public
   web root (on the `local` disk, which maps to `storage/app/private`
   in the current Laravel configuration) and served through a
   controller that verifies authorization before delivering the file.

The current repository's `config/filesystems.php` already defines
both `local` (private, root: `storage/app/private`) and `public`
(root: `storage/app/public`, symlinked to `public/storage`) disks.

**Upload security:** Admin uploads (FR-032) are validated by MIME type
AND extension, subject to a maximum file size, and stored with a
server-generated filename — the client-supplied filename is never
trusted (per [`security.md`](../.ai/skills/security.md)).

**Filesystem abstraction.** All file operations use Laravel's
`Storage` facade. A future move to cloud storage (S3) is a
configuration change, not a code change.

---

### Redis Architecture

*(See [ADR-0004: Redis Infrastructure Boundary](adr/0004-redis-infrastructure.md))*

Redis is the confirmed target infrastructure for caching, session
management, and queue processing. This section defines Redis's
architectural role and its strict boundary with MySQL.

**Current repository state:** The `.env` file currently configures
`CACHE_STORE=database`, `SESSION_DRIVER=database`, and
`QUEUE_CONNECTION=database` — Laravel's default initialization. These
are the current drivers, not the target architecture. The transition
to Redis will occur during implementation.

**Target architecture:**

```text
Application
│
├── MySQL (authoritative persistent store)
│     └── Users, Products, Inventory, Orders, Payments,
│         Carts, Wishlists, Coupons, Categories, Addresses
│
└── Redis (transient infrastructure)
      ├── Cache — computed/derived data, rebuildable from MySQL
      ├── Session — authentication state, CSRF tokens, flash data
      └── Queue — jobs awaiting processing
```

**Non-negotiable boundary:** MySQL is the sole authoritative,
persistent data store. Redis stores only transient, cacheable, or
ephemeral data. Every piece of data in Redis is either:

- **Rebuildable** from MySQL (cache entries), or
- **Acceptable to lose** without business data loss (sessions — users
  log in again; queued jobs — they can be re-dispatched or will
  recover when Redis returns).

Redis must never become the source of truth for users, products,
inventory, orders, payments, or any other persistent business record.

#### Redis Failure Behavior

Cache, session, and queue have different failure characteristics. The
application must handle Redis unavailability without catastrophic
failure:

| Redis Responsibility | Failure Impact | Architectural Behavior |
|---|---|---|
| **Cache** | Performance degradation | Application falls back to MySQL where safe; correctness remains intact; cache misses are not business errors. |
| **Session** | Active authentication sessions disrupted | Users may be required to authenticate again; persistent business data must not be lost; session storage is never the source of truth for business records. |
| **Queue** | Background processing delayed | Critical synchronous business transactions must not depend on queue completion; jobs have appropriate retry/recovery behavior. |

The application should not assume Redis is always available. Critical
business operations (order creation, inventory updates, payment
recording) must complete successfully using MySQL transactions alone,
with Redis failures degrading performance or convenience — not
correctness.

---

### Caching Strategy

#### What to Cache

- **Category hierarchy** — changes rarely, read on nearly every page.
  Strong cache candidate.
- **Product listings by category** — high-read, low-write. Cached
  per category, invalidated on product or category changes.
- **Individual product details** — cached per product, invalidated
  when the product or its variants are updated.
- **Admin dashboard summary metrics** (FR-046) — aggregated counts
  and summaries, refreshed periodically rather than computed per
  request.

#### What NOT to Cache (or Cache With Extreme Care)

- **Stock levels for checkout validation** — the stock check at
  checkout (FR-025) must query MySQL directly. Displaying a cached
  "In Stock" label on a product page is acceptable (slightly stale
  display data), but committing to a sale based on cached stock
  is not.
- **Cart contents** — per-customer mutable state. Caching introduces
  staleness risk with no significant gain (carts are already
  customer-specific queries).
- **Order data** — viewed infrequently per customer, and correctness
  is critical. Not a meaningful cache target.
- **Prices used in business decisions** — a cached price may be
  displayed for browsing, but any price used to calculate a charge
  (checkout, coupon application) must be read from MySQL.

#### Cache Invalidation

Cache invalidation is the responsibility of the service layer. When a
service performs a write that changes data visible on the storefront,
it invalidates the relevant cache entries in the same operation.

**Strategy:**

- **Event-driven invalidation.** Services emit events on relevant
  writes (e.g., `ProductUpdated`, `CategoryUpdated`). Cache
  invalidation listeners respond by clearing affected entries. This
  keeps invalidation decoupled from business logic.
- **Scope-based invalidation.** Cache entries are grouped logically
  (per product, per category) so invalidation targets a narrow scope
  rather than flushing the entire cache.
- **Graceful degradation.** The system functions correctly with an
  empty cache. A cold start, Redis restart, or full flush results in
  slower responses (more MySQL queries) until the cache warms — not
  in errors or incorrect behavior.
- **Stale data is a display concern, not a business concern.** A
  briefly stale product listing after an admin update is
  acceptable. A business decision (charge, stock commitment) based
  on stale data is not — business-critical reads always query MySQL.

---

### Session and State Management

**Target: Redis-backed sessions.**

Sessions store authentication state, CSRF tokens, flash messages, and
temporary UI state. They do not store business data (cart contents,
order drafts — those belong in MySQL).

**Security considerations:**

- Session cookies are `httpOnly` and `secure` in production.
- Sessions are regenerated on login and logout to prevent fixation.
- Session lifetime is appropriate for eCommerce browsing (currently
  configured at 120 minutes in `.env`).

**Failure consideration:** Since sessions are stored in Redis, a Redis
restart logs out all active users. This is acceptable — users log in
again, and no business data is lost. The session does not contain
irrecoverable state.

---

### Queue and Background Jobs

**Target: Redis-backed queue.**

Jobs that should not block the user's HTTP response are dispatched to
the queue:

- **Notification delivery** — email sending for order confirmation
  (FR-024), password reset (FR-004).
- **Image processing** — if the image optimization decision (pending)
  results in server-side processing (resizing, format conversion).
- **Post-order tasks** — dashboard metric updates, analytics, any
  future integrations triggered by order events.

**What is NOT queued:**

- Order creation, stock deduction, payment recording — these are
  synchronous MySQL transactions within the request cycle. They
  cannot be deferred without risking inconsistency.
- Cart operations — low-latency, must reflect immediately.
- Validation and authorization — must complete before a response.

**Retry and recovery:** Failed jobs are retried a configurable number
of times before being recorded in persistent storage (MySQL) for
inspection. The failed job record enables manual retry and
investigation.

**Queue workers:** A queue worker process runs alongside the web
server. For the current single-server deployment, a single worker is
sufficient. Additional workers can be added independently if job
volume grows.

---

### Progressive Enhancement and Partial UI Updates

*(See [ADR-0003: Server-Rendered Views with Progressive Enhancement](adr/0003-server-rendered-with-progressive-enhancement.md))*

The architecture minimizes unnecessary full-page reloads while
retaining server-rendered navigation, SEO, accessibility, and browser
history. This is not an SPA — it is a server-rendered application
with targeted interactivity.

**Principle:** Normal page navigation (home → category → product
detail → cart page → checkout → order history) uses standard
server-rendered page loads with full browser navigation support
(back/forward, bookmarks, link sharing). Interactive components
within a page — adding to cart, toggling a wishlist item, applying a
coupon — update the relevant portion of the page without a full
reload.

#### Interactions That Benefit From Partial Updates

| Interaction | Why partial update | Full reload acceptable? |
|---|---|---|
| Add to cart | Feedback should be immediate; page context should be preserved | No — losing scroll position and page state is disruptive |
| Cart quantity change | Simple numeric update to quantities and totals | No — same reason |
| Remove from cart | Item disappears, totals update | No |
| Wishlist toggle | Heart icon state change | No |
| Product filtering / sorting | Product grid updates; filters should persist visually | No — re-rendering the full page resets filter state |
| Search suggestions | Dropdown appears as user types | No — inherently interactive |
| Coupon application | Order summary recalculates | No |
| Checkout amount updates | Totals update based on address / coupon | No |
| Admin status changes | Row updates in order list | No |
| Admin filtering | Table updates | No |
| Notifications / toasts | Transient feedback overlays | N/A — these are overlays, not pages |

#### Interactions Where Full Page Load Is Appropriate

- Navigating between major pages (home, category, product detail,
  cart page, checkout, order history, profile, admin sections)
- Submitting a completed form (registration, login, checkout
  submission)
- Any navigation where the URL and page context change entirely

#### Technology Approach

A Laravel-native approach for partial UI updates is appropriate.
Options include:

- **Livewire** — server-driven reactive components that integrate
  naturally with Blade. Well-suited for the interactions listed above
  (cart updates, filtering, wishlist toggles) without introducing a
  client-side framework. Livewire preserves the server-rendered model
  and does not require a separate API.
- **Alpine.js** — lightweight client-side interactivity for simple
  state (dropdown toggles, modal open/close, tab switching) that
  does not need server communication.
- **AJAX / fetch** — direct HTTP requests for cases where Livewire
  overhead is unnecessary and the interaction is a simple
  request/response (e.g., dismissing a notification).

> **Pending Decision:** Livewire + Alpine.js is a candidate approach to be
> evaluated during implementation. The goal is to minimize unnecessary full-page
> reloads while retaining server-rendered navigation, SEO, accessibility, and
> maintainability. The specific technology (Livewire, Alpine.js, fetch/AJAX,
> lightweight JavaScript) remains a pending implementation decision.

**Security note:** Livewire interactions, AJAX requests, and fetch
calls are subject to the same server-side authentication,
authorization, validation, and business rule enforcement as regular
form submissions. Partial updates do not bypass the security
architecture (see Client Trust Boundary).

---

### URL and Resource Access Security

**Core principle:** No user — authenticated or not — may access,
modify, or perform an action on a resource they are not authorized to
access, even if they manually construct, modify, guess, replay, or
manipulate a URL.

#### Security Flow for Protected Resources

```text
Request
→ Authentication (who is this user? if not authenticated, reject/redirect)
→ Resource Resolution (resolve the URL identifier to an internal record)
→ Authorization (is this user permitted this action on this record?)
    → Ownership check where applicable (is this the user's own resource?)
    → Role/permission check (does the user's role allow this action?)
→ Request Validation (is the input structurally valid?)
→ Business Rule Validation (is the action valid given current state?)
→ Operation
→ Response
```

This flow applies to every request — whether the user navigated via
the UI, typed a URL directly, modified a URL in the address bar,
replayed a request from browser history, or constructed a request
using developer tools.

**Examples this flow must satisfy:**

- Customer A cannot access Customer B's order, address, or wishlist
  by changing an ID in the URL.
- A customer cannot access admin routes by navigating to the admin
  prefix.
- Knowing or guessing a valid resource identifier never grants access
  without passing authentication and authorization.
- A hidden button or a missing link is a UX choice, not an
  authorization control.

#### Public URL Identifier Strategy

Sequential integer IDs in URLs expose business information
(enumeration of orders, customers, etc.) and invite manipulation.
The architecture uses opaque or non-sequential public identifiers for
URL-facing resources.

**Strategy:** Resources that appear in URLs use a non-sequential
public identifier (UUID, encoded ID, slug, or similar) rather than
exposing the internal auto-increment primary key. The specific
approach per resource type will be defined in
`04-database-design.md`.

| Resource Type | Identifier Approach |
|---|---|
| Products | URL-safe slug (SEO benefit, public resource) |
| Categories | URL-safe slug (SEO benefit, public resource) |
| Orders | Opaque reference (non-sequential, non-guessable) |
| Addresses | Opaque identifier (private resource) |
| Wishlist items | Opaque identifier (private resource) |
| Admin resources | Opaque identifier (reduce enumeration risk) |

**Critical:** Opaque and non-sequential public identifiers are **defense-in-depth
and information-disclosure protection** — they are never an authorization
mechanism. Even with an unguessable identifier, the full flow
(Authentication → Resource Resolution → Authorization → Ownership Check → Business Rule Validation → Operation)
must still execute independently. A valid URL identifier without valid
authorization results in a denial, not access.

---

### Client Trust Boundary

The browser is an **untrusted environment**. The architecture assumes
that everything delivered to the browser can be inspected, modified,
or replayed.

**Architectural principle:** Security is enforced server-side.
Client-side controls are UX controls, not security controls.

| Client-Side Element | Trust Level | Server-Side Requirement |
|---|---|---|
| Hidden form fields | Untrusted | Server re-derives or validates the value |
| Disabled form inputs | Untrusted — easily re-enabled in DevTools | Server ignores unexpected fields |
| JavaScript validation | UX convenience only | Server-side Form Request performs authoritative validation |
| Client-provided price / discount / total | Never trusted | Server calculates from authoritative data |
| Client-provided role / permissions | Never trusted | Server determines from authenticated session |
| Client-provided ownership claims | Never trusted | Server verifies ownership via database lookup |
| Hidden/missing buttons or links | UX convenience only | Server enforces authorization regardless of UI state |

**This applies to all request types:** form submissions, AJAX, fetch,
Livewire interactions (if adopted), direct URL access, and manually
constructed requests. Every sensitive operation independently enforces
server-side authentication, authorization, ownership verification,
input validation, and business rules.

---

### Error Handling and User Experience

Production users must never see raw developer or framework error
output — no stack traces, no internal class names, no file paths, no
SQL errors, no environment variables, no debug pages.

**Three tiers of error information:**

| Tier | Audience | Content | Destination |
|---|---|---|---|
| **User-facing** | Customer / Admin | Safe, understandable message consistent with the UI. Example: "Something went wrong. Please try again." | Rendered Blade error page |
| **Security / audit** | Operations / security review | Authentication failures, authorization denials, suspicious activity, payment events | Structured log entries |
| **Technical / debug** | Developer | Stack traces, SQL queries, exception details, request context | Application logs (file, or centralized logging when configured) |

**HTTP status codes** (401, 403, 404, 422, 429, 500) are used
correctly at the protocol level. The architecture requires that each
status code renders a custom, branded error page — not Laravel's
default exception rendering.

**Non-revealing responses for protected resources:** Resource resolution and
authorization behavior must be designed so unauthorized users cannot use the
application to enumerate or confirm the existence of another user's private
resources. When a user requests a private resource they are not authorized to
access (e.g., another customer's order, another customer's address), the
application must return a non-revealing 404-style experience rather than a 403,
ensuring the response does not confirm the resource's existence.

**Development vs. production:** Laravel's debug mode
(`APP_DEBUG=true`) provides detailed error output in local
development. In production (`APP_DEBUG=false`), debug output is
suppressed by default. The architecture relies on this standard
Laravel behavior and custom error views.

---

### Logging and Observability

**Current repository state:** `.env` configures `LOG_CHANNEL=stack`
with `LOG_STACK=single`. This is appropriate for the current
development stage.

**What to log:**

- Authentication events (login, logout, failed attempts)
- Authorization denials (attempted access to unauthorized resources)
- Payment transactions (initiated, verified, failed)
- Order state transitions
- Unexpected exceptions (with context, without sensitive data)
- Queue job failures

**What NOT to log:**

- Passwords, full credit card numbers, API secrets
- Successful routine requests (web server access logs handle this)
- Session contents or CSRF tokens

**Observability approach:** For the current single-server deployment,
file-based logging with Laravel Pail (already in `composer.json`) for
real-time tailing is sufficient. Centralized logging is a future
enhancement tied to the hosting decision.

---

### Security Architecture

Security is a non-negotiable default applied to every piece of code,
not a follow-up pass. The full security rules are in
[`security.md`](../.ai/skills/security.md) and codified in
[`00-project-principles.md`](00-project-principles.md) §Security
Walkthrough. This section describes how the architecture enforces
them.

| Concern | Enforcement | Layer |
|---|---|---|
| CSRF protection | `VerifyCsrfToken` middleware on all state-changing web routes | Middleware |
| XSS prevention | Blade `{{ }}` auto-escaping; `{!! !!}` never used for user content | View |
| SQL injection prevention | Eloquent parameter binding; no raw interpolation of user input | Repository / Model |
| Authentication | Laravel guard + auth middleware | Middleware |
| Authorization (request) | Form Request `authorize()` | Form Request |
| Authorization (record) | Policy classes | Controller (via `authorize()`) |
| Mass assignment | Explicit `$fillable` on every model | Model |
| Rate limiting | Throttle middleware on login, registration, password reset, checkout, coupon application, search | Middleware |
| File upload security | MIME + extension validation, max size, server-generated filename | Form Request + Service |
| Password security | Laravel's password hashing mechanism, never plaintext | Model (cast) |
| Session security | `httpOnly` + `secure` cookies; regeneration on auth events | Configuration |
| Payment security | Gateway handles PCI; app stores only transaction references | Service + Contract |
| Webhook security | Signature verification; CSRF exemption only for verified webhooks | Middleware + Service |
| URL/resource security | Opaque identifiers + server-side authorization (see URL & Resource Access Security) | All layers |
| Client trust boundary | Server-side enforcement of all security (see Client Trust Boundary) | All layers |

---

### Performance and Scalability

**Performance approach:**

If project documentation contains quality targets (e.g., Lighthouse scores, response time targets), those are project quality goals, not architectural SLAs. The architecture does not guarantee specific response times, but it actively supports performance through:

- **Server-side rendering** — no JavaScript bundle required before
  content is visible. Initial page load is fast.
- **Redis caching** — reduces MySQL queries for read-heavy catalog
  pages.
- **Partial UI updates** — interactive components update without full
  page reloads, reducing data transfer and perceived latency.
- **Eager loading** of Eloquent relationships prevents N+1 queries
  on listing pages.
- **Pagination** — all listing pages (products, orders, admin lists)
  are paginated, never loading unbounded result sets.
- **Queued background jobs** — email, image processing, and
  post-order tasks do not block user responses.
- **Vite asset compilation** — optimized, tree-shaken CSS and
  JavaScript bundles.
- **Image serving** — product images served directly by the web
  server (public disk), not through PHP.

**Scalability:**

The architecture is designed for a single-server deployment that can
scale vertically (larger server) and, with minimal changes, scale
horizontally:

- **Stateless application layer** — sessions in Redis allow multiple
  web server instances behind a load balancer.
- **Redis** — can be moved to a dedicated server without code
  changes.
- **MySQL** — can be moved to a managed database service without
  code changes.
- **Queue workers** — additional workers can be started
  independently.
- **Local file storage** — the one constraint. Moving to cloud
  storage (S3) is a configuration change through Laravel's
  filesystem abstraction.

**Not in scope for scalability:** Database replicas, sharding, CDN,
multi-region deployment, auto-scaling. These are future enhancements
if traffic demands them.

---

### External Integrations

```mermaid
flowchart LR
    App["Laravel Application"]

    subgraph Pending["External Services (Pending Decisions)"]
        Payment["Payment Gateway"]
        Email["Email Provider"]
    end

    App -->|"Payment Contract"| Payment
    App -->|"Laravel Mail / Notification"| Email

    style App fill:#dbeafe,stroke:#3b82f6
    style Payment fill:#fee2e2,stroke:#ef4444
    style Email fill:#fee2e2,stroke:#ef4444
```

| Integration | Boundary | Provider Status |
|---|---|---|
| **Payment** | Contract (interface) in application. Provider implements the contract. | Pending |
| **Email** | Laravel mail/notification abstraction. Provider is a config change. | Pending |
| **Shipping** | Contract boundary if/when needed. Not pre-built. | Pending; not in current functional requirements |

---

### Configuration and Environment Management

- **Secrets** (API keys, database passwords) — `.env` only, never
  committed to version control.
- **Application settings** (pagination sizes, upload limits) —
  `config/` files, committed to version control.
- **Driver selection** (cache, session, queue, mail) — `.env`,
  allowing different configurations per environment without code
  changes.

---

### Testing Architecture

Testing follows
[`00-project-principles.md`](00-project-principles.md) §Quality
Standards.

| Test Type | Target | Tools |
|---|---|---|
| **Feature tests** | Full HTTP request cycle: routes, middleware, controllers, authorization, services, database | PHPUnit (in `composer.json`), Laravel HTTP testing |
| **Unit tests** | Individual services or repositories in isolation | PHPUnit, Mockery (in `composer.json`) |

**Testing boundaries:**

- Feature tests exercise the full stack against a test database.
- Unit tests mock dependencies (repositories when testing services,
  external contracts when testing payment flows).
- Factories (supported via `database/factories/`) generate test
  data — not hand-built arrays.
- Authorization is explicitly tested: feature tests verify that
  Customer A cannot access Customer B's resources, customers cannot
  access admin routes, and unauthenticated users are redirected
  appropriately.

---

### Architectural Decisions

The following decisions have meaningful long-term architectural
consequences and are candidates for formal Architecture Decision
Records (ADRs) in `docs/adr/`. ADR files will be created after
this document is approved.

| ADR Candidate | Decision | Why ADR-worthy |
|---|---|---|
| **ADR-0001** | Laravel monolith over microservices/distributed architecture | Foundational deployment model; extraction would be a major restructure |
| **ADR-0002** | MVC + Service Layer + selective Repository Pattern | Defines the codebase's structural contract; changing later requires broad refactoring |
| **ADR-0003** | Blade server-side rendering with progressive enhancement over SPA | Rules out client-side frameworks as primary; expensive to reverse once Blade templates are built |
| **ADR-0004** | Redis for cache, session, and queue infrastructure | Adds infrastructure dependency; defines durable/ephemeral data boundary |
| **ADR-0005** | MySQL-persisted cart over session/cache-based cart | Determines where customer cart state lives; affects persistence, recovery, and future capabilities |
| **ADR-0006** | Progressive enhancement technology | Evaluates candidate approaches (Livewire, Alpine.js, fetch/AJAX) to minimize full-page reloads |

---

### Known Constraints and Pending Decisions

**Pending decisions** that affect architecture but are isolated behind
boundaries:

| Decision | Boundary | Impact If Decision Changes |
|---|---|---|
| **Payment Gateway** | Payment Contract interface | New adapter implementation; no structural change |
| **Authentication Package** | Laravel guard/session boundary | Package slots into existing auth architecture |
| **Admin Dashboard Approach** | Shared service layer; separate presentation | Admin presentation changes; services unchanged |
| **Email Service Provider** | Laravel mail configuration | Configuration change only |
| **Hosting** | Stateless app + external Redis/MySQL | Deployment pipeline changes; architecture unchanged |
| **Image Optimization** | Upload/storage boundary | Additive — processing pipeline added to existing storage flow |
| **Shipping Provider** | Contract interface (if/when needed) | New adapter implementation; no structural change |
| **Progressive Enhancement Package** | Blade integration boundary | Package choice affects implementation, not architecture |

**Known constraints:**

- Several technology decisions are intentionally deferred — the
  architecture defines boundaries that accommodate whichever option
  is chosen.
- Local file storage is the confirmed approach. Cloud storage is a
  configuration change if needed later, but not planned now.
- No API is currently required — the architecture is server-rendered.
  Future API needs can be accommodated by adding API routes and
  controllers without restructuring existing code.

---

### Requirement Traceability

This section maps architectural components to the functional and
non-functional requirements in the current approved
[`02-requirements.md`](02-requirements.md). It must be reviewed
whenever requirements change.

| Architectural Component | Requirements Addressed |
|---|---|
| Customer Accounts module | FR-001–FR-006 |
| Catalog module | FR-007–FR-010, FR-029–FR-036 |
| Wishlist module | FR-011–FR-014 |
| Cart module | FR-015–FR-019 |
| Checkout module | FR-020–FR-025 |
| Order module | FR-026–FR-028, FR-037–FR-039 |
| Inventory module | FR-042–FR-043 |
| Coupon module | FR-021, FR-044–FR-045 |
| Admin Dashboard module | FR-040–FR-041, FR-046 |
| Future Staff role | FR-047 (deferred) |
| Authentication architecture | FR-001–FR-004 |
| Authorization architecture | All FRs with access control (ownership, role-based) |
| Validation architecture | All FRs accepting user input, NFR-005 |
| Redis caching | NFR-001 (performance) |
| Blade SSR + progressive enhancement | NFR-001 (performance), NFR-002 (mobile responsive), NFR-008 (SEO) |
| Accessibility (architectural baseline) | NFR-003 |
| Security architecture | NFR-004, NFR-005 |
| Browser compatibility | NFR-007 |
| Data integrity (MySQL as source of truth) | NFR-009 |
| Layered architecture | NFR-010 (maintainability) |
| Business constraints | BC-01–BC-08 enforced in service layer |

## Notes

- The `.env` file currently shows `DB_CONNECTION=mysql` and
  `DB_DATABASE=cloth_web`, matching the target architecture. The
  discrepancy in `docs/README.md` has been reconciled.
- Cache, session, and queue drivers in `.env` are currently set to
  `database` (Laravel default). The target architecture uses Redis.
  The transition occurs during implementation — no changes are
  performed as part of this architecture document.
- The `laravel.md` skill describes repositories as "optional, not
  default." The `project-context.md` §Confirmed Decisions records
  "Repository Pattern: Yes." This document reconciles both: the
  pattern is adopted as a project direction, applied selectively
  where it provides meaningful value — not as a ceremonial wrapper
  around every model.
- ADR candidates are identified above. ADR files will be created in
  `docs/adr/` after this document is approved, consistent with the
  `architecture.md` skill's guidance.
- Progressive enhancement technology (Livewire, Alpine.js, fetch/AJAX)
  remains a pending implementation decision. The architecture supports
  minimizing unnecessary full-page reloads without resorting to an SPA.
- Shipping is acknowledged as a pending external dependency but is
  not in the current functional requirements. The architecture does
  not pre-build shipping infrastructure.

## Future Enhancements

- **API layer.** If a mobile app or third-party consumers require an
  API, API routes and controllers can be added alongside the existing
  web routes without restructuring.
- **Centralized logging.** When hosting is decided, centralized
  logging may replace local file logging.
- **CDN for static assets.** Product images and compiled assets can
  be served through a CDN if traffic warrants it.
- **Advanced search.** A dedicated search service (Algolia,
  Meilisearch) can be introduced behind a search contract if
  MySQL-based search becomes insufficient.
- **Real-time features.** Laravel broadcasting with WebSockets can
  provide live order status updates if needed.
- **Staff role and permissions.** The authorization architecture
  (Policies + middleware) supports additional roles without
  restructuring.
- **Guest checkout.** Adding guest cart and checkout is architecturally
  straightforward (session-based cart + guest checkout flow) if the
  requirement is added.

## Revision History

| Date | Change | Reason |
|---|---|---|
| 2026-08-15 | Initial creation | Architecture phase — first technical design document |
| 2026-08-15 | Revisions 1-12 | Targeted precision update (DB state sync, Redis failure clarity, Livewire candidate status, Info disclosure, Performance SLAs) |
| 2026-08-15 | Add ADR cross-links | Linked to ADRs 0001-0005 to document the 'why' behind architectural decisions |
