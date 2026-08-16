# 0002 - MVC, Service Layer, and Selective Repositories

## Status
Accepted

## Context
As a Laravel application grows, the default pattern of placing business logic and complex queries directly in controllers or Eloquent models often leads to bloated, untestable code ("fat controllers" or "fat models"). We needed to establish a structural contract for how requests flow through the application, where business rules live, and how data access is abstracted, ensuring the codebase remains maintainable as eCommerce logic (e.g., checkout, stock validation, promotions) becomes complex.

## Decision
We will use an **MVC + Service Layer architecture**, supplemented by the **selective use of the Repository Pattern**.

The typical flow for a business operation is:
`Route → Middleware → Controller → Form Request (where request validation/authorization is appropriate) → Service (for business logic) → Repository (where beneficial) → Model → Database`.

- **Controllers** remain thin orchestrators (handling HTTP requests and returning views/redirects).
- **Services** own business logic, cross-module orchestration, and domain rule enforcement.
- **Repositories** are used *selectively* to encapsulate complex, multi-faceted, or highly reused queries (e.g., Product filtering, Order lookups). They are intentionally omitted for trivial data access where standard Eloquent suffices.

## Alternatives Considered
- **Action Classes (Single-Responsibility Classes):** Using one class per action (e.g., `PlaceOrderAction`, `UpdateCartAction`). Rejected because grouping related behaviors into bounded Service classes (e.g., `CheckoutService`) is often more cohesive for typical eCommerce domains.
- **Mandatory Repository Pattern:** Forcing every database interaction through a repository. Rejected because it introduces unnecessary boilerplate and "ceremonial wrappers" around trivial Eloquent calls, slowing development without adding value.
- **Fat Controllers/Models (Default Laravel):** Rejected due to poor testability and violating the Single Responsibility Principle as business complexity increases.

## Consequences
- **Easier:** Testing business logic in isolation (services can mock repositories/external contracts).
- **Easier:** Finding where to put code. The separation of concerns is clear.
- **Harder:** Slightly more initial boilerplate compared to putting everything in the controller.
- **Locked in:** Changing this structural contract later would require a broad refactoring of the entire application layer.
