# Feature Specification: Student Attendance Approval, Percentage, and Low-Attendance Alerts

**Feature Branch**: `main` (no branch hook configured)

**Created**: 2026-12-04

**Status**: Draft

**Input**: User description: "Create the Student Attendance feature using only ACD-05 from Requirements.md. Cover viewing attendance, approval, attendance-percentage calculation, and low-attendance alerts to students. Define who records, views, and approves attendance; statuses and corrections only as necessary; calculation rules; alert threshold behavior; working-day dependencies; audit history; edge cases; assumptions; exclusions; traceability; and measurable success criteria. Do not include device-based attendance."

## Scope Authority

This specification is limited to the following requirement in `Requirements.md`:

| Requirement | Authoritative wording | Interpretation in this feature |
|-------------|-----------------------|--------------------------------|
| ACD-05 | Student attendance view and approve and calculate percentage and send low attendence alerts to students | Approve recorded student class attendance, show a student's attendance, calculate each student's attendance percentage from the session's published working-day calendar, and alert a student when their approved attendance falls below the threshold in effect. |

Classwise attendance capture is required by `TCH-03` (teacher marks attendance classwise) and is an upstream input to this feature. This feature consumes recorded attendance; it does not define how attendance is marked, corrected at capture time, or displayed to the recording teacher.

No behavior in this specification expands into device-based attendance (`DEV-01`, `DEV-02`), teacher self-attendance (`TCH-08`), staff attendance or staff leave (`STF-03`), examination attendance, subject-wise or period-wise attendance, or any other module in `Requirements.md`. Attendance is day-level for the whole class.

## Clarifications

### Session 2026-12-04

- Q: When a working date has no approved attendance record, should that date count as an absence in the student's attendance percentage? → A: No. Teachers mark daily attendance, and the student portal shows only approved attendance, so only dates with a current Approved record count in the percentage. Pending, rejected, and unrecorded working dates are excluded from both counts, and the percentage stays provisional until approvals are complete.
- Q: Should a student's attendance percentage cover the whole session or follow the selected date range? → A: The percentage always covers the session start date through the calculation date. The selected date range only filters which attendance dates are listed.
- Q: Should every session start with a 75 percent threshold, or must an administrator set the threshold before any alert is sent? → A: Every session starts with a 75 percent threshold that applies to all its classes. The threshold administrator may change it, and each change is dated and preserved as history.
- Q: Who may change an approved attendance record, and must someone else confirm that change before it affects the percentage? → A: One authorized corrector, including the user who recorded or approved the record when that user separately holds the correction capability, changes the value with a required reason. The correction becomes current immediately and the prior value stays visible.

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Approve Recorded Class Attendance (Priority: P1)

An authorized attendance approver reviews the attendance recorded for one class on one date in a session, approves the records that are correct, and rejects records that must be recorded again, so that only approved attendance counts toward a student's percentage.

**Why this priority**: Approval is the gate that separates recorded from counted attendance. Without it, the percentage and the alerts have no trustworthy basis.

**Independent Test**: With recorded attendance for one class and date, approve some records, reject one with a reason, and verify that only approved records are counted and that each decision is attributable.

**Acceptance Scenarios**:

1. **Given** an approver holding the approval capability and pending records for one session class on one working date, **When** the approver approves selected records, **Then** each becomes Approved with the approver and decision time recorded, and the affected students' percentages are recalculated.
2. **Given** a user without the approval capability, **When** that user attempts to approve or reject any record, **Then** the action is denied, no attendance state changes, and protected audit evidence is created.
3. **Given** a record that is already Approved, **When** an approver approves it again, **Then** no second decision is recorded and no duplicate history entry is produced.
4. **Given** a Pending record that the approver considers incorrect, **When** the approver rejects it with a required reason, **Then** it becomes Rejected, the reason and actor are recorded, its value is not counted as present, and the date is open for recording again.
5. **Given** a date that the session's current published calendar marks as a holiday or non-working weekday, **When** an approver attempts to approve attendance for that date, **Then** the approval is rejected, the calendar reason is identified, and no record changes state.

---

### User Story 2 - View Attendance and Percentage (Priority: P2)

A student views their own approved attendance and current attendance percentage for a class, and an authorized class viewer reviews the same information with statuses and counts, so that attendance results are understandable and verifiable.

**Why this priority**: ACD-05 requires students to view attendance, and a percentage that cannot be inspected is not trustworthy.

**Independent Test**: View one student's approved attendance and percentage with no pending records, then with pending records, and with no eligible dates, and verify the recorded dates, counts, calculation date, threshold comparison, and availability states.

**Acceptance Scenarios**:

1. **Given** a student with approved attendance in a class, **When** the student opens their attendance view for a date range, **Then** they see each approved attendance date with its value, the session-to-date attendance percentage, the present count, the counted approved-date count, the awaiting-approval count, the threshold in effect, and the calculation date.
2. **Given** a student whose class has eligible working dates without an approved record, **When** they view their attendance, **Then** the percentage is identified as provisional, the number of dates awaiting approval is shown, and the result is not presented as final.
3. **Given** a student whose calculation period contains no eligible working dates, **When** they view their attendance, **Then** the percentage is shown as not available and never as zero percent.
4. **Given** an authenticated student, **When** they request another student's attendance or percentage, **Then** the request is denied, no protected record is disclosed, and the denial is auditable.
5. **Given** an authorized class viewer, **When** they view a class for a date range, **Then** each student's record in that range is shown with its status, value, recorder, decision details where applicable, together with the session-to-date percentage and the totals needed to verify it.

---

### User Story 3 - Receive Low-Attendance Alerts (Priority: P3)

A student whose approved attendance percentage falls below the threshold in effect receives one low-attendance alert for that class and session that states the percentage, threshold, counts, and calculation date, so that the student can act before the academic period ends.

**Why this priority**: ACD-05 explicitly requires alerts. Alerts depend on approved records and the calculation, so they follow the first two stories.

**Independent Test**: Approve attendance that places a student below the threshold, verify exactly one alert for that student, approve further absences, then correct the attendance above the threshold and below it again, and verify the alert sequence.

**Acceptance Scenarios**:

1. **Given** the threshold in effect, the configured minimum of eligible working dates reached, and at least one approved record, **When** an approval produces an approved percentage strictly below the threshold, **Then** exactly one alert is sent to that student for that class and session, containing the percentage, threshold, present count, counted approved-date count, awaiting-approval count, calculation date, and a provisional notice where applicable.
2. **Given** a student who already received an alert and remains below the threshold, **When** additional attendance is approved or corrected, **Then** no further alert is sent for the same continuous below-threshold period.
3. **Given** a student who rose to or above the threshold after an alert, **When** the approved percentage later falls strictly below the threshold again, **Then** one new alert is sent.
4. **Given** only pending or rejected records and no approved record, **When** the percentage is viewed or alert evaluation is attempted, **Then** no percentage is reported from unapproved attendance, no alert is sent, and the view identifies the result as awaiting approval.
5. **Given** a qualifying alert whose delivery fails, **When** delivery is retried, **Then** the failure and retry outcome are recorded, the approval remains in force, and the student receives at most one successful alert for that period.

---

### User Story 4 - Correct Attendance and Absorb Calendar Changes (Priority: P4)

An authorized corrector changes an approved attendance value with a reason while preserving the prior value, and the feature recalculates percentages when the session's published calendar changes, so that history remains attributable and the percentage stays consistent with working days.

**Why this priority**: Corrections and calendar revisions are required for accuracy, but they must never erase the record of what was previously approved.

**Independent Test**: Correct an approved Present record to Absent with a reason and a holiday change in the published calendar, then verify the superseded version, the recalculated percentage, the alert outcome, and the preserved history.

**Acceptance Scenarios**:

1. **Given** an approved record, **When** an authorized corrector submits a changed value with a required reason, **Then** a superseding version becomes current, the prior version remains distinguishable and readable, the percentage is recalculated, and at most one new alert results from the change.
2. **Given** a correction request without a valid reason, **When** it is submitted, **Then** it is rejected, the current approved value is unchanged, and no partial correction remains.
3. **Given** approved attendance on a date that a newer published calendar revision marks as a holiday, **When** that revision becomes current, **Then** the date stops counting as eligible, the percentage is recalculated, the approved record remains viewable as history, and any alert follows the threshold and minimum rules.
4. **Given** a correction that produces an approved percentage exactly equal to the threshold, **When** the calculation completes, **Then** the student is not treated as below the threshold and no alert is sent.
5. **Given** a Closed or Archived session, **When** an approver or corrector attempts to change attendance, **Then** the change is denied, while approved records, the final calculation, and alert history remain viewable to authorized users.

### Edge Cases

- A student's attendance percentage is exactly equal to the threshold. This is not below the threshold; no alert is sent, and the view states that the student is at the threshold.
- The threshold is raised after an alert was sent. Prior alerts and calculations keep the threshold that was in effect, no alert is retracted, and the new threshold applies to later calculations. A raised threshold may make a previously compliant student newly below the threshold and produce one alert.
- The threshold is lowered below a student's current percentage. The student is no longer below the threshold, but the earlier alert remains in history.
- A newer published calendar revision removes a holiday, making a date a working date. The date becomes eligible and joins the dates awaiting approval; it does not change the percentage until it has an approved record, and an alert follows the usual rule.
- A newer published calendar revision adds a holiday over dates with approved attendance. Those dates stop counting as eligible; the approved values remain readable as history and are not deleted or rewritten.
- A student has no existing membership in the session class, or their membership begins or ends inside the session. Only dates inside that membership are eligible for the percentage, and the percentage is presented for that class and session only.
- A student's calculation period contains no eligible working dates, or no eligible date has an approved record. The percentage is not available in either case, is identified as awaiting approval where eligible dates exist, and is never zero percent and never final.
- Attendance approval is attempted for a future date, a date before the session start, a date after the session end, or a date outside the student's membership. Each is rejected with the failing condition identified.
- Attendance approval is attempted for a date with no recorded attendance. It is rejected; approval never creates an attendance value.
- Only part of a class date is approved. Approved records count, unapproved records remain excluded, the percentage stays provisional, and the outstanding count is shown without identifying other students in the student view.
- Two approvers decide the same record at the same time. At most one decision becomes current; the other receives a clear conflict message, and no duplicate decision or history entry results.
- A pending record remains unapproved when the session closes. It never counts in the percentage, the calculation is disclosed as awaiting approval, and no alert is sent after closure.
- A rejected record is recorded again for the same student, class, and date. The new record becomes the pending current record, and the rejected record remains distinguishable as history.
- Approval is attempted for a date that is a recurring non-working weekday or a holiday. It is rejected and the calendar reason is named.
- A student's alert delivery is retried after a failure. The student receives at most one successful alert for the below-threshold period, and the failed attempt remains recorded.
- An approved record is corrected from Absent to Present, lifting a student above the threshold. No "recovered" or congratulatory message is sent, because only low-attendance alerts are in scope.
- A session closes and later opens a new session. Percentages and alerts are separate per session; attendance and alerts from a closed session are never carried into or combined with the new session.
- A user with approval capability but no correction capability attempts a correction. It is denied without any state change, because capabilities are independent.
- Data volumes grow across a session and across historical sessions. Authorized views and alert history remain usable and correctly scoped to the selected session and class.

## Requirements *(mandatory)*

### Functional Requirements

#### Scope and Access

- **FR-001**: The feature MUST manage only student class attendance approval, student attendance viewing, attendance-percentage calculation, and low-attendance alerting for academic sessions, classes, session-class offerings, and working dates defined by ACD-01 through ACD-04. It MUST consume attendance recorded under `TCH-03` and MUST NOT define attendance capture, capture-time editing, or teacher self-attendance.
- **FR-002**: Every protected view and action MUST require an authenticated user with an explicit capability for the requested school context; absence of a grant MUST deny access by default.
- **FR-003**: Capabilities MUST be separable for viewing one's own student attendance, viewing class attendance, approving attendance, rejecting attendance, correcting approved attendance, configuring the attendance threshold, and viewing attendance alert history. Possessing one capability MUST NOT imply another.
- **FR-004**: Authorization MUST be re-evaluated for every protected view and state change. A visible control, a previously granted access, a supplied student identifier, or a supplied record identifier MUST NOT substitute for a current capability.
- **FR-005**: A denied view or action MUST disclose no protected attendance, percentage, alert, or student details, MUST create no state change, and MUST produce protected audit evidence with the available actor, action, time, target, and outcome.
- **FR-006**: Attendance, percentages, and alerts MUST be available only for students who already have a student identity and an existing membership in the session class. This feature MUST NOT create, import, or transfer students or class memberships.
- **FR-007**: A student MUST see only their own attendance, percentage, alerts, and class context. Viewing another student's attendance MUST require the class-viewing capability.
- **FR-008**: Every action MUST be limited to the active school context. Access to another school's attendance, percentages, or alerts MUST be denied even when identifiers are known.

#### Attendance Records and Approval

- **FR-009**: A student attendance record MUST identify one student, one session-class offering, one attendance date, one current status, one value of Present or Absent, the recorder, the recording time, and, once decided, the decision actor, decision time, and any required reason.
- **FR-010**: A student attendance record MUST follow the statuses Pending approval, Approved, and Rejected. Newly recorded attendance MUST start as Pending approval, only an authorized approver may approve or reject, a rejection MUST require a reason, and an Approved record MUST NOT be edited in place.
- **FR-011**: At most one current attendance record MUST exist for the same student, session-class offering, and attendance date. Concurrent duplicate attempts MUST result in at most one accepted record and MUST NOT leave partial state.
- **FR-012**: Approval MUST be accepted only while the session is Active, and only for a date that is a working date in the session's current published academic calendar, that is not in the future relative to the school-local date of the decision, that lies inside the session's inclusive date range, and that lies inside the student's membership period. A Draft session MUST reject the decision and disclose that no attendance decision is open for that session.
- **FR-013**: An approver MUST be able to approve selected pending records, or all pending records for one session class and one date, in one action. The action MUST be atomic: either every selected record in the action is approved with its history, or no record changes state.
- **FR-014**: Approving an already Approved record MUST be an idempotent no-op that neither records a second decision nor duplicates history.
- **FR-015**: Rejecting a record MUST retain the recorded value, recorder, and recording time, MUST require a reason, MUST NOT count the value as present, and MUST leave the date open for recording again. Recording again MUST create a new current Pending record while the rejected record remains distinguishable as history.
- **FR-016**: An Approved record MUST change only through a correction submitted by an authorized corrector with a required reason. The correction MUST create a superseding version that becomes current immediately, MUST preserve the prior version as readable and distinguishable history, and MUST recalculate the affected percentage. The user who recorded or approved the record MAY submit the correction only when that user separately holds the correction capability.
- **FR-017**: Attendance in a Closed or Archived session MUST be read-only. Approval, rejection, correction, threshold change, and alert creation MUST be blocked after closure, while approved records, the final calculation, and alert history MUST remain viewable to authorized users. Any alert evaluation on the session's final eligible working date MUST complete before closure.
- **FR-018**: The recorder of attendance MUST NOT implicitly hold approval or correction. A user who recorded attendance may decide or correct it only when separately granted the applicable capability.

#### Viewing Attendance

- **FR-019**: A student's attendance view MUST show each approved attendance date in the selected date range with its value, together with the current session-to-date attendance percentage, the threshold in effect, the present count, the counted approved-date count, the awaiting-approval count, the calculation date, and where applicable a provisional or not-available state. The selected date range MUST filter only the listed dates.
- **FR-020**: Pending and rejected records MUST NOT be presented as approved attendance. The student view MUST indicate that dates are awaiting approval without disclosing any other student's information.
- **FR-021**: An authorized class viewer MUST see each student's records for the selected class and date range with status, value, recorder, and decision details where applicable, together with each student's session-to-date percentage and present, counted approved-date, and awaiting-approval counts sufficient to verify it. The selected date range MUST filter only the listed records.
- **FR-022**: Every displayed percentage MUST be accompanied by the calculation date, the threshold in effect, and an explicit indicator when the result is provisional.
- **FR-023**: Superseded and rejected history MUST be visible only to users holding the correction capability, and MUST be labeled in text so that current, superseded, rejected, and pending records are distinguishable without relying on color.
- **FR-024**: A view MUST present either the current calculation or an explicit unavailable state. It MUST NOT present a stale percentage as current, and it MUST NOT present partial or fabricated attendance as complete.

#### Attendance-Percentage Calculation

- **FR-025**: The attendance percentage for one student in one session class MUST cover the period from the session start date through the calculation date, and MUST be the number of eligible dates in that period with a current Approved Present record, divided by the number of eligible dates in that period with a current Approved record of Present or Absent, multiplied by one hundred.
- **FR-026**: A date is eligible for a student's percentage only when it lies inside the session's inclusive date range, inside the student's membership in that class, inside the current published calendar revision's working pattern, on a selected working weekday, not covered by a holiday in that revision, and not later than the calculation date.
- **FR-027**: A current Approved Absent record MUST be included in the counted approved-date count and MUST NOT be included in the present count.
- **FR-028**: A working date with a Pending record, a Rejected record, or no record MUST be excluded from both the present count and the counted approved-date count, MUST NOT raise or lower the percentage, and MUST make the calculation provisional with the awaiting-approval count disclosed.
- **FR-029**: Dates outside the session range, dates covered by a holiday or a recurring non-working weekday in the current published calendar revision, future dates, and dates outside the student's membership MUST NOT be eligible and MUST NOT appear in the percentage counts.
- **FR-030**: When a newer calendar revision becomes current, the calculation MUST use that revision and be redone. A date that becomes non-working MUST stop being eligible while its approved record remains readable history; a date that becomes working MUST become eligible, MUST be excluded from the percentage until it has an approved record, and MUST be shown as awaiting approval.
- **FR-031**: The percentage MUST be computed to one decimal place, and the threshold comparison MUST use that same one-decimal value. A percentage exactly equal to the threshold MUST NOT be treated as below the threshold.
- **FR-032**: When no eligible date has a current Approved record, the percentage MUST be reported as not available, MUST be identified as awaiting approval where eligible dates exist, and MUST NOT be reported as zero percent.
- **FR-033**: Exactly one current calculation MUST exist for a student in a session class. It MUST be recalculated after every approval, rejection, correction, threshold change, calendar revision becoming current, and session closure, so that no conflicting current percentage is shown.
- **FR-034**: The calculation MUST identify the threshold, calendar revision, and calculation date used, so that an authorized viewer can reproduce the reported percentage from the displayed counts.

#### Low-Attendance Alerts

- **FR-035**: An authorized threshold administrator MUST be able to configure an attendance threshold for an academic session as a whole-number percentage from 1 to 100. The threshold MUST apply to every class offered in that session, and per-class thresholds are not in scope. When no threshold is configured, the feature MUST use the school default of 75 percent.
- **FR-036**: A threshold change MUST be dated and preserved as history. It MUST NOT rewrite the threshold recorded in prior alerts, and it MUST apply only to calculations completed after the change.
- **FR-037**: Alert evaluation MUST begin only when at least the configured minimum of eligible working dates have elapsed in the calculation period, defaulting to 15, which the threshold administrator may change within the range 1 to 100. Approval progress MUST NOT delay or advance this minimum. When a student's remaining eligible working dates in the session are fewer than the minimum, the alert MUST be evaluated on the session's final eligible working date.
- **FR-038**: A low-attendance alert MUST be sent only when all of the following hold: the student has at least one current Approved record in the period, the approved percentage is strictly below the threshold in effect, the minimum eligible-date condition is met, and no alert has already been sent for that continuous below-threshold period.
- **FR-039**: A below-threshold period begins when a qualifying calculation falls below the threshold and ends when a calculation is at or above the threshold. The feature MUST send at most one successful alert per student, class, session, and below-threshold period; remaining continuously below the threshold MUST NOT produce repeat alerts.
- **FR-040**: Each alert MUST identify the student, class, session, approved percentage, threshold, present count, counted approved-date count, awaiting-approval count, calculation date, and a provisional notice when the calculation is provisional. The alert MUST be delivered only to that student through the approved message template and delivery capabilities required by `MSG-01` and `MSG-02`.
- **FR-041**: Alert delivery MUST NOT reverse, withdraw, or block an attendance approval. A failed delivery MUST be recorded and retried according to the approved delivery behavior, and retries MUST NOT produce more than one successful alert for the same below-threshold period.
- **FR-042**: Sent alerts MUST NOT be retracted when a later correction, calendar revision, or threshold change lifts the student to or above the threshold. No recovery, congratulatory, or other message is in scope.
- **FR-043**: An authorized alert-history viewer MUST be able to see each alert with its student, class, session, percentage, threshold, calculation date, delivery outcome, and attempts. A student MUST be able to see their own alerts. Alert history MUST be append-only and MUST NOT be editable or deletable by ordinary feature users.

#### Validation, History, and Experience

- **FR-044**: Threshold values, minimum eligible-date values, rejection reasons, correction reasons, date ranges, and student or class selections MUST be validated authoritatively before any state change. Blank or whitespace-only required values, out-of-range numbers, reversed date ranges, and records outside the permitted context MUST be rejected.
- **FR-045**: Every approval, rejection, correction, threshold change, minimum-change, alert creation, and delivery outcome MUST create append-only audit evidence containing the actor, action, time, affected student, class, session, date or record, outcome, and any required reason.
- **FR-046**: Sensitive state changes MUST be atomic. A failed approval, rejection, correction, threshold change, or alert recording MUST leave the prior valid state current with no partial result, and MUST show an actionable, non-sensitive error.
- **FR-047**: Validation and authorization feedback MUST identify the affected field or record in clear, non-sensitive language and MUST preserve the user's non-conflicting entered values for correction where practical.
- **FR-048**: Statuses, provisional results, threshold comparison, and not-available states MUST be conveyed in text and MUST NOT rely on color alone.
- **FR-049**: All in-scope views and actions MUST be keyboard operable with visible focus, programmatic names and relationships, feedback associated with the affected control, and WCAG 2.2 AA contrast.
- **FR-050**: All in-scope views MUST remain usable with 200 percent text enlargement and 400 percent reflow at the viewport sizes defined during planning, without hidden required actions or page-level horizontal scrolling; wide attendance tables MAY scroll inside a labeled, keyboard-reachable region.
- **FR-051**: User-facing text, dates, percentages, class names, and messages MUST follow the school's approved language and local date presentation, while stored and compared dates and percentages MUST remain unambiguous and locale-independent.
- **FR-052**: The feature MUST provide explicit loading, empty, unavailable, provisional, conflict, denial, and success states and MUST NOT display stale or fabricated attendance, percentages, or alerts as current.

### Key Entities

- **Student Attendance Record**: The approval unit for one student, one session-class offering, and one attendance date. It carries one value of Present or Absent, a Pending approval, Approved, or Rejected status, the recorder and recording time, and, once decided, the decision actor, time, and reason.
- **Attendance Record Version**: A superseded or rejected readable version of an attendance record. Exactly one version is current for a student, class, and date, and every prior version remains distinguishable and attributable.
- **Session-Class Offering**: The existing association of one class with one academic session, as defined by ACD-02, that supplies the class availability and session boundary for attendance.
- **Published Academic Calendar Revision**: The existing current published revision from ACD-04 that determines the session's working weekdays and holidays and therefore which dates are eligible.
- **Student-Class Membership**: The existing association that places a student in a class for a session period and bounds which dates can be eligible for that student.
- **Attendance Calculation**: The current session-to-date result for one student and session class, holding the present count, counted approved-date count, awaiting-approval count, one-decimal percentage, threshold used, calendar revision used, calculation date, and provisional or not-available state.
- **Attendance Threshold Configuration**: The dated threshold and minimum eligible-date values for a session, with the school default applied when unset and prior values preserved as history.
- **Low-Attendance Alert**: The record of one alert for a student, class, and below-threshold period, holding the percentage, threshold, counts, calculation date, delivery outcome, attempts, and timestamps.
- **Student Attendance Audit Event**: Protected, append-only evidence of an approval, rejection, correction, threshold or minimum change, alert creation, or delivery outcome.

### Actors and Permissions

These are responsibility-based actors, not new fixed product roles. Existing role administration grants the minimum required capabilities to the appropriate school users.

| Actor | Permitted behavior | Explicit limits |
|-------|--------------------|-----------------|
| Recording teacher | Record classwise attendance for the assigned session class, as required by `TCH-03` | Cannot approve, reject, or correct unless separately granted; cannot change another class's attendance |
| Authorized attendance approver | Approve or reject pending attendance for the permitted classes and dates | Cannot record, correct approved values, change thresholds, or approve future or non-working dates |
| Authorized attendance corrector | Submit a reasoned correction to an approved record and view superseded and rejected history | Cannot correct without a reason or in a closed session and cannot change thresholds |
| Authorized class attendance viewer | View class attendance, statuses, counts, and percentages for the permitted classes and date ranges | Cannot approve, reject, correct, record, or change thresholds |
| Authorized threshold administrator | Configure the session attendance threshold and minimum eligible working dates | Cannot approve, correct, or send alerts directly |
| Authorized alert-history viewer | View alerts, their calculation context, and delivery outcomes | Cannot edit, delete, resend, or fabricate alerts |
| Student | View only their own approved attendance, percentage, and alerts | Cannot view another student, approve, correct, record, or change any setting |

- Capabilities may be combined in an existing role, but possessing one capability never implies another.
- Every protected action is denied when the user lacks its explicit grant, and every grant is limited to the active school context.
- Ordinary feature users cannot alter or delete audit or alert history.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: At least 90 percent of representative authorized approvers can review one class date, approve the correct records, and reject one record with a reason on their first attempt within 3 minutes using prepared data.
- **SC-002**: In calculation testing, 100 percent of weekend, holiday, session-boundary, membership-boundary, future-date, absent, pending, rejected, missing-record, and no-eligible-date cases produce the counts and percentage defined by FR-025 through FR-034.
- **SC-003**: In threshold testing, 100 percent of percentages exactly equal to the threshold produce no alert, and 100 percent of percentages below the threshold by at least 0.1 percent produce an alert when the other conditions are met.
- **SC-004**: In alert-sequence testing, 100 percent of continuously below-threshold students receive exactly one alert per below-threshold period, and 100 percent of students who recover above the threshold and later fall below receive exactly one additional alert.
- **SC-005**: In authorization testing, 100 percent of tested views and actions lacking the required independent capability are denied without protected disclosure or state change, and students see 0 records belonging only to another student.
- **SC-006**: In audit testing, 100 percent of approvals, rejections, corrections, threshold and minimum changes, alert creations, and delivery outcomes produce the required append-only evidence, and 0 ordinary feature users can alter or delete that evidence.
- **SC-007**: In failure-recovery testing, 100 percent of failed approvals, rejections, corrections, threshold changes, and alert recordings leave the prior valid state intact with no partial record presented as current.
- **SC-008**: At least 95 percent of representative students can determine their attendance percentage, whether it is final or provisional, and whether they are at or below the threshold after one review of their attendance view.
- **SC-009**: At the supported viewports, with 200 percent text enlargement and 400 percent reflow, 100 percent of in-scope viewing, approval, correction, denial, and validation journeys complete by keyboard with visible focus, associated feedback, required contrast, no color-only meaning, no hidden required action, and no page-level horizontal scrolling outside a labeled data-table region.
- **SC-010**: In scope review, zero device-based attendance, teacher self-attendance, staff attendance or leave, examination attendance, subject- or period-wise attendance, marks, results, fees, timetable, or enrollment behavior is found in this feature.
- **SC-011**: With two sessions of history, 200 classes, 5,000 students, 90 working dates per session, and the resulting attendance records, 95 percent of authorized percentage and class views return the current result within 2 seconds, and alert history remains searchable by student, class, and session without missing, duplicated, or misattributed alerts.
- **SC-012**: At least 95 percent of qualifying alerts reach the intended student within 5 minutes of the triggering approval, and no student receives more than one successful alert for the same below-threshold period.

## Assumptions

- Classwise attendance is already captured under `TCH-03` as whole-day records with a value of Present or Absent for each student who is a member of the session class. The feature consumes those records and does not define capture screens, marking shortcuts, or capture-time editing.
- Teachers mark daily attendance and the student portal shows only approved attendance. Unapproved attendance is never presented to a student as attendance, and it never contributes to a reported percentage.
- Existing student identities and student-class memberships supply the student and membership period needed for eligibility. Creating, importing, transferring, or removing students and memberships is outside this feature.
- Attendance is day-level: at most one attendance record exists for a student, session class, and date even when a class meets more than once that day.
- A student's percentage is per session class. Students in more than one class hold separate percentages, and percentages from different sessions are never combined.
- The attendance percentage always covers the session start date through the calculation date. A date filter in a view affects only which attendance dates are listed, never the percentage or the basis of an alert.
- The eligibility rules use the session's current published calendar revision from ACD-04. A Draft calendar revision does not change calculations until it is published and becomes current.
- The threshold applies to a session and defaults to 75 percent until an authorized threshold administrator sets a value. Alert evaluation begins at the configured minimum of eligible working dates, defaulting to 15.
- Only low-attendance alerts are in scope. No recovery, congratulatory, guardian, parent, staff, or administrative messages are sent.
- Alerts are delivered through the approved message templates and delivery capabilities required by `MSG-01` and `MSG-02`. This feature does not define channels, templates, or delivery infrastructure.
- Attendance decisions and threshold changes are permitted only for the Active session. A Draft session has no open attendance decisions, and a Closed or Archived session is read-only.
- Attendance is corrected before the session closes, because a Closed session is read-only under the approved academic lifecycle. When unapproved records remain at closure, the calculation is disclosed as incomplete and no alert is sent after closure.
- Approval, correction, and alert decisions use the school-local date, while stored timestamps and dates remain unambiguous and locale-independent.
- The school operates with one active session and non-overlapping sessions under ACD-01 through ACD-04, so a student's attendance context is unambiguous.
- Existing authentication, school-context resolution, role administration, and protected audit recording are available and authoritative.
- Historical attendance, percentages, and alerts follow the school's approved retention policy. This feature preserves rather than destructively rewrites used history.
- English is the base interface language, and approved school language and date-presentation settings supply any additional supported language.

## Dependencies

- Academic sessions, classes, session-class offerings, and published calendar revisions from ACD-01 through ACD-04, including working weekdays and holidays.
- Teacher-to-class assignment and teacher eligibility from ACD-03, used to determine who records attendance for a session class.
- The classwise attendance capture required by `TCH-03`, supplying the records this feature approves.
- Existing authoritative student identities and student-class memberships.
- Existing authenticated user and school-context resolution.
- Existing role and permission administration capable of granting the independent capabilities in Actors and Permissions.
- Existing message templates and message delivery required by `MSG-01` and `MSG-02`.
- Existing protected append-only audit recording and the applicable retention policy.
- Existing approved language, time zone, weekday, and local date-presentation settings.
- Planning must define the supported viewport sizes and test data volumes used to verify SC-009 and SC-011.

## Explicit Exclusions

- Device-based attendance, connected attendance machines, biometric, card, QR, or any other device capture or device sync, as covered by `DEV-01` and `DEV-02`.
- Teacher self-attendance under `TCH-08`, teacher or staff attendance, staff leave submission or approval, and salary or payroll effects.
- Attendance capture behavior, marking interfaces, bulk marking shortcuts, capture-time corrections, and attendance imports.
- Subject-wise, period-wise, subject-teacher-wise, or timetable-dependent attendance.
- Examination attendance, invigilation attendance, marks entry, mark approval, grading, results, report cards, transcripts, or promotion decisions.
- Student admission, enrollment, class transfer, section placement, membership changes, or student profile management.
- Guardian or parent access, notifications, and reports.
- Attendance analytics, dashboards, exports, printed registers, or finance and fee links.
- Defining or changing message channels, templates, sender identities, or delivery infrastructure.
- Creating or redefining roles, users, authentication methods, audit policy, or retention policy.
- Any behavior not traceable to ACD-05 or to the named upstream requirements.

## Source-Requirement Traceability

| Source | Source requirement | Covered by | Scope interpretation |
|--------|--------------------|------------|----------------------|
| ACD-05 | Student attendance view and approve and calculate percentage and send low attendence alerts to students | User Stories 1–4; FR-001–FR-052; Student Attendance Record, Attendance Record Version, Attendance Calculation, Attendance Threshold Configuration, Low-Attendance Alert, Student Attendance Audit Event; SC-001–SC-012 | Approve recorded class attendance, show approved student attendance, calculate the percentage from the published working-day calendar, and send one low-attendance alert per below-threshold period to the affected student. |
| TCH-03 (upstream input) | Mark attendance classwise | FR-001, FR-009–FR-011, Assumptions; Recording teacher actor | Consumes whole-day classwise attendance records; does not define capture, marking, or capture-time editing. |
| STU-01, STU-02 (upstream input) | Login; View attendance, marks, results | FR-006, FR-007, FR-019–FR-024, FR-043, Student actor; SC-005, SC-008 | Supplies the authenticated student and the own-attendance view; marks and results remain outside this feature. |
| MSG-01, MSG-02 (upstream input) | Notices and message templates; Message delivery | FR-040, FR-041, FR-043, Assumptions; SC-012 | Delivers low-attendance alerts using existing templates and delivery; does not define channels or templates. |

## Constitution Compliance

- **Requirements authority and traceability**: PASS. Behavior maps only to ACD-05 and its named upstream inputs, and device-based attendance and other out-of-scope modules are explicitly excluded.
- **Module ownership and separation**: PASS. The feature owns attendance approval, viewing, percentage calculation, and alert triggering; identity, membership, capture, calendar, messaging, and audit recording remain external dependencies.
- **Least privilege and authorization**: PASS. Independent capabilities, deny-by-default behavior, execution-time checks, active-school scoping, and student self-view restrictions are specified.
- **Authentication and enforcement**: PASS. Every protected view and action requires authentication and a current grant, and supplied identifiers never substitute for authorization.
- **Privacy and secure handling**: PASS. Only the student, class, date, value, percentage, and alert context needed for ACD-05 are exposed, denials reveal no protected details, and unapproved or other-student data is withheld.
- **Immutable auditability and historical integrity**: PASS. Rejections, corrections, threshold changes, and alert outcomes preserve prior values, and append-only audit evidence is required for every sensitive change.
- **Validation and duplicate prevention**: PASS. Record, percentage, threshold, and alert rules define one current record per student, class, and date; one current calculation; and at most one alert per below-threshold period, including concurrent and boundary behavior.
- **Test-first verification and reliability**: PASS for specification readiness. Approval, boundary, denial, duplicate, lifecycle, failure-recovery, accessibility, and scope journeys have objective acceptance coverage, and failures must leave the prior valid state intact.
- **Accessible, localizable, and context-correct interfaces**: PASS for specification readiness. Keyboard use, focus, contrast, non-color meaning, reflow, externalized language, local date presentation, and explicit states are required and measurable.
