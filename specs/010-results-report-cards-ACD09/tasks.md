# Tasks: Results and Report Cards

**Input**: Design documents from `/specs/010-results-report-cards/`

## Phase 1: Setup (Shared Infrastructure)

- [ ] T001 Create project structure per implementation plan
- [ ] T002 Initialize PHP project with necessary framework dependencies
- [ ] T003 [P] Configure linting, formatting, and test tools (PHPUnit)

---

## Phase 2: Foundational (Blocking Prerequisites)

**Purpose**: Core infrastructure that MUST be complete before ANY user story can be implemented

- [ ] T004a Setup database schema for `result_batches` table (PK id, term, grade_level, section, status enum, calculated_at, published_at, created_by, timestamps; indexes on status+term)
- [ ] T004b Setup database schema for `paper_marks` table (PK id, student_id, batch_id, paper_code, obtained_marks, maximum_marks, status enum, exempt boolean, exempt_signoff_by, weightage, timestamps; UNIQUE student_id+batch_id+paper_code; FK batch_id→result_batches)
- [ ] T004c Setup database schema for `report_card_versions` table (PK id, batch_id, student_id, version_number, status enum, aggregated_percentage, aggregate_grade_letter, aggregate_grade_point, published_at, superseded_by_version_id, correction_reason, timestamps; FK batch_id→result_batches, student_id→students)
- [ ] T004d Setup database schema for `result_audit_events` table (PK id, batch_id, version_id, actor_id, action enum, target_resource, target_id, previous_state, new_state, reason, timestamp, ip_address, user_agent; append-only enforcement; indexes on actor_id, target_id, timestamp)
- [ ] T004e Setup database schema for `student_guardian_links` table (PK id, student_id, guardian_id, relationship, is_verified, can_view_published_results, timestamps; UNIQUE student_id+guardian_id; indexes on guardian_id+can_view_published_results)
- [ ] T005 [P] Implement authentication/authorization framework with 6 granular capabilities (results:calculate, results:review, results:approve, results:publish, results:correct, results:view) per FR-002/FR-003
- [ ] T006 [P] Setup API routing and middleware structure for Results module
- [ ] T007 Implement append-only audit logging service in src/results/audit.php (immutable enforcement via DB triggers/permissions per Constitution VI)
- [ ] T008 Setup environment configuration management (Database, Notification Channels)
- [ ] T009 Implement session state validation in src/results/session.php (enforce read-only for Archived/Closed sessions per FR-020)
- [ ] T010 Implement transaction boundaries for calculation/publication in src/results/transaction.php (SC-012: atomic operations with rollback)
- [ ] T011 [P] Integration test for transaction rollback in tests/integration/results/test_rollback.php

**Checkpoint**: Foundation ready - user story implementation can now begin in parallel

---

## Phase 3: User Story 1 - Result Calculation (Priority: P1)

**Goal**: Implement calculation of aggregate percentage, grade, and ranking with mid-term enrollment handling.

**Independent Test**: Verify calculation logic for a class batch against expected manual results (including Exempt papers).

### Tests for User Story 1

- [ ] T012 [P] [US1] Unit test for percentage aggregation in tests/unit/results/test_calculation.php
- [ ] T013 [P] [US1] Unit test for exempt paper handling in tests/unit/results/test_exemption.php
- [ ] T014 [P] [US1] Unit test for grading letter assignment in tests/unit/results/test_grading.php

### Implementation for User Story 1

- [ ] T015 [P] [US1] Implement ResultBatch model in src/models/ResultBatch.php
- [ ] T016 [P] [US1] Implement PaperMark model in src/models/PaperMark.php
- [ ] T017 [US1] Implement CalculationService in src/results/calculation.php (logic: aggregate percentage, half-up rounding, exempt handling)
- [ ] T018 [US1] Implement GradeRankingService in src/results/grading.php (logic: grade letter assignment, class ranking toggle)

**Checkpoint**: Calculation logic is functional and tested independently

---

## Phase 4: User Story 2 - Review & Approval (Priority: P2)

**Goal**: Result review and approval workflow with state transitions.

**Independent Test**: Verify approval workflow moves status from Draft to Approved.

### Tests for User Story 2

- [ ] T019 [P] [US2] Unit test for state transition (Draft -> Approved) in tests/unit/results/test_workflow.php

### Implementation for User Story 2

- [ ] T020 [US2] Implement ApprovalService in src/results/review.php
- [ ] T021 [US2] Implement ResultAuditEvent integration for approval in src/results/review.php

**Checkpoint**: Approval workflow functional and audit events captured

---

## Phase 5: User Story 3 - Report Card Generation (Priority: P3)

**Goal**: Report card rendering for students and guardian access control.

**Independent Test**: Verify report card displays correct numeric marks/percentages and grades for a student.

### Tests for User Story 3

- [ ] T022 [P] [US3] Integration test for report card data loading in tests/integration/results/test_report.php

### Implementation for User Story 3

- [ ] T023 [P] [US3] Implement ReportCardVersion model in src/models/ReportCardVersion.php
- [ ] T024 [US3] Implement ReportCardService in src/results/report.php (rendering logic)
- [ ] T025 [US3] Implement GuardianAccessService in src/students/access.php (visibility check based on STU-02)

**Checkpoint**: Report cards generate and authorized guardians can view

---

## Phase 6: User Story 4 - Publication & Notifications (Priority: P4)

**Goal**: Publish results, trigger notifications, and portal alerts.

**Independent Test**: Verify publishing triggers notifications for authorized guardians.

### Tests for User Story 4

- [ ] T026 [P] [US4] Integration test for publication notification flow in tests/integration/results/test_publish.php

### Implementation for User Story 4

- [ ] T027 [US4] Implement PublishService in src/results/publish.php (publish action + audit event with publisher ID, timestamp per FR-014)
- [ ] T028 [US4] Implement NotificationService (SMS/Email/WhatsApp) in src/results/notifications.php

**Checkpoint**: Publication triggers notifications as expected

---

## Phase 7: User Story 4 - Correction & Versioning (Priority: P3)

**Goal**: Handle mark correction with audit trail and versioning.

**Independent Test**: Verify correction creates new version and supersedes previous version.

### Tests for User Story 4

- [ ] T029 [P] [US4] Integration test for correction versioning in tests/integration/results/test_correction.php

### Implementation for User Story 4

- [ ] T030 [US4] Implement CorrectionService in src/results/correction.php
- [ ] T031 [US4] Implement version management logic (Supersede) in src/results/correction.php (new version + supersede prior + audit event with corrector ID, timestamp, reason per FR-018)

**Checkpoint**: Corrected report cards are properly versioned and audit trail is complete

---

## Phase 8: Polish & Cross-Cutting Concerns

- [ ] T032 [P] Documentation updates in docs/
- [ ] T033 Code cleanup and refactoring
- [ ] T034 Performance optimization for large-scale queries (SC-010)
- [ ] T035 [P] Additional integration tests in tests/integration/
- [ ] T036 Security hardening for API endpoints
- [ ] T037 Run quickstart.md validation
- [ ] T038 [P] Accessibility test for WCAG 2.2 AA compliance in tests/accessibility/results/test_wcag.php
- [ ] T039 Implement keyboard navigation and ARIA labels in src/results/report.php (FR-021, SC-011)
- [ ] T040 [P] Screen reader contrast validation in tests/accessibility/results/test_contrast.php
- [ ] T041 [P] Scope validation test - verify zero ACD-07/ACD-05/FEE-/STF- code in src/results/ in tests/unit/results/test_scope_boundary.php

---

## Dependencies & Execution Order

### Phase Dependencies
- Setup (Phase 1)
- Foundational (Phase 2) - BLOCKS all stories (T001-T011)
- User Stories (Phase 3-7) - Can proceed independently after Foundation
- Polish (Phase 8) - Depends on all stories

### Within Each User Story
- Tests FIRST (if applicable) -> Models -> Services -> Endpoints/Logic

### Task Renumbering Note
- Phase 2 now includes T001-T011 (was T001-T008)
- Phase 3 (US1) tasks: T012-T018
- Phase 4 (US2) tasks: T019-T021
- Phase 5 (US3) tasks: T022-T025
- Phase 6 (US4 Publication) tasks: T026-T028
- Phase 7 (US4 Correction) tasks: T029-T031
- Phase 8 (Polish) tasks: T032-T041
