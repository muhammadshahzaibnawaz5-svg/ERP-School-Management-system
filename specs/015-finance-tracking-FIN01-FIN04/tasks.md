---
description: "Task list for Finance Tracking and Money Recording implementation with Test-First Verification"
---

# Tasks: Finance Tracking and Money Recording

**Input**: Design documents from `/specs/015-finance-tracking/` (`plan.md`, `spec.md`, `data-model.md`, `research.md`, `quickstart.md`, `contracts/`)

**Prerequisites**: plan.md (required), spec.md (required for user stories), research.md, data-model.md, contracts/

**Tests**: TDD approach following Constitution Principle VIII (Test-First Verification). Automated unit, integration, and E2E tests precede or accompany implementation tasks.

**Organization**: Tasks are grouped by user story to enable independent implementation and testing of each story.

## Format: `[ID] [P?] [Story] Description`

- **[P]**: Can run in parallel (different files, no dependencies)
- **[Story]**: Which user story this task belongs to (e.g., US1, US2, US3, US4, US5)
- Include exact file paths in descriptions

---

## Phase 1: Setup (Project Initialization & Module Scaffolding)

- [ ] T001 Create Finance module directory structure (`src/modules/finance/controllers/`, `src/modules/finance/services/`, `src/modules/finance/repositories/`, `src/modules/finance/entities/`, `src/modules/finance/dto/`, `src/modules/finance/strategies/`, `src/modules/finance/jobs/`, `src/modules/finance/guards/`, `src/modules/finance/tests/`)
- [ ] T002 Configure Prisma schema additions for 11 Finance entities (`MoneyCategory`, `ApprovalRule`, `MoneyTransaction`, `SourceEventReceipt`, `SourcePostingLink`, `CorrectionLink`, `SourceSyncCheckpoint`, `SourceReconciliationRun`, `FinanceRequest`, `ExportRecord`, `FinanceAuditEvent`) in `prisma/schema.prisma`
- [ ] T003 Run Prisma migration for Finance tables, relations, and indexes in database migration directory
- [ ] T004 Define TypeScript interfaces and DTOs for Finance entities, reports, and source ingestion payloads in `src/modules/finance/dto/finance.dto.ts`

---

## Phase 2: Foundational (Blocking Prerequisites)

- [ ] T005 Implement Prisma repository layer for Finance entities (`MoneyTransaction`, `MoneyCategory`, `ApprovalRule`, `SourceEventReceipt`, `SourcePostingLink`, `CorrectionLink`, `ExportRecord`, `Audit`) in `src/modules/finance/repositories/finance.repository.ts`
- [ ] T006 Implement Idempotency service and middleware using `FinanceRequest` entity to prevent duplicate HTTP write executions in `src/modules/finance/services/idempotency.service.ts`
- [ ] T007 Implement Role & Permission guards and decorator setup for Finance actions, report views, and per-report exports (`finance.transaction.create`, `finance.transaction.approve`, `finance.transaction.reverse`, `finance.category.manage`, `finance.threshold.manage`, `finance.report.view`, `finance.export.money_in`, `finance.export.money_out`, `finance.export.consolidated`, `finance.export.student_fee`, `finance.export.staff_money`, `staff.salary.view`, `finance.audit.view`) in `src/modules/finance/guards/finance-permission.guard.ts`
- [ ] T008 Implement Append-Only Audit logging service (`FinanceAuditEvent`) for recording sensitive financial actions in `src/modules/finance/services/finance-audit.service.ts`

---

## Phase 3: User Story 1 - Manual money recording, categories, and approval workflow (Priority: P1)

*Goal*: Allow authorized Accountant/Cashier to record manual money-in and money-out transactions with controlled categories, enforce duplicate detection, threshold rules, independent two-person approval, and immutability (Test-First).

- [ ] T009a [P] [US1] Create unit tests for MoneyCategory validation, unique normalized naming, and deactivation rules in `src/modules/finance/tests/category.spec.ts`
- [ ] T009b [P] [US1] Implement MoneyCategory service and controller in `src/modules/finance/services/category.service.ts` and `src/modules/finance/controllers/category.controller.ts`
- [ ] T010a [P] [US1] Create unit tests for ApprovalRule threshold matching and effective period validity in `src/modules/finance/tests/approval-rule.spec.ts`
- [ ] T010b [P] [US1] Implement ApprovalRule service and controller in `src/modules/finance/services/approval-rule.service.ts` and `src/modules/finance/controllers/approval-rule.controller.ts`
- [ ] T011a [P] [US1] Create unit tests for duplicate detection business fingerprint hashing in `src/modules/finance/tests/duplicate-detection.spec.ts`
- [ ] T011b [US1] Implement duplicate detection service in `src/modules/finance/services/duplicate-detection.service.ts`
- [ ] T012a [US1] Create unit tests for manual transaction validation (positive amount, currency PKR, category direction, payment method rules, future date rejection) in `src/modules/finance/tests/money-transaction.spec.ts`
- [ ] T012b [US1] Implement MoneyTransaction creation service in `src/modules/finance/services/money-transaction.service.ts`
- [ ] T013a [US1] Create unit tests for approval workflow (threshold snapshotting, self-approval prevention, independent approver check, rejection reason) in `src/modules/finance/tests/approval.spec.ts`
- [ ] T013b [US1] Implement Approval workflow service in `src/modules/finance/services/approval.service.ts`
- [ ] T014 [US1] Implement MoneyTransaction controller endpoints and verification in `src/modules/finance/controllers/money-transaction.controller.ts`

---

## Phase 4: User Story 2 - Source-module integration with Fees and Staff & Salary (Priority: P1)

*Goal*: Ingest posted student fee receipts/refunds and payroll/staff payments via transactional outbox/inbox (`SourceEventReceipt`), establish read-only source links (`SourcePostingLink`), enforce exactly-once semantics, source-owned rejection of manual attempts, and source reconciliation (`SourceReconciliationRun`) (Test-First).

- [ ] T015a [P] [US2] Create contract tests for Fees event schemas (`fees.receipt.posted`, `fees.refund.posted`, `fees.receipt.reversed`) against schema contracts in `src/modules/finance/tests/fees-ingestion.spec.ts`
- [ ] T015b [US2] Implement SourceEventReceipt inbox consumer and transactional outbox listener for Fees in `src/modules/finance/services/fees-ingestion.service.ts`
- [ ] T016a [P] [US2] Create contract tests for Staff & Salary event schemas (`staff.payroll.posted`, `staff.payment.posted`, `staff.payroll.reversed`) in `src/modules/finance/tests/staff-ingestion.spec.ts`
- [ ] T016b [US2] Implement SourceEventReceipt inbox consumer and transactional outbox listener for Staff & Salary in `src/modules/finance/services/staff-ingestion.service.ts`
- [ ] T017a [US2] Create unit tests verifying source-owned records cannot be modified, deleted, or reversed in `src/modules/finance/tests/source-link.spec.ts`
- [ ] T017b [US2] Implement SourcePostingLink service and validation guards in `src/modules/finance/services/source-link.service.ts`
- [ ] T018 [US2] Implement Source reconciliation service (`SourceReconciliationRun`) and controller in `src/modules/finance/services/source-reconciliation.service.ts`

---

## Phase 5: User Story 3 - Produce and export finance reports in PDF and Excel (Priority: P1)

*Goal*: Deliver five finance reports (Money In, Money Out & Expenses, Consolidated, Student Fee, Staff-Related Money) with session/date filtering, server-side permission gating (including staff salary privacy redaction), background export jobs (`ExportRecord`), PDF/Excel generation, secure download endpoints, and export audit logs (Test-First).

- [ ] T019a [P] [US3] Create unit tests for reporting aggregation, date range filtering, session scoping, and privacy redaction (student class / staff salary) in `src/modules/finance/tests/finance-report.spec.ts`
- [ ] T019b [US3] Implement Finance reporting aggregation service in `src/modules/finance/services/finance-report.service.ts`
- [ ] T020a [P] [US3] Create unit tests for Report Export job generation and artifact storage metadata in `src/modules/finance/tests/export-generator.spec.ts`
- [ ] T020b [US3] Implement Report Export background job processor in `src/modules/finance/jobs/export-generator.job.ts`
- [ ] T021 [US3] Implement Finance report and export controllers with per-report permission checks in `src/modules/finance/controllers/finance-report.controller.ts`

---

## Phase 6: User Story 4 - Correct a posted transaction by reversal (Priority: P2)

*Goal*: Implement atomic full-reversal correction model (`CorrectionLink`), requiring mandatory reason, linking original transaction to reversal transaction and optional replacement transaction, preventing reversal-of-reversal, reversal of pending/rejected records, and editing/deleting posted transactions (Test-First).

- [ ] T022a [US4] Create unit tests for atomic full reversal, mandatory reason, optional replacement link, anti-reversal-chain validation, and immutability in `src/modules/finance/tests/correction.spec.ts`
- [ ] T022b [US4] Implement Correction service (`CorrectionLink`) in `src/modules/finance/services/correction.service.ts`
- [ ] T023 [US4] Implement correction and reversal controller endpoints in `src/modules/finance/controllers/correction.controller.ts`

---

## Phase 7: User Story 5 - Audit, permissions, and privacy review (Priority: P2)

*Goal*: Implement time-limited read-only Auditor access, comprehensive append-only audit logging across all sensitive operations, server-side permission enforcement for all roles, and strict privacy minimisation (Test-First).

- [ ] T024a [P] [US5] Create authorization and permission tests for all roles (Principal, Accountant, Auditor time limit, Teacher/Student/Parent denial) in `src/modules/finance/tests/finance-permission.spec.ts`
- [ ] T024b [US5] Implement time-limited Auditor access middleware and validation checks in `src/modules/finance/guards/auditor-access.guard.ts`
- [ ] T025 [US5] Implement Audit and Export history query controllers in `src/modules/finance/controllers/finance-audit.controller.ts`
- [ ] T026 [US5] Implement end-to-end integration test suite covering quickstart validation scenarios in `src/modules/finance/tests/finance-e2e.spec.ts`

---

## Phase 8: Polish & Cross-Cutting Concerns

- [ ] T027 Perform security and permission matrix review against `contracts/finance-permissions.md` across all Finance endpoints
- [ ] T028 Validate OpenAPI specification (`contracts/finance.openapi.yaml`) and JSON Schemas (`contracts/finance-source-posting.schema.json`, `contracts/finance-source-reconciliation.schema.json`) against implementation controllers
- [ ] T029 Run full build, unit, and E2E test suite to verify success criteria (SC-001 through SC-020)

---

## Dependencies & Execution Order

```text
Phase 1 (Setup) ──> Phase 2 (Foundational) ──┬──> Phase 3 (US1: Manual Recording & Approval) ──┬──> Phase 6 (US4: Reversal Correction) ──┐
                                           ├──> Phase 4 (US2: Source Integration) ───────────┤                                         │
                                           └──> Phase 5 (US3: Reports & Exports) ────────────┴──> Phase 7 (US5: Audit & Permissions) ──┴──> Phase 8 (Polish)
```

## Parallel Execution Examples

- **Phase 3**: T009a/b and T010a/b can be developed in parallel.
- **Phase 4**: T015a/b (`Fees Ingestion`) and T016a/b (`Staff Ingestion`) can be developed in parallel.
- **Phase 5**: T019a/b (`Finance Report Service`) and T020a/b (`Export Generator Job`) can be developed in parallel.
- **Phase 7**: T024a/b (`Auditor Guard`) and T025 (`Audit & Export Controllers`) can be developed in parallel.
