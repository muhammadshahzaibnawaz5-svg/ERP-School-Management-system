# Tasks: Salary and Payslips

**Input**: Design documents from `/specs/017-salary-payslips/`

**Prerequisites**: [plan.md](./plan.md), [spec.md](./spec.md), [research.md](./research.md), [data-model.md](./data-model.md), [contracts/](./contracts/), [quickstart.md](./quickstart.md)

**Tests**: Required. The feature specification and Constitution VIII mandate test-first verification, so every user story begins with failing tests.

**Organization**: Tasks are grouped by user story from `spec.md` so each story is independently implementable and testable.

## Format: `[ID] [P?] [Story] Description`

- **[P]**: Can run in parallel (different files, no dependency on an incomplete task)
- **[Story]**: User story label (US1–US6) for story-phase tasks only
- Every task names an exact repository path
- Requirement traceability is written as `(FR-xxx; SC-xxx)` using ids from `spec.md`

## Path Conventions

Per `plan.md`: `apps/api/src/modules/staff-salary/`, `apps/web/src/features/staff-salary/`, `packages/contracts/src/staff-salary/`, `prisma/migrations/0017_salary_payslips/`, and `tests/staff-salary/`.

## Traceability Overview

| Phase | Requirements | Success criteria |
|---|---|---|
| Setup | — | — |
| Foundational | FR-008, FR-050–FR-060 infrastructure | SC-015, SC-018 groundwork |
| US1 Configuration | FR-001–FR-008 | SC-001–SC-003, SC-014, SC-015 |
| US2 Calculation and approval | FR-009–FR-020 | SC-004–SC-008, SC-020, SC-022 |
| US3 Lists, release, payslips | FR-021–FR-030 | SC-009, SC-010, SC-021, SC-022 |
| US4 Email delivery | FR-031–FR-042 | SC-011–SC-013 |
| US5 Corrections | FR-043–FR-049 | SC-016, SC-017 |
| US6 History | FR-058–FR-060 | SC-015, SC-016 |
| Polish | FR-053, FR-061–FR-063 | SC-018, SC-019 |

---

## Phase 1: Setup (Shared Infrastructure)

**Purpose**: Create the module skeleton, test harness, and contract validation utilities the whole feature builds on.

- [ ] T001 Create the module, web, contracts, migration, and test directory tree exactly as named in `plan.md` (including `tests/staff-salary/{unit,integration,contract,authorization,confidentiality,concurrency,calculation,e2e,a11y,performance,operations}`) (plan "Target Source Layout")
- [ ] T002 Add `decimal.js` to `apps/api/package.json` and a lint restriction that forbids `number` arithmetic on salary fields in `apps/api/.eslintrc.cjs` (research §4; FR-010, FR-016)
- [ ] T003 [P] Configure Vitest projects and serialized concurrency execution (30 s integration timeout) in `apps/api/vitest.config.ts` (plan "Testing"; Constitution VIII)
- [ ] T004 [P] Configure Playwright Chromium projects for 320×568, 360×640, 768×1024, 1024×800, 1280×900, axe integration, and trace capture in `apps/web/playwright.config.ts` (FR-061; SC-018)
- [ ] T005 [P] Create the externalized English resource skeleton for configuration, run states, flags, delivery statuses, and accessibility labels in `apps/web/src/features/staff-salary/i18n/staff-salary.en.json` (FR-062; Constitution X)
- [ ] T006 [P] Implement OpenAPI 3.0.3 and JSON Schema 2020-12 validation helpers plus PKR decimal-string assertions in `tests/staff-salary/contract/contract-test-utils.ts` (plan "Contracts"; SC-005)
- [ ] T007 [P] Define the fourteen capability constants and their TypeScript union in `packages/contracts/src/staff-salary/permissions.ts` (FR-050; contracts/salary-permissions.md)
- [ ] T008 Create the Prisma schema section marker and forward-only migration file `prisma/migrations/0017_salary_payslips/migration.sql` (plan "Storage"; FR-009)

---

## Phase 2: Foundational (Blocking Prerequisites)

**Purpose**: Owned schema, immutable constraints, money/period primitives, authorization, idempotency, fail-closed upstream ports, and audit plumbing. No user story can start until this phase passes.

**⚠️ CRITICAL**: Complete this phase before any user-story work.

### Owned schema

- [ ] T009 Add `PayPeriod` and `SalaryRun` models with enums `SalaryRunState` in `apps/api/prisma/schema.prisma`: `PayPeriod` unique `(school_id, year, month)`, `year` 2000–2100, `month` 1–12, `starts_on <= ends_on`; `SalaryRun` unique `(school_id, pay_period_id)` and `latest_version_no >= 1`; no delete path (FR-009; data-model §1, §3)
- [ ] T010 Add `SalaryRunVersion`, `SalaryRunLine`, `SalaryRunLineSegment`, and `SalaryRunLineDeduction` models: unique `(salary_run_id, version_no)`; `decided_by <> prepared_by` for `APPROVED|ISSUED`; line unique `(run_version_id, staff_id)`; `total_deductions = absence_deduction + unpaid_leave_deduction`; deduction unique `(salary_run_line_id, charge_date)`; `covered_calendar_days >= 0`; `scheduled_working_days >= 1` (FR-010–FR-015; data-model §4–§7) in `apps/api/prisma/schema.prisma`
- [ ] T011 Add `SalaryConfiguration` model with `monthly_basic numeric(18,2) > 0`, `currency char(3)` fixed `PKR`, nullable `effective_to`, `change_reason` max 500, `created_by`, `created_at` (FR-002, FR-003; data-model §2) in `apps/api/prisma/schema.prisma`
- [ ] T012 Add `Payslip` and `PayslipContentSnapshot` models: payslip unique `(run_version_id, staff_id, version_no)` and partial unique `(run_version_id, staff_id) WHERE state = 'CURRENT'`; snapshot unique `(payslip_id)`, `schema_version = 'payslip-document/1'`, `content_sha256 char(64)`, `byte_size > 0` (FR-025, FR-026, FR-028; data-model §9–§10) in `apps/api/prisma/schema.prisma`
- [ ] T013 Add `PayslipDeliveryState`, `PayslipDeliveryJob`, and `DeliveryAttempt` models: state `attempt_count >= 0`, `auto_attempt_count BETWEEN 0 AND 3`; job partial unique `(payslip_id) WHERE state IN ('QUEUED','LEASED')` and `auto_attempts_made 0..3`; attempt unique `(payslip_id, attempt_no)`, `attempt_no >= 1`, attempt enums `AttemptTrigger`/`AttemptStatus` (FR-035–FR-037, FR-042; data-model §11–§13) in `apps/api/prisma/schema.prisma`
- [ ] T014 Add `CorrectionCase`, `ExportRecord`, and `SalaryRequest` models: one open case per source — partial unique `(source_version_id) WHERE status = 'OPEN'`; export `READY` requires file fields, `FAILED` requires `failure_code`; request unique `(school_id, actor_id, operation, idempotency_key)` (FR-043, FR-047; SC-021; data-model §8, §14–§15) in `apps/api/prisma/schema.prisma`
- [ ] T015 Write migration SQL for the exclusion constraint `EXCLUDE USING gist (school_id WITH =, staff_id WITH =, daterange(effective_from, effective_to, '[]') WITH &&)`, the one-current-payslip and one-open-correction partial indexes, and all check constraints in `prisma/migrations/0017_salary_payslips/migration.sql` (FR-005, FR-009, FR-043; SC-003)
- [ ] T016 Write migration SQL triggers `salary_configuration_close_once` (only `effective_to` may change, `NULL` to date once) and run/payslip immutability triggers that permit only release, supersession markers, and payslip state change in `prisma/migrations/0017_salary_payslips/migration.sql` (FR-004, FR-007, FR-043, FR-045; SC-002, SC-017)

### Calculation primitives

- [ ] T017 [P] Write failing unit tests for money parsing, `decimal.js` 20-digit arithmetic, HALF_UP 2-decimal rounding, and rejection of floats in `tests/staff-salary/unit/money.spec.ts` (FR-010, FR-013; SC-005)
- [ ] T018 Implement `apps/api/src/modules/staff-salary/domain/money.ts` with PKR decimal-string parsing/formatting, rounding stages, and a `Money` type that rejects binary floats (FR-003, FR-010; SC-005, SC-020)
- [ ] T019 [P] Write failing unit tests for proration, daily-rate rounding, per-kind deduction sums, and net rounding in `tests/staff-salary/unit/calculation-rules.spec.ts` (FR-010, FR-012, FR-013; SC-020)
- [ ] T020 Implement pure primitives in `apps/api/src/modules/staff-salary/domain/calculation-rules.ts`: segment contribution, prorated basic, daily rate, deduction sum, net pay, with the exact rounding stages from research §4 (FR-010–FR-013; SC-005)
- [ ] T021 [P] Write failing unit tests for school-time-zone pay-period derivation, month boundaries, and DST-safe month length in `tests/staff-salary/unit/pay-period.spec.ts` (FR-009; SC-020)
- [ ] T022 Implement `apps/api/src/modules/staff-salary/domain/pay-period.ts` deriving `(year, month, startsOn, endsOn)` from the Settings IANA zone and rejecting a missing zone (FR-009; FR-054)

### Cross-cutting infrastructure

- [ ] T023 [P] Write failing tests for `Idempotency-Key` replay, payload-hash conflict, and stale `expectedVersion` rejection in `tests/staff-salary/integration/idempotency.integration.spec.ts` (FR-055–FR-057; SC-012)
- [ ] T024 Implement the idempotency interceptor and repository in `apps/api/src/modules/staff-salary/application/idempotency.ts` and the expected-version helper in `apps/api/src/modules/staff-salary/application/expected-version.ts` returning `409 idempotency_conflict`/`409 stale_version` with no partial state (FR-055, FR-056)
- [ ] T025 [P] Write failing authorization tests for deny-by-default, object scope, existence-hiding denials, and denial audit in `tests/staff-salary/authorization/capability-guard.authorization.spec.ts` (FR-050–FR-052; SC-014)
- [ ] T026 Implement the capability guard, scope resolver, and `@RequiresCapability` decorator in `apps/api/src/modules/staff-salary/http/capability.guard.ts` and `apps/api/src/modules/staff-salary/application/scope-resolver.ts` (FR-050, FR-051)
- [ ] T027 [P] Write failing contract tests for the closed upstream read shapes (staff, employment, verified email, attendance, leave, calendar, leave classifications) in `tests/staff-salary/contract/payroll-sources.contract.spec.ts` against `contracts/payroll-sources.schema.json` (FR-011, FR-031; SC-005)
- [ ] T028 Implement the fail-closed upstream ports and adapters in `apps/api/src/modules/staff-salary/ports/{staff-directory,attendance-leave,leave-policy,work-calendar,settings}.port.ts` and `apps/api/src/modules/staff-salary/infrastructure/{staff-directory,attendance-leave,leave-policy,work-calendar,settings}.adapter.ts`; missing calendar, zone, attendance, or classification must surface as a flag or `503`, never a default (FR-014, FR-032; research §13–§14)
- [ ] T029 [P] Write failing tests asserting audit payloads exclude amounts, net pay, and recipient addresses while retaining actor, action, target, state change, and outcome in `tests/staff-salary/integration/audit-minimization.integration.spec.ts` (FR-053, FR-058, FR-059; SC-015)
- [ ] T030 Implement the transactional audit adapter in `apps/api/src/modules/staff-salary/infrastructure/audit.adapter.ts` writing validated `contracts/salary-audit-event.schema.json` events and failing the command with `503 audit_unavailable` (FR-056, FR-058; SC-015)
- [ ] T031 [P] Write failing tests for private file storage (no public URL, digest, time-bounded read) and deterministic PDF text rendering in `tests/staff-salary/integration/document-storage.integration.spec.ts` (FR-028, FR-030; SC-009)
- [ ] T032 Implement `apps/api/src/modules/staff-salary/ports/{document-renderer,file-store}.port.ts` and adapters in `apps/api/src/modules/staff-salary/infrastructure/{payslip-renderer.adapter.ts,private-file-store.adapter.ts}` using the shared document service and non-public storage (FR-026, FR-028; FR-063)
- [ ] T033 [P] Write failing tests for the email transport contract: one attachment, accepted/retryable/permanent outcomes, and no amount leakage in the message model in `tests/staff-salary/contract/email-transport.contract.spec.ts` (FR-034, FR-035; SC-013)
- [ ] T034 Implement `apps/api/src/modules/staff-salary/ports/email-transport.port.ts` and the stub plus SMTP adapters in `apps/api/src/modules/staff-salary/infrastructure/{email-transport.stub.ts,smtp-email-transport.adapter.ts}` with classified failures and provider acceptance as the only success (FR-031, FR-035, FR-036)
- [ ] T035 Add the validation seeder with the quickstart fixture matrix (P-FULL through P-FUTURE, S-STD through S-NEG, verified/unverified/shared emails, three leave classifications) in `apps/api/src/modules/staff-salary/infrastructure/staff-salary.seed.ts` (quickstart "Fixture Baseline"; SC-011, SC-020)
- [ ] T036 [P] Write failing tests for field projections and `Cache-Control: no-store` on every private response, including amount-free delivery and history views in `tests/staff-salary/confidentiality/projection.confidentiality.spec.ts` (FR-022, FR-039, FR-053; SC-014)
- [ ] T037 Implement projection allowlists in `apps/api/src/modules/staff-salary/http/presenters/projections.ts`, the `no-store` interceptor, and safe Problem Details mapping in `apps/api/src/modules/staff-salary/http/problem-details.filter.ts` (FR-053, FR-055, FR-062; SC-014)

**Checkpoint**: Schema, precision primitives, authorization, idempotency, ports, audit, storage, transport, projections, and fixtures are ready. User stories can start.

---

## Phase 3: User Story 1 — Configure a staff member's salary (Priority: P1) 🎯 MVP

**Goal**: An authorized configurator records effective-dated basic salaries, sees complete history, and cannot overwrite approved periods or create overlaps.

**Independent Test**: Create, change, and backdate a configuration; attempt overlap, invalid amount, and locked-period changes; verify current value, preserved history, and rejections with no partial rows.

### Tests (write first, confirm they fail)

- [ ] T038 [P] [US1] Write failing unit tests for effective-range arithmetic, overlap detection, amount bounds (positive, two decimals, ≤ bounds), and locked-period backdating in `tests/staff-salary/unit/salary-configuration.domain.spec.ts` (FR-001–FR-006; SC-002, SC-003)
- [ ] T039 [P] [US1] Write failing contract tests for `POST /staff-salary/configurations` and `GET /staff-salary/staff/{staffId}/configurations` against `contracts/salary-payslips.openapi.yaml`, including `400`/`403`/`409` bodies and no-store headers in `tests/staff-salary/contract/salary-configuration.contract.spec.ts` (FR-001, FR-003, FR-008; SC-003)
- [ ] T040 [P] [US1] Write failing integration tests for close-once range creation, concurrent overlapping insert rejection, history ordering, and trigger-level update/delete rejection in `tests/staff-salary/integration/salary-configuration.integration.spec.ts` (FR-004, FR-005, FR-007; SC-002, SC-003)
- [ ] T041 [P] [US1] Write failing authorization tests for configurator allow, salary viewer denial of configuration, outsider denial, and history without `staff.salary.view` in `tests/staff-salary/authorization/salary-configuration.authorization.spec.ts` (FR-022, FR-050–FR-052; SC-014)

### Implementation

- [ ] T042 [US1] Implement `apps/api/src/modules/staff-salary/domain/salary-configuration.ts` with effective range validation, overlap prevention, amount rules, and the backdated-change guard (FR-002–FR-006)
- [ ] T043 [US1] Implement `apps/api/src/modules/staff-salary/application/create-salary-configuration.ts` closing the open row at `new.effective_from − 1` in one transaction with audit (FR-003–FR-005, FR-058)
- [ ] T044 [US1] Implement `apps/api/src/modules/staff-salary/application/list-salary-configurations.ts` returning ordered ranges and gating amounts on `staff.salary.view` (FR-004, FR-008, FR-022)
- [ ] T045 [US1] Implement `apps/api/src/modules/staff-salary/infrastructure/prisma-salary-configuration.repository.ts` with the range lock, exclusion-violation mapping to `409`, and no update path for amount fields (FR-005, FR-007)
- [ ] T046 [US1] Define the Zod request schema in `apps/api/src/modules/staff-salary/http/dto/create-salary-configuration.dto.ts`: `staffId` uuid required, `monthlyBasic` PKR string `> 0` with at most two decimals, `effectiveFrom` ISO date required, `changeReason` optional max 500 (FR-001–FR-003, FR-054)
- [ ] T047 [US1] Implement `apps/api/src/modules/staff-salary/http/salary-configuration.controller.ts` and `apps/api/src/modules/staff-salary/http/presenters/salary-configuration.presenter.ts` for both operations with the required capabilities and allowlisted fields (FR-001, FR-008, FR-050)
- [ ] T048 [US1] Record `salary.configuration.create`, `salary.configuration.close`, and `salary.history.read` audit events with before/after effective ranges and no amounts in `apps/api/src/modules/staff-salary/application/salary-configuration-audit.ts` (FR-058, FR-059)
- [ ] T049 [P] [US1] Implement the typed client and query hooks in `apps/web/src/features/staff-salary/api/staff-salary.api.ts` and `apps/web/src/features/staff-salary/hooks/use-salary-configuration.ts` (FR-001, FR-021)
- [ ] T050 [P] [US1] Build the configuration form and history table with accessible labels, field-error association, and non-color status in `apps/web/src/features/staff-salary/configuration/{salary-configuration-form.tsx,salary-history-table.tsx,salary-configuration-page.tsx}` (FR-001, FR-004, FR-061)
- [ ] T051 [US1] Write the end-to-end configuration journey (create, valid change, overlap rejection, invalid amount, locked-period redirect) in `tests/staff-salary/e2e/salary-configuration.spec.ts` (FR-001–FR-006; SC-001–SC-003)

**Checkpoint**: Configuration is independently usable and testable; no run or payslip capability exists yet.

---

## Phase 4: User Story 2 — Calculate and review a salary run (Priority: P1)

**Goal**: A preparer creates one run per period, calculates lines from configuration and attendance, resolves flags, submits; a different approver approves or rejects.

**Independent Test**: Prepare and calculate a run with valid, incomplete, and erroneous staff data; submit, approve, and reject as different actors; verify totals, separation, freezing, conflicts, and audit.

### Tests (write first, confirm they fail)

- [ ] T052 [P] [US2] Write failing full-month calculation tests (basic-only earnings, absence and unpaid-leave deductions, paid leave and holidays at zero) in `tests/staff-salary/calculation/calculation-deductions.spec.ts` (FR-010, FR-012; SC-005, SC-020)
- [ ] T053 [P] [US2] Write failing proration tests for mid-month joiner, leaver, and salary change including HALF_UP reconciliation within PKR 0.01 in `tests/staff-salary/calculation/calculation-proration.spec.ts` (FR-013; SC-020)
- [ ] T054 [P] [US2] Write failing flag tests for no configuration, uncovered/ambiguous employment, missing attendance, unclassified leave, negative net, and out-of-bounds amount in `tests/staff-salary/calculation/calculation-flags.spec.ts` (FR-014, FR-016; SC-006)
- [ ] T055 [P] [US2] Write failing run-state unit tests for allowed transitions, self-approval denial, rejection reason, release gating, and immutability after approval in `tests/staff-salary/unit/run-state.spec.ts` (FR-015, FR-018–FR-020; SC-007)
- [ ] T056 [P] [US2] Write failing integration tests for single-run-per-period under concurrency, calculation totals reconciliation, frozen snapshot on approval, and reject-to-draft behavior in `tests/staff-salary/integration/run-lifecycle.integration.spec.ts` (FR-009, FR-015, FR-020; SC-004, SC-005)
- [ ] T057 [P] [US2] Write failing contract tests for run create/read/lines/calculate/submit/approve/reject against the OpenAPI contract, including `409` and `422 flaggedStaff` shapes in `tests/staff-salary/contract/salary-runs.contract.spec.ts` (FR-017–FR-023; SC-008)
- [ ] T058 [P] [US2] Write failing authorization tests for preparer vs approver vs outsider, prepare-without-salary-view amount redaction, and self-approval denial in `tests/staff-salary/authorization/salary-runs.authorization.spec.ts` (FR-019, FR-022, FR-050; SC-007, SC-014)
- [ ] T059 [P] [US2] Write failing concurrency tests for simultaneous run creation, double approval, and stale-version submission in `tests/staff-salary/concurrency/run-lifecycle.concurrency.spec.ts` (FR-020, FR-057; SC-007)

### Implementation

- [ ] T060 [US2] Implement `apps/api/src/modules/staff-salary/domain/chargeable-days.ts` building one chargeable entry per date with unpaid-leave precedence over absence (FR-012; SC-020)
- [ ] T061 [US2] Implement `apps/api/src/modules/staff-salary/domain/calculation.ts` computing coverage segments, prorated basic, per-date rates, deductions, net, totals, and flags with no tax/loan/bonus/overtime inputs (FR-010–FR-016)
- [ ] T062 [US2] Implement `apps/api/src/modules/staff-salary/domain/run-state.ts` as the only transition authority for `DRAFT → CALCULATED → SUBMITTED → APPROVED → ISSUED`, rejection, recalculation, and self-approval checks (FR-015, FR-018–FR-020)
- [ ] T063 [US2] Implement `apps/api/src/modules/staff-salary/application/create-run.ts` upserting the derived pay period and returning the existing run on repeat (`200`) instead of creating a second (FR-009; SC-004)
- [ ] T064 [US2] Implement `apps/api/src/modules/staff-salary/application/calculate-run.ts` performing bulk upstream reads, one line per in-scope staff member, persisted segments and chargeable days, and totals verification in one transaction (FR-010–FR-014; SC-005)
- [ ] T065 [US2] Implement `apps/api/src/modules/staff-salary/application/submit-run.ts` blocking on any line flag and recording submission actor/time (FR-014, FR-017, FR-018)
- [ ] T066 [US2] Implement `apps/api/src/modules/staff-salary/application/approve-run.ts` with `expectedVersion`, approver ≠ preparer, full validity re-check, snapshot freeze, and one-decision semantics (FR-018–FR-020; SC-007)
- [ ] T067 [US2] Implement `apps/api/src/modules/staff-salary/application/reject-run.ts` requiring a non-empty reason, returning the run to editable draft work, and preserving the recorded rejection (FR-018, FR-020)
- [ ] T068 [US2] Implement `apps/api/src/modules/staff-salary/infrastructure/prisma-run.repository.ts` with conditional state updates, line/segment/deduction writes, and totals recomputation guards (FR-056, FR-057)
- [ ] T069 [US2] Define run request/command DTOs and Problem Details flag payloads in `apps/api/src/modules/staff-salary/http/dto/{create-run.dto.ts,versioned-command.dto.ts,reject-run.dto.ts}` (FR-054, FR-055)
- [ ] T070 [US2] Implement `apps/api/src/modules/staff-salary/http/salary-runs.controller.ts` and `apps/api/src/modules/staff-salary/http/presenters/run.presenter.ts` for create, read, lines, calculate, submit, approve, and reject (FR-017–FR-023)
- [ ] T071 [US2] Record `payroll.run.create/calculate/submit/approve/reject` audit events with safe state changes and flag codes in `apps/api/src/modules/staff-salary/application/run-audit.ts` (FR-058, FR-059)
- [ ] T072 [P] [US2] Implement run queries and mutations in `apps/web/src/features/staff-salary/api/staff-salary.api.ts` and `apps/web/src/features/staff-salary/hooks/use-salary-run.ts` (FR-017, FR-021)
- [ ] T073 [P] [US2] Build the run workspace, line table, flag panel, and submit/approve/reject actions with keyboard and non-color status support in `apps/web/src/features/staff-salary/runs/{run-workspace-page.tsx,run-lines-table.tsx,run-flag-list.tsx,run-actions.tsx}` (FR-021, FR-061, FR-062)
- [ ] T074 [US2] Write the end-to-end run journey (create, calculate, flag block, submit, self-approval denial, approve, reject) in `tests/staff-salary/e2e/salary-run.spec.ts` (FR-017–FR-020; SC-006–SC-008)

**Checkpoint**: Calculation and approval are independently demonstrable; payslips still cannot exist.

---

## Phase 5: User Story 3 — Issue salary lists and PDF payslips (Priority: P1)

**Goal**: Release an approved run, view and export the salary list as PDF, and generate private PDF payslips that match the approved line exactly.

**Independent Test**: Release, open the list, export the PDF, generate payslips, and verify content equality, one current document, private storage, and denial before approval/release.

### Tests (write first, confirm they fail)

- [ ] T075 [P] [US3] Write failing unit tests mapping an approved line to the payslip render model, including proration, both deduction kinds, totals, notice, and version in `tests/staff-salary/unit/payslip-document.spec.ts` against `contracts/payslip-document.schema.json` (FR-026, FR-027; SC-009)
- [ ] T076 [P] [US3] Write failing integration tests for salary-list export parity (screen vs PDF totals within PKR 0.01), export record lifecycle, and PDF-only output in `tests/staff-salary/integration/salary-list-export.integration.spec.ts` (FR-021, FR-023; SC-021)
- [ ] T077 [P] [US3] Write failing integration tests for payslip generation idempotency, one current payslip, snapshot equality, supersession readiness, and private file storage in `tests/staff-salary/integration/payslip-generation.integration.spec.ts` (FR-024, FR-025, FR-028; SC-009)
- [ ] T078 [P] [US3] Write failing contract tests for the export, download, generate, and list-payslips endpoints, including `202`, `409` before approval, and `403` without export permission in `tests/staff-salary/contract/salary-lists-payslips.contract.spec.ts` (FR-021, FR-024; SC-021)
- [ ] T079 [P] [US3] Write failing authorization tests for release permission, export capability, payslip download scope, and recipient isolation in `tests/staff-salary/authorization/lists-payslips.authorization.spec.ts` (FR-022, FR-029, FR-050; SC-014)
- [ ] T080 [P] [US3] Write failing tests proving no payslip email can be enqueued before release (`APPROVED` only) in `tests/staff-salary/integration/release-gate.integration.spec.ts` (FR-018, FR-031; SC-022)

### Implementation

- [ ] T081 [US3] Implement `apps/api/src/modules/staff-salary/application/release-run.ts` as a separate capability-gated, audited `APPROVED → ISSUED` transition with `expectedVersion` (FR-018; SC-022)
- [ ] T082 [US3] Implement `apps/api/src/modules/staff-salary/domain/payslip-document.ts` building and validating the immutable render model with the contract's required fields and PKR strings (FR-026, FR-027)
- [ ] T083 [US3] Implement `apps/api/src/modules/staff-salary/application/export-salary-list.ts` enqueuing a `SALARY_LIST_PDF` export only for `APPROVED`/`ISSUED` versions with an `ExportRecord` (FR-021, FR-023; SC-021)
- [ ] T084 [US3] Implement `apps/api/src/modules/staff-salary/application/generate-payslips.ts` generating one snapshot and one PDF per included staff member, returning existing current payslips instead of duplicates (FR-024, FR-025)
- [ ] T085 [US3] Implement `apps/api/src/modules/staff-salary/infrastructure/prisma-payslip.repository.ts` with partial-unique conflict mapping and no update path except one-time supersession (FR-025, FR-043)
- [ ] T086 [US3] Implement `apps/api/src/modules/staff-salary/infrastructure/prisma-export.repository.ts` with `REQUESTED → GENERATING → READY|FAILED` transitions and digest storage (FR-021; SC-021)
- [ ] T087 [US3] Implement `apps/api/src/modules/staff-salary/jobs/payslip-generation.worker.ts` processing a 500-staff batch with progress, private storage writes, and per-staff failure isolation (FR-024, FR-028; SC-004)
- [ ] T088 [US3] Implement `apps/api/src/modules/staff-salary/jobs/salary-list-export.worker.ts` rendering the shared list query into a PDF with period, approval context, version, totals, and confidentiality notice (FR-021, FR-030; SC-021)
- [ ] T089 [US3] Implement the authorized download actions in `apps/api/src/modules/staff-salary/application/download-export.ts` and `apps/api/src/modules/staff-salary/application/download-payslip.ts` with time-bounded access and download audit (FR-028, FR-029, FR-058)
- [ ] T090 [US3] Implement `apps/api/src/modules/staff-salary/http/{salary-lists.controller.ts,payslips.controller.ts,own-payslips.controller.ts}` and presenters with `no-store` and amount-free delivery projections (FR-021, FR-024, FR-029)
- [ ] T091 [US3] Record `salary.list.export`, `payslip.generate`, `payslip.download`, and `payroll.run.release` audit events without file content or amounts in `apps/api/src/modules/staff-salary/application/payslip-audit.ts` (FR-058, FR-059)
- [ ] T092 [P] [US3] Implement list/export/payslip queries in `apps/web/src/features/staff-salary/api/staff-salary.api.ts` and hooks `apps/web/src/features/staff-salary/hooks/{use-salary-list.ts,use-payslips.ts}` (FR-021, FR-024)
- [ ] T093 [P] [US3] Build the salary-list page with export action and readiness states in `apps/web/src/features/staff-salary/lists/{salary-list-page.tsx,salary-list-export-button.tsx}` (FR-021; SC-021)
- [ ] T094 [P] [US3] Build the payslip list and in-app preview from the same render model in `apps/web/src/features/staff-salary/payslips/{payslip-list-page.tsx,payslip-preview.tsx}` (FR-026, FR-027)
- [ ] T095 [US3] Write the end-to-end release/list/export/payslip journey including denial before approval and before release in `tests/staff-salary/e2e/salary-list-payslip.spec.ts` (FR-021–FR-030; SC-009, SC-021, SC-022)
- [ ] T096 [US3] Add the accessibility suite for list, export states, and payslip preview at all supported viewports in `tests/staff-salary/a11y/salary-list-payslip.a11y.spec.ts` (FR-061, FR-062; SC-018)

**Checkpoint**: A released run produces a private PDF salary list and one current PDF payslip per staff member, with no email capability yet.

---

## Phase 6: User Story 4 — Deliver payslips by email and handle failures (Priority: P1)

**Goal**: Send each issued payslip as an attachment to the verified work email, track every attempt, retry three times inside 15 minutes, surface failures truthfully, and resend only deliberately.

**Independent Test**: Send to valid, missing, invalid, and failing addresses; observe retries and exhaustion; resend with a reason; prove recipient boundaries, no duplicate sends, and amount-free operator views.

### Tests (write first, confirm they fail)

- [ ] T097 [P] [US4] Write failing unit tests for the delivery policy: three automatic attempts, 15-minute window, increasing delay, window expiry, outcome classification, and no fourth attempt in `tests/staff-salary/unit/delivery-policy.spec.ts` (FR-036; SC-011)
- [ ] T098 [P] [US4] Write failing integration tests for enqueue (issued + current payslip + verified email), attempt records, lease reclaim after a crash, not-deliverable outcomes, delivery status counts, shared-address warning derived from duplicate normalized addresses, and failure immutability (payslip, run, and amounts unchanged and still downloadable) in `tests/staff-salary/integration/delivery.integration.spec.ts` (FR-031–FR-039; FR-038, FR-041)
- [ ] T099 [P] [US4] Write failing contract tests for send, resend, and delivery-status endpoints including duplicate suppression, required resend reason, and response schemas in `tests/staff-salary/contract/delivery.contract.spec.ts` (FR-033, FR-037, FR-039)
- [ ] T100 [P] [US4] Write failing confidentiality tests proving delivery responses, email subject/body, logs, and audit exclude amounts, payslip content, and addresses in audit in `tests/staff-salary/confidentiality/delivery.confidentiality.spec.ts` (FR-034, FR-053; SC-014)
- [ ] T101 [P] [US4] Write failing concurrency tests for duplicate send triggers, parallel workers, and retry-after-success producing exactly one email per payslip version in `tests/staff-salary/concurrency/delivery.concurrency.spec.ts` (FR-042; SC-012)
- [ ] T102 [P] [US4] Write failing integration tests for shared-address warning, two separate messages, and no combined documents in `tests/staff-salary/integration/shared-address.integration.spec.ts` (FR-041; SC-011)

### Implementation

- [ ] T103 [US4] Implement `apps/api/src/modules/staff-salary/domain/delivery-policy.ts` with attempt scheduling (`+0`, increasing delays), the 15-minute window, terminal `FAILED`, and retry-eligibility rules (FR-036, FR-037)
- [ ] T104 [US4] Implement `apps/api/src/modules/staff-salary/application/send-payslip.ts` enforcing `ISSUED`, current payslip, verified email, and idempotent enqueue with a unique active job (FR-031, FR-032, FR-042)
- [ ] T105 [US4] Implement `apps/api/src/modules/staff-salary/application/resend-payslip.ts` requiring `staff.payslip.deliver` plus a non-empty reason, resetting the automatic window, and auditing the resend (FR-037, FR-040)
- [ ] T106 [US4] Implement `apps/api/src/modules/staff-salary/application/read-delivery-status.ts` with paginated status counts, amount-free failure detail, and the shared-address warning derived by comparing normalized recipient addresses within the version without merging documents (FR-039, FR-041, FR-053)
- [ ] T107 [US4] Implement `apps/api/src/modules/staff-salary/infrastructure/prisma-delivery.repository.ts` with `SKIP LOCKED` claiming, lease expiry, attempt-number allocation, and unique-violation mapping (FR-035, FR-042; SC-012)
- [ ] T108 [US4] Implement `apps/api/src/modules/staff-salary/jobs/delivery-worker.ts` sending the attachment, recording each attempt, scheduling retries 2 and 3, expiring the window, and never reporting acceptance as delivery (FR-034–FR-036; SC-013)
- [ ] T109 [US4] Implement attachment assembly in `apps/api/src/modules/staff-salary/application/prepare-payslip-email.ts` with only the recipient's PDF, no amounts in subject, and a body limited to identity, period, notice, and sender contact (FR-034)
- [ ] T110 [US4] Implement `apps/api/src/modules/staff-salary/http/delivery.controller.ts` and `apps/api/src/modules/staff-salary/http/presenters/delivery.presenter.ts` for send, batch send, resend, and status (FR-033, FR-037, FR-039)
- [ ] T111 [US4] Record `payslip.delivery.enqueue/attempt/retry/resend/failed` audit events with attempt numbers and safe failure codes in `apps/api/src/modules/staff-salary/application/delivery-audit.ts` (FR-058, FR-059)
- [ ] T112 [US4] Emit structured delivery metrics and alerts (queue age beyond the window, failure spikes, retry exhaustion) in `apps/api/src/modules/staff-salary/jobs/delivery-metrics.ts` (FR-039; Constitution IX)
- [ ] T113 [P] [US4] Add delivery queries and mutations to `apps/web/src/features/staff-salary/api/staff-salary.api.ts` and `apps/web/src/features/staff-salary/hooks/use-delivery.ts` (FR-033, FR-039)
- [ ] T114 [P] [US4] Build the delivery status page, failure table, shared-address warning, and resend dialog with non-color status text and an audited reason field in `apps/web/src/features/staff-salary/delivery/{delivery-status-page.tsx,delivery-failure-table.tsx,resend-dialog.tsx}` (FR-037, FR-039, FR-041, FR-062)
- [ ] T115 [US4] Write the end-to-end delivery journey (send, retry visibility, failure, resend with reason, recipient access) in `tests/staff-salary/e2e/delivery-status.spec.ts` (FR-031–FR-042; SC-011–SC-013)

**Checkpoint**: Delivery is complete for delivered, retried, failed, and not-deliverable payslips, with no correction capability yet.

---

## Phase 7: User Story 5 — Correct an approved or issued salary result (Priority: P2)

**Goal**: Open a reasoned correction, produce a linked replacement run and payslip version, preserve all prior evidence, and deliver the corrected document through the same tracked flow.

**Independent Test**: Correct an issued payslip for a configuration error; verify the new linked version, retained prior values, re-approval, corrected delivery, and denial of unauthorized or reasonless corrections.

### Tests (write first, confirm they fail)

- [ ] T116 [P] [US5] Write failing unit tests for correction rules: reason required, only `APPROVED`/`ISSUED` sources, one open case per source, replacement version numbering, and prior-version supersession in `tests/staff-salary/unit/correction.spec.ts` (FR-043, FR-047; SC-017)
- [ ] T117 [P] [US5] Write failing integration tests for atomic correction (case, new version, links) and retained prior run, payslip, and attempt rows in `tests/staff-salary/integration/correction.integration.spec.ts` (FR-044–FR-048; SC-017)
- [ ] T118 [P] [US5] Write failing authorization tests for correction capability, reasonless denial, non-approved target, and unrelated auditor/salary viewer denial in `tests/staff-salary/authorization/correction.authorization.spec.ts` (FR-047, FR-050; SC-014)
- [ ] T119 [P] [US5] Write failing contract tests for `POST /staff-salary/runs/{runId}/corrections` and the correction fields on run versions in `tests/staff-salary/contract/correction.contract.spec.ts` (FR-043, FR-047)
- [ ] T120 [P] [US5] Write failing integration tests proving a superseded payslip was already emailed, cannot be recalled, and a corrected email is sent only after the replacement is approved and released in `tests/staff-salary/integration/corrected-delivery.integration.spec.ts` (FR-046; SC-017)

### Implementation

- [ ] T121 [US5] Implement `apps/api/src/modules/staff-salary/domain/correction.ts` with case eligibility, required reason, one-open-case rule, and version-link rules (FR-043, FR-047)
- [ ] T122 [US5] Implement `apps/api/src/modules/staff-salary/application/open-correction.ts` creating the case and a linked draft run version in one transaction with audit (FR-043, FR-044)
- [ ] T123 [US5] Implement supersession in `apps/api/src/modules/staff-salary/application/supersede-on-approval.ts`: set `superseded_by_version_id` once, mark prior payslips `SUPERSEDED`, keep bytes and attempts readable, close the correction case (FR-045, FR-048)
- [ ] T124 [US5] Implement new payslip version creation with `supersedes_payslip_id` and a correction snapshot in `apps/api/src/modules/staff-salary/application/generate-payslips.ts` (FR-044, FR-045)
- [ ] T125 [US5] Enforce corrected-delivery behavior in `apps/api/src/modules/staff-salary/application/resend-payslip.ts` and the delivery worker so a superseded payslip is never sent as current and the corrected run must be released first (FR-046, FR-032)
- [ ] T126 [US5] Implement `apps/api/src/modules/staff-salary/http/correction.controller.ts` and correction presenters with reason visibility limited to authorized history viewers (FR-047, FR-048)
- [ ] T127 [US5] Record `correction.open`, `correction.complete`, and `staff.recipient_email.change` audit events without private content in `apps/api/src/modules/staff-salary/application/correction-audit.ts` (FR-058, FR-060)
- [ ] T128 [P] [US5] Add correction mutations to `apps/web/src/features/staff-salary/api/staff-salary.api.ts` and `apps/web/src/features/staff-salary/hooks/use-correction.ts` (FR-043)
- [ ] T129 [P] [US5] Build the correction dialog (mandatory reason, superseded-link notice) and supersession markers in `apps/web/src/features/staff-salary/runs/{correction-dialog.tsx,supersession-notice.tsx}` (FR-045, FR-047, FR-062)
- [ ] T130 [US5] Write the end-to-end correction journey (deny reasonless, correct, re-approve, re-release, corrected email, prior version retained) in `tests/staff-salary/e2e/correction.spec.ts` (FR-043–FR-048; SC-016, SC-017)

**Checkpoint**: Corrections are fully traceable and never rewrite approved evidence.

---

## Phase 8: User Story 6 — Review salary, payslip, and delivery history (Priority: P2)

**Goal**: An authorized reviewer reconstructs configuration, calculation, approval, release, delivery, and correction chronologically without exposing amounts or addresses to unauthorized readers.

**Independent Test**: Perform each sensitive action, then reconstruct the case as an authorized reviewer and prove denials, amount gating, address exclusion, and audited access.

### Tests (write first, confirm they fail)

- [ ] T131 [P] [US6] Write failing integration tests reconstructing a full case chronologically (configuration → run versions → approval → release → attempts → correction) with every prior version addressable in `tests/staff-salary/integration/history.integration.spec.ts` (FR-049, FR-059; SC-016)
- [ ] T132 [P] [US6] Write failing tests proving amounts require `staff.salary.view`, recipient addresses are excluded from ordinary history, and every history read is audited in `tests/staff-salary/confidentiality/history.confidentiality.spec.ts` (FR-053, FR-058, FR-060; SC-014, SC-015)
- [ ] T133 [P] [US6] Write failing contract tests for `GET /staff-salary/history` including `amountsIncluded`, pagination, and `403` without history capability in `tests/staff-salary/contract/history.contract.spec.ts` (FR-049, FR-059)
- [ ] T134 [P] [US6] Write failing authorization tests for auditor allow, outsider denial, and audit-read self-auditing in `tests/staff-salary/authorization/history.authorization.spec.ts` (FR-050, FR-060; SC-014)

### Implementation

- [ ] T135 [US6] Implement `apps/api/src/modules/staff-salary/application/read-history.ts` composing version, delivery, and correction references with amount gating and cursor pagination (FR-049, FR-059)
- [ ] T136 [US6] Implement the history query in `apps/api/src/modules/staff-salary/infrastructure/history.query.ts` with indexes supporting the 3-second view at 1,000 staff × 24 periods (SC-019)
- [ ] T137 [US6] Implement `apps/api/src/modules/staff-salary/http/history.controller.ts` and `apps/api/src/modules/staff-salary/http/presenters/history.presenter.ts` with `amountsIncluded` and no-store (FR-053, FR-059)
- [ ] T138 [US6] Record `salary.history.read` and `salary.audit.read` events for every read, including denied attempts, in `apps/api/src/modules/staff-salary/application/history-audit.ts` (FR-058, FR-060; SC-015)
- [ ] T139 [P] [US6] Add history queries to `apps/web/src/features/staff-salary/api/staff-salary.api.ts` and `apps/web/src/features/staff-salary/hooks/use-salary-history.ts` (FR-049)
- [ ] T140 [P] [US6] Build the history timeline with version links, supersession markers, and amount gating in `apps/web/src/features/staff-salary/history/{salary-history-page.tsx,history-timeline.tsx}` (FR-049, FR-062)
- [ ] T141 [US6] Write the end-to-end reconstruction journey (under 5 minutes) and denial path in `tests/staff-salary/e2e/salary-history.spec.ts` (FR-049; SC-016)

**Checkpoint**: All six user stories are independently functional and reconstructable.

---

## Phase 9: Polish & Cross-Cutting Concerns

**Purpose**: Performance, recovery, accessibility, redaction, scope guard, and release evidence.

- [ ] T142 [P] Write the performance suite for 500-staff calculation under 60 seconds, list usability under 3 seconds, and 1,000 staff × 24 periods views under 3 seconds in `tests/staff-salary/performance/salary-payslips.performance.spec.ts` (SC-004, SC-019)
- [ ] T143 [P] Write the operations suite for worker lease reclaim, audit failure rollback, dependency `503`, backup/restore consistency, and private-file retention in `tests/staff-salary/operations/salary-payslips.operations.spec.ts` (FR-056, FR-057; Constitution IX)
- [ ] T144 [P] Write the accessibility sweep for run workspace, delivery status, and history including keyboard-only, 200% text, 400% reflow, and non-color status in `tests/staff-salary/a11y/salary-payslips.a11y.spec.ts` (FR-061, FR-062; SC-018)
- [ ] T145 [P] Write the redaction test scanning application logs, error bodies, notification subjects, and file names for amounts, addresses, and payslip content in `tests/staff-salary/confidentiality/log-redaction.confidentiality.spec.ts` (FR-053; SC-014)
- [ ] T146 Write the scope-exclusion scan asserting no tax, statutory, loan, advance, bonus, overtime, arrears, benefit, gratuity, bank transfer, IBAN, cheque, Finance posting, Excel/CSV salary export, or pay-period administration surface in `tests/staff-salary/integration/scope-exclusions.integration.spec.ts` (FR-002, FR-016; Exclusions)
- [ ] T147 Verify payslip PDF text extraction covers every required element and that no page is image-only in `tests/staff-salary/integration/payslip-pdf-content.integration.spec.ts` (FR-026, FR-030, FR-063; SC-009)
- [ ] T148 Add operational alert rules and runbook notes for delivery queue age, retry exhaustion, audit failures, and dependency outages in `docs/staff-salary-operations.md` (FR-039; Constitution IX)
- [ ] T149 Document the module responsibility, permission model, failure behavior, and provider boundary in `docs/staff-salary-module.md` (Constitution "Engineering and Operational Constraints")
- [ ] T150 Run the full quickstart validation matrix and record FR/SC evidence in `specs/017-salary-payslips/quickstart.md` notes (quickstart "Exit Criteria"; all SC)
- [ ] T151 Re-check all contracts against implementation and regenerate typed clients in `packages/contracts/src/staff-salary/` (plan "Contracts"; SC-005)
- [ ] T152 Confirm operations-policy release gates (RPO/RTO, backup cadence, private-file retention), the leave-classification provider, and the STF-01 verified-email attestation, recording outcomes in `specs/017-salary-payslips/plan.md` (plan "Dependencies and Release Risks")

---

## Dependencies & Execution Order

### Phase Dependencies

- **Setup (Phase 1)**: No dependencies.
- **Foundational (Phase 2)**: Depends on Setup; blocks every user story.
- **US1 (Phase 3)**: Depends on Foundational. Delivers the MVP.
- **US2 (Phase 4)**: Depends on Foundational and US1 (configuration supplies the salary basis).
- **US3 (Phase 5)**: Depends on US2 (an approved version is required before release, lists, or payslips).
- **US4 (Phase 6)**: Depends on US3 (issued version, current payslip, stored file).
- **US5 (Phase 7)**: Depends on US2–US4 (approved/issued source plus delivery history).
- **US6 (Phase 8)**: Depends on US1–US5 (it reconstructs every prior action).
- **Polish (Phase 9)**: Depends on all completed stories.
- **Remediation (Phase 10)**: T153 and T155 complete the US4 batch-send acceptance and T154 completes SC-010; schedule them with those story checkpoints.

### Within Each Story

- Tests first and observed failing for the intended reason.
- Domain before application services; services before controllers; controllers before UI.
- Concurrency, authorization, and confidentiality tests run with the story they protect, not deferred to polish.
- Do not start a story until the previous checkpoint is verified.

### Parallel Opportunities

- Setup: T003, T004, T005, T006, T007 are independent files.
- Foundational: T009–T014 share `schema.prisma` and must be sequential; T017, T019, T021, T023, T025, T027, T029, T031, T033, T036 are independent test files.
- US1: T038–T041 in parallel; T049 and T050 in parallel after T047.
- US2: T052–T059 in parallel; T072 and T073 in parallel after T070.
- US3: T075–T080 in parallel; T092–T094 in parallel after T090.
- US4: T097–T102 in parallel; T113 and T114 in parallel after T110.
- US5: T116–T120 in parallel; T128 and T129 in parallel after T126.
- US6: T131–T134 in parallel; T139 and T140 in parallel after T137.
- Polish: T142–T145 in parallel.

### Parallel Example: US2 tests

```bash
# All of these can be authored at once because they touch different files:
Task: "calculation-deductions.spec.ts"      # T052
Task: "calculation-proration.spec.ts"       # T053
Task: "calculation-flags.spec.ts"          # T054
Task: "run-state.spec.ts"                   # T055
Task: "run-lifecycle.integration.spec.ts"   # T056
Task: "salary-runs.contract.spec.ts"        # T057
```

---

## Implementation Strategy

### MVP First (US1)

1. Complete Setup and Foundational.
2. Complete US1 configuration.
3. Run `npm run test:unit -- staff-salary`, `npm run test:integration -- staff-salary -- --grep configuration`, `npm run test:contract -- staff-salary`, `npm run test:authorization -- staff-salary`, and `npm run test:e2e -- staff-salary -- --grep configuration`.
4. Demo configuration and history; do not claim payroll value yet.

### Incremental Delivery

1. US1 → configuration is auditable and overlap-proof.
2. US2 → one correct run per period, approval separation, and release gating.
3. US3 → private PDF list and payslips.
4. US4 → tracked email delivery with truthful failures.
5. US5 → defensible corrections.
6. US6 → investigation-ready history.
7. Polish → performance, recovery, accessibility, redaction, and release evidence.

### Parallel Team Strategy

After Foundational, one developer can take US1 while a second authors US2 test files against the contracts. After US2, US3 and US4 test suites can be written in parallel, but US4 implementation waits for the `ISSUED` gate and stored payslip from US3.

---

## Phase 10: Analysis Remediation (HIGH findings)

Numbered last to preserve the existing task IDs; each task must ship with its referenced story checkpoint.

### Tests (write first, confirm they fail)

- [ ] T153 [P] Write failing contract and integration tests for run-level batch send: one job per current payslip, per-recipient outcome, one not-deliverable recipient not blocking other recipients, and an already-sent version skipped in `tests/staff-salary/contract/delivery-batch.contract.spec.ts` and `tests/staff-salary/integration/delivery-batch.integration.spec.ts` (FR-033, FR-042; SC-011–SC-013)
- [ ] T154 [P] Add the moderated recipient comprehension check (30-second cap, at least 95% first-attempt identification of pay period and net pay) in `tests/staff-salary/e2e/payslip-comprehension.spec.ts` with the participant protocol recorded in the file header (FR-026, FR-030; SC-010)

### Implementation

- [ ] T155 Implement `apps/api/src/modules/staff-salary/application/send-run-payslips.ts` and the `POST /staff-salary/runs/{runId}/versions/{versionNo}/payslips/send` route in `apps/api/src/modules/staff-salary/http/delivery.controller.ts`, returning `DeliveryBatchResult` and reusing the single-send enqueue rules (FR-031–FR-033, FR-039)

---

## Task Summary

| Phase | Tasks | Count |
|---|---|---|
| Setup | T001–T008 | 8 |
| Foundational | T009–T037 | 29 |
| US1 Configuration | T038–T051 | 14 |
| US2 Calculation and approval | T052–T074 | 23 |
| US3 Lists, release, payslips | T075–T096 | 22 |
| US4 Email delivery | T097–T115 | 19 |
| US5 Corrections | T116–T130 | 15 |
| US6 History | T131–T141 | 11 |
| Polish | T142–T152 | 11 |
| Remediation | T153–T155 | 3 |
| **Total** | | **155** |

**Independent test criteria** are stated at each story heading and match the spec's "Independent Test" sections.

**Suggested MVP**: Setup + Foundational + US1 (51 tasks), delivering trustworthy effective-dated salary configuration with preserved history and no payroll calculation yet.

**Format validation**: every task uses `- [ ] T###`, `[P]` only where the file is independent, `[US#]` on story-phase tasks only, and an exact repository path.
