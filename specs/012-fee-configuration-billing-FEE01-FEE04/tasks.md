# Tasks: Fee Configuration and Billing

**Input**: Design documents from `/specs/012-fee-configuration-billing/`
**Prerequisites**: plan.md (required), spec.md (required), research.md, data-model.md, contracts/, quickstart.md

**Tests**: REQUIRED (TDD requested). Write each test task first, confirm it fails for the expected reason, then implement the minimum code to pass. Do not skip red-green-refactor.

**Organization**: Tasks are grouped by user story to enable independent implementation and testing of each story.

## Format: `[ID] [P?] [Story] Description`

- **[P]**: Can run in parallel (different files, no dependencies on incomplete tasks)
- **[Story]**: User story label (`[US1]`..`[US4]`) for story-phase tasks only
- Every task includes an exact file path

## Phase 1: Setup (Shared Infrastructure)

**Purpose**: Create fee-billing module skeleton and test harness per implementation plan.

- [ ] T001 Create fee-billing module and feature skeletons per plan in apps/api/src/modules/fee-billing/ (domain/application/infrastructure/http), apps/web/src/features/fee-billing/ (pages/components/api/hooks/types), packages/contracts/src/fee-billing/, and tests/unit/fee-billing/, tests/integration/fee-billing/, tests/contract/fee-billing/, tests/e2e/fee-billing/
- [ ] T002 [P] Add fee-billing API/web/contracts workspace wiring and exports in apps/api/src/modules/fee-billing/index.ts, apps/web/src/features/fee-billing/index.ts, packages/contracts/src/fee-billing/index.ts, and package.json
- [ ] T003 [P] Add fee-billing test fixtures and builders for sessions/classes/students/roles in tests/fixtures/fee-billing/index.ts

---

## Phase 2: Foundational (Blocking Prerequisites)

**Purpose**: Core data, authz, audit, and shared domain primitives that block all user stories.

**⚠️ CRITICAL**: No user story work can begin until this phase is complete.

- [ ] T004 Create Prisma migration `0012_fee_configuration_billing` with enums/tables/constraints/indexes from data-model.md in prisma/migrations/0012_fee_configuration_billing/migration.sql
- [ ] T005 [P] Define Prisma schema models for FeeType, FeeTypeAmountVersion, ClassFeeAssignment, StudentFeeRecord, StudentFeeRecordLine, BillingRun, Challan, ChallanLine, ChallanSequence, FeeBillingAuditEvent in prisma/schema.prisma
- [ ] T006 [P] Implement append-only FeeBillingAuditEvent writer and audit action constants (actor, timestamp, action, reason, before/after, linkage) in apps/api/src/modules/fee-billing/infrastructure/fee-billing-audit.writer.ts
- [ ] T007 [P] Implement fee-billing authorization guard and permission-code mapping (fee.types.manage/view, fee.assignments.manage/view, fee.records.view/generate, fee.billing.generate, fee.challan.void_reissue, fee.challans.view) in apps/api/src/modules/fee-billing/http/fee-billing-auth.guard.ts
- [ ] T008 [P] Implement shared domain primitives (money/currency decimal `^\d+\.\d{2}$`, frequency enum MONTHLY/QUARTERLY/ANNUALLY/ONE_TIME, billing period key builder, normalized name helper) in apps/api/src/modules/fee-billing/domain/fee-billing.value-objects.ts
- [ ] T009 Implement immutability DB guards/triggers for issued StudentFeeRecord/StudentFeeRecordLine financial columns, Challan issued/void rows (only allowed void-linkage metadata transition ISSUED->VOID), and append-only FeeBillingAuditEvent in prisma/migrations/0012_fee_configuration_billing/migration.sql (depends on T004; same file, do not run in parallel)
- [ ] T010 [P] Add contract-test harness loading OpenAPI/JSON-schema docs from specs/012-fee-configuration-billing/contracts/ in tests/contract/fee-billing/contract-harness.ts
- [ ] T011 Add integration test harness with Testcontainers PostgreSQL, migration runner, and role fixtures in tests/integration/fee-billing/test-harness.ts
- [ ] T012 [P] Add DB immutability integration test proving UPDATE/DELETE is rejected for issued challans/challan lines/issued fee record lines and audit events in tests/integration/fee-billing/immutability-db-guards.int.spec.ts (depends on T009/T011)

**Checkpoint**: Foundation ready - user story implementation can begin (US1 first; US2-US4 follow dependency order).

---

## Phase 3: User Story 1 - Fee Configuration Management (Priority: P1) 🎯 MVP

**Goal**: Fee Administrator can create/update/deactivate fee types and add effective-dated amount versions (FEE-01).

**Independent Test**: Create/list/update/deactivate a fee type and add a future amount version; verify uniqueness per session, inactive assignment blocking signal, and audit entries without implementing class assignment/billing flows.

### Tests for User Story 1 (write first, must fail) ⚠️

- [ ] T013 [P] [US1] Contract tests for GET/POST/PATCH /fee-types and POST /fee-types/{feeTypeId}/amount-versions per specs/012-fee-configuration-billing/contracts/fee-types.openapi.yaml in tests/contract/fee-billing/fee-types.contract.spec.ts
- [ ] T014 [P] [US1] Integration test for fee type uniqueness per academic session (normalized name) and duplicate 409 with no partial row in tests/integration/fee-billing/fee-type-uniqueness.int.spec.ts
- [ ] T015 [P] [US1] Integration test for effective-dated amount versioning (future effectiveFrom keeps historical version, resolves current amount) in tests/integration/fee-billing/fee-type-amount-versioning.int.spec.ts
- [ ] T016 [P] [US1] Integration test for fee-type authorization (Fee Admin allowed; Billing Clerk/no-access denied server-side) and audit events in tests/integration/fee-billing/fee-type-auth-audit.int.spec.ts

### Implementation for User Story 1

- [ ] T017 [P] [US1] Implement FeeType domain entity/rules (name required max 120, description max 500, frequency required enum, status ACTIVE/INACTIVE, session-scoped) in apps/api/src/modules/fee-billing/domain/fee-type.entity.ts
- [ ] T018 [P] [US1] Implement FeeTypeAmountVersion domain rules (amount decimal >= 0.00, effectiveFrom required date, no historical rewrite, close previous open version) in apps/api/src/modules/fee-billing/domain/fee-type-amount-version.entity.ts
- [ ] T019 [US1] Implement Prisma FeeType repository with normalized-name uniqueness and version resolution queries in apps/api/src/modules/fee-billing/infrastructure/fee-type.repository.ts
- [ ] T020 [US1] Implement fee type use cases (create, list, get, update metadata/status, addAmountVersion) with audit emission (FEE-01, FR-001..FR-003, FR-017) in apps/api/src/modules/fee-billing/application/fee-type.service.ts
- [ ] T021 [US1] Implement fee type HTTP DTOs/validation and controller routes in apps/api/src/modules/fee-billing/http/fee-types.controller.ts
- [ ] T022 [US1] Implement fee type web API client and TanStack Query hooks in apps/web/src/features/fee-billing/api/fee-types.api.ts
- [ ] T023 [US1] Implement Fee Configuration page (list/create/edit/deactivate/add amount version, accessible form errors/focus) in apps/web/src/features/fee-billing/pages/FeeTypesPage.tsx

**Checkpoint**: US1 independently functional and testable (MVP for FEE-01).

---

## Phase 4: User Story 2 - Class Fee Assignment (Priority: P1)

**Goal**: Fee Administrator assigns fee types to classes per academic session with class-specific amounts and no duplicates/cross-session copy (FEE-02).

**Independent Test**: Assign active fee type to class with override amount; verify duplicate rejection, inactive-fee-type blocking, session scoping, and audit trail using existing US1 fee types.

### Tests for User Story 2 (write first, must fail) ⚠️

- [ ] T024 [P] [US2] Contract tests for GET/POST /class-fee-assignments and PATCH /class-fee-assignments/{assignmentId} per specs/012-fee-configuration-billing/contracts/class-fee-assignments.openapi.yaml in tests/contract/fee-billing/class-fee-assignments.contract.spec.ts
- [ ] T025 [P] [US2] Integration test for duplicate assignment prevention (same session+class+fee type => 409) and no cross-session auto-copy in tests/integration/fee-billing/class-fee-assignment-uniqueness.int.spec.ts
- [ ] T026 [P] [US2] Integration test for inactive fee type blocking and Fee Admin-only authorization/audit in tests/integration/fee-billing/class-fee-assignment-auth-audit.int.spec.ts

### Implementation for User Story 2

- [ ] T027 [P] [US2] Implement ClassFeeAssignment domain rules (same-session fee type required, amount decimal >= 0.00, ACTIVE/INACTIVE status, no duplicate) in apps/api/src/modules/fee-billing/domain/class-fee-assignment.entity.ts
- [ ] T028 [US2] Implement Prisma ClassFeeAssignment repository with session/class/fee-type uniqueness and filters in apps/api/src/modules/fee-billing/infrastructure/class-fee-assignment.repository.ts
- [ ] T029 [US2] Implement class fee assignment use cases (list, assign, update amount/status) with audit emission (FEE-02, FR-004..FR-006, FR-017) in apps/api/src/modules/fee-billing/application/class-fee-assignment.service.ts
- [ ] T030 [US2] Implement class fee assignment HTTP DTOs/validation and controller routes in apps/api/src/modules/fee-billing/http/class-fee-assignments.controller.ts
- [ ] T031 [US2] Implement class assignment web API client/hooks and assignment UI (session/class selectors, duplicate/error states) in apps/web/src/features/fee-billing/pages/ClassFeeAssignmentsPage.tsx

**Checkpoint**: US2 independently functional; US1+US2 deliver configurable class fee structure.

---

## Phase 5: User Story 3 - Student Fee Record Management (Priority: P1)

**Goal**: Generate immutable student fee records from class assignments on enrollment/transfer and mark withdrawals (FEE-03).

**Independent Test**: Trigger enrollment record generation for a class with assignments; verify snapped immutable lines, transfer superseding with proration, withdrawal status, and audit events.

### Tests for User Story 3 (write first, must fail) ⚠️

- [ ] T032 [P] [US3] Contract tests for GET/POST /student-fee-records and GET /student-fee-records/{recordId} per specs/012-fee-configuration-billing/contracts/student-fee-records.openapi.yaml in tests/contract/fee-billing/student-fee-records.contract.spec.ts
- [ ] T033 [P] [US3] Integration test for enrollment-triggered record generation snapping class-specific amounts/frequency/billing schedule in tests/integration/fee-billing/student-fee-record-generation.int.spec.ts
- [ ] T034 [P] [US3] Integration test proving issued fee record/line immutability (update/delete rejected at API and DB guard) in tests/integration/fee-billing/student-fee-record-immutability.int.spec.ts
- [ ] T035 [P] [US3] Integration test for transfer superseding with calendar-day proration and withdrawal no-further-billing state in tests/integration/fee-billing/student-fee-record-transfer-withdrawal.int.spec.ts

### Implementation for User Story 3

- [ ] T036 [P] [US3] Implement StudentFeeRecord/StudentFeeRecordLine domain rules (statuses ACTIVE/WITHDRAWN/SUPERSEDED, generation reasons, immutable financial fields, allowed metadata transitions only) in apps/api/src/modules/fee-billing/domain/student-fee-record.entity.ts
- [ ] T037 [P] [US3] Implement proration calculator (calendar days: `round_to_currency(period_amount * remaining_days / total_days_in_period)`) in apps/api/src/modules/fee-billing/domain/proration.service.ts
- [ ] T038 [US3] Implement Prisma StudentFeeRecord repository with line snapshots, supersede/withdraw transitions, and query filters in apps/api/src/modules/fee-billing/infrastructure/student-fee-record.repository.ts
- [ ] T039 [US3] Implement student lifecycle handlers for student.enrolled/student.class_transferred/student.withdrawn domain events in apps/api/src/modules/fee-billing/application/student-fee-record-events.handler.ts
- [ ] T040 [US3] Implement fee record generation/supersede/withdraw use cases with audit emission (FEE-03, FR-007..FR-010, FR-017) in apps/api/src/modules/fee-billing/application/student-fee-record.service.ts
- [ ] T041 [US3] Implement student fee record HTTP DTOs/validation and controller routes in apps/api/src/modules/fee-billing/http/student-fee-records.controller.ts
- [ ] T042 [US3] Implement student fee record list/detail UI (status, lines, proration/superseded indicators, read-only) in apps/web/src/features/fee-billing/pages/StudentFeeRecordsPage.tsx

**Checkpoint**: US3 independently functional; enrollment/transfer/withdrawal produce immutable auditable fee ledgers.

---

## Phase 6: User Story 4 - Billing and Challan Generation (Priority: P1)

**Goal**: Accountant/Billing Clerk generates one-frequency/one-period billing runs, issues unique immutable challans, and performs void-and-reissue corrections (FEE-04).

**Independent Test**: Run monthly billing for a class, verify challan numbers/content/immutability/duplicate skip; void-and-reissue a challan and confirm linkage/audit and no duplicate active challan.

### Tests for User Story 4 (write first, must fail) ⚠️

- [ ] T043 [P] [US4] Contract tests for POST/GET /billing-runs, GET /challans, GET /challans/{challanId}, POST /challans/{challanId}/void-reissue per specs/012-fee-configuration-billing/contracts/billing-challans.openapi.yaml in tests/contract/fee-billing/billing-challans.contract.spec.ts
- [ ] T044 [P] [US4] Integration test for billing run generation (one frequency+period, due date applied, eligible students only, challan number format `CHL-<AcademicYear>-<Sequential>`) in tests/integration/fee-billing/billing-run-generation.int.spec.ts
- [ ] T045 [P] [US4] Integration test proving withdrawn/superseded student fee records are ineligible for billing runs (skip reason WITHDRAWN_OR_SUPERSEDED_RECORD) in tests/integration/fee-billing/billing-eligibility-withdrawn.int.spec.ts
- [ ] T046 [P] [US4] Integration test proving inactive/deactivated fee types and inactive class assignments are excluded from billing generation (no new challan lines; skip/audit reason recorded) in tests/integration/fee-billing/billing-inactive-fee-exclusion.int.spec.ts
- [ ] T047 [P] [US4] Integration test for duplicate active challan prevention and concurrent billing-run race safety (same student/period/frequency/fee-line signature) in tests/integration/fee-billing/challan-duplicate-concurrency.int.spec.ts
- [ ] T048 [P] [US4] Integration test for billing-run idempotency replay (same idempotency key/scope/period/frequency/due date returns existing run result; no additional challans or issuance audit events) in tests/integration/fee-billing/billing-run-idempotency.int.spec.ts
- [ ] T049 [P] [US4] Integration test for challan immutability and atomic void-and-reissue (reason required, new number, original/replacement linkage, audit events) in tests/integration/fee-billing/challan-void-reissue.int.spec.ts
- [ ] T050 [P] [US4] Integration test for void-reissue validation (reject unknown feeTypeId, changed student/period/frequency context, missing reason, negative/invalid amount, and ensure total is server-recalculated) in tests/integration/fee-billing/challan-void-reissue-validation.int.spec.ts
- [ ] T051 [P] [US4] Integration test for frequency-to-period amount calculation (monthly/quarterly/annual/one-time, one-time once per session) in tests/integration/fee-billing/challan-frequency-calculation.int.spec.ts

### Implementation for User Story 4

- [ ] T052 [P] [US4] Implement BillingRun and Challan/ChallanLine domain rules (one frequency+one period, due date required, status transitions, void metadata required) in apps/api/src/modules/fee-billing/domain/challan.entity.ts
- [ ] T053 [P] [US4] Implement challan number sequence allocator using ChallanSequence transactional increment and format `CHL-<AcademicYear>-<Sequential>` in apps/api/src/modules/fee-billing/infrastructure/challan-number-sequence.repository.ts
- [ ] T054 [US4] Implement Prisma BillingRun/Challan repositories with active-duplicate unique key, billing-run idempotency-key lookup/unique-conflict handling, linkage fields, and query filters in apps/api/src/modules/fee-billing/infrastructure/challan.repository.ts
- [ ] T055 [US4] Implement billing run use case (idempotency-key lookup/record; exclude WITHDRAWN/SUPERSEDED records, withdrawn students, inactive fee types/assignments, and missing active fee records; amount calculation; duplicate skip; atomic chunked issuance; audit events) in apps/api/src/modules/fee-billing/application/billing-run.service.ts
- [ ] T056 [US4] Implement void-and-reissue use case (authorization, reason required, validate corrected lines as same-context fee-type subset, recalculate total server-side, atomic void+new challan+linkage+audit, no in-place edit) in apps/api/src/modules/fee-billing/application/void-reissue-challan.service.ts
- [ ] T057 [US4] Implement billing/challan HTTP DTOs/validation and controller routes in apps/api/src/modules/fee-billing/http/billing-challans.controller.ts
- [ ] T058 [US4] Implement billing run web UI (select session/frequency/period/scope, due date required, result summary with skips) in apps/web/src/features/fee-billing/pages/BillingRunPage.tsx
- [ ] T059 [US4] Implement challan list/detail/print view with void-and-reissue action (reason input) and immutable status display in apps/web/src/features/fee-billing/pages/ChallansPage.tsx

**Checkpoint**: US4 independently functional; billing generates immutable auditable challans with safe correction flow.

---

## Phase 7: Polish & Cross-Cutting Concerns

**Purpose**: End-to-end confidence, authorization/audit hardening, and quickstart validation across stories.

- [ ] T060 [P] Add end-to-end Playwright scenario for S1-S6 from specs/012-fee-configuration-billing/quickstart.md in tests/e2e/fee-billing/fee-billing.quickstart.spec.ts
- [ ] T061 [P] Add authorization matrix integration tests covering all FR-019 actions (create/update/deactivate/assign/generate/void/reissue/view) and deny-by-default in tests/integration/fee-billing/fee-billing-authorization-matrix.int.spec.ts
- [ ] T062 [P] Add audit-history integration test verifying append-only events for config, assignment, record generation, issuance, void, reissue with actor/timestamp/reason/linkage in tests/integration/fee-billing/fee-billing-audit-history.int.spec.ts
- [ ] T063 [P] Add performance smoke validation script for SC-002/SC-004 targets (bulk assignment and 500-student billing run) in tests/integration/fee-billing/fee-billing-performance.spec.ts
- [ ] T064 Run quickstart.md validation and record evidence (test outputs, audit samples, accessibility notes) in specs/012-fee-configuration-billing/quickstart.md

---

## Dependencies & Execution Order

### Phase Dependencies

- **Phase 1 (Setup)**: No dependencies.
- **Phase 2 (Foundational)**: Depends on Phase 1; blocks all user stories.
- **Phase 3 (US1)**: Depends on Phase 2; MVP.
- **Phase 4 (US2)**: Depends on US1 (fee types must exist).
- **Phase 5 (US3)**: Depends on US2 (class assignments must exist).
- **Phase 6 (US4)**: Depends on US3 (student fee records must exist).
- **Phase 7 (Polish)**: Depends on US1-US4 completion.

### User Story Dependency Graph

```text
US1 (FEE-01 Fee Configuration)
  -> US2 (FEE-02 Class Fee Assignment)
      -> US3 (FEE-03 Student Fee Records)
          -> US4 (FEE-04 Billing & Challans)

Cross-cutting: FR-017 Audit + FR-019 Authorization apply in every story phase.
```

### Within Each User Story

- Tests FIRST (write, run, confirm fail).
- Domain/model rules before repositories/services.
- Services before controllers/UI.
- Audit and authorization assertions included in story tests.
- Story checkpoint passes before next story.

### Parallel Opportunities

- Setup: T002, T003 parallel after T001.
- Foundational: T005-T008 and T010 parallel after T004 starts; T009 sequential after T004; T011 after T004/T005; T012 after T009/T011.
- US1: T013-T016 parallel; T017-T018 parallel; T022 parallel after T021 contract stabilizes.
- US2: T024-T026 parallel; T027 parallel with tests.
- US3: T032-T035 parallel; T036-T037 parallel.
- US4: T043-T051 parallel (test files independent); T052-T053 parallel after contracts stabilize.
- Polish: T060-T063 parallel.

## Parallel Example: User Story 4

```text
Run tests in parallel (different files):
T043 tests/contract/fee-billing/billing-challans.contract.spec.ts
T044 tests/integration/fee-billing/billing-run-generation.int.spec.ts
T045 tests/integration/fee-billing/billing-eligibility-withdrawn.int.spec.ts
T046 tests/integration/fee-billing/billing-inactive-fee-exclusion.int.spec.ts
T047 tests/integration/fee-billing/challan-duplicate-concurrency.int.spec.ts
T048 tests/integration/fee-billing/billing-run-idempotency.int.spec.ts
T049 tests/integration/fee-billing/challan-void-reissue.int.spec.ts
T050 tests/integration/fee-billing/challan-void-reissue-validation.int.spec.ts
T051 tests/integration/fee-billing/challan-frequency-calculation.int.spec.ts

Run domain primitives in parallel:
T052 apps/api/src/modules/fee-billing/domain/challan.entity.ts
T053 apps/api/src/modules/fee-billing/infrastructure/challan-number-sequence.repository.ts
```

## Implementation Strategy

### MVP First (User Story 1)

1. Complete Phase 1 and Phase 2.
2. Complete Phase 3 (US1) with TDD.
3. Validate US1 independently (FEE-01 acceptance scenarios + audit/auth).
4. Demo/deploy fee configuration slice.

### Incremental Delivery

1. Setup + Foundational -> foundation ready.
2. US1 (FEE-01) -> validate.
3. US2 (FEE-02) -> validate class assignment.
4. US3 (FEE-03) -> validate immutable fee records.
5. US4 (FEE-04) -> validate billing/challans/void-reissue.
6. Polish -> run quickstart and evidence capture.

## Traceability

| Task Range | Requirements |
|---|---|
| T013-T023 | FEE-01, FR-001, FR-002, FR-003, FR-017, FR-018, FR-019 |
| T024-T031 | FEE-02, FR-004, FR-005, FR-006, FR-017, FR-018, FR-019 |
| T032-T042 | FEE-03, FR-007, FR-008, FR-009, FR-010, FR-017, FR-018, FR-019 |
| T043-T059 | FEE-04, FR-010 (billing exclusions), FR-011, FR-012, FR-013, FR-014, FR-015, FR-016, FR-017, FR-018, FR-019 |
| T004-T012, T060-T064 | Cross-cutting: FR-017 audit history, FR-019 authorization, SC-001..SC-010 validation |

## Notes

- [P] tasks use different files and have no incomplete dependency.
- [US#] labels map tasks to spec user stories for traceability.
- No collection/discount/receipt/reminder/gateway/accounting tasks included (out of scope).
- All issued fee records and challans are immutable; corrections use void-and-reissue only.
- Keep audit logs privacy-minimized (IDs/status/reason/linkage; no secrets or unnecessary PII).
