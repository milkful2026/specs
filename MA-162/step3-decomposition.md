### SDD-DECOMPOSITION-PROPOSAL

Proposed specifications for MA-162:

* ✓ **Order Service — Offline Sales: record, edit, cancel** — `services` (MA-97)
  `OFFLINE` source and its DB shape; `order_items.unit_price_paise` (MA-159's column); sold-by, entered-by, payment method and reference, revision; `offline_sale_changes` history. `POST /admin/orders/offline` (Orders page, idempotency key), `PUT /admin/orders/{id}/offline` and `POST /admin/orders/{id}/offline/cancel` (SuperAdmin). Calls the Inventory movement first with compensation. Exclusions: customer `orders/me` and `orders/{id}`, existing admin cancel/refund, sweep, `OrderConfirmed`/`OrderCancelled`. Admin list/detail return the new fields. Totals pre-GST (D11).

* ✓ **Inventory Service — Offline Sale Stock Movements** — `services` (MA-95)
  Internal `POST /inventory/offline-sales/{orderRef}/revisions/{n}`: per-product deltas applied all-or-nothing under row locks, oldest-batch-first take-out, defined return-to-batch rule, 409 with short lines, idempotent per `(orderRef, revision)`, audit action types, `StockChanged` publish. This is the shared contract the Order spec consumes.

* ⚠ **User + Identity-auth — Picker lookups** — `services` (MA-93, MA-92)
  `GET /admin/customers/lookup` gains `search`, `accountType`, `status` (Orders page, returns `cognitoSub`); `GET /admin/directory` gains a list-all mode (id and name of every portal user).
  * Concern: two services in one spec. Each change is too small for its own Task, and they share no contract; reviewers may split it into two.

* ✓ **Portal-UI — Offline Sale Screens** — `portal-ui` (MA-20)
  Record offline sale form (B2B customer picker, sold by, sale date, product lines, payment), Orders list `OFFLINE` label and filter, offline detail section with change history, SuperAdmin Edit and Cancel dialogs, short-stock and validation states, dashboard deliveries widget excludes `OFFLINE`. Playwright scenarios.

**Notes**
- Catalog is read-only (public search and product lookup already return `priceB2b` and `isActive`); no spec.
- Build order: Inventory and Picker lookups → Order → portal-ui.
- Coordination flagged in the specs, not separate work: MA-159 shares `unit_price_paise`; PR #40 and MA-159 both claim migration `0005`; PR #40's sweep commit pass must skip `OFFLINE`.
- Out of scope (Step 1): GST invoice for offline sales, credit balance tracking, delivery records, notifications, discounts.

Confident specs are ready to proceed. Flagged specs need input before drafting.

**To approve:** transition MA-162 to `SDD: Drafting` (no comment required).
**To modify:** post `SDD-DECOMPOSITION-FEEDBACK`, then transition to `SDD: Drafting`.
**To reject:** transition to `SDD: Building Context` and post `SDD-FEEDBACK`.
