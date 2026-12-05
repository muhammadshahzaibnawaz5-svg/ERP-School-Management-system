# Feature Specification: Teacher Workspace

**Feature Branch**: Not created (no `before_specify` hook configured)

**Created**: 2026-12-05

**Status**: Draft — literal TCH-01 through TCH-08 scope

**Input**: User description: "Create the Teacher Workspace feature using only TCH-01 through TCH-08 from Requirements.md. Cover class performance, the teacher’s own salary, leave, arrival and departure information, class-wise attendance marking, exam and test marks, leave submission, academic updates, event information, and the teacher’s own attendance. Treat Academics, Staff and Salary, and Events as owners of their records; the workspace provides authorized access without duplicating ownership. Define scenarios, permissions, privacy boundaries, dependencies, empty and unavailable states, audit expectations, edge cases, exclusions, traceability, and measurable success criteria."

## Scope Authority

`Requirements.md` supplies TCH-01 (Class Performance), TCH-02 (Show its own info like Salary, leaves, Arrival & departure Time), TCH-03 (Mark attendance classwise), TCH-04 (Mark results / exams / test sessions), TCH-05 (Submit leaves), TCH-06 (View all academic updates), TCH-07 (Events Information), and TCH-08 (Teacher Mark its own attendance) for this feature. 

The Teacher Workspace is an authenticated, role-based operational workspace for teachers. It provides authorized access and entry interfaces to teacher-specific professional information and class management functions, while Academics (ACD), Staff & Salary (STF), and School Events (EVT) remain the owners and masters of academic records, staff payroll, leave approval, and event management.

The workspace owns the teacher sign-in session, the identity and access boundary around assigned classes and personal records, the UI presentation and submission forms for class attendance, exam/test marks, and leave requests, and the privacy, empty-state, unavailable-state, and audit behaviors protecting these workflows.

The workspace does not own or modify core academic configuration, salary structure calculation algorithms, school-wide leave approval policies, or event master definitions. It accesses or submits to those owners under strict authorization.

## Clarifications

### Session 2026-12-05

- Q: What specific metrics and aggregation scope should constitute class performance for teachers under TCH-01? → A: Real-time student attendance rate and average test/exam scores for assigned classes and active session.
- Q: How should the workspace enforce assigned-class restrictions when a teacher attempts to mark attendance or enter test marks for a class or subject not assigned to them by Academics (TCH-03, TCH-04)? → A: Immediately deny access at both UI and API levels, record an audit event, and display a non-sensitive permission-denied message without exposing unassigned rosters.
- Q: How should the teacher workspace handle corrections or adjustments to a teacher's own attendance records after arrival/departure has been marked (TCH-08)? → A: Teachers record arrival/departure timestamps, but subsequent modifications or corrections require Staff & Salary review/approval (STF-03).
- Q: How should salary and financial information be presented and protected for teachers in the workspace (TCH-02)? → A: Strictly isolated to the signed-in teacher's own record with no exposure to peers, requiring Staff & Salary (STF-02, STF-04) as the sole master source.
- Q: How should the workspace behave when a dependent source module (Academics, Staff & Salary, or Events) is unavailable or returns errors during read/write operations? → A: Show distinct per-section unavailable states with safe retry actions; preserve any successfully loaded sections; never substitute stale, partial, or fabricated data.
- Q: What attendance marking constraints apply for teachers marking student and own attendance (TCH-03, TCH-08)? → A: Teachers mark student and own attendance for current day only; past and future days are not permitted.
- Q: When a teacher marks class-wise attendance or submits marks, does the workspace commit them directly to official records or require approval? → A: Attendance and marks submitted by a teacher go through Academics approval pipelines where required by academic configuration (ACD-05, ACD-08).
- Q: Can a teacher view salary details of other teachers or staff members in the workspace? → A: No. The workspace strictly restricts salary and personal financial information to the signed-in teacher's own record.
- Q: When a teacher submits a leave request through the workspace, who owns the approval decision? → A: Staff & Salary (STF-03) owns the leave accept/reject workflow; the workspace only submits the request and displays its current approval status.
- Q: How are assigned classes determined for class performance, attendance marking, and test marks? → A: Assigned classes and subjects are derived dynamically from Academics teacher assignment records (ACD-03).
- Q: Can teachers edit their own attendance records directly after marking them? → A: Teachers mark their arrival/departure attendance (TCH-08), but subsequent corrections or overrides are governed by Staff & Salary attendance policies.

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Sign In and Access Teacher Workspace (Priority: P1)
A teacher with valid school credentials signs in, establishes an authenticated session, and lands on the Teacher Workspace dashboard, seeing only their assigned classes, personal information summary, and authorized operational modules.

**Why this priority**: Authentication and session establishment are prerequisites for all workspace actions.

**Independent Test**: Sign in with valid teacher credentials, invalid credentials, and non-teacher accounts; verify access is granted exclusively to authorized teachers.

**Acceptance Scenarios**:
1. **Given** valid teacher credentials, **When** sign-in occurs, **Then** the teacher accesses the Teacher Workspace dashboard.
2. **Given** invalid credentials or non-teacher role, **When** sign-in occurs, **Then** access is denied with a non-sensitive error message.

---

### User Story 2 - View Class Performance and Academic Updates (Priority: P2)
A teacher views aggregated class performance metrics for assigned classes and views all academic updates, calendars, and working days supplied by Academics.

**Why this priority**: TCH-01 and TCH-06 provide essential visibility into assigned student outcomes and academic schedules.

**Independent Test**: Verify class performance metrics reflect only assigned classes (ACD-03) and academic updates display correctly.

**Acceptance Scenarios**:
1. **Given** assigned classes, **When** class performance is viewed, **Then** attendance rates and exam score averages are displayed.
2. **Given** academic calendars and updates, **When** viewed, **Then** term schedules, working days, and announcements from Academics are displayed.

---

### User Story 3 - Mark Class Attendance (Priority: P3)
A teacher selects an assigned class and session, views the student roster, marks class-wise attendance, and submits the record to Academics.

**Why this priority**: TCH-03 enables daily operational attendance tracking for assigned classes.

**Independent Test**: Select an assigned class, mark student attendance statuses, and submit; verify transmission to Academics.

**Acceptance Scenarios**:
1. **Given** an assigned class session, **When** attendance is marked and submitted, **Then** records are transmitted to Academics (ACD-05).
2. **Given** unassigned classes, **When** attendance marking is attempted, **Then** access is denied.

---

### User Story 4 - Enter Exam and Test Marks (Priority: P4)
A teacher selects an exam or test session for an assigned class and subject, enters or updates student marks, and submits them for academic approval.

**Why this priority**: TCH-04 enables assessment and results management for teachers.

**Independent Test**: Enter student marks for an assigned subject and submit; verify submission for academic approval (ACD-08).

**Acceptance Scenarios**:
1. **Given** an assigned exam or test session, **When** marks are entered and submitted, **Then** scores are recorded for academic review (ACD-06, ACD-08, ACD-10).
2. **Given** unassigned subjects or classes, **When** mark entry is attempted, **Then** access is denied.

---

### User Story 5 - View Personal Salary, Attendance, and Arrival/Departure (Priority: P5)
A teacher views their own salary details, leave balance, leave history, and arrival/departure logs maintained by Staff & Salary.

**Why this priority**: TCH-02 provides personal professional transparency for teachers.

**Independent Test**: View personal info; verify salary and attendance logs belong solely to the signed-in teacher and no other staff member's data is exposed.

**Acceptance Scenarios**:
1. **Given** a signed-in teacher, **When** personal info is viewed, **Then** own salary details, leave balance, and arrival/departure time logs are displayed.
2. **Given** an attempt to view another staff member's salary, **When** requested, **Then** access is denied.

---

### User Story 6 - Submit and Track Leave Requests (Priority: P6)
A teacher submits a leave request specifying dates, type, and reason, and tracks its approval status managed by Staff & Salary.

**Why this priority**: TCH-05 enables self-service leave application.

**Independent Test**: Submit a leave request and check status updates (pending, accepted, rejected) from Staff & Salary (STF-03).

**Acceptance Scenarios**:
1. **Given** valid leave details, **When** a leave request is submitted, **Then** it is routed to Staff & Salary (STF-03).
2. **Given** a submitted leave request, **When** viewed, **Then** its current approval status is displayed.

---

### User Story 7 - View Events Information (Priority: P7)
A teacher views school events, schedules, and audience details published by School Events.

**Why this priority**: TCH-07 keeps teachers informed about school-wide events.

**Independent Test**: View event reminders and schedules where the teacher is in the target audience (EVT-01, EVT-03).

**Acceptance Scenarios**:
1. **Given** published school events, **When** event information is viewed, **Then** events targeting teachers are displayed chronologically.

---

### User Story 8 - Mark Own Attendance (Priority: P8)
A teacher records their own arrival and departure attendance via the system or device attendance interface.

**Why this priority**: TCH-08 allows teachers to log their daily attendance.

**Independent Test**: Record arrival and departure attendance; verify timestamps are logged correctly in Staff & Salary attendance records.

**Acceptance Scenarios**:
1. **Given** arrival or departure time, **When** the teacher marks own attendance (TCH-08, DEV-02), **Then** timestamps are successfully recorded.

## Requirements *(mandatory)*

### Functional Requirements

**Workspace Authentication and Identity**
- **FR-001**: Every Teacher Workspace request MUST require an authenticated session for a user assigned the teacher role. Unauthenticated requests MUST be denied.
- **FR-002**: The workspace MUST restrict access to teachers currently active in staff records. Disabled or terminated teacher accounts MUST be denied access immediately.
- **FR-003**: The workspace MUST derive the teacher's identity, assigned classes, and subjects from the authenticated session and authoritative backend assignments (ACD-03, STF-01).

**Class Performance & Academics (TCH-01, TCH-06)**
- **FR-004**: The workspace MUST display class performance metrics (attendance rates, exam score averages) for classes assigned to the teacher, sourced from Academics.
- **FR-005**: The workspace MUST provide read-only access to all academic updates, term calendars, working days, and timetables published by Academics (ACD-02, ACD-04, ACD-07).

**Teacher Personal Information & Attendance (TCH-02, TCH-08)**
- **FR-006**: The workspace MUST display the signed-in teacher's own salary details, leave balances, leave history, and arrival/departure logs securely supplied by Staff & Salary (STF-01, STF-02, STF-03).
- **FR-007**: The teacher MUST be able to mark their own arrival and departure attendance (TCH-08), recording timestamps and status through the attendance subsystem.
- **FR-008**: Salary and personal financial information MUST be strictly isolated to the signed-in teacher; no teacher may view another staff member's salary.

**Class-Wise Attendance & Marks (TCH-03, TCH-04)**
- **FR-009**: The teacher MUST be able to mark class-wise student attendance (TCH-03) for assigned classes, transmitting records to Academics (ACD-05).
- **FR-010**: The teacher MUST be able to enter and submit student marks for exams and test sessions (TCH-04) for assigned subjects/classes, transmitting data to Academics (ACD-06, ACD-08, ACD-10).
- **FR-016**: Attendance marking (TCH-03, TCH-08) MUST be restricted to the current day only; marking for past dates or future dates MUST be denied at the UI and API layers.

**Leave Submission (TCH-05)**
- **FR-011**: The teacher MUST be able to submit leave requests (TCH-05) specifying leave type, start/end dates, and reason, routed to Staff & Salary for accept/reject processing (STF-03).
- **FR-012**: The workspace MUST display the status (pending, accepted, rejected) of submitted leave requests.

**Event Information (TCH-07)**
- **FR-013**: The workspace MUST display school events and schedules published by School Events (EVT-01, EVT-03) where the teacher is part of the target audience.

**Audit, Privacy, and States**
- **FR-014**: All write operations (attendance marking, mark entry, leave submission, self-attendance) MUST generate secure, append-only audit logs.
- **FR-015**: When data sources are unavailable, the workspace MUST display distinct per-section unavailable states with safe retry options. Empty data sets MUST show clear empty states.

### Key Entities
- **Teacher Session**: Authenticated context of the signed-in teacher.
- **Class Assignment Link**: Mapping between teacher ID and assigned classes/subjects (ACD-03).
- **Class Attendance Record**: Student attendance entries submitted by the teacher (ACD-05).
- **Assessment Mark Record**: Student scores entered by the teacher for tests/exams (ACD-06, ACD-08).
- **Teacher Leave Request**: Leave application submitted by the teacher (STF-03).
- **Teacher Personal Profile**: Salary, attendance, and leave balance summary (STF-01, STF-02).

### Actor Permissions
- **Teacher**: Authorized to view own profile, salary, leaves, mark assigned class attendance and test marks, submit leaves, and view assigned class performance, academic updates, and events.
- **Staff / Administrator**: Owns staff records, salary configuration, and leave approval.
- **Academics**: Owns academic structure, class assignments, attendance approval, and examination setup.

### Visibility and Access Rules
| Data / Module | Accessible to Teacher | Restricted / Hidden |
|---|---|---|
| Own Salary & Payslip | Yes (signed-in teacher only) | Other teachers' salaries and staff payroll |
| Assigned Class Performance | Yes (assigned classes only) | Unassigned classes or school-wide financial summaries |
| Class Attendance Marking | Yes (for assigned classes/sessions) | Unassigned classes |
| Exam & Test Mark Entry | Yes (for assigned classes/subjects) | Unassigned subjects or unapproved academic schemas |
| Leave Submission & Status | Yes (own leave requests) | Other teachers' leave requests |

## Success Criteria *(measurable)*

- **SC-001**: 100% of teachers with valid credentials successfully access their workspace, and 100% of unauthorized roles are denied.
- **SC-002**: 100% of class performance metrics, attendance submissions, and test mark entries accurately map to assigned classes and Academics owners.
- **SC-003**: 100% of teachers can view their own salary, leave balance, and arrival/departure information without disclosing any other staff member's data.
- **SC-004**: 100% of leave submissions route successfully to Staff & Salary, reflecting correct status updates.
- **SC-005**: 100% of system actions (attendance marking, mark submission, leave requests, self-attendance) generate append-only audit records.
- **SC-006**: 100% of unavailable data sources render distinct unavailable states with safe retries without crashing the workspace.
- **SC-007**: 100% of class performance metrics shown to teachers reflect real-time attendance rates and average test/exam scores for assigned classes in the active academic session.
- **SC-008**: 100% of attendance marking attempts for past or future dates are denied with a clear restriction message, and only current-day marking succeeds.
- **SC-009**: 100% of assigned-class boundary violations (unassigned class/subject access) are denied at UI and API layers with audit logging and no data exposure.

## Assumptions
- Teachers have valid system accounts with the teacher role assigned via ROL-01 to ROL-03.
- Class and subject assignments are maintained upstream by Academics (ACD-03).
- Salary configuration and leave approval workflows are maintained upstream by Staff & Salary (STF-02, STF-03).
- Class performance metrics are computed by Academics using real-time attendance and assessment data for the active session.
- Attendance marking is restricted to the current school day; historical corrections require Staff & Salary approval (STF-03).
- Assigned-class boundaries are enforced by Academics teacher assignment records (ACD-03).
- Source module failures are handled per-section with unavailable states and safe retry actions.

## Dependencies
- Roles & Permissions (ROL-01 through ROL-03)
- Academics module (ACD-01 through ACD-10)
- Staff & Salary module (STF-01 through STF-04)
- School Events module (EVT-01 through EVT-03)
- Device-Based Attendance (DEV-01, DEV-02)
