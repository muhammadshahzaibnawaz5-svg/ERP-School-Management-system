# Feature Specification: Examination Setup, Test Sessions, and Marks Approval

**Feature Branch**: `main`

**Created**: 2026-12-04

**Status**: Draft

**Input**: User description: "Create the Exams, Marks and Test Sessions feature using only ACD-06, ACD-08, and ACD-10 from Requirements.md. Cover examination setup and scheduling, marks approval, and test sessions. Define prioritized scenarios, authorized actors, scheduling behavior, marks validation and approval, draft versus approved behavior where necessary, conflict and missing-mark edge cases, audit expectations, assumptions, dependencies, exclusions, traceability, and measurable success criteria. Do not include final result or report-card generation."

## Scope Authority

This specification is limited to the following requirements in `Requirements.md`:

| Requirement | Authoritative wording | Interpretation in this feature |
|-------------|-----------------------|--------------------------------|
| ACD-06 | Examination Setup & Scheduling | Define, configure, schedule, and publish formal examination events (e.g., Mid-Term, Final Exams) including exam papers, target classes/sections, date/time slots, maximum marks, passing thresholds, and room allocations while preventing schedule conflicts and non-working day violations. |
| ACD-08 | Marks approval | Govern the validation, draft-versus-submitted state transitions, approval, rejection, and post-approval correction workflows for entered student marks across examination papers and test session assessments. |
| ACD-10 | Test Sessions | Configure, schedule, and manage routine or continuous test sessions (e.g., weekly quizzes, unit tests, mock exams) for session-class subjects, providing a lightweight assessment structure that uses the same marks validation and approval pipeline as formal exams. |

Teacher marks entry is required by `TCH-04` (Mark results / exams / test sessions) and is an upstream input to this feature. This feature validates, stores, transitions, and approves marks entered by teachers; it does not define the teacher desktop/mobile entry user interface design or input controls, except for the backend validation rules, draft management, and submission contracts.

No behavior in this specification expands into final result calculation, GPA, class rank, or report-card generation (`ACD-09`), timetable management (`ACD-07`), student attendance view and approval (`ACD-05`), device-based attendance (`DEV-01`, `DEV-02`), fee dues or receipts (`FEE-*`), or any other module in `Requirements.md`.

## Clarifications

### Session 2026-12-04

- Q: How do Test Sessions (ACD-10) differ from Examination Setup & Scheduling (ACD-06)? → A: Examinations (ACD-06) represent formal, multi-paper summative exam events with structured multi-class date/time schedules, invigilation/room allocations, and formal publishing cycles. Test Sessions (ACD-10) represent single-subject or routine continuous assessments (e.g., weekly quizzes, unit tests, diagnostic tests) scheduled flexibly within a class. Both feed into the identical marks validation, submission, approval, and audit lifecycle governed by ACD-08.
- Q: What happens when a teacher submits a marks batch containing missing student marks? → A: Blanks or unflagged entries are rejected at validation time. Every student registered in the active class roster for that exam paper or test session must have either a valid numeric score (between 0 and Maximum Marks) or an explicit status flag (`Absent` or `Exempt` with optional note). A teacher may save an incomplete batch as a `Draft`, but cannot submit the batch for approval until all roster entries are explicitly accounted for.
- Q: Can an authorized Marks Approver alter numeric student marks directly during the approval step? → A: No. Approvers may only `Approve` or `Reject` an entire submitted marks batch as a single unit. If marks are incorrect, the approver must reject the submission with a mandatory reason, returning the batch to `Draft` for the recording teacher to correct and resubmit. Post-approval modifications require an authorized Marks Corrector acting through the formal correction workflow.
- Q: When a Marks Approver reviews a submitted marks batch, must they approve or reject the entire batch as a single unit, or can they approve/reject individual student mark entries within the batch selectively? → A: Batch-level only. The approver must approve or reject the entire marks batch as a single unit. All records in the batch transition together. Selective per-record approval is not supported; if any entry is incorrect, the full batch is rejected and returned to the teacher for correction.
- Q: When a Test Session transitions to `Completed` status, does it automatically submit all draft marks for approval, or does it only close the entry window requiring the teacher to manually submit the batch? → A: Close entry only. Transitioning to `Completed` prevents further marks entry and editing but does not auto-submit. The teacher must explicitly submit the batch when ready. Draft marks remain editable until manual submission, preserving consistency with the Exam Paper workflow.
- Q: Should scheduling conflict validation detect overlaps between Exam Papers (ACD-06) and Test Sessions (ACD-10) for the same class/section and room, or are they validated independently? → A: Unified conflict detection. Exam Papers and Test Sessions are checked together for class/section and room time overlaps. Any overlap between any two assessments blocks scheduling, regardless of assessment type.
- Q: When a student is marked Exempt (vs. Absent), should the Exempt paper be excluded entirely from pass/fail determination and class-level statistics, or should it count as a neutral "pass" for administrative purposes while excluded from score-based aggregates? → A: Excluded entirely. Exempt papers do not count in pass/fail determination for the student, and are excluded from class averages, pass rates, and score-based aggregates. The student has no result for that paper.
- Q: Once a marks batch is Approved, do the marks become immediately visible to students in their portal, or is there a separate "Publish Results" action by an administrator that controls student visibility? → A: Separate Publish Results step. Approved marks remain hidden from students until an authorized admin explicitly publishes the results batch. Approval and publication are distinct actions with separate audit logs.

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Examination Setup and Scheduling (Priority: P1)

An Exam Administrator or Academic Coordinator creates a formal examination event, configures exam papers for subjects and target classes, sets date/time schedules, maximum marks, passing thresholds, and room allocations, and publishes the schedule after conflict checking, so that teachers and students have an authoritative exam schedule.

**Why this priority**: Examination setup and scheduling (ACD-06) provides the structural container, paper definitions, and score bounds required before any test session or marks entry can occur.

**Independent Test**: Create a formal examination event, add papers for two subjects across two classes with dates, start times, durations, max marks, and passing thresholds, run conflict validation against a holiday and an overlapping time slot, correct the schedule, publish it, and verify that all papers enter Published status and block invalid date modifications.

**Acceptance Scenarios**:

1. **Given** an authorized Exam Administrator and an Active academic session, **When** the administrator creates an examination event with title, exam code, start/end dates, and target classes, **Then** the examination is saved in `Draft` status, allowing paper definitions to be added.
2. **Given** an examination event in `Draft` or `Scheduled` status, **When** the administrator adds an exam paper specifying subject, target class, date, start time, duration, maximum marks (> 0), passing threshold (> 0 and <= maximum marks), and optional room allocation, **Then** the paper is saved and associated with the examination event.
3. **Given** an exam paper scheduled on a date marked as a holiday or non-working day in the session's current published academic calendar (ACD-04), **When** the schedule is validated, **Then** system rejects the schedule, identifies the calendar constraint violation, and prevents publishing.
4. **Given** an exam paper scheduled at a time slot and date that overlaps with another exam paper for the same class/section or in the same allocated room, **When** the administrator attempts to save or publish the schedule, **Then** the system detects the time/room conflict, displays the conflicting paper/room details, and blocks publishing.
5. **Given** a complete examination event with valid, non-conflicting paper schedules, **When** the administrator publishes the examination, **Then** the examination and all associated papers transition to `Published` status, locking paper parameters (max marks, passing threshold, subject) against casual deletion while allowing marks entry under ACD-08.

---

### User Story 2 - Test Sessions Setup and Management (Priority: P1)

An Exam Coordinator or Subject Teacher configures a routine or continuous test session (e.g., weekly quiz, unit test) for a session-class subject with max marks, passing criteria, and test window, so that ongoing academic evaluations can be conducted and tracked independently of major term exams.

**Why this priority**: Test Sessions (ACD-10) represent the second core assessment type mandated by Requirements.md and supply the assessment metadata for routine continuous evaluation.

**Independent Test**: Create a test session for a specific class and subject, set maximum marks, passing threshold, test date, and topic description, activate the test session, and verify that it becomes available for teacher marks entry while enforcing numerical boundaries.

**Acceptance Scenarios**:

1. **Given** an authorized teacher or coordinator, **When** they create a Test Session for a session-class subject specifying title, test category (e.g., Quiz, Unit Test), test date within session boundaries, maximum marks, and passing threshold, **Then** the test session is created in `Draft` status.
2. **Given** a Test Session in `Draft` status, **When** the creator publishes/activates the test session, **Then** it transitions to `Active` status, making it eligible for student marks entry.
3. **Given** an active Test Session, **When** the creator attempts to set maximum marks to zero or negative, or set passing threshold greater than maximum marks, **Then** validation fails with an explicit error and the test session parameters remain unchanged.
4. **Given** an active Test Session, **When** an authorized user attempts to archive or cancel it before marks are submitted, **Then** the test session transitions to `Cancelled` or `Archived` status and denies future marks entry.
5. **Given** an active Test Session with draft marks entered, **When** an authorized user transitions it to `Completed` status, **Then** the marks entry window closes preventing further edits, draft marks are NOT auto-submitted, and the teacher must explicitly submit the batch via the standard submission action when ready.

---

### User Story 3 - Marks Submission, Validation, and Draft Management (Priority: P2)

A subject teacher enters student scores or status flags (`Present`, `Absent`, `Exempt`) for a published exam paper or active test session, validates numeric scores against maximum marks, saves progress as a Draft, and submits the completed batch for approval when all roster students are accounted for.

**Why this priority**: Marks validation and draft management (ACD-08 / TCH-04) ensures data integrity and completeness before marks reach formal approval.

**Independent Test**: Enter marks for a class roster including valid numeric scores, an `Absent` student, and an `Exempt` student, save as Draft, attempt to submit with one student unflagged/blank to verify blocking, complete the blank entry, submit the batch, and verify transition to `Submitted for Approval`.

**Acceptance Scenarios**:

1. **Given** a published exam paper or active test session and a teacher assigned to that session-class subject (ACD-03 / TCH-04), **When** the teacher enters numeric marks for students in the class roster, **Then** the system validates that each numeric mark is between 0 and maximum marks (inclusive) with supported decimal precision (up to 2 decimal places).
2. **Given** a teacher entering marks, **When** the teacher saves the marks batch as `Draft`, **Then** the entered values are stored, marked as `Draft`, and remain editable by the teacher while remaining hidden from official student views and approval queues.
3. **Given** a Draft marks batch where one or more rostered students have empty/unflagged marks, **When** the teacher attempts to submit the batch for approval, **Then** submission is denied, missing student entries are highlighted, and no status change occurs.
4. **Given** a Draft marks batch where every student in the roster has either a valid numeric score, an explicit `Absent` flag, or an explicit `Exempt` flag (with optional reason), **When** the teacher submits the batch, **Then** the batch transitions to `Submitted for Approval` status and is locked against further teacher edits.
5. **Given** a teacher attempting to enter a numeric mark exceeding maximum marks (e.g., 105 out of 100) or negative marks (e.g., -5), **When** entry is attempted, **Then** system rejects the score with an out-of-bounds error and preserves the prior value.

---

### User Story 4 - Marks Approval, Rejection, and Post-Approval Correction (Priority: P2)

An authorized Marks Approver reviews a submitted marks batch for an exam paper or test session, inspects class statistics and attendance flags, and either approves or rejects the **entire batch as a single unit** with a mandatory reason. Once approved, marks are locked; authorized correctors may perform audited post-approval corrections with version history.

**Why this priority**: Marks approval (ACD-08) is the authoritative gate that validates teacher inputs and converts raw entries into official institutional records.

**Independent Test**: Review a submitted marks batch, approve it, verify that student marks become `Approved` and locked against editing. Then, as an authorized Marks Corrector, submit a reasoned score correction for one student, and verify that a new mark version is created while preserving the superseded version in audit history.

**Acceptance Scenarios**:

1. **Given** an authorized Marks Approver and a marks batch in `Submitted for Approval` status, **When** the approver approves the batch, **Then** all marks in the batch transition to `Approved` status, the approver identity and timestamp are recorded, and marks become locked against direct editing.
2. **Given** an authorized Marks Approver reviewing a submitted marks batch, **When** the approver finds errors and rejects the batch with a required non-empty reason, **Then** the batch transitions to `Rejected` status, the rejection reason is logged, the batch reverts to `Draft` for the recording teacher, and no mark becomes official.
3. **Given** a marks batch in `Submitted for Approval` status, **When** the recording teacher attempts to modify or recall the marks without approver rejection, **Then** modification is denied because the batch is locked in approval queue.
4. **Given** an `Approved` student mark record and an authorized Marks Corrector, **When** the corrector submits a mark correction with a new valid score/status and a mandatory correction reason, **Then** system creates a new current mark version, marks the prior version as `Superseded`, logs the corrector ID, timestamp, and reason, and recalculates passing/failing status.
5. **Given** a correction request without a mandatory reason or with an out-of-bounds mark, **When** submitted, **Then** correction is rejected, current approved mark remains unchanged, and no partial version is created.

---

### Edge Cases

- **Exam paper scheduled on a non-working day / holiday**: If an administrator attempts to schedule an exam paper on a date designated as a holiday or non-working day in the active published academic calendar (ACD-04), the system blocks setup and displays the calendar reason.
- **Calendar revision retroactively changes an exam date to a holiday**: If a published academic calendar is updated after an exam paper is scheduled, affected exam papers in `Draft` or `Scheduled` status are flagged with a schedule conflict alert requiring administrator rescheduling before publishing.
- **Room and Time Slot Overlap**: Two assessments (Exam Papers or Test Sessions) assigned to the same room at overlapping hours, or two assessments for the same class section scheduled at overlapping hours, trigger an immediate validation error preventing save/publish. Cross-type overlaps (Exam Paper vs Test Session) are included.
- **Student joins or leaves class roster mid-session**: Marks validation checks student roster membership active on the exam paper/test session date. Students enrolled after the exam date are excluded from mandatory roster validation; students unenrolled before the exam date are flagged as inactive.
- **Teacher submits marks with missing roster entries**: Submission is strictly blocked until every active roster student has a score, `Absent` flag, or `Exempt` flag.
- **Decimal rounding and precision**: Marks entries support up to 2 decimal places (e.g., 87.50). Inputs with more than 2 decimal places are rejected or rounded according to explicit system configuration without silent truncation.
- **Passing mark equal to maximum mark**: Valid edge case (e.g., pass/fail test requiring 100%). Passing threshold cannot exceed maximum marks.
- **Student marked Absent vs Exempt**: `Absent` counts as 0 score for percentage/passing evaluation and is evaluated as Failing. `Exempt` excludes the paper entirely from pass/fail determination, class averages, pass rates, and score-based aggregates for both the student and the class; mandatory exemption justification notes required.
- **Concurrent submission or approval attempts**: If two approvers process the same submitted batch simultaneously, the first transaction succeeds, and the second receives a conflict notification stating the batch has already been processed.
- **Closed or Archived Academic Session**: Once an academic session transitions to `Closed` or `Archived`, all exam setups, test sessions, and marks entries become strictly read-only. No new exams, test sessions, marks entries, approvals, or corrections can be processed.
- **Same user holding teacher and approver roles**: If a teacher also possesses Marks Approver capability, system authorization policy requires independent approval capability verification; if separation of duties policy is enforced, self-approval of one's own submitted marks batch is denied and logged.

## Requirements *(mandatory)*

### Functional Requirements

#### Scope and Access Control

- **FR-001**: The feature MUST manage only examination setup and scheduling (ACD-06), test sessions setup and management (ACD-10), and marks entry validation, draft management, submission, approval, rejection, and post-approval correction workflows (ACD-08). It MUST consume marks entry inputs under `TCH-04` and MUST NOT perform report-card generation, GPA calculation, or class ranking (`ACD-09`).
- **FR-002**: Every view and action within this feature MUST require an authenticated user with explicit capability grants for the active school context. Unauthenticated or unauthorized access MUST be denied by default.
- **FR-003**: Capabilities MUST be granular and separable across:
  - `exam:setup` (Create, edit, schedule, and publish formal examinations and exam papers under ACD-06)
  - `exam:schedule-revision` (Modify published exam paper date/time with audit trail)
  - `test_session:manage` (Create, edit, activate, and archive test sessions under ACD-10)
  - `marks:entry` (Enter, edit, and save draft scores/statuses for assigned classes/subjects under TCH-04)
  - `marks:submit` (Submit completed draft marks batches for formal approval under ACD-08)
  - `marks:approve` (Review, approve, or reject submitted marks batches under ACD-08)
  - `marks:correct` (Perform audited corrections on previously approved mark records under ACD-08)
  - `marks:publish` (Publish approved marks to student portal)
  - `marks:view` (View published exam schedules, test sessions, and approved mark records)
- **FR-004**: Possessing one capability grant MUST NOT automatically confer any other capability.
- **FR-005**: All authorization denials MUST prevent state modifications, disclose zero protected mark or schedule details, and log protected audit evidence containing actor, requested action, target resource, timestamp, and denial reason.
- **FR-006**: Student visibility MUST be restricted to their own published exam schedules and approved mark records only. Students MUST NOT view draft marks, unapproved submissions, rejection reasons, or other students' marks.

#### Examination Setup & Scheduling (ACD-06)

- **FR-007**: An Examination Event MUST be defined by title, unique exam code, academic session ID, examination type (e.g., Mid-Term, Final Exam, Supplementary), start date, end date, target class(es), and lifecycle status (`Draft`, `Scheduled`, `Published`, `Completed`, `Archived`).
- **FR-008**: An Examination Event MUST contain one or more Exam Papers. Each Exam Paper MUST define: associated subject, target class/section, paper date, start time, end time / duration, maximum marks (positive integer/decimal > 0), passing threshold (numeric score > 0 and <= maximum marks), weightage percentage (0 to 100%), and optional room/venue allocation.
- **FR-009**: The feature MUST validate exam paper schedules against the active published academic calendar (ACD-04). Scheduling an exam paper on a date defined as a holiday or non-working day MUST be rejected with an explicit validation error.
- **FR-010**: The feature MUST perform automated schedule conflict checks across **all assessment types** (Exam Papers and Test Sessions):
  - No class/section MAY have two assessments (Exam Papers or Test Sessions) scheduled at overlapping date and time slots.
  - No venue/room MAY be assigned to two assessments (Exam Papers or Test Sessions) at overlapping date and time slots.
- **FR-011**: Transitioning an Examination Event to `Published` status MUST require that all associated Exam Papers pass date, calendar, and conflict validation rules.
- **FR-012**: Once an Examination Event is in `Published` status, modifying paper subjects, maximum marks, or passing thresholds MUST be locked to preserve assessment integrity. Modifying paper date or time MUST require explicit schedule revision privileges and generate audit logs.

#### Test Sessions Setup & Management (ACD-10)

- **FR-013**: A Test Session MUST be defined by title, test category (e.g., Weekly Quiz, Unit Test, Monthly Assessment), target session-class offering, subject, test date, maximum marks (> 0), passing threshold (> 0 and <= maximum marks), topic/description, and status (`Draft`, `Active`, `Completed`, `Cancelled`, `Archived`).
- **FR-014**: Test Sessions MUST be bound within the inclusive start and end dates of the active academic session (ACD-01/ACD-02). Setting a test date outside session boundaries MUST be rejected. Test Sessions MUST also validate against the published academic calendar (ACD-04); scheduling on a holiday or non-working day MUST be rejected.
- **FR-015**: Transitioning a Test Session to `Active` status MUST make it available for teacher marks entry for the specified class and subject.
- **FR-016**: A Test Session in `Active` status MUST allow marks entry under ACD-08 until marked as `Completed` or `Archived`.
- **FR-016a**: Transitioning a Test Session to `Completed` status MUST close the marks entry window, preventing further entry and editing of draft marks. Transitioning to `Completed` MUST NOT automatically submit draft marks for approval; the teacher MUST explicitly submit the batch via the standard submission action. Draft marks remain editable by the entering teacher until manual submission.

#### Marks Validation, Draft Management & Submission (ACD-08 / TCH-04)

- **FR-017**: A Student Mark Record MUST identify: student ID, exam paper ID or test session ID, session-class subject ID, numeric score (if present), participation status (`Present`, `Absent`, `Exempt`), passing status (`Pass`, `Fail`, `Exempt`), status flag (`Draft`, `Submitted`, `Approved`, `Rejected`), entering actor ID, and entry timestamp.
- **FR-018**: Numeric scores MUST be validated upon input:
  - Must be a non-negative number (>= 0).
  - Must not exceed the defined Maximum Marks for the exam paper or test session.
  - Must support decimal precision up to 2 decimal places.
  - Inputs with more than 2 decimal places MUST be rounded using **half-up (banker's rounding)** at submission time; rounding mode is system-configured default (not rejected).
- **FR-019**: When participation status is marked as `Absent`, score MUST be set to 0 (or null with Absent flag) and evaluated as Failing for pass/fail determination.
- **FR-020**: When participation status is marked as `Exempt`, numeric score MUST be omitted, passing status marked as `Exempt`, and a mandatory exemption note provided. The Exempt record MUST be excluded from all pass/fail determination, class averages, pass rates, and score-based aggregates for both the student and the class.
- **FR-021**: Teachers assigned to the session-class subject (ACD-03) MUST be able to save marks batches as `Draft`. Draft entries MUST remain editable by the entering teacher and MUST NOT be visible in student views or approver queues.
- **FR-022**: Submitting a marks batch for approval MUST require 100% roster coverage: every student actively enrolled in the session class roster on the assessment date MUST have an explicit entry (`Present` with valid score, `Absent`, or `Exempt`). Submitting with unflagged or blank entries MUST be rejected.
- **FR-023**: Upon successful submission, the marks batch status MUST transition to `Submitted for Approval`, locking all records in the batch against teacher editing.

#### Marks Approval, Rejection & Locking (ACD-08)

- **FR-024**: An authorized Marks Approver MUST be able to inspect submitted marks batches, including score distribution summary, present/absent/exempt counts, and individual student scores.
- **FR-025**: The approver MUST be able to `Approve` the marks batch as a single unit. Upon approval:
  - All records in the batch transition to `Approved` status.
  - Approver ID and approval timestamp MUST be recorded.
  - Approved marks become visible to authorized academic viewers (HOD, Principal, Exam Head) but remain **hidden from students** until explicitly published.
  - Batch records become permanently locked against direct editing.
- **FR-025a**: An authorized administrator (with `marks:publish` capability) MUST be able to `Publish Results` for an approved marks batch. Upon publication:
  - Approved marks become visible to students in their portal for the relevant exam paper or test session.
  - Publisher ID and publication timestamp MUST be recorded in audit logs.
  - Publication is a separate action from approval; a batch can be Approved but not yet Published.
- **FR-026**: The approver MUST be able to `Reject` the marks batch as a single unit. Rejection MUST require a non-empty text justification reason.
- **FR-027**: Upon rejection:
  - All records in the batch transition to `Rejected` status and revert to `Draft` for teacher correction.
  - Rejection reason, approver ID, and timestamp MUST be logged and displayed to the entering teacher.
  - No mark in a rejected batch shall count as an official or approved score.
- **FR-028**: Direct modification of numeric scores by an approver during the approval action MUST be prohibited; approvers MUST either approve as submitted or reject for teacher correction.

#### Post-Approval Corrections and Versioning (ACD-08)

- **FR-029**: Modifying an `Approved` student mark record MUST require an authorized user with the `marks:correct` capability.
- **FR-030**: A post-approval correction MUST require a valid new score or status and a mandatory non-empty correction reason.
- **FR-031**: Executing a correction MUST NOT overwrite the existing database record. Instead, system MUST:
  - Create a new Mark Record Version marked as `Approved` and current.
  - Mark the previous version as `Superseded`.
  - Record the corrector ID, timestamp, correction reason, and link to prior version ID.
- **FR-032**: Recalculate pass/fail status immediately for the corrected record.

#### Operational Constraints & Audit Expectations

- **FR-033**: All setup actions (ACD-06), test session changes (ACD-10), marks drafts, submissions, approvals, rejections, and corrections (ACD-08) MUST produce append-only audit events capturing actor ID, action type, target resource ID, timestamp, prior state, new state, and reason text.
- **FR-034**: In an `Archived` or `Closed` academic session, all exam setups, test sessions, marks entries, approvals, and corrections MUST be strictly read-only.
- **FR-035**: All user interfaces and state transitions MUST support keyboard navigation, clear text status labels (not color-only), WCAG 2.2 AA accessibility standards, and responsive reflow.

## Key Entities

- **Examination Event**: A formal exam event (e.g., Mid-Term 2026) defined by title, exam code, session ID, start/end dates, target classes, and lifecycle status (`Draft`, `Scheduled`, `Published`, `Completed`, `Archived`).
- **Exam Paper**: An individual subject assessment within an examination event, specifying subject ID, class section ID, date, start time, duration, maximum marks, passing threshold, weightage, and venue allocation.
- **Test Session**: A routine assessment unit (e.g., Unit Test 1) bound to a session class and subject, specifying title, category, test date, max marks, passing threshold, and status (`Draft`, `Active`, `Completed`, `Archived`).
- **Student Mark Record**: The core evaluation unit for one student in an exam paper or test session, containing score, participation status (`Present`/`Absent`/`Exempt`), passing status (`Pass`/`Fail`/`Exempt`), status flag (`Draft`/`Submitted`/`Approved`/`Rejected`), entry actor, and timestamp.
- **Mark Record Version**: Versioned record preserving historical values when an approved mark is corrected, referencing superseded version ID, corrector ID, correction timestamp, and reason.
- **Marks Batch Submission**: Grouping of mark records for an exam paper or test session submitted together for approval, tracking batch status (`Draft`, `Submitted`, `Approved`, `Rejected`), submitter, approver, submission time, approval/rejection time, and rejection reason.
- **Exam Audit Event**: Protected, append-only record tracking all state changes, approvals, rejections, schedule edits, and corrections across ACD-06, ACD-08, and ACD-10.

## Actors and Permissions

| Actor | Permitted behavior | Explicit limits |
|-------|--------------------|-----------------|
| Exam Administrator / Coordinator | Create, edit, schedule, and publish examination events and exam papers (ACD-06); create and manage test sessions (ACD-10); view all marks; modify published exam paper date/time with `exam:schedule-revision` capability. | Cannot submit or approve teacher marks without explicit `marks:submit` or `marks:approve` capability. |
| Subject Teacher | Enter, edit, and save draft marks for assigned session-class subjects (TCH-04); submit complete draft marks batches for approval (ACD-08). | Cannot create formal exam events; cannot approve or reject submitted marks; cannot edit marks after submission unless rejected back to Draft. |
| Marks Approver (HOD / Principal / Exam Head) | Review submitted marks batches; Approve or Reject batches with mandatory reasons (ACD-08); view class statistics. | Cannot alter numeric scores directly during approval; cannot perform post-approval corrections without `marks:correct` capability; cannot publish to students without `marks:publish`. |
| Marks Publisher (Principal / Exam Head / Admin) | Publish approved marks batches to student portal; view publication status and audit logs. | Cannot approve unsubmitted batches; cannot alter approved marks; cannot perform corrections. |
| Marks Corrector | Perform audited corrections on previously approved mark records with mandatory justification reasons. | Cannot approve unsubmitted batches; cannot alter audit logs or purge version history; cannot publish. |
| Academic Viewer | View published exam schedules, test session lists, and approved mark summaries for permitted classes. | Cannot create exams, enter marks, submit, approve, correct, or publish marks. |
| Student | View only their own published examination schedules, test session dates, and approved individual paper marks (STU-02). | Cannot view draft marks, unapproved submissions, other students' marks, or setup configurations; cannot see approved-but-unpublished marks. |

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: At least 90 percent of authorized Exam Administrators can configure a multi-paper examination event, resolve schedule conflicts, and publish the schedule within 5 minutes on their first attempt using prepared schedule data.
- **SC-002**: In schedule validation testing, 100 percent of exam paper setup attempts on non-working calendar days (holidays) or with room/time slot overlaps are detected and blocked prior to publishing.
- **SC-003**: In marks validation testing, 100 percent of score entries exceeding maximum marks, negative scores, or invalid decimal formats are rejected with explicit error messages.
- **SC-004**: In roster submission completeness testing, 100 percent of draft marks batches with unflagged or blank student entries are blocked from submission until every roster student is marked `Present`, `Absent`, or `Exempt`.
- **SC-005**: In approval workflow testing, 100 percent of approved marks batches lock student entries against direct editing, and 100 percent of rejected batches revert to `Draft` with recorded rejection reasons accessible to the entering teacher.
- **SC-006**: In post-approval correction testing, 100 percent of mark corrections generate an immutable version record, preserve the superseded version, and log corrector ID and mandatory justification reason.
- **SC-007**: In authorization testing, 100 percent of requests lacking explicit capabilities (`exam:setup`, `test_session:manage`, `marks:entry`, `marks:approve`, `marks:correct`, `marks:publish`) are denied without state change, and students view 0 unapproved or peer mark records.
- **SC-007a**: In publish-results workflow testing, 100 percent of approved-but-unpublished marks batches remain hidden from students; only batches explicitly published via `marks:publish` become visible to the respective students, with publisher ID and timestamp recorded in audit logs.
- **SC-008**: In audit evidence testing, 100 percent of exam setup changes, test session activations, marks submissions, approvals, rejections, corrections, and publications produce tamper-evident audit records.
- **SC-009**: Under a test payload of 200 classes, 5,000 students, and 50,000 mark records, 95 percent of marks batch validation, submission, and approval queries complete in under 2 seconds.
- **SC-010**: All user interface workflows for exam scheduling, test session creation, marks entry, and approval comply 100 percent with WCAG 2.2 AA accessibility standards, supporting keyboard navigation and screen reader contrast.
- **SC-011**: In failure recovery testing, 100 percent of interrupted or failed submission/approval transactions roll back completely, leaving no partial or corrupt mark states.
- **SC-012**: In scope auditing, 0 report-card generation, GPA calculation, class ranking (`ACD-09`), timetable management (`ACD-07`), or attendance approval (`ACD-05`) implementation details exist within this feature.

## Assumptions

- Academic sessions, classes, subjects, and academic calendars are configured under ACD-01 through ACD-04 and serve as upstream prerequisites for exam and test session scheduling.
- Teacher-to-class-subject assignments are managed under ACD-03, supplying authority for teacher marks entry (TCH-04).
- Student roster enrollments are authoritative and available per session-class offering.
- Marks entry is numerical or status-based (`Present`, `Absent`, `Exempt`); grading scale conversions, GPA, and report cards belong to ACD-09 and are strictly excluded.
- The school operates with active session boundaries, and closed/archived sessions are read-only.
- English is the primary system language, with locale formatting applied to dates and numbers based on school profile settings.

## Dependencies

- Academic structure, sessions, classes, subjects, and published calendar revisions from ACD-01 through ACD-04.
- Teacher assignments to classes/subjects from ACD-03.
- Upstream teacher marks entry contract from `TCH-04`.
- Authenticated user session and school context resolution.
- Role and permission administration system capable of granting granular capabilities listed in Actors and Permissions.
- Append-only audit logging service.

## Explicit Exclusions

- Report cards, GPA calculations, transcripts, and class rank generation (`ACD-09`).
- Class timetable scheduling and master timetable management (`ACD-07`).
- Student attendance tracking and approval (`ACD-05`).
- Device-based attendance (`DEV-01`, `DEV-02`).
- Student admission, fee collection, billing, or financial ledger integrations.
- Parent / guardian notifications and portal views.

## Source-Requirement Traceability

| Source | Source requirement | Covered by | Scope interpretation |
|--------|--------------------|------------|----------------------|
| ACD-06 | Examination Setup & Scheduling | User Story 1; FR-007–FR-012; Examination Event, Exam Paper entities; SC-001, SC-002 | Setup, schedule, validate, and publish formal exam events and papers with schedule conflict and calendar validation (including cross-type conflicts with Test Sessions). |
| ACD-08 | Marks approval | User Story 3, 4; FR-017–FR-032, FR-025a; Student Mark Record, Marks Batch Submission, Mark Record Version; SC-003–SC-007a | Govern marks entry validation, draft saving, batch submission, approval/rejection workflows, post-approval versioned corrections, and separate publish-results step. |
| ACD-10 | Test Sessions | User Story 2; FR-013–FR-016a; Test Session entity; SC-001, SC-009 | Configure and manage routine/continuous assessment sessions (quizzes, unit tests) utilizing the ACD-08 marks pipeline; Completed status closes entry without auto-submit. |
| TCH-04 (upstream input) | Mark results / exams / test sessions | User Story 3; FR-017–FR-023; Subject Teacher actor; SC-003, SC-004 | Teachers enter draft marks and submit roster-complete batches for published exams and active test sessions. |
| STU-02 (upstream input) | View attendance, marks, results | User Story 1, 2, 3, 4; FR-006; Student actor; SC-007, SC-007a | Authenticated students view their own published exam schedules and approved individual mark scores only; approved-but-unpublished marks are hidden. |
