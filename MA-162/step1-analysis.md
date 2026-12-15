### SDD Step 1 — Analysis

**Story:** MA-162 — Offline Sales Entry for B2B Customers · Admin / Orders (Admin UI)
**Status:** SDD: Analyzing
**Sources:** MA-162 description (product discussion, 2026-12-15), epic MA-20 (Admin-UI). No attachment or mockup; the form layout is described field by field in the ticket. No Jira components are set; impacted areas are taken from the description (`services`, `portal-ui`).

---

#### User Story Summary

Operations staff sell to registered B2B customers outside the app (in person, by phone, from the depot). Those sales are invisible to the platform today: stock is not reduced, the customer's history is incomplete, and nothing feeds reports or GST invoices. The story adds an admin form to record such a sale (customer, sold by, sale date, product lines with quantity and pre-GST selling price, payment method and reference) and stores it as an order, so it reduces inventory and appears in the admin Orders list.

#### User / Actor

- **Primary:** an admin with the **Orders** page (records and views offline sales).
- **SuperAdmin:** the only role that may **edit or cancel** a recorded offline sale.
- **Systems:** Order Service (owner of the order record), Inventory Service (stock), Catalog (products, `priceB2b`), User Service (B2B customer lookup), Identity-auth (staff list for "Sold by").

#### Goal and Business Outcome

- **Admin goal:** record an off-app sale in one form, in under a minute, with the stock taken off automatically.
- **Business outcome:** inventory matches the physical stock leaving the depot, and every sale to a B2B customer exists in one place for reporting and (later) GST invoicing.

#### Functional Intent (what, not how)

1. Record a sale for one **Active B2B** customer with one or more product lines; each product at most once.
2. Each line: product, sold quantity (whole number ≥ 1), **selling price per unit before GST** (≥ 0, prefilled from the catalog's B2B price, editable).
3. Capture **sold by** (any portal user, default the signed-in admin), **sale date** (today or any past date, never future), **payment method** and **payment reference**.
4. Recording the sale **reduces stock** for each line. If any line asks for more than the available stock, the **whole sale is blocked** and the form names the short products and how many are available.
5. A SuperAdmin can **edit any part** of a recorded sale, lines included; stock is adjusted by the difference per product. A SuperAdmin can **cancel** a sale; stock is returned. Both need a reason and are audited.
6. Offline sales show in the **admin** Orders list (distinct source, filterable) and order detail, and **not** in the customer's mobile-app order history.

#### Decisions (all confirmed by the product owner, 2026-12-15)

| # | Decision |
|---|----------|
| D1 | Stored in the existing `orders` table as a new source `OFFLINE`, not a separate table. |
| D2 | Recording a sale reduces inventory; cancelling returns it. |
| D3 | Selling price is entered **before GST**. |
| D4 | Payment methods: **Cash, UPI, Bank transfer, Cheque, Credit**. Reference required for UPI, Bank transfer and Cheque; optional for Cash and Credit. |
| D5 | "Sold by" lists **all portal users** for now. |
| D6 | Edit and cancel: **SuperAdmin only**. Edit covers **everything, lines included**, with stock adjusted by the difference. |
| D7 | Access to record and view: the existing **Orders** page permission. |
| D8 | **Short stock blocks the sale**; the admin corrects stock first. |
| D9 | Offline sales are **admin-portal only**: hidden from the customer app's order history. |
| D10 | Sale date: **any past date, never in the future** (IST). |

**D9 supersedes the ticket text** ("Offline sales appear … in the customer's order history"), which was written before this question was asked. "Order history" here means the **admin** view of a customer's orders only. D6 likewise widens the ticket's "cancelled or edited" to editing lines.

#### Initial Acceptance Criteria → spec-boundary mapping

| # | Acceptance criterion (draft, observable) | Likely owner |
|---|------------------------------------------|--------------|
| AC-1 | An Orders-page admin opens **Record offline sale**, picks an Active B2B customer, adds lines, payment details and saves; the sale appears in the Orders list with source "Offline" | portal-ui + Order Service |
| AC-2 | The customer picker offers only Active B2B customers | portal-ui + User Service (new `accountType` filter) |
| AC-3 | "Sold by" lists every portal user and defaults to the signed-in admin | portal-ui + Identity-auth (new staff list readable by Orders-page admins) |
| AC-4 | After saving, each product's available stock has dropped by the sold quantity | Order Service + Inventory Service |
| AC-5 | A line asking for more than available stock blocks the save, naming the product and the available quantity; nothing is stored and no stock moves | Order Service + Inventory Service |
| AC-6 | A future sale date, missing required fields, a duplicate product or a missing reference for UPI/Bank/Cheque are rejected with inline errors | portal-ui + Order Service |
| AC-7 | A SuperAdmin edits a sale's lines; stock moves by the difference; the change, reason, who and when are recorded | Order Service + Inventory Service + portal-ui |
| AC-8 | A SuperAdmin cancels a sale with a reason; stock is returned; no wallet is touched | Order Service + Inventory Service + portal-ui |
| AC-9 | Non-SuperAdmins see no Edit or Cancel on an offline sale, and the API refuses them | Order Service + portal-ui |
| AC-10 | Offline sales never appear in `GET /orders/me`, are never charged, swept or refunded | Order Service |
| AC-11 | Double-clicking Save records one sale | portal-ui + Order Service (idempotency key) |

#### In Scope

- Order Service: new `OFFLINE` source, per-line unit price, sold-by / entered-by / payment fields, create / edit / cancel endpoints for offline sales, change history, exclusion from wallet, sweep, refund and customer-facing reads.
- Inventory Service: an audited way to take stock out for an offline sale, return it on cancel, and move it by a difference on edit.
- User Service: B2B-only customer search for the picker.
- Identity-auth: a staff list ("Sold by") readable by Orders-page admins.
- portal-ui: the form, Orders list source filter and column, order detail for offline sales, SuperAdmin edit and cancel.

#### Out of Scope (proposed)

- **GST invoice / PDF for offline sales.** The pre-GST price per line is stored so MA-38/MA-159 can invoice it later; the invoice itself is not built here.
- **Credit tracking** (outstanding balance per customer, settling a Credit sale later). Credit is recorded as a payment method only.
- **Delivery** of offline sales. The goods leave with the customer; no delivery record is created.
- **Customer notifications** about offline sales.
- **Discounts and offers** on offline sales; the admin types the final pre-GST price.

#### Assumptions

- A1. The prefilled price is the catalog's `priceB2b`, falling back to the B2C `price` where `priceB2b` is not set.
- A2. "Sale date" is stored in the existing `delivery_date` column, so Orders filters and the dashboard work unchanged; IST calendar day.
- A3. An offline sale is created as `CONFIRMED` (complete) and never passes through `CREATED`.
- A4. Deactivated or inactive catalog products cannot be added to a new sale.
- A5. Editing a cancelled sale is not allowed.

#### Open Questions

None outstanding. All five questions raised during analysis were answered in chat (D6 edit scope, D8 short stock, D9 app visibility, D4 payment, D10 sale date) and are recorded above.

#### Impacted areas

- `services` — Order (MA-97), Inventory (MA-95), User (MA-93), Identity-auth (MA-92).
- `portal-ui` — Orders pages (MA-20).
- No Jira components are set on MA-162; both areas are resolved from the description.

#### Related work to account for in Step 2

- **services PR #40 (MA-37, open):** wires Order → Inventory reserve/commit/release behind a feature flag and adds `orders.stock_state`. Its design note: Inventory **cannot reverse a commit**, so returning stock on cancel needs a separate path.
- **MA-158 / MA-159 (MA-38):** per-line tax and invoice fields on orders; the new per-line price must not collide with MA-159's line model.
