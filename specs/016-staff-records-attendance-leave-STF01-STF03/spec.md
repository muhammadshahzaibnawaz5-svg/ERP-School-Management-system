# Feature Specification: Staff Records, Attendance and Leave

**Feature Branch**: `main` (no branch-creation hook configured)

**Created**: 2026-12-07

**Status**: Draft

**Input**: User description: "Create the Staff Records, Attendance and Leave feature using only STF-01 and STF-03 from Requirements.md. Cover staff records and history plus attendance and leave acceptance or rejection. Define authorized actors, staff lifecycle and history, attendance and leave workflows, decision reasons and audit history where necessary, privacy boundaries, validation, edge cases, assumptions, dependencies, exclusions, traceability, and measurable success criteria. Do not include salary calculation or payslips."

**Scope Statement**: This feature maintains staff records and their history under STF-01 and manages staff attendance plus leave acceptance or rejection under STF-03. It does not calculate salaries, generate payslips, accrue leave balances, or implement teacher-specific self-service, device attendance, or payroll effects.

## Clarifications

### Session 2026-12-07

- Q: Which staff-record changes must preserve their previous values in staff history? → A: Preserve before-and-after values for every staff field, including contact details.
- Q: Which attendance statuses should a daily staff attendance record support? → A: Present, Absent, and Approved Leave.
- Q: Who should be allowed to record or correct staff attendance? → A: Authorized attendance administrators and assigned supervisors, limited to their granted staff scope.
- Q: Who should be allowed to accept or reject a staff leave request? → A: Either an assigned supervisor or staff administrator with leave-decision permission and matching staff scope.
- Q: When must a leave decision include a reason? → A: A rejection reason is required; an approval note is optional.

## Authorized Actors and Privacy Boundaries

Actor names below describe permission sets, not fixed roles. ROL-01 and ROL-02 remain the authority for creating roles and assigning these permissions. Access is denied unless explicitly granted and limited to the actor's assigned school or organizational scope.

| Actor | Permitted actions | Privacy boundary |
|-------|-------------------|------------------|
| Staff record manager | Create staff records; update permitted profile and employment fields; activate, inactivate, end, or re-employ staff; view staff history within assigned scope | May view only the personnel fields needed for record administration; no salary, payroll, or payslip data |
| Attendance recorder | An attendance administrator or assigned supervisor with attendance permission may record or correct attendance for staff within their granted scope | Cannot view unrelated contact details, full employment history, leave reasons outside what is needed to identify an approved-leave status, or salary data |
| Staff leave requester | Submit and withdraw their own pending leave request and view its status and decision | Cannot view another person's request, attendance, personnel record, or decision details |
| Leave decision-maker | An assigned supervisor or staff administrator with leave-decision permission may accept or reject a Pending request for staff within matching scope | Cannot decide their own request; sees only the request, relevant employment status, dates, calendar, and attendance conflicts; no salary data |
| History reviewer | Read staff, attendance, leave, decision, and audit history within an explicitly granted scope | Read-only; audit access is itself recorded; private values are minimized to the review purpose |

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Maintain a staff record and employment history (Priority: P1)

An authorized staff record manager creates a unique staff record, activates it when employment begins, updates permitted details over time, and records temporary inactivity, employment end, or re-employment without overwriting prior facts.

**Why this priority**: STF-01 is the authoritative foundation for identifying staff and preserving a trustworthy history for attendance and leave decisions.

**Independent Test**: Create a staff record, move it through allowed lifecycle states, update effective-dated employment details, end employment, and re-employ the same person; verify uniqueness, validation, current-state accuracy, and complete prior history.

**Acceptance Scenarios**:

1. **Given** an authorized staff record manager and a staff number not already in use, **When** the manager enters all required fields and saves a draft record, **Then** one staff record is created with status Draft and the creation is audited.
2. **Given** a valid Draft record with a joining date, **When** the manager activates it, **Then** the record becomes Active from the stated effective date and the prior Draft state remains visible in history.
3. **Given** an Active staff member, **When** the manager changes the designation or department with an effective date, **Then** the new value becomes current from that date and the old value remains in chronological history.
4. **Given** an Active or Inactive staff member, **When** the manager ends employment with an effective date and mandatory reason, **Then** the current state becomes Ended and prior employment, attendance, and leave history remains retrievable.
5. **Given** an Ended staff member returns, **When** the manager records re-employment with a new start date and required employment details, **Then** a new employment period is added to the existing staff identity and the previous period remains unchanged.
6. **Given** a duplicate staff number, an impossible date sequence, or a transition not allowed by the lifecycle, **When** the manager submits the change, **Then** the change is rejected with a clear non-sensitive message and no partial history entry is created.

---

### User Story 2 - Record and correct daily staff attendance (Priority: P1)

An authorized attendance recorder marks each in-scope staff member Present, Absent, or Approved Leave for a scheduled workday. A mistake is corrected through a reasoned change that preserves the original entry.

**Why this priority**: STF-03 explicitly requires staff attendance, and reliable daily records are needed before leave decisions and history can be trusted.

**Independent Test**: Record attendance for active and inactive staff on working and non-working dates, attempt duplicates and future dates, correct an entry, and verify exactly one current result plus complete history.

**Acceptance Scenarios**:

1. **Given** an Active staff member and a scheduled workday that is not in the future, **When** an authorized recorder marks Present or Absent, **Then** one current attendance result is stored for that staff member and date and the action is audited.
2. **Given** an accepted leave request covering a scheduled workday, **When** attendance is viewed or recorded for that day, **Then** Approved Leave is the current result unless an unresolved Present conflict exists.
3. **Given** an existing attendance result, **When** an authorized recorder corrects it and provides a reason, **Then** the new result becomes current while the original value, actor, time, and correction reason remain in history.
4. **Given** a duplicate mark for the same staff member and date, a future date, an out-of-scope staff member, or a staff member not active on that date, **When** attendance is submitted, **Then** the invalid action is rejected and no duplicate or partial result is created.
5. **Given** a holiday or non-working day, **When** a recorder tries to mark routine attendance, **Then** the system rejects it unless the date is explicitly identified as a staff working day by the approved calendar.

---

### User Story 3 - Submit and decide a staff leave request (Priority: P1)

A staff member submits the minimum leave request needed for a decision. An authorized decision-maker accepts or rejects the pending request, records the required decision context, and cannot decide their own request.

**Why this priority**: STF-03 requires leave acceptance or rejection; a controlled pending request and immutable decision history are the minimum complete workflow.

**Independent Test**: Submit valid, invalid, overlapping, and conflicting requests; accept and reject them with authorized and unauthorized actors; verify status, attendance effect, privacy, reasons, and audit history.

**Acceptance Scenarios**:

1. **Given** an Active staff member, **When** they submit a leave category, start date, end date, and reason covering at least one scheduled workday, **Then** the request becomes Pending and is visible only to the requester and authorized decision-makers or reviewers.
2. **Given** a Pending request with no attendance or leave conflict, **When** an authorized decision-maker other than the requester accepts it, **Then** the request becomes Accepted, the decision actor and time are preserved, and covered scheduled workdays are represented as Approved Leave.
3. **Given** a Pending request, **When** an authorized decision-maker rejects it with a reason, **Then** the request becomes Rejected, attendance is not changed to Approved Leave, and the decision reason is visible to the requester.
4. **Given** a Pending request, **When** the requester withdraws it before a decision, **Then** the request becomes Withdrawn, remains in history, and can no longer be accepted or rejected.
5. **Given** a decision-maker attempts to decide their own request, lacks the required scope, omits a rejection reason, or acts on a request that is no longer Pending, **When** they submit the decision, **Then** the action is rejected, the existing state is preserved, and the denied attempt is audited.
6. **Given** a request overlaps an Accepted request or a Present attendance result, **When** acceptance is attempted, **Then** the system identifies the conflicting dates and does not accept the request until the conflict is resolved through the authorized workflow.

---

### User Story 4 - Review staff, attendance, leave, and decision history (Priority: P2)

An authorized history reviewer investigates a staff record or dispute by viewing a chronological, read-only history of employment changes, attendance corrections, leave submissions, and leave decisions.

**Why this priority**: STF-01 calls for staff history, while reliable STF-03 decisions require evidence of who changed or decided what and why.

**Independent Test**: Perform representative lifecycle, attendance, and leave actions, then verify an authorized reviewer can reconstruct the current state and every prior state while unauthorized users cannot access the history.

**Acceptance Scenarios**:

1. **Given** a staff record with employment changes, attendance corrections, and leave decisions, **When** an authorized reviewer opens the history, **Then** events appear in chronological order with actor, action, timestamp, outcome, effective date where applicable, and reason where required.
2. **Given** an ordinary staff member or an actor outside the assigned scope, **When** they request another person's history, **Then** access is denied without revealing whether private records exist.
3. **Given** an authorized reviewer views audit history, **When** the view is completed, **Then** the audit-access event is recorded without exposing secrets or unnecessary private data.

### Edge Cases

- A staff status change is backdated across dates that already contain attendance or leave. The system identifies affected records, requires a reason, and prevents a contradictory current state; it never silently rewrites history.
- Two authorized users try to create the same staff number or mark attendance for the same staff member and date at the same time. At most one current record succeeds; the other receives a duplicate or conflict result without partial data.
- A leave request spans holidays, non-working days, and scheduled workdays. Only scheduled workdays are represented as Approved Leave; the original requested date range remains visible.
- A leave request spans two employment periods or dates outside active employment. Submission or acceptance is rejected for the out-of-employment dates, with the conflicting dates identified.
- Employment ends after future leave was accepted. The accepted decision remains in history, future dates outside employment are flagged for authorized review, and no history is silently deleted.
- A request is accepted while another actor is correcting attendance for an overlapping date. The operations resolve to one consistent current result or one is rejected with a retryable conflict; partial mixed state is not allowed.
- A record contains optional contact details that are later corrected. The previous value is protected as private history and is shown only to actors with a justified history permission.
- A leave reason contains excessive or unsafe content. The request is rejected or safely constrained without exposing technical details, and ordinary logs do not reproduce the private text.

## Requirements *(mandatory)*

### Functional Requirements

#### Staff Records and Lifecycle

- **FR-001**: The system MUST allow an authorized staff record manager to create a staff record with a unique staff number, full name, staff category or designation, joining date, and initial lifecycle status; contact details and department MAY be captured when required by school policy.
- **FR-002**: The system MUST support the lifecycle states Draft, Active, Inactive, and Ended. Allowed transitions are Draft to Active; Active to Inactive or Ended; Inactive to Active or Ended; and Ended to Active only through an explicit re-employment action that creates a new employment period.
- **FR-003**: Activation, inactivation, employment end, and re-employment MUST capture an effective date and actor. Inactivation, employment end, and any backdated lifecycle change MUST also capture a reason.
- **FR-004**: The system MUST preserve an effective-dated before-and-after history for every staff-record field, including identity, staff number, contact details, designation or category, department when present, employment periods, and lifecycle status; a new value MUST NOT overwrite the prior value in history.
- **FR-005**: The system MUST prevent two staff records from sharing the same normalized staff number and MUST prevent overlapping active employment periods for the same staff identity.
- **FR-006**: The system MUST reject invalid date sequences, including an employment end before its start, a re-employment start before the prior employment period ended, or an effective date that would create contradictory current history.
- **FR-007**: Ending or inactivating a staff record MUST NOT delete or hide its prior attendance, leave, decision, or audit history from authorized reviewers.

#### Attendance

- **FR-008**: The system MUST allow an attendance administrator or assigned supervisor who holds attendance permission to assign exactly one current daily result of Present, Absent, or Approved Leave to a staff member within their granted scope for a scheduled workday. These are the complete attendance statuses for this feature.
- **FR-009**: The system MUST reject routine attendance for future dates, dates outside the staff member's active employment, and holidays or non-working days not explicitly identified as staff working days.
- **FR-010**: The system MUST prevent more than one current attendance result for the same staff member and date, including when submissions are repeated or concurrent.
- **FR-011**: Correcting attendance MUST require a reason and preserve the original result, replacement result, actor, action time, and correction time in chronological history.
- **FR-012**: The system MUST derive Approved Leave only from an Accepted leave request covering that scheduled workday; Pending, Rejected, or Withdrawn requests MUST NOT create Approved Leave attendance.
- **FR-013**: Attendance recording and correction MUST complete as one whole action; failure MUST leave the prior current result and history unchanged.

#### Leave Workflow and Decisions

- **FR-014**: The system MUST allow an Active staff member to submit their own leave request with a leave category, start date, end date, and reason; the date range MUST be valid and include at least one scheduled workday within active employment.
- **FR-015**: A newly valid request MUST enter Pending status. A requester MAY withdraw only their own Pending request, which then becomes Withdrawn and remains in history.
- **FR-016**: The system MUST allow either the requester's assigned supervisor or a staff administrator who holds leave-decision permission and matching staff scope to Accept or Reject a Pending request in one decision stage. The system MUST forbid the requester from deciding their own request, and the first valid decision MUST close the Pending state against later decisions.
- **FR-017**: A rejection MUST include a non-empty reason and MUST be rejected as invalid if the reason is omitted. An acceptance does not require a separate reason and MAY include an optional decision note. Every decision MUST record the decision-maker, timestamp, outcome, and rejection reason or approval note supplied.
- **FR-018**: Accepted, Rejected, and Withdrawn requests MUST be immutable. A later request or authorized correction MUST create a new linked history entry rather than changing the original outcome.
- **FR-019**: Before acceptance, the system MUST detect dates that overlap another Accepted leave request or a current Present attendance result and MUST block acceptance until the conflict is resolved through an authorized attendance or leave action.
- **FR-020**: Accepting a request MUST represent each covered scheduled workday as Approved Leave as one atomic outcome. If any covered day cannot be updated consistently, neither the decision nor any attendance result may be partially applied.
- **FR-021**: Rejecting or withdrawing a request MUST NOT create or change an attendance result to Approved Leave.

#### Authorization, Privacy, Validation, and Audit

- **FR-022**: The system MUST enforce the Authorized Actors and Privacy Boundaries for every record, history, attendance, request, decision, and audit action; access MUST be denied by default and re-evaluated when the action is performed.
- **FR-023**: The system MUST restrict each actor to their assigned organizational scope and minimum required fields. Attendance recorders MUST NOT receive full staff history or leave reasons, and leave decision-makers MUST NOT receive salary or payslip data.
- **FR-024**: A staff leave requester MUST be limited to their own requests and decision outcomes and MUST NOT gain access to another staff member's personnel, attendance, leave, or audit data.
- **FR-025**: The system MUST validate required fields, allowed values, text lengths, dates, lifecycle transitions, employment status, work-calendar membership, uniqueness, decision state, and actor scope before committing any change; a rejected action MUST create no partial business record.
- **FR-026**: The system MUST create an append-only audit event for staff creation and changes, lifecycle transitions, attendance entry and correction, leave submission and withdrawal, leave acceptance and rejection, history access, and denied sensitive actions.
- **FR-027**: Each audit event MUST include the actor, role or permission context, timestamp, action, affected record reference, outcome, and sufficient before-and-after or change context; it MUST include the effective date and mandatory reason when the action requires them.
- **FR-028**: Ordinary users, staff record managers, attendance recorders, and leave decision-makers MUST NOT alter or delete audit events or historical states. Audit access MUST be restricted and itself audited.
- **FR-029**: Staff, attendance, leave, and audit data MUST be treated as private; displays, exports if later authorized elsewhere, diagnostics, and logs MUST minimize personal data and MUST NOT expose leave reasons, contact details, or other private values without a required permission and purpose.
- **FR-030**: Staff records and their employment, attendance, leave, decision, and audit histories MUST remain retrievable for the approved retention period. Ordinary application actions MUST NOT permanently delete them.
- **FR-031**: User-facing validation and decision messages MUST identify the action needed without revealing another person's private data or internal technical details.
- **FR-032**: Staff record, attendance, leave, and history interfaces MUST be keyboard operable, expose meaningful labels and field-error relationships, preserve visible focus, avoid color-only status communication, and remain usable at the project's supported viewport sizes.

### Key Entities

- **Staff Record**: The stable identity for a staff member. Key attributes: staff number, full name, optional permitted contact details, current designation or category, optional department, current lifecycle status, current employment period, created by, and created at.
- **Employment Period**: A bounded period of employment linked to one Staff Record. Key attributes: start date, optional end date, designation or category, optional department, status, effective date, reason where required, and actor.
- **Staff History Entry**: An immutable, effective-dated change to any staff-record field or lifecycle state, including contact details. Key attributes: affected field or transition, prior value, new value, effective date, action time, actor, reason where required, and outcome. Historical contact values remain private and are visible only to explicitly authorized history reviewers.
- **Attendance Record**: The current daily attendance result for one staff member on one scheduled workday. Key attributes: staff reference, date, result, linked accepted leave request where applicable, recorded by, recorded at, and current correction reference.
- **Attendance History Entry**: An immutable original or correction event. Key attributes: prior result, replacement result, correction reason, actor, action time, and correlation reference.
- **Leave Request**: A staff member's request for a date range. Key attributes: requester, leave category, start date, end date, reason, scheduled workdays, status, submitted at, and withdrawal details where applicable.
- **Leave Decision**: The immutable acceptance or rejection of a Pending request. Key attributes: request reference, outcome, decision-maker, decision time, mandatory rejection reason or optional approval note, conflict-check outcome, and affected attendance dates.
- **Audit Event**: Append-only evidence of a sensitive action or access. Key attributes: actor, permission context, timestamp, action, affected record, before-and-after or change context, reason where required, outcome, and correlation reference.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: An authorized staff record manager can create and activate a valid staff record in under 3 minutes, and at least 95% of trained users complete the task without assistance in acceptance testing.
- **SC-002**: 100% of staff-record and lifecycle changes preserve the prior value, new value, actor, action time, effective date where applicable, and required reason; zero tested changes silently overwrite history, including contact-detail changes.
- **SC-003**: 100% of tested duplicate staff numbers and overlapping active employment periods are rejected, including concurrent submissions; zero partial duplicate records are created.
- **SC-004**: An authorized recorder can mark attendance for one staff member in under 20 seconds and correct an error in under 45 seconds, including the required reason.
- **SC-005**: For every tested staff member and date, exactly one current attendance result exists; 100% of corrections retain the original result and correction history.
- **SC-006**: An Active staff member can submit a valid leave request in under 2 minutes, and an authorized decision-maker can accept or reject it in under 60 seconds once opened.
- **SC-007**: 100% of rejected requests contain a decision reason, 100% of accepted or rejected requests identify the decision-maker and time, and zero decided requests are edited in place.
- **SC-008**: 100% of accepted leave scheduled workdays produce matching Approved Leave results, while zero Pending, Rejected, or Withdrawn requests produce Approved Leave.
- **SC-009**: 100% of overlapping accepted leave and Present-attendance conflicts are detected before acceptance; zero tested decisions produce partial attendance updates.
- **SC-010**: 100% of protected-operation tests include allowed and denied cases; zero users retrieve another staff member's private record, request, attendance, or history outside their granted scope.
- **SC-011**: 100% of staff lifecycle changes, attendance entries and corrections, leave submissions, withdrawals, decisions, history views, and denied sensitive actions create the required append-only audit evidence.
- **SC-012**: An authorized reviewer can reconstruct the current staff, attendance, and leave state plus the complete change sequence for a tested case in under 5 minutes.
- **SC-013**: In a test set of 10,000 staff records and one academic year of attendance history, 95% of authorized staff searches and month-level attendance or leave-history views become usable within 3 seconds under normal operating conditions.
- **SC-014**: 100% of critical interfaces pass keyboard-only task completion, programmatic-label and error-association checks, visible-focus checks, and non-color status checks at supported viewport sizes.

## Assumptions

- **Permission model**: Roles and permissions already exist and can grant the capability-based actor permissions and organizational scopes defined here. Actor labels in this specification do not create fixed product roles.
- **Minimal request capture**: STF-03's acceptance or rejection workflow implies that a Pending leave request exists. This feature includes only the minimum staff request submission and withdrawal needed to complete that workflow; broader employee or teacher self-service is excluded.
- **Staff identity**: A person has one stable Staff Record and may have multiple non-overlapping Employment Periods. Re-employment reuses that identity rather than creating an unrelated duplicate.
- **Lifecycle**: Inactive represents a temporary non-active employment state; Ended closes an employment period. Re-employment is explicit and preserves the ended period.
- **Attendance granularity**: Version 1 stores one daily result per scheduled workday. Arrival time, departure time, hours, shifts, overtime, late arrival, early departure, half-days, and attendance percentages are not inferred from STF-03.
- **Leave calendar**: The school provides scheduled staff working days and holidays. A leave request may span non-working days, but only scheduled workdays receive Approved Leave attendance.
- **Leave categories**: An approved school policy supplies the leave-category values. Creating categories, balances, accrual rules, quotas, and carry-forward rules is not part of STF-01 or STF-03.
- **Decision rules**: A different authorized actor decides a request; rejection requires a reason, while an acceptance note is optional. There is no emergency self-approval path.
- **Retention**: Records are retained according to the approved school and legal retention policy. No specific retention duration is invented by this feature.
- **Time context**: Dates and timestamps use the school's configured time zone and unambiguous date presentation.

## Dependencies

- **Roles & Permissions (ROL-01, ROL-02, ROL-03)**: Supplies users, configurable roles, permissions, and actor scope. This feature consumes those controls but does not create roles or users.
- **Working Days and Holidays (ACD-04)**: Supplies the approved calendar used to validate attendance dates and determine scheduled workdays covered by leave.
- **School Settings (SET-02, SET-03)**: Supplies school identity, time zone, and configured interface language where already available.
- **Teacher Workspace (TCH-05, TCH-08)**: May later submit teacher leave or teacher self-attendance to the same authoritative staff workflows. This feature does not implement the teacher-facing actions.
- **Device Based Attendance (DEV-01, DEV-02)**: May later provide attendance observations. This feature does not connect devices or define device reconciliation.

## Exclusions

The following are explicitly out of scope for this feature:

- Salary configuration, salary calculation, payroll processing, allowances, deductions, bonuses, or payroll posting (STF-02).
- Salary lists, payslip generation, PDF payslips, or payslip email delivery (STF-04).
- Leave balances, entitlement calculation, accrual, carry-forward, encashment, quota configuration, or payroll deductions based on leave.
- Arrival and departure times, shifts, rosters, timesheets, working-hour totals, late or early status, overtime, half-days, attendance percentages, or low-attendance alerts.
- Biometric or other attendance-device connection, enrollment, synchronization, raw event storage, or device-error reconciliation (DEV-01 and DEV-02).
- Teacher-specific leave submission and teacher self-attendance interfaces (TCH-05 and TCH-08), except that future integrations may use the authoritative decisions and attendance records defined here.
- Role creation, permission assignment, user-account creation, authentication, or account recovery (ROL-01 through ROL-03).
- Working-day, holiday, leave-category, or school-profile configuration.
- Notifications, email, SMS, or WhatsApp messages about attendance or leave decisions.
- Bulk imports, legacy staff-data migration, public exports, printable personnel files, or analytics dashboards.
- Recruitment, applicant tracking, contracts, performance reviews, disciplinary cases, training, assets, benefits, or document storage.
- Permanent deletion of staff, attendance, leave, decision, or audit history through ordinary application actions.

## Traceability

| Requirement ID | Source requirement | Coverage |
|----------------|--------------------|----------|
| STF-01 | Staff records & history | User Stories 1 and 4; FR-001 through FR-007 and FR-022 through FR-032; Staff Record, Employment Period, Staff History Entry, and Audit Event entities; SC-001 through SC-003 and SC-010 through SC-014 |
| STF-03 | Attendance & leave accept or reject | User Stories 2 and 3; FR-008 through FR-032; Attendance Record, Attendance History Entry, Leave Request, Leave Decision, and Audit Event entities; SC-004 through SC-014 |

### Requirement-to-Actor Mapping

| Actor | STF-01 coverage | STF-03 coverage |
|-------|-----------------|-----------------|
| Staff record manager | Create, maintain, transition, and review staff records and history | Read minimum status needed to keep attendance and leave within active employment |
| Attendance recorder | Read minimum staff identity and active-employment context | Record and correct attendance within scope |
| Staff leave requester | No access to another person's staff record or history | Submit, withdraw, and view only their own leave request and decision |
| Leave decision-maker | Read minimum current employment status needed for a valid decision | Accept or reject another person's Pending request within scope |
| History reviewer | Read-only review of staff and employment history | Read-only review of attendance, leave, decision, and audit history |

### Constitution Compliance

- **Requirements authority**: All product behavior traces to STF-01 or STF-03. Other requirement IDs appear only as dependencies or explicit exclusions.
- **Least privilege and privacy**: Permission-based actors, scope limits, field minimization, own-record boundaries, and denied-access behavior are explicit in FR-022 through FR-024 and FR-029.
- **Historical integrity and auditability**: Effective-dated history, correction history, immutable decisions, and append-only audit evidence are required by FR-004, FR-011, FR-018, and FR-026 through FR-030.
- **Validation and reliability**: Uniqueness, allowed transitions, conflict detection, whole-action outcomes, and no-partial-state requirements are defined in FR-005, FR-006, FR-010, FR-013, FR-019, FR-020, and FR-025.
- **Accessibility and context**: FR-032 and SC-014 define verifiable accessibility outcomes; school time context is documented without adding unsupported product features.
