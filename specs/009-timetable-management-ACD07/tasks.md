---
description: "Task list for Timetable Management (ACD-07)"
---

# Tasks: Timetable Management

**Input**: Design documents from `/specs/009-timetable-management/`
**Prerequisites**: plan.md (required), spec.md (required for user stories), research.md, data-model.md, contracts/, quickstart.md

**Tests**: TDD is REQUIRED for this feature. Write each test task before its corresponding implementation task, confirm the test fails for the expected reason, then implement the minimum code to pass.

**Organization**: Tasks are grouped by user story to enable independent implementation and testing of each story.

## Format: `[ID] [P?] [Story] Description`

- **[P]**: Can run in parallel (different files, no dependencies)
- **[Story]**: Which user story this task belongs to (e.g., US1, US2, US3)
- Every task includes an exact file path

## Path Conventions

- **Source**: `src/modules/academics/timetable/`
- **Tests**: `tests/academics/timetable/`
- **Docs**: `docs/academics/`

## Phase 1: Setup (Shared Infrastructure)

**Purpose**: Create the module structure and traceability scaffolding for ACD-07.

- [ ] T001 Create timetable module source and test directory structure per plan in `src/modules/academics/timetable/` and `tests/academics/timetable/`
- [ ] T002 [P] Create ACD-07 traceability and module ownership documentation scaffold in `docs/academics/timetable-management.md`
- [ ] T003 [P] Create shared test fixtures for approved academic entities (Class/Section, Subject, Teacher) in `tests/academics/timetable/fixtures/academic-entities.fixture.ts`

---

## Phase 2: Foundational (Blocking Prerequisites)

**Purpose**: Core domain, permission, validation, and integration scaffolding that MUST be complete before any user story work.

**⚠️ CRITICAL**: No user story work can begin until this phase is complete.

- [ ] T004 Define timetable domain types and status enum (`Draft`, `Published`) in `src/modules/academics/timetable/models/timetable.types.ts`
- [ ] T005 [P] Create Timetable model with fields (id UUID PK, classId UUID FK, title required, effectiveDate required, status Draft|Published required, createdBy UUID FK, createdAt required timestamp) in `src/modules/academics/timetable/models/timetable.model.ts`
- [ ] T006 [P] Create TimetableSlot model with required fields (id UUID PK, timetableId UUID FK, subjectId UUID FK, teacherId UUID FK, timeSlot required) in `src/modules/academics/timetable/models/timetable-slot.model.ts`
- [ ] T007 [P] Create academic structure integration adapter for approved Class/Section, Subject, and Teacher lookups in `src/modules/academics/timetable/integrations/academic-structure.adapter.ts`
- [ ] T008 [P] Create timetable repository contract for per-class timetable persistence and slot storage in `src/modules/academics/timetable/repositories/timetable.repository.ts`
- [ ] T009 Implement permission guard enforcing write access for Admin and Timetable Coordinator only (all authenticated roles may read subject to status rules) in `src/modules/academics/timetable/guards/timetable-permission.guard.ts`
- [ ] T010 Implement conflict validator enforcing only class time-overlap and teacher time-overlap rejection rules in `src/modules/academics/timetable/validators/timetable-conflict.validator.ts`
- [ ] T011 Implement shared audit logging service for immutable event tracking in `src/modules/academics/timetable/services/audit.service.ts`
- [ ] T012 Implement schema-based input validation framework for timetable payloads in `src/modules/academics/timetable/validators/timetable-schema.validator.ts`
- [ ] T013 Create timetable service scaffold with create/view/update method signatures and dependency wiring in `src/modules/academics/timetable/services/timetable.service.ts`
- [ ] T014 Create timetable API controller scaffold for create/view/update routes in `src/modules/academics/timetable/api/timetable.controller.ts`
- [ ] T015 Create module export barrel for timetable components in `src/modules/academics/timetable/index.ts`

**Checkpoint**: Foundation ready - user story implementation can now begin.

---

## Phase 3: User Story 1 - Create Timetable (Priority: P1) 🎯 MVP

**Goal**: Allow Admin or Timetable Coordinator to create a Draft timetable for a Class/Section with valid, non-overlapping slots.

**Independent Test**: As an authorized user, submit a valid per-class timetable with subject/teacher/timeSlot slots and confirm it is persisted as Draft; submit overlapping or unauthorized requests and confirm rejection with clear errors.

### Tests for User Story 1 (TDD - write first, ensure FAIL before implementation) ⚠️

- [ ] T016 [P] [US1] Write permission unit tests for create access (Admin allowed, Timetable Coordinator allowed, unauthorized role denied) in `tests/academics/timetable/unit/timetable-permission.guard.spec.ts`
- [ ] T017 [P] [US1] Write conflict-validation unit tests for create (reject class time-overlap, reject teacher time-overlap, allow non-overlapping slots) in `tests/academics/timetable/unit/timetable-conflict.validator.spec.ts`
- [ ] T018 [P] [US1] Write contract tests for `POST /timetables` success (201) and conflict/validation failure (400) per contract in `tests/academics/timetable/contract/create-timetable.contract.spec.ts`
- [ ] T019 [P] [US1] Write integration test for create flow (authorized Draft creation, unauthorized denial, overlap rejection) in `tests/academics/timetable/integration/create-timetable.spec.ts`

### Implementation for User Story 1

- [ ] T020 [US1] Implement create validation rules (required classId/title/effectiveDate/slots; each slot requires subjectId, teacherId, timeSlot, class context) in `src/modules/academics/timetable/validators/timetable-conflict.validator.ts`
- [ ] T021 [US1] Implement academic-structure existence checks for class/section, subject, and teacher references in `src/modules/academics/timetable/integrations/academic-structure.adapter.ts`
- [ ] T022 [US1] Implement timetable repository create/persist methods for Timetable and TimetableSlot records in `src/modules/academics/timetable/repositories/timetable.repository.ts`
- [ ] T023 [US1] Implement `createTimetable` service flow (permission check, entity validation, conflict check, persist as Draft, return result) in `src/modules/academics/timetable/services/timetable.service.ts`
- [ ] T024 [US1] Emit audit event on successful timetable creation in `src/modules/academics/timetable/services/timetable.service.ts`
- [ ] T025 [US1] Implement `POST /timetables` controller endpoint with 201/400/403 responses and clear conflict error payloads in `src/modules/academics/timetable/api/timetable.controller.ts` (includes schema validation)
- [ ] T026 [US1] Add create-flow audit-safe error/log messages (no sensitive data) for timetable creation in `src/modules/academics/timetable/services/timetable.service.ts`

**Checkpoint**: User Story 1 is independently functional and testable (MVP).

---

## Phase 4: User Story 2 - View Timetable (Priority: P2)

**Goal**: Allow authorized users to view timetables by class or teacher, with Draft timetables hidden from non-editing roles and an empty state when no data exists.

**Independent Test**: As an Admin/Coordinator, view Draft and Published timetables by class/teacher; as a non-editing authenticated role, view only Published timetables; confirm empty-state response when none exist.

### Tests for User Story 2 (TDD - write first, ensure FAIL before implementation) ⚠️

- [ ] T027 [P] [US2] Write permission/visibility unit tests (non-editors cannot see Draft, editors can see Draft and Published) in `tests/academics/timetable/unit/timetable-permission.guard.spec.ts`
- [ ] T028 [P] [US2] Write contract tests for `GET /timetables?classId=` and `GET /timetables?teacherId=` including empty-state response in `tests/academics/timetable/contract/view-timetable.contract.spec.ts`
- [ ] T029 [P] [US2] Write integration test for view flow (class filter, teacher filter, published-only visibility, empty state) in `tests/academics/timetable/integration/view-timetable.spec.ts`

### Implementation for User Story 2

- [ ] T030 [US2] Implement repository query methods for timetable lookup by classId and by teacherId in `src/modules/academics/timetable/repositories/timetable.repository.ts`
- [ ] T031 [US2] Implement `viewTimetables` service flow with status-based visibility (Draft hidden from non-editors) and empty-state result in `src/modules/academics/timetable/services/timetable.service.ts`
- [ ] T032 [US2] Implement `GET /timetables` controller endpoint supporting `classId` and `teacherId` filters in `src/modules/academics/timetable/api/timetable.controller.ts`
- [ ] T033 [US2] Add view-flow authorization/empty-state handling messages aligned to spec in `src/modules/academics/timetable/api/timetable.controller.ts`

**Checkpoint**: User Stories 1 and 2 work independently.

---

## Phase 5: User Story 3 - Update Timetable (Priority: P3)

**Goal**: Allow Admin or Timetable Coordinator to update an existing timetable's slots/metadata while preventing class/teacher time-overlap conflicts.

**Independent Test**: As an authorized user, update an existing timetable with valid non-overlapping changes and confirm persistence; attempt conflicting updates and confirm rejection with clear validation errors; confirm unauthorized updates are denied.

### Tests for User Story 3 (TDD - write first, ensure FAIL before implementation) ⚠️

- [ ] T034 [P] [US3] Write permission unit tests for update access (Admin/Coordinator allowed, others denied) in `tests/academics/timetable/unit/timetable-permission.guard.spec.ts`
- [ ] T035 [P] [US3] Write conflict-validation unit tests for update (reject class overlap, reject teacher overlap, allow valid replacement schedule) in `tests/academics/timetable/unit/timetable-conflict.validator.spec.ts`
- [ ] T036 [P] [US3] Write contract tests for `PUT /timetables/{id}` success (200) and conflict/validation failure (400) per contract in `tests/academics/timetable/contract/update-timetable.contract.spec.ts`
- [ ] T037 [P] [US3] Write integration test for update flow (authorized update, conflict rejection, unauthorized denial) in `tests/academics/timetable/integration/update-timetable.spec.ts`

### Implementation for User Story 3

- [ ] T038 [US3] Implement repository update/load-by-id methods for timetable and slot replacement in `src/modules/academics/timetable/repositories/timetable.repository.ts`
- [ ] T039 [US3] Implement `updateTimetable` service flow (permission check, load existing, validate, conflict check excluding unchanged slot collisions, persist) in `src/modules/academics/timetable/services/timetable.service.ts`
- [ ] T040 [US3] Emit audit event on successful timetable update in `src/modules/academics/timetable/services/timetable.service.ts`
- [ ] T041 [US3] Implement `PUT /timetables/{id}` controller endpoint with 200/400/403/404 responses and conflict error details in `src/modules/academics/timetable/api/timetable.controller.ts` (includes schema validation)
- [ ] T042 [US3] Add update-flow audit-safe error/log messages and validation result mapping in `src/modules/academics/timetable/services/timetable.service.ts`

**Checkpoint**: All user stories are independently functional.

---

## Phase 6: Polish & Cross-Cutting Concerns

**Purpose**: Documentation, traceability, and end-to-end validation across stories.

- [ ] T043 [P] Document ACD-07 traceability matrix (FR-001..FR-008, SC-001..SC-005) and role/scope rules in `docs/academics/timetable-management.md`
- [ ] T044 [P] Document timetable data model, conflict rules (class/teacher overlap only), and status visibility (Draft/Published) in `docs/academics/timetable-management.md`
- [ ] T045 Run quickstart validation scenarios and record outcomes in `specs/009-timetable-management/quickstart.md`
- [ ] T046 [P] Add end-to-end regression checklist covering create/view/update, permission denial, and overlap rejection in `tests/academics/timetable/integration/timetable-regression.spec.ts`
- [ ] T047 Verify all task paths and ACD-07 traceability references are consistent in `specs/009-timetable-management/tasks.md`

---

## Dependencies & Execution Order

### Phase Dependencies

- **Setup (Phase 1)**: No dependencies - can start immediately.
- **Foundational (Phase 2)**: Depends on Setup completion - BLOCKS all user stories.
- **User Story 1 (Phase 3)**: Depends on Foundational completion - MVP.
- **User Story 2 (Phase 4)**: Depends on Foundational completion; can run after or parallel to US1 but remains independently testable.
- **User Story 3 (Phase 5)**: Depends on Foundational completion and shares service/repository files with US1; safest after US1.
- **Polish (Phase 6)**: Depends on completion of desired user stories.

### User Story Dependencies

- **US1 (P1)**: No dependency on other user stories.
- **US2 (P2)**: No dependency on US1 behavior beyond shared foundation; independently testable using seeded timetables.
- **US3 (P3)**: Depends on existing timetable creation/persistence from foundation/US1 for realistic update scenarios; independently testable once a timetable exists.

### Within Each User Story

- Write tests FIRST and confirm they FAIL before implementation.
- Models/types before services.
- Services before controller endpoints.
- Core implementation before integration/logging refinements.
- Complete story checkpoint before moving to next priority.

### Parallel Opportunities

- Phase 1: T002 and T003 can run in parallel after T001.
- Phase 2: T005, T006, T007, T008 can run in parallel after T004; T009 and T010 can run in parallel after model/types contracts are stable; T011 and T012 can run in parallel after T010.
- US1: T016-T019 are parallel test tasks; T021 can run in parallel with T020 after tests are authored.
- US2: T027-T029 are parallel test tasks.
- US3: T034-T037 are parallel test tasks.
- Polish: T043, T044, T046 can run in parallel.

---

## Parallel Example: User Story 1

```bash
# Launch US1 tests together (write first, ensure they fail):
Task: "T016 [US1] Permission unit tests in tests/academics/timetable/unit/timetable-permission.guard.spec.ts"
Task: "T017 [US1] Conflict unit tests in tests/academics/timetable/unit/timetable-conflict.validator.spec.ts"
Task: "T018 [US1] Contract tests in tests/academics/timetable/contract/create-timetable.contract.spec.ts"
Task: "T019 [US1] Integration test in tests/academics/timetable/integration/create-timetable.spec.ts"

# After tests exist, parallelize model/integration work:
Task: "T020 [US1] Validation rules in src/modules/academics/timetable/validators/timetable-conflict.validator.ts"
Task: "T021 [US1] Academic structure checks in src/modules/academics/timetable/integrations/academic-structure.adapter.ts"
```

## Parallel Example: User Story 2

```bash
# Launch US2 tests together:
Task: "T027 [US2] Visibility unit tests in tests/academics/timetable/unit/timetable-permission.guard.spec.ts"
Task: "T028 [US2] Contract tests in tests/academics/timetable/contract/view-timetable.contract.spec.ts"
Task: "T029 [US2] Integration test in tests/academics/timetable/integration/view-timetable.spec.ts"
```

## Parallel Example: User Story 3

```bash
# Launch US3 tests together:
Task: "T034 [US3] Permission unit tests in tests/academics/timetable/unit/timetable-permission.guard.spec.ts"
Task: "T035 [US3] Conflict unit tests in tests/academics/timetable/unit/timetable-conflict.validator.spec.ts"
Task: "T036 [US3] Contract tests in tests/academics/timetable/contract/update-timetable.contract.spec.ts"
Task: "T037 [US3] Integration test in tests/academics/timetable/integration/update-timetable.spec.ts"
```

---

## Implementation Strategy

### MVP First (User Story 1 Only)

1. Complete Phase 1: Setup.
2. Complete Phase 2: Foundational (CRITICAL - blocks all stories).
3. Complete Phase 3: User Story 1.
4. **STOP and VALIDATE**: Run US1 tests and quickstart Scenario 1-2 checks.
5. Demo/review MVP create flow with ACD-07 traceability.

### Incremental Delivery

1. Setup + Foundational → foundation ready.
2. Add US1 (Create) → test independently → demo (MVP).
3. Add US2 (View) → test independently → demo.
4. Add US3 (Update) → test independently → demo.
5. Finish with Polish tasks for docs, traceability, and regression validation.

### Parallel Team Strategy

With multiple developers:

1. Team completes Setup + Foundational together.
2. After Foundational:
   - Developer A: US1 create flow.
   - Developer B: US2 view flow (after shared repository/service interfaces stabilize).
   - Developer C: US3 update flow (coordinates on shared service/repository files).
3. Rejoin for Polish and quickstart validation.

---

## Notes

- [P] tasks = different files, no dependencies on incomplete work.
- [US#] labels map tasks to spec user stories for traceability.
- ACD-07 scope is enforced: no automatic scheduling, no rooms, no period configuration, no substitutions, no publishing workflows beyond Draft/Published visibility rule.
- Conflict handling is limited to class and teacher time-overlap rejection with clear validation errors.
- Every user story is independently testable at its checkpoint.
- Avoid vague tasks, same-file collisions in parallel work, and cross-story dependencies that break independence.
