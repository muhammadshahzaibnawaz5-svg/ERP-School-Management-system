---
description: "Task list for New Admission (ADM-01 to ADM-06)"
---

# Tasks: New Admission

**Input**: Design documents from `/specs/004-new-admission/`
**Prerequisites**: `plan.md`, `spec.md`, `research.md`, `data-model.md`, `contracts/`, `quickstart.md`
**Tests**: TDD is required. Every test task below is written and observed failing before its implementation task, and must pass afterward (Constitution VIII). No test is optional in this list.
**Traceability**: each `[USx]` phase cites its ADM rows; the matrix at the end maps every ADM row to tasks and success criteria.

## Format: `[ID] [P?] [Story] Description`

- **[P]**: can run in parallel (different files, no dependency on an incomplete task)
- **[Story]**: `US1`–`US5`, matching `spec.md`
- Every task names its exact file path
- Constraints from `data-model.md` are quoted where they must not be re-invented at implementation time

## Path Conventions

Web app in the existing npm-workspaces monorepo: `backend/src/`, `backend/test/`, `backend/prisma/`, `frontend/src/`, `frontend/e2e/`, `docs/`.

---

## Phase 1: Setup

**Purpose**: module skeleton, schema, fixtures, and test harness.

- [ ] T001 Create the admission module skeleton and register it in the app in `backend/src/admission/admission.module.ts` and `backend/src/app.module.ts`
- [ ] T002 Add `AdmissionApplication`, `AdmissionDuplicateAcknowledgement`, `AdmissionOptionalStepRecord`, and `AdmissionPrintRecord` to `backend/prisma/schema.prisma` with only the persisted values from `data-model.md` §1: application status `submitted` (no `draft` member), optional-step status `not_required` | `recorded`, `class_fee_status` `available` | `unavailable`, `print_outcome` `issued` | `failed` | `unavailable`, `step_kind` `test` | `interview`, `duplicate_match_basis` `identity_number` | `name_dob_contact`; `Superseded` is derived from `superseded_at` and `Draft` is never stored
- [ ] T003 Create `backend/prisma/migrations/0004_new_admission/migration.sql` with all constraints: `UNIQUE (context_id, idempotency_key)`; `CHECK ((class_fee_status = 'available') = (class_fee_amount IS NOT NULL))`; `CHECK (class_fee_amount IS NULL OR class_fee_amount >= 0)`; `CHECK (length(btrim(idempotency_key)) BETWEEN 8 AND 128)`; the immutability trigger on `admission_application`; and the partial unique index `UNIQUE (application_id, step_kind) WHERE superseded_at IS NULL`
- [ ] T004 [P] Map the six capability slots to existing authorization grants in `backend/src/admission/api/capabilities.ts` (`admission.application.submit`, `admission.application.view`, `admission.test.record`, `admission.interview.record`, `admission.application.print`, `admission.history.view`) with no new role or permission definition
- [ ] T005 [P] Add boundary schemas for submit, optional-step, supersede, list, and print requests in `backend/src/admission/api/schemas.ts`, rejecting unknown fields
- [ ] T006 [P] Add deterministic fixtures and the seeder in `backend/prisma/fixtures/admission-fixtures.json` and `backend/scripts/seed-admission-fixtures.ts`: two form-definition versions, three classes (one with `Science`/`Arts`, one without departments, one with `fee.status = unavailable`), four submitted applications, step definitions
- [ ] T007 [P] Build the test harness in `backend/test/helpers/admission-harness.ts`: Testcontainers PostgreSQL, migration runner, capability-token factory, and a fault-injection hook for the audit writer
- [ ] T008 [P] Scaffold the frontend feature and typed API client in `frontend/src/features/admission/hooks/useAdmissionApi.ts` and `frontend/src/features/admission/pages/ApplicationListPage.tsx`, including the empty application list and the unavailable-list state with a safe retry
- [ ] T009 [P] Add externalized strings for the admission feature in `frontend/src/i18n/admission.en.json` with keys only, no hard-coded copy in components

---

## Phase 2: Foundational (blocking)

**Purpose**: the adapters, guard, transaction helper, and error mapping every story depends on.

**⚠️ CRITICAL**: no user story task may start before this phase passes.

- [ ] T010 [P] Write failing tests for capability enforcement and deny-by-default in `backend/test/authorization/admission-guard.spec.ts`, covering all six slots plus a token for a different school context
- [ ] T011 Implement `backend/src/admission/api/capability.guard.ts` so every protected handler resolves the principal, the active context server-side, and the required slot; denial changes nothing and discloses no protected detail
- [ ] T012 [P] Write failing tests for safe Problem Details in `backend/test/unit/problem-details.spec.ts`: no applicant values, no stack traces, `correlationId` present, `code` from the safe list
- [ ] T013 Implement `backend/src/admission/api/admission-problem-details.filter.ts` mapping validation, conflict, denial, and dependency-unavailable outcomes to the `Problem` schema in `contracts/admissions.openapi.yaml`
- [ ] T014 [P] Write failing tests for normalization in `backend/test/unit/normalize.spec.ts`: trim, uppercase, digits-only contact, name folding (case, whitespace, punctuation), identity separators removed
- [ ] T015 Implement `backend/src/admission/domain/normalize.ts` used for duplicate keys and option comparison only
- [ ] T016 [P] Write failing tests for the read adapters in `backend/test/integration/admission-adapters.spec.ts`: academic options with a version, class fee `available`/`unavailable`, print presentation unavailable, each adapter's failure producing `option_unavailable` / `fee status unavailable` without throwing raw errors, and a configuration missing any duplicate key rejected as a definition error rather than silently disabling duplicate detection
- [ ] T017 Implement `backend/src/admission/adapters/academic-config.adapter.ts` and `backend/src/admission/adapters/class-fee.adapter.ts` as read-only, context-scoped, versioned adapters
- [ ] T018 Implement `backend/src/admission/adapters/print-presentation.adapter.ts` returning a versioned renderer handle or an explicit `unavailable` result
- [ ] T019 [P] Write failing tests for the audit adapter in `backend/test/audit/admission-audit.spec.ts`: event written in the caller's transaction, payload validated against `contracts/audit-event.schema.json`, no applicant field values, writer failure propagates and reverts the transaction
- [ ] T020 Implement `backend/src/admission/adapters/audit.adapter.ts` writing one append-only event per action with actor, action, server time, context, application id, outcome, reason code, and digests only
- [ ] T021 Implement the transaction helper in `backend/src/admission/persistence/transaction.ts` (single Prisma transaction per use case; repository access only through it)
- [ ] T022 [P] Add log redaction configuration in `backend/src/admission/api/log-redaction.ts` and verify with `backend/test/unit/log-redaction.spec.ts` that applicant field keys never appear in log output

**Checkpoint**: guard, adapters, audit writer, transaction helper, and error mapping are green. User stories may start in parallel.

---

## Phase 3: User Story 1 — Submit an Admission Application (Priority: P1) 🎯 MVP

**Goal**: an authorized officer submits one complete application with class, department, read-only class fee, duplicate acknowledgement, and server-side evidence.
**Independent Test**: submit a complete application; then exercise invalid, unauthorized, duplicate, retried, and fee-missing attempts and compare stored rows, responses, and audit evidence.
**Covers**: ADM-01, ADM-06 (FR-001–FR-018, FR-030–FR-034).

### Tests (write first, observe failing)

- [ ] T023 [P] [US1] Unit tests for definition-driven validation in `backend/test/unit/form-validation.spec.ts`: missing required value, blank after normalization, unknown key rejected, over-length, invalid allowed value, cross-field rule, and definition-version mismatch
- [ ] T024 [P] [US1] Unit tests for class/department rules in `backend/test/unit/class-selection.spec.ts`: exactly one class from the current option set, department required iff options exist, free-text and stale option ids rejected
- [ ] T025 [P] [US1] Unit tests for the fee snapshot in `backend/test/unit/fee-snapshot.spec.ts`: amount from the reader only, client-supplied amount ignored, `unavailable` when the reader fails or no fee exists, currency fixed to `PKR`
- [ ] T026 [P] [US1] Integration test for a successful submission in `backend/test/integration/submit-application.spec.ts`: one `admission_application` row, `class_fee_status = 'available'` implies a non-null non-negative `class_fee_amount`, `submitted_by_user_id` equals the token principal, `submitted_at` from the server clock, one correlated audit event
- [ ] T027 [P] [US1] Integration test for rejected submissions in `backend/test/integration/submit-rejections.spec.ts`: zero rows written, per-field error codes, entered values not echoed beyond the offending field, no success, and `fee.status = unavailable` still submits
- [ ] T028 [P] [US1] Integration test for duplicate handling in `backend/test/integration/duplicate-acknowledgement.spec.ts`: `409 duplicate_warning` with token and matches; forged, expired, and stale-match-set tokens rejected; valid token writes one `admission_duplicate_acknowledgement` with `match_set_digest` and modifies neither application
- [ ] T029 [P] [US1] Concurrency test in `backend/test/concurrency/idempotent-submission.spec.ts`: 100 same-key submissions produce one row; concurrent same-key requests yield one `201` and otherwise `200 replayed: true`; same key with a different `request_fingerprint` returns `409 idempotency_key_conflict`
- [ ] T030 [P] [US1] Contract test in `backend/test/contract/admissions-submit.contract.spec.ts`: submit, list, and get payloads validate against `contracts/admissions.openapi.yaml`; unknown request fields rejected; list items carry summary fields only
- [ ] T031 [P] [US1] Authorization test in `backend/test/authorization/admission-submit.spec.ts`: `403` for missing `admission.application.submit`, for a different context, and after revocation between form open and submit; denial writes no row

### Implementation

- [ ] T032 [P] [US1] Implement `backend/src/admission/domain/form-validation.ts` validating against the versioned definition returned by the academic-config/form adapter
- [ ] T033 [P] [US1] Implement `backend/src/admission/domain/duplicate-criteria.ts` (identity number, or normalized name + date of birth + contact) returning matches and a `match_set_digest`
- [ ] T034 [P] [US1] Implement `backend/src/admission/domain/fee-snapshot.ts` producing `{ status, amount, currency }` and the `displayText` used on forms and prints
- [ ] T035 [US1] Implement `backend/src/admission/adapters/duplicate-acknowledgement-token.service.ts` issuing a short-lived token (15-minute operational default) bound to `match_set_digest`, caller, and context, and verifying it before acceptance
- [ ] T036 [US1] Implement `backend/src/admission/persistence/admission-application.repository.ts` inserting the application, the acknowledgement, and the audit event in one transaction and translating the unique-key violation into a replay read
- [ ] T037 [US1] Implement `backend/src/admission/application/submit-application.use-case.ts` orchestrating validation, options, fee snapshot, duplicates, token verification, insertion, and audit
- [ ] T038 [US1] Implement `backend/src/admission/application/list-applications.use-case.ts` and the get use case returning detail with class, department, fee snapshot, submitter, submission time, and current optional-step status
- [ ] T039 [US1] Implement `backend/src/admission/api/admission.controller.ts` and `backend/src/admission/api/idempotency.interceptor.ts` for `POST /admissions/applications`, `GET /admissions/applications`, `GET /admissions/applications/{applicationId}`, `GET /admissions/form-definition`, and `GET /admissions/class-options`
- [ ] T040 [US1] Build the form UI in `frontend/src/features/admission/components/AdmissionForm.tsx`, `ClassDepartmentPicker.tsx`, and `ClassFeePanel.tsx`: read-only fee that refreshes on class change, explicit no-fee statement, and field-level accessible errors
- [ ] T041 [US1] Build `frontend/src/features/admission/components/DuplicateWarningDialog.tsx` and `frontend/src/features/admission/hooks/useUnsavedChangesGuard.ts` (acknowledge to continue; warn before discarding unsaved values)
- [ ] T042 [US1] Implement `frontend/src/features/admission/pages/NewApplicationPage.tsx` wiring submit, replay handling, success confirmation, the draft-is-not-an-application rule, and explicit unavailable states with safe retry when the form definition or class options cannot be loaded
- [ ] T043 [US1] Add the submission end-to-end test in `frontend/e2e/admission-submit.spec.ts`: class change refreshes fee, no-fee class submits, validation corrects in place, duplicate dialog acknowledges, double-click submits once, discarding an incomplete form writes no application, and the empty list and unavailable definition states are explicit

**Checkpoint**: US1 works alone — one application recorded with evidence, class, department, and fee.

---

## Phase 4: User Story 2 — Record the Responsible User and Time (Priority: P1)

**Goal**: the submitter and submission time are stored once, shown, printed, and impossible to alter.
**Independent Test**: submit as different users, then attempt to change or backdate evidence; confirm views, history, and immutability.
**Covers**: ADM-05 (FR-015, FR-016, FR-024–FR-027).

### Tests (write first, observe failing)

- [ ] T044 [P] [US2] Integration test in `backend/test/integration/submission-evidence.spec.ts`: client-supplied submitter id and timestamp in the body are ignored; stored values come from the session and server clock
- [ ] T045 [P] [US2] Integration test in `backend/test/integration/application-immutability.spec.ts`: direct `UPDATE` and `DELETE` on `admission_application` raise, and no API route exposes a mutation path
- [ ] T046 [P] [US2] Integration test in `backend/test/integration/evidence-durability.spec.ts`: recording a step and printing leave `submitted_by_user_id` and `submitted_at` unchanged
- [ ] T047 [P] [US2] Integration test in `backend/test/integration/admission-history.spec.ts`: history returns submission, duplicate acknowledgement, step, supersession, and print events oldest-first with actor, time, action, and outcome; applicant values are absent beyond the identifying summary; the read is itself audited
- [ ] T048 [P] [US2] Authorization test in `backend/test/authorization/admission-history.spec.ts`: `admission.history.view` required, missing capability returns `403` without revealing existence, denial is audited

### Implementation

- [ ] T049 [US2] Enforce server-side evidence in `backend/src/admission/application/submit-application.use-case.ts`: principal id from the guard, `submitted_at` defaulted server-side, no request field may override either
- [ ] T050 [US2] Implement `backend/src/admission/persistence/history.repository.ts` and `backend/src/admission/application/read-history.use-case.ts` projecting appended events for one application
- [ ] T051 [US2] Add `GET /admissions/applications/{applicationId}/history` to `backend/src/admission/api/admission.controller.ts` with its capability and audit write
- [ ] T052 [US2] Show submitter and submission time on `frontend/src/features/admission/pages/ApplicationDetailPage.tsx`, build `frontend/src/features/admission/components/AdmissionHistoryList.tsx`, render the unavailable-history state with a safe retry, and render the unavailable-application state instead of stale data
- [ ] T053 [US2] Add the history end-to-end test in `frontend/e2e/admission-history.spec.ts`: evidence matches submission, later events appear, no edit control exists, and an unloadable history shows an explicit unavailable state rather than stale rows

**Checkpoint**: ADM-05 is provable from the application and its history.

---

## Phase 5: User Story 3 — Print a Submitted Application (Priority: P2)

**Goal**: an authorized user prints any number of faithful copies containing identity, submitted details, class, department, fee snapshot, submitter, time, and current optional outcomes.
**Independent Test**: print a no-step application, one with both steps, and an ineligible one; reprint; simulate failure and denial.
**Covers**: ADM-04 (FR-021–FR-023, FR-030, FR-034).

### Tests (write first, observe failing)

- [ ] T054 [P] [US3] Unit test for the print model in `backend/test/unit/print-model.spec.ts`: fee snapshot reused rather than re-read, `unavailable` renders the no-fee statement, superseded steps excluded, `applicantValues` in definition order
- [ ] T055 [P] [US3] Contract test in `backend/test/contract/print-document.contract.spec.ts` validating the rendered model against `contracts/print-document.schema.json`
- [ ] T056 [P] [US3] Integration test in `backend/test/integration/print-document.spec.ts`: `200 text/html` with `X-Print-Record-Id` and `X-Document-Digest`, one `admission_print_record` with `outcome = 'issued'`, one audit event, application unchanged, and a print requested while a step is being recorded reflecting exactly one committed step state
- [ ] T057 [P] [US3] Integration test for ineligible printing in `backend/test/integration/print-rejections.spec.ts`: unknown id `404`, an identifier for an unsaved draft that was never recorded `404` with no document, unauthorized `403` with zero bytes, presentation disabled `503` with a `failed`/`unavailable` print record, and no document body in any failure
- [ ] T058 [P] [US3] Integration test for reprints in `backend/test/integration/print-reprint.spec.ts`: two prints append two records, the earlier record is untouched, the printed content fields are identical between prints, and each print carries its own document digest because the document includes its issuance time
- [ ] T059 [P] [US3] Authorization test in `backend/test/authorization/admission-print.spec.ts`: only `admission.application.print` yields a document; `admission.application.view` alone does not

### Implementation

- [ ] T060 [US3] Implement `backend/src/admission/domain/print-model.ts` assembling the frozen model from the application and current step records
- [ ] T061 [US3] Implement `backend/src/admission/application/print-application.use-case.ts` and `backend/src/admission/persistence/print-record.repository.ts` writing the print record and audit event in the same transaction as the render result
- [ ] T062 [US3] Add `GET /admissions/applications/{applicationId}/print-document` to `backend/src/admission/api/admission.controller.ts`, returning HTML with print headers and safe failure codes
- [ ] T063 [US3] Build `frontend/src/features/admission/components/PrintPreview.tsx` and wire the print action on `frontend/src/features/admission/pages/ApplicationDetailPage.tsx`
- [ ] T064 [US3] Add the printing end-to-end test in `frontend/e2e/admission-print.spec.ts`: print, reprint, failure message, and no state change

**Checkpoint**: ADM-04 works for every submitted application and fails truthfully otherwise.

---

## Phase 6: User Story 4 — Record an Optional Admission Test (Priority: P2)

**Goal**: a test may be recorded, marked not required, or omitted entirely; outcomes are correctable without losing the prior record.
**Independent Test**: submit without a test, record one, mark one not required, supersede one, and attempt a duplicate and a denied recording.
**Covers**: ADM-02 (FR-013, FR-017–FR-020).

### Tests (write first, observe failing)

- [ ] T065 [P] [US4] Unit tests for step payload validation in `backend/test/unit/optional-step-validation.spec.ts`: `recorded` requires a payload accepted by the test definition; `not_required` carries no payload but may supersede a prior record; a correction from a recorded outcome to `not_required`, or the reverse, is accepted; correction reason required and 10–500 characters
- [ ] T066 [P] [US4] Integration test in `backend/test/integration/optional-test.spec.ts`: `recorded` and `not_required` rows with actor and time, application completeness with no test, and one audit event per write
- [ ] T067 [P] [US4] Concurrency test in `backend/test/concurrency/optional-step-race.spec.ts`: two simultaneous recordings for the same application and `step_kind` produce one current row, one `409 concurrent_step_record`, and an `admission.optional_step.denied` event with `reason_code = concurrent_step_record` for the losing attempt
- [ ] T068 [P] [US4] Integration test for supersession in `backend/test/integration/optional-step-supersede.spec.ts`: prior payload, actor, and time preserved; only `superseded_by_id`/`superseded_at` set on the prior row; history shows both; cross-application or cross-step `supersedes_id` rejected
- [ ] T069 [P] [US4] Authorization test in `backend/test/authorization/optional-test.spec.ts`: `admission.test.record` required, `admission.interview.record` insufficient, no draft or non-existent application accepted

### Implementation

- [ ] T070 [US4] Implement `backend/src/admission/domain/optional-step-chain.ts` (one current record per step, supersession invariants)
- [ ] T071 [US4] Implement `backend/src/admission/persistence/optional-step.repository.ts` using the partial unique index to enforce a single current record
- [ ] T072 [US4] Implement `backend/src/admission/application/record-optional-step.use-case.ts` for `POST /admissions/applications/{applicationId}/optional-steps/{stepKind}`
- [ ] T073 [US4] Implement `backend/src/admission/application/supersede-optional-step.use-case.ts` for `POST /admissions/applications/{applicationId}/optional-steps/{stepKind}/supersede`, including a correction that replaces a recorded outcome with `not_required` or the reverse
- [ ] T074 [US4] Build `frontend/src/features/admission/components/OptionalStepPanel.tsx` showing absent, not required, recorded, and superseded states with actor and time
- [ ] T075 [US4] Add the optional-test end-to-end test in `frontend/e2e/admission-optional-test.spec.ts`: record, mark not required, supersede with a reason, and see preserved history

**Checkpoint**: ADM-02 is complete and independent of ADM-03.

---

## Phase 7: User Story 5 — Record an Optional Interview (Priority: P3)

**Goal**: an interview may be recorded when it applies, or omitted, independently of any test.
**Independent Test**: applications with interview only, test only, both, and neither; plus a denied and a concurrent recording.
**Covers**: ADM-03 (FR-013, FR-017–FR-020).

### Tests (write first, observe failing)

- [ ] T076 [P] [US5] Integration test in `backend/test/integration/optional-interview.spec.ts`: interview recorded alone, with a test, and after a test is superseded; no test state is created or implied
- [ ] T077 [P] [US5] Authorization test in `backend/test/authorization/optional-interview.spec.ts`: `admission.interview.record` required, `admission.test.record` insufficient, denial audited
- [ ] T078 [P] [US5] Contract test in `backend/test/contract/optional-step.contract.spec.ts`: interview step payload validates against `contracts/admission-config.schema.json` step definition and `OptionalStepView` shape
- [ ] T079 [P] [US5] Integration test in `backend/test/integration/optional-step-history.spec.ts`: interview record and supersession appear in admission history alongside submission and print events in order

### Implementation

- [ ] T080 [US5] Wire the interview definition into `backend/src/admission/application/record-optional-step.use-case.ts` and `supersede-optional-step.use-case.ts` with the interview capability slot
- [ ] T081 [US5] Add the interview section to `frontend/src/features/admission/components/OptionalStepPanel.tsx` with distinct labels, actor, and time
- [ ] T082 [US5] Add the interview end-to-end test in `frontend/e2e/admission-optional-interview.spec.ts`: both steps present, neither present, and one superseded

**Checkpoint**: all five stories are independently functional.

---

## Phase 8: Polish & Cross-Cutting Concerns

- [ ] T083 [P] Write the staff procedure in `docs/admissions.md`: submission, duplicate warning, optional steps, printing, history, and the explicit exclusions
- [ ] T084 [P] Record acceptance evidence for SC-001–SC-012 in `docs/verification/admission-release.md`, one row per criterion with the test that proves it
- [ ] T085 [P] Record the ADM-01–ADM-06 to task/FR/SC matrix in `docs/verification/admission-traceability.md`
- [ ] T086 [P] Add the accessibility journey in `frontend/e2e/admission-accessibility.spec.ts`: keyboard-only submit, correction, duplicate acknowledgement, step recording, print, and history with visible focus and non-color cues
- [ ] T087 [P] Add a performance smoke test in `backend/test/integration/admission-performance.spec.ts` asserting submission p95 ≤ 800 ms, option/fee reads ≤ 200 ms, list ≤ 300 ms, print document ≤ 1.5 s on the reference fixture set
- [ ] T088 [P] Run the SC-007/SC-008 usability protocol and record results in `docs/verification/admission-usability.md` (12 participants, ≥ 90% thresholds)
- [ ] T089 [P] Run the SC-011 scope audit in `docs/verification/admission-scope-audit.md`: zero public channels, uploads, payments, merit, decisions, conversion, numbering, notifications, imports, or reports in code, contracts, and UI copy
- [ ] T090 Execute quickstart scenarios 1–11 in `specs/004-new-admission/quickstart.md` and record pass/fail with correlation ids
- [ ] T091 Review the migration in `backend/prisma/migrations/0004_new_admission/migration.sql` for rollback safety and confirm existing backup coverage includes the new tables
- [ ] T092 Remove dead scaffolding, confirm no unused capability slot, and re-run every suite listed in `specs/004-new-admission/quickstart.md` before sign-off

---

## Dependencies & Execution Order

### Phase dependencies

- **Setup (Phase 1)**: starts immediately; T002–T003 block every later backend task
- **Foundational (Phase 2)**: depends on Setup; **blocks all stories**
- **US1 (Phase 3)**: depends on Foundational; no dependency on other stories
- **US2 (Phase 4)**: depends on Foundational and on T036–T039 for a stored application to inspect
- **US3 (Phase 5)**: depends on Foundational and US1 (needs a submitted application)
- **US4 (Phase 6)**: depends on Foundational and US1
- **US5 (Phase 7)**: depends on Foundational, US1, and the shared step chain from US4 (T070–T073)
- **Polish (Phase 8)**: depends on all stories chosen for release

### Story dependencies

| Story | Can start after | Depends on another story? |
|---|---|---|
| US1 (P1) | Phase 2 | No |
| US2 (P1) | Phase 2 + US1 implementation | Reads US1's stored evidence; no US1 behavior change |
| US3 (P2) | Phase 2 + US1 | Yes — a submitted application |
| US4 (P2) | Phase 2 + US1 | Yes — a submitted application |
| US5 (P3) | Phase 2 + US1 + US4 | Shares the step chain; independent capability and contracts |

### Within each story

Tests first and failing → domain → persistence → application service → API → UI → end-to-end. Do not start a story's implementation before its tests exist and fail for the intended reason.

### Parallel opportunities

- Setup: T004–T009 are independent files
- Foundational: T010/T012/T014/T016/T019/T022 test tasks are independent
- US1: T023–T031 (tests) in parallel; T032–T034 (domain) in parallel
- US2: T044–T048 in parallel; US3: T054–T059 in parallel; US4: T065–T069 in parallel
- After Foundational, US1 is the only story that must finish before US3/US4 can start; US1 and US2 tests can run concurrently

### Parallel example — US1 test wave

```bash
Task: "Unit tests for definition-driven validation in backend/test/unit/form-validation.spec.ts"
Task: "Unit tests for class/department rules in backend/test/unit/class-selection.spec.ts"
Task: "Integration test for duplicate handling in backend/test/integration/duplicate-acknowledgement.spec.ts"
Task: "Concurrency test in backend/test/concurrency/idempotent-submission.spec.ts"
```

---

## Implementation Strategy

### MVP first

1. Phase 1 Setup → 2. Phase 2 Foundational → 3. Phase 3 US1 → 4. **STOP and validate**: one application submitted with evidence, class, department, and fee; duplicates warned; retries collapse.
5. Demo. ADM-01 and ADM-06 are deliverable here; ADM-05 evidence is already written by US1 and is made visible by US2.

### Incremental delivery

1. US1 → MVP at the admission counter.
2. US2 → submitter and time visible, history readable, immutability proven (completes ADM-05 end to end).
3. US3 → printing (ADM-04).
4. US4 → optional test (ADM-02).
5. US5 → optional interview (ADM-03).
6. Phase 8 → documentation, accessibility, performance, usability, scope audit.

### Task sizing note

Each task is one reviewable change with one test file or one implementation file. Tasks that share a file are sequenced, not parallel: `admission.controller.ts` (T039, T051, T062), `ApplicationDetailPage.tsx` (T052, T063), `OptionalStepPanel.tsx` (T074, T081), and the two step use cases (T072–T073, T080).

---

## Traceability

| Requirement | Story | Tasks | Success criteria |
|---|---|---|---|
| ADM-01 Applications submission | US1 | T023–T039, T040–T043, T083, T090 | SC-001, SC-002, SC-004, SC-009, SC-011 |
| ADM-02 Admission Test (Optional) | US4 | T065–T075, T085 | SC-005, SC-008, SC-009 |
| ADM-03 Interviews if applicable (Optional) | US5 | T076–T082, T085 | SC-005, SC-008, SC-009 |
| ADM-04 Print Application | US3 | T054–T064, T084, T085 | SC-006, SC-009 |
| ADM-05 Record user & time of application | US2 (+US1 write path) | T044–T053, T036, T049, T024, T084, T085 | SC-003, SC-009 |
| ADM-06 Class & department with class fee shown and printed | US1 (+US3 print) | T024, T025, T040, T054, T060, T084, T085 | SC-012 |
| Constitution III–V (least privilege, authZ, privacy) | all | T004, T010–T011, T022, T031, T048, T059, T069, T077 | SC-004 |
| Constitution VI (immutable audit) | US1–US4 | T019–T020, T026, T045, T056, T068, T079 | SC-003, SC-009 |
| Constitution VII (validation, duplicates) | US1 | T023, T027, T028, T029, T033, T035 | SC-001, SC-002 |
| Constitution VIII (test-first) | all | every test task precedes its implementation task | SC-001–SC-012 |
| Constitution IX–X (reliability, a11y, l10n) | US1/US3 + Polish | T009, T013, T022, T057, T086, T087 | SC-006, SC-010, SC-011 |

## Notes

- `[P]` means a different file and no dependency on an incomplete task; it does not mean "safe to skip".
- Every test task must be observed failing for the intended reason before its implementation task starts (Constitution VIII).
- No task introduces a public or guardian submission route, document upload, payment, merit list, decision, admission number, or student conversion.
- Commit after each task or logical group; stop at each checkpoint to validate the story independently.
