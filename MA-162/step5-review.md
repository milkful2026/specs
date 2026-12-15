### SDD Step 5 — Review Checklist

**Story:** MA-162 — Offline Sales Entry for B2B Customers
**Branch:** `spec/MA-162`
**Specs reviewed:**

| Task | Spec | Area |
|---|---|---|
| MA-163 | Order Service — Offline Sales: record, edit, cancel | `services` |
| MA-164 | Inventory Service — Offline Sale Stock Movements | `services` |
| MA-165 | User + Identity-auth — Picker lookups | `services` |
| MA-166 | Portal-UI — Offline Sale Screens | `portal-ui` |

#### Part 1: Individual specification quality

| Check | MA-163 | MA-164 | MA-165 | MA-166 |
|---|---|---|---|---|
| Solves the problem stated in the User Story | ✓ | ✓ | ✓ | ✓ |
| All 13 sections present and complete (portal-ui: also 10a/10b/10c) | ✓ | ✓ | ✓ | ✓ |
| Functional requirements specific and unambiguous | ✓ | ✓ | ✓ | ✓ |
| NFRs defined with measurable targets | ✓ | ✓ | ✓ | ✓ |
| Acceptance criteria testable | ✓ | ✓ | ✓ | ✓ |
| Edge cases and failure modes documented | ✓ | ✓ | ✓ | ✓ |
| Testing strategy sufficient (portal-ui: Playwright scenarios) | ✓ | ✓ | ✓ | ✓ (11 scenarios) |
| Scope boundaries clearly stated | ✓ | ✓ | ✓ | ✓ |
| Assumptions and risks explicit | ✓ | ✓ | ✓ | ✓ |
| Hand-off ready without verbal explanation | ✓ | ✓ | ✓ | ✓ |

#### Part 2: Cross-specification coherence

- [x] **Shared contracts match.**
  - Order → Inventory: `POST`/`DELETE /inventory/offline-sales/{orderRef}/revisions/{n}`, `kind`, `actorAdminId`, `shortLines`; MA-163 §6/§8 match MA-164 §6.
  - Order → User: `/v1/internal/users/account`; MA-163 §8 matches MA-165 FR-3.
  - Order → Identity: `/v1/internal/admin-directory`; MA-163 §8 matches MA-165 FR-4.
  - Portal → lookup and directory: MA-166 FR-2 matches MA-165 FR-1, FR-2, FR-5.
  - Portal → Order: MA-166 matches MA-163 §6, including `excludeSource` and the error codes.
- [x] **Revision numbering consistent.** Order owns the counter; Inventory accepts gaps (payment-only edits move no stock).
- [x] **No contradictions.** One found and fixed during review: MA-163 FR-3.1 now re-checks sold-by only when it changes, matching its §9 (commit `4e0d933`).
- [x] **No overlaps.** Each endpoint and table has a single owning spec.
- [x] **Decisions D1–D11 and assumptions A1–A5 applied consistently** across specs.
- [x] **Acceptance-criteria coverage:**

| AC | Covered by |
|---|---|
| AC-1 record and list | MA-163 FR-1, FR-5; MA-166 FR-1, FR-2, FR-5 |
| AC-2 Active B2B only | MA-165 FR-1; MA-163 FR-1; MA-166 FR-2 |
| AC-3 sold by, default self | MA-165 FR-5, FR-4; MA-166 FR-2 |
| AC-4 stock drops | MA-164 FR-1, FR-2; MA-163 FR-1 |
| AC-5 short stock blocks | MA-164 FR-1.3; MA-163 FR-1; MA-166 FR-3 |
| AC-6 validation | MA-163 FR-1; MA-166 FR-3 |
| AC-7 edit with stock difference | MA-163 FR-3; MA-164; MA-166 FR-7 |
| AC-8 cancel returns stock, no wallet | MA-163 FR-4, FR-6; MA-164; MA-166 FR-7 |
| AC-9 SuperAdmin only | MA-163 FR-7; MA-166 FR-7 |
| AC-10 hidden from app, never charged, swept or refunded | MA-163 FR-6 |
| AC-11 double-click records one sale | MA-163 FR-2; MA-166 FR-4 |
| AC-12 Credit sales reported as unpaid; any Orders-page admin marks paid (D13, D14; added 2026-12-15) | MA-163 FR-8–FR-10; MA-166 FR-5, FR-6a |

- [x] **No uncovered behaviour.**
  - The mobile app needs no change, because D9 is enforced server-side (MA-163 FR-6).
  - Catalog needs no change.
- [x] **Build order consistent:** MA-164 + MA-165 → MA-163 → MA-166.
- [x] **External coordination recorded:**
  - The MA-159 shared column (MA-163 §7).
  - The migration number clash with PR #40 and MA-159 (MA-163 §7).
  - PR #40's sweep filter (MA-163 FR-6).

#### Open questions carried to human review

1. ~~MA-164 Q1~~ **Resolved 2026-12-15 (D12):** offline sales are allowed when app selling is switched off. They check `on_hand − reserved`, and no false low-stock event fires (commit `ca6e2b6`).
2. ~~MA-163 Q2~~ **Resolved 2026-12-15 (D13, D14):** Credit sales are reportable as unpaid, and any Orders-page admin can mark them paid. Mark-unpaid is SuperAdmin-only, following D6.
3. **MA-163 Q1 (Finance, non-blocking):** when MA-159 ships, should GST be filled in for offline sales recorded before it?

#### Process note

The Jira workflow has no `SDD: Awaiting Decomposition → SDD: Drafting` transition, so MA-162 went straight to `SDD: In Review` (transition "drafing to in review"). Tasks stay in their default status, because no `Spec:` statuses exist in this project.

**Result: PASS.** All four specs are ready for human review.
