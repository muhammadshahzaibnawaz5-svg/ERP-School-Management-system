# Tasks: Teacher Workspace

**Input**: Design documents from `/specs/011-teacher-workspace-TCH01-TCH08/`

**Prerequisites**: plan.md, spec.md, data-model.md, contracts/

**Tests**: TDD tasks included as requested in spec.

**Organization**: Tasks are grouped by user story to enable independent implementation and testing.

## Phase 1: Setup (Infrastructure)

- [ ] T001 Create project structure for Teacher Workspace
- [ ] T002 Configure linting and formatting tools

---

## Phase 2: Foundational (Blocking Prerequisites)

**Purpose**: Infrastructure that MUST be complete before ANY user story can be implemented.

- [ ] T003 Implement identity boundary adapter (resolving teacher account & context) in src/adapters/identity.adapter.ts
- [ ] T004 Implement Academics read adapter (ACD-03 assignments) in src/adapters/academics.adapter.ts
- [ ] T005 Implement Staff & Salary read adapter (profile) in src/adapters/staff_salary.adapter.ts
- [ ] T006 Implement School Events read adapter (EVT-01, EVT-03) in src/adapters/events.adapter.ts
- [ ] T007 Implement append-only audit writer adapter in src/adapters/audit.adapter.ts

---

## Phase 3: User Story 1 - Sign In and Access Workspace (Priority: P1)

**Goal**: Authenticated teachers access workspace dashboard with assigned classes.

**Independent Test**: Verify authorized teacher access, denial of non-teacher roles, and dashboard loading of assigned class data.

### Implementation for User Story 1
- [ ] T008 [P] [US1] Create WorkspaceController in src/api/workspace.controller.ts
- [ ] T009 [P] [US1] Implement base authorization guard `teacher.workspace.access` in src/guards/access.guard.ts
- [ ] T010 [US1] Implement WorkspaceHomeService in src/services/home.service.ts
- [ ] T011 [US1] Implement home summary composition in src/api/workspace.controller.ts (calls adapters)

---

## Phase 4: User Story 2 - View Class Performance and Academic Updates (Priority: P2)

**Goal**: View metrics and academic updates for assigned classes.

**Independent Test**: Verify performance metrics match assigned classes and updates match Academics source.

### Implementation for User Story 2
- [ ] T012 [P] [US2] Implement ClassPerformanceService in src/services/performance.service.ts
- [ ] T013 [P] [US2] Implement AcademicUpdatesService in src/services/academic_updates.service.ts
- [ ] T014 [US2] Add endpoints for performance and updates in src/api/workspace.controller.ts

---

## Phase 5: User Story 3 - Mark Class Attendance (Priority: P3)

**Goal**: Mark class-wise attendance and route to Academics (ACD-05).

**Independent Test**: Verify current-day marking for assigned class succeeds and past/future marking denied.

### Implementation for User Story 3
- [ ] T015 [US3] Implement ClassAttendanceService in src/services/attendance.service.ts (with current-day validation per FR-016, assigned-class boundary check per SC-009, and per-section unavailable state handling per FR-015)
- [ ] T016 [US3] Add `teacher.attendance.mark` capability guard in src/guards/attendance.guard.ts
- [ ] T017 [US3] Create attendance mark endpoint in src/api/workspace.controller.ts (integrates audit writer adapter for append-only logging per FR-014)

---

## Phase 6: User Story 4 - Enter Exam and Test Marks (Priority: P4)

**Goal**: Enter and submit marks for assigned subjects/classes (ACD-06, ACD-08, ACD-10).

**Independent Test**: Submit marks for assigned assessment; verify denial for unassigned.

### Implementation for User Story 4
- [ ] T018 [US4] Implement MarksEntryService in src/services/marks.service.ts (with assigned-class/subject boundary check per SC-009, and per-section unavailable state handling per FR-015)
- [ ] T019 [US4] Add `teacher.marks.entry` capability guard in src/guards/marks.guard.ts
- [ ] T020 [US4] Create marks entry endpoint in src/api/workspace.controller.ts (integrates audit writer adapter for append-only logging per FR-014)

---

## Phase 7: User Story 5 - View Personal Salary, Attendance, and Info (Priority: P5)

**Goal**: Securely view personal salary and attendance logs.

**Independent Test**: Verify salary isolation and personal arrival/departure log correctness.

### Implementation for User Story 5
- [ ] T021 [US5] Implement PersonalProfileService in src/services/profile.service.ts (with peer salary isolation per FR-008, per-section unavailable state handling per FR-015)
- [ ] T022 [US5] Create profile endpoint in src/api/workspace.controller.ts (ensure peer salary isolation)

---

## Phase 8: User Story 6 - Submit and Track Leave Requests (Priority: P6)

**Goal**: Submit and view status of leave requests (STF-03).

**Independent Test**: Verify submission routing and status tracking.

### Implementation for User Story 6
- [ ] T023 [US6] Implement LeaveSubmissionService in src/services/leave.service.ts (with per-section unavailable state handling per FR-015)
- [ ] T024 [US6] Add `teacher.leave.submit` capability guard in src/guards/leave.guard.ts
- [ ] T025 [US6] Create leave request endpoint in src/api/workspace.controller.ts (integrates audit writer adapter for append-only logging per FR-014)

---

## Phase 9: User Story 7 - View Events Information (Priority: P7)

**Goal**: View teacher-targeted events (EVT-01, EVT-03).

**Independent Test**: Verify teacher audience targeting in events.

### Implementation for User Story 7
- [ ] T026 [US7] Implement EventReminderService in src/services/events.service.ts (with per-section unavailable state handling per FR-015)
- [ ] T027 [US7] Create events endpoint in src/api/workspace.controller.ts

---

## Phase 10: User Story 8 - Mark Own Attendance (Priority: P8)

**Goal**: Record daily arrival/departure attendance.

**Independent Test**: Verify own attendance records to Staff & Salary with current-day restriction enforced.

### Implementation for User Story 8
- [ ] T028 [US8] Implement SelfAttendanceService in src/services/self_attendance.service.ts (with current-day timestamp validation per FR-016, and per-section unavailable state handling per FR-015)
- [ ] T029 [US8] Add `teacher.self.attendance.mark` capability guard in src/guards/self_attendance.guard.ts
- [ ] T030 [US8] Create self-attendance marking endpoint in src/api/workspace.controller.ts (integrates audit writer adapter for append-only logging per FR-014)

---

## Phase 11: Polish & Cross-Cutting Concerns

- [ ] T031 [P] Implement shared per-section unavailable/empty state utilities and generic error handler (extract reusable helpers from story services)
- [ ] T032 [P] Verify audit logging coverage across all write paths and add integration test for audit immutability
- [ ] T033 Code cleanup and refactoring across workspace services
- [ ] T034 Run quickstart.md validation scenarios

---

## Dependencies & Execution Order

### Phase Dependencies
- **Setup (Phase 1)**: No dependencies
- **Foundational (Phase 2)**: Depends on Setup completion - BLOCKS all user stories
- **User Stories (Phase 3+)**: All depend on Foundational phase completion
- **Polish (Final Phase)**: Depends on all user stories being complete

### MVP Scope
- User Story 1 (Sign-in, Dashboard access, assigned-class resolution) is the minimum viable increment.

## Parallel Opportunities
- Foundational adapters (T003-T007) can be implemented in parallel.
- User stories (Phases 3-10) can be implemented in parallel once Foundational phase is complete.
- Within each story: service and guard tasks marked [P] can run in parallel before the endpoint task.