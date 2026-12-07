# Feature Specification: Salary and Payslips

**Feature Branch**: `main` (no branch-creation hook configured)

**Created**: 2026-12-07

**Status**: Draft

**Input**: User description: "Create the Salary and Payslips feature using only STF-02 and STF-04 from Requirements.md. Cover salary configuration and calculation, salary lists, PDF payslips, and payslip delivery through email. Define authorized actors, confidentiality, calculation inputs requiring clarification, pay-period behavior, review or approval where materially necessary, correction history, document generation, email delivery and failure handling, validation, assumptions, dependencies, exclusions, traceability, and measurable success criteria. Do not add loans, tax rules, bonuses, overtime, bank transfers, or unsupported payroll capabilities."

**Scope Statement**: This feature configures a monthly basic salary and calculates salary under STF-02, then produces salary lists plus PDF payslips delivered by email under STF-04. Deductions are limited to staff absence and approved unpaid leave derived from authoritative attendance. It is a salary and payslip capability, **not** a payroll or accounting system: it does not apply tax, statutory deductions, loans, bonuses, overtime, arrears, benefits, bank transfers, or payment disbursement, and it does not post entries to Finance.

## Clarifications

### Session 2026-12-07

- Q: Which recurring salary components may a salary configuration contain? (STF-02) → A: A monthly basic salary only. Allowances, bonuses, overtime, tax, loans, and manually entered deduction components are not supported; the only deductions are those derived from staff absence and leave.
- Q: Does staff attendance or approved leave from STF-03 reduce pay for a period? (STF-02) → A: Yes, for absence only. Each scheduled working day recorded as Absent, and each scheduled working day covered by an approved leave category classified as unpaid, reduces pay by one daily rate. Approved paid leave and all other non-working days do not reduce pay.
- Q: How is a period handled when employment or the basic salary covers only part of a month? (STF-02) → A: Prorate by calendar days. A mid-month joiner, leaver, or salary change receives the applicable basic salary for the covered calendar days only; no full-month payment and no manual blocking are used.
- Q: How does the recipient receive and open the PDF payslip? (STF-04) → A: The generated PDF is attached to the email sent to the recipient's verified work email. A signed download link or portal-only delivery is not used, so delivery does not depend on the recipient signing in.
- Q: How many automatic delivery attempts are made before a payslip is marked Failed? (FR-036) → A: At most three automatic attempts for one payslip version within 15 minutes of the first attempt, with increasing delay; after that the payslip is Failed and only an authorized resend with reason can send again.
- Q: When a scheduled working day is both approved unpaid leave and recorded Absent, how many daily rates are deducted? (FR-012) → A: One. A scheduled working day is deducted at most once; the approved unpaid-leave record is the basis and the overlapping absence is not deducted again.
- Q: Is the approved salary list an exportable document or only a screen view? (STF-04) → A: Exportable as a PDF for an Approved or Issued run, carrying the same lines, totals, period, approval context, and run version. Excel and CSV salary-list exports are not supported.
- Q: Does approval alone authorize sending payslip emails, or must the run be released first? (FR-031) → A: A separate authorized release is required. Approval freezes the run and permits payslip generation; emails are sent only after an audited release makes the run Issued.

## Authorized Actors and Confidentiality Boundaries

Actor names describe permission sets, not fixed product roles. ROL-01 and ROL-02 remain the authority for creating roles and assigning these permissions. Every action is denied unless explicitly granted, is re-checked when performed, and is limited to the actor's assigned school or organizational scope.

| Actor | Permitted actions | Confidentiality boundary |
|-------|-------------------|--------------------------|
| Salary configurator | Create and change effective-dated salary configurations within granted staff scope; view configuration history | Sees only the staff members in scope and only salary-configuration fields; cannot calculate, approve, generate, or send payslips unless separately granted |
| Payroll preparer | Create a salary run for a pay period, calculate it, resolve calculation errors, submit it for review, and view the resulting salary list within scope | Sees salary detail only for in-scope staff; cannot approve a run they prepared and cannot send payslips unless separately granted |
| Payroll approver | Review, approve, or reject a submitted salary run with recorded context; view the approved list; release an approved run for delivery when granted release permission | Cannot approve a run they prepared; sees only in-scope staff and the minimum data needed to review; approval alone does not release or send, and does not grant delivery or configuration rights |
| Payslip delivery operator | Generate payslips for an approved run, send or resend payslip emails for a released run, and view delivery status and failures within scope | Sees recipient identity, period, delivery status, and failure reason only; cannot view salary amounts unless also granted salary-view permission, cannot release a run without separate release permission, and cannot change an approved calculation |
| Salary viewer | View salary lists and individual salary/payslip detail within an explicitly granted scope; export an approved or issued salary list to PDF | Read-only; no calculation, approval, configuration, generation, or delivery rights without separate grants |
| Payslip recipient | Receive only their own issued payslips through the delivered email, and view or download only their own issued payslips and delivery status where an authenticated surface exists | Cannot view any other staff member's salary, payslip, configuration, or delivery record; cannot change a payslip |
| Auditor / history reviewer | Read-only review of salary configurations, runs, payslips, corrections, delivery attempts, and audit events within an explicitly granted scope, optionally time-bounded | Amounts are shown only when the grant includes salary-read permission; audit access is itself recorded |

**Confidentiality rules applying to every actor**: salary amounts, basic salary values, net pay, payslip files, and delivery records are private. Being permitted to view a staff record, a staff list, or a department does not by itself permit viewing salary. Salary detail is never included in ordinary logs, error messages, notification subjects, unrelated screens, or file names, and denied access does not reveal whether a salary record exists.

## Pay Period and Salary Run Behavior

- A pay period is one school-configured salary month, identified by month and year, and evaluated in the school's configured time zone rather than a user's device time.
- Exactly one salary run may exist per pay period and school scope. A repeated or concurrent request for the same period returns the existing run or a conflict; it never creates a second run for that period.
- A salary run progresses through Draft, Calculated, Submitted for Review, Approved, Issued, and Rejected. Approval is the gate that permits payslip generation and email delivery; rejection returns the run to Draft with a recorded reason.
- Release is a run-level action: an Approved run becomes Issued when an authorized actor releases it, and only then may its payslips be emailed. An Issued run stays frozen, may still generate and send payslips that have not yet been delivered, and can be changed only through a correction case.
- The configuration and calculation in force when a run is approved are frozen into that run. Later configuration changes, staff changes, or calendar changes do not silently alter an approved or issued run.
- Corrections after approval or issue are handled only through the correction workflow described in this specification, producing a new linked version while preserving the prior one.

## Salary Calculation Rules

The resolved calculation is deliberately small: a monthly basic salary, reduced only by absence and approved unpaid leave, with calendar-day proration for partial months.

| Input | Source | Rule |
|-------|--------|------|
| Monthly basic salary | Salary configuration in force on each covered date | One positive PKR amount per staff member, effective-dated; no components, allowances, or discretionary deductions |
| Pay-period calendar days | School pay-period calendar | Used only to prorate a partial period |
| Covered calendar days | Employment period and salary effective dates | Counted per salary segment, including weekends and holidays, within the pay period |
| Prorated basic salary | Basic salary and covered days | Sum of (segment basic × segment covered days ÷ period calendar days), rounded to two decimals |
| Scheduled working days | Approved work calendar (ACD-04) | Denominator for the daily rate; only these days can attract an absence or unpaid-leave deduction |
| Absent days | Authoritative attendance (STF-03) | Scheduled working days recorded as Absent within covered employment |
| Unpaid-leave days | Authoritative approved leave (STF-03) and leave-category paid/unpaid classification | Scheduled working days covered by approved leave whose category is unpaid; a day already counted here is not counted again as absent |
| Daily rate | Basic salary on the affected date ÷ scheduled working days in the pay period | Rounded to two decimals; derived from the calendar, never entered manually |
| Total earnings | Prorated basic salary | The only earning |
| Total deductions | (Absent days + unpaid-leave days) × applicable daily rate | Each day counted once; each deduction is computed at two decimals, then summed |
| Net pay | Total earnings − total deductions | Rounded to two decimals; a negative result blocks submission and approval |

Approved paid leave, pending or rejected leave, weekly holidays, school holidays, and days outside covered employment never reduce pay. Missing attendance or a leave category without a paid/unpaid classification is a blocking flag, not an assumption.

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Configure a staff member's salary (Priority: P1)

An authorized salary configurator records or changes the effective-dated salary configuration for a staff member, sees the full before-and-after history, and cannot let overlapping or retroactive changes rewrite an approved period.

**Why this priority**: STF-02 begins with configuration. Without a trustworthy, effective-dated configuration there is nothing correct to calculate.

**Independent Test**: Create, change, and backdate a configuration for an active staff member, attempt overlapping and invalid values, and verify the current configuration, the preserved history, and the rejection of changes that would rewrite a locked period.

**Acceptance Scenarios**:

1. **Given** an Active staff member with no salary configuration, **When** an authorized configurator records a valid configuration effective from a stated date, **Then** the configuration becomes current from that date and an audit event records the actor, values, and effective date.
2. **Given** an existing configuration, **When** the configurator records a new effective-dated basic salary amount, **Then** the new amount applies from its effective date and the prior amount remains visible in history with its original effective range.
3. **Given** a configuration that already covers a date, **When** the configurator submits a second configuration starting on an overlapping date, **Then** the action is rejected with a clear message and no partial configuration is created.
4. **Given** a zero or negative amount, a missing basic salary, an unsupported currency, or more than two decimal places, **When** the configuration is submitted, **Then** it is rejected with a clear, non-sensitive message and nothing is saved.
5. **Given** an approved or issued salary run for a period, **When** the configurator backdates a change into that period, **Then** the change is rejected and the correction workflow is offered instead.

---

### User Story 2 - Calculate and review a salary run (Priority: P1)

An authorized payroll preparer creates the run for a pay period, calculates each in-scope staff member's salary from the configuration in force, resolves flagged problems, and submits the run. A different authorized approver reviews the calculated list and approves or rejects it.

**Why this priority**: STF-02 requires calculation, and a salary amount must be reviewed before it becomes a confidential payslip or leaves the school by email.

**Independent Test**: Prepare and calculate a run with valid, incomplete, and erroneous staff data, submit it, approve and reject it as different actors, and verify totals, separation of duties, frozen results, and audit evidence.

**Acceptance Scenarios**:

1. **Given** an existing pay period with no run, **When** an authorized preparer creates and calculates the run, **Then** one run is created, each in-scope staff member receives one calculated line, and the list shows earnings, deductions, net pay, and PKR totals.
2. **Given** a calculated run containing a staff member with no effective configuration, a negative net pay, or incomplete attendance for a scheduled working day, **When** the preparer submits it, **Then** submission is blocked and each problem is identified by staff reference and reason without exposing salary amounts to unauthorized users.
3. **Given** a Calculated run, **When** the preparer submits it for review, **Then** its state becomes Submitted for Review and it can no longer be edited by the preparer.
4. **Given** a Submitted run, **When** a different authorized approver approves it, **Then** the state becomes Approved, the approved amounts and input snapshot are frozen, and both the submission and approval are audited.
5. **Given** a Submitted run, **When** an authorized approver rejects it with a reason, **Then** the state becomes Rejected, the run returns to Draft for correction, the reason is visible to the preparer, and no payslip can be generated from it.
6. **Given** a preparer who also holds approval permission, **When** they attempt to approve their own run, **Then** the approval is denied and the run stays Submitted for Review.
7. **Given** two approvers act on the same Submitted run concurrently, **When** both requests complete, **Then** exactly one decision is recorded and the other receives a clear conflict result.

---

### User Story 3 - Issue salary lists and PDF payslips (Priority: P1)

An authorized payroll preparer or viewer reviews the salary list for a period, and an authorized actor generates one PDF payslip per staff member from an approved run. The payslip matches the approved calculation exactly and is stored privately.

**Why this priority**: STF-04 requires salary lists and payslips. The salary list is the reviewable output; the payslip is the document the staff member receives.

**Independent Test**: View the list for a period with permitted and unpermitted actors, generate payslips for an approved run, download and print them, and verify content, totals, versioning, private storage, and that generation is impossible before approval.

**Acceptance Scenarios**:

1. **Given** an Approved run, **When** an authorized user opens the salary list, **Then** it shows the period, one line per included staff member, the applicable basic salary, absence and unpaid-leave deduction detail, net pay, PKR totals, and the run's approval context.
2. **Given** an Approved run and an authorized actor, **When** payslips are generated, **Then** exactly one payslip is produced per included staff member, each containing the school identity, period, staff name and number, designation and department where configured, the basic salary and any proration, each attendance-derived deduction with its day count, total earnings, total deductions, net pay in PKR, document version, generation time, and a confidentiality notice.
3. **Given** a generated payslip, **When** it is opened, printed, or downloaded, **Then** its amounts and totals match the approved run line exactly and the document is retrievable only through an authorized action.
4. **Given** a Draft, Calculated, Submitted, or Rejected run, **When** payslip generation is attempted, **Then** it is denied with a clear explanation and no document is created.
5. **Given** a payslip was already generated for a run and staff member, **When** generation is requested again, **Then** the existing current document is returned and no duplicate current version is created.
6. **Given** a user without salary permission, **When** they open the salary list or a payslip, **Then** access is denied and no amount, staff salary line, or document is disclosed.
7. **Given** an Approved or Issued run and an actor with salary-view permission, **When** they export the salary list, **Then** a PDF is produced with the same lines and totals plus the period, approval context, and run version, and the export is audited.
8. **Given** a Draft, Calculated, Submitted, or Rejected run, **When** an export of the salary list is requested, **Then** it is denied and no file is created.

---

### User Story 4 - Deliver payslips by email and handle failures (Priority: P1)

After an authorized release, an authorized delivery operator sends or resends issued payslips to each staff member's recorded work email, or a recipient receives their own payslip. Every attempt is tracked, retries are bounded, and a failure is surfaced without ever being reported as delivered.

**Why this priority**: STF-04 explicitly requires payslips to be sent by email. Delivery must be reliable and auditable because the document is confidential and time-sensitive.

**Independent Test**: Send a payslip to valid, missing, invalid, and failing addresses; retry a failure; resend a delivered payslip; attempt a duplicate send; and verify recipient boundaries, status history, non-sensitive failure messages, and audit records.

**Acceptance Scenarios**:

1. **Given** an Issued run, a generated payslip, and a verified staff work email, **When** an authorized operator sends it, **Then** the email carries only that staff member's payslip as an attachment, contains no salary amount in its subject, and the attempt is recorded with status and timestamp.
2. **Given** an Issued run, **When** the operator sends payslips for multiple staff members, **Then** each recipient receives only their own payslip and one recipient's failure does not prevent the others from being attempted.
3. **Given** an Approved run that has not been released, **When** a send is attempted, **Then** it is denied with a clear explanation, no email is sent, and the denied attempt is audited.
4. **Given** a staff member with no recorded email or an address that fails format validation, **When** delivery is requested, **Then** that payslip is marked as not deliverable with an actionable reason, no email is sent, and the operator can see the item in a failure list.
5. **Given** a delivery attempt that fails temporarily, **When** the system retries within its bounded retry policy, **Then** each attempt is recorded and a later success stops further retries.
6. **Given** all bounded retries are exhausted, **When** the attempt ends, **Then** the payslip is marked Failed with a non-sensitive reason, remains unchanged and downloadable by authorized users, and an authorized operator can resend it with the resend recorded.
7. **Given** a payslip already has a successful delivery, **When** a duplicate automatic send is triggered, **Then** no second email is sent for that document version; a deliberate resend requires an explicit authorized action and reason and is audited.
8. **Given** a recipient opens their delivered payslip, **When** they access it, **Then** they can reach only their own payslip and delivery status, and their access does not reveal other staff, amounts, or delivery records.

---

### User Story 5 - Correct an approved or issued salary result (Priority: P2)

When an approved or issued salary result is wrong, an authorized actor starts a correction case with a mandatory reason, recalculates through a new version, and preserves the original run, payslip, and delivery evidence. Any already-sent payslip is followed by a corrected document and notice.

**Why this priority**: Salary history must remain defensible, and the constitution forbids silently rewriting financial or payroll history. Correction depends on the earlier flows.

**Independent Test**: Approve and issue a payslip, correct it for a configuration error, verify the new linked version, preserved prior values, required reason, re-approval, corrected delivery, and audit trail; verify unauthorized and reasonless corrections are denied.

**Acceptance Scenarios**:

1. **Given** an Approved or Issued run, **When** an authorized actor starts a correction with a reason, **Then** a correction case is opened and a new run version is created while the prior version remains unchanged.
2. **Given** a corrected run version, **When** it is approved, **Then** a new payslip version supersedes the prior document, the prior document remains retrievable and visibly marked superseded, and the link between them is recorded.
3. **Given** a superseded payslip was previously emailed, **When** the corrected version is issued, **Then** the system records that the earlier email cannot be recalled and a corrected payslip email is sent through the same tracked delivery flow.
4. **Given** a correction is attempted without a reason, by an actor without correction permission, or against a run that is not Approved or Issued, **When** it is submitted, **Then** it is denied, the existing state is preserved, and the denied attempt is audited.
5. **Given** an approved or issued run, **When** any user attempts to edit or delete it directly, **Then** the action is denied and the original values remain intact.

---

### User Story 6 - Review salary, payslip, and delivery history (Priority: P2)

An authorized reviewer reconstructs how a salary amount was produced, approved, issued, delivered, and corrected, using a chronological, read-only history.

**Why this priority**: Confidential financial records need investigable evidence, and STF-02/STF-04 do not explicitly name audit, but the project constitution requires it for payroll.

**Independent Test**: Perform configuration, approval, issuance, delivery, failure, and correction actions, then verify an authorized reviewer can reconstruct current and prior states while unauthorized users cannot.

**Acceptance Scenarios**:

1. **Given** configuration, run, payslip, delivery, and correction events, **When** an authorized reviewer opens history for a staff member or period, **Then** events appear chronologically with actor, permission context, timestamp, action, affected record, prior and new values where applicable, reason where required, and outcome.
2. **Given** an actor outside the granted scope or without salary-read permission, **When** they request salary history, **Then** access is denied without revealing whether records exist.
3. **Given** authorized audit access, **When** the review is completed, **Then** the access itself is recorded and no amounts, recipient addresses, or private content are written to ordinary logs.

### Edge Cases

- **Staff joins or leaves mid-period**: the basic salary is prorated by calendar days, and the line shows the covered days and proration applied; the person is never silently omitted or paid a full month.
- **Employment ends before a future approved period**: the existing approval remains in history; the affected line is flagged for authorized correction, and nothing is deleted.
- **Multiple employment periods in one pay period**: the run identifies the overlap and requires an authorized decision instead of guessing one salary line.
- **Two configurations overlap a date**: the later submission is rejected; there is never ambiguous "current" salary.
- **Configuration changed while a run is in Draft**: recalculation uses the latest effective configuration, and the input snapshot used for the final calculation is visible.
- **Configuration changed after approval**: the approved run does not change; a correction case is required.
- **Negative net pay**: the line is flagged, the run cannot be approved or issued, and no payslip can be generated until the configuration or attendance basis is corrected.
- **Attendance is missing for a scheduled working day**: the line is flagged and submission is blocked; the run never assumes Absent or Present, so pay is neither reduced nor preserved by guesswork.
- **Leave category lacks a paid/unpaid classification**: the line is flagged and the run cannot be submitted until the approved classification exists.
- **Absence or leave falls on a non-working day or outside covered employment**: no deduction is applied; the day is shown as non-chargeable where the line detail is reviewed.
- **An unpaid-leave day is also recorded Absent**: the day is deducted once on the approved-leave basis, and the line detail shows a single chargeable day rather than two deductions.
- **Zero or missing basic salary**: a staff member with no effective configuration, or a zero or negative basic salary, blocks submission and approval.
- **Same staff member included twice**: prevented; one current line per staff member per run version.
- **Two runs for the same period**: prevented, including concurrent creation.
- **Run with 500 staff**: calculation and list display remain usable, and a slow operation shows progress rather than appearing complete.
- **Payslip generation for only some staff**: allowed for authorized operators; the run records which payslips exist and which do not.
- **Salary list export requested for an unapproved run**: denied; the actor sees the clear explanation that only an Approved or Issued list can be exported, and no file is produced.
- **Salary list export requested after a correction**: the export is produced from the stated run version, so an older exported list is never presented as current.
- **Email address missing, invalid, or changed after issue**: delivery is blocked or redirected only through an authorized, audited recipient update; a payslip cannot be sent to an address that is not the verified recorded address.
- **Two staff members share one email address**: each payslip is delivered separately with only its own content, and the operator is warned about the shared address.
- **Email provider outage or rate limiting**: at most three automatic attempts inside 15 minutes with increasing delay, a clear Failed status after exhaustion, and manual resend; never a false Sent status.
- **Email provider accepts but the recipient never receives**: the status reflects provider acceptance, not guaranteed reading; the operator can resend on request, and the delivery record remains the school's evidence of the attempt.
- **Recipient mail service blocks or strips the attachment**: the attempt is still recorded only on provider acceptance, the file remains intact and downloadable by authorized users, and the operator can resend after the recipient reports the problem; a stripped attachment is never reported as the recipient having received the document.
- **Duplicate send request or retry after success**: idempotent for the same document version; no duplicate email unless an authorized resend with reason is recorded.
- **Recipient forwards or loses the email**: the school cannot recall it; the delivery record and correction path remain the authoritative evidence.
- **Correction after the pay period closes**: permitted only through the correction case, with a new version; the original remains in its original period.
- **Correction while a send is in progress**: the send completes or is cancelled consistently; a superseded payslip is never delivered as current.
- **Salary data requested by a user who can view staff but not salary**: denied; no masked amount that could be reverse-engineered is shown.
- **Very large or unusually small amount**: rejected when outside configured numeric bounds; never truncated silently.
- **Time zone boundary at month end**: the period follows the school's time zone, not the operator's device, and the period is stated explicitly on the list and payslip.
- **Payslip PDF fails to generate**: the run and payslip record remain consistent, the failure is visible, no partial or corrupt file is offered, and a retry is possible.

## Requirements *(mandatory)*

### Functional Requirements

#### Salary Configuration

- **FR-001**: The system MUST allow an authorized salary configurator to assign a salary configuration to an Active staff member within their granted scope, effective from a stated date, with all amounts in the school's supported currency (PKR).
- **FR-002**: A salary configuration MUST contain exactly one monthly basic salary amount. Allowances, bonuses, overtime, tax, loans, benefits, advances, and discretionary or manually entered deduction components MUST NOT be supported; the only reductions are the attendance-derived deductions defined in FR-012.
- **FR-003**: The monthly basic salary MUST be a positive amount in PKR with at most two decimal places, within the school's configured numeric bounds, and MUST have an effective start date. A zero, negative, over-precise, or out-of-bounds amount MUST be rejected.
- **FR-004**: Salary configuration changes MUST be effective-dated and MUST preserve the prior configuration, its effective range, the actor, the action time, and the reason for any backdated change in an append-only history.
- **FR-005**: The system MUST prevent two configurations for the same staff member from covering the same date, and MUST prevent more than one current configuration per staff member per date.
- **FR-006**: The system MUST reject a configuration change that would take effect in a pay period whose salary run is Approved or Issued, and MUST direct the actor to the correction workflow instead.
- **FR-007**: A salary configuration MUST NOT be deleted or overwritten. Deactivation or supersession MUST preserve all prior values and their effective ranges.
- **FR-008**: Currency and displayed amounts MUST use the school's configured context and unambiguous PKR formatting; stored values MUST remain locale-independent.

#### Calculation and Pay Periods

- **FR-009**: The system MUST define one school salary month per pay period, evaluate period boundaries in the school's configured time zone, and allow exactly one salary run per pay period and school scope, including when requests are repeated or concurrent.
- **FR-010**: The system MUST calculate a salary run line as total earnings minus total deductions: total earnings is the basic salary applicable to the period after any proration required by FR-013; total deductions is the sum of the absence and unpaid-leave deductions required by FR-012; each deduction is computed at two decimal places, the deductions are summed, and net pay is rounded consistently to two decimal places.
- **FR-011**: The system MUST record the exact inputs used for each calculated line — basic salary and configuration version, pay-period day count, covered days, scheduled working days, daily rate, absent days, unpaid-leave days, each deduction, and net pay — so an authorized reviewer can reproduce the result after later changes.
- **FR-012**: The system MUST reduce pay only for attendance-derived absence: each scheduled working day recorded as Absent, and each scheduled working day covered by an approved leave whose category the school's leave policy classifies as unpaid, MUST reduce pay by one daily rate. Approved paid leave, pending or rejected leave, weekly holidays, and school holidays MUST NOT reduce pay. The daily rate MUST be the basic salary in force on the affected date divided by the number of scheduled working days in that pay period, rounded to two decimal places, and MUST be derived from the approved work calendar rather than entered manually. A scheduled working day MUST be deducted at most once: when an approved unpaid-leave day is also recorded as Absent, the approved leave is the basis and the absence MUST NOT be deducted again.
- **FR-013**: The system MUST prorate the monthly basic salary by calendar days whenever employment or the applicable basic salary covers only part of a pay period: each segment's basic salary is multiplied by the number of covered calendar days in that segment and divided by the total calendar days in the pay period, the segments are added, and the result is rounded to two decimal places. This rule applies to mid-period joiners, mid-period leavers, and mid-period salary changes, and MUST NOT be applied to a period fully covered by one unchanged salary.
- **FR-014**: The system MUST flag a salary line whose net pay is negative, whose staff member has no effective configuration, whose employment does not overlap the period, whose required attendance or approved-leave data is incomplete for any scheduled working day in the covered period, whose leave category lacks a paid or unpaid classification, or whose calculated amount is otherwise invalid. Submission and approval MUST be blocked until each flag is resolved.
- **FR-015**: The system MUST allow recalculation only while a run is Draft or Rejected, and MUST freeze the calculated amounts and input snapshot when the run is approved.
- **FR-016**: Calculation MUST NOT apply tax, statutory contributions, loans, advances, bonuses, overtime, arrears, benefits, gratuity, or bank-transfer processing, and MUST NOT introduce any proration, deduction, or rounding rule beyond those defined in FR-010 through FR-013.

#### Run Review, Approval, and Salary Lists

- **FR-017**: The system MUST allow an authorized payroll preparer to create a salary run for a pay period, calculate it, resolve flagged problems, submit it for review, and view its salary list within scope.
- **FR-018**: The system MUST require a payroll approver different from the preparer to approve or reject a Submitted run. Approval MUST require a fully valid run; rejection MUST require a reason. Approval MUST freeze the run and MUST NOT send or release it: a separate release action by an actor with release permission is required before any payslip email, MUST be audited, and MUST be denied to an actor without that permission.
- **FR-019**: The system MUST forbid self-approval even when one actor holds both preparer and approver permissions, MUST forbid automatic approval, and MUST record the denied attempt.
- **FR-020**: The system MUST allow exactly one decision per Submitted run version and MUST return a clear conflict result to a concurrent or later decision attempt.
- **FR-021**: The system MUST show an authorized viewer a salary list for an Approved or Issued run containing one line per included staff member with the applicable basic salary, proration context where applicable, absent and unpaid-leave day counts, total earnings, total deductions, net pay, and run totals in PKR, and MUST allow an actor with salary-view permission in scope to export that list as a PDF containing the same lines and totals plus the pay period, approval context, run version, and a confidentiality notice. Unapproved salary lists MUST remain limited to the preparer and approver and MUST NOT be exportable.
- **FR-022**: The system MUST restrict salary lists by granted scope and salary permission, and MUST NOT reveal in-scope staff outside the viewer's organizational scope or any amount to an actor without salary permission.
- **FR-023**: The system MUST record which run version produced a displayed salary list, so a later correction cannot make an earlier list appear to be current.

#### Payslip Generation

- **FR-024**: The system MUST generate payslips only from an Approved or Issued run and MUST deny generation for any other state with a clear, non-sensitive explanation.
- **FR-025**: The system MUST generate at most one current payslip per staff member per run version and MUST return the existing current payslip when generation is repeated.
- **FR-026**: Each generated payslip MUST be a PDF containing the school identity, pay period, staff name, staff number, designation, department where configured, the basic salary for the period, proration detail where applicable, each attendance-derived deduction with its category, day count, daily rate or subtotal, total earnings, total deductions, net pay in PKR, document version, generation timestamp, and a confidentiality notice.
- **FR-027**: Each payslip MUST match its approved run line exactly and MUST NOT contain amounts, deductions, or adjustments that are absent from the approved calculation.
- **FR-028**: The system MUST store payslip files in non-public storage and MUST serve them only through an authorized, time-bounded access action that is recorded.
- **FR-029**: The system MUST deliver each payslip to its recipient through the approved email attachment, MUST allow authorized salary actors within scope to view and download payslips, MUST allow a recipient to view or download only their own issued payslips where an authenticated surface exists, and MUST deny access to every other actor.
- **FR-030**: Generated PDFs MUST remain readable and complete when printed on standard paper and MUST present amounts in an unambiguous PKR format with the period and staff identity visible on every page where the summary appears.

#### Email Delivery and Failure Handling

- **FR-031**: The system MUST send each payslip by email only after the run has been released to Issued and the payslip has been generated, MUST deny any send for a run that is only Approved, Draft, Calculated, Submitted, or Rejected, and MUST use the recipient's verified work email recorded on the staff record.
- **FR-032**: The system MUST block delivery with an actionable reason when the recipient email is missing or invalid, when the staff member is not the payslip's owner, or when the payslip is missing, superseded, or not current.
- **FR-033**: The system MUST support sending one payslip and sending a batch for a run, and a failure for one recipient MUST NOT prevent attempts for other recipients.
- **FR-034**: The system MUST send only the recipient's own payslip as a single PDF attachment, MUST NOT place salary amounts in the email subject, MUST keep the email body limited to the recipient identity, pay period, confidentiality notice, and sender contact, and MUST NOT include another staff member's document, a salary list, or an open unauthenticated download link.
- **FR-035**: The system MUST track every delivery attempt with the payslip version, recipient address, actor or automatic trigger, timestamp, status, and non-sensitive failure reason, and MUST NOT report a payslip as delivered until the email service accepts it.
- **FR-036**: The system MUST retry a temporary failure only within a bounded policy of at most three automatic attempts for one payslip version inside a 15-minute window starting at the first attempt, with increasing delay between attempts, MUST stop retrying after success, and MUST mark the payslip Failed when the third attempt fails or the window elapses, after which no further automatic attempt is made.
- **FR-037**: The system MUST allow an authorized delivery operator to resend a failed or previously delivered payslip as an explicit action with a recorded reason, and MUST prevent duplicate automatic sends for the same payslip version.
- **FR-038**: A delivery failure MUST leave the payslip, run, and salary amounts unchanged and MUST NOT prevent authorized retrieval of the payslip.
- **FR-039**: The system MUST show an authorized operator a delivery status list for a run that identifies pending, sent, failed, and not-deliverable payslips with enough non-sensitive detail to act.
- **FR-040**: The system MUST use only the verified address currently recorded for the staff member. A changed address requires an authorized, audited recipient update before any resend; earlier delivery records MUST remain unchanged.
- **FR-041**: When two staff members share an email address, the system MUST send each payslip separately and MUST warn the authorized operator about the shared address without combining the documents.
- **FR-042**: Delivery operations MUST be idempotent per payslip version so that repeated requests, retries after success, or concurrent triggers cannot send duplicate emails.

#### Corrections and History

- **FR-043**: An Approved or Issued run, its approved amounts, and its generated payslips MUST be immutable. A correction MUST be performed through a dedicated correction case that requires an authorized actor and a non-empty reason.
- **FR-044**: A correction MUST create a new linked run version and, where a payslip exists, a new payslip version, while retaining the prior version, its amounts, its document, and its delivery records.
- **FR-045**: The system MUST mark the prior payslip as superseded, MUST show the link between superseded and replacement documents to authorized users, and MUST NOT delete or overwrite the prior document.
- **FR-046**: When a superseded payslip was previously emailed, the system MUST record that the earlier email cannot be recalled and MUST send the corrected payslip through the same tracked delivery flow once the corrected run version is approved and released.
- **FR-047**: The system MUST reject a correction that has no reason, is requested by an actor without correction permission, targets a run that is not Approved or Issued, or attempts to change a period in a way that would create contradictory history.
- **FR-048**: Correction history MUST preserve the reason, actor, time, affected run and payslip versions, prior and new amounts, and approval context for the replacement.
- **FR-049**: Salary configuration history, run history, payslip version history, delivery history, and correction history MUST remain retrievable for the approved retention period and MUST NOT be permanently deleted by ordinary application actions.

#### Authorization, Privacy, Validation, and Audit

- **FR-050**: The system MUST enforce the Authorized Actors and Confidentiality Boundaries for every salary configuration, run, list, payslip, delivery, correction, and history action, server-side at the moment of action, with access denied by default.
- **FR-051**: The system MUST limit every actor to their granted organizational scope and MUST re-evaluate that scope when an action is performed, including long-running sends and downloads.
- **FR-052**: The system MUST prevent a payslip recipient from reaching any other staff member's salary, payslip, configuration, delivery status, or history, including by changing a request reference.
- **FR-053**: The system MUST exclude salary amounts, basic salary values, net pay, recipient addresses, and payslip content from ordinary logs, error messages, notification subjects, and file names, and MUST apply the same restrictions to diagnostics and failure reasons.
- **FR-054**: The system MUST validate required fields, basic-salary amount format and bounds, effective dates, period uniqueness, staff employment state, attendance and leave completeness, run state transitions, approval separation, payslip version state, recipient email format, delivery state, and actor scope before committing any change.
- **FR-055**: A rejected or failed action MUST create no partial salary configuration, run, payslip, version, or delivery record, and MUST return a clear, non-sensitive message that identifies the corrective action.
- **FR-056**: The system MUST perform calculation submission, approval, payslip version creation, and delivery-attempt recording atomically, or leave the prior consistent state unchanged.
- **FR-057**: The system MUST prevent concurrent operations from producing duplicate runs, duplicate current payslips, duplicate approvals, or duplicate sends for one payslip version.
- **FR-058**: The system MUST create an append-only audit event for configuration creation and change, run creation, calculation, submission, approval, rejection, payslip generation and download, send, retry, resend, correction, recipient change, history access, and denied sensitive actions.
- **FR-059**: Each audit event MUST include the actor or automatic trigger, permission context, timestamp, action, affected record and version, before-and-after values where applicable, reason where required, outcome, and a correlation reference, without recording unnecessary private content.
- **FR-060**: Ordinary users, configurators, preparers, approvers, and delivery operators MUST NOT alter or delete audit events or historical salary records. Audit access MUST be restricted and itself audited.
- **FR-061**: Salary and payslip interfaces MUST be keyboard operable, expose meaningful labels and field-error relationships, preserve visible focus, avoid color-only status communication, and remain usable at the project's supported viewport sizes.
- **FR-062**: Salary lists, delivery status, failure reasons, and payslip downloads MUST present status and errors with text, not color alone, and MUST identify the affected period and staff reference without exposing amounts to unauthorized users.
- **FR-063**: Generated payslips SHOULD be readable by assistive technology where the document format supports it, and MUST include a text-based summary rather than an image-only rendering of amounts.

### Key Entities

- **Salary Configuration**: The effective-dated monthly basic salary for one staff member. Key attributes: staff reference, currency, basic salary amount, effective start date, effective end or supersession, created by, and created at.
- **Salary Configuration History Entry**: An immutable record of a basic salary change. Key attributes: affected staff, prior salary, new salary, effective date, actor, action time, reason for backdated change, and outcome.
- **Pay Period**: One school salary month. Key attributes: month, year, start and end dates, school scope, currency context, and locked status.
- **Salary Run**: The calculated salary set for one pay period. Key attributes: period reference, version, state, prepared by, prepared at, submitted at, decided by, decided at, rejection reason, approval context, and input snapshot reference.
- **Salary Run Line**: One staff member's calculated amount in a run version. Key attributes: staff reference, configuration reference, full monthly basic salary, covered calendar days and proration applied, scheduled working days, daily rate, absent days, unpaid-leave days, absence deduction, unpaid-leave deduction, total earnings, total deductions, net pay, flags, and inclusion outcome.
- **Payslip**: The document record for one staff member and run version. Key attributes: staff reference, run and line reference, version, state (current or superseded), generation time, generated by, file reference, and confidentiality classification.
- **Payslip Document Version**: An immutable generated PDF and its content snapshot. Key attributes: version number, period, amounts, school identity snapshot, storage reference, supersession link, and generation metadata.
- **Delivery Attempt**: One email send attempt. Key attributes: payslip version, recipient address, trigger type, actor where applicable, attempt number, timestamp, status, provider acceptance, non-sensitive failure reason, retry eligibility, and resend reason.
- **Correction Case**: The controlled replacement of an approved or issued result. Key attributes: reason, requested by, requested at, affected run and payslip versions, prior and new amounts, approval context, and outcome.
- **Audit Event**: Append-only evidence of a sensitive action or access. Key attributes: actor or trigger, permission context, timestamp, action, affected record and version, before-and-after context, reason where required, outcome, and correlation reference.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: An authorized configurator can create a valid salary configuration for one staff member in under 2 minutes, and at least 95% of trained users complete the task without assistance during acceptance testing.
- **SC-002**: 100% of salary configurations and basic-salary changes preserve prior values, effective ranges, actor, and action time; zero tested changes overwrite configuration history.
- **SC-003**: 100% of overlapping configurations, zero or negative amounts, unsupported currencies, and over-precise amounts are rejected, including concurrent submissions, with zero partial configurations created.
- **SC-004**: A payroll preparer can create and calculate a run for 500 staff members in under 60 seconds, and the salary list becomes usable within 3 seconds of opening.
- **SC-005**: 100% of calculated lines reconcile to their recorded inputs: prorated basic salary, absence and unpaid-leave days at the recorded daily rate, total deductions, and net pay agree within PKR 0.01, and the sum of run lines equals the displayed run totals, for every tested run.
- **SC-006**: 100% of tested runs with a negative net pay, missing configuration, incomplete attendance, or an unclassified leave category are blocked from submission and approval, and zero payslips are generated from an unapproved run.
- **SC-007**: 100% of approvals identify an approver different from the preparer, and zero self-approvals or concurrent double approvals are accepted.
- **SC-008**: An authorized reviewer can open a Submitted run, review the full salary list, and approve or reject it in under 3 minutes, with 100% of rejection decisions carrying a reason.
- **SC-009**: 100% of generated payslips match their approved run line exactly and contain all required document elements; zero tested payslips show amounts absent from the approved calculation.
- **SC-010**: A recipient can locate the pay period and net pay on a generated payslip within 30 seconds, and at least 95% of acceptance-test participants identify both correctly on the first attempt.
- **SC-011**: 95% of payslip emails for a run are accepted by the email service within 5 minutes of sending, and 100% of failures are visible with an actionable reason within 5 minutes of the final attempt.
- **SC-012**: 100% of duplicate send requests and retries after success produce zero additional emails for the same payslip version; 100% of deliberate resends are recorded with a reason.
- **SC-013**: 100% of delivery attempts, including failed and retried attempts, are recorded with status, timestamp, and payslip version, and zero payslips are reported as delivered before email-service acceptance.
- **SC-014**: 100% of tested unauthorized attempts to view another staff member's salary, payslip, configuration, or delivery record are denied, with no amount or existence disclosed.
- **SC-015**: 100% of salary configuration changes, run state changes, payslip generations and downloads, sends, failures, resends, corrections, recipient changes, and denied sensitive actions create the required append-only audit evidence.
- **SC-016**: An authorized reviewer can reconstruct a tested salary case from configuration through delivery and correction, including every prior version, in under 5 minutes.
- **SC-017**: 100% of tested corrections retain the original run version, payslip document, and delivery records, produce a linked replacement version, and require a recorded reason.
- **SC-018**: 100% of critical salary and delivery interfaces pass keyboard-only task completion, programmatic-label and error-association checks, visible-focus checks, and non-color status checks at supported viewport sizes.
- **SC-019**: In a test set of 1,000 staff members and 24 pay periods, 95% of salary-list, payslip-history, and delivery-status views become usable within 3 seconds under normal operating conditions.
- **SC-020**: 100% of tested mid-period joiners, leavers, and salary changes produce the calendar-day prorated basic salary within PKR 0.01, and 100% of tested Absent and approved unpaid-leave days produce the expected daily-rate deduction while approved paid leave, pending or rejected leave, and non-working days produce zero deduction, and a day recorded both Absent and as approved unpaid leave produces exactly one daily-rate deduction.
- **SC-021**: 100% of exported salary-list PDFs are produced only from an Approved or Issued run, match that run version's lines and totals within PKR 0.01, state the period, approval context, and version, and are audited; zero exports are produced for a Draft, Calculated, Submitted, or Rejected run.
- **SC-022**: 100% of send attempts on a run that is Approved but not released are denied with a clear reason and audited, and zero payslip emails are sent before release.

## Assumptions

- **Monthly pay period**: The school runs one salary month at a time, identified by month and year, consistent with the school's configured time zone and calendar.
- **Currency and rounding**: Amounts are in PKR, stored with two decimal places, and displayed unambiguously; rounding is applied consistently to totals and net pay without inventing a currency-conversion feature.
- **Configuration model**: Salary is one monthly basic salary per staff member. There are no earning components, allowances, or discretionary deductions; tax, loans, bonuses, overtime, arrears, benefits, and bank transfers remain excluded.
- **Attendance-driven deductions**: STF-03 remains the owner of attendance and leave. This feature consumes Absent days and approved unpaid leave to reduce pay, and does not record, correct, or approve attendance or leave.
- **Leave classification**: The approved school leave policy classifies each leave category as paid or unpaid. This feature consumes that classification and does not create categories, balances, or accrual rules.
- **Attendance completeness**: Payroll assumes the attendance record for every scheduled working day is complete. Missing attendance blocks the run instead of defaulting to Present or Absent.
- **Daily rate basis**: The daily rate is derived from the basic salary in force on the affected date and the scheduled working days in the pay period. Manual daily-rate entry and a fixed per-day rate table are not supported.
- **Proration basis**: Partial months are prorated by calendar days, including weekends and holidays in the count, because that is the confirmed school rule; working-day proration is not used.
- **Approval is material**: Because a payslip is confidential and financial, an approved run requires a second authorized actor. No self-approval, emergency approval, or automatic release is assumed, and approval never sends email by itself.
- **Release is separate**: Making a run Issued is a distinct authorized action recorded in audit, so a batch of payslip emails cannot leave the school merely because a calculation was approved.
- **One run per period**: A pay period has one authoritative run per school scope; corrections create versions of that run rather than parallel runs for the same period.
- **Email is the approved channel**: STF-04 names email as the delivery channel. The recipient address is the verified work email maintained on the staff record; SMS, WhatsApp, and portal messaging are not part of this feature.
- **Email acceptance is not guaranteed reading**: Provider acceptance is treated as the maximum verifiable delivery evidence; the school cannot confirm the recipient opened or retained the message.
- **Delivered document form**: The payslip PDF travels as an email attachment because STF-04 names email as the channel and does not describe a recipient payslip portal. Delivery therefore depends only on the verified work email, and retrieval by an authenticated recipient is an optional surface outside this feature's delivery guarantee.
- **Payslip retention**: Issued payslips and their versions are retained with the pay period and audit history under the approved school retention policy; no specific retention duration is invented here.
- **Staff identity**: The staff record, staff number, designation, department, employment periods, and work email come from STF-01. This feature consumes those values and does not create or restructure staff records.
- **Recipient access**: A staff member who opens their own payslip or delivery status in the system is already an authenticated user. This feature does not create accounts, reset passwords, or define authentication.
- **Retry ceiling**: Three automatic attempts within 15 minutes is the whole automatic policy. Anything after that is a deliberate, authorized resend, so the school never has an unbounded background sender.
- **Printing**: Payslips are designed for standard paper printing and ordinary screen reading; no specialized payroll stationery, cheque printing, or bank file format is assumed.
- **School identity**: The school name, logo where available, and address printed on a payslip come from the configured school profile; no additional branding or template designer is assumed.

## Dependencies

- **Roles & Permissions (ROL-01, ROL-02, ROL-03)**: Supplies users, configurable roles, permission sets, and organizational scope. This feature consumes those controls and does not create roles, permissions, or users.
- **Staff Records (STF-01)**: Supplies the staff identity, staff number, designation, department, employment periods, active or ended status, and verified work email used by configuration, calculation, payslip content, and delivery. This feature does not duplicate or edit staff records except through an authorized, audited recipient-address update where permitted.
- **School Settings (SET-02, SET-03)**: Supplies school identity, time zone, currency context, and configured interface language for the list, payslip, and email presentation.
- **Salary configuration ownership**: STF-02 owns salary configuration and calculation; this feature is the authoritative owner of salary runs, salary lists, payslips, and payslip delivery records under STF-04.
- **Attendance and Leave (STF-03)**: Provides authoritative Absent attendance, approved leave, and the scheduled working days covered by leave. This feature consumes those records for deductions and never infers, recalculates, or modifies attendance or leave decisions.
- **Leave categories and policy**: The approved school leave policy must classify each leave category as paid or unpaid and provide the category values used by STF-03. This feature does not create or configure leave categories.
- **Working Days and Holidays (ACD-04)**: Provides the approved scheduled working days and holidays needed to derive the daily rate and to identify which absent or leave days are chargeable.
- **Finance Tracking (FIN-01, FIN-03)**: May later consume an approved run total as read-only money-out. This feature does not post to Finance, create finance transactions, or reconcile finance records.
- **Messaging (MSG-02)**: Provides the school's email delivery mechanism and templates where already available. This feature defines the payslip-specific delivery content, status, retry, and failure behavior.

## Exclusions

The following are explicitly out of scope for this feature:

- Income tax, withholding tax, statutory contributions, social security, provident fund, gratuity, or any jurisdiction-specific payroll rule.
- Loans, advances, salary loans, loan balances, loan repayment schedules, or salary advances.
- Bonuses, incentives, commissions, performance pay, festival allowances, arrears, back pay, or one-off discretionary payments.
- Overtime, shift pay, hourly pay, timesheets, piece rates, or working-hour-based calculation.
- Bank transfers, salary disbursement, payment files, cheque printing, IBAN or account-number handling, and any transfer status tracking.
- Leave encashment, leave accrual or balances, attendance bonuses or incentives, and any pay effect from attendance other than the absence and unpaid-leave deductions defined in FR-012.
- Partial-day deductions, late-arrival or early-departure deductions, half-day rules, and attendance-percentage-based pay.
- Benefits administration, reimbursements, expense claims, asset or uniform deductions, and insurance.
- Salary advances against future pay, recoveries, and multi-period installment deductions.
- Financial accounting, general ledger, cost centers, budgeting, journal entries, payroll posting to Finance, or statutory reporting.
- Recruitment, contracts, employment offers, performance reviews, and disciplinary actions.
- Staff record creation, employment lifecycle management, staff history administration, and staff self-service beyond opening one's own issued payslips (STF-01 and TCH-02 own those areas).
- Attendance recording, leave submission, leave approval, and attendance or leave correction (STF-03).
- Role creation, permission assignment, user-account creation, authentication, and account recovery (ROL-01 through ROL-03).
- Bulk salary import, legacy payroll migration, and third-party payroll-system synchronization.
- Salary-list or salary-data export in Excel, CSV, or any spreadsheet or data-file format; only the PDF salary list and individual payslip PDFs defined in FR-021 and FR-026 are produced.
- SMS, WhatsApp, in-app chat, push notification, and printed bulk mailing of payslips.
- Permanent deletion of salary configurations, runs, payslips, versions, delivery records, corrections, or audit history through ordinary application actions.
- Analytics dashboards, salary benchmarking, headcount-cost forecasting, and cross-school comparisons.

## Traceability

| Requirement ID | Source requirement | Coverage |
|----------------|--------------------|----------|
| STF-02 | Salary Configuration & Calculation | User Stories 1, 2, 5, and 6; FR-001 through FR-020 and FR-043 through FR-063; Salary Configuration, Salary Configuration History Entry, Pay Period, Salary Run, Salary Run Line, Correction Case, and Audit Event entities; SC-001 through SC-008, SC-014 through SC-020 |
| STF-04 | Salary lists & Payslips via PDF and send via emails | User Stories 3, 4, 5, and 6; FR-017 and FR-021 through FR-063; Salary Run, Salary Run Line, Payslip, Payslip Document Version, Delivery Attempt, Correction Case, and Audit Event entities; SC-004, SC-008 through SC-019, SC-021, and SC-022 |

### Requirement-to-Actor Mapping

| Actor | STF-02 coverage | STF-04 coverage |
|-------|-----------------|-----------------|
| Salary configurator | Create and maintain effective-dated salary configurations and view their history | No list, payslip, or delivery rights unless separately granted |
| Payroll preparer | Create, calculate, and submit a run; resolve calculation flags | View the salary list; no approval or delivery rights unless separately granted |
| Payroll approver | Review, approve, or reject a submitted run; never approve their own | View the approved list; no delivery or configuration rights unless separately granted |
| Payslip delivery operator | Read the minimum approved-run context needed to deliver | Generate, send, resend, and monitor delivery within scope |
| Salary viewer | Read salary lists and detail within an explicit grant | Read payslips and delivery context within the same grant |
| Payslip recipient | No access to configuration or run administration | Access and download only their own issued payslips and own delivery status |
| Auditor / history reviewer | Read-only review of configurations, runs, and corrections | Read-only review of payslips, delivery attempts, and audit events |

### Requirement-to-Scenario Coverage

| Requirement group | Primary user stories | Primary success criteria |
|-------------------|----------------------|--------------------------|
| Salary configuration (FR-001 to FR-008) | US1, US5, US6 | SC-001, SC-002, SC-003, SC-015, SC-016 |
| Calculation and pay periods (FR-009 to FR-016) | US2, US5 | SC-004, SC-005, SC-006, SC-017, SC-020 |
| Review, approval, and salary lists (FR-017 to FR-023) | US2, US3 | SC-006, SC-007, SC-008, SC-019, SC-021 |
| Payslip generation (FR-024 to FR-030) | US3, US5 | SC-009, SC-010, SC-017 |
| Email delivery and failure handling (FR-031 to FR-042) | US4, US5 | SC-011, SC-012, SC-013, SC-015, SC-022 |
| Corrections and history (FR-043 to FR-049) | US5, US6 | SC-016, SC-017 |
| Authorization, privacy, validation, audit, accessibility (FR-050 to FR-063) | US1 to US6 | SC-014, SC-015, SC-018, SC-019 |

### Constitution Compliance

- **Requirements authority**: All product behavior traces to STF-02 or STF-04. Every other requirement ID appears only as a dependency, a boundary, or an explicit exclusion. Attendance-derived deductions and calendar-day proration are not inferred: they are explicitly resolved in Clarifications and defined in FR-012 and FR-013, and Finance posting, non-email channels, and unsupported payroll rules remain excluded.
- **Least privilege and privacy**: Permission-based actors, scope limits, salary-specific permission, own-payslip boundaries, redaction, and denied-access behavior are explicit in FR-022, FR-031, FR-032, FR-050 through FR-054, and FR-063.
- **Historical integrity and auditability**: Effective-dated configuration, frozen approved runs, immutable payslip versions, supersession, delivery records, and append-only audit evidence are required by FR-004, FR-010, FR-015, FR-028, FR-035, FR-043 through FR-049, and FR-058 through FR-060.
- **Validation and reliability**: Amount, date, uniqueness, state, approval-separation, atomicity, idempotency, and concurrency requirements are defined in FR-005, FR-006, FR-009, FR-014, FR-018 through FR-020, FR-025, FR-036, FR-042, FR-054 through FR-057.
- **Accessibility and context**: FR-030, FR-061 through FR-063, and SC-010 and SC-018 define verifiable document, interface, and PKR/time-zone presentation outcomes.
- **No unsupported scope**: FR-016 and the Exclusions section prevent the specification from adding tax, loans, bonuses, overtime, bank transfers, or other unsupported payroll behavior.
