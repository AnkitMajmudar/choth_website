# Implementation Plan

## Purpose

This document provides a comprehensive, traceable implementation plan that translates the approved project documentation into an executable development roadmap for Cloth Web. It establishes implementation phases, dependency order, feature sequencing, technical prerequisites, testing strategy, security/performance/accessibility checkpoints, documentation synchronization, Definition of Done, validation gates, and rollback/recovery considerations.

## Overview

The implementation roadmap follows a strict dependency order based on the architectural, database, authorization, UI, and integration dependencies defined in `03-system-architecture.md`, `04-database-design.md`, and `05-ui-design.md`. Implementation is broken into discrete phases. No feature code will be created until foundational phases are completed. The plan incorporates testing, security, and performance at every phase. MySQL is the authoritative persistent data store, with Redis utilized selectively for cache, session, and queue processing.

## Details

### Implementation Strategy

The strategy relies on a foundational build-out followed by feature-based vertical slices.
1. **Foundation First**: Setting up Laravel, MySQL, Redis infrastructure, testing structure, and code quality tools.
2. **Database & Architecture Foundation**: Migrations, models, repositories, and services logic for the core domains without UI.
3. **Authentication & Authorization**: Securing access early.
4. **Core Features**: Catalog, Cart, Checkout, Orders, Admin (with appropriate branching for independent features).
5. **Progressive Enhancement**: Identifying partial updates to minimize page reloads without prematurely selecting a frontend framework, preserving full-page fallback.

### Dependency Graph

```mermaid
flowchart TD
    Env["1. Environment & Foundation"] --> DB["2. Database Foundation"]
    DB --> Auth["3. Auth & Authorization"]
    Auth --> Cat["4. Product Catalog"]
    Cat --> Cart["5. Cart & Wishlist"]
    Cat --> AdminCat["7A. Admin Catalog & Inventory"]
    Cart --> Check["6. Checkout, Orders & Payments"]
    Check --> AdminOrd["7B. Admin Order Management"]
    Cat --> Cache["8. Redis Cache Strategy"]
    Check --> QA["9. Final QA & Launch"]
    AdminCat --> QA
    AdminOrd --> QA
    Cache --> QA
```

### Detailed Implementation Phases & Task Sequencing

#### Phase 1: Environment & Application Foundation
- **Prerequisites:** Approved documentation.
- **Tasks:**
  - Initialize Laravel application structure.
  - Configure environments (local, testing).
  - Setup MySQL connection.
  - Set up Redis connection/infrastructure for the approved Redis responsibilities. Redis cache infrastructure must be available during foundation setup. Session and queue usage must follow the approved architecture/ADR and must not be assumed solely because Redis is available. (Do not implement application cache strategy here).
  - Configure code quality tools (Linting, static checks).
  - Implement global error handling (401, 403, 404, 419, 422, 429, 500) to ensure users never see raw framework errors.
- **Security Checkpoint:** Ensure `.env` is secure, debug mode disabled in production, error handling does not leak stack traces. Browser console deterrence is explicitly NOT treated as security.
- **Phase Completion Gate:** Laravel boots; MySQL connection works; Redis connection works; tests run; code-quality checks run; production-safe error handling exists.

#### Phase 2: Database Foundation
- **Prerequisites:** Phase 1 complete.
- **Tasks:**
  - Derive exact migration execution order from `04-database-design.md` foreign keys (e.g., Users and Categories must exist before Products/Variants, which exist before Cart/Orders).
  - Create migrations, enforcing approved indexes, constraints, and structural business invariants where appropriate.
  - Define Eloquent Models, relationships, and `$fillable` properties for mass-assignment protection.
  - Define factories and seeders that respect dependencies.
- **Phase Completion Gate:** `php artisan migrate:fresh --seed` runs cleanly; referenced tables exist before dependent foreign keys; indexes match approved database design; constraints/invariants are respected; factories/seeders work.

#### Phase 3: Authentication & Authorization Foundation
- **Prerequisites:** Phase 2 complete. Pending decision on Authentication package (e.g., Breeze/Fortify) must be resolved.
- **Tasks:**
  - Implement registration, login, logout, password reset using chosen package.
  - Setup session security (Redis driver).
  - Implement Role-based access control (Customer vs. Admin).
  - Implement core Policies/Gates (e.g., Address ownership, Cart ownership, Order ownership).
- **Security Checkpoint:** CSRF protection, rate limiting on login, secure password hashing, strict authorization enforcement for ownership (protect against IDOR).
- **Phase Completion Gate:** Authentication works; authorization works; ownership tests pass; IDOR tests pass; security checks pass.

#### Phase 4: Product Catalog (Read-Heavy)
- **Prerequisites:** Phase 3 complete.
- **Tasks:**
  - Implement Repositories and Services for Categories, Products, and Variants.
  - Enforce Active/Inactive scoping (BC-04).
  - Build Storefront UI (Blade + Tailwind) for browsing categories, product listings, product detail, and search (FR-007 to FR-010).
  - SEO validation: Semantic HTML, slugs, alt text on images.
- **Accessibility Checkpoint:** Color contrast, image alt text, focus states, keyboard navigation verified in implementation.
- **Performance Checkpoint:** Eager loading to prevent N+1 queries. 
- **Phase Completion Gate:** Catalog functionality works; active/inactive behavior is correct; N+1 issues are addressed; accessibility requirements are implemented; SEO requirements are addressed.

#### Phase 5: Cart & Wishlist
- **Prerequisites:** Phase 4 complete.
- **Tasks:**
  - Implement MySQL-persisted cart and wishlist logic in Services.
  - Implement quantity validation, stock validation against Variants (FR-015 to FR-019).
  - Build UI for Cart and Wishlist (Full-page fallback first).
  - Progressive enhancement: Implement partial updates (using pending frontend tech) where appropriate to minimize unnecessary full-page reloads. Core Cart/Wishlist functionality MUST NOT depend on this enhancement; full-page navigation must remain a fully functional fallback.
- **Security Checkpoint:** IDOR protection (cart belongs to user), server-side validation of requested quantities.
- **Phase Completion Gate:** Core full-page flow works; ownership is enforced; stock validation works; progressive enhancement is optional and does not replace fallback.

#### Phase 6: Checkout, Orders & Payments
- **Prerequisites:** Phase 5 complete. Pending decision on Payment Gateway must be resolved.
- **Tasks:**
  - Address selection & Coupon application (FR-020, FR-021).
  - Order summary and stock re-validation (FR-022, BC-06).
  - Implement pending checkout state.
  - Implement the approved MySQL transaction boundaries for local order/inventory state. Treat external payment initiation, verification, and webhook processing as separate boundaries. Follow the finalized payment orchestration ADR once the payment gateway is selected.
  - Final local order/payment state transition and cart clearing upon payment verification.
  - Order history UI for customers.
- **Security Checkpoint:** Secure payment boundaries, webhook signature verification, transaction atomicity for local state, IDOR protection on order history.
- **Rollback/Failure Consideration:** Handle payment gateway failures, webhook retries, concurrent stock depletion gracefully. Do not imply an external gateway can be rolled back via a MySQL rollback.
- **Phase Completion Gate:** Local transaction boundaries are correct; external payment boundary is respected; payment verification works; webhook handling works where applicable; inventory remains consistent; cart/order state remains consistent; failure/retry behavior is handled.

#### Phase 7A: Admin Catalog & Inventory
- **Prerequisites:** Phase 4 complete. Pending decision on Admin Panel approach must be resolved.
- **Tasks:**
  - Implement Admin CRUD for Categories, Products, Variants, Images, Inventory, Customers, Coupons.
- **Security Checkpoint:** Strict server-side authorization checking on all admin routes and actions. Hiding admin UI elements is never sufficient.
- **Phase Completion Gate:** Admin can manage catalog entities successfully; customers cannot access admin routes.

#### Phase 7B: Admin Order Management
- **Prerequisites:** Phase 6 complete. Pending decision on Admin Panel approach must be resolved.
- **Tasks:**
  - Implement Admin CRUD for Orders.
  - Admin Dashboard metrics.
- **Security Checkpoint:** Strict server-side authorization checking on all admin routes and actions.
- **Phase Completion Gate:** Admin can manage orders successfully; customers cannot access admin routes.

#### Phase 8: Redis & Cache Strategy Implementation
- **Prerequisites:** Phase 4 complete (Catalog domains must exist).
- **Tasks:**
  - Implement caching selectively for read-heavy domains (categories, active product listings, relatively stable storefront data, expensive read operations).
  - Define cache keys, TTL, and invalidation strategies (e.g., invalidate catalog cache when admin updates a product), and stale-data considerations.
- **Restrictions:** Do NOT blindly cache authoritative inventory state, payment state, order state, sensitive customer information, or security-sensitive authorization decisions. MySQL remains the authoritative persistent data store. Do not invent an unnecessarily complex caching architecture.
- **Phase Completion Gate:** Cache keys work; TTL works; invalidation works; stale-data behavior is understood; MySQL remains authoritative; cache failure does not corrupt business state.

#### Phase 9: Final QA & Launch
- **Prerequisites:** Phases 1–8 complete; all blocking implementation decisions resolved; all phase completion gates already passed; no known critical/high-severity unresolved defect remains.
- **Functional Regression:** Full regression across authentication, authorization, customer ownership, catalog, categories, products, variants, inventory, wishlist, cart, checkout, coupons, orders, payment flow, admin catalog, admin inventory, admin orders, customer management, and all approved business rules — verifying previously completed features still work together.
- **Business Rule Validation:** Explicitly verify only the approved business rules, e.g.: single vendor only; every product belongs to at least one category; product prices cannot be negative; inactive products cannot be purchased; orders cannot be modified after successful payment; stock cannot become negative; customer email addresses are unique; coupons cannot reduce an order below ₹0. Do not invent additional business rules.
- **Security Validation:** Authentication; authorization; admin authorization; resource ownership; IDOR protection; URL/route-parameter/request-payload manipulation resistance; CSRF; XSS; SQL injection protection; mass-assignment protection; secure password handling; session security; rate limiting where applicable; secure file uploads where applicable; payment/webhook security; sensitive error information exposure. Explicitly verify a customer cannot access another customer's protected resources by changing IDs, URLs, route parameters, or request payloads — encrypted/obfuscated IDs must never be treated as a replacement for authorization.
- **Error Experience Validation:** Verify production users never receive Laravel exception pages, stack traces, database errors, debugging information, or sensitive server information; verify appropriate user-facing handling for 401, 403, 404, 419, 422, 429, 500, payment failures, and request failures, per the approved `05-ui-design.md`.
- **Database Validation:** Production migrations execute correctly; foreign keys are correct; indexes match approved database design; constraints are enforced; business invariants are respected; seed/factory assumptions aren't misused in production; transactions follow approved boundaries; order/payment history remains consistent. Do not redesign the database during Phase 9 — if a genuine database-design change is discovered, follow the existing source-of-truth/ADR approval process.
- **Inventory & Concurrency Validation:** Stock never becomes negative; inactive products cannot be purchased; quantity validation works; concurrent purchase behavior follows approved architecture; inventory and order state remain consistent.
- **Payment Validation:** Verify the finalized payment implementation against the selected gateway and approved orchestration: payment initiation, verification, webhook signature verification, webhook idempotency, webhook retries, payment failure, payment success, order state transitions, cart clearing, inventory consistency. Do not treat an external payment gateway as part of an atomic MySQL transaction — MySQL transactions apply only to approved local database state.
- **Redis / Cache Validation:** Redis connection works; cache keys behave correctly; TTL behavior is correct; invalidation works; updated catalog data invalidates the right cache entries; stale-data behavior is understood; Redis failure does not corrupt authoritative business data; MySQL remains the persistent source of truth. Also verify any approved Redis session/queue responsibilities per architecture/ADR. Do not introduce new Redis responsibilities during final QA.
- **Progressive Enhancement Validation:** Core functionality remains fully usable through the approved full-page fallback; verify enhanced interactions where implemented (cart updates, cart removal, wishlist actions, filtering, sorting, search, coupon application, admin updates); verify failure of an enhanced interaction never makes the core feature unusable. Do not introduce or select a new frontend enhancement technology during Phase 9.
- **Accessibility Validation:** Implementation-level validation against the approved UI design and WCAG 2.2 AA target: keyboard navigation, visible focus states, semantic structure, form labels, validation/error messaging, contrast, non-color-only states, accessible status indicators, product color identification, dialog accessibility, navigation accessibility, touch target requirements, color-vision accessibility. Where practical, test protanopia/protanomaly, deuteranopia/deuteranomaly, and tritanopia/tritanomaly.
- **Responsive Validation:** Validate the implemented UI across approved responsive ranges (mobile, tablet, desktop, larger desktop where applicable) for customer navigation, admin navigation, product grids, product detail, cart, checkout, forms, tables, dialogs, filters, and responsive layouts generally. Do not redesign the UI during Phase 9 — if a genuine UI-design defect is found, follow the existing documentation synchronization process.
- **Performance Validation:** Database query performance, N+1 queries, eager loading, indexes, pagination, cache effectiveness, cache invalidation, image loading, asset loading, unnecessary full-page reloads, frontend payload, response time. Treat the documented `<200ms` target as a quality goal to measure, not an unconditional guarantee for every request under every environment. Do not optimize blindly.
- **SEO Validation:** Verify approved customer-facing SEO requirements where applicable: semantic HTML, headings, page titles, meta information, meaningful URLs, crawlable navigation, product/category content, image alt text, structured data where approved. Do not introduce new SEO features outside approved scope.
- **Production Configuration Review:** Production environment settings; debug disabled; secure environment secrets; database, Redis, cache, session, and (if approved) queue configuration; mail configuration if required; storage configuration; logging; error handling. Never expose secrets in source control.
- **Backup / Recovery Validation:** Where supported by the approved deployment/hosting plan: database backup strategy, restoration procedure, storage backup strategy where applicable, recovery expectations. Do not invent unapproved production infrastructure — if hosting or backup decisions remain pending, identify them as blocking production-readiness decisions rather than silently choosing a provider.
- **Documentation Synchronization:** Before launch, confirm requirements, architecture, database design, UI design, ADRs, the implementation plan, and technology/version information are all synchronized. If implementation differs from approved design, do not silently rewrite documentation — follow the existing discrepancy identification → implementation-vs-design determination → ADR/owner approval where necessary → source-document update → implementation synchronization workflow.
- **Final Launch Gate:** The project may proceed to launch only when: functional regression passes; approved business rules pass; authentication/authorization passes; IDOR/ownership tests pass; database validation passes; inventory/concurrency validation passes; payment validation passes where payment is enabled; Redis/cache validation passes; progressive-enhancement fallback passes; accessibility validation passes; responsive validation passes; performance validation passes; SEO validation passes; production configuration is safe; no critical/high-severity unresolved production blocker remains; documentation is synchronized; Definition of Done is satisfied; **and the owner explicitly approves production launch.** Phase 9 must end with an owner approval gate.

### Testing Strategy
- **Unit/Feature Tests:** Written alongside each feature implementation phase. Pattern: Feature → Implementation → Unit/Feature tests → Validation → Integration where needed.
- **Database Tests:** Ensure constraints and transactions hold.
- **Authorization/IDOR Tests:** Tests must verify Customer A cannot access Customer B's orders, addresses, cart, wishlist, or other protected resources by manipulating URLs, IDs, route parameters, or request payloads. Encrypted/obfuscated identifiers must never replace authorization.
- **Inventory Tests:** Tests must verify stock cannot become negative, quantity validation works, inactive products cannot be purchased, and concurrent purchase scenarios are handled per approved architecture.
- **Redis Tests:** Tests must verify (where relevant) cache is populated correctly, cache invalidation works, updated product/category data is reflected after invalidation, and cache failure does not corrupt authoritative business data.
- **Payment Tests:** Tests must verify (where applicable) payment verification, webhook signature validation, webhook retries/idempotency, payment failure handling, and local order state consistency. Do not invent provider-specific tests before the provider is selected.
- **Accessibility Tests:** Implementation/QA must verify approved UI requirements: keyboard accessibility, focus states, contrast, non-color-only states, form accessibility, color-vision accessibility.
- **Progressive Enhancement Tests:** Verify core action works through full-page fallback, enhanced interaction works where implemented, and failure of enhancement does not destroy core functionality.
- **Coverage:** Critical business rules must have automated test coverage before a phase is marked complete.

### Documentation Synchronization
Implementation must not silently modify approved architecture, requirements, UI design, or database design. If implementation reveals a potential change to an approved design (e.g., a database schema change):
1. Identify the discrepancy.
2. Determine whether it's an implementation mistake or a genuine change to the approved design.
3. If an implementation mistake, correct the implementation without changing the approved design.
4. If a genuine design change, document the proposed change, identify its impact, update/create the appropriate ADR if required, obtain explicit owner approval, then update the source document (e.g., `docs/04-database-design.md`), and only then synchronize implementation with the newly approved design.
5. Never silently modify source-of-truth documentation (`docs/04-database-design.md`, `docs/02-requirements.md`, `.ai/skills/project-context.md`, etc.).

- Update `docs/README.md` when technology versions are finalized.
- Update `docs/adr/` if pending decisions are resolved (Auth, Payment, Admin Panel).

### Definition of Done (DoD)
A task or phase is considered "done" when:
1. It functions according to the requirements and UI design.
2. It traces back to approved documentation.
3. Server-side validation and authorization are enforced.
4. Error handling is user-friendly (no stack traces).
5. Automated tests (feature/unit) pass.
6. Accessibility (WCAG 2.2 AA) and responsive behavior are verified.
7. Performance targets are met (e.g., N+1 queries avoided).
8. Relevant documentation is synchronized.

## Notes

### Pending Decisions (Blocking Factors)
The following decisions are unresolved and will block specific implementation phases:
1. **Authentication Package** (Blocks Phase 3): Must decide between Breeze, Fortify, or custom approach.
2. **Payment Gateway** (Blocks Phase 6): Required for checkout orchestration.
3. **Admin Panel Approach** (Blocks Phase 7A and 7B): Must decide between Filament or Custom Blade.
4. **Frontend Progressive Enhancement Technology** (Blocks Phase 5 enhancements): Which technology (e.g., Alpine.js, Livewire, native fetch) will be used for partial UI updates?

## Future Enhancements
- See `01-project-overview.md` and `05-ui-design.md` for future features (e.g., Staff RBAC, Product Reviews, Advanced Filtering, Branded Web Fonts) that are out of initial scope.

## Revision History
| Date | Change | Reason |
|---|---|---|
| 2026-08-16 | Initial creation | Establish the executable Implementation Plan |
| 2026-08-16 | Maintenance update | Corrected payment/DB transaction boundaries, clarified Redis foundation vs cache, clarified progressive enhancement fallbacks, improved dependency sequencing, strengthened migration order, and expanded testing/gate requirements |
| 2026-08-16 | Targeted revision | Clarified Admin Catalog vs. Admin Order dependencies, clarified Redis infrastructure responsibilities, strengthened source-of-truth/documentation change governance |
| 2026-08-16 | Maintenance update | Added Phase 9 (Final QA & Launch), aligned dependency graph with detailed phases, registered implementation plan in documentation index |
