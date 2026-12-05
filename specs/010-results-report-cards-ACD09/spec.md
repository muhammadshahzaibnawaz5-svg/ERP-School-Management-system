# Feature Specification: Results and Report Cards

**Feature Branch**: `010-results-report-cards`

**Created**: 2026-12-05

**Status**: Draft

**Input**: User description: "$ARGUMENTS"

## Scope Authority

This specification is limited to the following requirements in `Requirements.md`:

| Requirement | Authoritative wording | Interpretation in this feature |
|-------------|-----------------------|--------------------------------|
| ACD-09 | Results & Report cards | Calculate total marks, aggregate percentages, determine passing/failing status, assign grading scales/letters, compute class-level/section-level rank where authorized, prepare and format student report cards, and manage the review, publication, availability, and correction lifecycle for final academic results. |

Upstream inputs required by this feature include:
- Approved marks batches and student individual mark records from Examination Setup, Marks Approval, and Test Sessions (`ACD-06`, `ACD-08`, `ACD-10`, `TCH-04`).
- Student enrollment, class, and section rosters (`ACD-01`, `ACD-02`, `STU-*`).
- Grading scale configurations, passing rules, and weightings configured under examination setup (`ACD-06`).
- School profile branding, logo, header details, and localization settings (`SET-02`, `SET-03`).

No behavior in this specification expands into timetable management (`ACD-07`), student attendance approval (`ACD-05`), device-based attendance (`DEV-01`, `DEV-02`), fee collection or dues verification (`FEE-*`), staff payroll (`STF-*`), or any other module in `Requirements.md` outside the strict bounds of ACD-09 and its necessary inputs. Grading formulas, score weighting, passing thresholds, and grading scale boundaries are derived from upstream examination configuration (`ACD-06`) or system settings; no arbitrary grading formulas or ranking methodologies are invented.

## Clarifications

### Session 2026-12-05

- Q: What grading formulas and score aggregation methods should be used for computing total marks and percentages? → A: Total marks earned divided by maximum possible marks for the term/exam, adjusted by paper weightages configured during examination setup (ACD-06), rounded to 2 decimal places using half-up (banker's rounding).
- Q: How should student ranking within a class or section be calculated and displayed? → A: Ranking is sorted descending by aggregate percentage among students who have valid scores for all mandatory papers (excluding excused/exempt papers). Tied percentages share the same rank (e.g., 1st, 2nd, 2nd, 4th), and ranking can be toggled on/off in report card configuration.
- Q: What constitutes complete data versus incomplete data when generating report cards, and how should missing or unapproved marks be handled? → A: Report card generation requires all paper marks for the student in the target exam term to be in `Approved` status. If any paper mark is missing, draft, or rejected, the report card generation for that student is blocked or flagged with an "Incomplete Data - Pending Marks Approval" warning, preventing premature publication of partial report cards.

### Session 2026-12-05 (Clarification Session)

- Q: What are the exact configuration options for handling exam papers a student missed due to mid-term enrollment, and how does each option affect the student's aggregate percentage and class ranking? → A: Each missed paper is marked `Exempt`/`Not Applicable` with required administrative sign-off; paper is excluded from both numerator and denominator of percentage calculation; student shown in report card with available paper results only, excluded from class ranking.
- Q: When multiple guardians are linked to a student, which specific guardians are authorized to view and download the student's published report cards in their portal? → A: All verified guardians (Parents/Guardians) linked to a student in the student master record (STU-*) can view and download the student's published report cards.
- Q: Should the report card template display numeric marks and percentages alongside grade letters, or should it be configurable to show only grades? → A: Report cards display both numeric marks (obtained/maximum), percentages, and grade letters for both individual subjects and the aggregate summary by default.
- Q: Should the formal publication of a result batch automatically trigger notifications to students and parents through their configured communication channels? → A: Yes; executing the `Publish Results` action automatically triggers notifications (SMS, Email, or WhatsApp, based on configuration) to all authorized guardians and students, and also displays a notification alert within the student and guardian portals.
- Q: When a previously published result batch undergoes a mark correction, does the system automatically re-publish the corrected report cards to the portal, or must the administrator manually re-execute the `Publish Results` action? → A: Manual re-publish required after correction; when a previously published result batch is corrected, the affected report card version is marked `Superseded` and a new current version is generated. However, re-publication is not automatic — the administrator must explicitly re-execute the `Publish Results` action to make the corrected report cards visible in the portal.

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Result Calculation and Preparation (Priority: P1)

An Examination Officer or Academic Coordinator initiates result calculation and report card preparation for an academic term or formal examination event once all constituent subject marks are fully approved under ACD-08. The system aggregates paper scores using configured weightages, computes total marks, percentages, grade letters, and class/section ranks, and generates draft report cards.

**Why this priority**: Result calculation and preparation (ACD-09) is the core operational prerequisite that converts approved subject-level marks into synthesized student academic performance summaries.

**Independent Test**: Provide an exam term with approved marks batches for all enrolled students in a class, trigger result calculation, verify that total marks, percentage, grade, and class rank are accurately computed according to weightages, and confirm that draft report cards are successfully generated and stored.

**Acceptance Scenarios**:

1. **Given** an academic term or formal examination event where all constituent exam papers and test sessions have `Approved` marks batches (ACD-08), **When** an authorized Examination Officer initiates result calculation for a target class/section, **Then** the system computes aggregate total marks, percentage (rounded to 2 decimal places), applies grading scales, computes class/section ranks, and saves the results in `Draft` status.
2. **Given** result calculation initiated when one or more student marks for required exam papers are in `Draft`, `Submitted`, or `Rejected` status, **When** the system validates data completeness, **Then** calculation is blocked for affected students, and an explicit "Incomplete Data - Pending Marks Approval" error listing missing/unapproved papers is displayed.
3. **Given** calculated results in `Draft` status, **When** an authorized reviewer inspects score distribution and student grade summaries, **Then** they can view aggregate totals, pass/fail counts, and individual breakdowns before formal review.

---

### User Story 2 - Result Review and Publication (Priority: P1)

An authorized Academic Head or Principal reviews calculated result drafts, performs necessary audits against source marks, and approves the results. Once approved, an authorized administrator publishes the results batch, making report cards and result summaries available to students and parents through their respective portals.

**Why this priority**: Review and publication (ACD-09) provides the institutional governance gate ensuring that calculated results and report cards are formally verified before release.

**Independent Test**: Review a calculated result batch in `Draft` status, approve it (transitioning to `Approved`), then execute the publication action, and verify that report cards transition from hidden to `Published` status and become accessible in the student and parent portals.

**Acceptance Scenarios**:

1. **Given** calculated results in `Draft` status and an authorized Result Reviewer, **When** the reviewer approves the result batch, **Then** the batch transitions to `Approved` status, recording reviewer ID and approval timestamp.
2. **Given** an `Approved` result batch, **When** an authorized administrator executes the `Publish Results` action, **Then** the result batch and corresponding report cards transition to `Published` status, making them visible in student and parent portals, while recording publisher ID and timestamp in audit logs.
3. **Given** a result batch that has been approved but not yet published, **When** a student or parent attempts to view report cards in their portal, **Then** access is denied and no unpublished results or report cards are displayed.

---

### User Story 3 - Report Card Viewing and Production (Priority: P2)

Authenticated students, parents, and authorized school staff view, download, or print official report cards. The report card presents school branding (logo, header), student demographics, academic session details, subject-wise marks, grades, attendance summaries, aggregate percentage, grade, class rank, teacher remarks, and principal sign-off lines.

**Why this priority**: Report card viewing and production (ACD-09) delivers the tangible artifact of academic performance to students, parents, and administrative files.

**Independent Test**: Access the student or parent portal for an authenticated student with published results, view the online report card, and generate a printable PDF version, verifying that school branding, subject breakdown, attendance summary, rank, and signatures render correctly without layout overflow.

**Acceptance Scenarios**:

1. **Given** an authenticated student or linked parent and a `Published` report card for an academic term, **When** they access the report card view in their portal, **Then** the system displays the complete report card with school branding, subject-wise marks, grade, attendance summary, and remarks.
2. **Given** an authorized staff member (Teacher, HOD, Admin) and an approved or published report card, **When** they request a batch PDF export or individual printout, **Then** the system generates a formatted, print-ready PDF document adhering to school profile print settings and page-break rules.
3. **Given** a student with an incomplete academic record or unpublished results, **When** portal viewing or report card download is requested, **Then** access is restricted and a message indicating results are not yet available is shown.

---

### User Story 4 - Corrections and Audit History (Priority: P3)

When subject marks are corrected post-approval via ACD-08 or administrative adjustments are required, authorized staff perform audited result corrections. The system recalculates affected student aggregates, generates new report card versions, marks prior versions as superseded, and preserves complete audit trails.

**Why this priority**: Corrections and audit history (ACD-09) ensures institutional accountability and traceability when underlying marks or result parameters are modified after initial publication.

**Independent Test**: Modify an approved subject mark via the ACD-08 correction workflow, trigger result recalculation, verify that the student's aggregate score, percentage, rank, and report card are automatically updated to a new version, and confirm that audit logs capture the correction reason and actor ID.

**Acceptance Scenarios**:

1. **Given** an approved or published report card where underlying subject marks are corrected under ACD-08, **When** system detects mark updates or manual authorized adjustments, **Then** it flags the affected result batch for recalculation.
2. **Given** a flagged result batch and an authorized corrector, **When** recalculated and re-approved, **Then** a new report card version is generated and marked current, the previous version is marked `Superseded`, and an audit event recording actor, timestamp, and correction reason is logged.
3. **Given** a historical report card version, **When** an authorized auditor inspects version history, **Then** both current and superseded report card versions and audit logs remain accessible for inspection.

---

### Edge Cases

- **Student joins class mid-term / after initial assessments**: If a student is enrolled after one or more exam papers in the term occurred, each missed paper is marked `Exempt`/`Not Applicable` with required administrative sign-off; the paper is excluded from both numerator and denominator of percentage calculation; the student is shown in the report card with available paper results only and excluded from class ranking.
- **All students absent or excused in a paper**: If an entire class is marked Absent or Exempt for a specific paper, the paper contributes 0 maximum points to the aggregate denominator for rank calculation, preventing division by zero or skewed percentages.
- **Tied student ranks**: Students with identical aggregate percentages receive the same rank (e.g., two students tied for 2nd place receive rank "2", and the next student receives rank "4").
- **Zero maximum marks denominator**: If total maximum marks across evaluated papers sum to zero, result calculation is blocked with a configuration error message.
- **Concurrent result publishing and subject mark correction**: If a subject mark is modified while results are in the process of publication, the publication action is blocked, and the batch status reverts to require re-audit and recalculation.
- **Archived Academic Session**: Once an academic session is closed or archived, all result batches and report cards become strictly read-only; no recalculations, approvals, publications, or corrections can be executed.

## Requirements *(mandatory)*

### Functional Requirements

#### Scope and Access Control

- **FR-001**: The feature MUST manage only result calculation, aggregate percentage and grade determination, class/section ranking, report card formatting and production, review, publication, viewing, and correction workflows (`ACD-09`). It MUST consume approved marks from `ACD-06`/`ACD-08`/`ACD-10` and MUST NOT own exam setup, marks approval, timetable management (`ACD-07`), attendance approval (`ACD-05`), or fee management (`FEE-*`).
  Owned entities: Result Batch, Report Card, Report Card Version, Result Audit Event, Paper Mark (read-only reference). Owned operations: calculation, review, approval, publication, correction, viewing, PDF generation, notification dispatch.
- **FR-002**: Every view and action within this feature MUST require an authenticated user with explicit capability grants for the active school context. Unauthenticated or unauthorized access MUST be denied by default. Capabilities MUST be granular and separable across:
  - `results:calculate` (Initiate result calculation and draft report card generation)
  - `results:review` (Inspect draft result calculations, score distributions, and grade summaries)
  - `results:approve` (Approve or reject calculated result batches)
  - `results:publish` (Publish approved results and report cards to student/parent portals)
  - `results:correct` (Perform audited corrections on calculated results)
  - `results:view` (View approved or published report cards and result summaries)
  Possessing one capability grant MUST NOT automatically confer any other capability.
- **FR-003**: All authorization denials MUST prevent state modifications, disclose zero protected result details, and log protected audit events containing actor, requested action, target resource, timestamp, and denial reason.
- **FR-004**: Student and parent portal visibility MUST be restricted strictly to `Published` report cards for authorized enrolled children. All verified guardians (Parents/Guardians) linked to a student in the student master record (STU-*) are authorized to view and download the student's published report cards. Students and parents MUST NOT view draft results, unapproved batches, internal audit notes, or peer report cards.

#### Result Calculation & Preparation (ACD-09)

- **FR-005**: Result calculation MUST require that all constituent exam papers and test sessions assigned to the evaluation term have `Approved` marks batches under ACD-08. If any constituent mark for a given student is in `Draft`, `Submitted`, or `Rejected` status, calculation for **that student only** MUST be blocked with an incomplete-data error listing unapproved papers. Calculation proceeds for other students in the batch.
- **FR-006**: The feature MUST calculate aggregate student performance for an academic term or exam event:
  - Sum earned weighted marks across all evaluated papers.
  - Divide by total possible maximum weighted marks to derive percentage.
  - Round percentages to 2 decimal places using half-up (banker's rounding).
  - Assign grade letters and grade points according to grading scale configuration (`ACD-06`).
- **FR-007**: The feature MUST compute student ranking within the class or section:
  - Ranked descending by aggregate percentage among students with complete evaluated papers.
  - Handle ties by assigning identical rank numbers to students with equal percentages.
  - Provide an administrative configuration toggle to enable or disable class ranking display on report cards.
- **FR-008**: Calculated results and report cards MUST be saved in `Draft` status initially, allowing administrative review before formal approval.

#### Review, Approval & Publication Workflow (ACD-09)

- **FR-009**: An authorized Result Reviewer (`results:approve`) MUST be able to inspect calculated results, class grade distributions, and individual report cards.
- **FR-010**: The reviewer MUST be able to `Approve` or `Reject` the result batch as a single unit. Rejection MUST require a mandatory non-empty justification reason and return the batch to `Draft`.
- **FR-011**: Upon approval, result records transition to `Approved` status, recording approver ID and timestamp. Approved results remain hidden from student and parent portals until explicitly published.
- **FR-012**: An authorized administrator (`results:publish`) MUST be able to `Publish Results` for an approved result batch. Upon publication:
  - Report cards transition to `Published` status and become accessible in student and parent portals.
  - Publisher ID and timestamp are recorded in audit logs.

#### Report Card Viewing & Production (ACD-09)

- **FR-013**: The report card layout MUST display both numeric marks (obtained/maximum), percentages, and grade letters for both individual subjects and the aggregate summary **by default**. Specifically, it MUST include:
  - School profile branding (school name, logo, address) from `SET-02`.
  - Student identity details (name, admission number, class, section, roll number).
  - Academic session and evaluation term title.
  - Subject-wise breakdown (subject name, maximum marks, marks obtained, percentage, grade, and teacher remarks).
  - Attendance summary (total working days, days present, attendance percentage) sourced from `ACD-05`.
  - Aggregate performance summary (total marks obtained, total maximum marks, overall percentage, overall grade, and class/section rank).
  - Sign-off lines for Class Teacher, Principal, and Parent acknowledgment.
- **FR-014**: The feature MUST support generating printable PDF report cards individually and in batched downloads, adhering to school print page-break rules and branding templates (`SET-02`).

#### Corrections and Audit History (ACD-09)

- **FR-017**: Modifying an approved or published report card due to underlying mark corrections (`ACD-08`) or administrative adjustments MUST require `results:correct` capability.
- **FR-018**: Executing a correction MUST require a mandatory non-empty justification reason and MUST preserve version history:
  - Create a new report card version marked as `Published` or `Approved` and current.
  - Mark the previous version as `Superseded`.
  - Record corrector ID, timestamp, and reason in audit logs.
- **FR-019**: All setup, calculation, review, approval, publication, and correction actions MUST produce append-only audit events capturing actor ID, action type, target resource ID, timestamp, prior state, new state, and reason text.
- **FR-020**: In an `Archived` or `Closed` academic session, all result calculation, approvals, publications, and corrections MUST be strictly read-only.
- **FR-021**: All user interfaces and state transitions MUST support keyboard navigation, clear text status labels (not color-only), WCAG 2.2 AA accessibility standards, and responsive reflow.

## Key Entities

- **Result Batch**: Administrative grouping of student results for an evaluation term or exam event, tracking lifecycle status (`Draft`, `Approved`, `Published`, `Rejected`), creator, approver, publisher, and timestamps.
- **Report Card**: The formal student performance document for an evaluation term containing aggregated subject scores, grades, attendance summary, rank, teacher remarks, and version identifier.
- **Report Card Version**: Versioned record preserving historical report card instances when results are corrected, referencing superseded version ID, corrector ID, correction timestamp, and reason.
- **Result Audit Event**: Protected, append-only record tracking all calculation, approval, publication, correction, and viewing actions across ACD-09.

## Actors and Permissions

| Actor | Permitted behavior | Explicit limits |
|-------|--------------------|-----------------|
| Examination Officer / Academic Coordinator | Initiate result calculation and draft report card generation (`results:calculate`); view result drafts and reports. | Cannot approve, publish, or correct results without explicit `results:approve`, `results:publish`, or `results:correct` capability. |
| Result Reviewer / Principal / HOD | Review calculated result batches and score distributions; Approve or Reject batches with mandatory reasons (`results:approve`). | Cannot calculate or publish results without explicit `results:calculate` or `results:publish` capability; cannot alter underlying marks directly. |
| Result Publisher (Admin / Principal) | Publish approved result batches and report cards to student and parent portals (`results:publish`). | Cannot approve unsubmitted/draft batches; cannot alter result scores or perform post-publication corrections without `results:correct`. |
| Result Corrector | Perform audited corrections on previously approved or published report cards with mandatory justification reasons (`results:correct`). | Cannot approve ordinary result batches without `results:approve`; cannot purge audit logs or version history. |
| Academic Viewer | View approved or published report cards and result summaries for permitted classes. | Cannot calculate, approve, publish, or correct results. |
| Student / Parent | View only their own `Published` report cards and academic performance summaries for enrolled children. | Cannot view draft results, unapproved batches, internal audit logs, or peer report cards. |

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: At least 90 percent of authorized Examination Officers can initiate and complete result calculation and draft report card generation for a class of 50 students within 30 seconds using prepared approved marks data.
- **SC-002**: In data completeness testing, 100 percent of result calculation attempts containing unapproved, draft, or missing subject marks are blocked with an explicit error identifying unapproved papers.
- **SC-003**: In aggregation and grading testing, 100 percent of student aggregate percentages, rounding (banker's rounding to 2 decimal places), and grade letter assignments match exact configured weighting rules and grading scales.
- **SC-004**: In ranking testing, 100 percent of student class/section ranks correctly reflect descending percentage order, properly handle tied percentages with identical rank numbers, and respect administrative toggle settings.
- **SC-005**: In approval and publication workflow testing, 100 percent of approved results remain hidden from student and parent portals until explicitly published via `results:publish`, and 100 percent of rejected batches revert to `Draft` with recorded reasons.
- **SC-006**: In report card production testing, 100 percent of generated report cards and PDF exports include verified school branding, subject breakdowns, attendance summaries, ranks, and sign-off lines without layout defects.
- **SC-007**: In correction testing, 100 percent of post-approval result corrections generate an immutable version record, preserve the superseded report card version, and log corrector ID and mandatory justification reason.
- **SC-008**: In authorization testing, 100 percent of requests lacking explicit capabilities (`results:calculate`, `results:review`, `results:approve`, `results:publish`, `results:correct`, `results:view`) are denied without state change, and students/parents view 0 unapproved or peer report cards.
- **SC-009**: In audit evidence testing, 100 percent of result calculations, approvals, publications, rejections, and corrections produce tamper-evident audit records.
- **SC-010**: Under a test payload of 200 classes, 5,000 students, and 50,000 term mark records, 95 percent of result calculation, aggregation, and report card retrieval queries complete in under 2 seconds.
- **SC-011**: All user interface workflows for result calculation, review, report card viewing, and PDF export comply 100 percent with WCAG 2.2 AA accessibility standards, supporting keyboard navigation and screen reader contrast.
- **SC-012**: In failure recovery testing, 100 percent of interrupted or failed result calculation or publication transactions roll back completely, leaving no partial or corrupt result states.
- **SC-013**: In scope auditing, 0 timetable management (`ACD-07`), attendance approval (`ACD-05`), fee management (`FEE-*`), or staff payroll (`STF-*`) implementation details exist within this feature.

## Assumptions

- Subject marks and test session assessments are fully approved under ACD-08 prior to result calculation.
- Student attendance summaries for the term are provided by student attendance module (ACD-05).
- School profile branding, logos, and print templates are configured under SET-02.
- Grading scales, pass rules, and paper weightages are established during examination setup (ACD-06).
- English is the primary system language, with locale formatting applied to dates and numbers based on school profile settings.

## Dependencies

- Approved marks batches and student mark records from ACD-06, ACD-08, and ACD-10.
- Student attendance summaries from ACD-05.
- School profile branding and configuration from SET-02.
- Academic sessions, classes, sections, and student enrollments from ACD-01 through ACD-02.
- Role and permission administration system capable of granting granular capabilities listed in Actors and Permissions.
- Append-only audit logging service.

## Explicit Exclusions

- Exam paper scheduling, test session management, and teacher marks entry (`ACD-06`, `ACD-08`, `ACD-10`, `TCH-04`).
- Class timetable scheduling and master timetable management (`ACD-07`).
- Student attendance tracking and approval (`ACD-05`).
- Device-based attendance (`DEV-01`, `DEV-02`).
- Fee collection, billing, challans, or financial ledgers (`FEE-*`).
- Staff payroll, attendance, and salary (`STF-*`).
- Public self-service admission or external parent portal registration outside verified student links.

## Source-Requirement Traceability

| Source | Source requirement | Covered by | Scope interpretation |
|--------|--------------------|------------|----------------------|
| ACD-09 | Results & Report cards | User Story 1, 2, 3, 4; FR-001–FR-021; Result Batch, Report Card, Report Card Version entities; SC-001–SC-013 | Total marks calculation, percentage aggregation, grade assignment, class ranking, report card production, review, approval, publication, viewing, and audited corrections. |
| ACD-05 (upstream input) | Student attendance view and approve | User Story 3; FR-015; Report Card entity | Attendance summaries (total working days, days present, percentage) included as read-only display data on report cards. |
| ACD-06 / ACD-08 (upstream input) | Examination Setup & Marks Approval | User Story 1, 4; FR-007, FR-017; Result Batch entity | Consumes approved marks batches and examination weighting/grading configurations as authoritative input for result calculation. |
| SET-02 (upstream input) | School Profile | User Story 3; FR-015; Report Card entity | Renders school name, logo, address, and branding headers on report cards and PDF exports. |
| STU-02 (upstream input) | View attendance, marks, results | User Story 3; FR-006; Student / Parent actors | Authenticated students and parents view only `Published` report cards for authorized enrolled children. |
