# Tasks: Student Attendance Approval, Percentage, and Low-Attendance Alerts

**Input**: Design documents from `/specs/007-student-attendance-ACD05/`

**Prerequisites**: [plan.md](./plan.md) (required), [spec.md](./spec.md) (required), [research.md](./research.md), [data-model.md](./data-model.md), [contracts/](./contracts/), [quickstart.md](./quickstart.md)

**Tests**: REQUIRED. TDD was explicitly requested, so every user story begins with failing contract, integration, authorization, concurrency, and audit tests before implementation.

**Traceability**: Every story maps to ACD-05 in `Requirements.md`; capture under `TCH-03`, the portal identity under `STU-01`/`STU-02`, and delivery under `MSG-01`/`MSG-02` are consumed only.

**Format**: `[ID] [P?] [Story] Description`

- **[P]**: Can run in parallel (different files, no dependency on an incomplete task)
- **[Story]**: `[US1]` approve attendance, `[US2]` view attendance and percentage, `[US3]` low-attendance alerts, `[US4]` correct and absorb calendar changes
- Every task includes an exact file path

## Path Conventions

- Backend: `backend/src/student-attendance/`, `backend/test/`, `backend/prisma/`
- Frontend: `frontend/src/features/student-attendance/`, `frontend/e2e/attendance/`
- Contracts and evidence: `specs/007-student-attendance-ACD05/contracts/`, `docs/`

---

## Phase 1: Setup (Shared Infrastructure)

**Purpose**: Module skeleton, shared DTOs and Problem Details, and the test harness every story uses.

- [ ] T001 Create the `student-attendance` NestJS module skeleton with `/api/v1` route wiring and register it in `backend/src/app.module.ts` and `backend/src/student-attendance/student-attendance.module.ts`
- [ ] T002 [P] Create the request and response Zod DTOs for records, approvals, rejection, correction, percentages, settings, alerts, and own views in `backend/src/student-attendance/api/attendance.dto.ts`
- [ ] T003 [P] Create the attendance Problem Details mapper and the safe reason-code constants from `data-model.md` §1.5 in `backend/src/student-attendance/api/attendance.problem.ts`
- [ ] T004 [P] Create the Testcontainers PostgreSQL bootstrap, authenticated principal helper, and school-local date helper in `backend/test/support/attendance-harness.ts`
- [ ] T005 [P] Create the Playwright attendance project, seeded login fixtures, and the documented viewport list in `frontend/e2e/attendance/playwright.attendance.config.ts`
- [ ] T006 [P] Add the `seed:student-attendance-fixtures`, `seed:student-attendance-scale`, and `attendance:retry-alerts` command entry points in `backend/package.json`

---

## Phase 2: Foundational (Blocking Prerequisites)

**Purpose**: Schema, read ports, audit and unit-of-work plumbing, and fixtures that every story depends on.

**CRITICAL**: No user story work can begin until this phase is complete.

- [ ] T007 Create migration `0007_student_attendance` with the `attendance_status`, `attendance_value`, and `alert_delivery_state` enums; the four tables; `UNIQUE (offering_id, student_id, attendance_date) WHERE superseded_at IS NULL`; `UNIQUE (offering_id, student_id, episode_id)`; `CHECK threshold_percent BETWEEN 1 AND 100`; `CHECK minimum_eligible_dates BETWEEN 1 AND 100`; `UNIQUE (context_id, session_id) WHERE effective_to IS NULL`; `UNIQUE (context_id, session_id, version)`; `CHECK (status <> 'rejected' OR length(btrim(decision_reason)) > 0)`; the record chain guard; and the threshold and alert history guards in `backend/prisma/migrations/0007_student_attendance/migration.sql`
- [ ] T008 [P] Add the Prisma models and enums for `student_attendance_record`, `student_attendance_threshold`, `student_attendance_alert_state`, and `student_attendance_alert` in `backend/prisma/schema.prisma`
- [ ] T009 [P] Implement the school-local date adapter that resolves the IANA zone through `contracts/settings-read.schema.json` once per request and fails closed with `settings_unavailable` instead of substituting UTC or the browser zone in `backend/src/student-attendance/adapters/settings-date.adapter.ts`
- [ ] T010 [P] Implement the academic-structure read adapter for session window and status, offering and class, current Published revision, working dates, holidays, and the revision-published event from `contracts/academic-calendar-event.schema.json` in `backend/src/student-attendance/adapters/academic-structure.adapter.ts`
- [ ] T011 [P] Implement the student-directory read adapter for membership and account link, mapping `member`, `not_member`, `linked`, `not_linked`, `ambiguous`, and `unavailable` in `backend/src/student-attendance/adapters/student-directory.adapter.ts`
- [ ] T012 [P] Implement the notification adapter for `attendance.low_attendance.student` enqueue and delivery summary, recording a safe failure code without provider details, in `backend/src/student-attendance/adapters/notification.adapter.ts`
- [ ] T013 [P] Implement the audit adapter for `attendance.approved`, `attendance.rejected`, `attendance.corrected`, `attendance.threshold.changed`, `attendance.minimum.changed`, `attendance.alert.created`, `attendance.alert.delivery_failed`, and `attendance.access.denied` with before/after snapshots in `backend/src/student-attendance/adapters/audit.adapter.ts`
- [ ] T014 Implement the seven capability constants (`attendance.own.view`, `attendance.class.view`, `attendance.approve`, `attendance.reject`, `attendance.correct`, `attendance.threshold.manage`, `attendance.alert_history.view`) and the deny-by-default guard wiring in `backend/src/student-attendance/api/attendance.capabilities.ts`
- [ ] T015 [P] Implement record-repository primitives: current-version reads, the conditional `status = 'pending' AND version = :version` update, and the supersede insert in `backend/src/student-attendance/persistence/attendance-record.repository.ts`
- [ ] T016 [P] Implement the transaction unit of work that commits each state change with its audit event and rolls back on `audit_unavailable` in `backend/src/student-attendance/persistence/attendance.unit-of-work.ts`
- [ ] T017 [P] Build deterministic fixtures for one Active session, one Published calendar with two holidays, three offerings, ten students with memberships, mixed pending/approved/rejected records, linked/unlinked/ambiguous accounts, a second school context, and the 200-class/5,000-student/90-date scale set in `backend/test/fixtures/student-attendance/data.ts`

**Checkpoint**: Schema, read ports, audit atomicity, and fixtures are ready; every story can now start.

---

## Phase 3: User Story 1 - Approve Recorded Class Attendance (Priority: P1) MVP

**Goal**: An authorized approver reviews recorded attendance for one class and date, approves selected or all pending records atomically, and rejects a record with a reason.

**Independent Test**: With one class date of pending records, approve four, reject one with a reason, and verify approved-only counting, one decision per record, one audit event per decision, and no partial state on a holiday, future, closed, or Draft-session attempt.

### Tests for User Story 1 (REQUIRED, write first and observe failing)

- [ ] T018 [P] [US1] Contract tests for record list/detail, approvals, and rejection against `specs/007-student-attendance-ACD05/contracts/student-attendance.openapi.yaml` in `backend/test/contract/attendance-approval.contract.spec.ts`
- [ ] T019 [P] [US1] Integration tests for atomic `all_pending` approval, selected approval, idempotent re-approval, required rejection reason, holiday and non-working weekday rejection, future-date rejection, out-of-session and out-of-membership rejection, Draft-session rejection, and closed-session rejection in `backend/test/integration/attendance-approval.spec.ts`
- [ ] T020 [P] [US1] Authorization tests for `attendance.approve`, `attendance.reject`, `attendance.class.view`, no capability, cross-context, and recorder-without-approval in `backend/test/authorization/attendance-approval.spec.ts`
- [ ] T021 [P] [US1] Concurrency tests for two approvers on one record, overlapping batch approvals, and an `expectedPendingCount` mismatch, each yielding one decision and `409 stale_version` or `409 already_decided`, in `backend/test/concurrency/attendance-approval.spec.ts`
- [ ] T022 [P] [US1] Audit tests for exactly one correlated event per decision, one event for a batch, a denial event for an unauthorized approve or reject attempt, and `503 audit_unavailable` with the prior status intact in `backend/test/audit/attendance-approval.spec.ts`

### Implementation for User Story 1

- [ ] T023 [US1] Implement attendance value and status guards that reject any captured value other than `present` or `absent` with `unsupported_attendance_value` in `backend/src/student-attendance/domain/attendance-values.ts`
- [ ] T024 [US1] Implement decision eligibility: Active session only, working date in the current Published revision, not later than the school-local date, inside the session range, and inside the student membership in `backend/src/student-attendance/domain/decision-eligibility.ts`
- [ ] T025 [US1] Implement the approve and reject service with all-or-nothing batch locking, skipped already-approved records, a required non-blank rejection reason of 1–500 characters, and the decision audit event plus privacy-minimized before/after snapshots committed in the same transaction in `backend/src/student-attendance/application/attendance-decisions.service.ts`
- [ ] T026 [US1] Implement class record list and single record read with pagination (`page` ≥ 1, `pageSize` 1–100), status filter, and history flag gated by `attendance.correct` in `backend/src/student-attendance/application/attendance-records.service.ts`
- [ ] T027 [US1] Implement the records and approvals controllers with `Cache-Control: no-store`, Problem Details, version checks, and route-level capability guards in `backend/src/student-attendance/api/attendance-approval.controller.ts`
- [ ] T028 [US1] Build the class attendance and approval screen with each record's status, value, recorder, decision details, explicit empty/conflict/denial states, and each student's session-to-date percentage with present, counted approved-date, and awaiting-approval counts in `frontend/src/features/student-attendance/pages/class-attendance-page.tsx`
- [ ] T029 [P] [US1] Add the approval table, class percentage summary, and status panel components with keyboard-operable selection and text-only status meaning in `frontend/src/features/student-attendance/components/approval-table.tsx`, `frontend/src/features/student-attendance/components/class-percentage-summary.tsx`, and `frontend/src/features/student-attendance/components/attendance-status-panel.tsx`
- [ ] T030 [P] [US1] Add the records hook with optimistic version handling and conflict display in `frontend/src/features/student-attendance/hooks/use-attendance-records.ts`
- [ ] T031 [P] [US1] Add the Playwright approval journey covering approve, reject, denial, Draft-session rejection, and keyboard-only completion in `frontend/e2e/attendance/approval.spec.ts`

**Checkpoint**: User Story 1 is fully functional and independently testable; stop and validate before continuing.

---

## Phase 4: User Story 2 - View Attendance and Percentage (Priority: P2)

**Goal**: A student sees only approved attendance and a session-to-date percentage, and an authorized class viewer sees statuses, counts, and verifiable percentages.

**Independent Test**: View one student's approved attendance with pending records present and with no approved record; verify the approved-only counts, the one-decimal percentage, the provisional and not-available states, and that a date filter changes only the listed dates.

### Tests for User Story 2 (REQUIRED, write first and observe failing)

- [ ] T032 [P] [US2] Unit tests for percentage arithmetic: approved Present over counted approved dates, one-decimal half-away-from-zero rounding, exact threshold not below, awaiting count, and zero counted dates yielding not available in `backend/test/unit/attendance-percentage.spec.ts`
- [ ] T033 [P] [US2] Integration tests for session-to-date scope, holiday and weekend exclusion, membership bounds, pending/rejected/missing exclusion from both counts, and a date filter leaving the percentage unchanged in `backend/test/integration/attendance-percentage.spec.ts`
- [ ] T034 [P] [US2] Authorization tests for `attendance.own.view`, linked, unlinked, ambiguous, unavailable, another student's request, a denied-request audit event, and cross-context denial in `backend/test/authorization/attendance-self.spec.ts`
- [ ] T035 [P] [US2] Contract tests for the percentages list and own-attendance responses, including the `not_available` state and null percentage, in `backend/test/contract/attendance-percentage.contract.spec.ts`

### Implementation for User Story 2

- [ ] T036 [US2] Implement percentage and state derivation, including `not_available` when counted is zero, `provisional` when awaiting is positive, `final` otherwise, and `below`/`at`/`above` comparison at one decimal in `backend/src/student-attendance/domain/percentage.ts`
- [ ] T037 [US2] Implement the grouped aggregate for one student and for one class page, returning present, counted approved-date, and awaiting-approval counts without per-student queries in `backend/src/student-attendance/persistence/attendance-percentage.repository.ts`
- [ ] T038 [US2] Implement the percentage service for a class page and one student, using the current Published revision and failing closed with `academic_structure_unavailable` or `student_membership_unavailable` in `backend/src/student-attendance/application/attendance-percentage.service.ts`
- [ ] T039 [US2] Implement the percentage and own-attendance controllers with account resolution and `403 student_link_unavailable` for unlinked or ambiguous accounts in `backend/src/student-attendance/api/attendance-percentage.controller.ts` and `backend/src/student-attendance/api/attendance-self.controller.ts`
- [ ] T040 [US2] Build the student attendance page with approved dates, present/counted/awaiting counts, threshold, provisional and not-available text, and own alerts entry in `frontend/src/features/student-attendance/pages/student-attendance-page.tsx`
- [ ] T041 [P] [US2] Add the percentage and own-attendance hooks in `frontend/src/features/student-attendance/hooks/use-attendance-percentage.ts` and `frontend/src/features/student-attendance/hooks/use-own-attendance.ts`
- [ ] T042 [P] [US2] Add the Playwright student-view journey for final, provisional, not-available, exactly-at-threshold, and another-student denial in `frontend/e2e/attendance/student-view.spec.ts`

**Checkpoint**: User Stories 1 and 2 work independently; approved attendance and the percentage are verifiable from displayed counts.

---

## Phase 5: User Story 3 - Receive Low-Attendance Alerts (Priority: P3)

**Goal**: A student strictly below the threshold receives exactly one alert per continuous below-threshold period, after the minimum elapsed working dates, with the threshold, counts, calculation date, and provisional notice.

**Independent Test**: Approve absences to 62.5 percent against a 75 percent threshold, verify one alert; remain below and verify no second alert; recover above then fall below again and verify one new alert; raise the threshold and verify a newly below student gets one alert; make delivery fail and verify the approval stays and the retry sends at most one.

### Tests for User Story 3 (REQUIRED, write first and observe failing)

- [ ] T043 [P] [US3] Unit tests for threshold defaults (75/15), dated versions, the minimum-elapsed condition, episode start/end, exact-threshold silence, and the session's final eligible working date fallback in `backend/test/unit/attendance-alert-episode.spec.ts`
- [ ] T044 [P] [US3] Integration tests for one alert per episode, no repeat while continuously below, one new alert after recovery, threshold and calendar snapshots preserved, a raised threshold making a compliant student newly below with one alert, holiday added and removed recalculation, evaluation on the final eligible working date before closure, and `attendance.alert.created` evidence in `backend/test/integration/attendance-alerts.spec.ts`
- [ ] T045 [P] [US3] Authorization tests for `attendance.threshold.manage`, `attendance.alert_history.view`, a denied settings change, a denied history read, a denial audit event, and own-alert isolation proving a student sees zero alerts for another student in `backend/test/authorization/attendance-alerts.spec.ts`
- [ ] T046 [P] [US3] Concurrency tests for two simultaneous evaluations of one student, a sweep racing an approval, and a duplicate episode insert, each yielding one alert in `backend/test/concurrency/attendance-alerts.spec.ts`
- [ ] T047 [P] [US3] Contract tests for settings and alert history responses, including the `isDefault` flag, the version field, the delivery summary, and `attendance.alert.delivery_failed` evidence in `backend/test/contract/attendance-alerts.contract.spec.ts`

### Implementation for User Story 3

- [ ] T048 [US3] Implement the threshold domain: range 1–100, default 75, minimum range 1–100 and default 15, effective-dated versions, and an exact-equality rule that is not below in `backend/src/student-attendance/domain/threshold.ts`
- [ ] T049 [US3] Implement the alert episode state machine: start, continue, end, alert-once, and the minimum-elapsed or final-eligible-date condition in `backend/src/student-attendance/domain/alert-episode.ts`
- [ ] T050 [US3] Implement the threshold repository and effective-dated settings service that closes the prior version, inserts the new one with the version sequence, and writes `attendance.threshold.changed`/`attendance.minimum.changed` audit events in the same transaction in `backend/src/student-attendance/persistence/attendance-setting.repository.ts` and `backend/src/student-attendance/application/attendance-settings.service.ts`
- [ ] T051 [US3] Implement the alert repository with state-row locking, the `ON CONFLICT DO NOTHING` episode insert, and delivery fields in `backend/src/student-attendance/persistence/attendance-alert.repository.ts`
- [ ] T052 [US3] Implement per-student evaluation, the session sweep with one grouped aggregate, the revision-published listener, the threshold-change sweep, and completion of the final-eligible-date evaluation before closure in `backend/src/student-attendance/application/attendance-alert.service.ts`
- [ ] T053 [US3] Wire `attendance.alert.created` in the evaluation transaction and `attendance.alert.delivery_failed` on a failed enqueue, with correlation ids, in `backend/src/student-attendance/application/attendance-alert.service.ts`
- [ ] T054 [US3] Wire the per-student alert evaluation into the approve and reject paths so it runs before those transactions commit, in `backend/src/student-attendance/application/attendance-decisions.service.ts`
- [ ] T055 [US3] Implement notification enqueue, delivery snapshot recording, post-commit ordering, and the idempotent retry command for alerts without a message reference in `backend/src/student-attendance/application/attendance-alert-retry.command.ts`
- [ ] T056 [US3] Implement settings, alert history, and own-alert controllers with `no-store`, pagination, and delivery-state filter in `backend/src/student-attendance/api/attendance-settings.controller.ts` and `backend/src/student-attendance/api/attendance-alerts.controller.ts`
- [ ] T057 [US3] Build the threshold settings page and alert history page with effective values, version history, and delivery outcome text in `frontend/src/features/student-attendance/pages/attendance-settings-page.tsx` and `frontend/src/features/student-attendance/pages/attendance-alert-history-page.tsx`
- [ ] T058 [P] [US3] Add the settings and alert hooks plus the delivery badge with non-color meaning in `frontend/src/features/student-attendance/hooks/use-attendance-settings.ts`, `frontend/src/features/student-attendance/hooks/use-attendance-alerts.ts`, and `frontend/src/features/student-attendance/components/alert-delivery-badge.tsx`
- [ ] T059 [P] [US3] Add the Playwright alert journey for the one-alert rule, recovery and new drop, raised threshold, threshold boundary, and delivery failure in `frontend/e2e/attendance/alerts.spec.ts`

**Checkpoint**: User Stories 1–3 work independently; an alert is a single, reproducible, threshold-snapshotted record.

---

## Phase 6: User Story 4 - Correct Attendance and Absorb Calendar Changes (Priority: P4)

**Goal**: An authorized corrector changes an approved value with a reason while the prior value stays readable, and the percentage follows the current Published calendar without rewriting history.

**Independent Test**: Correct Present to Absent with a reason and verify the superseded version, the recalculated percentage, and at most one alert; publish a newer revision that adds and then removes a holiday and verify eligibility and history.

### Tests for User Story 4 (REQUIRED, write first and observe failing)

- [ ] T060 [P] [US4] Integration tests for a reasoned correction, prior-version readability, pending and rejected correction rejection, closed-session denial, and calendar holiday addition and removal recalculation in `backend/test/integration/attendance-corrections.spec.ts`
- [ ] T061 [P] [US4] Authorization and concurrency tests for `attendance.correct` independent of `attendance.approve`, recorder-without-correction denial, a denial audit event, and two concurrent corrections yielding one accepted and one `409 stale_version` in `backend/test/authorization/attendance-corrections.spec.ts` and `backend/test/concurrency/attendance-corrections.spec.ts`
- [ ] T062 [P] [US4] Contract tests for the correction response, the superseded reference, and the history labels in `backend/test/contract/attendance-corrections.contract.spec.ts`

### Implementation for User Story 4

- [ ] T063 [US4] Implement the correction service: Approved-only, required reason, supersede insert, percentage recalculation, alert-state re-evaluation through the evaluator from T052, and `attendance.corrected` audit in one transaction in `backend/src/student-attendance/application/attendance-corrections.service.ts`
- [ ] T064 [US4] Implement the corrections controller with version check and `409 invalid_status_transition` for non-approved records in `backend/src/student-attendance/api/attendance-corrections.controller.ts`
- [ ] T065 [US4] Add superseded and rejected history labels and the correction dialog with a required reason in `frontend/src/features/student-attendance/components/correction-dialog.tsx`
- [ ] T066 [P] [US4] Add the Playwright correction and calendar-revision journeys in `frontend/e2e/attendance/corrections.spec.ts`

**Checkpoint**: All four stories work independently; corrections and calendar revisions preserve history.

---

## Phase 7: Polish & Cross-Cutting Concerns

**Purpose**: Accessibility, scale, evidence, and documentation across all stories.

- [ ] T067 [P] Add the attendance accessibility journeys for student view, approval, rejection, correction, settings, alert history, denial, and read-only states at every documented viewport, with 200% text and 400% reflow, in `frontend/e2e/attendance/accessibility.spec.ts`
- [ ] T068 [P] Add the scale fixture verifier and scale tests for 200 classes, 5,000 students, 90 dates per session, two sessions, 2-second views, and coherent alert history in `backend/test/scale/attendance.spec.ts`
- [ ] T069 [P] Write the SC-001 approver (12 participants, 11/12) and SC-008 student (20 participants, 19/20) usability and comprehension protocol with prepared data and evidence template in `docs/verification/student-attendance-usability.md`
- [ ] T070 [P] Write the approver and student procedure, including percentage arithmetic, eligible dates, threshold snapshots, correction, and alert semantics, in `docs/student-attendance.md`
- [ ] T071 Run every quickstart scenario end to end and record release evidence, including any checks that could not run, in `docs/verification/student-attendance-release.md`
- [ ] T072 [P] Add the ACD-05 traceability and scope-audit notes proving no capture, device, staff, examination, mark, result, subject, section, or timetable behavior exists in `docs/verification/student-attendance-traceability.md` and `docs/verification/student-attendance-scope-audit.md`
- [ ] T073 Refactor the decision, evaluation, and correction paths after all suites pass, keeping the percentage, episode, and audit tests green; polish-only with no requirement mapping by design in `backend/src/student-attendance/application/`

---

## Dependencies & Execution Order

### Phase Dependencies

- **Setup (Phase 1)**: starts immediately.
- **Foundational (Phase 2)**: depends on Setup; blocks all user stories.
- **US1 (Phase 3)**: depends on Phase 2; no other story dependency; MVP.
- **US2 (Phase 4)**: depends on Phase 2 and the record identity from US1; can start after T015 and T023.
- **US3 (Phase 5)**: depends on Phase 2, US1 decisions, and the US2 percentage derivation (T036–T038).
- **US4 (Phase 6)**: depends on Phase 2, US1 record versions, the US2 percentage, and the US3 alert state.
- **Polish (Phase 7)**: depends on all desired stories.

### User Story Dependencies

| Story | Depends on | Why |
|---|---|---|
| US1 | Foundational only | Approval needs records, audit, and read ports |
| US2 | US1 record identity | A percentage is computed over current record versions |
| US3 | US1 decisions and US2 percentage | An alert evaluates the approved percentage |
| US4 | US1, US2, US3 | A correction supersedes a decided version and re-evaluates the percentage and episode |

### Within Each User Story

- Tests MUST be written and observed failing before implementation.
- Domain guards before services; repositories before controllers; backend before frontend.
- Contract tests before the controller they validate.
- Each story completes and is validated independently before the next priority begins.

### Parallel Opportunities

- Setup tasks T002–T006 run in parallel after T001.
- Foundational tasks T008–T017 run in parallel after T007, except where a port consumes another task.
- All US1 test tasks T018–T022 run in parallel; T029 and T030 run in parallel after T028.
- All US2 test tasks T032–T035 run in parallel; T041 and T042 run in parallel.
- All US3 test tasks T043–T047 run in parallel; T058 and T059 run in parallel.
- All US4 test tasks T060–T062 run in parallel; T066 runs alongside T065.
- Polish tasks T067–T070 and T072 run in parallel.

**Ordering note**: T025, T052, T053, T054, and T063 touch shared decision, correction, and alert-evaluation files after their base services exist; run them in numeric order within their story and do not mark them `[P]`.

---

## Parallel Examples

```text
# US1 tests together, before implementation
Task: "Contract tests for records and approvals in backend/test/contract/attendance-approval.contract.spec.ts"
Task: "Integration tests for batch approval and invalid dates in backend/test/integration/attendance-approval.spec.ts"
Task: "Authorization matrix tests in backend/test/authorization/attendance-approval.spec.ts"
Task: "Concurrency tests for two approvers in backend/test/concurrency/attendance-approval.spec.ts"
Task: "Audit tests including denial evidence in backend/test/audit/attendance-approval.spec.ts"

# US3 tests together
Task: "Episode and threshold unit tests in backend/test/unit/attendance-alert-episode.spec.ts"
Task: "Alert integration tests including raised threshold in backend/test/integration/attendance-alerts.spec.ts"
Task: "Alert authorization tests including own-alert isolation in backend/test/authorization/attendance-alerts.spec.ts"
Task: "Alert concurrency tests in backend/test/concurrency/attendance-alerts.spec.ts"
```

---

## Implementation Strategy

### MVP First (User Story 1 only)

1. Complete Phase 1: Setup.
2. Complete Phase 2: Foundational, including migration 0007 and the audit unit of work.
3. Complete Phase 3: US1, tests first.
4. **STOP and VALIDATE**: approve, reject, deny, and reproduce the batch conflict independently.
5. Demo or deploy the approval MVP.

### Incremental Delivery

1. Setup + Foundational → approval-ready foundation.
2. US1 → approval MVP, including the class percentage display.
3. US2 → approved attendance and session-to-date percentage.
4. US3 → low-attendance alerts with one-per-episode behavior and wired evaluation.
5. US4 → reasoned corrections and calendar-revision absorption.
6. Polish → accessibility, scale, and evidence.

### Parallel Team Strategy

- One developer completes Setup and Foundational.
- Then: developer A on US1, developer B on US2 domain and aggregate, developer C on US3 threshold and episode rules, developer D on US4 correction chain and frontend shells.
- Integrate at each checkpoint; re-run the affected story tests after any shared-path change.

---

## ACD-05 Traceability

| Requirement area | Spec requirements | Tasks |
|---|---|---|
| Scope and access | FR-001–FR-008 | T001, T007, T014, T020, T034, T045, T061 |
| Records, values, statuses | FR-009–FR-011, FR-015 | T007, T008, T015, T023, T025, T026, T060, T063 |
| Approval, rejection, date rules | FR-012–FR-014, FR-018 | T019, T021, T024, T025, T027 |
| Viewing attendance | FR-019–FR-024 | T026, T028, T029, T037–T040 |
| Percentage calculation | FR-025–FR-034 | T032–T039 |
| Threshold and alerts | FR-035–FR-043 | T043–T059 |
| Corrections and history | FR-016–FR-018 | T060–T065 |
| Validation, audit, UX, localization | FR-044–FR-052 | T002, T003, T013, T016, T022, T047, T053, T056, T067, T070 |
| Measurable outcomes | SC-001–SC-012 | T067, T068, T069, T071, T072 |

### Success-criterion coverage

| Criterion | Tasks |
|---|---|
| SC-001 | T069, T071 |
| SC-002 | T032, T033 |
| SC-003 | T043, T044, T059 |
| SC-004 | T044, T046, T059 |
| SC-005 | T020, T034, T045, T061 |
| SC-006 | T022, T047 |
| SC-007 | T019, T022, T044 |
| SC-008 | T069, T071 |
| SC-009 | T067 |
| SC-010 | T072 |
| SC-011 | T068 |
| SC-012 | T044, T068 |

---

## Analysis Findings Resolved

| Finding | Resolved by |
|---|---|
| C1 | T054 wires evaluation into decisions; T063 wires it into corrections |
| C2 | Plan SC-008 sample is 20 students with 19 correct (95%) |
| C3 | T050 threshold and minimum audit; T053 alert and delivery audit; T044, T045, T047 assert it |
| C4 | Spec FR-023 now names the correction capability only |
| I1 | Spec FR-012 and Assumptions require an Active session; T019 and T031 test it |
| C5 | T028 and T029 display class percentages with counts |
| C6 | T022, T034, T045, T061 assert denial audit evidence |
| C7 | T044 tests a raised threshold producing one alert |
| C8 | T044 and T052 cover the final eligible working date before closure |
| C9 | `contracts/academic-calendar-event.schema.json` and `contracts/settings-read.schema.json` added; T009/T010 consume them |
| C10 | T045 proves own-alert isolation |
| D1 | T028 merged into T025, with ordering notes |
| I2 | Research R6 states commit-then-enqueue, matching R11 and the plan |
| T1 | Spec uses counted approved-date count and awaiting-approval count with an explicit API mapping |
| U1 | T073 is marked polish-only with no requirement mapping |

---

## Notes

- Run the failing test first for every story phase; a story is not started until its tests are red for the intended reason.
- Keep all contract references under `specs/007-student-attendance-ACD05/contracts/`.
- Do not add attendance capture, device attendance, staff attendance, examinations, marks, results, subjects, sections, or timetable behavior in any task.
- Every sensitive change commits with its audit event in one transaction; an audit failure aborts the change.
- Commit after each task or logical group, and stop at every checkpoint to validate the story independently.
