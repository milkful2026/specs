# Implementation Plan — MA-38: Mobile Bill Details & Download Invoice (MA-161)

## 1. Overview

**Story:** [MA-38](https://milkfuldairyindia.atlassian.net/browse/MA-38)
**Date:** 2026-11-30
**Spec:** [MA-161](../MA-161.md)
**Branch (milkful-app):** `feat/MA-161-invoice-download`

**Blocked on:** services MA-159 (the `bill` field) and MA-160 (the invoice API). Build after both are merged, or against local-dev with their branches running.

## 2. Prerequisites (verified 2026-11-30)

| Assumption | Verified |
|---|---|
| A Bill Details card already exists, showing Grand Total only | **Confirmed.** `order_detail_screen.dart` `DetailCard(title: 'Bill Details', child: BillRow(...))` |
| Key convention is `orderDetail.*` | **Confirmed.** `orderDetail.reorder`, `orderDetail.support`, `orderDetail.cancel` |
| `AppConfig` has a per-service base URL with a `--dart-define` override plus a local default port | **Confirmed.** `lib/core/config/app_config.dart` (`_localDefault(port)`) |
| No `path_provider` or `share_plus` yet; `url_launcher` present | **Confirmed.** `pubspec.yaml` |
| The local `app` checkout is 5 commits behind, with local edits to generated Windows plugin files | **Pull first;** leave the generated files alone (they're unrelated) |

## 3. Implementation Order

1. `git pull` on `main`, then branch.
2. `pubspec.yaml`: add `path_provider`, `share_plus`; run `flutter pub get`.
3. **Models:** `OrderBill` and `OrderSummary.bill`, plus `InvoiceInfo`, with `fromJson` unit tests.
4. `AppConfig.invoiceBaseUrl` (`INVOICE_BASE_URL`, default `_localDefault(8010)`).
5. `InvoiceRepository`:
   - `getForOrder` uses the authenticated `ApiClient`, and maps the 404 codes to `null`.
   - `download` uses a **separate unauthenticated `Dio`** and writes to `getTemporaryDirectory()`.
   - A `ShareService` wrapper around `share_plus`, so widget tests can fake it.
6. `InvoiceCubit` and its states (spec FR-4), with `bloc_test` coverage.
7. **Screen:**
   - `_BillDetails`: the breakdown rows plus the existing Grand Total `BillRow`, with a fallback when the sums disagree.
   - `_DownloadInvoiceRow`, placed after Payment Method.
   - Pull-to-refresh re-checks the invoice.
8. DI: provide `InvoiceRepository` wherever `OrderRepository` is provided.
9. **Widget tests** for the six spec scenarios, plus the tap-target and labelled-tap-target guideline checks.

## 4. Key Design Decisions (not re-litigate)

- **Re-fetch the invoice on every tap.** Never reuse a `downloadUrl`.
- **No `Authorization` header to S3.** Use the separate `Dio`.
- **Hidden unless `CONFIRMED` and `bill != null`.**
- **On web**, open the URL with `url_launcher` instead of downloading and sharing.

## 5. Testing Strategy

- `flutter analyze` is clean, and `flutter test` passes the whole suite.
- A manual check on an Android emulator against local-dev, after running the invoice job.

## 6. Acceptance Check

- **AC-8:** Bill Details rows show; Download Invoice opens the share sheet; "Invoice available after delivery" shows before the run; the row is hidden for failed or cancelled orders.
- **AC-9:** a legacy order shows the unchanged card and no Download row.
