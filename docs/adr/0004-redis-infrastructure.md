# 0004 - Redis Infrastructure Boundary

## Status
Accepted

## Context
ECommerce applications typically experience high read volumes (catalog browsing, searching) and require robust background processing (order confirmation emails, image processing) and state management (sessions). Relying exclusively on MySQL for these transient, read-heavy, and asynchronous tasks can lead to database contention and poor performance. We needed to choose the appropriate infrastructure for caching, session storage, and queue management while ensuring the durability of critical business data.

## Decision
We will introduce **Redis** as the target infrastructure for caching, session management, and queue processing. 

Critically, a strict architectural boundary is established: **MySQL remains the sole authoritative, persistent data store.** Redis is strictly transient infrastructure. Every piece of data in Redis must either be rebuildable from MySQL (cache) or acceptable to lose without business data loss (sessions, queued jobs).

Redis queue contents are not authoritative business data. Critical business state must already be persisted in MySQL before a background job is dispatched. Queue jobs must have appropriate retry, failure, and recovery handling so that business correctness does not depend solely on successful queue processing.

Failure behaviors are explicitly differentiated:
- **Cache failure** — cache misses/fallback may increase database load; correctness must remain intact; cache loss must not cause business-data loss.
- **Session failure** — authentication/session state may become unavailable; users may need to authenticate again; persistent business data must remain safe in MySQL.
- **Queue failure** — asynchronous processing may be delayed; critical synchronous business transactions must not depend on queue completion; jobs should use appropriate retry/recovery mechanisms.

## Alternatives Considered
- **Database (MySQL) for Everything:** Using MySQL for cache, sessions, and queues. Rejected because it introduces unnecessary write contention on the primary database and is significantly slower for high-throughput transient data access.
- **Memcached:** Rejected because while it is an excellent cache, it lacks the data structures needed to robustly support Laravel's queue and session mechanisms, which would necessitate adding a third technology.
- **Redis as Primary Store (for Carts/Orders):** Rejected because Redis is typically configured for performance over durability. Losing cart contents or order state during a Redis restart or eviction is unacceptable.

## Consequences
- **Easier:** Scaling the application to handle high read traffic (catalog caching) and asynchronous workloads without overwhelming the MySQL database.
- **Easier:** Deploying horizontally scaled web servers, as session state is centralized in Redis rather than the local filesystem.
- **Harder:** Operational complexity increases slightly by requiring an additional infrastructure service to be provisioned, monitored, and maintained.
- **Locked in:** The application explicitly depends on Redis availability for optimal performance. The architecture must explicitly account for Redis failure behaviors across cache, session, and queue as defined above.
