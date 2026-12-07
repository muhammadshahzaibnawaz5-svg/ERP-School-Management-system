---
description: "TDD task list for Staff Records, Attendance and Leave"
---

# Tasks: Staff Records, Attendance and Leave

**Input**: Design documents from `/specs/016-staff-records-attendance-leave/`

**Requirements**: STF-01 (staff records and history); STF-03 (attendance and leave accept/reject)

**Scope**: Existing TypeScript/NestJS/Prisma/PostgreSQL/React modular monolith. Payroll, salary, payslips, leave balances, device attendance, notifications, and teacher-facing behavior are excluded.

## Dependency Graph

```text
Setup → Foundation → US1 staff/lifecycle → US2 attendance → US3 leave → US4 history review → Polish
```

## Phase 1: Setup

- [ ] T001 Create module directories under `apps/api/src/modules/staff-management/{domain,application,infrastructure,http,ports,contracts}` and web directories under `apps/web/src/features/staff-management/{records,attendance,leave,history,api,hooks,components}`.
- [ ] T002 [P] Create test directories under `tests/staff-management/{unit,integration,contract,authorization,confidentiality,concurrency,e2e,a11y,performance,operations}` and deterministic fixtures under `tests/staff-management/fixtures/`.
- [ ] T003 [P] Configure Vitest, Supertest, Testcontainers, Playwright, OpenAPI/JSON Schema validation, and feature test scripts in `package.json` for the quickstart suites.
- [ ] T004 [P] Generate validated TypeScript contract types in `apps/api/src/modules/staff-management/contracts/staff-contract-types.ts` from the three feature contracts.
- [ ] T005 [P] Add contract tests in `tests/staff-management/contract/staff-contract-schema.test.ts` for all routes/schemas, rejecting unknown fields and manual Approved Leave submissions (STF-01, STF-03).

## Phase 2: Foundational (Blocking Prerequisites)

- [ ] T006 Create `prisma/migrations/0016_staff_records_attendance_leave/migration.sql` for staff, number reservations, versions, employment, lifecycle, attendance, leave, decision/day snapshots, and idempotency tables (STF-01, STF-03).
- [ ] T007 [P] Map all feature entities and constraints in `apps/api/prisma/schema.prisma`, including staff-number uniqueness, employment-period non-overlap, one current attendance version, one effective decision, and idempotency uniqueness.
- [ ] T008 [P] Implement enums/value objects in `apps/api/src/modules/staff-management/domain/value-objects.ts`: DRAFT/ACTIVE/INACTIVE/ENDED; PRESENT/ABSENT/APPROVED_LEAVE; PENDING/ACCEPTED/REJECTED/WITHDRAWN; normalized identifiers, dates, and bounded private text.
- [ ] T009 [P] Implement capability/object-scope authorization in `apps/api/src/modules/staff-management/application/authorization/staff-authorization.service.ts` and `ports/authorization.port.ts`, including server-side re-checks, supervisor scope, self-decision denial, and no-existence leakage (STF-01, STF-03).
- [ ] T010 [P] Implement the ACD-04 calendar adapter in `apps/api/src/modules/staff-management/adapters/staff-work-calendar.adapter.ts` and `ports/calendar.port.ts`; fail closed with `calendar_unavailable`.
- [ ] T011 [P] Implement the Settings time-zone adapter in `apps/api/src/modules/staff-management/adapters/settings.adapter.ts` and `ports/settings.port.ts`; fail closed with `settings_unavailable`.
- [ ] T012 [P] Implement the shared audit adapter in `apps/api/src/modules/staff-management/adapters/audit.adapter.ts` and `ports/audit.port.ts`, validating the audit schema, omitting contacts/leave text/payroll, and rolling back on audit failure.
- [ ] T013 [P] Implement idempotency in `apps/api/src/modules/staff-management/application/idempotency/idempotency.service.ts` and `infrastructure/idempotency.repository.ts`; same key/payload replays, changed payload returns `409 idempotency_conflict`.
- [ ] T014 [P] Implement safe Problem Details and no-store behavior in `apps/api/src/modules/staff-management/http/problem-details.ts` and `http/no-store.interceptor.ts`.
- [ ] T015 Add failing foundation tests in `tests/staff-management/{authorization,confidentiality,integration}/foundation-boundaries.test.ts` for deny-by-default, atomic audit, idempotency, no-store, and dependency failures.
- [ ] T016 Wire `apps/api/src/modules/staff-management/staff-management.module.ts` and make T015 pass without introducing payroll or salary dependencies.

## Phase 3: User Story 1 - Staff Records and Employment History (P1 MVP)

**Goal**: Create/update staff records, preserve every field before/after value, enforce lifecycle/employment periods, and support re-employment (STF-01).

**Independent test**: Create one staff record, run Draft → Active → Inactive → Active → Ended → re-employment, then verify complete protected history, uniqueness, invalid-transition rejection, scope, and audit.

- [ ] T017 [P] [US1] Add domain tests in `tests/staff-management/unit/staff-record-domain.test.ts` for required fields, normalized staff numbers, allowed transitions, forbidden transitions, self-supervisor denial, and constraints: staff number/full name/designation required; contact fields max 500; statuses DRAFT/ACTIVE/INACTIVE/ENDED (STF-01 FR-001–FR-006).
- [ ] T018 [P] [US1] Add OpenAPI tests in `tests/staff-management/contract/staff-records.openapi.test.ts` for staff list/create/detail/update/lifecycle routes, If-Match, Idempotency-Key, Problem Details, and no-store (STF-01).
- [ ] T019 [P] [US1] Add integration tests in `tests/staff-management/integration/staff-record-lifecycle.test.ts` for full lifecycle, effective dates, reasons, non-overlap, re-employment, and atomic rollback (STF-01 FR-002–FR-007).
- [ ] T020 [P] [US1] Add concurrency tests in `tests/staff-management/concurrency/staff-record-concurrency.test.ts` for duplicate normalized numbers, historical-number reuse, stale versions, and concurrent transitions (STF-01 FR-005–FR-006).
- [ ] T021 [P] [US1] Add scope/privacy tests in `tests/staff-management/{authorization,confidentiality}/staff-record-scope.test.ts` for cross-school/department denial, current-field projection, and no salary/payroll/payslip fields (STF-01 FR-022–FR-031).
- [ ] T022 [P] [US1] Implement repositories in `apps/api/src/modules/staff-management/infrastructure/{staff-record,staff-number,employment-period}.repository.ts` for projections, permanent reservations, effective periods, and optimistic versions.
- [ ] T023 [P] [US1] Implement entities in `apps/api/src/modules/staff-management/domain/{staff-record,employment-period,lifecycle-transition}.ts` with full-field snapshots, allowed transitions, required reasons, non-overlap, and direct-supervisor validation.
- [ ] T024 [US1] Implement `apps/api/src/modules/staff-management/application/staff-records/create-staff.use-case.ts` to create Draft, reserve number, append version, audit, and commit atomically.
- [ ] T025 [US1] Implement `apps/api/src/modules/staff-management/application/staff-records/{update-staff,transition-staff-lifecycle}.use-case.ts` for every-field history including contacts, If-Match, reasons, backdated checks, and re-employment periods (STF-01 FR-002–FR-007).
- [ ] T026 [US1] Implement `apps/api/src/modules/staff-management/http/staff-records.controller.ts`, DTOs, presenters, and exact OpenAPI routes.
- [ ] T027 [US1] Implement `apps/web/src/features/staff-management/records/{staff-list-page,staff-detail-page,staff-form,lifecycle-dialog}.tsx` with accessible errors, effective-date/reason inputs, and no payroll controls.
- [ ] T028 [US1] Run T017–T021 failing-first then passing and publish evidence in `tests/staff-management/evidence/us1-staff-records.md` (STF-01 SC-001–SC-003, SC-010–SC-012).

## Phase 4: User Story 2 - Daily Staff Attendance and Corrections (P1)

**Goal**: Record one scoped daily Present/Absent result, preserve corrections, and reserve Approved Leave for accepted leave decisions (STF-03).

**Independent test**: Record valid attendance, reject manual Approved Leave/future/holiday/ended staff, correct concurrently, and verify one current version plus immutable history.

- [ ] T029 [P] [US2] Add domain tests in `tests/staff-management/unit/attendance-domain.test.ts` for statuses, manual-status restriction, workday/future/employment validation, one-current-version, and mandatory correction reason (STF-03 FR-008–FR-013).
- [ ] T030 [P] [US2] Add OpenAPI tests in `tests/staff-management/contract/attendance.openapi.test.ts` for list/record/correct/history routes and manual Approved Leave rejection.
- [ ] T031 [P] [US2] Add integration tests in `tests/staff-management/integration/attendance-recording.test.ts` for administrator/supervisor scope, invalid dates, exact status, audit, no partial state, and minimal projection (STF-03 FR-008–FR-013, FR-022–FR-031).
- [ ] T032 [P] [US2] Add concurrency tests in `tests/staff-management/concurrency/attendance-concurrency.test.ts` for duplicate same-date writes, competing corrections, and audit rollback (STF-03 FR-010–FR-013).
- [ ] T033 [P] [US2] Add authorization/privacy tests in `tests/staff-management/{authorization,confidentiality}/attendance-scope.test.ts` for attendance admins, assigned supervisors, unassigned supervisors, cross-school denial, and no contacts/leave reasons/salary fields.
- [ ] T034 [P] [US2] Implement `apps/api/src/modules/staff-management/infrastructure/attendance.repository.ts` for current pointers and immutable version chains with unique staff/date/version constraints.
- [ ] T035 [P] [US2] Implement `apps/api/src/modules/staff-management/domain/attendance.ts` for manual Present/Absent, system-derived Approved Leave, supersession, and internal CLEAR history.
- [ ] T036 [US2] Implement `apps/api/src/modules/staff-management/application/attendance/{record-attendance,correct-attendance,list-attendance}.use-case.ts` with deterministic locks, calendar/settings, scope, expected versions, audit, and atomicity.
- [ ] T037 [US2] Implement `apps/api/src/modules/staff-management/http/attendance.controller.ts` and presenters for list/record/correction/history routes.
- [ ] T038 [US2] Implement `apps/web/src/features/staff-management/attendance/{attendance-list-page,attendance-correction-dialog,attendance-history-panel}.tsx` with Present/Absent controls only and accessible conflict states.
- [ ] T039 [US2] Run T029–T033 failing-first then passing and publish evidence in `tests/staff-management/evidence/us2-attendance.md` (STF-03 SC-004–SC-005, SC-008–SC-011).

## Phase 5: User Story 3 - Leave Submission and Decision (P1)

**Goal**: Submit/withdraw own leave, one-stage accept/reject within scope, require rejection reasons, atomically derive Approved Leave, and support superseding decision corrections (STF-03).

**Independent test**: Submit valid/invalid requests, withdraw Pending, decide as supervisor/admin, verify conflicts, reasons, atomic attendance, privacy, audit, and correction chains.

- [ ] T040 [P] [US3] Add domain tests in `tests/staff-management/unit/leave-domain.test.ts` for PENDING/ACCEPTED/REJECTED/WITHDRAWN, active employment/date range, scheduled workday, rejection reason, optional approval note, self-decision, and correction rules.
- [ ] T041 [P] [US3] Add OpenAPI tests in `tests/staff-management/contract/leave.openapi.test.ts` for own submission/list/withdrawal, queue, decision, history, and correction routes with idempotency/version requirements.
- [ ] T042 [P] [US3] Add integration tests in `tests/staff-management/integration/leave-workflow.test.ts` for submission, own-only privacy, withdrawal, supervisor/admin decision, reason visibility, accepted-day snapshots, and no Approved Leave for rejected/withdrawn requests (STF-03 FR-014–FR-021).
- [ ] T043 [P] [US3] Add concurrency/atomicity tests in `tests/staff-management/concurrency/leave-decision-concurrency.test.ts` for competing decisions, Present/leave and leave/leave overlaps, multi-day rollback, attendance race, and audit rollback.
- [ ] T044 [P] [US3] Add scope/privacy tests in `tests/staff-management/{authorization,confidentiality}/leave-scope.test.ts` for requester, supervisor, staff-admin, self-decision denial, rejection-reason visibility, and no contact/salary/payroll/payslip data.
- [ ] T045 [P] [US3] Add decision-correction tests in `tests/staff-management/integration/leave-decision-correction.test.ts` for Accepted→Rejected restoration/CLEAR, Rejected→Accepted revalidation, same-outcome note correction, immutable prior decisions, and mandatory correction reason.
- [ ] T046 [P] [US3] Implement `apps/api/src/modules/staff-management/infrastructure/leave.repository.ts` for requests, decision chains, accepted-day snapshots, current decision pointers, and uniqueness/version constraints.
- [ ] T047 [P] [US3] Implement domain entities in `apps/api/src/modules/staff-management/domain/{leave-request,leave-decision,leave-request-day}.ts` for state machines, private reason bounds, workday snapshots, rejection reasons, and correction semantics.
- [ ] T048 [US3] Implement `apps/api/src/modules/staff-management/application/leave/{submit-leave,withdraw-leave}.use-case.ts` for trusted self identity, active employment, calendar validation, idempotency, privacy, and audit.
- [ ] T049 [US3] Implement `apps/api/src/modules/staff-management/application/leave/decide-leave.use-case.ts` for one-stage supervisor/admin decision, scope/self checks, reason rules, conflict re-checks, sorted staff-date locks, day snapshots, Approved Leave versions, and all-or-nothing commit (STF-03 FR-016–FR-021).
- [ ] T050 [US3] Implement `apps/api/src/modules/staff-management/application/leave/correct-leave-decision.use-case.ts` for superseding decisions, correction reason, Accepted→Rejected restoration/CLEAR, Rejected→Accepted revalidation, and immutable evidence.
- [ ] T051 [US3] Implement `apps/api/src/modules/staff-management/http/leave.controller.ts` and presenters for own leave, queue, decisions, history, and corrections.
- [ ] T052 [US3] Implement `apps/web/src/features/staff-management/leave/{own-leave-page,leave-request-form,decision-queue-page,decision-dialog,decision-history-panel}.tsx` with private reasons, rejection validation, approval notes, conflict states, and accessible controls.
- [ ] T053 [US3] Run T040–T045 failing-first then passing and publish evidence in `tests/staff-management/evidence/us3-leave.md` (STF-03 SC-006–SC-011).

## Phase 6: User Story 4 - Review Staff, Attendance, Leave, and Audit History (P2)

**Goal**: Reconstruct current/prior state with permission-scoped projections and audited history reads (STF-01, STF-03).

**Independent test**: Seed US1–US3, read each history as ordinary/sensitive/leave/audit reviewers, and verify chronology, privacy, denial, pagination, and read-audit evidence.

- [ ] T054 [P] [US4] Add contract tests in `tests/staff-management/contract/history.openapi.test.ts` for staff, attendance, leave-decision, and audit history schemas, pagination, no-store, and field projections.
- [ ] T055 [P] [US4] Add integration tests in `tests/staff-management/integration/history-review.test.ts` for staff field/lifecycle, attendance correction, leave decision/day, and audit-reference reconstruction.
- [ ] T056 [P] [US4] Add authorization/privacy tests in `tests/staff-management/{authorization,confidentiality}/history-projection.test.ts` for ordinary vs sensitive contacts, leave-reason visibility, requester own-only, audit scope, and identifier probing.
- [ ] T057 [P] [US4] Add read-audit tests in `tests/staff-management/integration/history-audit-read.test.ts` proving each protected history/audit read appends one safe access event.
- [ ] T058 [P] [US4] Implement `apps/api/src/modules/staff-management/application/history/{staff-history,attendance-history,leave-history,audit-history}.use-case.ts` with chronological pagination, projections, reconstruction, and read-audit.
- [ ] T059 [US4] Implement `apps/api/src/modules/staff-management/http/history.controller.ts` and presenters with separate permissions for ordinary/sensitive staff, attendance, leave, and audit history.
- [ ] T060 [US4] Implement `apps/web/src/features/staff-management/history/{staff-history-page,attendance-history-page,leave-history-page,audit-history-page}.tsx` with sensitive gating, chronology, correction links, safe denied/empty states, and keyboard/screen-reader semantics.
- [ ] T061 [US4] Run T054–T057 failing-first then passing and publish evidence in `tests/staff-management/evidence/us4-history.md` (STF-01 SC-002, SC-010–SC-012; STF-03 SC-005, SC-007, SC-011).

## Phase 7: Polish and Cross-Cutting Concerns

- [ ] T062 [P] Add complete journey coverage in `tests/staff-management/e2e/staff-management-critical-journeys.spec.ts` for quickstart Scenarios 1, 3–11, and 16 (STF-01, STF-03).
- [ ] T063 [P] Add accessibility/responsive tests in `tests/staff-management/a11y/staff-management-accessibility.spec.ts` for forms, queues, corrections, history, loading/errors, focus, labels, non-color status, 200% text, and 400% reflow (FR-031–FR-032, SC-014).
- [ ] T064 [P] Add scale tests in `tests/staff-management/performance/staff-management-scale.test.ts` for 10,000 staff, approximately 2.6 million attendance rows, month views, history pagination, command p95 <= 800 ms, and 95% view usability <= 3 seconds (SC-013).
- [ ] T065 [P] Add backup/restore and retention rehearsal in `tests/staff-management/operations/staff-management-recovery.test.ts` for current/version consistency, reservations, period non-overlap, attendance/decision links, audit references, and approved RPO/RTO/retention evidence (Constitution IX).
- [ ] T066 [P] Add scope regression in `tests/staff-management/contract/staff-management-payroll-exclusion.test.ts` asserting no salary, payroll, allowance, deduction, payslip, leave-balance, device, notification, or teacher-specific endpoint/field/table/permission.
- [ ] T067 Publish STF-01/STF-03 traceability in `tests/staff-management/evidence/release-traceability.md`, mapping requirements → FR/SC → task IDs → test evidence and failed-first TDD proof.
- [ ] T068 [P] Document operator procedures and explicit payroll exclusions in `docs/staff-management.md`, linking the plan, data model, quickstart, permissions, and contracts.
- [ ] T069 Run lint, type-check, migration verification, all test suites, quickstart validation, and record results in `tests/staff-management/evidence/final-verification.md`.

## Dependencies and Execution Order

- Setup T001–T005 → Foundation T006–T016.
- US1 T017–T028 is the MVP.
- US2 T029–T039 depends on US1.
- US3 T040–T053 depends on US1 and US2.
- US4 T054–T061 depends on US1–US3.
- Polish T062–T069 follows desired stories.
- Within each story: tests first and failing; then domain/repository; use cases; HTTP/UI; passing evidence.

## Parallel Opportunities

- After schema setup, T008–T014 can run in parallel.
- T017–T021, T029–T033, T040–T045, and T054–T057 are parallel failing-test batches.
- Repository/domain pairs T022/T023, T034/T035, and T046/T047 can run in parallel.
- T062–T068 are largely parallel after dependencies.

## Implementation Strategy

### MVP

Complete T001–T016, then T017–T028. Validate staff creation, full field history including contacts, lifecycle, employment periods, re-employment, permissions, privacy, and audit before adding attendance.

### Incremental delivery

Foundation → US1 → US2 → US3 → US4 → cross-cutting verification.

## Format Validation

All 69 tasks use `- [ ] T###`; story tasks carry exactly one `[USn]`; [P] marks independent work; every task contains an exact repository path; tests precede implementation; all tasks trace to STF-01, STF-03, or a constitution quality gate.

