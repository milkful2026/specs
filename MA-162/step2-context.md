### SDD Step 2 — Technical Context

**Story:** MA-162 — Offline Sales Entry for B2B Customers
**Context layers used:** `services/README.md` and `portal-ui/README.md` (specs `main`); prior specs MA-118, MA-119, MA-150 (Inventory), MA-136, MA-143, MA-144 (Order), MA-158, MA-159 (GST and order line snapshot), MA-129 (admin page access), MA-139 (customer accounts); targeted code reads on `milkful2026/services` and `portal-ui` `main`, each listed below with the gap it closed; services PR #40 (MA-37, open).

**New decision from this step (confirmed in chat, 2026-12-15):**

| # | Decision |
|---|----------|
| D11 | An offline sale stores and shows its **total before GST** only. Each line keeps its pre-GST unit price, so GST can be computed once MA-158/MA-159 ship. No dependency on services PR #39. |

---

#### Current State Summary

| Area | Today (on `main`) | Gap for MA-162 |
|------|-------------------|----------------|
| Order record | `orders` + `order_items` (product, quantity). `source` is `SUBSCRIPTION` or `CHECKOUT`, enforced by DB check constraint `orders_source_shape`. Total in `orders.amount_paise`. | `OFFLINE` source and its shape; per-line price; sold-by, entered-by, payment method and reference; change history. |
| Per-line price | None. MA-159 (approved, unbuilt) adds `order_items.unit_price_paise`, `discount_paise`, `taxable_paise` and tax columns. | Reuse MA-159's `unit_price_paise` (same meaning: tax-exclusive unit price, MA-158 FR-3). Whichever story ships first creates the column. |
| Order lifecycle | `CREATED → CONFIRMED` via wallet charge; sweep retries `CREATED` orders; admin cancel (`POST /admin/orders/{id}/cancel`, migration `0005_admin_cancel`) refunds the wallet. | Offline sales are created `CONFIRMED`, never `CREATED`, so the sweep never sees them. The existing admin cancel must refuse `OFFLINE` (it would refund). |
| Customer reads | `GET /orders/me`, `GET /orders/{id}` return every order for the caller's `sub`. | Exclude `OFFLINE` (D9): not listed, and `GET /orders/{id}` answers 404. |
| Order events | Order publishes `OrderConfirmed`, `OrderCancelled`, `OrderPaymentFailed` through its outbox. Consumers: Inventory (`OrderCancelled` → release reservations); Wallet logs order events as "unhandled (future)". | Offline sales publish **neither** `OrderConfirmed` nor `OrderCancelled`: a future Wallet consumer must never refund them, and Inventory is moved synchronously instead (below). |
| Admin auth | `shared/handlers/admin_auth.py`: `require_admin_page("orders")`; the caller's `roles` and `pages` arrive as headers. | A SuperAdmin check for edit and cancel: `"SuperAdmin" in admin["roles"]`, as a small shared helper. |
| Inventory | Admin `PATCH /inventory` (one product, `on_hand` only, no batch change, admin JWT, `inventory` page); internal reserve/commit/release per product and order (commit consumes batches oldest-first and **cannot be reversed**, PR #40); immutable `inventory_audit_log`. | An internal, service-to-service way to take stock out for several products **all-or-nothing**, return it on cancel, and move it by a difference on edit — audited and idempotent. Not covered by any existing endpoint. |
| Customer picker | `GET /admin/customers` (Customers page only; filters `status`, `search`); `GET /admin/customers/lookup` (Customers, Orders or Transactions page; by `subs` or `mobile` only). Every customer has a Cognito `sub` (`users.cognito_sub NOT NULL`). | Name/mobile search restricted to **Active B2B** accounts, open to the Orders page, returning `cognitoSub`: extend `lookup` with `search`, `accountType`, `status`. |
| "Sold by" list | `GET /admin/directory?ids=` maps ids to names for any signed-in admin; the full admin list (`/admin/users`) is SuperAdmin-only. | A list-all mode of the directory: every portal user's id and name. |
| Product picker | Public `GET /search` and `GET /products/{id}` return `name`, `price`, `priceB2b`, `isActive`, `hsnCode`, `taxRate`. | None. No Catalog change. |
| portal-ui | Orders list (source filter from `ORDER_SOURCE_LABELS`), order detail, cancel dialog; dashboard "Today's deliveries" counts orders by delivery date; `STYLE_GUIDE.md` at repo root. | New Record / Edit / Cancel offline sale screens; `OFFLINE` label and filter; offline detail section; exclude `OFFLINE` from the deliveries widget (no delivery happens). |

#### Impacted Systems

| System | Compute / store | Change |
|--------|-----------------|--------|
| Order (MA-97) | Fargate · Aurora `orders` | Owner: schema, offline endpoints, exclusions, history |
| Inventory (MA-95) | Fargate · Aurora `inventory` | New internal offline-sale stock movement endpoint + audit action types |
| User (MA-93) | Lambda · Aurora `users` | `lookup` gains `search`, `accountType`, `status` |
| Identity-auth (MA-92) | Lambda · Cognito + Aurora | `directory` gains a list-all mode |
| portal-ui (MA-20) | React | Form, edit, cancel, list and detail changes |
| Catalog (MA-94) | — | Read only, no change |

#### Dependencies

- **MA-159 (approved, unbuilt):** owns `order_items.unit_price_paise`. MA-162 creates it if it ships first; the column definition must match MA-159 §7 exactly (`BIGINT CHECK (unit_price_paise >= 0)`).
- **services PR #40 (MA-37, open):** adds `orders.stock_state` and Order → Inventory calls behind a flag. Offline sales do not use reservations; if PR #40 lands first, offline orders leave `stock_state` NULL and its sweep commit pass must skip `OFFLINE`.
- **Migration numbering:** `order/migrations/0005_admin_cancel.sql` is on `main`; PR #40 (`0005_stock_reservation`) and MA-159 (`0005_bill_snapshot`) both claim `0005`. MA-162 takes the next free number at build time.
- **Shared contract:** Order ↔ Inventory internal offline-sale endpoint (defined in the Inventory spec, consumed by the Order spec).

#### Architecture Notes

- **Stock first, then the order.** Order generates the order id, calls Inventory's offline-sale movement with `(orderRef, revision)` as the idempotency key, and only then inserts the order. Inventory either applies every line or none (409 with the short lines, D8). If the order insert fails, Order immediately reverses the movement (same key, reverse revision); a retry with the same client idempotency key is a no-op in both services.
- **Edit** sends only the per-product difference (new − old) as the next revision; **cancel** sends the full return. Both are SuperAdmin-only (D6).
- Database-per-service is kept: Order never reads Inventory's tables; Inventory never reads Order's.
- Synchronous HTTP is used (not events) because the admin needs the short-stock answer before the sale is saved.

#### Data / Integration Considerations

- `orders`: `source = 'OFFLINE'`; `user_id` = customer's Cognito sub; `delivery_date` = sale date (D10, IST, ≤ today); `status = 'CONFIRMED'` (or `CANCELLED`); `amount_paise` = Σ quantity × unit price, **pre-GST** (D11); new nullable `sold_by_admin_id`, `entered_by_admin_id`, `payment_method`, `payment_reference`, `revision`. `orders_source_shape` gains `source = 'OFFLINE' AND subscription_id IS NULL AND checkout_id IS NULL`.
- `order_items`: one row per line with `unit_price_paise` (MA-159's column); tax columns stay NULL until MA-159.
- New `offline_sale_changes` (order id, revision, changed by, reason, before and after lines and payment as JSON, timestamp) for the edit and cancel audit.
- Cancel reuses `cancelled_at`, `cancelled_by_admin_id`, `admin_cancel_note`; `refund_state = 'NOT_REQUIRED'`.
- Inventory audit rows gain an action type for offline sale, offline sale edit and offline sale cancel, with the order id in the reason.

#### Constraints and Guardrails

- Cognito admin JWT at API Gateway for admin routes; the Inventory endpoint is internal only (service-to-service, never behind the public authorizer), like reserve/commit/release.
- Money in integer paise; quantities whole numbers ≥ 1.
- Every write carries a correlation id end to end; structured logs on Order and Inventory.
- Inventory never goes below zero (existing floor checks).

#### Risk Register

| Risk | Impact | Mitigation |
|------|--------|-----------|
| Order insert fails after stock moved | Stock gone with no sale | Immediate compensating reverse; idempotent retries; alarm on reverse failure |
| Offline order hits a wallet flow | Wrong refund or charge | Created `CONFIRMED`; admin cancel refuses `OFFLINE`; no `OrderConfirmed`/`OrderCancelled` published; tests per flow |
| Leaks to the customer app | D9 broken | `orders/me` and customer `GET /orders/{id}` filter `OFFLINE`; tests |
| Migration number clash (PR #40, MA-159) | Failed deploy | Pick number at build time; note in spec |
| Concurrent edit and cancel by two SuperAdmins | Double stock movement | `revision` optimistic check on the order; Inventory idempotent per revision |
| Dashboard counts offline sales as deliveries | Misleading widget | Exclude `OFFLINE` from "Today's deliveries" |
| `on_hand` vs batch drift on returns | Batch totals wrong | Inventory spec defines how returned stock re-enters batches |

#### Operational Considerations

- Metrics: offline sales recorded / edited / cancelled; short-stock rejections; compensating reversals (alarm on any failure).
- No feature flag needed: the feature is reachable only through the new admin screen.
- Rollout order: Inventory and User/Identity first, then Order, then portal-ui.
