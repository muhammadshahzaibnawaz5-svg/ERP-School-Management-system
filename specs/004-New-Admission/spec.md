# Feature Specification: New Admission

**Feature Branch**: Not created (no `before_specify` hook configured)

**Created**: 2026-12-03

**Status**: Draft — literal ADM-01 to ADM-06 scope

**Input**: User description: "Create the New Admission feature using only ADM-01 through ADM-05 from Requirements.md. Cover application submission, optional admission tests, optional interviews, printing applications, and recording the responsible user and time. Define prioritized workflows, application states only where necessary to express these requirements, actor permissions, validation, optional-step behavior, printing outcomes, audit history, duplicate and incomplete submission edge cases, assumptions, dependencies, explicit exclusions, traceability, and measurable success criteria. Do not add public applications, document uploads, payments, merit lists, student conversion, or other unsupported capabilities."

## Scope Authority

`Requirements.md` supplies only ADM-01 (Applications submission), ADM-02 (Admission Test, optional), ADM-03 (Interviews if applicable, optional), ADM-04 (Print Application), ADM-05 (Record user & time of application), and ADM-06 (Class & department selection with the class fee shown and printed) for this feature. ADM-06 was added to `Requirements.md` on 2026-12-03 as an owner-approved amendment; ADM-01 to ADM-05 are unchanged.

Submission is restricted to authenticated school staff: guardians, applicants, and the public have no submission path in this feature. This specification defines an internal, staff-operated admission application: an authorized member of school staff captures an application, the system records that submission together with the responsible user and time, optionally records an admission test and optionally records an interview, and an authorized user can print a submitted application. The officer also selects the applicant's class and, where the approved definition provides them, department (for example Science or Arts), and the form shows the fee configured for that class; that amount is displayed and printed with the application but is not calculated, assigned, billed, or charged here. This class, department, and class-fee behavior is traceable to ADM-06 in `Requirements.md`. Nothing else about admission exists in this feature. The application is not evaluated, ranked, accepted, rejected, waitlisted, converted into a student, billed, or published anywhere.

The field inventory of the application, the optional test and interview details, and the printed layout are supplied by approved configuration and document-presentation dependencies. This feature defines the behavior that protects those details — who may act, what must be valid, what is recorded, what may be printed, and what must never change — and does not invent a field list, a screening policy, a numbering scheme, or a print design.

## Clarifications

### Session 2026-12-03

- Q: Who is permitted to create and submit an admission application? → A: Only authenticated school staff with explicit submission permission; there is no guardian-facing or public submission channel.
- Q: What determines whether an admission test or an interview applies to a particular application? → A: A per-application decision by the staff member handling it; no school-wide or class-level configuration determines applicability.
- Q: Which statuses must a recorded application be able to reach after it has been submitted? → A: None beyond `Submitted`; no voided, withdrawn, cancelled, or decided status exists in this feature.
- Q: What must every admission audit record contain at minimum? → A: Actor, action, time, affected application, outcome, plus the evidence that action requires, without full before/after copies of applicant details.
- Q: How should repeated printing of the same submitted application be governed? → A: Any authorized user may print again without a reason, and every print attempt is recorded with actor, time, and outcome.
- Q: Should the admission form capture class and department, show that class's fee, and print it? → A: Yes; the officer selects the class and department from approved options, the selected class's configured fee is shown on the form and printed with the application, and this feature only displays that amount without charging, assigning, or recalculating it.

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Submit an Admission Application (Priority: P1)

An authenticated staff user with explicit application-submission permission records a walk-in applicant's details on the internal admission form, selects the class and department, sees the fee configured for the selected class, and submits everything as one complete admission application, or abandons the incomplete form without creating one.

**Why this priority**: ADM-01 is the whole prerequisite of the feature; without a recorded submission there is no application to test, interview, or print.

**Independent Test**: With the approved form definition available, submit a complete application as an authorized user; then exercise an unauthorized attempt, a form missing required values, an abandoned unsaved form, a double submission, a simulated recording failure, a class change before submission, and a class with no configured fee, and compare the stored applications, the displayed class fee, the submitter feedback, and the recorded evidence.

**Acceptance Scenarios**:

1. **Given** an authorized staff user has entered values that satisfy the approved admission form definition, **When** the user submits, **Then** exactly one admission application is recorded in `Submitted` state and the submitter sees an unambiguous confirmation.
2. **Given** one or more required values are missing, blank after normalization, or invalid under the approved form definition, **When** the user submits, **Then** no application is recorded, every rejected value is identified with accessible corrective feedback, and the entered values remain available for correction.
3. **Given** a user lacks application-submission permission, **When** submission is attempted through any entry point, **Then** it is denied, no application is recorded, and no protected applicant detail or policy detail is disclosed.
4. **Given** a staff user has entered unsaved values and leaves, reloads, or closes the form, **When** the departure is about to discard that work, **Then** the user is warned and can return to the form before the values are lost.
5. **Given** a user abandons an incomplete form without submitting, **When** the work ends, **Then** no application, no partial application, and no success indication exist.
6. **Given** the approved academic options are available and the officer selects a class and a department, **When** the selection changes, **Then** the form shows the fee configured for the currently selected class, keeps that amount read-only, and stores the selected class, department, and displayed fee with the submitted application.
7. **Given** the selected class has no configured fee or the fee configuration cannot be loaded, **When** the form is submitted, **Then** the form states plainly that no class fee is available instead of showing or estimating an amount, and submission is not blocked solely by the missing fee.

---

### User Story 2 - Record the Responsible User and Time (Priority: P1)

For every recorded admission application, an authorized viewer can see which user submitted it and when it was submitted, and that evidence cannot be altered by the user who submitted it or by later activity.

**Why this priority**: ADM-05 applies to every application unconditionally and is the accountability basis for the rest of the module.

**Independent Test**: Submit applications through different authorized users, then inspect each recorded application and its history to confirm the submitter and time are present, consistent with the moment of submission, and unaffected by later optional-step recording, printing, or attempted editing.

**Acceptance Scenarios**:

1. **Given** an application is successfully submitted, **When** an authorized viewer opens it, **Then** the responsible user and the submission time are shown as recorded submission evidence.
2. **Given** an application was submitted, **When** an optional test is later recorded, the application is printed, or the viewer changes, **Then** the original submitting user and submission time remain unchanged and complete.
3. **Given** a caller attempts to supply, override, or backdate the responsible user or submission time, **When** the request is processed, **Then** the authoritative recorded values are used and the supplied values are not trusted.
4. **Given** the recorded submission evidence cannot be written together with the application, **When** submission finishes, **Then** the application is not represented as submitted.

---

### User Story 3 - Print a Submitted Application (Priority: P2)

An authenticated user with explicit print permission can print a recorded admission application, and the printed copy carries the application identity, the applicant details as submitted, the responsible user, the submission time, and any optional outcomes already recorded.

**Why this priority**: ADM-04 gives the school a physical application record, but it depends entirely on a valid submission and adds no new admission decision.

**Independent Test**: Print an application with no optional outcomes, one with a recorded test and interview, and one in an ineligible state; print the same application twice; simulate an unauthorized attempt and a failed print; compare the produced copies, the application state, and the history.

**Acceptance Scenarios**:

1. **Given** a `Submitted` application and a user with print permission, **When** printing is requested, **Then** one copy is produced containing the application as recorded and the user sees that printing succeeded.
2. **Given** no submitted application exists for the identifier — including an unsaved draft that was never recorded — **When** printing is requested, **Then** nothing is printed as an application and the user receives clear, non-sensitive feedback.
3. **Given** the user lacks print permission, **When** printing is attempted, **Then** it is denied and no applicant content is emitted or previewed.
4. **Given** printing fails or the copy cannot be produced, **When** the attempt ends, **Then** the failure is stated plainly, no success is implied, and the recorded application is unchanged.
5. **Given** an application is printed, **When** the copy and the recorded application are compared, **Then** no value, state, or evidence has been altered by printing.
6. **Given** an application was already printed, **When** an authorized user prints it again, **Then** a new copy is produced from the current recorded content, a separate print record is created, and the earlier print records remain intact.

---

### User Story 4 - Record an Optional Admission Test (Priority: P2)

An authenticated user with explicit permission may record an admission test for a submitted application, or may record nothing at all; an application without a test remains a complete, valid application.

**Why this priority**: ADM-02 is explicitly optional and therefore must be expressible as absent without weakening ADM-01.

**Independent Test**: Submit an application and leave the test unrecorded; separately record a test outcome and a corrected test outcome; attempt recording on a non-submitted application, without permission, and with an invalid outcome; verify states, displayed optional status, and history in each case.

**Acceptance Scenarios**:

1. **Given** a `Submitted` application and an authorized user, **When** the user records the approved test details and outcome, **Then** the test is recorded against that application together with the recording user and time, and the application displays it as recorded.
2. **Given** no test is required for a given application, **When** the application is submitted, viewed, or printed, **Then** it remains complete and no test is implied or fabricated.
3. **Given** a recording user wants an unrecorded optional step to be visibly deliberate, **When** they mark the step as not required, **Then** that decision is displayed and recorded with user and time rather than left ambiguous.
4. **Given** the application is not in `Submitted` state, the user lacks permission, or submitted test values violate the approved definition, **When** recording is attempted, **Then** nothing is recorded, the prior state is unchanged, and safe corrective feedback is shown.
5. **Given** a recorded test must be corrected, **When** an authorized user supersedes it with a reason, **Then** the earlier record is preserved and both attempts remain visible in history.

---

### User Story 5 - Record an Optional Interview (Priority: P3)

An authenticated user with explicit permission may record an interview that applies to a submitted application, or may record none; an application without an interview remains a complete, valid application.

**Why this priority**: ADM-03 is the last optional screening step and is meaningful only after an application exists.

**Independent Test**: Repeat the optional-test scenarios for interviews, including an application with an interview and no test, an application with both, an application with neither, a duplicate recording, and a denied attempt.

**Acceptance Scenarios**:

1. **Given** a `Submitted` application and an authorized user, **When** the approved interview details and outcome are recorded, **Then** they are stored against that application with the recording user and time and displayed as recorded.
2. **Given** an interview does not apply, **When** the user marks it not required or leaves it entirely absent, **Then** the application remains complete and no interview is implied.
3. **Given** the application is not `Submitted`, the user lacks permission, or the values are invalid, **When** recording is attempted, **Then** nothing is recorded and safe corrective feedback is shown.
4. **Given** the same optional step is submitted twice for one application because of a double action, refresh, or retry, **When** the requests are processed, **Then** at most one effective record results and the outcome is not duplicated.

### Edge Cases

- The applicant's identity information matches an existing recorded application on the approved duplicate criteria; submission proceeds only after the submitter is shown the potential match and explicitly acknowledges it, and the acknowledgement is recorded.
- The submitter double-clicks submit, refreshes, or retries after an unclear response; exactly one application results, and the retry shows the already-recorded outcome instead of a second application.
- Submission is in progress when the network, the session, or the recording store fails; no partial application, no partial submission evidence, and no success message exist.
- Submission succeeds but the success message is lost; the application and its evidence exist exactly once and are retrievable by the submitter.
- The submitter's permission, session, or active school context changes after the form is opened but before submission; submission is re-evaluated at execution and denied if authority is no longer current.
- The approved admission form definition changes while a form is being filled in; submission is validated against the definition current at submission time and never stores a partially compliant application.
- An optional test or interview is recorded concurrently by two authorized users for the same application; both attempts are distinguishable in history and no record is silently overwritten.
- An optional step is recorded for an application whose submission evidence is incomplete or unreadable; the step is not attached to an unprovable application.
- Printing is requested while an optional outcome is being recorded; the copy reflects one consistent, identifiable moment and never a mixture of states.
- Printing is interrupted after pages are emitted; the user is told the copy may be incomplete, no success is claimed, and the recorded application is unchanged.
- The application list or a single application cannot be loaded; an explicit unavailable state and safe retry are shown, and stale or partial data is never presented as current.
- A print layout configuration or required print presentation dependency is unavailable; printing is reported as unavailable rather than emitting an unapproved or misleading copy.

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: Every admission operation in this feature — submitting an application, viewing an application, recording an optional test, recording an optional interview, printing, and viewing admission history — MUST authenticate the caller, resolve the current active school context, and authorize against that context. Access MUST be denied by default when an explicit grant is absent.
- **FR-002**: Application submission, application viewing, admission-test recording, interview recording, printing, and admission-history viewing MUST be separately assignable capabilities on roles that already exist. No new product role, and no capability beyond these six, may be introduced by this feature.
- **FR-003**: A denied request MUST make no state change and MUST disclose no applicant value, application existence, print output, or authorization rule beyond what the caller may already know.
- **FR-004**: Admission applications MUST be captured only through the internal form operated by authorized school staff. The feature MUST NOT expose any unauthenticated, public, applicant-facing, or self-service entry point, link, or submission channel.
- **FR-005**: The application MUST collect only the fields and required-ness supplied by the approved admission form definition, together with the class and department selection required by FR-031 and the read-only class fee display required by FR-032. This feature MUST NOT define, extend, or infer any other field, MUST NOT accept a free-text class, department, or fee, and MUST NOT accept file attachments, document uploads, or stored document references as part of an application.
- **FR-006**: An application MUST be validated at submission against the current approved form definition, including required presence, normalization, format, length, allowed values, and cross-field rules where those rules exist. Client-side hints MAY assist but MUST NOT replace this validation.
- **FR-007**: A submission that fails validation MUST record nothing, MUST identify each rejected value with accessible feedback associated with its field, MUST preserve the entered values for correction, and MUST NOT present a success state.
- **FR-008**: A submission that passes validation MUST be recorded atomically and exactly once as a `Submitted` application, together with its required submission evidence and its required audit event. If any part cannot be recorded, no application MUST be represented as submitted.
- **FR-009**: Repeated submission of the same confirmed intent — from a double action, refresh, retry, or delayed response — MUST result in at most one recorded application. A repeat MUST NOT create a duplicate application or duplicate submission evidence.
- **FR-010**: Before submission is accepted, the system MUST compare the applicant's identity values against recorded applications using the approved duplicate criteria: a matching official identity number, or a matching combination of applicant name, date of birth, and contact number after normalization. On a potential match the submitter MUST be shown the matched application's identifying summary, warned that a duplicate may be created, and required to acknowledge explicitly before submission continues; the acknowledgement MUST be recorded. The feature MUST NOT silently block, silently merge, or silently overwrite an existing application.
- **FR-011**: Work on an admission form that has not been submitted MUST remain a `Draft`. A `Draft` MUST NOT be treated, listed, or printed as a submitted application, MUST NOT be visible as an application to users without submission or viewing authority, and MUST NOT carry submission evidence.
- **FR-012**: Leaving, reloading, or closing a form that holds unsaved values MUST warn the user before discarding that work, and MUST offer a way to remain on the form. Discarding a draft MUST NOT create an application.
- **FR-013**: A recorded admission application MUST exist only in one of two states in this feature: `Draft` (editable work that is not an application) and `Submitted` (recorded, complete, and eligible for optional-step recording and printing). `Submitted` is final for this feature. This feature MUST NOT introduce evaluation, acceptance, rejection, waitlist, conversion, cancellation, void, withdrawal, or archival states, and MUST NOT allow a submitted application to be removed from the application list.
- **FR-014**: A `Submitted` application's applicant-supplied content MUST NOT be edited, replaced, or deleted through this feature. Only recording an optional test, recording an optional interview, and printing MAY act on a submitted application, and none of them MAY alter its submitted content.
- **FR-015**: On every successful submission the system MUST record the responsible user identity as established by the authenticated session, and the submission time as established by the authoritative system clock. Caller-supplied identity or time wording MUST NOT be trusted, and the recorded values MUST NOT be backdatable or overridable by the submitting user.
- **FR-016**: The responsible user and submission time MUST be visible to an authorized viewer of the application, MUST be present on a printed copy, and MUST remain unchanged by later optional-step recording, corrections, printing, or history activity.
- **FR-017**: An admission test and an interview MUST each be independently optional. Whether a step applies MUST be decided per application by the staff member handling it, and no school-wide, class-level, or session-level configuration MUST determine applicability or make a step required. Submission MUST NOT require either step, and an application with neither MUST remain complete and valid for viewing and printing.
- **FR-018**: The optional step status of an application MUST be expressible as not required, recorded, or superseded without inventing any further application state. Absence of a step MUST be presented as absence, never as an inferred result or a fabricated outcome.
- **FR-019**: Recording an admission test or an interview MUST be permitted only for a `Submitted` application, only by a holder of the matching capability, and only with values accepted by the approved definition for that step. Each record MUST carry the recording user and the recording time.
- **FR-020**: A recorded optional step MUST NOT be silently overwritten or deleted. A correction MUST supersede the prior record while preserving it, and MUST capture the correcting user, the correction time, and a non-blank reason; history MUST show both the prior and the superseding entry. A correction MAY replace a recorded outcome with a not-required decision, or the reverse.
- **FR-021**: Printing MUST be permitted only for a `Submitted` application and only for a holder of the print capability. A `Draft`, a non-existent application, or an unauthorized caller MUST NOT produce a printed application or a preview of its content.
- **FR-022**: A printed application MUST contain the application's identity, the applicant details as they were submitted, the selected class, the selected department where applicable, the class fee recorded at submission or the explicit statement that none was available, the responsible user, the submission time, and each optional outcome already recorded at the time of printing, following the approved print presentation of the active school context.
- **FR-023**: Printing MUST NOT change the application, its submission evidence, or its optional records, and MUST NOT itself constitute a state transition. Printing the same application more than once MUST be allowed, MUST NOT require a reason, and MUST produce a separate print record for each attempt with the actor, time, and outcome. A successful print MUST be reported as a successful print; a failed, partial, or unavailable print MUST be reported plainly with a safe next action and MUST NOT be represented as success.
- **FR-024**: Every successful submission, optional-step record or supersession, and successful print MUST create an append-only audit event containing the available actor identity, the school context, the action, the timestamp, the affected application, and the outcome, together with the submission evidence, duplicate acknowledgement, or correction reason where applicable. Every event MUST be sufficient to investigate the action without storing full before/after copies of applicant details; applicant values are referenced through the application rather than duplicated into history.
- **FR-025**: Validation rejections, duplicate-prompt outcomes, authorization denials, conflicting or repeated submissions including a rejected concurrent optional-step recording, recording failures, print failures, and unavailable-dependency outcomes MUST also be recorded when the protected audit writer is available. Required evidence MUST be consistent with the state change it proves: if it cannot be written, the related operation MUST NOT be treated as successful, and a correlated privacy-safe operational alert MUST identify the evidence failure.
- **FR-026**: Audit events and recorded admission evidence MUST NOT be alterable or deletable through this feature, and admission-history access MUST require its own capability. The feature MUST NOT offer history editing, export, retention configuration, or deletion. For each application view and admission-history read, the system MUST consult the existing audit policy and MUST append one safe read event exactly when that policy requires it; when the policy does not require read auditing, no feature-specific read event is created.
- **FR-027**: Admission history visible through this feature MUST be sufficient to identify, for one application, who submitted it and when, what optional steps were recorded or superseded and by whom and when, on whose authority, and when it was printed — without exposing secrets or unnecessary applicant private data.
- **FR-028**: All views, forms, warnings, duplicate prompts, optional-step controls, print actions, empty states, and failure messages introduced by this feature MUST be keyboard operable, expose meaningful assistive-technology context, preserve visible focus, associate feedback with affected fields, and not rely on color alone.
- **FR-029**: All user-facing text, field labels, messages, dates, times, and names introduced by this feature MUST follow the approved language and presentation conventions of the active context, through the existing externalized resources, without this feature defining a new field list, locale rule, or translated content.
- **FR-030**: The feature MUST present an explicit unavailable or empty state, with a safe retry path, when the approved form definition, the print presentation, an application, or admission history cannot be loaded. It MUST NOT present stale or partial data as current, and MUST NOT fabricate sample applications.
- **FR-031**: The admission form MUST require the officer to select exactly one class for the applicant, and exactly one department where the approved definition provides department options, choosing only from the options supplied by the approved academic configuration. The selected class and department MUST be part of the submitted application and MUST NOT be inferred, defaulted silently, or replaced with a free-text value.
- **FR-032**: When a class is selected, the form MUST display the fee configured for that class in the active session, as held by the existing fee configuration, labeled as the class fee and presented with the approved currency format. The amount MUST be read-only on this form, MUST NOT be editable, recalculated, discounted, assigned, billed, or charged by this feature, and MUST update when the officer changes the class.
- **FR-033**: If the selected class has no configured fee, or the fee configuration cannot be loaded, the form MUST state plainly that no class fee is available and MUST NOT show an estimated, carried-over, or fabricated amount. The same explicit statement MUST appear on the printed copy, and the missing fee alone MUST NOT block submission.
- **FR-034**: The class, department, and class fee shown when the application was submitted MUST be recorded with that application and MUST be reproduced unchanged on every printed copy, so a later fee change for the same class does not alter what an already-submitted application shows.

### Key Entities

- **Admission Form Definition**: A governed dependency supplying the permitted application fields, their required-ness, and their validation rules. Read by this feature; not defined or modified here.
- **Admission Application**: One staff-recorded application in `Draft` or `Submitted` state. It carries an application identity, the applicant and guardian values supplied from the approved definition, its submission evidence, and links to its optional-step records and audit history.
- **Class and Department Selection**: The one class and, where the definition provides it, one department chosen from approved academic options for an application. Both are part of the submitted application and are reproduced on printed copies.
- **Class Fee Display**: The read-only amount configured for the selected class in the active session, shown on the form and recorded with the application as displayed at submission. It is a display of externally owned fee configuration, not a fee record, bill, or payment.
- **Submission Evidence**: The recorded responsible user and authoritative submission time for one application, established at submission and thereafter immutable.
- **Optional Admission Test Record**: The approved test details and outcome for one submitted application, with the recording user and time. Successive records form a preserved supersession chain; absence is a valid, complete outcome.
- **Optional Interview Record**: The approved interview details and outcome for one submitted application, with the recording user and time, following the same supersession and absence rules.
- **Print Record**: Evidence that a submitted application was printed, identifying the actor, the time, the application, and the outcome, without asserting that the physical copy was delivered.
- **Audit Event**: Protected append-only evidence of an admission request, decision, transition, denial, failure, or outcome, containing privacy-minimized context sufficient for accountability.
- **Duplicate Acknowledgement**: The recorded explicit confirmation by a submitter that a potential matching application was shown and that submission continued deliberately. It records who acknowledged and when, and does not merge, link, or modify either application.

### Actor Permissions

- Only authorized internal staff may create and submit an application. The submitting staff user is the responsible user for ADM-05.
- Application viewing, test recording, interview recording, printing, and history viewing are separate grants; holding one never implies another, and a visible control, an earlier authorization result, or a known application identity never grants access.
- The submitting user's authority to submit is re-evaluated at execution time; the submitted content is authoritative only as stored server-side, and caller-supplied permission, identity, state, or time claims are never trusted.
- This feature does not define authentication methods, role names, permission identifiers, role administration, role creation, or cross-school access.

### Validation Rules

- Submission validation is authoritative and server-side, uses the form definition current at submission time, and evaluates required presence, normalization, format, length, allowed values, and permitted cross-field relationships.
- Duplicate comparison uses normalized identity values and the approved criteria; it warns and demands acknowledgement, and never silently blocks, merges, or rewrites.
- Optional-step recording validates that the application is `Submitted`, that the caller holds the matching capability, and that supplied values satisfy the approved definition for that step.
- Print eligibility validates that the application exists in `Submitted` state, that the caller holds the print capability, and that the print presentation is available.
- A rejected request leaves prior state unchanged, produces no partial record, returns a safe actionable message, and is distinguishable from a denial, a conflict, and a system failure.

### Success Criteria *(mandatory)*

### Measurable Outcomes

SC-007 and SC-008 are measured with a written protocol (participants, task script, timing method, observation of optional-step omission, and pass threshold) recorded as acceptance evidence; functional tests alone cannot satisfy them.

- **SC-001**: In acceptance testing, 100% of valid applications submitted by an authorized staff user are recorded exactly once in `Submitted` state with complete submission evidence, and 100% of duplicate-intent submissions produce exactly one application.
- **SC-002**: In validation testing, 100% of submissions missing a required value, or containing a value outside the approved rules, record zero applications, identify every rejected field, preserve entered values for correction, and show no success state.
- **SC-003**: 100% of recorded applications display the responsible user and submission time, and 0% of later optional-step records, corrections, or print actions change those values.
- **SC-004**: In authorization testing, 100% of forbidden view, submission, optional-step, print, and history attempts cause zero state change, zero printed output, and zero protected-detail disclosure, including attempts made through direct entry points.
- **SC-005**: 100% of applications submitted with neither an admission test nor an interview remain complete, viewable, printable, and free of fabricated optional results; conversely, 100% of recorded optional steps appear with their recording user and time.
- **SC-006**: 100% of print attempts either produce a copy that matches the recorded application at that moment — including identity, submitted details, responsible user, submission time, and recorded optional outcomes — or are reported as unsuccessful, with 0% of printing changing application state and 100% of repeated prints producing a distinct print record alongside the earlier ones.
- **SC-007**: At least 90% of representative authorized staff can record and submit a complete application on their first attempt using prepared data, with a median active interaction time of no more than five minutes excluding printing and optional-step entry.
- **SC-008**: At least 90% of representative authorized staff correctly recognize, from the presented optional-step status, whether an application has no test, no interview, or a recorded outcome, and can state what they would do next.
- **SC-009**: In audit verification, 100% of tested submissions, optional-step records and supersessions, prints, denials, validation rejections, duplicate acknowledgements, conflicts, and failures create the required privacy-minimized append-only evidence when the writer is available; 100% of evidence-writer failures prevent a false recorded success and raise one correlated safe alert.
- **SC-010**: In accessibility acceptance testing, 100% of submission, validation-correction, duplicate-warning, optional-step, print, and history journeys can be completed by keyboard with visible focus, meaningful assistive-technology context, associated error feedback, and no meaning conveyed by color alone.
- **SC-011**: Scope review finds zero public or applicant-facing submission channels, document uploads, payment or fee-charging behavior, merit or ranking behavior, acceptance or rejection decisions, student-record conversion, admission numbering, notifications, bulk import, or other excluded capability present in the specified behavior.
- **SC-012**: 100% of submitted applications carry the selected class, the selected department where options exist, and the class fee displayed at submission or the explicit no-fee statement; 100% of printed copies reproduce those same values unchanged, 0% of class-fee displays are editable or create, modify, or charge a fee record, and 100% of class changes before submission refresh the displayed fee to the newly selected class.

## Assumptions

- An application is not evaluated in this feature, so whether a test or interview applies is a per-application judgement by the staff member handling it, recorded as not required, recorded, or superseded. No configuration surface for applicability is added.
- Class and department options are supplied by the approved academic configuration; department options may be absent for a class, in which case no department is required. Where departments exist, a department is required like any other approved field.
- The class fee is read from the existing fee configuration owned by fee setup and is never computed or negotiated here. It is a displayed reference for the applicant, not an assignment, discount, scholarship, bill, or payment, and a missing fee is a display limitation rather than a validation failure.
- The class fee value shown at submission is preserved with the application so the printed copy always matches what the officer and applicant saw, even after later fee changes.
- Approved configuration supplies the internal admission form field inventory, required-ness, and validation rules, including the official identity value used for duplicate detection. Where that configuration does not mark a field required, it is optional and may be blank.
- The responsible user is the authenticated staff user whose session submitted the application, and the submission time is the authoritative system time. Neither is editable through this feature.
- Duplicate handling warns and requires explicit acknowledgement rather than blocking, because `Requirements.md` does not define applicant uniqueness, merging, or an approval authority for overriding a block. A matching application is neither linked nor modified, and the warning exists to prevent accidental double entry.
- A submitted application is not edited or voided in this feature. Attribute corrections to applicant content and removal of an application recorded in error are out of scope until `Requirements.md` defines them; the recorded application and its submission evidence remain visible and accountable in the meantime. Optional test and interview outcomes are corrected through preserved supersession.
- The feature lists and opens recorded applications inside the admission area for authorized staff; broad search, reporting, dashboards, and exports remain owned by other requirements.
- The school serves one active campus context per deployment, so cross-campus admission behavior is outside ADM-01 to ADM-06.
- An application record is retained according to the existing school record-retention policy; this feature neither sets retention nor offers deletion.
- Printing uses the approved print presentation and branding of the school context, which is an external dependency; this feature does not design the printed layout, and it does not track physical delivery, copies of the paper document, or which copy is filed where.
- Staff have the applicant information available at the counter, and applications are entered from it rather than submitted by applicants themselves.
- Applicant private data is treated as private school information under the existing privacy and access rules; views, prints, and history apply the same authorization and minimization rules as the primary form.

## Dependencies

- Existing authentication, active school-context resolution, and authorization decisions for each of the six protected capabilities.
- Approved admission form definition supplying permitted fields, required-ness, normalization, and validation rules, plus the official identity value used for duplicate comparison.
- Approved academic configuration supplying the selectable classes and, where applicable, departments for the active session.
- Existing class fee configuration owned by fee setup, readable for the active session so the form can display the amount for the selected class without creating or changing a fee record.
- Approved print presentation and school branding capability able to render a submitted application consistently and identify a failed or unavailable layout.
- Approved optional-step definitions describing which test and interview details and outcomes may be recorded, without which optional recording cannot be offered.
- Existing protected append-only audit writer, restricted audit reader, and privacy-safe alerting path for recordation and evidence failures.
- Existing record-retention and privacy policies applicable to applicant information.
- Existing language resources, date/time presentation, accessibility conventions, and document lifecycle conventions.

## Explicit Exclusions

- Public, parent-facing, applicant-facing, or self-service application submission; application links; external portals; and unauthenticated capture.
- Document upload, attachment, scanning, storage, verification, or retrieval of B-Form, CNIC, photograph, or any other applicant document.
- Payments, fee calculation, fee assignment, discounts, scholarships, challans, receipts, refunds, and any other financial handling of an application. Reading the configured class fee into the form and its printed copy is the only fee behavior in scope.
- Merit lists, ranking, scoring thresholds, seat allocation, quotas, cut-offs, or comparative evaluation.
- Acceptance, rejection, waitlist, withdrawal, cancellation, and any admission decision or approval workflow.
- Conversion of an applicant into a student record, admission-number generation, class or section placement, guardian record creation, and fee-plan assignment.
- Editing submitted applicant content, application deletion, and application archival or lifecycle beyond `Draft` and `Submitted`.
- Notifications, admission letters, admission slips, ID cards, profile sheets, reports, dashboards, exports, bulk import, and migration of legacy admission data.
- Admission test scheduling, room or invigilator assignment, seat planning, and result publication to any audience.
- Interview scheduling, panel composition, invitations, and outcome communication.
- Role creation, permission definition, authentication changes, general audit administration, audit retention configuration, and audit-event deletion.

## Source-Requirement Traceability

| Source | Source requirement | Covered by | Scope interpretation |
|--------|--------------------|------------|----------------------|
| ADM-01 | Applications submission | User Story 1; FR-001–FR-012, FR-030, FR-031; Admission Application, Admission Form Definition, and Duplicate Acknowledgement entities | Authorized internal staff capture one complete application through the approved form, with authoritative validation, duplicate acknowledgement, exactly-once recording, and no partial draft promoted to an application. No public or self-service channel is inferred. |
| ADM-02 | Admission Test (Optional) | User Story 4; FR-013, FR-017–FR-020; Optional Admission Test Record entity | A test may be recorded for a submitted application or omitted entirely, based on a per-application staff decision; a submitted application is complete without it, and recorded outcomes are preserved and correctable by supersession. |
| ADM-03 | Interviews if applicable (Optional) | User Story 5; FR-013, FR-017–FR-020; Optional Interview Record entity | An interview may be recorded when applicable, or omitted; independence from the optional test and preserved correction are the only behaviors added. |
| ADM-04 | Print Application | User Story 3; FR-021–FR-023, FR-030, FR-034; Print Record entity | A submitted application can be printed with its identity, submitted details, selected class and department, the class fee recorded at submission, responsible user, submission time, and recorded optional outcomes; drafts and unauthorized callers cannot print, repeat printing is allowed without a reason, every print is recorded, and printing changes nothing. |
| ADM-05 | Record user & time of application | User Story 2; FR-015–FR-016, FR-024–FR-027; Submission Evidence and Audit Event entities | The responsible staff user and authoritative submission time are recorded with the submission, are immutable thereafter, appear on views and prints, and are provable from preserved history. |
| ADM-06 | Class & department selection with class fee shown and printed | User Story 1; FR-005, FR-022, FR-031–FR-034; Class and Department Selection and Class Fee Display entities; SC-012 | The officer selects one class, and one department where options exist, from approved academic options; the form displays the read-only fee configured for the selected class in the approved currency format; the class, department, and displayed fee are recorded with the application and reproduced unchanged on every printed copy; a missing fee is stated plainly rather than estimated, and only display of externally owned fee configuration is in scope. |
| Constitution III–V | Least privilege, authorization, and privacy | FR-001–FR-003, Actor Permissions, Explicit Exclusions | Six separately assignable grants on existing roles, execution-time authorization, default denial, and privacy-minimized views and prints without inventing roles or channels. |
| Constitution VI–VII | Auditability and duplicate prevention | FR-008–FR-010, FR-020, FR-024–FR-027; Validation Rules; Edge Cases | Append-only evidence for every submission, optional record, print, denial, and failure; normalized duplicate comparison with explicit acknowledgement; no silent overwrite or deletion. |
| Constitution IX–X | Reliability, accessibility, and localization | FR-008, FR-023, FR-028–FR-030; SC-006, SC-010 | Atomic exactly-once recording without false success, plain print outcomes, keyboard-operable journeys, and externalized text meeting existing language conventions. |

## Constitution Compliance

- **Requirements authority and traceability**: PASS. Every behavior maps to ADM-01 to ADM-06 in `Requirements.md`, including the ADM-06 class, department, and class-fee requirement added on 2026-12-03; all other admission capability is an explicit exclusion or a documented dependency.
- **Module ownership and separation**: PASS. Form definition, print presentation, optional-step definitions, audit, and alerting remain external boundaries; the admission module owns only submission, optional recording, printing, and its history.
- **Least privilege, authorization, and privacy**: PASS. Six separate grants, denial by default, re-evaluation at execution, minimized views and prints, and no public channel.
- **Immutable auditability and historical integrity**: PASS. Submission evidence is written once, optional corrections preserve prior records, prints are evidenced, and nothing is deletable or editable through this feature.
- **Validation, duplicate prevention, and reliability**: PASS. Server-authoritative validation, atomic exactly-once submission, acknowledged duplicate warning, and no partial or false-success outcomes.
- **Test-first verification and interface quality**: PASS for specification readiness. Primary, negative, authorization, duplicate, concurrency, print-failure, history, accessibility, and empty-state journeys have measurable acceptance coverage.
