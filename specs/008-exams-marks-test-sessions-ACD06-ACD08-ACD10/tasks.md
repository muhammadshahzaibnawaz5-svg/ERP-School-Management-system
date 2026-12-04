# Tasks: Examination Setup, Test Sessions, and Marks Approval

**Feature Branch**: `008-exams-marks-test-sessions` | **Date**: 2026-12-04

---

## Phase 1: Setup (Shared Infrastructure)

**Purpose**: Project initialization and basic structure

- [ ] T001 Create project structure per implementation plan
- [ ] T002 Initialize exams-marks NestJS module in backend/src/modules/exams-marks
- [ ] T003 [P] Configure linting and formatting for new module

---

## Phase 2: Foundational (Blocking Prerequisites)

**Purpose**: Core infrastructure that MUST be complete before ANY user story can be implemented

- [ ] T004 Setup database schema and migration (ExaminationEvent, ExamPaper, TestSession, MarksBatch, StudentMarkRecord, MarkRecordVersion) in backend/prisma/migrations/0008_exams_marks_test_sessions
- [ ] T005 [P] Implement authorization guards for 8 capabilities (`exam:setup`, `test_session:manage`, `marks:entry`, `marks:submit`, `marks:approve`, `marks:correct`, `marks:publish`, `marks:view`) in backend/src/auth/exams-marks.guard.ts
- [ ] T006 [P] Setup API routing and error handling for exams-marks module in backend/src/modules/exams-marks/exams-marks.controller.ts
- [ ] T007 [P] Implement base audit event logging boundary integration in backend/src/audit/exams-marks-audit.service.ts
- [ ] T008 [P] Implement academic-structure read port client (calendar, offerings, sessions) in backend/src/ports/academic-structure.client.ts
- [ ] T009 [P] Implement student-directory read port client (roster membership) in backend/src/ports/student-directory.client.ts
- [ ] T010 [P] Implement notification port client (MSG-01/02) in backend/src/ports/notification.client.ts
- [ ] T011 [P] Implement settings-read port client (timezone, locale) in backend/src/ports/settings.client.ts
- [ ] T012 [P] Implement audit service integration in backend/src/ports/audit.client.ts

---

## Phase 3: User Story 1 - Examination Setup and Scheduling (Priority: P1) 🏁 MVP

**Goal**: Exam Administrators configure, schedule, and publish formal exam events and papers with automated conflict validation.

**Independent Test**: Create examination event, add papers for 2 subjects, validate against holiday and room/time conflict, publish schedule.

### Tests for User Story 1 (Write FIRST - Test-First per Principle VIII)

- [ ] T013 [P] [US1] Contract test: POST /api/v1/examinations in tests/contract/examination-api.test.ts
- [ ] T014 [P] [US1] Contract test: POST /api/v1/examinations/{id}/papers in tests/contract/exam-paper-api.test.ts
- [ ] T015 [P] [US1] Integration test: Schedule conflict detection (room + class/section) in tests/integration/conflict-validation.test.ts
- [ ] T016 [P] [US1] Integration test: Calendar holiday validation in tests/integration/calendar-validation.test.ts
- [ ] T017 [P] [US1] Authorization test: exam:setup permit/deny matrix in tests/auth/exam-setup-auth.test.ts
- [ ] T018 [P] [US1] Unit test: Exam paper validation (max marks > 0, threshold <= max) in tests/unit/exam-paper-validation.test.ts

### Implementation for User Story 1

- [ ] T019 [P] [US1] Create ExaminationEvent model with fields: id, school_id, academic_session_id, title, exam_code, exam_category, start_date, end_date, target_classes, status, created_by, timestamps in backend/src/models/examination-event.ts
- [ ] T020 [P] [US1] Create ExamPaper model with fields: id, examination_event_id, subject_id, offering_ids, title, exam_date, start_time, end_time, venue_room, maximum_marks, passing_threshold, weightage_percentage, timestamps in backend/src/models/exam-paper.ts
- [ ] T021 [US1] Implement ConflictValidationService (unified ExamPaper + TestSession room/class-time overlap) in backend/src/services/conflict-validation.service.ts
- [ ] T022 [US1] Implement CalendarValidationService (FR-009: holiday/non-working day check) in backend/src/services/calendar-validation.service.ts
- [ ] T023 [US1] Implement ExamManagementService (create/edit/publish, FR-011/FR-012 lock on publish) in backend/src/services/exam-management.service.ts
- [ ] T024 [US1] Implement ExaminationController (endpoints for event/paper CRUD, publish) in backend/src/controllers/examination.controller.ts

---

## Phase 4: User Story 2 - Test Sessions Setup and Management (Priority: P1)

**Goal**: Exam Coordinators and teachers configure and manage routine test sessions.

**Independent Test**: Create Test Session, activate, verify marks entry enabled, transition to Completed, verify entry closure without auto-submit.

### Tests for User Story 2

- [ ] T025 [P] [US2] Contract test: POST /api/v1/test-sessions in tests/contract/test-session-api.test.ts
- [ ] T026 [P] [US2] Integration test: Test session lifecycle (Draft→Active→Completed→Archived) in tests/integration/test-session-lifecycle.test.ts
- [ ] T027 [P] [US2] Integration test: Completed status closes entry window (FR-016a) in tests/integration/test-session-completion.test.ts
- [ ] T028 [P] [US2] Authorization test: test_session:manage permit/deny matrix in tests/auth/test-session-auth.test.ts
- [ ] T029 [P] [US2] Unit test: Test session validation (max_marks > 0, threshold <= max, date in session) in tests/unit/test-session-validation.test.ts

### Implementation for User Story 2

- [ ] T030 [P] [US2] Create TestSession model with fields: id, school_id, academic_session_id, offering_id, subject_id, title, test_category, test_date, maximum_marks, passing_threshold, description, status, created_by, timestamps in backend/src/models/test-session.ts
- [ ] T031 [US2] Implement TestSessionService (CRUD, activate, complete with FR-016a logic) in backend/src/services/test-session.service.ts
- [ ] T032 [US2] Implement TestSessionController (endpoints for CRUD, state transitions) in backend/src/controllers/test-session.controller.ts

---

## Phase 5: User Story 3 - Marks Submission, Validation, and Draft Management (Priority: P2)

**Goal**: Teachers enter, save, and submit marks batches with full roster validation.

**Independent Test**: Enter marks for roster (Present/Absent/Exempt), attempt partial submit (blocked), complete and submit batch.

### Tests for User Story 3

- [ ] T033 [P] [US3] Contract test: POST /api/v1/marks/batches in tests/contract/marks-batch-api.test.ts
- [ ] T034 [P] [US3] Integration test: Roster completeness validation (FR-022) in tests/integration/roster-completeness.test.ts
- [ ] T035 [P] [US3] Integration test: Draft save vs Submit state transitions in tests/integration/marks-draft-submit.test.ts
- [ ] T036 [P] [US3] Unit test: Score validation (0 to max_marks, 2 decimals, FR-018) in tests/unit/score-validation.test.ts
- [ ] T037 [P] [US3] Unit test: Absent = 0/Fail, Exempt = excluded from aggregates (FR-019, FR-020) in tests/unit/absent-exempt-logic.test.ts
- [ ] T038 [P] [US3] Authorization test: marks:entry + marks:submit permit/deny matrix in tests/auth/marks-entry-auth.test.ts

### Implementation for User Story 3

- [ ] T039 [P] [US3] Create MarksBatch model with fields: id, assessment_type, assessment_id, offering_id, teacher_id, status, submitted_at, approved_at, rejected_at, rejection_reason, published_at, published_by, timestamps in backend/src/models/marks-batch.ts
- [ ] T040 [P] [US3] Create StudentMarkRecord model with fields: id, marks_batch_id, assessment_type, assessment_id, student_id, score, participation_status (Present/Absent/Exempt), passing_status (Pass/Fail/Exempt), status_flag (Draft/Submitted/Approved/Rejected), version, superseded_at, superseded_by_id, entering_actor_id, entry_timestamp, timestamps in backend/src/models/student-mark-record.ts
- [ ] T041 [US3] Implement MarksEntryService (validation, roster lookup via student-directory port, draft save, submit with completeness check) in backend/src/services/marks-entry.service.ts
- [ ] T042 [US3] Implement MarksController (endpoints for draft save, submit, batch retrieval) in backend/src/controllers/marks.controller.ts

---

## Phase 6: User Story 4 - Marks Approval, Rejection, and Post-Approval Correction (Priority: P2)

**Goal**: Approvers approve/reject batches atomically; Correctors perform audited corrections with versioning.

**Independent Test**: Approve batch → locked; Reject batch → revert to Draft; Correct approved record → new version + audit log.

### Tests for User Story 4

- [ ] T043 [P] [US4] Contract test: POST /api/v1/marks/batches/{id}/approve in tests/contract/approval-api.test.ts
- [ ] T044 [P] [US4] Contract test: POST /api/v1/marks/batches/{id}/publish in tests/contract/publication-api.test.ts
- [ ] T045 [P] [US4] Integration test: Batch approval locks entries (FR-025) in tests/integration/batch-approval-lock.test.ts
- [ ] T046 [P] [US4] Integration test: Batch rejection reverts to Draft with reason (FR-027) in tests/integration/batch-rejection.test.ts
- [ ] T047 [P] [US4] Integration test: Publication makes marks visible to students (FR-025a, SC-007a) in tests/integration/publication-visibility.test.ts
- [ ] T048 [P] [US4] Integration test: Correction creates version, preserves superseded (FR-031, SC-006) in tests/integration/correction-versioning.test.ts
- [ ] T049 [P] [US4] Unit test: Approver cannot modify scores (FR-028) in tests/unit/approver-restrictions.test.ts
- [ ] T050 [P] [US4] Authorization test: marks:approve, marks:publish, marks:correct permit/deny matrix in tests/auth/marks-approval-auth.test.ts
- [ ] T051 [P] [US4] Integration test: Transaction rollback on failure (SC-011) in tests/integration/transaction-rollback.test.ts

### Implementation for User Story 4

- [ ] T052 [P] [US4] Create MarkRecordVersion model with fields: id, student_mark_record_id, corrected_by, previous_score, new_score, previous_status, new_status, correction_reason, timestamps in backend/src/models/mark-version.ts
- [ ] T053 [US4] Implement ApprovalService (atomic approve/reject, batch lock, audit event) in backend/src/services/approval.service.ts
- [ ] T054 [US4] Implement PublicationService (FR-025a: separate publish step, student visibility, audit) in backend/src/services/publication.service.ts
- [ ] T055 [US4] Implement CorrectionService (versioned correction, reason validation, pass/fail recalc FR-032, audit) in backend/src/services/correction.service.ts
- [ ] T056 [US4] Implement MarksApprovalController (endpoints for approve, reject, publish, correct) in backend/src/controllers/marks-approval.controller.ts

---

## Phase 7: Polish & Cross-Cutting Concerns

**Purpose**: Improvements affecting multiple user stories

- [ ] T057 [P] Update API documentation in docs/api/exams-marks.md
- [ ] T058 [P] Implement student portal view for approved/published marks in frontend/src/components/marks/student-view.tsx
- [ ] T059 Implement performance optimization for assessment queries (target SC-009: p95 < 2s for 50k records) in backend/src/services/query-optimization.service.ts
- [ ] T060 [P] Accessibility audit: WCAG 2.2 AA compliance for exam scheduling, test session, marks entry, approval UIs (SC-010) in tests/a11y/
- [ ] T061 [P] Usability test: Admin config multi-paper exam in ≤5 min (SC-001) in tests/usability/admin-config.test.ts
- [ ] T062 Run end-to-end validation scenarios from quickstart.md

---

## Dependencies & Execution Order

### Phase Dependencies

- **Setup (Phase 1)**: No dependencies
- **Foundational (Phase 2)**: Depends on Phase 1 — BLOCKS all user stories
- **User Stories (Phases 3-6)**: All depend on Phase 2 completion
  - US1 and US2 can run in parallel after Phase 2
  - US3 depends on US1/US2 (needs exam papers/test sessions to exist)
  - US4 depends on US3 (needs submitted marks batches)
- **Polish (Phase 7)**: Depends on desired user stories complete

### Within Each User Story

1. **Tests FIRST** (marked [P]) — write and verify they FAIL
2. **Models** (marked [P]) — independent entity definitions
3. **Services** — depend on models + port clients
4. **Controllers** — depend on services
5. **Story complete** — independent test passes

---

## Parallel Execution Examples

```bash
# Phase 2: All port clients in parallel
T008, T009, T010, T011, T012

# US1 Tests in parallel (after Phase 2)
T013, T014, T015, T016, T017, T018

# US1 Models in parallel
T019, T020

# US3 Tests in parallel
T033, T034, T035, T036, T037, T038
```

---

## Implementation Strategy

### MVP (User Story 1 + 2 only)
1. Phase 1 → Phase 2 → Phase 3 (US1) → Phase 4 (US2)
2. Validate: Exam setup + Test sessions work independently
3. Deploy demo

### Full Feature (Incremental)
1. Add Phase 5 (US3) → Validate marks submission
2. Add Phase 6 (US4) → Validate approval/correction/publication
3. Add Phase 7 → Production ready