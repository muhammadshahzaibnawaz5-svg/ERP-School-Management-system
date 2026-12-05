# Quickstart / Validation Guide: Fee Collection and Adjustments

**Feature**: `specs/013-fee-collection-adjustments`  
**Date**: 2026-12-05  
**Scope**: FEE-05–FEE-08 only. Excludes reminders, gateways, cards, mobile wallets, refunds, credit balances, accounting posting, and period locks.

## Prerequisites

- Node.js 24 LTS, npm workspaces, Docker (PostgreSQL 16).
- Existing FEE-01–FEE-04 data: academic session `2026-2027`, classes, enrolled students, issued non-void challans with lines, and school profile.
- ROL-configured test users:
  - `cashier` — `fee.payment.record`, `fee.payment.view`, `fee.dues.view`, `fee.history.view`, `fee.receipt.view/reprint`, `fee.payment.reverse.request`
  - `finance.admin` — dues/history/adjustment view+request, reversal view
  - `approver.low` — approval permissions with a low limit
  - `approver.high` — approval permissions with a higher limit
  - `principal` — high-limit approval and audit view
  - `viewer` — read-only dues/history/receipt
  - `parent` — verified guardian link; `fee.history.view_own`, `fee.receipt.view_own`
  - `no-access` — no fee permissions
- At least one student with two issued challans: one overdue and one future due.
- At least one bank-transfer and one cheque fixture with unique references.

## Setup

1. Install dependencies: `npm install`
2. Start local services: `docker compose up -d postgres`
3. Apply migrations: `npx prisma migrate deploy` (includes `0013_fee_collection_adjustments`)
4. Seed fixtures: `npm run seed -- fee-collection`
5. Start the API and admin app: `npm run dev`
6. Open the admin app and sign in as each test user.

## Automated Verification

| Command | What it proves |
|---|---|
| `npm run test:unit -- fee-collection` | Balance formula, rounding, allocation ordering, adjustment caps, status resolution, permission guards |
| `npm run test:integration -- fee-collection` | Prisma transactions, locks, constraints, receipt numbering, immutability triggers, outbox events |
| `npm run test:contract -- fee-collection` | OpenAPI/JSON-Schema validity and response conformance |
| `npm run test:concurrency -- fee-collection` | Parallel payments, duplicate submissions, payment-vs-void race |
| `npm run test:e2e -- fee-collection` | Staff flows, parent statement, receipts, reversals, audit-evidence access |
| `npm run test:a11y -- fee-collection` | Keyboard, labels, focus, contrast, responsive layouts |
| `npm run test:security -- fee-collection` | Auth bypass, IDOR, cross-student denial, audit-evidence permission checks |
| `npm run test:performance -- fee-collection` | Dues, history, and receipt lookup at the SC-008/SC-011 scale |
| `npm run test:operations -- fee-collection` | Encrypted backup, restore rehearsal, retention, and audit/history preservation |

All financial-write tests must run against PostgreSQL (Testcontainers or Compose), not an in-memory substitute.

## End-to-End Scenarios

### S1 — Dues derivation and filters (FEE-05)

1. Open staff dues as `cashier` and filter by session, class, student, due date, and `OVERDUE`.
2. Open a student statement.
3. Confirm each due item shows original, adjusted, paid, outstanding, due date, status, and challan reference.
4. Confirm voided challan lines are absent from collectible totals and visible only in history.

**Expected**: Totals reconcile to billing lines minus approved adjustments minus posted payments; no edit affordance exists.

### S2 — Full and partial payment with receipt (FEE-08)

1. As `cashier`, post a cash payment equal to one line's outstanding.
2. Confirm allocation, receipt `RCP-2026-000001`, immutable receipt content, and zero outstanding for that line.
3. Post a second cash payment smaller than the next line's outstanding.
4. Confirm the line is partially settled and the receipt shows the remaining balance at issue.

**Expected**: Payment, allocation, receipt, history, and audit commit together; partial payment is accepted; no overpayment or credit balance is possible.

### S3 — Allocation rules

1. Omit allocations and post an amount covering part of the oldest due.
2. Confirm oldest-first allocation.
3. Submit explicit allocations across two lines.
4. Submit an allocation above a line's outstanding and an allocation sum different from the payment amount.

**Expected**: Omitted allocations use due date, issue date, challan number, line sequence; invalid explicit allocations return `409` and post nothing.

### S4 — Adjustment request and independent approval (FEE-06)

1. As `finance.admin`, request a scholarship targeting one line.
2. Try to approve as the same user.
3. As `approver.low`, approve an amount within limit.
4. Request another adjustment above the low limit and approve as `approver.high`.
5. Reject a third request.

**Expected**: Self-approval is denied; above-limit approval is denied; approved amount reduces outstanding immediately; rejected requests are staff-visible but parent-hidden.

### S5 — Multiple adjustments, percentage first, cap (FEE-06)

1. On a line with `10,000.00` outstanding and no payments, approve `10%`.
2. Approve a fixed `9,500.00`.
3. Approve another `10%`.

**Expected**: The defined-order total never exceeds `10,000.00`; prior applications are not rewritten; the final incremental application stores its nominal amount, applied amount, and cap reason; outstanding never goes negative.

### S6 — Receipt immutability, reprint, and void (FEE-08)

1. Open and reprint a receipt.
2. Confirm the number and content are unchanged and a print event is recorded.
3. Reverse the payment with approval.
4. Reprint the voided receipt.

**Expected**: No new receipt number; voided receipt is clearly marked `VOID`; the receipt remains retrievable; the number is never reused.

### S7 — Reversal at any time (FEE-07/FEE-08)

1. Request a payment reversal with a short reason.
2. Verify the request cannot be approved by the requester.
3. Approve as `approver.high`.
4. Reverse an approved adjustment with a mandatory reason and approval.
5. Repeat a reversal request for the same target.

**Expected**: Reversal restores outstanding, voids the receipt for payment reversals, preserves original rows, works regardless of session/date, and duplicate reversal requests return a conflict.

### S8 — Bounced cheque / failed transfer

1. Post a cheque payment with a reference.
2. Confirm it posts immediately and issues a receipt.
3. Reverse it as bounced.
4. Confirm the receipt is void and the balance is restored.

**Expected**: No pending-clearance state is introduced; correction uses reversal and receipt void.

### S9 — Duplicate prevention and concurrency

1. Submit the same payment twice with the same `Idempotency-Key`.
2. Submit the same bank/cheque reference twice.
3. Simulate two cashiers posting the same cash payment concurrently.
4. Post two different partial payments against the same line concurrently.

**Expected**: Idempotent replay returns the existing result; reference reuse among posted payments is rejected (reuse after reversal is allowed); the concurrent duplicate returns a clear conflict; the two valid partial payments serialize so the line never goes negative and total paid never exceeds outstanding.

### S10 — History visibility (FEE-07)

1. As staff, open full history and confirm internal notes, approver identities, rejected/cancelled requests, and audit links are present where authorized.
2. As `parent`, open `/me/fee-statement`.
3. Attempt to access another student's history or receipt.

**Expected**: Parent sees only charges, approved adjustments, payments, receipts, running balance, and statuses; internal fields are absent from the response; cross-student access is denied.

### S11 — Billing void guard

1. Post a payment to a challan.
2. In billing, attempt to void that challan.
3. Reverse the payment.
4. Attempt the void again.

**Expected**: Void is blocked while a posted payment exists and allowed after a completed reversal, with no payment/void race.

### S12 — Audit-evidence access

1. As an authorized auditor with `fee.audit.view`, query `/api/v1/fee-collection/audit-events` and confirm read-only access.
2. As a user without `fee.audit.view`, call the same endpoint and confirm denial.
3. Confirm the successful read appends `AUDIT_VIEWED`, and a staff history read appends `HISTORY_VIEWED`.

**Expected**: Audit evidence is not exposed to unauthorized users; successful sensitive reads are themselves audited.

### S13 — Backup, restore, and retention

1. Confirm encrypted backups include payments, allocations, adjustments, receipts, history, audit, and receipt snapshots.
2. Restore into a clean environment and verify row counts, receipt-number sequence state, and reversal status.
3. Confirm ordinary cleanup jobs cannot purge financial rows, history, audit, or linked receipts inside the retention period.

**Expected**: Restore preserves financial and audit integrity; RPO/RTO and drill evidence are recorded.

## Financial Validation Matrix

| Case | Expected |
|---|---|
| Zero, negative, or >2-decimal amount | Reject `400` |
| Payment exceeds total outstanding | Reject `409`; post nothing |
| Allocation exceeds line outstanding | Reject `409`; post nothing |
| Allocation sum ≠ payment amount | Reject `400` |
| Unsupported method (card/wallet/gateway) | Reject `400` |
| Bank/cheque without reference | Reject `400` |
| Duplicate idempotency key | Return existing result |
| Duplicate posted bank/cheque reference | Reject `409`; reuse after reversal is allowed |
| Payment to voided challan/settled line | Reject `409` |
| Future `receivedAt` | Reject `400` |
| Adjustment target outside student/session | Reject `403/409` |
| Adjustment above outstanding | Cap or reject; never negative |
| Percentage >100 or fixed+percentage total over base | Cap at outstanding; record cap reason |
| Requester approves own request | Reject `403` |
| Approver above limit | Reject `403` |
| Second decision on same request | Idempotent or `409` |
| Reversal without reason | Reject `400` |
| Reversal of already-reversed target | Reject `409` |
| Receipt number reuse | Impossible by unique constraint |
| Soft-delete of financial row | Prohibited |

## Concurrency and Reliability Checks

- Run two payment posts for the same student/line in parallel; assert one serializes after the other and outstanding never goes below zero.
- Run payment post and billing void in parallel; assert the shared challan lock yields either a post-then-blocked-void or a void-then-rejected-payment, never a paid void.
- Kill the process after payment insert but before commit; assert no payment or receipt exists (atomic rollback).
- Replay the outbox after a crash; assert idempotent consumers and no duplicate receipt numbers.
- Force a unique-conflict on receipt number; assert transaction retry or clean failure, never a duplicate.

## Accessibility and UX Checks

- Keyboard-only: complete payment entry, adjustment decision, reversal request/approval, and receipt reprint.
- Screen reader: money fields announce currency and validation errors; status changes are announced.
- Focus: approval and reversal dialogs trap focus and return it on close.
- Labels: no color-only statuses; overdue/void/paid states have text and accessible names.
- Responsive: dues table, payment form, statement, and receipt preview work at 360 px, 768 px, and desktop.
- Error messages: clear, non-technical, and safe; no internal IDs or approver identities leak to parents.

## Evidence to Capture

- API request/response samples and correlation IDs.
- Receipt PDF/image before and after void.
- Dues totals reconciled to billing lines.
- Audit and history entries for every financial mutation.
- Concurrency test output and DB constraint names.
- Audit-evidence allow/deny output and `AUDIT_VIEWED`/`HISTORY_VIEWED` records.
- Backup/restore drill evidence, including RPO/RTO, row-count reconciliation, and retention checks.
- Accessibility scan output and manual keyboard notes.
