# Database Design

## Purpose
This document defines the authoritative logical database design for Cloth Web. It translates the project's requirements, architectural principles, and business constraints into a normalized relational model. 

This is a logical design document. It is implementation-independent but precise enough to derive Laravel migrations and Eloquent models without inventing new business rules.

## Design Principles
- **MySQL Authoritative:** All persistent business data lives in MySQL. Redis is strictly for cache, sessions, and queue infrastructure (ADR-0004).
- **Snapshot Historical Integrity:** Orders and order items store snapshots of critical data (prices, addresses, product names) at the time of purchase. Modifying a product or deleting a customer address must never corrupt historical order records.
- **Monetary Representation:** All currency values are stored as integers representing paise (INR) to prevent floating-point calculation errors.
- **Opaque Public Identifiers:** External-facing resources (orders) use opaque references (e.g., `ORD-ABC123XYZ`) rather than sequential IDs to prevent enumeration. Slugs are used for public catalog SEO.
- **Three Kinds of Protection:** The design explicitly separates: (1) **Database Constraints** (foreign keys, uniqueness, non-null) protecting structural data integrity; (2) **Transactional Invariants** (e.g., atomic operations and row-level locking) preventing race conditions like negative stock; and (3) **Application/Service Business Rules** (e.g., calculating coupon logic, requiring products to have categories) enforced in Laravel code.

## Entity Relationship Diagram

```mermaid
erDiagram
    USERS ||--o{ ADDRESSES : "has many"
    USERS ||--o{ ORDERS : "has many"
    USERS ||--o{ WISHLIST_ITEMS : "has many"
    USERS ||--o| CARTS : "has one"
    
    CARTS ||--o{ CART_ITEMS : "contains"
    
    CATEGORIES ||--o{ CATEGORIES : "parent/child"
    CATEGORIES }o--o{ PRODUCTS : "belongs to many"
    
    PRODUCTS ||--o{ PRODUCT_VARIANTS : "has many"
    PRODUCTS ||--o{ PRODUCT_IMAGES : "has many"
    PRODUCTS ||--o{ WISHLIST_ITEMS : "in wishlists"
    
    PRODUCT_VARIANTS ||--o{ CART_ITEMS : "in carts"
    PRODUCT_VARIANTS ||--o{ ORDER_ITEMS : "historically referenced by"
    
    ORDERS ||--o{ ORDER_ITEMS : "contains"
    ORDERS ||--o{ ORDER_STATUS_HISTORIES : "tracks"
    ORDERS ||--o| PAYMENTS : "paid via"
    
    COUPONS ||--o{ ORDERS : "applied to"
```

## Detailed Entity Definitions

### users

#### Purpose
Stores customer accounts and administrator accounts (FR-001, FR-005, FR-046). Handles authentication securely while associating business data (orders, carts, wishlists) to the individual.

#### Columns
- `id` (Primary Key)
- `name`
- `email`
- `password` (Hashed by Laravel)
- `role` (Enum/String: 'customer', 'admin')
- `remember_token`
- `timestamps`

#### Relationships
- Has Many: `addresses`, `orders`, `wishlist_items`
- Has One: `cart`

#### Indexes
- `email` (Unique): Authentication lookup by email. The unique constraint implicitly provides the index.

#### Constraints
- `email` must be unique (BC-07).
- `password` cannot be null.

### addresses

#### Purpose
Stores saved shipping addresses for customers (FR-006). This is a mutable catalog of user addresses, completely decoupled from historical order shipping data.

#### Columns
- `id` (Primary Key)
- `user_id`
- `recipient_name`
- `phone`
- `address_line_1`
- `address_line_2`
- `city`
- `state`
- `postal_code`
- `country`
- `is_default` (Boolean)
- `timestamps`

#### Relationships
- Belongs To: `users`

#### Indexes
- `user_id`: Retrieval of a customer's address book. Foreign key index.

#### Constraints
- Foreign Key: `user_id` references `users`. Cascade on delete (if a user is deleted, their saved addresses are deleted — saved addresses have no historical significance; order shipping data is snapshotted separately on the order).

### categories

#### Purpose
Organizes products into a browsable hierarchy (FR-007, FR-034). Supports optional parent-child relationships for subcategories.

#### Columns
- `id` (Primary Key)
- `parent_id` (Nullable)
- `name`
- `slug`
- `description` (Nullable)
- `timestamps`

#### Relationships
- Belongs To: `categories` (as parent)
- Has Many: `categories` (as children)
- Belongs To Many: `products`

#### Indexes
- `slug` (Unique): SEO-friendly URL resolution. The unique constraint implicitly provides the index.
- `parent_id`: Retrieval of subcategories for a given parent. Foreign key index.

#### Constraints
- Foreign Key: `parent_id` references `categories`. Set null on delete (if a parent category is deleted, its subcategories become top-level rather than being orphaned or cascaded).
- `slug` must be unique. Slugs are globally unique across all categories, including any future soft-deleted records if soft delete is later introduced for categories.

### products

#### Purpose
Stores the core catalog items (FR-008, FR-029). Holds product-level information shared across all variants.

#### Columns
- `id` (Primary Key)
- `name`
- `slug`
- `description`
- `price` (Integer, stored in paise)
- `is_active` (Boolean)
- `timestamps`
- `deleted_at` (Soft delete)

#### Relationships
- Belongs To Many: `categories`
- Has Many: `product_variants`, `product_images`, `wishlist_items`

#### Indexes
- `slug` (Unique): SEO-friendly URL resolution. The unique constraint implicitly provides the index.
- `is_active`: Filtering inactive products from storefront catalog queries. Single-column index justified because the majority of storefront queries need only active products, and this is the highest-frequency filter.

#### Constraints
- `price` >= 0 (BC-03).
- `slug` must be unique.
- **Soft Delete and Slug Uniqueness:** When a product is soft-deleted, its `slug` remains present in the database. A new product cannot reuse a slug that belongs to a soft-deleted record — slugs are globally unique across both active and soft-deleted rows. No automatic slug-reuse mechanism exists unless a future explicit slug-reuse policy is introduced (e.g., permanently deleting the old record or reassigning the slug).
- Soft delete is used to hide products from the active catalog while retaining them for admin order-history viewing. Inactive/deleted items cannot be newly purchased, and the application must gracefully handle or clear cart/wishlist references.

### category_product

#### Purpose
Pivot table enforcing the business rule that a product can belong to multiple categories (BC-02).

#### Columns
- `category_id`
- `product_id`

#### Relationships
- Belongs To: `categories`, `products`

#### Indexes
- Composite Primary Key `(category_id, product_id)`: Provides an index for lookups in the `category_id → products` direction (i.e., "which products are in this category?"). This is the primary storefront access pattern.
- `product_id`: A standalone index on `product_id` supports reverse lookups in the `product → categories` direction (i.e., "which categories does this product belong to?"). The composite primary key's leading column is `category_id`, which does not efficiently support lookups starting from `product_id`. This reverse lookup is needed for product editing (displaying current categories) and for enforcing BC-02 during category deletion (checking if removing a category would leave a product with no categories).

#### Constraints
- Primary Key: Composite `(category_id, product_id)`.
- Foreign Key: `category_id` references `categories`. Cascade on delete (if a category is deleted, its pivot rows are removed — the application must verify BC-02 before allowing category deletion).
- Foreign Key: `product_id` references `products`. Cascade on delete.
- **Note:** The business invariant that "every product must have at least one category" (BC-02) is an Application/Service-level rule enforced during product creation, product category updates, and category deletion. The pivot table structural integrity merely guarantees valid relationships.

### product_images

#### Purpose
Stores multiple images for a product and manages their display order (FR-010, FR-032).

#### Columns
- `id` (Primary Key)
- `product_id`
- `file_path`
- `sort_order` (Integer, lowest value determines the primary/display image)
- `timestamps`

#### Relationships
- Belongs To: `products`

#### Indexes
- `product_id`: Retrieval of all images for a given product. Foreign key index.

#### Constraints
- Foreign Key: `product_id` references `products`. Cascade on delete.

### product_variants

#### Purpose
Stores specific physical variations of a product (e.g., Size S, Color Red) and tracks discrete stock levels (FR-033, FR-042).

#### Columns
- `id` (Primary Key)
- `product_id`
- `size` (String, Nullable)
- `color` (String, Nullable)
- `sku` (String, Nullable)
- `stock_quantity` (Integer)
- `timestamps`
- `deleted_at` (Soft delete)

#### Relationships
- Belongs To: `products`
- Has Many: `cart_items`, `order_items`

#### Indexes
- `product_id`: Retrieval of all variants for a given product (product detail page, admin variant management). Foreign key index.
- `sku`: If populated, SKU lookup for admin inventory management. Single-column index. Whether `sku` should carry a uniqueness constraint depends on the pending Variant Uniqueness / SKU Policy decision (see Pending Database Decisions).

#### Constraints
- Foreign Key: `product_id` references `products`. Cascade on delete (if a product is permanently deleted, its variants are deleted — but soft-deleted products retain their variants).
- `stock_quantity` >= 0 (BC-06).
- **Soft Delete and Variant Integrity:** Soft-deleted variants remain in the database for historical order reference (via `order_items.product_variant_id`). A soft-deleted variant cannot be added to carts or purchased.

### wishlist_items

#### Purpose
Persists a customer's desired products (FR-011).

#### Columns
- `id` (Primary Key)
- `user_id`
- `product_id`
- `timestamps`

#### Relationships
- Belongs To: `users`, `products`

#### Indexes
- Unique Composite `(user_id, product_id)`: Ensures a product appears in a customer's wishlist at most once. This composite unique constraint also serves as the primary access index for retrieving a customer's wishlist items (the leading column `user_id` supports "all wishlist items for this user" queries). No additional standalone `user_id` index is needed.

#### Constraints
- Unique Composite: `(user_id, product_id)`.
- Foreign Keys: `user_id` references `users` (cascade on delete), `product_id` references `products` (cascade on delete).

### carts

#### Purpose
Manages the persistent cart session for a logged-in user (FR-019, ADR-0005). Guest carts are explicitly out of scope for this architecture.

#### Columns
- `id` (Primary Key)
- `user_id`
- `timestamps`

#### Relationships
- Belongs To: `users`
- Has Many: `cart_items`

#### Indexes
- `user_id` (Unique): One cart per user. The unique constraint implicitly provides the index for user-to-cart lookup.

#### Constraints
- Foreign Key: `user_id` references `users`. Cascade on delete.

### cart_items

#### Purpose
Stores the specific product variants and quantities placed in a customer's cart (FR-015).

#### Columns
- `id` (Primary Key)
- `cart_id`
- `product_variant_id`
- `quantity` (Integer)
- `timestamps`

#### Relationships
- Belongs To: `carts`, `product_variants`

#### Indexes
- Unique Composite `(cart_id, product_variant_id)`: Prevents duplicate lines for the exact same variant in a cart. This composite unique constraint also serves as the primary access index for retrieving all items in a given cart (the leading column `cart_id` supports "all items in this cart" queries) and for checking whether a specific variant is already in the cart. No additional standalone `cart_id` index is needed — the composite constraint covers it.

#### Constraints
- Unique Composite: `(cart_id, product_variant_id)`.
- `quantity` >= 1.
- Foreign Keys: `cart_id` references `carts` (cascade on delete), `product_variant_id` references `product_variants`.

### coupons

#### Purpose
Manages discount codes that can be applied at checkout (FR-044).

#### Columns
- `id` (Primary Key)
- `code`
- `type` (Enum: 'fixed', 'percentage')
- `value` (Integer)
- `expires_at` (Timestamp, Nullable)
- `is_active` (Boolean)
- `timestamps`

#### Relationships
- Has Many: `orders` (historical record)

#### Indexes
- `code` (Unique): Checkout lookup by coupon code. The unique constraint implicitly provides the index.

#### Constraints
- `code` must be unique.
- `value` >= 0. For `fixed` discounts, this is a non-negative monetary value (in paise). For `percentage` discounts, application logic ensures it is a valid percentage range.
- The business invariant that "a coupon cannot reduce the order total below ₹0" (BC-08) is primarily calculated and validated by Application/Service logic, with the `orders.total >= 0` DB constraint acting as an absolute final safeguard.

### orders

#### Purpose
The order is a durable historical purchase record (FR-022, FR-026). Paid order contents and financial snapshots are immutable, preventing changes to customer profiles or live product prices from corrupting these records. The order lifecycle status and payment status, however, may evolve over time.

#### Columns
- `id` (Primary Key)
- `reference_number` (String, Opaque)
- `user_id`
- `coupon_id` (Nullable Foreign Key for internal tracking)
- `status` (Enum: 'pending', 'confirmed', 'preparing', 'shipped', 'delivered', 'cancelled')
- `subtotal` (Integer, in paise)
- `discount_amount` (Integer, in paise)
- `total` (Integer, in paise)
- `shipping_address` (JSON Snapshot: `recipient_name`, `phone`, `address_line_1`, `address_line_2`, `city`, `state`, `postal_code`, `country`)
- `coupon_code` (String, Nullable - Snapshot of applied coupon code)
- `timestamps`

#### Relationships
- Belongs To: `users`, `coupons` (nullable)
- Has Many: `order_items`, `order_status_histories`
- Has One: `payments`

#### Indexes
- `reference_number` (Unique): Public URL resolution and customer tracking. The unique constraint implicitly provides the index.
- `user_id, created_at` (Composite): Customer order history. The primary access pattern is "all orders for this customer, most recent first" (FR-026). A composite index on `(user_id, created_at)` supports this query efficiently — MySQL can use the index to both filter by user and return results in chronological order without a filesort. This is preferred over a standalone `user_id` index because the query always includes an ORDER BY on `created_at`.
- `status`: Admin dashboard filtering by order status (FR-037). Standalone index justified because admin order listing frequently filters by a single status value.

#### Constraints
- `total` >= 0.
- `subtotal` >= 0.
- `discount_amount` >= 0.
- Foreign Key: `user_id` references `users`. **Restrict on delete** (deleting a user must not silently destroy historical order records; user deletion must be handled at the application level — e.g., anonymization or prevention while orders exist).
- Foreign Key: `coupon_id` references `coupons`. **Set null on delete** (historical integrity relies on the `coupon_code` and `discount_amount` snapshots, not this foreign key; the foreign key provides internal traceability while the coupon record exists).

### order_items

#### Purpose
Immutable snapshot of exactly what was purchased, at what price, and in what quantity (FR-027). `product_variant_id` is retained for internal traceability only; historical order reconstruction strictly relies on the snapshot fields.

#### Columns
- `id` (Primary Key)
- `order_id`
- `product_variant_id` (Nullable Foreign Key for internal tracking)
- `product_name` (Snapshot)
- `variant_size` (Snapshot, Nullable)
- `variant_color` (Snapshot, Nullable)
- `unit_price` (Integer, Snapshot, in paise)
- `quantity` (Integer)
- `line_total` (Integer, Snapshot, in paise)
- `timestamps`

#### Relationships
- Belongs To: `orders`, `product_variants`

#### Indexes
- `order_id`: Retrieval of all items for a given order. Foreign key index. This is the primary access pattern (viewing order details).

#### Constraints
- Foreign Key: `order_id` references `orders`. **Cascade on delete** (if an order is deleted, its line items are deleted with it — but see cascade review: order deletion should be rare/restricted).
- Foreign Key: `product_variant_id` references `product_variants`. **Set null on delete** (if a variant is permanently deleted, the order item remains intact due to snapshot values; the nullable FK preserves referential integrity without losing historical data).
- `quantity` >= 1.
- `unit_price` >= 0.
- `line_total` >= 0.

### order_status_histories

#### Purpose
Maintains an audit trail of order lifecycle progressions (FR-039).

#### Columns
- `id` (Primary Key)
- `order_id`
- `status` (Enum)
- `notes` (Text, Nullable)
- `created_at`

#### Relationships
- Belongs To: `orders`

#### Indexes
- `order_id, created_at` (Composite): The primary access pattern is "all status entries for this order, in chronological order" (displaying the order's status timeline). A composite index on `(order_id, created_at)` supports both the filter and the sort without a filesort. This is preferred over a standalone `order_id` index because the query always includes chronological ordering.

#### Constraints
- Foreign Key: `order_id` references `orders`. **Cascade on delete** (status history is meaningless without its parent order).

### payments

#### Purpose
Records payment transaction state for an order (FR-023). Maintains provider-independence consistent with the pending payment gateway decision.

#### Columns
- `id` (Primary Key)
- `order_id`
- `provider` (String — generic payment-provider identifier; the specific provider is a Pending Decision)
- `gateway_reference` (String, Nullable — the external reference assigned by the payment provider for reconciliation)
- `status` (Enum: 'pending', 'successful', 'failed', 'refunded')
- `amount` (Integer, in paise)
- `timestamps`

#### Relationships
- Belongs To: `orders`

#### Indexes
- `order_id` (Unique): One payment record per order. The unique constraint implicitly provides the index for order-to-payment lookup.
- `gateway_reference`: Webhook/callback resolution — when a payment provider sends a callback, the system looks up the payment by gateway reference. Single-column index. Whether this should carry a uniqueness constraint (standalone or composite with `provider`) depends on the selected provider's reference semantics — see Pending Database Decisions.

#### Constraints
- Foreign Key: `order_id` references `orders`. **Restrict on delete** (a payment record must never be silently destroyed; it is a financial record).
- `amount` >= 0.

#### Payment Attempt Multiplicity

The current design models one payment record per order (`payments.order_id` is unique). This is consistent with the current requirements and pending payment architecture.

However, some payment workflows may require recording multiple payment attempts per order (e.g., a failed attempt followed by a successful retry). Whether the system needs to track individual payment attempts — and if so, whether that requires removing the unique constraint on `order_id` or introducing a separate `payment_attempts` table — is a **payment architecture decision that must be finalized before implementation**, once the payment provider and checkout orchestration are decided.

Until then, the one-payment-per-order model is preserved. The document does not claim that multiple payment attempts are supported.

---

## Checkout, Payment, and Inventory Consistency

The checkout flow coordinates multiple database entities and an external payment gateway. This section documents the **invariants** the database design must support and the **boundaries** between database transactions and external payment operations.

### Invariants (Non-Negotiable)

These invariants hold regardless of which specific checkout orchestration sequence is ultimately implemented:

1. **Stock must never become negative.** The `stock_quantity >= 0` constraint on `product_variants` is a database-level safeguard. Concurrent stock changes require transactional concurrency control (e.g., row-level locking via `SELECT ... FOR UPDATE`) to prevent race conditions where two concurrent checkouts both read sufficient stock and both deduct.

2. **Duplicate payment callbacks must not duplicate business effects.** Payment finalization must be idempotent — processing the same payment confirmation multiple times produces the same result as processing it once. The pending checkout state (including a unique payment reference) prevents duplicate order creation, duplicate stock deductions, or duplicate cart clearing.

3. **Critical business state must be persisted safely.** Order records, payment records, inventory changes, and cart transitions are MySQL-persisted operations protected by ACID transactions. Redis is never the authoritative store for these operations (ADR-0004).

4. **Database transactions protect atomic database operations.** A MySQL transaction may atomically protect whichever database operations belong to a finalized workflow — e.g., finalizing order status, deducting inventory, recording payment state, and clearing the cart. If any step within the transaction fails, the entire transaction rolls back, preventing partial state.

5. **Orders cannot be modified after successful payment** (BC-05). Order contents (items, quantities, prices, applied discounts) are locked after successful payment. Only the order lifecycle status may evolve.

### Database Transaction Boundary

A MySQL transaction can atomically protect multiple database operations within a single ACID commitment. The exact set of operations within the transaction depends on the finalized checkout orchestration (see Pending Orchestration Decision below).

Regardless of the final sequence, the transaction boundary guarantees:
- No partial order state is committed (e.g., order created but stock not deducted, or stock deducted but cart not cleared).
- Row-level locking prevents concurrent checkouts from producing negative stock.
- If any database step fails, the entire transaction rolls back cleanly.

### External Payment Boundary

The payment gateway is an external service that **cannot participate in a MySQL ACID transaction.** Payment and database operations are inherently two separate operations that must be coordinated safely. The architecture handles this by:

1. Establishing a pending checkout/payment state in MySQL *before* initiating payment with the external gateway.
2. Verifying payment *after* the gateway responds (via redirect callback and/or webhook).
3. Finalizing the order and related database operations only after verified payment.

Payment callbacks/webhooks may be asynchronous and may arrive in duplicate. The finalization logic is idempotent — whoever arrives first (redirect or webhook) finalizes; the second is a no-op.

### Pending Orchestration Decision

The **exact sequence** of the following operations relative to the external payment provider remains a **Pending Decision** awaiting payment architecture finalization:

- When is the order record created (before payment, after payment, or as a pending record before and finalized after)?
- When is inventory reserved or deducted (before payment initiation, after payment success, or using a reservation-then-deduction pattern)?
- When is the cart cleared or transitioned (after payment success, after order finalization, or as part of the atomic transaction)?
- How are payment failures, timeouts, and abandoned checkouts reconciled?

**What is decided:** The invariants above. The database transaction boundary. The external payment boundary. The idempotency requirement. The pending state pattern.

**What is NOT decided:** The specific ordering of order creation, inventory reservation/deduction, payment initiation, payment verification, cart clearing, and order finalization relative to the external payment redirect/callback/webhook flow. This sequence depends on the selected payment provider's integration model (redirect-based, embedded, server-to-server) and will be documented when the payment architecture is finalized.

The architecture document ([`03-system-architecture.md`](03-system-architecture.md) §Checkout Architecture) defines the flow diagram and failure scenarios at the architectural level. This database design provides the schema and invariants that any finalized orchestration must satisfy.

---

## Indexing Strategy

Every index in this design is derived from a realistic access pattern implied by the approved requirements. This section consolidates the indexing rationale and evaluates composite indexes.

### Index Classification

| Type | Description |
|---|---|
| **Primary Key** | Auto-increment `id` on every table. Clustered index in InnoDB. |
| **Unique** | Enforces uniqueness and provides an implicit index. Used for: `users.email`, `categories.slug`, `products.slug`, `coupons.code`, `orders.reference_number`, `carts.user_id`, `payments.order_id`. |
| **Unique Composite** | Enforces uniqueness across multiple columns and provides an implicit composite index. Used for: `wishlist_items(user_id, product_id)`, `cart_items(cart_id, product_variant_id)`, `category_product(category_id, product_id)` (as composite PK). |
| **Foreign Key** | Supports JOIN and cascade operations. Used on every foreign key column. |
| **Single-column** | Supports specific filtered queries. Used selectively. |
| **Composite** | Supports queries that filter AND sort on multiple columns. Used where the access pattern justifies it. |

### Composite Index Analysis

| Table | Index | Access Pattern | Justification |
|---|---|---|---|
| `orders` | `(user_id, created_at)` | Customer order history: `WHERE user_id = ? ORDER BY created_at DESC` (FR-026) | Composite avoids a filesort on `created_at` after filtering by user. The standalone `user_id` FK index would require an additional sort step. Customer order history is a frequent authenticated operation. |
| `order_status_histories` | `(order_id, created_at)` | Status timeline: `WHERE order_id = ? ORDER BY created_at` (FR-039 — order detail view) | Composite enables both filter and chronological sort from one index. Status history is read every time an order detail is viewed. |

### Indexes NOT Added (and Why)

| Candidate | Why Not Added |
|---|---|
| Standalone `cart_items.cart_id` | Already covered by the composite unique `(cart_id, product_variant_id)`. The unique constraint's leading column is `cart_id`, which supports "all items in this cart" queries. A standalone index would be redundant. |
| Standalone `wishlist_items.user_id` | Already covered by the composite unique `(user_id, product_id)`. Same reasoning — the leading column supports user-scoped queries. |
| `orders(status, created_at)` composite | Admin order filtering by status (FR-037) uses a standalone `status` index. Adding a composite `(status, created_at)` is speculative — admin listing queries may also filter by date range, customer, or combine multiple criteria. The standalone `status` index covers the confirmed requirement. If admin performance profiling later shows a need, this composite can be added. |
| `payments.provider` | Not useful until a provider is selected. Even then, payment lookups are by `order_id` (from order context) or `gateway_reference` (from webhook), not by provider alone. |
| Standalone `category_product.product_id` reverse lookup | **Added** (see `category_product` entity above). This IS needed for reverse lookups and BC-02 enforcement. Listed here to document that it was evaluated and included. |

### Index Summary Table

| Table | Index | Type | Columns |
|---|---|---|---|
| `users` | PK | Primary | `id` |
| `users` | unique | Unique | `email` |
| `addresses` | PK | Primary | `id` |
| `addresses` | FK | Foreign Key | `user_id` |
| `categories` | PK | Primary | `id` |
| `categories` | unique | Unique | `slug` |
| `categories` | FK | Foreign Key | `parent_id` |
| `products` | PK | Primary | `id` |
| `products` | unique | Unique | `slug` |
| `products` | single | Single-column | `is_active` |
| `category_product` | PK | Composite Primary | `(category_id, product_id)` |
| `category_product` | reverse | Single-column | `product_id` |
| `product_images` | PK | Primary | `id` |
| `product_images` | FK | Foreign Key | `product_id` |
| `product_variants` | PK | Primary | `id` |
| `product_variants` | FK | Foreign Key | `product_id` |
| `product_variants` | single | Single-column | `sku` |
| `wishlist_items` | PK | Primary | `id` |
| `wishlist_items` | unique composite | Unique Composite | `(user_id, product_id)` |
| `carts` | PK | Primary | `id` |
| `carts` | unique | Unique | `user_id` |
| `cart_items` | PK | Primary | `id` |
| `cart_items` | unique composite | Unique Composite | `(cart_id, product_variant_id)` |
| `coupons` | PK | Primary | `id` |
| `coupons` | unique | Unique | `code` |
| `orders` | PK | Primary | `id` |
| `orders` | unique | Unique | `reference_number` |
| `orders` | composite | Composite | `(user_id, created_at)` |
| `orders` | single | Single-column | `status` |
| `order_items` | PK | Primary | `id` |
| `order_items` | FK | Foreign Key | `order_id` |
| `order_status_histories` | PK | Primary | `id` |
| `order_status_histories` | composite | Composite | `(order_id, created_at)` |
| `payments` | PK | Primary | `id` |
| `payments` | unique | Unique | `order_id` |
| `payments` | single | Single-column | `gateway_reference` |

---

## Cascade Delete and Data Protection Review

Every foreign-key delete behavior is chosen to protect historical data integrity, especially paid orders and financial records.

| Parent | Child | FK Column | On Delete | Rationale |
|---|---|---|---|---|
| `users` | `addresses` | `user_id` | **Cascade** | Saved addresses are mutable user data with no historical significance (order shipping is snapshotted on the order). |
| `users` | `orders` | `user_id` | **Restrict** | Historical order and financial records must never be silently destroyed. User deletion must be handled at the application level. |
| `users` | `wishlist_items` | `user_id` | **Cascade** | Wishlist items are user-preference data with no business-critical history. |
| `users` | `carts` | `user_id` | **Cascade** | Cart is per-user transient shopping state. |
| `carts` | `cart_items` | `cart_id` | **Cascade** | Cart items are meaningless without their parent cart. |
| `categories` | `categories` | `parent_id` | **Set Null** | Subcategories become top-level rather than being orphaned or cascade-deleted. |
| `categories` | `category_product` | `category_id` | **Cascade** | Pivot rows are removed. Application must enforce BC-02 before allowing deletion. |
| `products` | `category_product` | `product_id` | **Cascade** | Pivot rows are removed with the product. |
| `products` | `product_images` | `product_id` | **Cascade** | Images belong to the product; no independent value. |
| `products` | `product_variants` | `product_id` | **Cascade** | Variants are structurally part of the product. Note: soft-deleted products retain variants. |
| `products` | `wishlist_items` | `product_id` | **Cascade** | Wishlist references to deleted products are cleaned up. |
| `product_variants` | `cart_items` | `product_variant_id` | **Cascade** | If a variant is permanently deleted, its cart references are cleaned up. Application should handle this gracefully (notify user). |
| `product_variants` | `order_items` | `product_variant_id` | **Set Null** | Historical order items must survive variant deletion. Snapshot fields preserve all necessary data. |
| `orders` | `order_items` | `order_id` | **Cascade** | Line items are structurally part of the order. Note: order deletion itself should be rare/restricted. |
| `orders` | `order_status_histories` | `order_id` | **Cascade** | Status history is meaningless without its parent order. |
| `orders` | `payments` | `order_id` | **Restrict** | Payment records are financial records that must never be silently destroyed. An order with a payment record cannot be deleted without explicit application-level handling. |
| `coupons` | `orders` | `coupon_id` | **Set Null** | Historical order integrity relies on `coupon_code` and `discount_amount` snapshots, not the FK. The FK provides internal traceability while the coupon exists. |

**Key protections:**
- **User → Orders:** Restrict. A user cannot be deleted while they have orders. Application must handle this (anonymize or prevent deletion).
- **Orders → Payments:** Restrict. An order with a payment record cannot be deleted. This protects financial audit trail.
- **Variants → Order Items:** Set Null. The FK goes null, but snapshot fields (`product_name`, `variant_size`, `variant_color`, `unit_price`, `quantity`, `line_total`) preserve the historical record.

---

## Pending Database Decisions

| Decision | Context | Impact |
|---|---|---|
| **Payment Provider** | The `payments.provider` column stores a generic string identifier. Specific JSON payload columns or additional provider-specific fields may be required depending on the chosen provider. | Schema may need extension once the provider is selected. |
| **Payment & Inventory Orchestration** | The exact sequence of order creation, inventory reservation/deduction, payment initiation, payment verification, cart clearing, and order finalization relative to the external payment provider remains pending. See §Checkout, Payment, and Inventory Consistency. | The database schema supports all candidate orchestration patterns; the final sequence determines which operations are grouped within the atomic transaction. |
| **Payment Attempt Model** | The current design records one payment per order (`payments.order_id` is unique). Whether multiple payment attempts per order need to be tracked is a payment architecture decision. See §Payment Attempt Multiplicity. | May require removing the unique constraint on `payments.order_id` or introducing a separate table. |
| **Provider-Scoped Gateway-Reference Uniqueness** | Once a provider is selected, determine whether `gateway_reference` is globally unique, unique per provider (composite `(provider, gateway_reference)`), or non-unique. | Affects whether a uniqueness constraint is added to `gateway_reference`. |
| **Variant Uniqueness / SKU Policy** | Whether `(product_id, size, color)` uniquely defines a variant, whether `sku` carries a uniqueness constraint, and the semantic meaning of SKU in this project require business confirmation. | Affects unique constraints on `product_variants`. |
| **Staff RBAC** | A formal Role-Based Access Control schema is deferred until Staff role features are explicitly required (FR-047). | May require a `roles`/`permissions` table structure or expansion of the `users.role` column. |

## Revision History
| Date | Change | Reason |
|---|---|---|
| 2026-08-15 | Initial creation | Documented authoritative logical schema |
| 2026-08-15 | Precision revision | Refined constraints, relationships, soft-delete policies, and transaction boundaries per architecture rules |
| 2026-08-16 | Final precision revision | Resolved checkout/payment/inventory sequencing contradiction; added query-driven indexing strategy with composite index analysis; made payment provider generic; clarified slug uniqueness with soft delete; documented payment attempt multiplicity as pending; added cascade delete review; final consistency audit |
