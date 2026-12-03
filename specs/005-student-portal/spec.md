# Feature Specification: Student Portal

**Feature Branch**: Not created (no `before_specify` hook configured)

**Created**: 2026-12-03

**Status**: Draft — literal STU-01 to STU-04 scope

**Input**: User description: "Create the Student Portal feature using only STU-01 through STU-04 from Requirements.md. Cover student login, authorized viewing of attendance, marks and results, fee reminders, and event reminders. Define prioritized journeys, identity and access boundaries, visibility rules, empty and unavailable states, permission-denied behavior, reminder presentation, privacy, assumptions, dependencies on Academics, Fees, and Events, explicit exclusions, traceability, and measurable success criteria. Do not add profile editing, messaging, course enrollment, payments, or unsupported self-service capabilities."

## Scope Authority

`Requirements.md` supplies only STU-01 (Login), STU-02 (View attendance, marks, results), STU-03 (Fee reminders), and STU-04 (Events reminders) for this feature. The Student Portal is a read-only, authenticated, student-facing view of information that other modules already own and maintain. This feature owns the student sign-in experience, the identity and access boundary around one student's own records, the read-only presentation of attendance, marks, results, fee reminders, and event reminders, and the privacy, empty-state, unavailable-state, and permission-denied behavior that protect that presentation.

The portal does not create, approve, calculate, correct, or delete any attendance, mark, result, fee, or event information. Approved attendance and its percentage, approved marks, and published results are supplied by Academics (ACD-05, ACD-08, ACD-09). Outstanding fee amounts and due dates are supplied by Fees (FEE-05, FEE-09). Events, their audience, and their published, postponed, cancelled, or completed lifecycle are supplied by School Events (EVT-01, EVT-03). This specification defines only what a signed-in student may see, what must remain hidden, how the portal behaves when there is nothing to show or a source is unavailable, and what this feature must never do.

The portal is exclusively for students viewing their own information. It is not a guardian portal, a staff or administrator console, a messaging channel, a payment channel, an enrollment tool, or a self-service profile system.

## Clarifications

### Session 2026-12-03

- Q: When a student leaves, graduates, or transfers out of the school, when should their Student Portal access end? → A: Access ends when enrollment ends or the student leaves or transfers; sign-in is denied and records are retained under school policy.
- Q: Should a student see attendance as soon as it is recorded, or only after Academics approves it? → A: Only attendance approved by Academics is visible; unapproved entries stay hidden and are presented as not yet available.
- Q: Should fee and event reminders appear in a summary on the portal home, or only inside their dedicated sections? → A: The home view shows a concise fee and event reminder summary, and each item leads to its full dedicated section.
- Q: Should the portal show only the current academic session's attendance, marks, and results, or also records from prior sessions? → A: Only the active academic session is shown; prior-session attendance, marks, and results are not available.
- Q: When no academic session is active, or the student's enrollment cannot be resolved, should the academic sections show as unavailable or as empty? → A: Unavailable, with a safe retry; the portal must not imply that no records exist or guess a session or audience.

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Sign In and Reach Only My Own Portal (Priority: P1)

A student with a school-issued portal account signs in, the portal establishes the student's own identity and active school context, and the student reaches a home view that shows only the sections they are authorized to see: attendance, marks and results, fee reminders, and event reminders, together with a concise summary of the student's fee and event reminders. Signing out ends access, and a different account on the same device sees only its own information.

**Why this priority**: STU-01 is the prerequisite for every protected view. Without a correct identity and access boundary, the remaining student views cannot be offered safely.

**Independent Test**: Sign in as two different students on the same device, attempt invalid credentials, attempt an account that is not a student, allow a session to expire, sign out, and request another student's record directly; compare what each account can see and what the portal discloses in each case.

**Acceptance Scenarios**:

1. **Given** a student has valid school-issued credentials, **When** the student signs in, **Then** an authenticated session is established, the portal identifies the student by their own name and student identity, and the home view presents only that student's available sections together with a summary of their fee and event reminders.
2. **Given** credentials are missing, invalid, or belong to a disabled account, **When** sign-in is attempted, **Then** the attempt is denied with a single non-sensitive message that does not reveal whether the account exists, and no portal data is shown.
3. **Given** an authenticated account is not a student account, **When** the portal is requested, **Then** access is denied without revealing student information or portal content.
4. **Given** a student is signed in, **When** the student requests or navigates directly to another student's attendance, marks, results, fee reminder, or event reminder by any identifier, **Then** access is denied and no value, existence, or summary of the other student's record is disclosed.
5. **Given** a session has expired, been revoked, or been ended by sign-out, **When** a protected portal page is requested, **Then** the portal requires a new sign-in and reveals none of the previous student's information, including through browser history, back navigation, or a cached page.
6. **Given** repeated sign-in failures occur, **When** the existing authentication policy's attempt threshold is reached, **Then** further attempts are throttled or blocked according to that policy and the response remains non-sensitive.

---

### User Story 2 - View My Own Attendance (Priority: P2)

A signed-in student opens the attendance section and sees their own approved attendance and attendance percentage for the active academic session, presented read-only exactly as Academics maintains it.

**Why this priority**: STU-02 gives the student their first protected academic view and demonstrates the access boundary in a high-frequency record.

**Independent Test**: Sign in as a student with approved attendance, a student whose attendance is not yet approved, a student with none, and a student whose attendance was recently corrected and re-approved by the school; verify that each sees only their own current approved attendance, that the percentage matches Academics, and that no section is editable or comparable to another student.

**Acceptance Scenarios**:

1. **Given** the signed-in student has approved attendance in the active session, **When** the attendance section opens, **Then** the student sees their own attendance entries and their attendance percentage exactly as supplied by Academics, with no value recalculated by the portal.
2. **Given** another student's attendance exists, **When** the signed-in student views attendance, **Then** no other student's entry, class list, or aggregate is visible.
3. **Given** the school has corrected an attendance entry, **When** the student next views attendance, **Then** the current approved value is shown and the student has no control to edit, appeal, or delete it.
4. **Given** no attendance has been recorded for the student in the active session, **When** attendance is opened, **Then** an explicit empty state states that no attendance is available yet, and no fabricated, zero-filled, or inferred entry is shown.
5. **Given** attendance has been recorded but not approved by Academics, **When** attendance is opened, **Then** no entry, percentage, or partial value is shown and the section states that attendance is not yet available, distinct from the empty and unavailable states.
6. **Given** attendance cannot be loaded because its source is unavailable, **When** attendance is opened, **Then** an explicit unavailable state with a safe retry is shown, distinct from the empty and not-yet-available states, and no stale or partial attendance is presented as current.
7. **Given** no academic session is active or the student's enrollment cannot be resolved, **When** attendance is opened, **Then** an explicit unavailable state with a safe retry is shown, not an empty state, and no session, class, or section is guessed.

---

### User Story 3 - View My Own Marks and Results (Priority: P3)

A signed-in student opens the marks and results area and sees only marks approved by the school and results already published to students, including the subject, assessment, score, and any grade supplied with the official record.

**Why this priority**: STU-02 also covers marks and results, and their visibility depends on Academics approval and publication rules that must not be bypassed.

**Independent Test**: Prepare a student with approved marks, unapproved marks, a published result, and an unpublished result; verify that only the approved marks and published result are visible, that pending items are distinguishable from missing items, and that the displayed values match the official academic record.

**Acceptance Scenarios**:

1. **Given** the student has approved marks, **When** marks are viewed, **Then** only approved marks are shown with their assessment, subject, score, total, and any grade as supplied by Academics.
2. **Given** a mark exists but has not been approved, **When** the student views marks, **Then** that mark is not visible and its value is not implied, estimated, or shown as zero.
3. **Given** a result has been published to students, **When** results are viewed, **Then** the student sees their own published result and report-card content exactly as published by Academics.
4. **Given** a result exists but has not been published, **When** results are viewed, **Then** the result content is not visible and the portal states that results are not yet available, without disclosing any value or grade.
5. **Given** the student has no marks or no results in the active session, **When** each section opens, **Then** a distinct empty state is shown for that section and no score, grade, rank, or result is invented.
6. **Given** the source of marks or results is unavailable, **When** the section opens, **Then** an explicit unavailable state with a safe retry is shown and no cached or partial academic result is presented as current.
7. **Given** no academic session is active or the student's enrollment cannot be resolved, **When** marks or results are opened, **Then** an explicit unavailable state with a safe retry is shown, not an empty state, and no session, class, or section is guessed.
8. **Given** the student views marks or results, **When** the view is inspected, **Then** no other student's marks, class average, position, rank, or comparative statistic is present.

---

### User Story 4 - Receive My Own Fee Reminders (Priority: P4)

A signed-in student sees in-portal reminders on the portal home and in the fee reminder section for their own outstanding fees, including the remaining amount, the due date, and whether the due date is approaching or has passed, presented as information only.

**Why this priority**: STU-03 gives the student timely financial awareness without turning the portal into a billing or payment channel.

**Independent Test**: Sign in as a student with an upcoming due amount, an overdue amount, no outstanding dues, and an unavailable fee source; verify the reminder content, ordering, overdue labeling, empty state, and that no payment or adjustment action exists.

**Acceptance Scenarios**:

1. **Given** the student has outstanding fees, **When** fee reminders are viewed, **Then** each reminder shows the student's own description, remaining amount in the approved currency format, due date, and whether the due date is upcoming or passed, as supplied by Fees.
2. **Given** an outstanding fee is past its due date, **When** the reminder is presented, **Then** the overdue condition is stated in text and not conveyed by color alone.
3. **Given** the student has no outstanding fees, **When** fee reminders are viewed, **Then** an explicit "no outstanding fees" empty state is shown and no zero-amount or historical reminder is fabricated as a current due.
4. **Given** the fee source is unavailable, **When** fee reminders are viewed, **Then** an explicit unavailable state with a safe retry is shown and no stale balance is presented as current.
5. **Given** a fee reminder is presented, **When** the student interacts with it, **Then** the portal offers no payment, challan generation, receipt download, discount, adjustment, waiver, or dispute action, and the reminder is clearly informational rather than a bill or receipt.
6. **Given** another student has outstanding fees, **When** the signed-in student views fee reminders, **Then** no other student's amount, description, or due date is visible.

---

### User Story 5 - Receive My Own Event Reminders (Priority: P5)

A signed-in student sees in-portal reminders on the portal home and in the event reminder section for published school events whose audience includes that student, with the event's current schedule, and without registration, payment, or messaging behavior.

**Why this priority**: STU-04 completes the portal's informational value and depends on Events being published and targeted before anything can be shown.

**Independent Test**: Prepare published events targeted to the student, a published event for another audience, an unpublished event, a postponed event, a cancelled event, a completed event, and no events; verify exactly which reminders appear, which schedule is shown, and how each lifecycle state is presented.

**Acceptance Scenarios**:

1. **Given** a published event's audience includes the signed-in student, **When** event reminders are viewed, **Then** the event's title, current date and time, and supplied location or context are shown in chronological order.
2. **Given** an event is unpublished or its audience does not include the student, **When** event reminders are viewed, **Then** the event and any hint of its existence are not shown.
3. **Given** a published event is postponed, **When** the reminder is viewed, **Then** the updated date and time are shown and the superseded schedule is not presented as current.
4. **Given** an event is cancelled, **When** reminders are viewed, **Then** it is never presented as an upcoming event; if it is still within the reminder window, it is shown only as a cancellation notice without an upcoming schedule.
5. **Given** an event is completed, **When** reminders are viewed, **Then** it is not presented as an upcoming reminder.
6. **Given** no event matches the student's audience in the reminder window, **When** event reminders are viewed, **Then** an explicit empty state is shown and no sample or generic event is fabricated.
7. **Given** the event source is unavailable, **When** event reminders are viewed, **Then** an explicit unavailable state with a safe retry is shown and no stale event is presented as current.
8. **Given** an event reminder is presented, **When** the student interacts with it, **Then** the portal offers no registration, RSVP, ticket, payment, cost collection, or messaging action, and the event cost is not charged or collected here.

### Edge Cases

- The student signs in successfully but one or more of attendance, marks, results, fee reminders, or event reminders cannot be loaded; the portal shows the available sections and a per-section unavailable state rather than failing the whole portal or presenting partial data as complete.
- The active academic session changes while the student is signed in; the portal re-evaluates which session's information is current and never mixes two sessions in one view.
- The student's enrollment, class, or section changes; attendance, marks, results, and event audience are re-evaluated against the current enrollment, and stale information from the previous placement is not presented as current.
- No academic session is active, or the student's enrollment cannot be resolved; attendance, marks, results, and enrollment-dependent event reminders show an unavailable state with a safe retry, and no session, class, section, or audience is guessed.
- A fee reminder is generated while the student is viewing it, or a due date passes during the session; the next view reflects the current fee state, and the portal never presents a superseded amount as current.
- An event is postponed or cancelled while the student is viewing reminders; the next view reflects the current lifecycle and does not retain the superseded schedule as current.
- Attendance is recorded or approved, or an attendance correction is approved, while the student is viewing; the next view reflects the current approved state and never mixes approved and unapproved values.
- A mark or result is approved or published while the student is viewing the section; the student sees the state at the time of the view, and the portal never mixes pre-approval and post-publication content.
- Two different students use the same device in succession; signing out or session expiry prevents the second student from reaching the first student's cached or previously displayed pages.
- A student opens a deep link or bookmark to a protected section after signing out or after their account is revoked; access is denied with no protected content.
- A caller requests a prior academic session or a historical academic record by identifier; the request is denied or ignored and no prior-session content is shown.
- A student's enrollment ends while a session is active; the session is revoked, further protected reads are denied, and no protected content remains reachable.
- The portal is opened in more than one tab or window; every tab applies the same identity and access boundary, and ending the session invalidates all of them.
- A dependency returns an explicitly empty collection: this is shown as an empty state and never converted into an unavailable state; a dependency failure is shown as unavailable and never converted into an empty state.
- The home reminder summary and a dedicated reminder section do not load at the same time; each reflects its own current state, and neither substitutes stale or fabricated data for the other.
- The student's authentication policy requires a password change, account lock, or other credential action; the portal follows the existing authentication flow and discloses no portal data before that action succeeds.
- The school's language or presentation setting changes; portal text and formatting follow the active approved setting without changing any underlying record.

## Requirements *(mandatory)*

### Functional Requirements

**Authentication and identity**

- **FR-001**: Every portal page and every portal data request MUST require an authenticated session. Unauthenticated requests MUST be denied and MUST reveal no student, attendance, mark, result, fee, or event information.
- **FR-002**: The portal MUST be available only to an account that resolves to exactly one student identity and that holds the student role established by existing role administration. Accounts that are not student accounts, are disabled, are locked, cannot be resolved to one student, or whose student enrollment has ended because the student left, graduated, or transferred MUST be denied. Ending portal access MUST NOT delete or alter retained academic, attendance, or fee records.
- **FR-003**: The signed-in student's identity and active school context MUST be derived from the authenticated session. The portal MUST NOT accept a caller-supplied student identity, class, section, session, or scope as the basis for access.
- **FR-004**: The portal MUST expose only these student actions: sign in and sign out through the existing authentication boundary (STU-01), view own attendance (STU-02), view own approved marks (STU-02), view own published results (STU-02), view own fee reminders (STU-03), and view own event reminders (STU-04). Each protected viewing action MUST be authorized independently by the existing capability catalog, using a base portal-access grant plus separate section grants; sign-in and sign-out MUST NOT create new product capabilities. Absence of a grant MUST deny the corresponding content.
- **FR-005**: A denied request MUST cause no state change and MUST NOT disclose the existence, value, or summary of another student's record, a hidden mark, an unpublished result, an unrelated fee, or an untargeted event.
- **FR-006**: Authentication failure MUST produce a single non-sensitive message that does not reveal whether an account exists, and MUST be subject to the existing attempt-throttling or lockout policy. Authentication and authorization failures MUST be recorded through the existing protected audit mechanism without logging passwords or secrets.

**Session and access boundary**

- **FR-007**: Portal sessions MUST follow the existing secure authentication session policy, including bounded lifetime, revocation, and re-authentication after expiry or inactivity. The portal MUST NOT extend a session beyond that policy.
- **FR-008**: Signing out MUST end the session and MUST prevent access to previously viewed portal content through browser history, back navigation, cached pages, or another open tab.
- **FR-009**: The portal MUST enforce the access boundary on every protected read at execution time, not only by hiding navigation or controls. A visible link, a known identifier, an earlier successful read, or a browser bookmark MUST NOT grant access.
- **FR-010**: The portal MUST be read-only. It MUST NOT create, edit, approve, calculate, correct, delete, or submit attendance, marks, results, fees, payments, event data, enrollment, or profile information.

**Attendance visibility**

- **FR-011**: The attendance section MUST show only the signed-in student's own attendance approved by Academics for the active academic session, together with the attendance percentage supplied for that student. Attendance recorded but not yet approved MUST NOT be visible, implied, or included through any value the portal derives.
- **FR-012**: The portal MUST NOT recalculate the attendance percentage, override an Academics value, or infer attendance from any other source. Low-attendance alerting remains owned by Academics and is not produced by this feature.
- **FR-013**: A corrected or superseded attendance value MUST be displayed as the current approved value when next viewed. The student MUST have no control to edit, delete, appeal, or backdate attendance.
- **FR-014**: When an active session is available and no attendance has been recorded, the portal MUST show an explicit empty state. When attendance is recorded but not approved, the portal MUST show an explicit not-yet-available state. When attendance cannot be loaded, the portal MUST show an explicit unavailable state with a safe retry, distinct from the empty and not-yet-available states.

**Marks and results visibility**

- **FR-015**: The marks section MUST show only the signed-in student's own marks that Academics has approved, with the subject, assessment, score, total, and any grade supplied with the approved record.
- **FR-016**: An unapproved mark MUST NOT be visible, and its value MUST NOT be implied, estimated, rounded, or shown as zero.
- **FR-017**: The results section MUST show only the signed-in student's own results that Academics has published to students, including report-card content supplied by the official result record.
- **FR-018**: An unpublished result MUST NOT expose any score, grade, subject outcome, or report-card content, and the portal MUST state that results are not yet available rather than presenting an empty or zero result.
- **FR-019**: The portal MUST NOT recalculate, re-grade, curve, rank, or compare academic values. No other student's marks, class average, position, rank, or comparative statistic MAY be shown.
- **FR-020**: When the active context is available and the student has no marks or no results, each section MUST show its own explicit empty state. When marks or results cannot be loaded, each section MUST show an explicit unavailable state with a safe retry, distinct from the empty and not-yet-available states.

**Fee reminders**

- **FR-021**: The fee reminder section MUST show only the signed-in student's own outstanding fee items supplied by Fees, including the description, remaining amount in the approved currency presentation, due date, and whether the due date is upcoming or passed.
- **FR-022**: Fee reminders MUST reflect the current fee state at the time of the view. A superseded amount or due date MUST NOT be presented as current, and the portal MUST NOT compute, adjust, discount, waive, or allocate a fee.
- **FR-023**: When the student has no outstanding fees, the portal MUST show an explicit "no outstanding fees" empty state. When fee reminders cannot be loaded, the portal MUST show an explicit unavailable state with a safe retry, distinct from the empty state.
- **FR-024**: Fee reminders MUST be informational only. The portal MUST NOT offer or perform payment, online checkout, challan or bill generation, receipt download, refund, discount, adjustment, waiver, installment change, dispute submission, or any other financial action, and MUST NOT describe a reminder as a bill or receipt.
- **FR-025**: A fee reminder MUST present an overdue condition in text as well as visually, so the meaning does not depend on color alone, and MUST show the amount in the approved currency format of the active context.

**Event reminders**

- **FR-026**: The event reminder section MUST show only events that are published and whose audience includes the signed-in student, as determined by the event's approved audience and the student's current enrollment.
- **FR-027**: An unpublished event, an event outside the student's audience, and any event detail not intended for students MUST NOT be shown or hinted at.
- **FR-028**: Each event reminder MUST show the event title, current date and time, and location or context when supplied, and MUST order reminders chronologically with the nearest event first. The portal MUST present events occurring within the next seven calendar days as the reminder window, using the school's approved local time.
- **FR-029**: A postponed event MUST show only its current schedule. A cancelled event MUST NOT be presented as upcoming; where it remains within the reminder window it MUST be shown only as a cancellation notice. A completed event MUST NOT be presented as an upcoming reminder.
- **FR-030**: When no event matches the student's audience in the reminder window, the portal MUST show an explicit empty state. When event reminders cannot be loaded, the portal MUST show an explicit unavailable state with a safe retry, distinct from the empty state.
- **FR-031**: Event reminders MUST NOT offer or perform registration, RSVP, ticketing, seat selection, cost collection, payment, messaging, or attendance confirmation for an event.

**Presentation, privacy, and quality**

- **FR-032**: Attendance, marks, results, fee reminders, and event reminders MUST be visibly identified as the student's own records and MUST show enough context — such as the active academic session and, where supplied, class or section — for the student to understand what they are viewing.
- **FR-033**: The portal MUST apply privacy minimization to every view: only fields needed for the current view may be shown, no guardian, household, staff, payroll, or other student's information may be exposed, and no secrets or credentials may appear in pages, messages, or logs.
- **FR-034**: Every portal state introduced by this feature — signed-out, denied, empty, not-yet-available, unavailable, and loaded — MUST present clear, non-sensitive text and a safe next action. The portal MUST NOT present stale or partial data as current and MUST NOT fabricate sample or placeholder records.
- **FR-035**: The portal MUST present a per-section unavailable state with a safe retry when a dependency fails, while keeping any successfully loaded sections usable, and MUST identify which section could not be loaded.
- **FR-036**: All portal views MUST be keyboard operable, preserve visible focus, expose programmatic names and relationships, meet WCAG 2.2 AA contrast (at least 4.5:1 for normal text and 3:1 for large text and user-interface components), associate feedback with the affected content, and avoid conveying meaning by color alone. Views MUST remain usable without horizontal page scrolling or hidden required actions at the supported viewport sizes and breakpoints documented in the plan; a data table MAY scroll only within a labeled, keyboard-reachable region. Text enlargement to 200% and reflow at 400% MUST preserve content and actions. Automated checks and manual keyboard and screen-reader review MUST verify these critical journeys.
- **FR-037**: All user-facing portal text, dates, times, numbers, and currency MUST follow the active approved language and presentation conventions, MUST present amounts in the approved PKR format, and MUST use externalized resources rather than hard-coded text.
- **FR-038**: Successful sign-in, sign-out, sign-in failure, authorization denial, session expiry, and any portal read that the existing audit policy requires MUST create append-only audit evidence with the available actor, school context, action, time, and outcome. Audit evidence MUST NOT contain passwords, credentials, or unnecessary private data.
- **FR-039**: This feature MUST NOT introduce any new product role, permission that broadens a student's access, self-registration, self-service credential recovery, profile editing, messaging, enrollment, or payment capability. Role and user provisioning remain owned by existing role administration.
- **FR-040**: The portal home MUST present a concise summary of the student's fee reminders and event reminders alongside the section navigation. Each summary item MUST be identifiable, MUST lead to the corresponding dedicated section, and MUST obey the same visibility, privacy, ordering, and state rules as that section. When a section is empty, its home summary MUST show that nothing applies; when a section is unavailable, its home summary MUST state that it cannot be loaded and MUST NOT present stale or fabricated reminders.
- **FR-041**: Attendance, marks, and results MUST be limited to the student's records in the active academic session. The portal MUST NOT offer session switching, prior-session academic history, or any view of attendance, marks, or results from a previous session.
- **FR-042**: When no academic session is active, or the student's enrollment cannot be resolved, attendance, marks, results, and enrollment-dependent event reminders MUST show an unavailable state with a safe retry. They MUST NOT show an empty state, a guessed session, a guessed class or section, or a guessed event audience, and attendance or academic values MUST NOT be loaded from another session.

### Key Entities

- **Student Portal Account**: The school-issued account used to sign in. It resolves to exactly one student identity and one student role; it carries no editable profile surface in this feature and becomes unusable for portal access when the student's enrollment ends.
- **Student Identity Reference**: The student and active enrollment context (session, class, section where supplied) established from the authenticated account. It is the sole basis for scoping every portal read.
- **Portal Session**: The authenticated period during which a student may view their own portal content. It has a bounded lifetime, can be ended by sign-out or expiry, and never grants access to another student.
- **Attendance View**: The read-only presentation of the student's own approved attendance entries and percentage for the active session, supplied by Academics and never recalculated here.
- **Mark View**: The read-only presentation of the student's own approved marks, with subject, assessment, score, total, and any supplied grade. Unapproved marks are excluded.
- **Result View**: The read-only presentation of the student's own published result or report-card content, supplied by Academics. Unpublished results are excluded.
- **Fee Reminder**: An informational, read-only presentation of one of the student's outstanding fee items, showing the remaining amount, due date, and upcoming or overdue status as supplied by Fees. It is not a bill, receipt, or payment request.
- **Event Reminder**: An informational, read-only presentation of one published event whose audience includes the student, showing the current schedule and lifecycle state as supplied by School Events, within the seven-day reminder window.
- **Portal Audit Event**: Protected append-only evidence of a portal sign-in, sign-out, failure, denial, or policy-required read, containing privacy-minimized context sufficient for accountability.

### Actor Permissions

- The only actor in this feature is an authenticated student acting on their own account. No anonymous, guardian, teacher, staff, administrator, or public actor receives portal data through this feature.
- The student's own identity and active school context, established by the authenticated session, determine every visible record. A student never receives permission to view another student's record, and no portal capability permits administering roles, permissions, users, or records.
- Viewing attendance, viewing marks, viewing results, viewing fee reminders, and viewing event reminders are authorized independently. Holding or seeing one section never grants another, and a denied section remains denied even when other sections load.
- Authorization is re-evaluated on every protected read. A prior success, a visible control, a bookmarked address, or a caller-supplied identifier never substitutes for a current authorization decision.
- Existing role administration and user provisioning remain the authority for creating student accounts and assigning the student role; this feature neither defines nor changes them.

### Visibility and Access Rules

| Content | Visible to the signed-in student only when | Explicitly hidden |
|---------|--------------------------------------------|-------------------|
| Attendance | The record belongs to the student, the active academic session supplies it, and Academics has approved it | Unapproved attendance, other students, other sessions, editable or appealable controls |
| Marks | The mark belongs to the student, belongs to the active academic session, and Academics has approved it | Unapproved marks, prior-session marks, other students, class averages, ranks, positions |
| Results | The result belongs to the student, belongs to the active academic session, and Academics has published it to students | Unpublished results, prior-session results, scores or grades from unpublished results, other students |
| Fee reminders | The outstanding item belongs to the student and Fees reports it as remaining | Other students' dues, payments, adjustments, receipts, bills, historical amounts presented as current |
| Event reminders | The event is published, its audience includes the student's current enrollment, and it falls within the reminder window | Unpublished or untargeted events, superseded schedules, completed events as upcoming, costs or registration actions |
| Home reminder summary | The summarized fee or event reminder is also visible in its dedicated section for the student | Hidden or other-student reminders, fabricated summaries, stale or superseded values, payment or registration actions |

- Empty means the owning source reports no applicable record for the student. Not-yet-available means the record exists but is not yet visible under Academics' approval or publication rule. Unavailable means the owning source or the required active context could not be read. The portal MUST keep these states distinct in text and behavior. When no academic session is active or the student's enrollment cannot be resolved, academic sections and enrollment-dependent event reminders are unavailable, not empty.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: In acceptance testing, 100% of students with valid credentials reach their own portal, and 100% of invalid, disabled, locked, or non-student attempts are denied without revealing account existence or portal data.
- **SC-002**: In authorization testing, 0% of tested attempts — including direct record identifiers, bookmarks, deep links, back navigation, another tab, and two accounts on one device — disclose another student's attendance, marks, results, fee reminders, or event reminders.
- **SC-003**: 100% of displayed attendance entries are approved and match the approved values supplied by Academics for the same student and active session; 0% of unapproved attendance exposes an entry, percentage, or partial value; and 0% of displayed attendance or percentages are recalculated or sourced from elsewhere by the portal.
- **SC-004**: 100% of visible marks are approved and 100% of visible results are published; 0% of unapproved marks or unpublished results expose a value, grade, or result content, and 0% are shown as zero or empty success.
- **SC-005**: 100% of fee reminders match the student's current outstanding items, remaining amounts, and due dates from Fees, with overdue status stated in text; 0% of portal fee views offer payment, challan, receipt, adjustment, or other financial action.
- **SC-006**: 100% of event reminders correspond to published events whose audience includes the student; 0% of cancelled events appear as upcoming, 100% of postponed events show only the current schedule, and 0% offer registration, payment, or messaging action.
- **SC-007**: In state-handling tests, 100% of empty, not-yet-available, unavailable, and loaded states are distinguishable from one another, 100% of unavailable states offer a safe retry, and 0% of states present stale, partial, or fabricated data as current.
- **SC-008**: At least 90% of representative students can sign in and locate their attendance, marks or results, fee reminders, and event reminders on their first attempt within two minutes using prepared data; the median time from successful sign-in to the first relevant section is no more than 60 seconds.
- **SC-009**: At least 90% of representative students correctly state, after viewing a fee reminder, the remaining amount and due date, and correctly state that payment is not made in the portal; at least 90% correctly state the date and current status of a presented event reminder.
- **SC-010**: In accessibility acceptance testing at the supported viewports and breakpoints, with text enlarged to 200% and reflowed at 400%, 100% of sign-in, attendance, marks, results, fee reminder, event reminder, denial, empty, and unavailable journeys can be completed by keyboard with visible focus, meaningful assistive-technology context, associated feedback, no meaning conveyed by color alone, WCAG 2.2 AA contrast (4.5:1 normal text, 3:1 large text and UI components), no hidden required action, and no horizontal page scrolling except within a labeled data-table region; 100% of the critical journeys pass automated checks and manual keyboard and screen-reader review.
- **SC-011**: Scope review finds zero profile editing, self-registration, self-service credential recovery, messaging, course enrollment, payment, fee adjustment, event registration, ranking, or other excluded capability present in the specified behavior.
- **SC-012**: 100% of tested sign-in successes, sign-in failures, sign-outs, session expiries, authorization denials, and policy-required portal reads create the required privacy-minimized append-only evidence when the audit writer is available; a writer failure MUST NOT produce a false successful security event.
- **SC-013**: In home-view testing, 100% of summary reminders correspond to items also visible in their dedicated section, 0% expose a hidden, unapproved, unpublished, untargeted, other-student item, or hidden total count, and 100% of empty, unavailable, or not-granted sections are reflected in the home summary without stale or fabricated reminders.
- **SC-014**: In scope testing, 100% of displayed attendance, marks, and results belong to the active academic session, 0% of portal academic views expose a prior-session record or session selector, and 0% of prior-session requests return academic content.
- **SC-015**: In context-failure testing, 100% of cases with no active academic session or an unresolved student enrollment show an unavailable state with a safe retry for academic sections and enrollment-dependent event reminders, 0% show an empty state, and 0% guess a session, class, section, or event audience.

## Assumptions

- "Student" means a person currently enrolled in the school who has been issued a portal account by authorized school staff through existing user administration. Guardians, applicants, teachers, and staff are outside this feature.
- One portal account resolves to exactly one student, and one student may be represented by one active portal account in the active school context. Account creation, credential issuance, and credential recovery remain school-administered and are not self-service in this feature.
- Portal access follows current enrollment: when enrollment ends because the student leaves, graduates, or transfers, the account is disabled for portal access and any active session is revoked. Retained records remain under the school's retention policy and are not deleted by ending access.
- The school operates one active campus context per deployment. Cross-campus or multi-school portal behavior is outside STU-01 to STU-04.
- The active academic session is determined by the school's academic calendar. If no session is active or the student's enrollment cannot be resolved, protected academic sections and enrollment-dependent event reminders show an unavailable state with a safe retry, not an empty state or a guessed session or audience.
- Only the active academic session is presented. Prior-session academic history is outside this feature even when Academics retains those records.
- Attendance entries, their approval state, the attendance percentage, and any low-attendance alert are owned by Academics. The portal displays only approved attendance and the supplied percentage, and does not calculate, approve, correct, or alert on attendance.
- A mark becomes visible only after Academics approval, and a result becomes visible only after Academics publishes it to students. The portal does not infer publication from the existence of a record.
- Marks and results are presented on screen only. Downloading, exporting, printing, or emailing academic records is an unsupported self-service capability for this feature.
- Outstanding fees, due dates, and overdue status are owned by Fees. The portal's fee reminder is an in-portal informational presentation of FEE-09 and is not a bill, receipt, statement, or payment request.
- Reminder delivery is in-portal only. WhatsApp, email, SMS, push, and other outbound delivery belong to Notice & Messages (MSG-02) and are outside this feature.
- The portal home presents a concise reminder summary in addition to the dedicated fee and event sections, drawing on the same source values and applying the same visibility, ordering, and state rules. Selecting a summary item opens the corresponding section.
- Event publication, audience, and lifecycle are owned by School Events. The portal presents reminders for published events whose audience includes the student, uses a seven-day reminder window in the school's local time, and does not manage events.
- The portal uses the school's approved language, PKR currency presentation, date/time conventions, and accessibility conventions. This feature introduces no new language or locale rule.
- Student and academic information is private school information handled under the existing privacy, retention, and audit policies. Production data is not used in development or testing without approval and de-identification.
- Students access the portal over a supported browser with a stable connection. Offline access and native mobile applications are outside this feature.
- Existing authentication, session management, authorization, audit writing, and school-context resolution are available and authoritative for this feature.

## Dependencies

- Existing authentication and session management for student sign-in, bounded sessions, revocation, and sign-out.
- An approved identity and role-administration boundary supplying the student role assignment, the student account, and the link between an account and one student identity. This boundary is an external release dependency: `ROL-01`–`ROL-03` cover role creation, permission assignment, and user creation only; they do not supply user-to-role assignment or a student-to-account link. Until that approved boundary supplies both, production access MUST be denied rather than inferred.
- Existing authorization decisions for each independent portal read and the active school-context resolution.
- Academics supplying current enrollment, class and section context, approved attendance entries and their approval state, attendance percentage, approved marks, published results, and report-card content (ACD-05, ACD-08, ACD-09).
- Fees supplying the student's outstanding fee items, remaining amounts, due dates, and overdue status (FEE-05, FEE-09).
- School Events supplying published events, audience targeting, current schedule, and lifecycle state (EVT-01, EVT-03).
- Settings supplying school profile, approved language, and presentation conventions used by the portal (SET-02, SET-03).
- Existing protected append-only audit writer and audit policy governing sign-in, sign-out, failures, denials, and policy-required reads.
- Existing privacy and record-retention policies applicable to student academic and financial information.
- Existing accessibility conventions and externalized language resources, including PKR currency and local date/time presentation.

## Explicit Exclusions

- Profile viewing beyond the identity context needed to confirm the signed-in student, profile editing, contact-detail changes, photo upload, and account preferences.
- Self-registration, public sign-up, invitation flows, self-service password reset or credential recovery, and account unlocking by the student.
- Guardian, parent, teacher, staff, administrator, or public access to the student portal, and impersonation or "view as student" behavior.
- Messaging, chat, notices, announcements, PTM messages, and outbound delivery by WhatsApp, email, SMS, push notification, or any other channel.
- Course enrollment, subject selection, section change, class transfer, elective choice, and any enrollment self-service.
- Payments, online checkout, card or wallet processing, fee challans, bills, receipts, refunds, discounts, scholarships, adjustments, waivers, installments, and dispute submission.
- Fee calculation, fee assignment, fee correction, and any financial record change from the portal.
- Attendance marking, correction, appeal, leave application, and low-attendance alerting.
- Mark entry, mark correction, mark approval, result calculation, result publication, re-grading, ranking, position, merit, and comparative class statistics.
- Report-card printing, downloading, exporting, or emailing, and any other academic document download.
- Event creation, editing, publication, audience management, registration, RSVP, ticketing, seat selection, cost collection, and event payment.
- Timetable, homework, assignments, learning materials, library, transport, hostel, and other student services not named in STU-01 to STU-04.
- Prior-session academic history, session switching, and browsing archived attendance, marks, or results.
- Dashboards, reports, analytics, exports, bulk operations, and any staff-facing administration of portal content.
- Role creation, permission definition, user provisioning, authentication changes, and audit configuration or deletion.

## Source-Requirement Traceability

| Source | Source requirement | Covered by | Scope interpretation |
|--------|--------------------|------------|----------------------|
| STU-01 | Login | User Story 1; FR-001–FR-009, FR-038–FR-039; Student Portal Account, Student Identity Reference, Portal Session, Portal Audit Event entities; SC-001, SC-002 | A student signs in with a school-issued account, the portal resolves exactly one student identity and active school context, every protected read is scoped to that identity, sessions are bounded and revocable, and failures or denials disclose nothing. No self-registration, self-service recovery, guardian access, or staff access is inferred. |
| STU-02 | View attendance, marks, results | User Stories 2 and 3; FR-010–FR-020, FR-032–FR-037, FR-041–FR-042; Attendance View, Mark View, Result View entities; SC-003, SC-004, SC-014, SC-015 | The student views only their own approved attendance and percentage, approved marks, and published results for the active academic session, as supplied by Academics; unapproved attendance or marks and unpublished results stay hidden, prior-session academic records are unavailable, an unresolved session or enrollment is shown as unavailable rather than empty, values are not recalculated, and empty, not-yet-available, and unavailable states remain distinct. Read-only viewing only; no marking, correction, appeal, print, export, history browsing, or ranking is inferred. |
| STU-03 | Fee reminders | User Story 4; FR-021–FR-025, FR-032–FR-037, FR-040; Fee Reminder entity; SC-005, SC-013 | The student sees in-portal reminders of their own remaining fees and due dates on the portal home and in the fee section, with overdue status stated in text and amounts in PKR. Reminders are informational only; payment, bills, receipts, adjustments, and outbound delivery are excluded and trace to Fees (FEE-05, FEE-09) for their data. |
| STU-04 | Events reminders | User Story 5; FR-026–FR-031, FR-032–FR-037, FR-040, FR-042; Event Reminder entity; SC-006, SC-013, SC-015 | The student sees in-portal reminders on the portal home and in the event section for published, audience-targeted events within a seven-day window, with the current schedule and lifecycle presented correctly; an unresolved enrollment or session makes enrollment-dependent reminders unavailable rather than empty. Event management, registration, cost collection, payment, and messaging are excluded and trace to School Events (EVT-01, EVT-03) for their data. |
| Constitution III–V | Least privilege, authorization, and privacy | FR-002–FR-005, FR-007–FR-010, FR-033; Actor Permissions; Visibility and Access Rules | Student-only role, one-student identity, independent section authorization, execution-time enforcement, denial by default, and privacy-minimized views without inventing roles or channels. |
| Constitution VI–IX | Auditability, validation, and reliability | FR-006, FR-013, FR-022, FR-034–FR-035, FR-038; Portal Audit Event entity; SC-007, SC-012 | Append-only evidence for security events and policy-required reads, correct handling of corrected or superseded source data, per-section failure isolation, and no false or partial success. |
| Constitution X | Accessible, localizable, context-correct interfaces | FR-032–FR-037; SC-009–SC-010 | Keyboard-operable journeys, visible focus, WCAG 2.2 AA contrast, supported viewports and tested breakpoints, 200% text enlargement and 400% reflow, manual keyboard and screen-reader review, non-color-only meaning, externalized text, PKR and local date/time conventions, and clear per-state messaging. |

## Constitution Compliance

- **Requirements authority and traceability**: PASS. Every behavior maps to STU-01 to STU-04 in `Requirements.md`; all attendance, mark, result, fee, and event data is an external dependency owned by Academics, Fees, or School Events, and every unsupported capability is an explicit exclusion.
- **Module ownership and separation**: PASS. The portal owns authentication presentation, identity scoping, read-only views, and state handling; it does not create or modify any record owned by Academics, Fees, School Events, or role administration.
- **Least privilege, authorization, and privacy**: PASS. Student-only access, one-student identity, independent section authorization, execution-time enforcement, denial by default, no cross-student disclosure, and minimized fields.
- **Authentication and authorization enforcement**: PASS. Every protected read is authenticated and authorized server-side, caller-supplied identity is never trusted, sessions are bounded and revocable, and failures disclose nothing.
- **Immutable auditability and historical integrity**: PASS. Sign-in, sign-out, failures, denials, and policy-required reads produce append-only, privacy-minimized evidence; the portal never alters historical academic, attendance, or fee records.
- **Validation, duplicate prevention, and reliability**: PASS. The portal validates the identity boundary and state transitions, isolates per-section failures, distinguishes empty from unavailable, and never presents stale or partial data as current.
- **Test-first verification and interface quality**: PASS for specification readiness. Authentication, cross-student denial, visibility, empty, unavailable, reminder, responsive, accessibility, and scope journeys have measurable acceptance coverage.
- **Accessible, localizable, and context-correct interfaces**: PASS for specification readiness. Critical journeys are keyboard operable with visible focus, WCAG 2.2 AA contrast, externalized English strings, school-context dates and PKR presentation, documented viewport and text-enlargement acceptance, and manual keyboard and screen-reader review.
