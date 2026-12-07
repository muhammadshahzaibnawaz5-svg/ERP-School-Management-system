# Research: Fee Collection and Adjustments (FEE-05–FEE-08)

**Date**: 2026-12-05  
**Feature**: `specs/013-fee-collection-adjustments/spec.md`

## 1. Charge Source and Due-Item Identity

- **Decision**: The only charge source is an issued, non-void billing challan line from FEE-04. A due item is a `challanLineId` (one fee type within one challan); a challan with several lines produces several due items. Dues are derived on read and are never directly editable. The collection module stores no charge amount that can diverge from billing.
- **Rationale**: FEE-05 requires dues built from issued challans and FR-001 forbids editable dues. Line-level identity supports fee-type reporting, partial allocation, and precise adjustments without rewriting billing.
- **Alternatives considered**:
  - One due item per challan: simpler, but loses fee-type detail and makes line-level adjustments ambiguous.
  - Copy challan lines into a collection-owned due table: rejected; creates a second source of truth and synchronization risk.
  - Let the UI edit dues: rejected; violates FEE-04 ownership and auditability.

## 2. Balance and Settlement Model

- **Decision**: Outstanding amounts are calculated, not stored:
  - `paid(line) = SUM(payment allocations WHERE payment.status = POSTED)`
  - `adjusted(line) = SUM(adjustment target applied_amount WHERE request.status = APPROVED)`
  - `outstanding(line) = max(0, challan_line.amount - adjusted(line) - paid(line))`
  - Challan and student/session totals are sums of their lines.
  - Status resolution: `VOIDED` if the challan is void; `SETTLED_BY_PAYMENT` or `SETTLED_BY_ADJUSTMENT` when outstanding is zero; `OVERDUE` when outstanding > 0 and due date has passed; otherwise `PARTIALLY_SETTLED` when paid + adjusted > 0, else `UNPAID`. An `isOverdue` boolean is also exposed.
- **Rationale**: FR-001, FR-004, and FR-017 require derived, reconcilable balances. Reversals remove the financial effect by changing payment/adjustment status, so the formula remains consistent without deleting rows.
- **Alternatives considered**:
  - Stored mutable balance column: rejected; concurrency and audit risk.
  - Ledger-only balance: viable but unnecessary for this scope; derived sums are simpler and indexed.
  - Treat overdue as only a flag: rejected because the spec lists overdue as a settlement status; both status and flag are exposed.

## 3. Payment Allocation

- **Decision**: A payment is scoped to one student and one academic session. Explicit allocations are optional. If omitted, the server allocates oldest due first: due date, issue date, challan number, then line sequence. If supplied, every allocation must reference a collectible line for that student/session, have a positive amount, and not exceed that line's outstanding. The sum of allocations must equal the payment amount. The payment is rejected in full if it exceeds total outstanding.
- **Rationale**: FR-021, FR-025, and the spec's oldest-first rule. Session scoping keeps the receipt's academic-session field unambiguous; cross-session settlement requires separate payments.
- **Alternatives considered**:
  - Allow a single payment across sessions: rejected; the receipt must show one session and cross-session allocation complicates history and reconciliation.
  - Allocate newest first: rejected; conflicts with the spec's oldest due first rule.
  - Allow unallocated credit: rejected; the spec forbids credit balances and refunds.

## 4. Adjustment Calculation, Ordering, and Cap

- **Decision**: Adjustments target one or more `challanLineId`s. At approval, the server locks the student account and calculates against the target's **post-payment base** (`challan_line.amount - posted payments`). Approved percentage rates are summed and applied once to that base, capped at 100%; fixed amounts are summed separately. The defined-order total is `min(percentage_total + fixed_total, post-payment base)`. Existing approved applications are immutable. A newly approved adjustment receives the incremental allowed amount (`defined-order total - already applied`), capped by its own nominal value. The target stores nominal amount, base, already-applied amount, applied amount, and cap reason.
- **Rationale**: FEE-06 and clarification Q5 require percentage-first then fixed, no over-adjustment, and no silent alteration of prior adjustments. Incremental application preserves immutability while keeping the final total deterministic.
- **Alternatives considered**:
  - Recompute and rewrite prior fixed applications after a later percentage: rejected; violates immutability.
  - Apply adjustments strictly in approval order: rejected; contradicts percentage-first clarification.
  - Compound percentages sequentially: rejected; order-dependent and harder to explain; summed rates are deterministic and simpler.
  - Allow adjustment on the original charge even after payment: rejected; the spec says adjustments apply only to the remaining outstanding.

## 5. Approval and Approval Limits

- **Decision**: Every adjustment and every reversal requires an approval decision by an authorized Finance Approver, Principal, or School Owner other than the requester. The decision records approver, role context, timestamp, note, approval limit, and financial effect. Approval is checked against the **applied amount** (or reversal amount) and must not exceed the approver's configured limit. Self-approval is denied server-side regardless of role. Repeated decisions are idempotent.
- **Rationale**: FEE-06, FR-009, and the clarification on mandatory independent approval. Using the applied amount prevents a nominal value from bypassing a limit.
- **Alternatives considered**:
  - Role-only approval without limits: rejected by FR-009.
  - UI-only self-approval prevention: rejected; insecure.
  - Auto-approve small discounts: rejected; the clarification sets the threshold to zero.

## 6. Receipts and Numbering

- **Decision**: One immutable receipt is created per posted payment in the same transaction. The default receipt number format is `RCP-<AcademicYear>-<Sequential>`, allocated from a transactional per-year sequence and protected by a unique constraint; Settings may configure the format with a safe default fallback. Voided numbers are never reused. The receipt snapshots student, class, session, amount, method, reference, collector, allocations, remaining balance at issue, and school details. Reprint returns the same content and records a print event only; it never creates a new receipt or changes a balance.
- **Rationale**: FEE-08, FR-022–FR-024, and SC-002/SC-006. Snapshots preserve the printable document even if source display data changes.
- **Alternatives considered**:
  - Rebuild receipts from live data: rejected; historical receipt content could change.
  - Reuse voided numbers: rejected by FR-022.
  - Issue a receipt before payment posting: rejected; receipt and payment must be atomic.

## 7. Reversal Model

- **Decision**: A payment reversal marks the payment `REVERSED`, voids its receipt, restores the balance by removing the payment's allocations from the paid sum, and preserves all original rows. An adjustment reversal marks the request `REVERSED`, removes its target applications from the adjusted sum, and preserves the original request and decision. Reversals are terminal and may occur at any time, including after the session ends, with a mandatory reason and required approval. No financial-period lock or reversal time limit is introduced.
- **Rationale**: FR-013, FR-028, and the reversal-timing clarification. Status-based reversal avoids deleting financial history.
- **Alternatives considered**:
  - Delete or edit the original payment/adjustment: rejected by FR-016 and the constitution.
  - Reversal of a reversal: rejected; terminal state.
  - Period-lock dependency: rejected; outside FEE-05–FEE-08 and explicitly excluded.

## 8. Bank Transfer and Cheque Posting

- **Decision**: Cash, manually recorded bank transfer, and manually recorded cheque post immediately when recorded. Bank transfer and cheque require a reference. A bounced cheque or failed transfer is handled later by reversing the payment and voiding the receipt. No pending-clearance state, clearance workflow, or bank reconciliation is added.
- **Rationale**: Clarification Q8 and FR-021/FR-022. This keeps the feature self-contained and uses the existing correction path.
- **Alternatives considered**:
  - Pending clearance: rejected; adds an unsupported state and delays receipts.
  - Split behavior for cheque vs transfer: rejected; unnecessary complexity.

## 9. Duplicate Prevention and Idempotency

- **Decision**:
  - Every state-changing request carries an `Idempotency-Key`; a unique constraint on the payment/adjustment/reversal stores the key and returns the existing result on replay.
  - Bank/cheque references are normalized and unique among posted payments through a partial unique index on `(method, payment_reference) WHERE status = 'POSTED'`; the payment stores a required `business_fingerprint` for duplicate locks and audit.
  - Cash and concurrent identical submissions are guarded by a short transaction-scoped advisory lock on a hash of student, amount, method, and reference. After acquiring the lock, a recent identical posted payment (default two-minute window) returns a clear duplicate conflict. The window is an operational duplicate guard, not a new product rule.
  - Adjustment requests use a business key over student, target set, type, effective period, and value while pending/approved. Approval decisions and reversals are unique per request/target.
- **Rationale**: FR-027, FR-035, and the constitution's duplicate-prevention gate. Idempotency alone cannot catch two different request IDs from two cashiers; the short-window guard closes that concurrency case.
- **Alternatives considered**:
  - Only client-side double-click prevention: rejected; not safe.
  - Hard uniqueness on student + amount + day for cash: rejected; would block legitimate repeat payments.
  - No duplicate window: rejected; fails the two-cashier acceptance scenario.

## 10. Transaction Boundaries and Locking

- **Decision**:
  - Financial writes use serializable transactions.
  - A `FeeStudentAccount` row per student/session is the balance lock anchor; payment, adjustment approval, and reversal lock it with `SELECT ... FOR UPDATE`.
  - A shared challan advisory lock (`pg_advisory_xact_lock` keyed by challan ID) serializes payment posting against billing void. Billing's void command acquires the same lock and calls the collection payment-state guard before voiding.
  - Payment + allocations + receipt + receipt lines + history + audit + outbox events commit atomically. Adjustment approval + target applications + decision + history + audit commit atomically. Reversal + status changes + history + audit commit atomically.
  - Reads may use a repeatable-read snapshot; no partial write is visible.
- **Rationale**: Constitution IX and FR-026/FR-004. Locking the student account prevents two payments from consuming the same outstanding amount; the challan lock prevents a paid challan from being voided concurrently.
- **Alternatives considered**:
  - Optimistic version checks only: rejected; retry storms and harder proof under concurrent cashiers.
  - Locking billing tables directly: rejected; violates module ownership.
  - No challan lock: rejected; payment/void race could lose money state.

## 11. Billing Read Contract and Void Guard

- **Decision**: Collection consumes a read-only billing contract that returns issued challan snapshots with `challanLineId`, line amount, fee type, billing period, due date, status, and `hasPostedPayments`. Collection exposes a read-only `ChallanPaymentState` contract (`hasPostedPayments`, posted count, last payment time) for billing's void check. Both contracts live in shared contract packages; neither module reads the other's tables.
- **Rationale**: FR-005, the billing dependency, and the spec's requirement that billing cannot void a paid challan. The shared contracts avoid private table access.
- **Alternatives considered**:
  - Direct cross-module table joins: rejected by Constitution II.
  - Eventual-consistency-only void guard: rejected; a void could race a payment.
  - Collection owning a duplicate challan copy: rejected; synchronization risk.

## 12. Authorization and Permissions

- **Decision**: Use deny-by-default, server-side permission checks mapped to the existing ROL catalog. Proposed keys: `fee.dues.view`, `fee.dues.view_all`, `fee.history.view`, `fee.history.view_own`, `fee.payment.view`, `fee.payment.record`, `fee.payment.reverse.request`, `fee.payment.reverse.approve`, `fee.adjustment.view`, `fee.adjustment.request`, `fee.adjustment.approve`, `fee.adjustment.reverse.request`, `fee.adjustment.reverse.approve`, `fee.reversal.view`, `fee.receipt.view`, `fee.receipt.view_own`, `fee.receipt.reprint`, `fee.audit.view`. Scope checks cover school, class, session, record ownership, and verified guardian links. No new product roles are invented.
- **Rationale**: Constitution III/IV and the Authorized Actors section. Student/parent reads use a separate projection that cannot expose internal notes or approver identities.
- **Alternatives considered**:
  - One broad `fee.manage` permission: rejected; violates least privilege.
  - UI hiding only: rejected; server enforcement is mandatory.
  - Reusing role names directly: rejected; ROL owns the permission catalog.

## 13. History Visibility and Retention

- **Decision**: Staff with `fee.history.view` see the full append-only event stream, including internal notes, approver identities, rejected/cancelled requests, and audit links. Students/parents with `fee.history.view_own` see a separate parent-friendly statement containing charges, approved adjustments, payments, receipts, running balance, and statuses only. Retention is at least ten years or the approved school policy, whichever is longer.
- **Rationale**: FR-018 and clarification Q6. A separate DTO and query projection prevent accidental field leakage.
- **Alternatives considered**:
  - Return full history and hide fields in the browser: rejected; data leakage.
  - Hide rejected requests from staff too: rejected; staff need audit context.
  - Shorter retention: rejected by FR-020.

## 14. Performance and Scale

- **Decision**: Size for 5,000 students, 100 classes, 10 sessions, and 50,000 receipts. Paginate dues and history; batch billing reads by session/class; index payment/adjustment foreign keys and status columns; compute per-student dues with aggregate queries, not per-line API calls. Target API p95 ≤ 800 ms for dues/payment posting and ≤ 5 s for a 500-event history (SC-008/SC-011).
- **Rationale**: The spec's measurable outcomes. Dynamic aggregation is sufficient at this scale with proper indexes.
- **Alternatives considered**:
  - Materialized due table: deferred; adds synchronization risk without current need.
  - Per-line billing calls: rejected; N+1.

## 15. Migration and Rollback

- **Decision**: One forward migration `0013_fee_collection_adjustments` creates new enums, tables, constraints, indexes, and outbox support. No changes to billing tables. Rollback drops only the new tables before production data exists; after production use, rollback is a forward fix. Backfill is not required.
- **Rationale**: Constitution IX and the existing 012 migration pattern.
- **Alternatives considered**:
  - Destructive down migration in production: rejected.
  - Altering billing tables: rejected; billing owns its schema.

## 16. Audit-Evidence Access and Read Auditing

- **Decision**: Audit evidence is exposed only through a read-only endpoint gated by `fee.audit.view`. Auditors receive read-only access; every authorized audit-evidence read appends `AUDIT_VIEWED`, and staff history reads append `HISTORY_VIEWED` where supported.
- **Rationale**: FR-034 requires restricted access to audit and history evidence and auditing of sensitive audit reads. Server-side permission and scope checks prevent audit-only detail from leaking into parent/student projections.
- **Alternatives considered**:
  - Reuse `fee.history.view`: rejected; history visibility does not imply access to security audit evidence.
  - Client-side redaction of audit fields: rejected; data leakage.
  - Do not audit audit reads: rejected; weakens accountability for sensitive access.

## 17. Backup, Restore, and Recovery Evidence

- **Decision**: Encrypted backups include new financial tables, receipt snapshots, history, and audit rows. Access is restricted, retention is at least ten years or the approved policy, and RPO/RTO are documented with school operations. A restore drill is completed before release, and evidence is recorded in `docs/fee-collection-recovery.md`. Restore must preserve append-only rows, receipt-number sequence state, and reversal status.
- **Rationale**: Constitution IX and SC-005/SC-015 require durable financial and audit integrity beyond transaction atomicity. Transaction rollback does not cover host loss, storage failure, or accidental data corruption.
- **Alternatives considered**:
  - Database replication only: insufficient as the sole recovery evidence; does not prove restore or retention.
  - Untested backups: rejected; unverified restore capability is not evidence.
  - Rebuild receipts from live data: rejected; historical snapshots would change.

## Resolved Clarifications

No remaining `NEEDS CLARIFICATION` items. All Phase 0 unknowns are resolved by the decisions above and the feature spec clarifications.
