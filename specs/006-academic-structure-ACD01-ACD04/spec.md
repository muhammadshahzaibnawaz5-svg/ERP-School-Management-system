# Feature Specification: Academic Structure and Calendar Planning

**Feature Branch**: `main` (no branch hook configured)

**Created**: 2026-12-04

**Status**: Draft

**Input**: User description: "Create the Academic Structure feature using only ACD-01 through ACD-04 from Requirements.md. Cover structure and planning, sessions, classes, academic calendars, teacher-to-class assignment, working days, and holidays. Define actors, prioritized workflows, identity and uniqueness rules, lifecycle behavior, overlapping-date and duplicate-assignment edge cases, permissions, validation, assumptions, dependencies, exclusions, traceability, and measurable success criteria. Do not include timetable, attendance, examinations, marks, results, or test sessions."

## Scope Authority

This specification is limited to the following requirements in `Requirements.md`:

| Requirement | Authoritative wording | Interpretation in this feature |
|-------------|-----------------------|--------------------------------|
| ACD-01 | Structure & Planning | Define and maintain the session-based academic structure needed for class and calendar planning. |
| ACD-02 | Sessions, classes, academic calendars | Manage academic sessions, reusable class identities, session-class offerings, and one calendar for each session. |
| ACD-03 | Assign teacher to classes | Create, view, end, cancel, and preserve dated teacher-to-class assignments within a session. |
| ACD-04 | Working days, holidays | Define recurring working weekdays and dated holidays and derive the working dates for a session. |

No behavior in this specification expands the feature into timetable, attendance, examinations, marks, results, report cards, or test sessions.

## Clarifications

### Session 2026-12-04

- Q: When a Draft session's dates are changed after offerings, calendar revisions, holidays, or teacher assignments already exist, what should happen? → A: Allow the change only when every existing holiday and assignment still fits inside the new range; reject invalidating changes and name each conflicting record.
- Q: How should a session's holidays and working-week pattern be owned across calendar revisions? → A: Each revision holds its own complete snapshot of working weekdays and holidays, copied forward when the next revision is created, so later edits never alter prior revisions.
- Q: How should a change to an existing teacher assignment's effective dates or target offering be handled? → A: Require a future assignment to be cancelled or a current assignment to be ended with a reason, then create a new assignment; the original record stays immutable.
- Q: After records reference a session or class, when may its code or display name be changed? → A: Session code is editable only while Draft and locked at activation; class code is editable only until the first session-class offering references it; display names stay editable until the record is Closed or Archived.
- Q: What should happen to existing Planned or Active teacher assignments when the referenced teacher loses assignment eligibility? → A: Cancel Planned assignments and end Active assignments effective the date eligibility is lost, recording the reason and preserving history; block new assignments.
- Q: Does "Inactive may return to Active when its code remains unchanged" forbid correcting the code of an Inactive class? → A: No. Reactivation never changes the code; the class-code edit rule still applies, so a never-offered class may have its code corrected and a class with any offering keeps its code permanently.
- Q: What does "must not extend beyond the effective availability of the session-class offering" mean when an offering has no date window of its own? → A: It means availability at creation: the class must be Active, the offering not removed, and the session Draft or Active. The session dates are the only date bound; an offering has no separate availability window.

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Plan Sessions and Classes (Priority: P1)

An authorized academic planner creates a dated academic session, maintains the school's reusable class list, and selects which classes are offered in that session so the school has an unambiguous academic structure for planning.

**Why this priority**: Sessions and classes are the identities on which calendars and teacher assignments depend. Without them, no other in-scope workflow can be completed safely.

**Independent Test**: Create a draft session, create or select classes, add them to the session, and verify that the resulting structure can be viewed without creating a calendar or teacher assignment.

**Acceptance Scenarios**:

1. **Given** an authorized planner and no conflicting records, **When** the planner creates a session with a unique code and valid start and end dates, **Then** the session is saved as Draft with its stable identity and recorded date range.
2. **Given** a reusable class with a unique code, **When** the planner adds the class to a draft session, **Then** one planned session-class offering is created and the reusable class identity is not duplicated.
3. **Given** an existing normalized session code or class code, **When** the planner attempts to create the same identity using different spacing or letter case, **Then** the request is rejected as a duplicate and no second record is created.
4. **Given** an existing session whose inclusive date range intersects a proposed session, **When** the planner attempts to save the proposed session, **Then** the overlap is identified, the conflicting session is named, and no partial session or class offering is created.

---

### User Story 2 - Publish Working Days and Holidays (Priority: P2)

An authorized calendar planner defines the recurring working weekdays and dated holidays for a session, reviews the resulting working dates, and publishes the academic calendar for operational use.

**Why this priority**: A reliable calendar is the time boundary for academic planning and is required before a session can become active.

**Independent Test**: For one draft session, select working weekdays, add holidays, publish the calendar, and verify the working-date results at weekdays, weekends, holidays, and session boundaries.

**Acceptance Scenarios**:

1. **Given** a draft session, **When** the planner selects at least one recurring working weekday and adds valid holidays within the session, **Then** the preview counts a date as working only when it is in the session, falls on a selected weekday, and is not covered by a holiday.
2. **Given** a selected working weekday covered by a holiday, **When** the calendar is previewed or published, **Then** that date is non-working and the holiday reason is visible.
3. **Given** a holiday that falls entirely on recurring non-working weekdays, **When** it is saved, **Then** it is retained as an official holiday, identified as having no effect on the working-day count, and does not subtract a working day.
4. **Given** an existing holiday period in the current Draft revision, **When** the planner submits another holiday whose inclusive date range overlaps it, **Then** the request is rejected with the conflicting holiday identified and the existing revision remains unchanged.
5. **Given** a complete and valid calendar, **When** an authorized publisher publishes it, **Then** the calendar becomes the current published revision for that session and its working-date result is available to authorized viewers.

---

### User Story 3 - Assign Teachers to Session Classes (Priority: P3)

An authorized assignment manager assigns an existing teacher to a class offered in a session for an effective date range and can later end or cancel the assignment without erasing its history.

**Why this priority**: Teacher assignment is explicitly required, but it depends on the session and class structure established by the first workflow.

**Independent Test**: Assign a teacher to one session-class offering, verify the teacher's authorized view, end the assignment, and confirm that its history remains available without any timetable or subject data.

**Acceptance Scenarios**:

1. **Given** an eligible teacher and an offered class in a non-closed session, **When** the manager creates an assignment whose effective dates are inside the session, **Then** the assignment is saved and is visible to authorized planners and to the assigned teacher in their own read-only view.
2. **Given** an existing teacher-to-class assignment, **When** the same teacher is assigned to the same session-class offering for an overlapping inclusive date range, **Then** the request is rejected as a duplicate conflict and no second overlapping assignment is created.
3. **Given** a prior assignment that has ended, **When** the same teacher is reassigned to the same session-class offering for a later non-overlapping range, **Then** the new assignment is accepted and both records remain distinguishable.
4. **Given** one class with one teacher assignment, **When** another eligible teacher is assigned to the same class for an overlapping period, **Then** the assignment is accepted because this feature does not infer an exclusive class-teacher relationship.
5. **Given** an active assignment, **When** an authorized manager ends it with an effective end date and reason, **Then** no later date treats it as current and the original assignment history remains available.

---

### User Story 4 - Control Academic Lifecycle and Corrections (Priority: P4)

An authorized lifecycle manager activates a complete session, revises a published calendar when the school changes a holiday, closes the session after its date range, and archives historical structure without destructive loss.

**Why this priority**: Lifecycle control protects current operations and historical integrity after the core structure exists.

**Independent Test**: Activate one complete session, publish a revised calendar, close the session, and verify that historical classes, holidays, and assignments remain read-only and attributable.

**Acceptance Scenarios**:

1. **Given** a draft session with at least one active session-class offering and a published valid calendar, **When** an authorized lifecycle manager activates it and no other session is active, **Then** it becomes the sole Active session.
2. **Given** another Active session, **When** a manager attempts to activate a different session, **Then** activation is rejected without changing either session.
3. **Given** a published calendar, **When** an authorized planner changes a working weekday or holiday, **Then** the change is prepared as a new revision, the prior published revision remains historical, and only an explicit publication makes the revision current.
4. **Given** an Active session whose end date has passed, **When** an authorized manager closes it, **Then** its structure and calendar become read-only, current teacher assignments end no later than the session end date, and all history remains available.
5. **Given** a used class, session, calendar, holiday, or assignment, **When** a user requests deletion, **Then** destructive deletion is denied and the applicable inactive, ended, cancelled, closed, or archived lifecycle action is offered instead.

### Edge Cases

- Session date ranges are inclusive. A proposed session beginning on another session's end date overlaps and is rejected; beginning on the following date does not overlap.
- A session end date earlier than its start date, or an assignment or holiday end date earlier than its start date, is rejected.
- A holiday or assignment that begins before the session or ends after it is rejected rather than clipped silently.
- Changing a Draft session's dates is rejected when the new range would exclude an existing holiday or teacher assignment; the conflicting records are named and the session and its dependents remain unchanged.
- One session may be Draft while another is Active, but no two sessions may have overlapping dates and no two may be Active.
- A calendar with no selected working weekday cannot be published or used to activate a session.
- A one-day holiday is represented by identical start and end dates and follows the same duplicate and overlap rules as a multi-day holiday.
- An exact or partial overlap between holidays in the same calendar revision is rejected; adjacent holidays that do not share a date are allowed.
- A holiday on a recurring non-working day remains visible as an official holiday but does not reduce the derived working-day count.
- A working-week change after publication does not alter the current published result until the new revision is explicitly published.
- Each calendar revision retains its own working weekdays and holidays, so editing a Draft revision never changes a prior Published revision.
- Reusing an archived session code or class code is rejected because historical references must continue to identify only one record.
- Changing a session code after activation or a class code after its first session-class offering is rejected; display names remain editable until the record is Closed or Archived.
- Removing a class from a draft session is blocked if a teacher assignment already references that session-class offering; the assignment must first be cancelled or ended as applicable.
- Inactivating a reusable class prevents new session offerings and assignments but does not remove it from historical sessions.
- The same teacher may hold assignments to different classes for the same dates because workload and timetable collision detection are excluded.
- Correcting an assignment's dates or target offering requires cancelling or ending the original record and creating a new assignment; the original remains immutable and both records remain distinguishable.
- When an assigned teacher loses eligibility, Planned assignments are cancelled and Active assignments are ended on the eligibility-loss date with a recorded reason; history is preserved and no new assignment is accepted for that teacher.
- Different teachers may be assigned to the same class for the same dates because subjects, primary-teacher designation, and exclusivity are not defined by ACD-03.
- Concurrent attempts to create the same normalized identity or overlapping assignment result in one accepted outcome at most; rejected attempts leave no partial record.
- If a save, activation, publication, close, or archive action fails, the prior valid state remains current and the user receives an actionable, non-sensitive error.

## Requirements *(mandatory)*

### Functional Requirements

#### Scope and Access

- **FR-001**: The feature MUST manage only academic structure and planning, sessions, classes, session-class offerings, academic calendars, working weekdays, holidays, and teacher-to-class assignments covered by ACD-01 through ACD-04.
- **FR-002**: Every view and action MUST require an authenticated user and an explicit permission for the requested school context; absence of a grant MUST deny access by default.
- **FR-003**: Permissions MUST be separable for viewing academic structure, managing sessions and classes, managing calendars, publishing calendars, managing teacher assignments, controlling session lifecycle, and viewing one's own teacher assignments.
- **FR-004**: Authorization MUST be re-evaluated for every protected view and state change. A visible control, prior access, or supplied record identifier MUST NOT substitute for permission.
- **FR-005**: A denied action MUST disclose no protected record details, create no state change, and produce protected audit evidence with the available actor, action, time, target, and outcome.

#### Academic Session and Class Structure

- **FR-006**: An academic session MUST have a stable identity, display name, unique code, inclusive start date, inclusive end date, and lifecycle state.
- **FR-007**: A session code MUST be unique across the school after trimming surrounding whitespace, collapsing repeated internal whitespace, and comparing without letter-case differences; an archived code MUST NOT be reused. A session code MAY be changed only while the session is Draft and MUST become immutable at activation. A display name MAY repeat only when the unique code remains visible anywhere the repeated name could be ambiguous, and MAY be changed until the session is Closed or Archived.
- **FR-008**: A session start date MUST be on or before its end date, and the session's inclusive date range MUST NOT intersect the inclusive date range of any other non-deleted session in the same school. A Draft session's date range MAY be changed only when every existing holiday and teacher assignment remains entirely inside the new range; a change that would place any dependent record outside the new range MUST be rejected with each conflicting record identified.
- **FR-009**: The feature MUST allow only one Active session in the school at a time.
- **FR-010**: A session MUST follow Draft, Active, Closed, and Archived lifecycle states. Draft is editable and may become Active only when the current school-local date lies inside its valid range, it has at least one active session-class offering, it has a current published calendar with at least one working weekday, and no other session is Active. Activation locks the session's code and date range. Active may become Closed on or after its end date, and Closed may become Archived. Closed and Archived sessions MUST be read-only except for the Closed-to-Archived transition, permitted archival metadata, and authorized viewing.
- **FR-011**: A reusable class MUST have a stable identity, display name, unique code, and Active, Inactive, or Archived lifecycle state. Active may become Inactive, Inactive may return to Active without any code change (reactivation never alters the code, and the class-code edit rule below continues to apply), and Inactive may become Archived when no current or future offering or assignment requires it; Archived is read-only and historical references remain intact. A class code MUST become immutable once the first session-class offering references the class. A display name MAY repeat only when the unique code remains visible anywhere the repeated name could be ambiguous, and MAY be changed until the class is Archived.
- **FR-012**: A class code MUST be unique across the school under the same normalization rule as session codes; inactive or archived class codes MUST NOT be reused.
- **FR-013**: An authorized planner MUST be able to add an Active class to a Draft or Active session as a session-class offering. The pair of session and class MUST identify at most one offering.
- **FR-014**: New session-class offerings MUST NOT be created from an Inactive or Archived class, and an offering referenced by a teacher assignment MUST NOT be removed unless the conflicting assignment is first cancelled or ended.
- **FR-015**: Inactivation or archival MUST preserve historical sessions, offerings, calendars, holidays, and teacher assignments that reference the class or session.

#### Academic Calendar, Working Days, and Holidays

- **FR-016**: Each session MUST own exactly one academic calendar identity, with Draft and Published revisions and a Closed state inherited when the session closes.
- **FR-017**: A calendar revision MUST define at least one recurring working weekday before it can be published.
- **FR-018**: The feature MUST derive a working date only when the date is inside the session's inclusive range, its weekday is selected as working, and it is not covered by a holiday in the current calendar revision.
- **FR-019**: A holiday MUST have a stable identity, name, inclusive start date, inclusive end date, and reference to exactly one session calendar revision.
- **FR-020**: A holiday start date MUST be on or before its end date, and the entire holiday range MUST lie within its session's date range.
- **FR-021**: Holiday date ranges in the same calendar revision MUST NOT overlap on any date. Exact duplicates and partial overlaps MUST be rejected with the conflicting holiday identified.
- **FR-022**: Adjacent holiday ranges MAY be stored separately when they do not share a date, and holidays that fall on recurring non-working weekdays MUST remain visible without reducing the working-day count.
- **FR-023**: Calendar preview and authorized calendar views MUST show the session boundaries, selected working weekdays, each holiday and its reason, and the resulting working and non-working dates or counts needed to verify the plan.
- **FR-024**: Publishing a valid revision MUST make it the sole current Published revision for that session while preserving every earlier Published revision and its own working weekdays and holidays as read-only history.
- **FR-025**: Changing working weekdays or holidays after publication MUST create a new Draft revision that copies the current Published revision's working-weekday pattern and holidays forward, and it MUST NOT alter any prior revision until an authorized publisher explicitly publishes the replacement.
- **FR-026**: Closing a session MUST close its calendar and prevent further working-day or holiday changes; historical calendar revisions and their publication context MUST remain viewable to authorized users.

#### Teacher-to-Class Assignment

- **FR-027**: A teacher-to-class assignment MUST reference one existing eligible teacher, one existing session-class offering, an inclusive effective start date, an inclusive effective end date, and a lifecycle state.
- **FR-028**: Assignment dates MUST be ordered and MUST lie entirely inside the session dates, and creation MUST require the session-class offering to be available at creation: its class Active, the offering not removed, and the session Draft or Active.
- **FR-029**: For the same teacher and session-class offering, two Planned or Active assignment records MUST NOT share any effective date. Exact duplicates and partial overlaps MUST be rejected with the conflicting assignment identified.
- **FR-030**: The same teacher MAY be assigned to different classes for overlapping dates, and different teachers MAY be assigned to the same class for overlapping dates; this feature MUST NOT infer timetable conflicts, workload limits, subject ownership, or an exclusive primary teacher.
- **FR-031**: A teacher assignment MUST follow Planned, Active, Ended, or Cancelled lifecycle behavior. A valid future assignment is Planned, becomes Active on its effective start date unless cancelled, and becomes Ended after its effective end date. A future assignment may be Cancelled with a reason; a current assignment may be ended early with an effective end date and reason; neither action may erase its prior state. The recorded teacher, offering, and effective dates MUST NOT be edited in place; a correction MUST cancel or end the existing assignment and create a new assignment record, keeping both distinguishable.
- **FR-032**: A new assignment MUST be blocked when its teacher is not eligible for assignment, its class is Inactive or Archived, its offering is unavailable, or its session is Closed or Archived. When an assigned teacher loses eligibility, Planned assignments MUST be cancelled and Active assignments MUST be ended effective the eligibility-loss date, with a reason and preserved history, and new assignments remain blocked.
- **FR-033**: An authenticated teacher with the own-assignment view permission MUST see only their own current and future assignments and the session and class context needed to understand them; viewing another teacher's assignments requires a separate administrative grant.
- **FR-034**: Closing a session MUST ensure that no assignment remains current after the session end date while preserving each assignment's recorded period and lifecycle history.

#### Validation, History, and Experience

- **FR-035**: Required names and codes MUST reject blank or whitespace-only values and MUST be validated consistently before any record or state transition is accepted.
- **FR-036**: Duplicate identity, overlapping session, overlapping holiday, and duplicate-assignment rules MUST be enforced authoritatively even when conflicting requests arrive concurrently; a rejected request MUST leave no partial state.
- **FR-037**: Only an unused Draft record with no dependent history MAY be deleted. Used records MUST be ended, cancelled, closed, inactivated, or archived according to their lifecycle.
- **FR-038**: Creating, changing, publishing, activating, ending, cancelling, closing, archiving, and any permitted deletion MUST create append-only audit evidence containing the actor, action, time, affected identity, outcome, reason where required, and sufficient before-and-after context to investigate the change.
- **FR-039**: Sensitive state changes MUST be atomic: either the complete valid change and its required history are recorded, or the prior valid state remains current with no partial result.
- **FR-040**: Validation failures MUST identify the affected field or conflicting record in clear, non-sensitive language and MUST preserve the user's non-conflicting entered values for correction where practical.
- **FR-041**: Lists and detail views MUST distinguish Draft, current, inactive, ended, closed, cancelled, and archived records in text without relying on color alone.
- **FR-042**: All critical workflows MUST be keyboard operable with visible focus, programmatic names and relationships, feedback associated with affected fields, WCAG 2.2 AA contrast, and no meaning conveyed by color alone.
- **FR-043**: Critical workflows MUST remain usable with 200% text enlargement and 400% reflow at the supported viewport sizes documented during planning, without hidden required actions or page-level horizontal scrolling; wide data tables may scroll within a labeled keyboard-reachable region.
- **FR-044**: User-facing text, dates, weekdays, and messages MUST follow the school's approved language and local date conventions, while stored and compared dates remain unambiguous.
- **FR-045**: The feature MUST provide explicit empty, unavailable, conflict, and success states and MUST NOT present stale, partial, or fabricated structure, calendar, or assignment data as current.

### Key Entities

- **Academic Session**: A stable, uniquely coded academic period with inclusive dates and Draft, Active, Closed, or Archived lifecycle state. It is the boundary for offerings, calendar rules, holidays, and teacher assignments.
- **Class**: A stable, reusable, uniquely coded academic level or grouping that can be offered in multiple sessions and can become Inactive or Archived without losing history.
- **Session-Class Offering**: The unique association of one class with one academic session. It is the target of teacher assignment and carries the class's availability in that session.
- **Academic Calendar**: The single calendar identity belonging to a session. It preserves a sequence of Draft and Published revisions and becomes closed when the session closes.
- **Calendar Revision**: A reviewable version of the working-week pattern and holidays for one session; it owns its complete working-weekday pattern and holiday set, and at most one revision is current and Published.
- **Working-Week Pattern**: The set of weekdays treated as recurring working days in a calendar revision.
- **Holiday**: A named one-day or multi-day non-working period belonging to one calendar revision, wholly inside a session, that overrides its selected working weekdays.
- **Teacher Assignment**: An immutable, dated association between one existing teacher and one session-class offering, with Planned, Active, Ended, or Cancelled lifecycle behavior; corrections end or cancel the record and create a replacement.
- **Academic Audit Event**: Protected append-only evidence of a sensitive academic structure, calendar, lifecycle, or assignment action.

### Actors and Permissions

These are responsibility-based actors, not new fixed product roles. Existing role administration grants the minimum required capabilities to the appropriate school users.

| Actor | Permitted behavior | Explicit limits |
|-------|--------------------|-----------------|
| Authorized academic viewer | View structure, sessions, classes, published calendars, and permitted assignment summaries | Cannot create, change, publish, assign, activate, close, archive, or delete |
| Authorized structure planner | Create and edit Draft sessions and classes; add or remove unreferenced session-class offerings | Cannot publish calendars, manage teacher assignments, or control session lifecycle unless separately granted |
| Authorized calendar planner | Create Draft calendar revisions; maintain working weekdays and holidays; preview working dates | Cannot publish a revision unless separately granted |
| Authorized calendar publisher | Review and publish a valid calendar revision | Cannot change structure or teacher assignments unless separately granted |
| Authorized assignment manager | Create, end, cancel, and view teacher-to-class assignments | Cannot create teachers, manage timetables, or change sessions or calendars unless separately granted |
| Authorized lifecycle manager | Activate, close, and archive sessions and applicable structure | Cannot bypass activation prerequisites, overlap rules, or historical preservation |
| Assigned teacher | View only their own current and future class assignments when the own-assignment permission is granted | Cannot view other teachers' assignments or change structure, calendars, holidays, or assignments |

- Capabilities may be combined in an existing role, but possessing one capability never implies another.
- Every protected action is denied when the user lacks its explicit grant, and every grant is limited to the active school context.
- Ordinary feature users cannot alter or delete audit evidence.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: At least 90% of representative authorized planners can create a valid session, add three existing classes, configure working weekdays, add two holidays, publish the calendar, and assign one teacher on their first attempt within 10 minutes using prepared identities.
- **SC-002**: In acceptance testing, 100% of session date overlaps, including shared boundary dates, are rejected and 100% of non-overlapping adjacent sessions are accepted when all other inputs are valid.
- **SC-003**: In identity testing, 100% of duplicate session codes, class codes, and session-class pairs are rejected after case and whitespace normalization, including concurrent duplicate submissions; no test produces more than one accepted identity.
- **SC-004**: Across boundary, weekday, weekend, one-day holiday, multi-day holiday, and holiday-on-weekend test cases, 100% of derived working dates and counts match the published calendar rules.
- **SC-005**: In holiday validation tests, 100% of out-of-session, reversed, exact-duplicate, and partially overlapping holiday ranges are rejected with no change to the current published calendar.
- **SC-006**: In assignment validation tests, 100% of exact and partially overlapping assignments for the same teacher and session-class offering are rejected, while 100% of valid non-overlapping reassignments and allowed multi-teacher or multi-class cases are accepted.
- **SC-007**: In lifecycle testing, 100% of incomplete activation attempts and second-Active-session attempts are rejected; closing a session leaves 0 current assignments beyond its end date and preserves 100% of its tested structure, calendar, holiday, and assignment history.
- **SC-008**: In authorization testing, 100% of tested actions without the required independent capability are denied without record disclosure or state change, and teachers see 0 assignments belonging only to another teacher.
- **SC-009**: In audit testing, 100% of successful and rejected sensitive state changes defined by FR-038 produce the required append-only evidence, and 0 ordinary feature users can change or delete that evidence.
- **SC-010**: In failure-recovery testing, 100% of failed save, publish, activate, close, and assignment operations leave the prior valid state intact with no partial record presented as current.
- **SC-011**: At least 90% of representative users correctly identify the active session, current published calendar revision, a non-working holiday, and whether a teacher assignment is current after one review of the relevant views.
- **SC-012**: At supported viewports, with 200% text enlargement and 400% reflow, 100% of critical structure, calendar, publication, assignment, denial, and validation journeys complete by keyboard with visible focus, associated feedback, required contrast, no color-only meaning, no hidden required action, and no page-level horizontal scrolling except within a labeled data-table region.
- **SC-013**: Scope review finds zero timetable periods, attendance records or calculations, examination setup or scheduling, mark entry or approval, result or report-card behavior, or test-session behavior in this feature.
- **SC-014**: A representative plan containing 10 sessions of history, 200 reusable classes, 2,000 teacher assignments, and 500 holiday records remains fully searchable and reviewable by authorized users without missing, duplicated, or misattributed records.

## Assumptions

- The feature operates in one school context. Campus-specific or cross-school structure is not defined by ACD-01 through ACD-04 and is excluded.
- Academic planning uses whole local calendar dates, not times of day. Date ranges are inclusive.
- Only one academic session is Active at a time. Future sessions may be Draft and prior sessions may be Closed or Archived.
- Sessions do not overlap. This keeps the active academic context unambiguous for later modules without defining those modules here.
- Class identities are reusable across sessions. A session-class offering records that a class is available in a specific session.
- Each session has one academic calendar identity with revision history; at most one revision is current and Published.
- Working days are expressed as recurring weekdays. A holiday overrides a working weekday; a holiday on an already non-working weekday remains an official calendar item but does not change the count.
- Multiple teachers may be assigned to the same class, and one teacher may be assigned to multiple classes, because ACD-03 does not define subjects, exclusivity, workload, or timetable conflict rules.
- Existing teacher identities include an eligibility state that determines whether a new assignment may be made. This feature does not create or edit teacher identities.
- Existing authentication, school context, role administration, and audit capabilities are available and authoritative.
- Historical academic structure records follow the school's approved retention policy. This feature preserves rather than destructively rewrites used history.
- English is the base interface language, and approved school language and date presentation conventions are supplied by existing settings.

## Dependencies

- Existing authenticated user and school-context resolution.
- Existing role and permission administration capable of granting the independent capabilities listed in Actors and Permissions.
- An existing authoritative teacher directory that supplies stable teacher identities and assignment eligibility.
- Existing protected append-only audit recording and the applicable retention policy.
- Existing approved language, time zone, weekday, and local date-presentation settings.
- Planning must define the supported viewport sizes and test data volumes used to verify SC-012 and SC-014.

## Explicit Exclusions

- Timetable creation or management, periods, bells, rooms, subject periods, teacher availability grids, substitution, workload balancing, and schedule collision detection.
- Student or teacher attendance capture, viewing, approval, correction, percentages, leave handling, or low-attendance alerts.
- Examination setup, examination scheduling, examination attendance, invigilation, seating, or examination documents.
- Mark entry, mark approval, grading, ranking, moderation, or mark sheets.
- Result calculation, approval, publication, report cards, transcripts, promotion decisions, or academic performance reporting.
- Test-session creation, scheduling, scoring, or reporting.
- Subject, course, department, stream, section, house, room, campus, or curriculum management.
- Student enrollment, admission, class transfer, section placement, promotion, graduation, or alumni behavior.
- Teacher creation, teacher profile management, teacher attendance, salary, leave, qualification, or performance management.
- Public, parent, guardian, or student self-service access to academic structure or assignments.
- Notifications, messaging, reminders, email, SMS, WhatsApp, exports, dashboards, analytics, and printed academic documents.
- Multi-school or campus-specific calendars, alternating-week patterns, half-days, ad hoc timetable closures, or time-of-day calendar events.
- Creation or redefinition of roles, users, authentication methods, audit policy, or retention policy.

## Source-Requirement Traceability

| Source | Source requirement | Covered by | Scope interpretation |
|--------|--------------------|------------|----------------------|
| ACD-01 | Structure & Planning | User Stories 1 and 4; FR-001–FR-015, FR-035–FR-045; Academic Session, Class, Session-Class Offering, Academic Audit Event; SC-001–SC-003, SC-007–SC-014 | Establish the minimum stable session-and-class structure, lifecycle, validation, access, history, and quality behavior required to plan the in-scope academic calendar and teacher assignments. It does not infer subjects, sections, timetable, enrollment, or academic outcomes. |
| ACD-02 | Sessions, classes, academic calendars | User Stories 1, 2, and 4; FR-006–FR-026, FR-035–FR-045; Academic Session, Class, Session-Class Offering, Academic Calendar, Calendar Revision; SC-001–SC-005, SC-007–SC-014 | Create uniquely identified, non-overlapping sessions; maintain reusable classes and unique session offerings; and preserve one revision-controlled academic calendar per session. |
| ACD-03 | Assign teacher to classes | User Story 3; FR-027–FR-040, FR-045; Teacher Assignment; SC-001, SC-006–SC-014 | Assign an existing eligible teacher to a class offered in a session for an in-session date range; reject duplicate overlapping assignments for the same teacher and offering; preserve ended and cancelled history; do not infer subjects, exclusivity, workload, or timetable conflicts. |
| ACD-04 | Working days, holidays | User Stories 2 and 4; FR-016–FR-026, FR-035–FR-045; Working-Week Pattern, Holiday, Calendar Revision; SC-001, SC-004–SC-005, SC-007–SC-014 | Configure recurring working weekdays and non-overlapping dated holidays within session bounds, with holidays overriding working weekdays and published revisions preserving history. No attendance or time-of-day scheduling is included. |

## Constitution Compliance

- **Requirements authority and traceability**: PASS. Product behavior maps only to ACD-01 through ACD-04, and unsupported academic capabilities are explicitly excluded.
- **Module ownership and separation**: PASS. The feature owns academic structure, calendar, and teacher-to-class assignment only; teacher identity, user administration, settings, and audit recording remain dependencies.
- **Least privilege and authorization**: PASS. Independent capabilities, deny-by-default behavior, execution-time checks, school scoping, and teacher-own-assignment restrictions are specified.
- **Privacy and secure handling**: PASS. Only the teacher identity and class/session context needed for assignment are exposed, denials reveal no protected details, and audit evidence is privacy-minimized.
- **Immutable auditability and historical integrity**: PASS. Used records are ended, closed, inactivated, cancelled, or archived rather than overwritten or deleted, and sensitive actions produce append-only evidence.
- **Validation and duplicate prevention**: PASS. Normalized identities, inclusive overlap rules, duplicate-assignment rules, boundary checks, concurrent conflict behavior, and no-partial-state outcomes are measurable.
- **Test-first verification and reliability**: PASS for specification readiness. Primary, boundary, denial, duplicate, lifecycle, failure-recovery, accessibility, and scope journeys have objective acceptance coverage.
- **Accessible, localizable, and context-correct interfaces**: PASS for specification readiness. Keyboard use, focus, contrast, reflow, non-color meaning, associated feedback, externalized language, and local date presentation are required and measurable.
