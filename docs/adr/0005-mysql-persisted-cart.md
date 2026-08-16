# 0005 - MySQL-Persisted Shopping Cart

## Status
Accepted

## Context
A shopping cart is a highly stateful, per-customer collection of items. In many eCommerce architectures, cart data is treated as transient and stored in the user's session or a key-value store like Redis to optimize performance. We needed to decide where cart state lives and how durable it should be.

## Decision
We will persist shopping cart data in **MySQL** rather than using session storage or Redis.

Cart items will be stored as related records in the authoritative database, mapped to the authenticated user. This ensures that cart data is treated as durable business state.

## Alternatives Considered
- **Session-Based Cart:** Storing the cart array in the Laravel session. Rejected because the cart is lost when the session expires, and it becomes inaccessible across multiple devices (e.g., adding to cart on mobile, checking out on desktop).
- **Redis-Backed Cart:** Storing cart structures directly in Redis. Rejected because Redis in this architecture is designated as transient infrastructure. If Redis is flushed or evicted due to memory limits, active customer carts would be destroyed, directly impacting revenue.

## Consequences
- **Easier:** Cross-device persistence for authenticated customers is natively supported. A customer can build a cart on their phone and finish checking out on their laptop.
- **Easier:** Queryability. Carts can be analyzed for abandoned cart recovery, admin visibility, and business intelligence using standard SQL queries.
- **Easier:** Data consistency is guaranteed. Carts survive cache clears, Redis restarts, and session expirations.
- **Harder:** Slightly increased database write load, as every cart addition/modification requires a MySQL write. However, relative to catalog read volume, cart writes are infrequent and entirely manageable for standard MySQL deployments.
