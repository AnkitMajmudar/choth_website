# Requirements Specification

## Purpose

This document defines **what** the Cloth Web system must do — the
functional and non-functional requirements that constitute the
complete specification for the product described in
[`01-project-overview.md`](01-project-overview.md). It is the
authoritative source for requirements and the bridge between the
business documentation already written and the technical design
documents that will follow.

Every requirement here is implementation-independent. How the system
is built belongs in `03-system-architecture.md` and
`04-database-design.md` (both planned). This document defines the
**what** and the **acceptance criteria** — nothing more.

## Overview

The requirements below cover the full confirmed scope of the project
as documented in
[`project-context.md`](../.ai/skills/project-context.md) §Scope
Boundaries. They are organized into functional requirements (grouped
by role and feature area), non-functional requirements (grouped by
category), business constraints, operational constraints, external
dependencies, and key user stories.

Each requirement traces back to a confirmed source: a business goal,
a feature, a user role, or a business rule from the existing project
documentation. Nothing here was invented to fill a section.

## Details

### Requirement Classification

**Functional Requirements** use the identifier format `FR-NNN` and
describe specific system behaviors.

**Non-Functional Requirements** use the identifier format `NFR-NNN`
and describe quality attributes the system must exhibit.

**Priority scheme** (MoSCoW):

| Priority | Meaning |
|---|---|
| **Must** | Required for launch — the product does not function without this |
| **Should** | Important and expected, but not launch-blocking if deferred briefly |
| **Could** | Desirable for the initial release; can be added post-launch without rework |

**Requirement format — Functional:**

Each FR includes: Requirement ID, Title, Description, Priority,
Source (traced to a goal, feature, role, or business rule), and
Acceptance Criteria.

**Requirement format — Non-Functional:**

Each NFR includes: Requirement ID, Category, Description, and Target
(a measurable threshold, or explicitly "Target not yet defined").

---

### Functional Requirements — Customer

**Authentication & Accounts**

**FR-001: Customer Registration**
- **Description:** The system shall allow a visitor to create a
  customer account by providing a unique email address and a
  password.
- **Priority:** Must
- **Source:** Account Management feature; Business Rule (unique
  email per account)
- **Acceptance Criteria:**
  - A registration form collects email and password
  - The system rejects registration if the email is already in use
  - The system confirms successful registration
  - The new account is immediately usable for login

**FR-002: Customer Login**
- **Description:** The system shall allow a registered customer to
  log in using their email and password.
- **Priority:** Must
- **Source:** Account Management feature
- **Acceptance Criteria:**
  - A login form accepts email and password
  - Valid credentials grant access to the authenticated experience
  - Invalid credentials display an error without revealing which
    field was incorrect
  - The session persists across page navigations until logout or
    expiry

**FR-003: Customer Logout**
- **Description:** The system shall allow a logged-in customer to
  log out, ending their authenticated session.
- **Priority:** Must
- **Source:** Account Management feature
- **Acceptance Criteria:**
  - A logout action is accessible from any authenticated page
  - After logout, the user is returned to a public page
  - The previous session is no longer valid

**FR-004: Password Reset**
- **Description:** The system shall allow a customer to reset their
  password via a link sent to their registered email address.
- **Priority:** Must
- **Source:** Account Management feature; Goal 3 (secure checkout —
  account recovery supports trust)
- **Acceptance Criteria:**
  - A "forgot password" option is available from the login screen
  - The system sends a password reset link to the registered email
  - The reset link expires after a reasonable time
  - The customer can set a new password via the link
  - The old password is no longer valid after reset

**FR-005: Profile Management**
- **Description:** The system shall allow a logged-in customer to
  view and update their profile information (name, email, password).
- **Priority:** Should
- **Source:** User Profile feature
- **Acceptance Criteria:**
  - The customer can view their current profile information
  - The customer can update their name
  - The customer can change their email (new email must be unique)
  - The customer can change their password

**FR-006: Address Management**
- **Description:** The system shall allow a logged-in customer to
  save, edit, and delete shipping addresses for use during checkout.
- **Priority:** Should
- **Source:** User Profile feature; Checkout feature
- **Acceptance Criteria:**
  - The customer can add a new shipping address
  - The customer can edit an existing address
  - The customer can delete a saved address
  - Saved addresses are available for selection during checkout

---

**Product Catalog**

**FR-007: Browse Products by Category**
- **Description:** The system shall display products organized by
  categories and subcategories, allowing the customer to navigate
  the catalog by selecting a category.
- **Priority:** Must
- **Source:** Product Catalog feature; Storefront & Catalog module
- **Acceptance Criteria:**
  - Categories are visible on the storefront
  - Selecting a category displays only products belonging to that
    category
  - Subcategories are navigable from their parent category
  - The category view indicates the number of products available

**FR-008: View Product Details**
- **Description:** The system shall display a product detail page
  showing the product's name, description, images, price, available
  variants, and stock availability.
- **Priority:** Must
- **Source:** Product Catalog feature
- **Acceptance Criteria:**
  - Each product has a dedicated detail page
  - The page displays name, description, price, and images
  - Available variants (size, color) are shown with their
    availability
  - Out-of-stock variants are visually distinguished
  - The customer can select a variant before adding to cart

**FR-009: Search Products**
- **Description:** The system shall allow a customer to search for
  products by keyword, returning relevant results from the catalog.
- **Priority:** Must
- **Source:** Product Catalog feature; Goal 2 (fast shopping
  experience)
- **Acceptance Criteria:**
  - A search input is accessible from any storefront page
  - Search returns products matching the keyword in name or
    description
  - Results are displayed in a browsable format
  - No results displays a clear message

**FR-010: View Product Images**
- **Description:** The system shall display one or more images for
  each product, viewable in a format that allows the customer to
  assess the product visually.
- **Priority:** Must
- **Source:** Product Catalog feature
- **Acceptance Criteria:**
  - Each product displays at least one image
  - Multiple images are browsable (gallery or carousel)
  - Images are displayed at a quality sufficient for product
    assessment

---

**Wishlist**

**FR-011: Add Product to Wishlist**
- **Description:** The system shall allow a logged-in customer to
  add a product to their wishlist.
- **Priority:** Should
- **Source:** Wishlist feature
- **Acceptance Criteria:**
  - An "add to wishlist" action is available from the product
    detail page and catalog listings
  - The product is added to the customer's wishlist
  - The system confirms the addition
  - A product already in the wishlist is not duplicated

**FR-012: Remove Product from Wishlist**
- **Description:** The system shall allow a customer to remove a
  product from their wishlist.
- **Priority:** Should
- **Source:** Wishlist feature
- **Acceptance Criteria:**
  - A remove action is available for each wishlist item
  - The product is removed from the wishlist
  - The wishlist view updates to reflect the removal

**FR-013: View Wishlist**
- **Description:** The system shall display the customer's wishlist,
  showing saved products with their current price and availability.
- **Priority:** Should
- **Source:** Wishlist feature
- **Acceptance Criteria:**
  - The wishlist page shows all saved products
  - Each item displays current name, price, and availability
  - Products that are no longer available are indicated

**FR-014: Move Wishlist Item to Cart**
- **Description:** The system shall allow a customer to move a
  product from their wishlist to the shopping cart, selecting a
  variant if required.
- **Priority:** Could
- **Source:** Wishlist feature; Goal 2 (frictionless shopping)
- **Acceptance Criteria:**
  - An "add to cart" action is available for each wishlist item
  - If the product has variants, the customer is prompted to
    select one
  - The item is added to the cart
  - The item may optionally remain in or be removed from the
    wishlist

---

**Shopping Cart**

**FR-015: Add Product to Cart**
- **Description:** The system shall allow a customer to add a
  product to their shopping cart, requiring variant selection (size,
  color) when variants exist.
- **Priority:** Must
- **Source:** Shopping Cart feature; Business Rule (inactive products
  cannot be purchased)
- **Acceptance Criteria:**
  - The customer selects a variant (if applicable) before adding
  - The product is added to the cart with the selected variant
  - The system confirms the addition
  - Inactive products cannot be added to the cart
  - The system checks stock availability before adding

**FR-016: Update Cart Quantity**
- **Description:** The system shall allow a customer to change the
  quantity of any item in their cart.
- **Priority:** Must
- **Source:** Shopping Cart feature; Business Rule (stock cannot
  become negative)
- **Acceptance Criteria:**
  - The customer can increase or decrease the quantity
  - Quantity cannot be set below 1 (use remove instead)
  - Quantity cannot exceed available stock
  - The cart total updates to reflect the new quantity

**FR-017: Remove Item from Cart**
- **Description:** The system shall allow a customer to remove an
  item from their shopping cart.
- **Priority:** Must
- **Source:** Shopping Cart feature
- **Acceptance Criteria:**
  - A remove action is available for each cart item
  - The item is removed from the cart
  - The cart total updates to reflect the removal
  - Removing all items results in an empty cart state

**FR-018: View Cart Summary**
- **Description:** The system shall display the shopping cart
  contents with item details, quantities, individual prices, and a
  running total.
- **Priority:** Must
- **Source:** Shopping Cart feature
- **Acceptance Criteria:**
  - Each cart item shows product name, selected variant, unit
    price, quantity, and line total
  - A cart total is displayed, reflecting all items
  - The cart view is accessible from any page

**FR-019: Cart Persistence**
- **Description:** The system shall persist the shopping cart across
  browser sessions for logged-in customers.
- **Priority:** Should
- **Source:** Shopping Cart feature; Goal 2 (frictionless shopping)
- **Acceptance Criteria:**
  - A logged-in customer's cart is retained when they leave and
    return
  - Cart items remain associated with the customer's account
  - Items that become unavailable between sessions are flagged

---

**Checkout & Payment**

**FR-020: Enter Shipping Address**
- **Description:** The system shall require the customer to provide
  a shipping address during checkout, with the option to select a
  previously saved address.
- **Priority:** Must
- **Source:** Checkout feature
- **Acceptance Criteria:**
  - The checkout flow prompts for a shipping address
  - Saved addresses (see FR-006) are available for selection
  - The customer can enter a new address
  - Required address fields are validated before proceeding

**FR-021: Apply Coupon Code**
- **Description:** The system shall allow the customer to enter a
  coupon code during checkout, applying the corresponding discount
  to the order total.
- **Priority:** Must
- **Source:** Checkout feature; Business Rule (coupons cannot reduce
  an order below ₹0)
- **Acceptance Criteria:**
  - A coupon code input is available during checkout
  - Valid coupons apply the correct discount to the order total
  - Invalid or expired coupons display a clear error
  - The discount cannot reduce the order total below ₹0
  - The updated total is displayed after applying the coupon

**FR-022: View Order Summary Before Payment**
- **Description:** The system shall display a complete order summary
  — items, quantities, prices, discounts, shipping address, and
  final total — before the customer commits to payment.
- **Priority:** Must
- **Source:** Checkout feature; Goal 3 (trustworthy checkout)
- **Acceptance Criteria:**
  - All cart items are listed with their details
  - Any applied coupon discount is shown
  - The shipping address is displayed
  - The final total is clearly stated
  - The customer can return to the cart to make changes

**FR-023: Complete Payment**
- **Description:** The system shall allow the customer to complete
  payment for their order through an integrated payment gateway.
- **Priority:** Must
- **Source:** Payments feature; Goal 3 (secure checkout)
- **Acceptance Criteria:**
  - The customer is presented with a payment method
  - Successful payment results in order confirmation (see FR-024)
  - Failed payment displays a clear error and allows retry
  - Payment is processed securely
  - Note: payment gateway is pending decision (see
    [`project-context.md`](../.ai/skills/project-context.md) §Open
    Questions); acceptance criteria will be refined once the
    gateway is selected

**FR-024: Order Confirmation**
- **Description:** The system shall display an order confirmation
  to the customer after successful payment, including an order
  reference number.
- **Priority:** Must
- **Source:** Checkout feature; Goal 3 (trustworthy checkout)
- **Acceptance Criteria:**
  - A confirmation page is displayed immediately after successful
    payment
  - The confirmation includes an order reference number
  - The confirmation shows the order summary (items, total, address)
  - The order appears in the customer's order history (see FR-026)

**FR-025: Stock Validation at Checkout**
- **Description:** The system shall validate stock availability for
  all cart items at the time of checkout, preventing the order if
  any item has insufficient stock.
- **Priority:** Must
- **Source:** Business Rule (stock cannot become negative); Checkout
  feature
- **Acceptance Criteria:**
  - Stock is checked before payment is initiated
  - If any item is out of stock or has insufficient quantity, the
    customer is informed
  - The customer can adjust their cart before retrying
  - Concurrent purchases cannot result in negative stock

---

**Order Management**

**FR-026: View Order History**
- **Description:** The system shall display a list of all past
  orders for the logged-in customer, sorted by most recent first.
- **Priority:** Must
- **Source:** Order Tracking feature
- **Acceptance Criteria:**
  - The order history page lists all of the customer's orders
  - Each entry shows order reference, date, total, and status
  - Orders are sorted with the most recent first

**FR-027: View Order Details**
- **Description:** The system shall allow a customer to view the
  full details of any of their past orders.
- **Priority:** Must
- **Source:** Order Tracking feature
- **Acceptance Criteria:**
  - Selecting an order from the history displays its full details
  - Details include items, quantities, prices, discounts, shipping
    address, total paid, and payment status
  - The customer can only view their own orders

**FR-028: Track Order Status**
- **Description:** The system shall display the current status of
  an order (e.g. confirmed, preparing, shipped, delivered) to the
  customer.
- **Priority:** Must
- **Source:** Order Tracking feature; Goal 2 (frictionless shopping
  — post-purchase confidence)
- **Acceptance Criteria:**
  - Each order displays its current status
  - Status updates are reflected when the administrator changes
    them (see FR-040)
  - The customer can distinguish between active and completed
    orders

---

### Functional Requirements — Administrator

**Product Management**

**FR-029: Create Product**
- **Description:** The system shall allow the administrator to
  create a new product with a name, description, price, category
  assignment, images, and variants.
- **Priority:** Must
- **Source:** Admin Dashboard feature; Business Rule (every product
  must belong to at least one category); Business Rule (prices
  cannot be negative)
- **Acceptance Criteria:**
  - The admin can enter product name, description, and price
  - At least one category must be selected
  - Price must be zero or greater
  - The product is created and visible in the admin product list
  - Images and variants can be added during or after creation

**FR-030: Edit Product**
- **Description:** The system shall allow the administrator to edit
  any field of an existing product.
- **Priority:** Must
- **Source:** Admin Dashboard feature; Goal 4 (easy product
  management)
- **Acceptance Criteria:**
  - The admin can modify name, description, price, and categories
  - Updated information is immediately reflected on the storefront
  - The system enforces the same validation as creation (category
    required, non-negative price)

**FR-031: Activate and Deactivate Product**
- **Description:** The system shall allow the administrator to mark
  a product as active or inactive, controlling its visibility and
  purchasability on the storefront.
- **Priority:** Must
- **Source:** Admin Dashboard feature; Business Rule (inactive
  products cannot be purchased)
- **Acceptance Criteria:**
  - The admin can toggle a product between active and inactive
  - Inactive products are not displayed to customers in the
    catalog
  - Inactive products cannot be added to cart or purchased
  - The admin can still view and edit inactive products

**FR-032: Manage Product Images**
- **Description:** The system shall allow the administrator to
  upload, reorder, and remove images for a product.
- **Priority:** Must
- **Source:** Admin Dashboard feature; Product Catalog feature
- **Acceptance Criteria:**
  - The admin can upload one or more images per product
  - The admin can reorder images (to set a primary/display image)
  - The admin can remove images
  - Uploaded images are displayed on the product detail page

**FR-033: Manage Product Variants**
- **Description:** The system shall allow the administrator to
  define, edit, and remove variants (e.g. size, color) for a
  product, each with its own stock level.
- **Priority:** Must
- **Source:** Admin Dashboard feature; Product Variants feature
- **Acceptance Criteria:**
  - The admin can add variant options (e.g. size: S, M, L; color:
    Red, Blue)
  - Each variant has its own stock quantity
  - The admin can edit or remove existing variants
  - Variants are reflected on the product detail page for customer
    selection

---

**Category Management**

**FR-034: Create Category**
- **Description:** The system shall allow the administrator to
  create a new product category, optionally as a subcategory of an
  existing category.
- **Priority:** Must
- **Source:** Admin Dashboard feature; Storefront & Catalog module
- **Acceptance Criteria:**
  - The admin can create a category with a name
  - The admin can designate a parent category (for subcategories)
  - The new category is available for product assignment

**FR-035: Edit Category**
- **Description:** The system shall allow the administrator to edit
  a category's name and parent assignment.
- **Priority:** Must
- **Source:** Admin Dashboard feature
- **Acceptance Criteria:**
  - The admin can rename a category
  - The admin can change a category's parent
  - Changes are reflected on the storefront

**FR-036: Delete Category**
- **Description:** The system shall allow the administrator to
  delete a category, provided it does not violate the business rule
  that every product must belong to at least one category.
- **Priority:** Must
- **Source:** Admin Dashboard feature; Business Rule (every product
  must belong to at least one category)
- **Acceptance Criteria:**
  - The admin can delete a category that has no products or whose
    products also belong to other categories
  - The system prevents deletion of a category if it would leave
    any product with no category
  - Subcategories are handled appropriately (reassigned or
    prevented from orphaning)

---

**Order Management (Admin)**

**FR-037: View All Orders**
- **Description:** The system shall display a list of all customer
  orders to the administrator, with filtering and sorting
  capabilities.
- **Priority:** Must
- **Source:** Admin Dashboard feature; Order Management module
- **Acceptance Criteria:**
  - All orders are listed with reference number, customer, date,
    total, and status
  - The admin can sort by date, total, or status
  - The admin can filter by status

**FR-038: View Order Details (Admin)**
- **Description:** The system shall allow the administrator to view
  the complete details of any order.
- **Priority:** Must
- **Source:** Admin Dashboard feature
- **Acceptance Criteria:**
  - Selecting an order displays all items, quantities, prices,
    discounts, customer details, shipping address, payment status,
    and order status
  - The admin can view any customer's order

**FR-039: Update Order Status**
- **Description:** The system shall allow the administrator to
  update the status of an order through its lifecycle (e.g.
  confirmed → preparing → shipped → delivered).
- **Priority:** Must
- **Source:** Admin Dashboard feature; Business Rule (orders cannot
  be modified after successful payment — status progression, not
  content modification)
- **Acceptance Criteria:**
  - The admin can advance an order's status
  - Status changes are reflected in the customer's order view
    (see FR-028)
  - The system prevents modification of order contents (items,
    quantities, prices) after successful payment
  - Status history is preserved

---

**Customer Management (Admin)**

**FR-040: View Customer List**
- **Description:** The system shall display a list of all registered
  customers to the administrator.
- **Priority:** Should
- **Source:** Admin Dashboard feature
- **Acceptance Criteria:**
  - All registered customers are listed with name, email, and
    registration date
  - The admin can search or filter customers

**FR-041: View Customer Details**
- **Description:** The system shall allow the administrator to view
  a customer's profile and their order history.
- **Priority:** Should
- **Source:** Admin Dashboard feature
- **Acceptance Criteria:**
  - Selecting a customer displays their profile information
  - The customer's order history is accessible from their profile

---

**Inventory Management**

**FR-042: View Stock Levels**
- **Description:** The system shall display current stock levels for
  all products and their variants to the administrator.
- **Priority:** Must
- **Source:** Admin Dashboard feature; Business Rule (stock cannot
  become negative)
- **Acceptance Criteria:**
  - Stock levels are visible per product and per variant
  - Low-stock items are highlighted or filterable
  - Stock quantities reflect actual available inventory

**FR-043: Update Stock Quantities**
- **Description:** The system shall allow the administrator to
  manually update stock quantities for any product variant.
- **Priority:** Must
- **Source:** Admin Dashboard feature
- **Acceptance Criteria:**
  - The admin can set the stock quantity for any variant
  - Stock cannot be set to a negative value
  - Updated quantities are immediately reflected in storefront
    availability

---

**Coupon Management**

**FR-044: Create Coupon**
- **Description:** The system shall allow the administrator to
  create discount coupons with a code, discount value or percentage,
  and optional expiration date.
- **Priority:** Must
- **Source:** Checkout feature; Business Rule (coupons cannot reduce
  an order below ₹0)
- **Acceptance Criteria:**
  - The admin can create a coupon with a unique code
  - The admin can set a fixed amount or percentage discount
  - The admin can set an expiration date (optional)
  - The coupon is available for customer use after creation

**FR-045: Manage Coupons**
- **Description:** The system shall allow the administrator to view,
  edit, and deactivate existing coupons.
- **Priority:** Should
- **Source:** Admin Dashboard feature
- **Acceptance Criteria:**
  - All coupons are listed with code, discount, status, and
    expiration
  - The admin can edit coupon details
  - The admin can deactivate a coupon (preventing further use)
  - Deactivated coupons are no longer valid at checkout

---

**Dashboard**

**FR-046: Admin Dashboard Overview**
- **Description:** The system shall provide the administrator with a
  dashboard displaying key operational information at a glance.
- **Priority:** Should
- **Source:** Admin Dashboard feature; Goal 4 (easy product/order
  management)
- **Acceptance Criteria:**
  - The dashboard displays recent orders
  - The dashboard highlights low-stock products
  - The dashboard shows a summary of key metrics (total orders,
    total customers, total products)
  - The dashboard is the default landing page for the admin

---

### Functional Requirements — Future Roles

**FR-047: Staff Role (Planned)**
- **Description:** The system shall support a staff role with
  limited administrative permissions, scoped to specific operational
  tasks.
- **Priority:** Could (deferred to a future milestone)
- **Source:** Staff role
  ([`01-project-overview.md`](01-project-overview.md) §User Roles)
- **Acceptance Criteria:**
  - Staff users can be created by the administrator
  - Staff permissions are a defined subset of administrator
    capabilities
  - Specific permissions and scope are not yet defined — to be
    documented when this milestone is reached

---

### Non-Functional Requirements

**NFR-001: Page Load Performance**
- **Category:** Performance
- **Description:** The system shall load pages within a responsive
  timeframe across the storefront and admin dashboard.
- **Target:** Target not yet defined. Will be established once the
  first user-facing pages are built and measurable (see
  [`00-project-principles.md`](00-project-principles.md) §Future
  Enhancements).

**NFR-002: Mobile Responsiveness**
- **Category:** Usability
- **Description:** The system shall render correctly and be fully
  functional on mobile devices, tablets, and desktops, designed
  mobile-first.
- **Target:** All storefront pages must be usable on viewports from
  320px width upward. See
  [`project-context.md`](../.ai/skills/project-context.md) §Project
  Preferences (mobile-first).

**NFR-003: Accessibility**
- **Category:** Usability
- **Description:** The system shall meet WCAG AA accessibility
  standards as a baseline.
- **Target:** WCAG 2.1 Level AA compliance. See
  [`00-project-principles.md`](00-project-principles.md)
  §Accessibility.

**NFR-004: Security — Data Protection**
- **Category:** Security
- **Description:** The system shall protect customer data, payment
  information, and credentials against unauthorized access,
  disclosure, and tampering.
- **Target:** All security defaults defined in
  [`00-project-principles.md`](00-project-principles.md) §Security
  Walkthrough must be met for every endpoint.

**NFR-005: Security — Input Handling**
- **Category:** Security
- **Description:** The system shall validate and sanitize all user
  input to prevent injection, cross-site scripting, and cross-site
  request forgery attacks.
- **Target:** Zero tolerance for unvalidated user input reaching
  storage or display.

**NFR-006: Availability**
- **Category:** Reliability
- **Description:** The system shall be available and functional
  during normal operating conditions.
- **Target:** Target not yet defined. Hosting solution is a pending
  decision (see
  [`project-context.md`](../.ai/skills/project-context.md) §Open
  Questions).

**NFR-007: Browser Compatibility**
- **Category:** Compatibility
- **Description:** The system shall function correctly on the
  current stable versions of major browsers (Chrome, Firefox,
  Safari, Edge).
- **Target:** Full functionality on the latest two major versions
  of each browser.

**NFR-008: Search Engine Optimization**
- **Category:** Discoverability
- **Description:** The storefront pages shall follow SEO best
  practices to support organic search discoverability.
- **Target:** Target not yet defined. Specific Lighthouse SEO score
  targets will be set once pages are measurable.

**NFR-009: Data Integrity**
- **Category:** Reliability
- **Description:** The system shall enforce data integrity
  constraints — referential integrity, uniqueness, and non-negative
  stock — at the data layer, not solely at the application layer.
- **Target:** Zero data integrity violations in production.

**NFR-010: Maintainability**
- **Category:** Maintainability
- **Description:** The system shall be structured so that changes to
  one feature area do not require changes to unrelated areas.
- **Target:** Adherence to the architectural and coding conventions
  defined in
  [`00-project-principles.md`](00-project-principles.md).

---

### Business Constraints

These are non-negotiable business rules that constrain system
behavior. Each is confirmed in
[`project-context.md`](../.ai/skills/project-context.md) §Business
Rules.

| ID | Constraint | Enforced By |
|---|---|---|
| BC-01 | Single vendor only — no multi-seller capability | Scope boundary |
| BC-02 | Every product must belong to at least one category | FR-029, FR-036 |
| BC-03 | Product prices cannot be negative | FR-029, FR-030 |
| BC-04 | Inactive products cannot be purchased | FR-015, FR-031 |
| BC-05 | Orders cannot be modified after successful payment | FR-039 |
| BC-06 | Stock cannot become negative | FR-016, FR-025, FR-043 |
| BC-07 | Every customer account uses a unique email address | FR-001, FR-005 |
| BC-08 | Coupons cannot reduce an order total below ₹0 | FR-021, FR-044 |

### Operational Constraints

| Constraint | Status |
|---|---|
| Payment gateway integration is required for checkout | Gateway pending decision |
| Email delivery is required for password reset and order confirmation | Email service pending decision |
| Shipping provider integration is required for order fulfillment | Shipping provider pending decision |
| All images are stored locally | Confirmed (see [`project-context.md`](../.ai/skills/project-context.md) §Confirmed Decisions) |
| Primary currency is Indian Rupee (₹) | Assumed (see [`01-project-overview.md`](01-project-overview.md) §Assumptions) |
| Primary language is English | Assumed (see [`01-project-overview.md`](01-project-overview.md) §Assumptions) |

### External Dependencies

| Dependency | Purpose | Status |
|---|---|---|
| Payment Gateway | Process customer payments during checkout | Pending Decision |
| Email Service | Send transactional emails (password reset, order confirmation) | Pending Decision |
| Shipping Provider | Calculate shipping costs and track deliveries | Pending Decision |
| Image Optimization | Optimize product images for web delivery | Pending Decision |

All external dependencies are documented as open questions in
[`project-context.md`](../.ai/skills/project-context.md) §Open
Questions. Requirements involving these dependencies (FR-023, FR-004,
FR-024) will have their acceptance criteria refined once decisions
are finalized.

---

### User Stories

The following key user stories represent the primary flows through
the product. They are not exhaustive — the functional requirements
above are the authoritative specification. These stories provide
narrative context for the most important journeys.

---

**US-01: Customer Purchases a Product**

```
As a customer
I want to find a clothing item, select my size and color, and buy it
So that I receive the clothing I want without visiting a physical store

Acceptance Criteria:
- I can browse or search the catalog to find a product
- I can view product details, images, and available variants
- I can select a size and color and add the item to my cart
- I can review my cart and proceed to checkout
- I can enter my shipping address and complete payment
- I receive an order confirmation with a reference number
```
Traces to: FR-007 through FR-010, FR-015, FR-018, FR-020, FR-022
through FR-024

---

**US-02: Customer Manages Their Wishlist**

```
As a customer
I want to save products I'm interested in for later
So that I can return and purchase them when I'm ready

Acceptance Criteria:
- I can add a product to my wishlist from the catalog or product page
- I can view all my saved items in one place
- I can move a wishlist item to my cart when ready to buy
- I can remove items I'm no longer interested in
```
Traces to: FR-011 through FR-014

---

**US-03: Customer Tracks an Order**

```
As a customer
I want to see the status of my orders after purchase
So that I know when to expect delivery

Acceptance Criteria:
- I can view a list of all my past orders
- I can see the current status of each order
- I can view the full details of any order
```
Traces to: FR-026 through FR-028

---

**US-04: Administrator Manages Products**

```
As an administrator
I want to add, edit, and organize products in the catalog
So that customers see an accurate, well-curated selection

Acceptance Criteria:
- I can create a product with name, description, price, category,
  images, and variants
- I can edit any product's information
- I can activate or deactivate a product
- I can manage stock levels for each variant
```
Traces to: FR-029 through FR-033, FR-042, FR-043

---

**US-05: Administrator Processes Orders**

```
As an administrator
I want to view incoming orders and update their status
So that customers receive their purchases and can track progress

Acceptance Criteria:
- I can see all orders with their current status
- I can view the full details of any order
- I can update an order's status as it moves through fulfillment
```
Traces to: FR-037 through FR-039

---

**US-06: Customer Applies a Discount**

```
As a customer
I want to enter a coupon code at checkout
So that I receive a discount on my order

Acceptance Criteria:
- I can enter a coupon code during checkout
- A valid coupon reduces my order total
- The discount cannot reduce my total below ₹0
- An invalid or expired code shows a clear error
```
Traces to: FR-021

---

### Requirement Traceability

This matrix maps each functional requirement back to its source
business goal, feature, and role.

**Goals key** (from
[`project-context.md`](../.ai/skills/project-context.md) §Goals):
G1 = Professional UI, G2 = Fast shopping, G3 = Secure checkout,
G4 = Easy admin management, G5 = Scalable architecture.

| Requirement | Goal | Feature / Module | Role |
|---|---|---|---|
| FR-001 | G3 | Account Management | Customer |
| FR-002 | G2, G3 | Account Management | Customer |
| FR-003 | G2 | Account Management | Customer |
| FR-004 | G3 | Account Management | Customer |
| FR-005 | G2 | User Profile | Customer |
| FR-006 | G2 | User Profile, Checkout | Customer |
| FR-007 | G1, G2 | Product Catalog | Customer |
| FR-008 | G1, G2 | Product Catalog | Customer |
| FR-009 | G2 | Product Catalog | Customer |
| FR-010 | G1 | Product Catalog | Customer |
| FR-011 | G2 | Wishlist | Customer |
| FR-012 | G2 | Wishlist | Customer |
| FR-013 | G2 | Wishlist | Customer |
| FR-014 | G2 | Wishlist | Customer |
| FR-015 | G2 | Shopping Cart | Customer |
| FR-016 | G2 | Shopping Cart | Customer |
| FR-017 | G2 | Shopping Cart | Customer |
| FR-018 | G2 | Shopping Cart | Customer |
| FR-019 | G2 | Shopping Cart | Customer |
| FR-020 | G3 | Checkout | Customer |
| FR-021 | G2 | Checkout | Customer |
| FR-022 | G3 | Checkout | Customer |
| FR-023 | G3 | Payments | Customer |
| FR-024 | G3 | Checkout | Customer |
| FR-025 | G3 | Checkout | Customer |
| FR-026 | G2 | Order Tracking | Customer |
| FR-027 | G2 | Order Tracking | Customer |
| FR-028 | G2 | Order Tracking | Customer |
| FR-029 | G4 | Admin Dashboard | Admin |
| FR-030 | G4 | Admin Dashboard | Admin |
| FR-031 | G4 | Admin Dashboard | Admin |
| FR-032 | G4 | Admin Dashboard | Admin |
| FR-033 | G4 | Admin Dashboard | Admin |
| FR-034 | G4 | Admin Dashboard | Admin |
| FR-035 | G4 | Admin Dashboard | Admin |
| FR-036 | G4 | Admin Dashboard | Admin |
| FR-037 | G4 | Admin Dashboard | Admin |
| FR-038 | G4 | Admin Dashboard | Admin |
| FR-039 | G4 | Admin Dashboard | Admin |
| FR-040 | G4 | Admin Dashboard | Admin |
| FR-041 | G4 | Admin Dashboard | Admin |
| FR-042 | G4 | Admin Dashboard | Admin |
| FR-043 | G4 | Admin Dashboard | Admin |
| FR-044 | G4 | Admin Dashboard | Admin |
| FR-045 | G4 | Admin Dashboard | Admin |
| FR-046 | G4 | Admin Dashboard | Admin |
| FR-047 | — | Staff Role (future) | Staff |
| NFR-001 | G2 | All | All |
| NFR-002 | G1 | Storefront | Customer |
| NFR-003 | G1 | All | All |
| NFR-004 | G3 | All | All |
| NFR-005 | G3 | All | All |
| NFR-006 | G2 | All | All |
| NFR-007 | G1 | Storefront | Customer |
| NFR-008 | G2 | Storefront | Customer |
| NFR-009 | G5 | All | All |
| NFR-010 | G5 | All | All |

---

### Assumptions (Requirements Scope)

These are assumptions specific to the requirements in this document.
For product-level and business-level assumptions, see
[`01-project-overview.md`](01-project-overview.md) §Assumptions.

- Guest checkout (purchasing without an account) is not included in
  the current requirements. Customers must register to purchase.
- Order cancellation and return/refund workflows are not included in
  the current requirements. They may be added as future
  enhancements.
- Shipping cost calculation is not detailed in the current
  requirements — the shipping provider is a pending decision.
- Tax calculation rules are not specified. If applicable, they will
  be documented once tax requirements are confirmed.
- Notification preferences (email opt-in/opt-out) are not included
  in the current requirements.
- Product reviews and ratings are not included in the current
  requirements (see Future Enhancements).
- Multi-image variant-specific images (e.g. different images per
  color) are not specified as a requirement. Product images are
  managed at the product level.

### Out of Scope (Requirements Scope)

The following are explicitly excluded from this requirements
specification, consistent with the project scope boundaries in
[`project-context.md`](../.ai/skills/project-context.md) §Scope
Boundaries:

- Multi-vendor or marketplace requirements
- Auction or bidding functionality
- Wholesale or B2B pricing tiers
- Native mobile application requirements
- Subscription or recurring billing
- Social login (OAuth with Google, Facebook, etc.)
- Real-time chat or customer support system
- Advanced analytics or reporting beyond the admin dashboard overview

## Notes

- Requirements involving external dependencies (FR-023 for payment,
  FR-004 for email) carry a noted dependency on pending decisions.
  Their acceptance criteria will be refined — not fundamentally
  changed — once those decisions are made.
- The FR numbering is sequential and stable. Future requirements
  should continue from FR-048 onward. Do not renumber existing
  requirements.
- Business constraints (BC-01 through BC-08) are sourced directly
  from the confirmed business rules in `project-context.md` and are
  non-negotiable without explicit scope change approval.
- The traceability matrix maps every requirement to at least one
  business goal. Requirements that cannot be traced to a confirmed
  goal should be questioned before being added.

## Future Enhancements

The following are anticipated future requirements, consistent with
[`01-project-overview.md`](01-project-overview.md) §Future
Enhancements. They are not part of the current specification:

- **Guest checkout** — allowing purchase without account creation
- **Order cancellation and returns** — customer-initiated
  cancellation and return/refund workflows
- **Product reviews and ratings** — customer feedback on products
- **Advanced search and filtering** — filtering by price range,
  color, size, availability
- **Shipping cost calculation** — automated calculation based on
  provider rates and destination
- **Tax calculation** — automated tax application based on
  jurisdiction
- **Email notifications** — order status updates, shipping
  confirmation, promotional emails
- **Staff role permissions** — granular access control for team
  members (see FR-047)
- **Analytics and reporting** — detailed sales reports, customer
  insights, inventory forecasting

## Revision History

| Date | Change | Reason |
|---|---|---|
| 2026-07-26 | Initial creation | Documentation bootstrap — Phase 1 |
