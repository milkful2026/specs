# Implementation Plan — MA-38: GST Invoice Generation (services: MA-158, MA-159, MA-160)

## 1. Overview

**Story:** [MA-38](https://milkfuldairyindia.atlassian.net/browse/MA-38) — Invoice Generation (GST, Discounts, Offers)
**Date:** 2026-11-30
**Author:** Claude Code (session), implementing the merged specs from [specs#41](https://github.com/milkful2026/specs/pull/41)

| Spec | Area | Branch / PR (services repo) |
|------|------|------|
| [MA-158](../MA-158.md) Pricing — per-product GST & per-line breakdown | `services/pricing-offer`, `local-dev` seed | `feat/MA-158-pricing-gst` |
| [MA-159](../MA-159.md) Order — bill snapshot & billing address (+ User) | `services/order`, `services/user` | `feat/MA-159-order-bill-snapshot` |
| [MA-160](../MA-160.md) Invoice Service (new) | `services/invoice`, `local-dev`, `shared/events` | `feat/MA-160-invoice-service` |

The mobile plan (MA-161) is separate, at `mobile-app/tasks/MA/MA-38/impl-plan/`. It is blocked on MA-159 for Bill Details and on MA-160 for Download Invoice.

**One PR per spec, merged in order.** Each PR is independently deployable because every spec degrades safely without its downstream (spec §8s).

## 2. Prerequisites (verified against code, 2026-11-30)

| Spec assumption | Verified |
|---|---|
| Catalog `GET /products/{id}` returns `name`, `hsnCode`, `taxRate` | **Confirmed.** `catalog/src/handlers/dto.py` `serialize_product` |
| Pricing reads only `price` today | **Confirmed.** `HttpCatalogClient.get_price` → `float(data["price"])` |
| Pricing has no DB, all config in `config/env.py` (`PRICING_` prefix) | **Confirmed** |
| Seed products lack HSN and tax | **Confirmed.** `local-dev/_catalog_seed_data.py` has no `hsn_code`/`tax_rate` keys |
| Order's subscription path calls User (state) and then Pricing once; checkout calls `quote_items` | **Confirmed.** `order_service.py:122,137`; `checkout_service.py:423,436` |
| `UserProfile` already carries `name`, `mobile`, `default_address` | **Confirmed.** `user/src/domain/models.py:70-81` |
| Internal endpoint convention is `/{service}/internal/...` | **Confirmed.** `wallet/src/handlers/internal_handlers.py` |
| Shared outbox publisher, event schemas dir and local Lambda server exist | **Confirmed.** `shared/adapters/outbox_event_publisher.py`, `shared/events/*.schema.json`, `local-dev/_lambda_local_server.py` |
| moto S3 available locally | **Confirmed.** `local-dev/docker-compose.yml` `moto` service |
| Free local port for Invoice | **8010** (8000–8009 in use) |

## 3. Implementation Order

### MA-158 — Pricing

1. `domain/tax.py` (new): `round_half_up_paise`, `split(tax, supply_type)`, `exclusive_line(unit_paise, qty, discount, rate)`, `inclusive_fee(gross_paise, rate)`. Pure functions with full unit tests first (TDD).
2. `domain/models.py`: `SupplyType`, `CatalogProduct`, `QuoteLine`, `FeeLine`; extend `Quote` with `lines`, `fee_line`, `supply_type`, `place_of_supply_state`, `net_payable_paise`.
3. `adapters/catalog_client.py` and `interfaces.py`: rename `get_price` → `get_product`, returning `CatalogProduct`. `hsnCode`/`taxRate` are optional in the parse (null-safe).
4. `domain/exceptions.py`: `ProductTaxDataMissingError` (422, `PRODUCT_TAX_DATA_MISSING`).
5. `domain/pricing_service.py`: per-line computation (FR-1 to FR-5), aggregates derived from lines, and an invariant assertion.
6. `config/env.py`: `seller_state`, `require_tax_data`, `delivery_fee_sac`, `delivery_fee_tax_rate_percent`. Wire them in `handlers/dependencies.py`.
7. `handlers/dto.py`: serialize the FR-6 fields.
8. `local-dev/_catalog_seed_data.py`: `hsn_code`/`tax_rate` per product (spec §7 table). Check whether `seed_catalog_products.py` upserts these columns; extend it if not.
9. README: remove the flat-rate and no-split bullets; document the new config.

### MA-159 — Order (+ User)

1. **User:** `internal_address_state_handler.py` adds `name`, `mobile`, `defaultAddress` (no lat/lng/zoneId). Unit test.
2. **Order migration:** `migrations/0005_bill_snapshot.sql` (spec §7). Extend the `order_repository.py` tables column-for-column.
3. **Order domain:** `BillingProfile`, `BillingAddress`, `FeeLine`, `OrderBill`; `OrderItem` breakdown fields; `Order` bill fields.
4. **Order adapters:**
   - `user_client_adapter.get_billing_profile` replaces `get_delivery_address_state`, with a port update and all call sites.
   - `pricing_client_adapter` parses the breakdown, with the legacy fallback.
5. **Order services:** snapshot on both creation paths (`order_service.py` subscription; `checkout_service.py` one-time), FR-4 amount from `netPayablePaise`, and a mismatch metric.
6. **Repository:** insert and read the new columns; subscription orders also write `order_items` line 1; `list_confirmed_for_date` with keyset pagination.
7. **Handlers:** `bill` in `_serialize`; a new `internal_handlers.py` router `GET /orders/internal/confirmed`.
8. Apply the migration in `local-dev/apply_migrations.py` if migrations are listed explicitly there.

### MA-160 — Invoice Service (new)

1. Scaffold `services/invoice` by copying the structure of `services/user` (a Lambda service with `_lambda_local_server` routing): `src/{adapters,domain,handlers,config}`, `requirements*.txt` (adding `reportlab`, `boto3`; `pypdf` in dev), `pyproject.toml`, `Dockerfile`, `README.md`.
2. `migrations/0001_invoices.sql` (spec §7) plus the outbox table copied from `order/migrations/0001_orders.sql`.
3. `domain/numbering.py`: FY derivation, formatting, the 16-character check. Unit tests first.
4. `domain/invoice_service.py`: the issue rules (FR-2) and run orchestration (FR-1).
5. `adapters/invoice_repository.py`: counter allocation (`INSERT … ON CONFLICT DO NOTHING` then `UPDATE … RETURNING`), the invoice, line and outbox insert in one transaction, and the advisory lock.
6. `adapters/order_client.py`: SigV4 GET of `/orders/internal/confirmed`, paginated.
7. `adapters/pdf_renderer.py` (ReportLab, spec FR-4 layout) and `adapters/s3_store.py` (put and pre-sign).
8. `config/env.py`: `INVOICE_*` settings, seller validation (fail closed outside local).
9. Handlers: `run_handler` (`POST /invoice/internal/run`), `api_handler` (`GET /orders/{orderId}/invoice`), and the outbox publisher entry point.
10. `shared/events/InvoiceGenerated.schema.json`.
11. local-dev:
    - `init-databases.sql` (an `invoice` DB);
    - `apply_migrations.py`;
    - `bootstrap.py`: write `.env.local` for invoice and create the moto bucket `milkful-invoices`;
    - `docker-compose.yml`: `invoice` (8010) and `invoice-outbox`;
    - `run_invoices_local.py`.

## 4. Key Design Decisions to Carry Into Implementation (not re-litigate)

- **Pricing is tax-exclusive; the delivery fee is GST-inclusive** (MA-158 FR-3/FR-4). Customer charges for 5% items and for the fee are unchanged; 0% items get cheaper.
- **Money in integer paise with ROUND_HALF_UP.** Floats appear only in the legacy aggregate response fields.
- **`taxRate` becomes the effective rate** (MA-158 FR-5). Update existing test expectations; don't preserve the constant 5.
- **No snapshot when upstream fields are missing.** Never fail an order over a missing breakdown (MA-159 FR-3).
- **The invoice number is allocated in the same transaction as the invoice insert.** Never allocate outside it, or a rollback leaves a gap (MA-160 FR-3).
- **The PDF is decoupled from issue.** Issue commits first; rendering is retried separately (MA-160 FR-4).
- **Non-owner gets `INVOICE_NOT_FOUND`**, never 403 (MA-160 FR-5).

## 5. Testing Strategy

- **TDD for the pure maths:**
  - `pricing-offer/domain/tax.py`;
  - `invoice/domain/numbering.py`;
  - invoice issue-rule checks.
- **Existing suites must stay green:** `pricing-offer`, `order`, `user` (`pytest` per service).
- **Repository tests against Postgres** follow each service's existing fixture pattern. This includes the invoice-number concurrency test (N threads produce 1..N).
- **Live local-dev check after MA-160:**
  1. Bring up the stack.
  2. Create a subscription order and a checkout order.
  3. `GET /orders/{id}` shows `bill`.
  4. `python run_invoices_local.py` issues two invoices.
  5. `GET /orders/{id}/invoice` returns a URL.
  6. Download the PDF and inspect its text.
  7. A re-run issues zero invoices.

## 6. Acceptance Check

| MA-38 AC | Where it is verified |
|---|---|
| AC-1/AC-2 | MA-158 unit and contract tests |
| AC-3 | MA-159 snapshot tests |
| AC-4/AC-5/AC-6/AC-7 | MA-160 tests plus the live check |
| AC-8/AC-9 | MA-161 (mobile plan) |
