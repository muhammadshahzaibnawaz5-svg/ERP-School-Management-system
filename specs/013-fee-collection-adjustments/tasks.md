# Tasks: Fee Collection and Adjustments

**Input**: Design documents from `/specs/013-fee-collection-adjustments/`  
**Prerequisites**: [plan.md](./plan.md), [spec.md](./spec.md), [research.md](./research.md), [data-model.md](./data-model.md), [contracts/](./contracts/), [quickstart.md](./quickstart.md)  
**Tests**: TDD requested. Write each test first, confirm it fails for the expected reason, then implement.

**Organization**: Tasks are grouped by user story so each story is independently implementable and testable. Exact paths follow the target layout in `plan.md`; create missing directories as part of the referenced task.

## Format: `[ID] [P?] [Story] Description`

- **[P]**: Can run in parallel (different files, no dependency on an incomplete task)
- **[Story]**: `[US1]`–`[US5]` for user-story phases only
- Every task includes an exact file path and FEE traceability where relevant

## Path Conventions

- API: `apps/api/src/modules/fee-collection/`
- Web: `apps/web/src/features/fee-collection/`
- Shared contracts: `packages/contracts/src/fee-collection/`
- Prisma: `prisma/schema.prisma`, `prisma/migrations/0013_fee_collection_adjustments/`
- Tests: `tests/fee-collection/{unit,integration,contract,concurrency,e2e,a11y,performance,security,operations}/`

---

## Phase 1: Setup (Shared Infrastructure)

**Purpose**: Create the feature skeleton, shared validation, permission surface, and test harness.

- [ ] T001 Create fee-collection module/folder scaffolds in `apps/api/src/modules/fee-collection/fee-collection.module.ts`, `apps/web/src/features/fee-collection/index.ts`, `packages/contracts/src/fee-collection/index.ts`, and `tests/fee-collection/README.md` (FEE-05–FEE-08)
- [ ] T002 [P] Add runtime config and feature flag in `apps/api/src/modules/fee-collection/fee-collection.config.ts` for cash duplicate window, retention years, and the default/fallback receipt-numbering format (FEE-05–FEE-08)
- [ ] T003 [P] Add proposed permission keys and role mapping contract in `packages/contracts/src/fee-collection/permissions.ts` exactly as listed in `contracts/fee-collection-permissions.md`; no new roles (FR-032)
- [ ] T004 [P] Add money, percentage, and date validators in `apps/api/src/modules/fee-collection/common/fee-values.ts` enforcing PKR, `decimal(14,2)`, `amount > 0.00`, percentage `0.00–100.00`, and non-future `receivedAt` (FR-033)
- [ ] T005 [P] Add Testcontainers PostgreSQL harness in `tests/fee-collection/setup/test-db.ts` with migration apply/reset helpers (FEE-05–FEE-08)
- [ ] T006 [P] Add OpenAPI/JSON-Schema validation harness in `tests/fee-collection/contract/contract-harness.ts` for all files under `specs/013-fee-collection-adjustments/contracts/` (FEE-05–FEE-08)
- [ ] T007 [P] Add fixture factories in `tests/fee-collection/fixtures/fee-collection.fixtures.ts` for students, sessions, classes, issued/voided challans, lines, users, roles, approval limits, and parent links (FEE-05–FEE-08)

---

## Phase 2: Foundational (Blocking Prerequisites)

**Purpose**: Schema, transaction primitives, contracts, authorization, audit/history, idempotency, and billing integration required by every story.

**CRITICAL**: No user-story implementation starts until this phase is complete.

### Schema Models

- [ ] T008 Add Prisma enums in `prisma/schema.prisma`: `PaymentMethod`, `PaymentStatus`, `ReceiptStatus`, `AdjustmentType`, `ValueType`, `AdjustmentStatus`, `ApprovalSubjectType`, `ApprovalDecision`, `ReversalTargetType`, `ReversalStatus`, `HistoryEventType`, `HistoryDirection`, `HistoryVisibility`, and `CapReason` (FEE-05–FEE-08)
- [ ] T009 Add `FeeStudentAccount`, `FeeHistoryEvent`, `FeeCollectionAuditEvent`, `FeeChallanPaymentState`, and `FeeOutboxEvent` models in `prisma/schema.prisma`; enforce `UNIQUE(student_id, academic_session_id)` on the account and append-only intent on history/audit (FR-016, FR-031, FR-035)
- [ ] T010 Add `FeePayment` and `FeePaymentAllocation` models in `prisma/schema.prisma` with `UNIQUE(idempotency_key)`, `CHECK(amount > 0)`, required `business_fingerprint`, `CHECK(method = 'CASH' OR payment_reference IS NOT NULL AND length(trim(payment_reference)) > 0)`, `UNIQUE(payment_id, challan_line_id)`, and a partial unique index on `(method, payment_reference) WHERE status = 'POSTED'` for bank/cheque payments (FR-021, FR-025, FR-027)
- [ ] T011 Add `FeeReceipt`, `FeeReceiptLine`, `FeeReceiptSequence`, and `FeeReceiptPrint` models in `prisma/schema.prisma` with `UNIQUE(receipt_number)`, `UNIQUE(payment_id)`, and `UNIQUE(receipt_id, challan_line_id)` (FR-022–FR-024)
- [ ] T012 Add `FeeAdjustmentRequest`, `FeeAdjustmentTarget`, `FeeApprovalDecision`, and `FeeReversalRequest` models in `prisma/schema.prisma` with exactly one of `fixed_value`/`percentage_value`, `UNIQUE(idempotency_key)`, partial unique business keys for active adjustments/reversals, and `UNIQUE(subject_type, subject_id)` on decisions (FR-007–FR-014, FR-028)

### TDD Foundations

- [ ] T013 [P] Write failing schema regression tests in `tests/fee-collection/integration/fee-schema.spec.ts` for unique keys, partial posted payment-reference uniqueness, checks, immutability triggers, append-only triggers, and receipt-number non-reuse (FR-016, FR-022, FR-024, FR-027)
- [ ] T014 [P] Write failing transaction/lock tests in `tests/fee-collection/integration/fee-transactions.spec.ts` for serializable rollback, `FeeStudentAccount` row lock, challan advisory lock, and no partial writes (FR-004, FR-026)
- [ ] T015 [P] Write failing auth/scope tests in `tests/fee-collection/integration/fee-authorization.spec.ts` for deny-by-default, scoped student/class/session access, parent own-record access, and ignored client-supplied roles (FR-018, FR-032)
- [ ] T016 [P] Write failing foundation tests in `tests/fee-collection/integration/fee-foundation.spec.ts` for audit completeness, history append-only behavior, idempotent replay, outbox atomicity, and payment-state projection (FR-031, FR-035)
- [ ] T017 [P] Write failing contract tests for shared billing read and domain-event schemas in `tests/fee-collection/contract/fee-foundation.contract.spec.ts` (FR-005, FR-031)

### Migration (after failing schema tests)

- [ ] T018 Create migration `prisma/migrations/0013_fee_collection_adjustments/migration.sql` with enums, tables, FKs, checks, required `business_fingerprint`, a partial unique index on `(method, payment_reference) WHERE status = 'POSTED'`, payment/receipt immutability triggers, append-only history/audit triggers, and receipt-sequence support (FR-016, FR-022, FR-031)

### Foundation Implementation

- [ ] T019 Implement serializable transaction helper `apps/api/src/modules/fee-collection/common/fee-transaction.service.ts` and account-lock helper `apps/api/src/modules/fee-collection/common/fee-account-lock.service.ts` (FR-004, FR-026)
- [ ] T020 Implement challan advisory lock and duplicate-guard lock in `apps/api/src/modules/fee-collection/common/fee-locks.service.ts` using `pg_advisory_xact_lock` keyed by challan ID and business fingerprint (FR-027, edge case: challan void race)
- [ ] T021 Implement the consumed billing read port and adapter in `apps/api/src/modules/fee-collection/ports/billing-due-read.port.ts` and `apps/api/src/modules/fee-collection/ports/billing-due-read.adapter.ts`; return issued/non-void lines with `challanLineId`, amounts, periods, due date, status, and `hasPostedPayments` (FR-001, FR-005)
- [ ] T022 Implement the collection payment-state port in `apps/api/src/modules/fee-collection/ports/challan-payment-state.port.ts` and projection updater in `apps/api/src/modules/fee-collection/payments/challan-payment-state.service.ts` (FR-005, edge case: challan void after payment)
- [ ] T023 Implement append-only audit writer in `apps/api/src/modules/fee-collection/audit/fee-collection-audit.service.ts` with actor, role context, action, entity, amount, before/after balance, reason, approval reference, outcome, correlation ID, and read actions `HISTORY_VIEWED`/`AUDIT_VIEWED` (FR-031, FR-034)
- [ ] T024 Implement append-only history writer in `apps/api/src/modules/fee-collection/history/fee-history.writer.ts` with staff/parent visibility, links, balances, and event typing from `data-model.md` (FR-015, FR-016)
- [ ] T025 Implement idempotency service in `apps/api/src/modules/fee-collection/common/fee-idempotency.service.ts` for payments, adjustments, approvals, reversals, and reprints; replay returns the existing result (FR-035)
- [ ] T026 Implement permission decorator/guard and scope resolver in `apps/api/src/modules/fee-collection/auth/fee-authorization.guard.ts` and `apps/api/src/modules/fee-collection/auth/fee-scope.service.ts`; map to ROL and enforce school/class/session/student/guardian scope (FR-032)
- [ ] T027 Implement transaction-scoped outbox writer in `apps/api/src/modules/fee-collection/outbox/fee-outbox.service.ts` and event mapper in `apps/api/src/modules/fee-collection/outbox/fee-event.mapper.ts` for `contracts/fee-collection-domain-events.schema.json` (FR-031, FR-035)
- [ ] T028 Write a failing payment-vs-void concurrency test in `tests/fee-collection/concurrency/challan-void-race.spec.ts` first, then implement billing void guard integration in `apps/api/src/modules/fee-billing/challans/challan-void-guard.service.ts`; acquire the shared challan lock and call the collection payment-state port before void (FR-005, edge case: challan voided after payment)

**Checkpoint**: Schema, transactions, contracts, authorization, audit/history, idempotency, outbox, and billing void guard are ready.

---

## Phase 3: User Story 1 — Record a fee payment and issue a payable receipt (Priority: P1)

**Goal**: Record full/partial cash, bank-transfer, or cheque payments, allocate to dues, and issue exactly one immutable receipt.

**Independent Test**: With issued challans and known dues, post full and partial payments; verify balances, allocation, one unique receipt per payment, reprint behavior, overpayment rejection, voided-challan rejection, and duplicate safety.

### Tests for User Story 1 (write first; must fail)

- [ ] T029 [P] [US1] Write contract tests for `contracts/payments-receipts.openapi.yaml` in `tests/fee-collection/contract/payments-receipts.contract.spec.ts` covering post, get, reprint, own receipts, and response schemas (FEE-08)
- [ ] T030 [P] [US1] Write unit tests in `tests/fee-collection/unit/payment-allocation.spec.ts` for explicit allocation, oldest-first ordering (due date, issue date, challan number, line sequence), exact sum equality, per-line cap, and overpayment rejection (FEE-05, FEE-08)
- [ ] T031 [P] [US1] Write integration tests in `tests/fee-collection/integration/payment-posting.spec.ts` for full payment, partial payment, receipt issuance, receipt lines, remaining balance, atomic commit, and rollback on receipt failure (FEE-08)
- [ ] T032 [P] [US1] Write integration tests in `tests/fee-collection/integration/payment-validation.spec.ts` for voided challan, settled line, unsupported method, zero/negative/over-precision amount, missing bank/cheque reference, future date, and currency mismatch (FEE-08)
- [ ] T033 [P] [US1] Write concurrency tests in `tests/fee-collection/concurrency/payment-duplicates.spec.ts` for same idempotency key, reused posted bank/cheque reference, reference reuse after reversal, two cashiers posting identical cash, and two valid partial payments against one line (FEE-08, FR-027)
- [ ] T034 [P] [US1] Write E2E tests in `tests/fee-collection/e2e/payment-receipt.spec.ts` for dues → payment → receipt → reprint and voided-challan rejection (FEE-05, FEE-08)
- [ ] T035 [P] [US1] Write accessibility tests in `tests/fee-collection/a11y/payment-receipt.a11y.spec.ts` for keyboard payment entry, money labels/errors, focus handling, and receipt status announcements (FEE-08, SC-012)

### Implementation for User Story 1

- [ ] T036 [P] [US1] Implement payment request/response Zod DTOs in `apps/api/src/modules/fee-collection/payments/dto/create-payment.dto.ts` with conditional bank/cheque reference and optional allocations (FEE-08)
- [ ] T037 [P] [US1] Implement receipt DTOs and snapshot mappers in `apps/api/src/modules/fee-collection/receipts/dto/receipt.dto.ts` including student/class/session/collector/school snapshots (FEE-08)
- [ ] T038 [US1] Write failing receipt-numbering tests in `tests/fee-collection/unit/receipt-numbering.spec.ts` for the default `RCP-<AcademicYear>-<Sequential>` format and a Settings-configured format with default fallback, then implement the transactional receipt number service in `apps/api/src/modules/fee-collection/receipts/fee-receipt-sequence.service.ts` and Settings adapter in `apps/api/src/modules/fee-collection/receipts/receipt-numbering.adapter.ts`; never reuse numbers (FR-022)
- [ ] T039 [US1] Implement oldest-first and explicit allocation service in `apps/api/src/modules/fee-collection/payments/payment-allocation.service.ts` (FEE-05, FEE-08)
- [ ] T040 [US1] Implement payment posting service in `apps/api/src/modules/fee-collection/payments/fee-payment.service.ts` with serializable transaction, account lock, challan locks, duplicate guard, overpayment rejection, allocation persistence, and payment-state projection update (FEE-08, FR-026, FR-027)
- [ ] T041 [US1] Implement receipt issuance service in `apps/api/src/modules/fee-collection/receipts/fee-receipt.service.ts` with immutable snapshot columns, receipt lines, print record, void metadata support, and same-content reprint (FEE-08)
- [ ] T042 [US1] Implement payment controller in `apps/api/src/modules/fee-collection/payments/fee-payment.controller.ts` with `Idempotency-Key`, `fee.payment.record`/`fee.payment.view`, and safe conflict errors (FEE-08)
- [ ] T043 [US1] Implement receipt controller in `apps/api/src/modules/fee-collection/receipts/fee-receipt.controller.ts` with `fee.receipt.view`, `fee.receipt.reprint`, `fee.receipt.view_own`, and ownership checks (FEE-08)
- [ ] T044 [US1] Implement payment entry and receipt pages in `apps/web/src/features/fee-collection/payments/PaymentEntryPage.tsx` and `apps/web/src/features/fee-collection/receipts/ReceiptPage.tsx` with method-specific reference fields and printable receipt view (FEE-08)

**Checkpoint**: US1 is independently functional and testable; all tests pass.

---

## Phase 4: User Story 2 — Request, approve, and apply a discount or adjustment (Priority: P1)

**Goal**: Request discounts, concessions, scholarships, waivers, or corrections; keep them pending until an independent authorized approval; apply only the allowed amount.

**Independent Test**: Request an adjustment; verify no balance change while pending; approve within limit and verify reduction; reject another and verify no change; block self-approval and above-limit approval; verify percentage-first/fixed cap and no negative balance.

### Tests for User Story 2 (write first; must fail)

- [ ] T045 [P] [US2] Write contract tests for `contracts/adjustments.openapi.yaml` in `tests/fee-collection/contract/adjustments.contract.spec.ts` covering request, list, detail, decision, reversal request, and response schemas (FEE-06)
- [ ] T046 [P] [US2] Write unit tests in `tests/fee-collection/unit/adjustment-calculation.spec.ts` for summed percentages capped at 100%, two-decimal rounding, fixed-after-percentage, combined outstanding cap, incremental applied amount, and immutable prior applications (FEE-06, FR-011, SC-013)
- [ ] T047 [P] [US2] Write unit tests in `tests/fee-collection/unit/adjustment-validation.spec.ts` for exactly one value type, percentage bounds, effective period covering target billing period, voided target rejection, duplicate business key, and negative/over-precision values (FEE-06, FR-007, FR-010, FR-012)
- [ ] T048 [P] [US2] Write integration tests in `tests/fee-collection/integration/adjustment-approval.spec.ts` for pending no-effect, approval effect, rejection no-effect, self-approval denial, approval-limit denial, higher-limit approval, decision idempotency, and history/audit writes (FEE-06, FR-008, FR-009)
- [ ] T049 [P] [US2] Write concurrency tests in `tests/fee-collection/concurrency/adjustment-payment-race.spec.ts` proving approval and payment against the same line serialize and never consume the same outstanding amount twice (FEE-06, edge case: approval and payment at same time)
- [ ] T050 [P] [US2] Write E2E tests in `tests/fee-collection/e2e/adjustment-scholarship.spec.ts` for scholarship request, pending visibility, approval, dues update, history detail, and rejection visibility rules (FEE-06)
- [ ] T051 [P] [US2] Write accessibility tests in `tests/fee-collection/a11y/adjustment.a11y.spec.ts` for keyboard request/decision flows, labeled money/percentage fields, limit errors, and focus return (FEE-06, SC-012)

### Implementation for User Story 2

- [ ] T052 [P] [US2] Implement adjustment request/decision DTOs in `apps/api/src/modules/fee-collection/adjustments/dto/create-adjustment.dto.ts` and `adjustment-decision.dto.ts` with `adjustmentType` enum and `effectiveFrom`/`effectiveTo` dates (FEE-06)
- [ ] T053 [P] [US2] Implement adjustment repository in `apps/api/src/modules/fee-collection/adjustments/fee-adjustment.repository.ts` for requests, targets, decisions, active business-key lookup, and status transitions (FEE-06)
- [ ] T054 [US2] Implement calculation service in `apps/api/src/modules/fee-collection/adjustments/adjustment-calculation.service.ts` using `post_payment_base = max(0, original_amount - posted_payment_allocations)`, summed percentage rates, fixed total, `defined_order_total = min(post_payment_base, percentage_total + fixed_total)`, and `applied_amount = min(nominal, allowed_increment)` (FEE-06, FR-011)
- [ ] T055 [US2] Implement request service in `apps/api/src/modules/fee-collection/adjustments/fee-adjustment.service.ts` with idempotency, duplicate business key, target ownership, voided-target rejection, pending status, and history/audit writes (FEE-06, FR-007, FR-012)
- [ ] T056 [US2] Implement approval-limit resolver in `apps/api/src/modules/fee-collection/adjustments/approval-limit.resolver.ts` reading ROL role/assignment limits and comparing against total `applied_amount`, not nominal value (FEE-06, FR-009)
- [ ] T057 [US2] Implement approval service in `apps/api/src/modules/fee-collection/adjustments/fee-adjustment-approval.service.ts` with requester≠approver, role check, limit check, decision idempotency, applied target amounts, and atomic history/audit/outbox (FEE-06, FR-009)
- [ ] T058 [US2] Implement adjustment controller in `apps/api/src/modules/fee-collection/adjustments/fee-adjustment.controller.ts` with `fee.adjustment.request`, `fee.adjustment.view`, `fee.adjustment.approve`, and safe error mapping (FEE-06)
- [ ] T059 [US2] Implement adjustment request and decision pages in `apps/web/src/features/fee-collection/adjustments/AdjustmentRequestPage.tsx` and `AdjustmentDecisionPage.tsx` with pending/approved/rejected/cancelled/reversed states and cap-reason display (FEE-06)

**Checkpoint**: US2 is independently functional and testable; P1 financial-control flows pass.

---

## Phase 5: User Story 3 — View a student's complete fee history (Priority: P2)

**Goal**: Provide full staff history and a separate parent-friendly statement with running balances and strict visibility boundaries.

**Independent Test**: Perform charges, an approved adjustment, a partial payment, and a reversal; verify chronological events, actor/time/reason/outcome/links, reconciliation, filters, parent-only fields, and cross-student denial.

### Tests for User Story 3 (write first; must fail)

- [ ] T060 [P] [US3] Write contract tests for `contracts/fee-history.openapi.yaml` in `tests/fee-collection/contract/fee-history.contract.spec.ts` covering staff history filters, `/me/fee-statement` restricted schema, and `/fee-collection/audit-events` read-only schema/permission (FEE-07, FR-034)
- [ ] T061 [P] [US3] Write unit tests in `tests/fee-collection/unit/fee-history-balance.spec.ts` for opening + charges − approved adjustments − successful payments + reversals = closing, running balance, filter consistency, and event ordering (FEE-07, FR-017)
- [ ] T062 [P] [US3] Write integration tests in `tests/fee-collection/integration/fee-history-visibility.spec.ts` for staff full history, parent statement exclusion of internal notes/approver identities/rejected/cancelled requests, and own-record checks (FEE-07, FR-018, SC-014)
- [ ] T063 [P] [US3] Write E2E tests in `tests/fee-collection/e2e/parent-fee-statement.spec.ts` for verified guardian access, parent statement content, cross-student denial, and voided receipt visibility (FEE-07)
- [ ] T064 [P] [US3] Write performance test in `tests/fee-collection/performance/fee-history.perf.spec.ts` for a 500-event multi-session history loading in under 5 seconds (FEE-07, SC-008)
- [ ] T065 [P] [US3] Write accessibility tests in `tests/fee-collection/a11y/history-statement.a11y.spec.ts` for keyboard filters, table semantics, status text, and responsive statement layout (FEE-07, SC-012)

### Implementation for User Story 3

- [ ] T066 [P] [US3] Implement staff history DTOs and query in `apps/api/src/modules/fee-collection/history/dto/fee-history.dto.ts` and `apps/api/src/modules/fee-collection/history/fee-history.query.ts` with date/session/event/status filters and pagination (FEE-07, FR-019)
- [ ] T067 [P] [US3] Implement parent statement DTO and query in `apps/api/src/modules/fee-collection/history/dto/parent-fee-statement.dto.ts` and `apps/api/src/modules/fee-collection/history/parent-statement.query.ts`; select only parent-visible fields from the database (FEE-07, FR-018)
- [ ] T068 [US3] Implement reconciliation service in `apps/api/src/modules/fee-collection/history/fee-history-reconciliation.service.ts` to compute opening/closing and reject unexplained differences (FEE-07, FR-017)
- [ ] T069 [US3] Implement history controller in `apps/api/src/modules/fee-collection/history/fee-history.controller.ts` with `fee.history.view` and `fee.history.view_own`, guardian-link checks, and `HISTORY_VIEWED` audit append (FEE-07, FR-034)
- [ ] T070 [US3] Implement staff history page in `apps/web/src/features/fee-collection/history/StaffFeeHistoryPage.tsx` with filters, chronological table, linked documents, and running balance (FEE-07)
- [ ] T071 [US3] Implement parent statement page in `apps/web/src/features/fee-collection/statements/ParentFeeStatementPage.tsx` with parent-friendly labels, receipts, statuses, and no internal approval fields (FEE-07)

**Checkpoint**: US3 is independently functional and testable; staff and parent projections are separated.

---

## Phase 6: User Story 4 — Reverse an incorrect payment or adjustment (Priority: P2)

**Goal**: Reverse posted payments and approved adjustments at any time with a mandatory reason, independent approval, terminal status, preserved originals, and restored balances.

**Independent Test**: Reverse a posted payment and an approved adjustment; verify receipts/adjustments are void/reversed, balances restored, originals and reversals remain visible, a corrected payment gets a new receipt number, and missing reason/approval is rejected.

### Tests for User Story 4 (write first; must fail)

- [ ] T072 [P] [US4] Write contract tests for payment-reversal and adjustment-reversal endpoints in `tests/fee-collection/contract/reversals.contract.spec.ts` against `contracts/payments-receipts.openapi.yaml` and `contracts/adjustments.openapi.yaml` (FEE-06, FEE-08)
- [ ] T073 [P] [US4] Write unit tests in `tests/fee-collection/unit/reversal-validation.spec.ts` for mandatory reason, requester≠approver, approval limit, terminal state, no reversal-of-reversal, and prior-session eligibility (FEE-06, FEE-07, FEE-08)
- [ ] T074 [P] [US4] Write integration tests in `tests/fee-collection/integration/payment-reversal.spec.ts` for receipt void, balance restore, preserved payment/allocation/receipt rows, history/audit links, and payment-state projection update (FEE-08, FR-028, FR-029)
- [ ] T075 [P] [US4] Write integration tests in `tests/fee-collection/integration/adjustment-reversal.spec.ts` for adjustment status reversal, target application removal from balance, preservation of original decision, and no silent alteration of other adjustments (FEE-06, FR-013)
- [ ] T076 [P] [US4] Write E2E tests in `tests/fee-collection/e2e/reversal.spec.ts` for missing reason/approval rejection, voided receipt reprint, prior-session reversal, and corrected payment with a new receipt number (FEE-07, FEE-08, FR-028)
- [ ] T077 [P] [US4] Write accessibility tests in `tests/fee-collection/a11y/reversal.a11y.spec.ts` for keyboard request/decision flows, mandatory reason validation, destructive-action confirmation, and status announcements (FEE-06, FEE-08, SC-012)

### Implementation for User Story 4

- [ ] T078 [P] [US4] Implement reversal DTOs and decision DTOs in `apps/api/src/modules/fee-collection/reversals/dto/reversal.dto.ts` with a mandatory non-blank reason capped at 500 characters and `APPROVE`/`REJECT` decisions (FEE-06, FEE-08)
- [ ] T079 [P] [US4] Implement reversal repository in `apps/api/src/modules/fee-collection/reversals/fee-reversal.repository.ts` for active target uniqueness, request lookup, and decision state transitions (FEE-06, FEE-08)
- [ ] T080 [US4] Implement reversal request service in `apps/api/src/modules/fee-collection/reversals/fee-reversal-request.service.ts` with idempotency, target eligibility, mandatory reason, pending status, and audit/history writes (FEE-06, FEE-08)
- [ ] T081 [US4] Implement reversal approval/execution service in `apps/api/src/modules/fee-collection/reversals/fee-reversal.service.ts` with account lock, requester≠approver, limit check, terminal status, payment `POSTED→REVERSED`, receipt `ISSUED→VOID`, adjustment `APPROVED→REVERSED`, balance restoration, and a same-transaction `FeeChallanPaymentState` refresh so billing void is unblocked only after a completed reversal (FEE-06, FEE-08, FR-005)
- [ ] T082 [US4] Implement payment reversal controller in `apps/api/src/modules/fee-collection/reversals/payment-reversal.controller.ts` with `fee.payment.reverse.request`, `fee.payment.reverse.approve`, and `fee.reversal.view` (FEE-08)
- [ ] T083 [US4] Implement adjustment reversal controller in `apps/api/src/modules/fee-collection/reversals/adjustment-reversal.controller.ts` with `fee.adjustment.reverse.request`, `fee.adjustment.reverse.approve`, and `fee.reversal.view` (FEE-06)
- [ ] T084 [US4] Implement reversal request and decision pages in `apps/web/src/features/fee-collection/reversals/ReversalRequestPage.tsx` and `ReversalDecisionPage.tsx` with mandatory reason, approval-limit feedback, and void/reversed status (FEE-06, FEE-08)
- [ ] T085 [US4] Write failing reversal permission and scope tests first in `tests/fee-collection/security/reversal-scope.spec.ts` for cross-student, requester, and limit denial paths, then implement `apps/api/src/modules/fee-collection/reversals/reversal-eligibility.service.ts` (FEE-06, FEE-08)

**Checkpoint**: US4 is independently functional and testable; corrections preserve full history.

---

## Phase 7: User Story 5 — Review and filter student dues across classes (Priority: P3)

**Goal**: Provide scoped, filterable dues views and per-student statements with correct totals, overdue/partial status, void exclusion, and school-wide permission enforcement.

**Independent Test**: Create dues across classes/sessions, apply payments/adjustments, void a challan, and verify class/session/due-date/status/overdue filters return the correct students, balances, and totals; deny school-wide access without permission.

### Tests for User Story 5 (write first; must fail)

- [ ] T086 [P] [US5] Write contract tests for `contracts/fee-dues.openapi.yaml` in `tests/fee-collection/contract/fee-dues.contract.spec.ts` covering list filters, pagination, totals, and staff statement (FEE-05)
- [ ] T087 [P] [US5] Write unit tests in `tests/fee-collection/unit/fee-dues-status.spec.ts` for `UNPAID`, `PARTIALLY_SETTLED`, `SETTLED_BY_PAYMENT`, `SETTLED_BY_ADJUSTMENT`, `OVERDUE`, `VOIDED`, `isOverdue`, and void exclusion (FEE-05)
- [ ] T088 [P] [US5] Write integration tests in `tests/fee-collection/integration/fee-dues-query.spec.ts` for class/session/student/due-date/status/overdue filters, totals, refreshed balances after payment/adjustment, and voided-challan exclusion (FEE-05, FR-002, FR-003)
- [ ] T089 [P] [US5] Write E2E tests in `tests/fee-collection/e2e/fee-dues-list.spec.ts` for authorized staff filters, school-wide denial without `fee.dues.view_all`, and per-student statement access (FEE-05, FR-032)
- [ ] T090 [P] [US5] Write accessibility tests in `tests/fee-collection/a11y/fee-dues.a11y.spec.ts` for keyboard filters, table headers, overdue/void status text, and responsive totals (FEE-05, SC-012)

### Implementation for User Story 5

- [ ] T091 [P] [US5] Implement dues repository in `apps/api/src/modules/fee-collection/dues/fee-dues.repository.ts` joining billing read lines with payment/adjustment aggregates and applying filters/pagination (FEE-05, FR-001–FR-003)
- [ ] T092 [US5] Implement derived dues query service in `apps/api/src/modules/fee-collection/dues/fee-dues.query.ts` for balances, statuses, overdue flags, totals, and per-student statement (FEE-05, FR-004)
- [ ] T093 [US5] Implement dues controller in `apps/api/src/modules/fee-collection/dues/fee-dues.controller.ts` with `fee.dues.view` and `fee.dues.view_all` plus scoped filters (FEE-05, FR-003, FR-032)
- [ ] T094 [US5] Implement dues scope guard in `apps/api/src/modules/fee-collection/dues/fee-dues-scope.guard.ts` for class/session/school-wide access and deny-by-default behavior (FEE-05, FR-032)
- [ ] T095 [US5] Implement dues list page in `apps/web/src/features/fee-collection/dues/FeeDuesPage.tsx` with filters, totals, overdue/partial/void badges, and no edit affordance (FEE-05)
- [ ] T096 [US5] Implement staff student statement page in `apps/web/src/features/fee-collection/dues/StaffFeeStatementPage.tsx` with source challan, fee type, original/adjusted/paid/outstanding, due date, and settlement status (FEE-05)

**Checkpoint**: All five user stories are independently functional and testable.

---

## Phase 8: Polish & Cross-Cutting Concerns

**Purpose**: Operational hardening, security, retention, scale, audit-evidence access, recovery evidence, documentation, and final traceability.

- [ ] T097 [P] Implement non-sensitive error mapping in `apps/api/src/modules/fee-collection/common/fee-error.mapper.ts` for `OVERPAYMENT`, `DUPLICATE_PAYMENT`, `ADJUSTMENT_LIMIT_EXCEEDED`, `SELF_APPROVAL_FORBIDDEN`, `REVERSAL_REASON_REQUIRED`, `CHALLAN_NOT_COLLECTIBLE`, and state-conflict errors (FR-033)
- [ ] T098 [P] Add structured logging and correlation IDs in `apps/api/src/modules/fee-collection/common/fee-logger.ts` for actor, role context, action, entity, amount, outcome, and correlation reference without secrets or full account data (FR-031, FR-034)
- [ ] T099 [P] Review dues/history/approval indexes in `prisma/migrations/0013_fee_collection_adjustments/migration.sql` and document EXPLAIN checks for class/session/status filters, pending queues, idempotency lookups, and receipt-number lookups (FR-003, FR-019, FR-027)
- [ ] T100 [P] Add contract snapshot tests in `tests/fee-collection/contract/contract-snapshots.spec.ts` so breaking changes to `contracts/*.openapi.yaml` and `contracts/*.schema.json` fail CI (FR-031)
- [ ] T101 [P] Add security bypass tests in `tests/fee-collection/security/fee-authorization-bypass.spec.ts` for client-supplied roles/balances/approval claims, IDOR, parent cross-student access, above-limit approval, self-approval, voided-receipt reprint, and direct dues editing attempts (FR-001, FR-032, FR-034)
- [ ] T102 [P] Add retention tests in `tests/fee-collection/integration/fee-retention.spec.ts` proving financial rows, history, audit, and linked receipts remain available for the approved at-least-ten-year period and are never purged by ordinary cleanup jobs (FR-006, FR-020)
- [ ] T103 [P] Add scale seed and performance tests in `tests/fee-collection/performance/seed-scale.ts` and `tests/fee-collection/performance/fee-dues.perf.spec.ts` for 5,000 students, 100 classes, 10 academic sessions, 50,000 receipts, and filtered dues under the SC-011 scale target (FEE-05, FEE-07, SC-011)
- [ ] T104 Add executable quickstart coverage in `tests/fee-collection/e2e/quickstart.spec.ts` for every scenario and boundary case in `quickstart.md`, including concurrency and financial boundary checks (FEE-05–FEE-08)
- [ ] T105 [P] Document operations in `docs/fee-collection.md`: permission matrix, receipt/reversal runbooks, audit-evidence access, duplicate-conflict handling, retention, and parent-statement privacy rules (FEE-05–FEE-08, FR-034)
- [ ] T106 [P] Write failing audit-evidence access tests in `tests/fee-collection/integration/fee-audit-access.spec.ts` for `fee.audit.view` allow/deny, auditor read-only access, cross-scope denial, and `AUDIT_VIEWED`/`HISTORY_VIEWED` read-audit events (FR-034)
- [ ] T107 Implement audit-evidence controller in `apps/api/src/modules/fee-collection/audit/fee-collection-audit.controller.ts` with `fee.audit.view`, read-only filters, and read-audit append; update `apps/api/src/modules/fee-collection/history/fee-history.controller.ts` to append `HISTORY_VIEWED` events (FR-031, FR-034)
- [ ] T108 [P] Add backup/restore rehearsal test in `tests/fee-collection/operations/backup-restore.spec.ts` for encrypted backup, access control, restore of financial tables and receipt snapshots, and no loss of history/audit rows (FR-020, FR-031)
- [ ] T109 [P] Document RPO/RTO, backup ownership, encryption, retention, and restore-drill evidence in `docs/fee-collection-recovery.md`; link from `docs/fee-collection.md` (FEE-05–FEE-08, FR-020)
- [ ] T110 Add final traceability audit in `specs/013-fee-collection-adjustments/traceability.md` mapping FEE-05–FEE-08, FR-001–FR-036, and SC-001–SC-016 to task IDs and tests; confirm no orphan requirements or untested financial paths, and note SC-009/SC-010 as post-launch operational metrics rather than buildable acceptance evidence (all FRs)

**Checkpoint**: Feature is production-hardened, verified, documented, auditable, recoverable, and traceable.

---

## Dependencies & Execution Order

### Phase Dependencies

- **Phase 1 Setup (T001–T007)**: Starts immediately; no dependencies.
- **Phase 2 Foundational (T008–T028)**: Depends on Phase 1. Blocks every user story. Tests T013–T017 are written and observed failing against the missing schema first; migration T018 then creates the schema; service implementation T019–T028 follows.
- **US1 (T029–T044)**: Depends on Phase 2. Provides payment/receipt primitives used by later stories.
- **US2 (T045–T059)**: Depends on Phase 2 and US1 for payment-race and post-payment adjustment behavior.
- **US3 (T060–T071)**: Depends on Phase 2; full reversal visibility is verified after US4 or with seeded reversal events.
- **US4 (T072–T085)**: Depends on Phase 2, US1, and US2 because it reverses their posted payments and approved adjustments.
- **US5 (T086–T096)**: Depends on Phase 2 and the billing read contract; refreshed balances require US1 and US2.
- **Polish (T097–T110)**: Depends on all implemented stories; security, retention, performance, audit evidence, recovery, and traceability are final gates.

### Recommended Story Completion Order

1. **US1** — collection and receipting.
2. **US2** — adjustments and scholarships (both P1).
3. **US4** — reversals, so US3's complete-history test can include reversal events.
4. **US3** — staff history and parent statements.
5. **US5** — cross-class dues review (P3).

The priority order from `spec.md` is US1, US2, US3, US4, US5. The implementation order above swaps US3 and US4 only to exercise reversal history naturally; the story outcomes remain independently testable.

### Within Each User Story

- Write tests first and confirm the expected failure.
- Add DTOs and persistence/query support.
- Implement domain services and transaction boundaries.
- Add controllers and authorization.
- Add UI and accessibility coverage.
- Run the story's independent test before moving on.

---

## Parallel Execution Examples

### Setup

```text
T002 config; T003 permissions; T004 validators; T005 test DB; T006 contract harness; T007 fixtures
```

### Foundational

```text
Tests: T013 schema; T014 transactions; T015 authorization; T016 audit/history/idempotency/outbox; T017 shared contracts
Migration: T018
Services: T019 transaction helper; T020 locks; T021 billing read; T022 payment state; T023 audit; T024 history; T025 idempotency; T026 auth; T027 outbox; T028 void-guard test/implementation
```

### US1

```text
Tests: T029 contract; T030 allocation; T031 posting; T032 validation; T033 duplicates; T034 E2E; T035 a11y
Implementation: T036 payment DTOs; T037 receipt DTOs; T038 receipt sequence; T039 allocation; T040 payment service; T041 receipt service; T042 payment API; T043 receipt API; T044 UI
```

### US2

```text
Tests: T045 contract; T046 calculation; T047 validation; T048 approval; T049 race; T050 E2E; T051 a11y
Implementation: T052 DTOs; T053 repository; T054 calculation; T055 request service; T056 limits; T057 approval service; T058 API; T059 UI
```

### US3

```text
Tests: T060 contract; T061 balances; T062 visibility; T063 E2E; T064 performance; T065 a11y
Implementation: T066 staff query; T067 parent query; T068 reconciliation; T069 API; T070 staff UI; T071 parent UI
```

### US4

```text
Tests: T072 contract; T073 validation; T074 payment reversal; T075 adjustment reversal; T076 E2E; T077 a11y
Implementation: T078 DTOs; T079 repository; T080 request service; T081 execution service; T082 payment API; T083 adjustment API; T084 UI; T085 scope checks
```

### US5

```text
Tests: T086 contract; T087 status; T088 query; T089 E2E; T090 a11y
Implementation: T091 repository; T092 query service; T093 API; T094 scope guard; T095 dues UI; T096 statement UI
```

### Polish

```text
Hardening: T097 errors; T098 logging; T099 indexes; T100 snapshots; T101 security; T102 retention; T103 scale; T104 quickstart; T105 operations
Evidence gates: T106 audit-access tests; T107 audit API; T108 backup/restore rehearsal; T109 recovery documentation; T110 traceability
```

---

## Implementation Strategy

### MVP First

1. Complete Phase 1 and Phase 2.
2. Deliver **US1** end to end: dues selection, cash/bank/cheque payment, allocation, receipt, reprint, duplicate safety.
3. Validate US1 independently before expanding.

**Suggested MVP**: US1 alone proves collection and receipting.

### Production P1 Release

US1 and US2 are both P1. A production financial-control release needs US1 plus US2 so adjustments cannot bypass independent approval or approval limits.

### Incremental Delivery

1. **Increment 1**: US1 — post payments and issue receipts.
2. **Increment 2**: US2 — request/approve/apply adjustments.
3. **Increment 3**: US4 — audited reversals and receipt voiding.
4. **Increment 4**: US3 — full history and parent statements.
5. **Increment 5**: US5 — cross-class dues review.
6. **Final**: Polish, security, retention, performance, audit-evidence access, recovery evidence, and traceability.

### TDD Gate

Every test task must fail before its implementation task starts. Where a task combines a failing test with its implementation, the test must be observed failing before implementation edits begin. A story is not complete until its contract, integration, concurrency, E2E, and accessibility tests pass, and no financial write leaves partial state.

---

## FEE-05–FEE-08 Traceability

| FEE | Capability | Primary Tasks | Required Evidence |
| --- | --- | --- | --- |
| **FEE-05** | Student fee dues derived from issued, non-void challans; filters, totals, statuses, staff statement | T009, T021, T030, T039, T086–T096 | T087 status unit tests; T088 dues query; T089 scope E2E; T101 no direct editing |
| **FEE-06** | Discounts, concessions, scholarships, waivers, corrections; independent approval and limits | T012, T045–T059, T075, T081, T083 | T046 calculation; T048 approval; T049 race; T051 a11y; T075 adjustment reversal |
| **FEE-07** | Complete chronological fee history, running balance, staff/parent projections, retention | T016–T017, T019, T024, T060–T071, T076, T106–T109 | T061 balance; T062 visibility; T063 parent E2E; T064 performance; T102 retention; T106 audit access; T108 backup/restore; T109 recovery |
| **FEE-08** | Cash/bank/cheque payments, allocations, immutable receipts, reprints, duplicate prevention, reversals | T010–T011, T029–T044, T072–T085 | T031 posting; T032 validation; T033 duplicates; T034 receipt E2E; T074 payment reversal; T101 security |

### Functional Requirement Clusters

| FR Cluster | Task Coverage |
| --- | --- |
| FR-001–FR-006 — derived dues, void exclusion, no direct editing | T009, T021, T030, T039, T086–T096, T101 |
| FR-007–FR-014 — adjustment request, approval, limits, application, immutability | T012, T045–T059, T075, T081, T083 |
| FR-015–FR-020 — history, reconciliation, visibility, filtering, retention | T016–T017, T019, T024, T060–T071, T102, T108–T109 |
| FR-021–FR-030 — payment methods, receipts, reprints, reversals, no gateways | T010–T011, T029–T044, T072–T085 |
| FR-031–FR-036 — audit, authorization, validation, idempotency, reasons | T003, T015–T027, T033, T097–T101, T105–T110 |

### Success Criteria Coverage

- **SC-001–SC-004**: T031, T032, T040, T074, T088.
- **SC-005–SC-008**: T033, T049, T061, T064, T103, T106.
- **SC-009–SC-012**: T015, T026, T035, T051, T065, T077, T090, T101.
- **SC-013–SC-016**: T046, T062, T063, T076, T102, T110.
- **Reliability and audit evidence**: T106–T110; SC-009/SC-010 are post-launch operational metrics, while buildable acceptance evidence is covered by SC-005, SC-007, SC-011, and SC-015.

---

## Notes

- Dues are always derived from billing-owned issued/non-void challan lines; there is no editable dues table.
- Payments are scoped to one student and academic session; omitted allocations use oldest due first.
- Overpayments are rejected in full; no credit balance, refund, gateway, card, or wallet path exists.
- Pending, rejected, cancelled, and reversed adjustments never reduce dues.
- Reversals are allowed at any time, including after session end; there is no period lock.
- Receipt numbers are never reused; the default format is `RCP-<AcademicYear>-<Sequential>`, Settings may configure the format with a default fallback, and a reversed payment's receipt is void while a corrected payment receives a new receipt number.
- Normalized bank/cheque references are unique among `POSTED` payments through a partial unique index, and `business_fingerprint` supports duplicate locks and audit.
- Reversal and adjustment reasons must be non-blank and at most 500 characters; no arbitrary minimum length is imposed.
- Parent/student statements use a server-side restricted projection, never client-side field hiding.
- Audit-evidence reads require `fee.audit.view`, are read-only, and append `AUDIT_VIEWED`; staff history reads append `HISTORY_VIEWED` where supported.
- Backups of financial tables, receipt snapshots, history, and audit rows are encrypted, access-controlled, retained, and restore-tested; RPO/RTO and drill evidence are documented in `docs/fee-collection-recovery.md`.
- Billing and collection share the challan lock and payment-state guard so a paid challan cannot be voided, and reversals refresh the payment-state projection before void is allowed.
- `.specify/extensions.yml` does not exist, so no extension hooks were run.
