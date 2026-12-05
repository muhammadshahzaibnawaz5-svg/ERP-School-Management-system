# Implementation Plan: Fee Collection and Adjustments

**Branch**: `013-fee-collection-adjustments` | **Date**: 2026-12-05 | **Spec**: [spec.md](./spec.md)  
**Input**: Feature specification from `/specs/013-fee-collection-adjustments/spec.md`

**Scope gate**: This plan implements FEE-05 through FEE-08 only: student fee dues, discounts/adjustments such as scholarships, full fee history, and payable receipts. It uses existing FEE-01–FEE-04 bills/challans and derives dues from issued, non-void challan lines. It does not implement billing, reminders (FEE-09), gateways, cards, mobile wallets, refunds, credit balances, accounting posting, or period locks.

## Summary

Deliver a collection capability that lets authorized staff see derived student dues, record full or partial payments with explicit or oldest-first allocation, request and independently approve adjustments, issue immutable payable receipts, reverse payments/adjustments with mandatory reasons and approval, and prove every change through append-only history and audit. Billing remains the sole owner of challans and challan lines; collection owns payments, allocations, adjustment applications, receipts, reversals, statements, history, and collection audit events.

The design is a modular-monolith feature in the existing TypeScript/NestJS/Prisma/PostgreSQL/React stack. Financial writes use serializable transactions, a per-student/session lock anchor, and a shared challan lock that also protects billing void. Duplicates are blocked by idempotency keys, a partial unique instrument-reference index among posted payments, business keys, and a short conservative cash duplicate window. Parent/student access uses a separate restricted statement projection. Sensitive audit-evidence reads are permission-gated and themselves audited; encrypted backups, documented RPO/RTO, and restore-drill evidence are release requirements.

## Technical Context

**Language/Version**: TypeScript 5.x on Node.js 24 LTS (API); React 19 + TypeScript 5.x (admin/parent portal)  
**Primary Dependencies**: NestJS 11, Prisma 6, PostgreSQL 16, Zod, Pino, React 19, Vite 7, TanStack Query, React Hook Form, Radix UI, i18next, Vitest, Supertest, Testcontainers, Playwright, OpenAPI 3.0.3, JSON Schema 2020-12  
**Storage**: PostgreSQL 16; new tables in migration `0013_fee_collection_adjustments`; no billing table changes  
**Testing**: Vitest unit/property tests, Supertest integration, Testcontainers PostgreSQL, contract/schema validation, concurrency suites, Playwright end-to-end and accessibility checks, performance/security suites, and backup/restore rehearsal evidence  
**Target Platform**: Linux server + responsive web clients; school-local deployment supported by the existing stack  
**Project Type**: Web application (REST API + SPA) in an npm-workspaces modular monolith  
**Performance Goals**: dues/statement API p95 ≤ 800 ms; payment posting p95 ≤ 800 ms; 500-event history ≤ 5 s; support 5,000 students, 100 classes, 10 sessions, 50,000 receipts without balance degradation  
**Constraints**: PKR only; `decimal(14,2)` money; percentages `0.00–100.00`; payment scoped to one student/session; no stored editable balance; no overpayment/credit; no pending cheque/transfer clearance; no period lock; all sensitive reads/writes audited; parent projection server-side only; encrypted backups and restore evidence for financial and audit data  
**Scale/Scope**: FEE-05–FEE-08 only; existing challans/due data; staff, student, and verified guardian access  
**Unknowns**: None. Phase 0 resolved all open questions; no `NEEDS CLARIFICATION` remains.

## Constitution Check (Pre-Design)

| Gate | Assessment | Evidence |
|---|---|---|
| I. Requirements authority and traceability | PASS | Every design element maps to FEE-05–FEE-08 FRs/SCs; `/speckit.trace` remains feasible |
| II. Module ownership and separation | PASS | Billing owns challans; collection owns payments/adjustments/receipts/history; billing read and collection payment-state contracts are the only cross-module access |
| III. Least-privilege access control | PASS | Deny-by-default permission matrix; scoped student/class/session/guardian checks; no new roles |
| IV. Authentication and authorization enforcement | PASS | Server-side guards on every endpoint; requester ≠ approver; approval limits enforced |
| V. Privacy and secure data handling | PASS | Separate parent/student DTO; no internal notes, approver identities, rejected/cancelled requests, or audit-only fields |
| VI. Immutable auditability and historical integrity | PASS | Status-based reversals, no deletes, immutable receipts/payments, append-only history/audit, receipt numbers never reused, audit-evidence reads permission-gated and audited |
| VII. Validation and duplicate prevention | PASS | Idempotency, unique instrument reference, adjustment business key, receipt uniqueness, transaction locks |
| VIII. Test-first verification | PASS | Financial, concurrency, contract, E2E, and accessibility tests planned before implementation |
| IX. Reliability, recovery, and observability | PASS | Atomic financial writes, serializable transactions, row/advisory locks, outbox events, correlation IDs, encrypted backups, RPO/RTO, restore drills |
| X. Accessible, localizable, context-correct interfaces | PASS | Keyboard/screen-reader/responsive checks; PKR formatting; localization remains platform-owned and no new language/RTL scope is claimed |

**Result**: No gate failures. One deliberate cross-module integration is documented in Complexity Tracking; it uses shared read-only contracts and no private-table access.

## Project Structure

### Documentation (this feature)

```text
specs/013-fee-collection-adjustments/
├── plan.md
├── spec.md
├── research.md
├── data-model.md
├── quickstart.md
├── checklists/
│   └── requirements.md
└── contracts/
    ├── fee-dues.openapi.yaml
    ├── payments-receipts.openapi.yaml
    ├── adjustments.openapi.yaml
    ├── fee-history.openapi.yaml
    ├── fee-collection-domain-events.schema.json
    ├── billing-due-read.schema.json
    └── fee-collection-permissions.md
```

### Target Source Layout

The repository currently contains specifications only. The implementation will follow the modular-monolith layout established by spec 012:

```text
apps/
├── api/
│   └── src/
│       ├── modules/
│       │   ├── fee-billing/                  # existing FEE-01–FEE-04 owner
│       │   └── fee-collection/
│       │       ├── dues/
│       │       ├── payments/
│       │       ├── adjustments/
│       │       ├── receipts/
│       │       ├── reversals/
│       │       ├── history/
│       │       ├── audit/
│       │       ├── auth/
│       │       ├── common/
│       │       ├── outbox/
│       │       ├── ports/
│       │       └── contracts/
│       └── common/                           # auth, ROL, audit, transactions
└── web/
    └── src/
        └── features/
            ├── fee-billing/
            └── fee-collection/
                ├── dues/
                ├── payments/
                ├── adjustments/
                ├── receipts/
                ├── reversals/
                └── statements/
packages/
└── contracts/
    └── src/
        └── fee-collection/                   # shared API/event/read-port types
prisma/
└── migrations/
    └── 0013_fee_collection_adjustments/
tests/
├── fee-collection/
│   ├── unit/
│   ├── integration/
│   ├── contract/
│   ├── concurrency/
│   ├── e2e/
│   ├── a11y/
│   ├── performance/
│   ├── security/
│   └── operations/
```

**Structure decision**: Keep collection as a feature module with submodules by responsibility. Billing is consumed through a read-only port; collection exposes a read-only payment-state port for billing's void guard. Do not create a shared mutable balance table or copy billing challans into collection.

## Design Overview

### Dues

- Due identity is the issued, non-void `challanLineId`.
- Outstanding is derived: `max(0, original - approvedAppliedAdjustments - postedPaymentAllocations)`.
- Statuses: `UNPAID`, `PARTIALLY_SETTLED`, `SETTLED_BY_PAYMENT`, `SETTLED_BY_ADJUSTMENT`, `OVERDUE`, `VOIDED`; `isOverdue` is also exposed.
- No direct edit endpoint; no collection-owned charge amount.

### Payments and allocations

- One student and one session per payment.
- Methods: cash, manually recorded bank transfer, manually recorded cheque.
- Bank transfer/cheque require a normalized reference and post immediately.
- Explicit allocations validate ownership, collectibility, positivity, and per-line outstanding.
- Omitted allocations use oldest due first: due date, issue date, challan number, line sequence.
- Sum of allocations equals payment amount; overpayment is rejected in full.

### Adjustments

- Types: discount, concession, scholarship, waiver, correction.
- Target specific challan lines with an explicit effective period covering each target billing period.
- Request → independent decision → applied amount.
- Calculation: post-payment base; summed percentage rates first (capped at 100%); then fixed amounts; combined total capped at the base. Existing approved applications are immutable; a new approval receives only the incremental allowed amount and records nominal/applied/cap reason.
- Requester cannot approve; role and approval limit are checked against the applied amount.

### Receipts

- One immutable receipt per posted payment, issued in the same transaction.
- Number: default `RCP-<AcademicYear>-<Sequential>` from a transactional per-year sequence; Settings may configure the format with a safe default fallback; never reused.
- Snapshots student, class, session, amount, method, reference, collector, allocations, remaining balance at issue, and school display data.
- Reprint returns the same content and records a print event; it never creates a new receipt or changes a balance.
- A receipt is proof of payment, not a bill/challan.

### Reversals

- Payment reversal: payment `POSTED → REVERSED`, receipt `ISSUED → VOID`, allocations retained, balance restored.
- Adjustment reversal: adjustment `APPROVED → REVERSED`, target applications retained, balance restored.
- Any time, mandatory reason, independent approval, no period lock, no deletion, terminal state.
- Bounced cheque/transfer is corrected by immediate-post then reversal, not a pending state.

### History and audit

- Staff history: full append-only event stream with internal notes, approver identities, rejected/cancelled requests, and audit links.
- Parent statement: separate restricted projection with charges, approved adjustments, payments, receipts, running balance, and statuses only.
- Audit: append-only security/accountability events for every sensitive financial action and authorized history/audit access.
- Audit evidence: a read-only endpoint gated by `fee.audit.view`; staff history reads append `HISTORY_VIEWED`, audit-evidence reads append `AUDIT_VIEWED`.

### Transaction boundaries and locking

- Financial writes use serializable transactions.
- `FeeStudentAccount` row per student/session is locked with `SELECT ... FOR UPDATE` for payment posting, adjustment approval, and reversals.
- A shared challan advisory lock serializes payment posting against billing void; billing's void command acquires the same lock and calls the collection payment-state guard.
- Payment + allocations + receipt + receipt lines + history + audit + outbox commit atomically.
- Adjustment decision + target applications + approval decision + history + audit commit atomically.
- Reversal decision + status changes + history + audit commit atomically.
- Reads use a repeatable snapshot; no partial write is visible.

### Reliability and recovery

- Encrypted backups cover new financial tables, receipt snapshot data, history, and audit rows; backup access is restricted and retained for at least the approved ten-year period.
- RPO/RTO are defined with school operations, and a restore drill is completed before release; evidence is recorded in `docs/fee-collection-recovery.md`.
- Recovery must preserve append-only rows, receipt-number sequences, and reversal status; outbox replay and idempotency prevent duplicate financial effects after restore.
- Operational logs and correlation IDs cover failures without exposing secrets or unnecessary account data.

### Duplicate prevention

- Required `Idempotency-Key` on payment, adjustment, reversal request, and reprint.
- Unique receipt number and one receipt per payment.
- Unique normalized bank/cheque reference among posted payments through a partial unique index on `(method, payment_reference) WHERE status = 'POSTED'`; `business_fingerprint` supports duplicate locks and audit.
- Adjustment business key over student, sorted target set, type, effective period, and value while pending/approved.
- Unique approval decision per request; unique active reversal per target.
- Short transaction-scoped advisory lock plus recent-payment check for concurrent identical cash submissions (default two-minute guard; operational duplicate guard, not a new product rule).

## Phase 0: Outline and Research

**Output**: [research.md](./research.md)

Resolved decisions:

1. Charge source and due identity (`challanLineId`).
2. Derived balance and settlement status.
3. Payment allocation and oldest-first fallback.
4. Adjustment ordering, percentage summation, cap, and immutable prior applications.
5. Independent approval and approval limits.
6. Receipt immutability, numbering, and reprint.
7. Status-based reversals with no period lock.
8. Immediate posting for bank transfer/cheque and no pending clearance.
9. Idempotency, reference uniqueness, and cash duplicate window.
10. Transaction boundaries and lock strategy.
11. Billing read contract and void guard.
12. Permission matrix and scope enforcement.
13. History visibility and retention.
14. Performance/scale approach.
15. Migration and rollback.
16. Audit-evidence access and read auditing.
17. Backup, restore, and recovery evidence.

## Phase 1: Design and Contracts

**Outputs**:

- [data-model.md](./data-model.md) — derived due/statement models, 14 business persisted entities, and technical outbox support.
- [contracts/fee-dues.openapi.yaml](./contracts/fee-dues.openapi.yaml) — staff dues and statements.
- [contracts/payments-receipts.openapi.yaml](./contracts/payments-receipts.openapi.yaml) — payment, allocation, receipt, reprint, payment reversal.
- [contracts/adjustments.openapi.yaml](./contracts/adjustments.openapi.yaml) — adjustment request, decision, adjustment reversal.
- [contracts/fee-history.openapi.yaml](./contracts/fee-history.openapi.yaml) — staff history, parent-friendly statement, and permission-gated audit evidence.
- [contracts/fee-collection-domain-events.schema.json](./contracts/fee-collection-domain-events.schema.json) — transactionally emitted events, including challan payment-state changes.
- [contracts/billing-due-read.schema.json](./contracts/billing-due-read.schema.json) — consumed billing read/void-payment-state contract.
- [contracts/fee-collection-permissions.md](./contracts/fee-collection-permissions.md) — permission matrix, approval notes, and audit-evidence read rules.
- [quickstart.md](./quickstart.md) — setup, automated tests, end-to-end scenarios, financial boundary cases, concurrency, accessibility, audit-evidence access, and backup/restore checks.

## Post-Design Constitution Check

| Gate | Assessment | Post-design evidence |
|---|---|---|
| I. Traceability | PASS | Spec FRs/SCs map to plan sections, contracts, data model, and quickstart scenarios |
| II. Ownership | PASS | Billing read port and collection payment-state port; no direct private table access; no copied charge table |
| III. Least privilege | PASS | Permission matrix and object scopes are explicit; parent read-only |
| IV. Authorization | PASS | `x-permissions` on every endpoint; independent approval and limits; server-side ownership checks |
| V. Privacy | PASS | Parent statement is a separate schema and server projection; staff-only fields enumerated |
| VI. Auditability | PASS | Immutable financial rows, status reversals, receipt numbering, history + audit tables, outbox, permission-gated audit-evidence reads |
| VII. Validation/duplicates | PASS | Request schemas, unique constraints, business keys, idempotency, concurrency tests |
| VIII. Test-first | PASS | Unit, integration, contract, concurrency, E2E, accessibility, performance, security, and operations suites defined before tasks |
| IX. Reliability | PASS | Atomic transaction boundaries, account lock, challan lock, retry-safe idempotency, encrypted backups, RPO/RTO, restore-drill evidence |
| X. Accessibility/localization | PASS | Quickstart accessibility checks; PKR formatting; localization remains platform-owned with no new language/RTL scope |

**Result**: PASS. No unjustified gate violations.

## Complexity Tracking

| Concern | Why it is needed | Simpler alternative rejected | Control |
|---|---|---|---|
| Bidirectional read-only integration: collection reads billing dues, billing reads collection payment state | Billing must not void a paid challan, while collection must validate live challans | Eventual-only projection: a void could race a payment; direct table reads: violates ownership | Shared contract ports, no private table access, shared challan advisory lock, contract tests |
| Per-student/session lock anchor | Two cashiers can consume the same outstanding concurrently | Optimistic-only versioning: retry storms and weaker proof | Single row lock inside serializable transaction |
| Short-window cash duplicate guard | Idempotency alone cannot catch two different request IDs for the same physical cash receipt | Hard uniqueness on student+amount+day: blocks legitimate repeat payments | Configurable conservative window; clear conflict; audited |
| Incremental adjustment application | Prior approvals must remain immutable while percentage-first totals stay deterministic | Recomputing/rewriting prior applications: violates immutability | Store nominal/applied/cap reason; never rewrite prior rows |
| Snapshot fields on receipts | Historical printable content must not change when source data changes | Rebuild from live data: historical receipt can change | Immutable snapshot columns + receipt lines |

## Dependencies and Risks

- **Billing contract extension**: the existing FEE-04 read contract must expose `challanLineId` and `hasPostedPayments`, and billing void must call the shared lock/payment-state guard. This is a required integration change, not a billing behavior change.
- **ROL permission catalog**: proposed keys must be mapped to the existing catalog; no roles are invented.
- **School profile and Settings**: receipt snapshots consume the existing settings contract, and receipt-number formatting reads Settings with a default fallback.
- **Parent/guardian link**: own-record access depends on the existing verified guardian relationship.
- **Backup and recovery platform**: encrypted backups, access control, RPO/RTO, and restore drills depend on the existing school-local deployment and operations process; release evidence is required.
- **Cash duplicate window**: the default must be agreed with finance operations; it is configurable and does not replace idempotency.
- **Performance**: dynamic dues aggregation is expected to meet scale with indexes; if not, a collection-owned read projection can be added later without changing contracts.

## Done When

- Plan workflow executed and Phase 0/1 artifacts generated.
- Constitution check passes before and after design.
- Contracts, data model, and quickstart are internally consistent.
- Audit-evidence access is permission-gated, read-audited, and covered by tests.
- Encrypted backup, RPO/RTO, restore-drill, and retention evidence is specified and assigned.
- No unresolved `NEEDS CLARIFICATION`.
- Ready for `/speckit.tasks` and `/speckit.implement`.
