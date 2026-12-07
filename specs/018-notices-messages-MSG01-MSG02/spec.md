# Feature Specification: Notices and Messages

**Feature Branch**: `main` (no branch-creation hook configured)

**Created**: 2026-12-07

**Status**: Draft

**Input**: User description: "Create the Notices and Messages feature using only MSG-01 and MSG-02 from Requirements.md. Cover notices, PTM messages, message templates, and delivery through WhatsApp, email, or SMS. Define authorized actors, audiences, template use, message creation and delivery outcomes, recipient validation, delivery-status behavior requiring clarification, failure handling, privacy, audit history, duplicate prevention, assumptions, dependencies, exclusions, traceability, and measurable success criteria. Do not select providers, APIs, pricing plans, or unsupported communication features."

**Scope Statement**: This feature lets authorized school staff author notices and parent–teacher meeting (PTM) messages from reusable templates and deliver them to a defined audience over one or more of three channels — email, SMS, and WhatsApp — then see what was sent and what failed. It is the school's text-message authoring and delivery capability, **not** a messaging platform: it does not choose or configure a provider, does not define provider APIs, pricing, or plan limits, does not support two-way chat, attachments, campaigns, or read receipts, and does not own the school records (students, guardians, staff, classes) from which recipients are resolved.

## Clarifications

### Session 2026-12-07

- Q: For MSG-02, what counts as "Delivered" for each channel? → A: Provider acceptance only. A message is recorded as Sent when the configured channel accepts it. Read receipts and handset-delivery confirmation are not tracked, and no status may claim that a recipient read or received the message on their device.
- Q: How should failed channel sends be retried? → A: At most three automatic attempts per recipient and channel within 15 minutes of the first attempt, with increasing delay. After the third failure, or once the 15-minute window closes, the delivery becomes Failed and only an authorized manual retry can send again.
- Q: Where do notices live besides the three delivery channels? → A: On an authenticated in-system notice board for every audience an authenticated user belongs to — guardians, teachers and staff, and students where student accounts exist. The owner confirmed this on 2026-12-07, and the approved MSG-01 amendment is recorded in `Requirements.md`.
- Q: Should recipient consent be required for WhatsApp only, or for email, SMS, and WhatsApp? → A: WhatsApp only, with recorded withdrawals honored for any channel.
- Q: Should a second approval be required for any broad multi-class or large selected-individual message, or only for whole-school guardians and all-staff audiences? → A: Only for whole-school guardians and all-staff audiences; no recipient-count or multi-class threshold applies.

## Authorized Actors and Privacy Boundaries

Actor names describe permission sets, not fixed product roles. ROL-01 and ROL-02 remain the authority for creating roles and assigning these permissions. Every action is denied unless explicitly granted, is re-checked when performed, and is limited to the actor's granted school, campus, class, and organisational scope.

| Actor | Permitted actions | Privacy boundary |
|-------|-------------------|------------------|
| Message author | Create, edit, preview, and discard draft notices and PTM messages within scope; choose a template, audience, channels, and send time | Sees only the recipients and contact coverage needed to build the draft for an audience in scope; cannot approve, schedule, or send unless separately granted |
| Message sender | Submit, schedule, send, cancel, and view delivery status of messages within scope | Cannot send a school-wide or all-staff message without approval; sees recipient contact detail and delivery status only for messages in scope, and sees no unrelated school records |
| Message approver | Review a whole-school or all-staff message, approve or reject it with recorded context | Cannot approve a message they authored; sees the content, audience summary, and channel coverage, not unrelated recipient records |
| Template manager | Create and change message templates, create new versions, activate or deactivate a template | Cannot send messages with a template unless separately granted send permission |
| Notice board reader | View active notices addressed to an audience they belong to, through an authenticated session | Sees only notices for their own audience; cannot view another class's, another guardian's, or another staff member's notices, and cannot see recipient lists or contacts |
| Message history reviewer | Read-only review of templates, message versions, approvals, audience snapshots, delivery attempts, and audit events within an explicitly granted scope, optionally time-bounded | Message content is shown only where the grant includes message-read permission; contact detail is masked unless specifically needed; the review itself is audited |
| Denied user | No messaging action unless a granted permission allows it | A denied action reveals no message, notice, recipient, or contact, and does not disclose whether the record exists |

**Privacy rules applying to every actor**: message body content, template content, recipient names, contact addresses and numbers, consent state, audience membership, and delivery results are private school information. A guardian's contact detail is never shown to another guardian or to a student. Being able to view a class, a student, or a staff record does not by itself permit messaging or viewing another person's contact detail. Message content is never written to ordinary logs, error text, file names, or failure reasons.

## Audiences and Recipient Resolution

- **Whole-school guardians**: every verified guardian link for students enrolled in the current academic session, within the actor's granted school scope.
- **One class**: the verified guardians — and students where student accounts exist — of students actively enrolled in one class and section in the current session.
- **Selected individuals**: named students' verified guardians, named staff members, or named classes within scope. Each selection must resolve through a verified relationship.
- **All staff**: active staff members in the granted school scope.

Recipient resolution is deterministic and is shown as a summary before any send: total audience size, eligible recipients per selected channel, recipients excluded because the guardian link or staff record is not verified, recipients with no usable contact for a channel, and recipients who have withdrawn consent for a channel. A recipient appears at most once per channel for a message unless the template contains student-specific detail, in which case one message is produced per student so no message mixes two children's information.

## Message, Notice, and Template Behaviour

- A **notice** is school communication addressed to an audience, publishable to the notice board and deliverable over selected channels. A **PTM message** is a notice variant that must also carry the meeting date, time, location, class, and teacher.
- A **message template** holds reusable content for one or more channels: a name, a description, the channels it supports, an email subject where email is supported, and a body containing only approved placeholders (for example school name, student name, guardian name, class, section, meeting date, meeting time, meeting location, teacher name). Any placeholder outside the approved set blocks activation and sending.
- A template is versioned. Editing an active template creates a new version; earlier versions remain readable, and every sent message records the exact template version used. Templates are deactivated rather than deleted.
- Message lifecycle: Draft, Pending Approval (whole-school and all-staff messages only), Scheduled, Sending, Completed, Partially Failed, Failed, and Cancelled. Only the transitions listed in the Functional Requirements are allowed.
- Audience membership is snapshotted when sending begins. A student enrolled, a guardian link verified, or a staff member added afterwards does not join an in-progress or completed message; a new message is required.

## Delivery Channels and Status Meaning

- Three channels are supported: **email**, **SMS**, and **WhatsApp**. A channel is selectable only when the school has enabled and configured it. Channel availability, provider selection, provider contracts, pricing, and plan limits are outside this feature; the feature consumes whichever channels are already enabled.
- Each recipient and channel combination is one independent delivery. A message may be sent over one channel or several; each channel is tracked separately, and a failure on one channel does not change the outcome of another.
- Per-delivery statuses are **Pending**, **Sent**, **Failed**, **Not Deliverable**, and **Cancelled**. **Sent means only that the channel accepted the message.** There is no read receipt, no handset-delivery confirmation, and no claim that the recipient saw or received it.
- A message-level result is a summary of its deliveries: Completed when every delivery is Sent or Cancelled, Partially Failed when some succeeded and some failed or were not deliverable, Failed when none succeeded, and never Completed while any delivery is Pending.
- Automatic retry is bounded: at most three attempts per delivery inside 15 minutes of the first attempt, with increasing delay, stopping on success. After exhaustion the delivery is Failed and only an authorized manual retry with a recorded reason can send again.
- WhatsApp delivery is used only where the school has enabled the channel, the recipient has recorded consent, and the content conforms to the school's approved WhatsApp message format. Recorded withdrawals are honored for any channel. Otherwise that recipient is Not Deliverable for the affected channel while other channel delivery for the same message is unaffected.

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Create and send a notice to an audience (Priority: P1)

An authorized message author drafts a notice for a whole-school, class, individual, or staff audience, selects a template and channels, previews it, and an authorized sender sends it immediately or at a stated time. A whole-school or all-staff notice also requires a different authorized approver before it can go out.

**Why this priority**: MSG-01 is the notice itself. Without reliable authoring, audience selection, and send control, no messaging capability exists.

**Independent Test**: Draft a notice for each audience type, preview it per channel, send as an authorized sender, and verify the audience snapshot, lifecycle states, approval gate, and audit evidence.

**Acceptance Scenarios**:

1. **Given** an author with draft permission in a class scope, **When** they compose a notice with a title, body, audience, and at least one enabled channel, **Then** the draft is saved with its author, scope, audience, channels, and content.
2. **Given** a draft notice, **When** the author opens the preview, **Then** the content is shown as it will appear per selected channel together with the audience size and the eligible, excluded, not-deliverable, and consent-withdrawn counts.
3. **Given** a valid class-scope draft and a sender with send permission, **When** the sender sends it, **Then** the audience is snapshotted, one delivery is created per recipient and channel, and the notice progresses through Sending to Completed, Partially Failed, or Failed according to actual results.
4. **Given** a whole-school or all-staff draft, **When** the author attempts to send it without approval, **Then** the send is blocked with a clear reason and the notice is placed in Pending Approval instead.
5. **Given** a Pending Approval whole-school notice, **When** a different authorized approver approves it, **Then** it becomes sendable, and **When** that approver is also the author, **Then** approval is denied and the notice stays pending.
6. **Given** a draft with an unresolved placeholder, an empty audience, no enabled channel, or a body over the channel limit, **When** sending is attempted, **Then** it is rejected, every problem is identified, and nothing is sent.
7. **Given** a notice addressed to an audience outside the actor's granted scope, **When** it is drafted or sent, **Then** the action is denied, no recipient is resolved, and the denied attempt is audited.

---

### User Story 2 - Author and maintain message templates (Priority: P1)

An authorized template manager creates reusable templates for notices and PTM messages, previews them with representative data, and changes them over time without rewriting the content of messages already sent.

**Why this priority**: MSG-01 explicitly names message templates. Templates are what make repeated school communication accurate and consistent.

**Independent Test**: Create, activate, use, edit, and deactivate templates, including invalid placeholders and channel limits, and verify version history and the template version recorded on sent messages.

**Acceptance Scenarios**:

1. **Given** a template manager, **When** they create a template with a name, supported channels, a subject where email is supported, and a body using only approved placeholders, **Then** the template is saved as an inactive draft version and can be previewed with sample values.
2. **Given** a template containing an unknown placeholder, an empty body, or a body exceeding a selected channel's limit, **When** activation is attempted, **Then** activation is refused with a clear reason and the template cannot be used to send.
3. **Given** an active template with a version in use by sent messages, **When** the manager edits it, **Then** a new version is created, the earlier version and the messages referencing it remain unchanged, and only the new version is selectable for future messages.
4. **Given** an active template, **When** the manager deactivates it, **Then** it is no longer selectable for new messages, previously sent messages keep their recorded version, and the template remains readable in history.
5. **Given** a template, **When** deletion is requested, **Then** it is refused and deactivation is offered instead.
6. **Given** two managers editing the same template version concurrently, **When** both save, **Then** exactly one save creates the next version and the other receives a clear conflict result.

---

### User Story 3 - Deliver over email, SMS, or WhatsApp and see what happened (Priority: P1)

An authorized sender delivers a message over one or more enabled channels, then reviews per-recipient and per-channel delivery status. Each recipient and channel is tracked independently, and statuses never overstate what the school knows.

**Why this priority**: MSG-02 is the delivery requirement. A notice that cannot be delivered, or whose outcome is unknown, does not serve the school.

**Independent Test**: Send a message over one, two, and three channels to recipients with valid, missing, invalid, and consent-withdrawn contacts, and verify per-channel records, status meaning, and accurate summaries.

**Acceptance Scenarios**:

1. **Given** a valid message and an enabled email channel, **When** it is sent, **Then** one delivery is recorded per recipient with the channel, attempt count, timestamp, and a status of Sent only after the channel accepts it.
2. **Given** the same message sent over email and SMS, **When** delivery completes, **Then** each channel has its own delivery result per recipient and the message summary reflects both accurately.
3. **Given** a recipient with no usable contact for one selected channel, **When** the message is sent, **Then** that channel delivery is Not Deliverable with an actionable reason while other recipients and channels proceed.
4. **Given** a recipient whose WhatsApp consent is missing or withdrawn, **When** WhatsApp is one of several channels, **Then** the WhatsApp delivery is Not Deliverable and email or SMS delivery for that recipient still occurs.
5. **Given** a delivery the channel accepted, **When** the status is shown, **Then** it reads Sent with the acceptance time and never claims the message was read or received on a device.
6. **Given** a channel that is not enabled for the school, **When** it is selected or a scheduled send reaches it, **Then** it cannot be used, the affected deliveries are resolved as not deliverable with a clear reason, and no other channel is silently substituted.
7. **Given** a message in progress, **When** the sender opens the delivery list, **Then** they can see each recipient's channel status and the message summary without seeing recipients from other messages or unrelated school records.

---

### User Story 4 - Validate recipients before and during sending (Priority: P1)

Before anything leaves the school, the feature resolves the audience to eligible recipients, excludes people without a verified relationship, and reports who cannot be reached on which channel — never messaging an unverified contact.

**Why this priority**: Wrong or unverified recipients turn a school notice into a privacy incident. Validation is a precondition for safe delivery.

**Independent Test**: Build audiences containing verified and unverified guardian links, inactive staff, duplicate contacts, shared phone numbers, and missing or malformed addresses, then verify resolution counts and actual sends.

**Acceptance Scenarios**:

1. **Given** a class audience with verified and unverified guardian links, **When** the audience is resolved, **Then** only verified links are eligible, unverified links are counted as excluded, and no message is sent to an unverified contact.
2. **Given** a recipient with a malformed email address or phone number, **When** the message is sent, **Then** that channel delivery is Not Deliverable with a corrective reason and other recipients are unaffected.
3. **Given** an audience whose eligible recipient count is zero, **When** sending is attempted, **Then** the send is blocked with a clear reason and no delivery record is created.
4. **Given** two guardians sharing one email address or phone number and a template without student-specific detail, **When** the message is sent, **Then** one delivery is produced for that contact and not two.
5. **Given** two students of the same guardian are both in the audience and the template contains the student placeholder, **When** the message is sent, **Then** one message per student is produced so no message shows another child's name.
6. **Given** a recipient who has opted out of a channel, **When** a message is sent, **Then** that channel is skipped for that recipient with a recorded reason and other channels are attempted.

---

### User Story 5 - Schedule and send a PTM message (Priority: P2)

An authorized sender prepares a parent–teacher meeting message for a class with the meeting date, time, location, and teacher, sends or schedules it, and reviews delivery status per recipient.

**Why this priority**: MSG-01 names PTM messages explicitly, and they carry structured meeting detail that a plain notice does not.

**Independent Test**: Create, validate, send, reschedule, and review a PTM message, including missing or conflicting meeting details and a class whose teacher is not assigned.

**Acceptance Scenarios**:

1. **Given** a PTM message draft, **When** the date, time, location, class, or teacher is missing or invalid, **Then** the draft cannot be sent and each missing field is identified.
2. **Given** a complete PTM message for a class, **When** it is sent, **Then** its audience is limited to that class's verified guardians and students, and each delivery records the meeting context it belongs to.
3. **Given** a PTM message already sent, **When** the school changes the meeting time or location, **Then** a new PTM message referencing the earlier one is required, the earlier message and its delivery results remain unchanged, and the correction is audited.
4. **Given** a PTM message whose selected teacher is not assigned to the selected class, **When** sending is attempted, **Then** it is blocked with a clear reason and nothing is sent.
5. **Given** a PTM message sent to 30 recipients, **When** the sender reviews it, **Then** the meeting detail and the count of Sent, Pending, Failed, and Not Deliverable deliveries are visible.

---

### User Story 6 - Read notices on the notice board (Priority: P2)

An authenticated guardian, staff member, or student opens the notice board and sees exactly the notices addressed to an audience they belong to, without seeing anyone else's notices or any recipient information.

**Why this priority**: Notices are school communication; the board makes them retrievable after delivery. It depends on authoring and audience resolution but adds distinct value.

**Independent Test**: Publish notices to different audiences, then open the board as a guardian with one verified child, a guardian with children in two classes, a teacher, a student, and a user outside the audience.

**Acceptance Scenarios**:

1. **Given** published notices for a class and for all guardians, **When** a guardian of a student in that class opens the board, **Then** both notices appear with title, body, and publish time.
2. **Given** a notice for another class and a guardian without a child in that class, **When** that guardian opens the board, **Then** the notice is not shown and no title or excerpt is disclosed.
3. **Given** a guardian with children in two classes, **When** they open the board, **Then** they see notices for both classes and school-wide notices, each once.
4. **Given** a staff-only notice, **When** a guardian or student opens the board, **Then** it is not shown, and **When** a staff member opens the board, **Then** it is shown.
5. **Given** a notice withdrawn by an authorized actor with a reason, **When** any reader opens the board, **Then** it no longer appears, while its record, prior delivery results, and withdrawal remain in history.
6. **Given** an unauthenticated request for the board, **When** it is made, **Then** access is denied and no notice content is returned.

---

### User Story 7 - Review messaging history (Priority: P3)

An authorized history reviewer reconstructs who authored, approved, scheduled, sent, retried, cancelled, or withdrew a message, what audience was snapshotted, and what each delivery attempt returned.

**Why this priority**: Messaging can affect the whole school, so evidence must exist for disputes and corrections, but it is less urgent than safe sending.

**Independent Test**: Perform authoring, approval, scheduling, send, retry, cancel, and withdrawal actions, then verify the chronological record for authorized reviewers and denial for everyone else.

**Acceptance Scenarios**:

1. **Given** message activity across templates, approval, sending, retry, and withdrawal, **When** an authorized reviewer opens history for a message, **Then** events appear chronologically with actor, action, timestamp, affected version, outcome, and reason where required.
2. **Given** an actor without message-read permission, **When** they request message history, **Then** access is denied without revealing whether the message exists.
3. **Given** an authorized review, **When** it is completed, **Then** the review itself is recorded and no message body, contact detail, or recipient list is written to ordinary logs.

### Edge Cases

- **Audience roster changes while a send is in progress**: the snapshot taken when sending began is authoritative; later enrolments, guardian verifications, or staff changes do not join the message, and a new message is needed.
- **A student changes class during the current session**: they belong to the current class as recorded for audience resolution, and are not duplicated across the old and new class.
- **A guardian link is unverified or pending**: the guardian is excluded and counted, never messaged, and no contact detail is exposed to the author.
- **A student has no guardian link at all**: the student contributes no recipient; the audience summary reports the gap instead of silently shrinking.
- **Two guardians of one student share a contact**: one delivery per contact per channel unless student-specific placeholders require separate messages.
- **One guardian has two children in the audience, template uses `student_name`**: one message per student, each naming only that student.
- **Template contains a placeholder the audience cannot resolve** (for example a class placeholder on a selected-individuals audience): the send is blocked with the unresolved field identified; the system never outputs a raw placeholder or blanks it silently.
- **Message body exceeds an SMS or WhatsApp length boundary**: the send is blocked before any attempt and the counted length is shown per channel; messages are never truncated without the author seeing the result.
- **A selected channel is disabled mid-scheduling**: at send time the affected deliveries are Not Deliverable with a clear reason, other channels proceed, and no automatic substitution occurs.
- **WhatsApp consent is withdrawn after the message was created but before sending**: only that recipient's WhatsApp delivery is skipped; the other channels still send.
- **A recipient reports not receiving an accepted message**: the record shows Sent (channel acceptance) and an authorized resend is possible; the school never claims the message was read.
- **Duplicate send requests, double clicks, or concurrent send triggers**: one delivery per recipient and channel; the second request returns the existing message.
- **Two senders send the same notice at the same moment**: one message is created per explicit send, duplicates are prevented only when the same send request is repeated; two deliberate sends produce a duplicate warning before the second proceeds.
- **Scheduled message time falls in daylight-saving or time-zone change**: the school's configured time zone governs; the scheduled time is shown with its zone, and the message is sent once.
- **Scheduled message becomes obsolete because the PTM date changed**: the author can cancel it before sending begins; an already-sent message is never unsent.
- **Approver rejects a message**: it returns to Draft with the reason visible to the author, and no delivery is created.
- **Approver leaves the school or loses permission while a message is pending**: the message stays Pending Approval and requires another authorized approver; it is never auto-approved.
- **Channel outage for an extended period**: automatic retries exhaust, deliveries become Failed, the summary states the failure, and manual retry is possible after recovery.
- **Partial success across many recipients**: the message becomes Partially Failed, each recipient's status remains individually accurate, and successful deliveries are not repeated.
- **Cancellation during sending**: remaining Pending deliveries become Cancelled, already-accepted deliveries stay Sent, and the summary states that accepted messages cannot be recalled.
- **Notice withdrawn after delivery**: it disappears from the board but the delivered record remains; the school cannot recall an accepted message and does not claim to have done so.
- **A notice audience includes a user who no longer has an authenticated account**: board visibility follows the current account; delivery already recorded is unchanged.
- **Very large audience (for example 2,000 guardians)**: the preview shows counts before sending, progress is visible while sending, and the screen does not appear complete while deliveries are still Pending.
- **A recipient contact changes after the snapshot**: the snapshot holds the contact used for that message; a corrected contact applies to a new message and never rewrites the earlier delivery record.
- **Channel accepts the message but later reports a permanent invalid address**: the delivery stays Sent as acceptance evidence, the contact can be marked unusable for future sends through an authorized action, and the correction is audited.
- **Message content contains a guardian's or student's private detail in free text**: allowed as school communication, but never written to logs, failure reasons, or file names, and visible only to actors with message-read permission.
- **Board reader belongs to an audience through a child whose link is verified later**: the notice becomes visible after verification only if they are part of that notice's snapshotted audience; otherwise it applies to future notices.
- **Same title and audience submitted twice by the same author**: a duplicate warning requires explicit confirmation before the second message is created.
- **No enabled channel exists at all**: authoring and board publication remain possible where granted, but sending is blocked with a clear reason and no delivery record is created.

## Requirements *(mandatory)*

### Functional Requirements

#### Actors, Scope, and Approval

- **FR-001**: The system MUST enforce the Authorized Actors and Privacy Boundaries table for every template, message, audience, delivery, and history action, server-side at the moment of the action, with access denied by default.
- **FR-002**: The system MUST limit every actor to their granted school, campus, class, and organisational scope and MUST re-evaluate that scope when an action is performed, including during an in-progress send.
- **FR-003**: The system MUST allow an authorized message author to create, edit, preview, and discard a draft notice or PTM message within scope, including choosing an approved template, an audience, one or more enabled channels, and an immediate or scheduled send time.
- **FR-004**: The system MUST allow an authorized message sender to submit, schedule, send, cancel, and view delivery status for messages within scope, and MUST deny sending when the sender lacks that permission.
- **FR-005**: A message addressed to whole-school guardians or all staff MUST require approval by an authorized approver different from its author before it can be sent. Class, selected-individual, multi-class, and single-person audiences MUST NOT require a second actor or a recipient-count threshold. Approval MUST be recorded with actor, timestamp, and outcome, and rejection MUST require a reason and return the message to Draft without creating any delivery.
- **FR-006**: The system MUST forbid self-approval even when one actor holds author and approver permissions, MUST forbid automatic or emergency approval, and MUST record the denied attempt.
- **FR-007**: The system MUST allow a notice board reader to view only notices addressed to an audience they belong to and MUST deny every other notice, including its title and excerpt.
- **FR-008**: The system MUST allow a history reviewer with the required grant to read messaging history in scope and MUST mask contact detail unless the grant specifically permits message-read access.
- **FR-009**: A denied request MUST reveal no message, notice, recipient, contact, or audience, and MUST NOT disclose whether the record exists.

#### Message Templates

- **FR-010**: The system MUST allow an authorized template manager to create and maintain a message template with a name, an optional description, one or more supported channels, an email subject where email is supported, and a body.
- **FR-011**: A template body MUST use only approved placeholders from a fixed set that the school can populate from authoritative records; an unknown, unsupported, or malformed placeholder MUST block activation and sending.
- **FR-012**: The system MUST block template activation when the body is empty, a required email subject is missing, a placeholder is unresolved for a supported channel, or the body exceeds the configured limit of a supported channel, and MUST state each reason.
- **FR-013**: The system MUST provide a preview of a template with representative audience values before activation and before a message is sent.
- **FR-014**: Template changes MUST create a new version and MUST preserve every prior version, its content, its activation state, the actor, and the change time. A sent message MUST record the exact template version used, and later template changes MUST NOT alter sent or in-progress message content.
- **FR-015**: Templates MUST NOT be deleted. Deactivation MUST remove a template from selection for new messages while keeping it readable in history and keeping the content of messages already sent.
- **FR-016**: The system MUST resolve concurrent edits to the same template version so exactly one save produces the next version and the other returns a clear conflict.
- **FR-017**: Only an active template version MAY be used for a new message; using a deactivated template MUST be denied with a clear reason.

#### Notice and Message Creation

- **FR-018**: The system MUST allow authoring of two message kinds: a notice, and a PTM message that additionally requires meeting date, time, location, class, and teacher.
- **FR-019**: A message MUST record its title, body, template version where a template is used, audience, selected channels, send timing, author, scope, and creation time.
- **FR-020**: The system MUST validate a message before sending for a non-empty title and body, a resolved audience, at least one enabled channel, resolved placeholders, channel-specific length limits, required PTM fields, and a valid future send time where scheduled.
- **FR-021**: The system MUST show, before sending, an audience summary with the total audience size and, per selected channel, the eligible, unverified-excluded, no-contact, invalid-contact, and consent-withdrawn recipient counts.
- **FR-022**: The system MUST snapshot the audience and its contact values when sending begins, and MUST NOT add or remove recipients afterwards. Later roster or contact changes apply only to new messages.
- **FR-023**: For a scheduled message, the send time MUST be evaluated in the school's configured time zone, the message MUST be sent once at or after that time, and editing MUST be allowed only until sending begins.
- **FR-024**: A message MUST follow only these transitions: Draft to Pending Approval, Scheduled, Sending, or Cancelled; Pending Approval to Scheduled, Sending, Draft (rejection), or Cancelled; Scheduled to Sending or Cancelled; Sending to Completed, Partially Failed, or Failed; and no other transition.
- **FR-025**: The system MUST allow cancellation only before sending begins for the whole message, or during sending for deliveries not yet accepted. Accepted deliveries MUST remain Sent, and the system MUST state that an accepted message cannot be recalled.
- **FR-026**: Messages authored in this feature MUST be text-only. Attachments and documents produced by other modules MUST NOT be added here; delivering a payslip or other generated document belongs to the owning module.
- **FR-027**: The system MUST show each message's kind, title, audience summary, channels, author, approval context where applicable, scheduled or actual send time, lifecycle state, and delivery summary.

#### PTM Messages

- **FR-028**: A PTM message MUST contain a meeting date, a start time, a location, a class, and a teacher, each validated for format, required presence, and consistency with the current academic session.
- **FR-029**: The audience of a PTM message MUST be limited to the verified guardians of the selected class, plus students of that class where student accounts exist. A whole-school, all-staff, or unrelated-individual audience MUST NOT be used for a PTM message.
- **FR-030**: A PTM message MUST block sending when the selected teacher is not assigned to the selected class, the class is not active in the current session, the meeting date or time is invalid, or the location is empty.
- **FR-031**: A sent PTM message MUST show the meeting detail alongside per-recipient and aggregate delivery status, using the same status meanings as any other message.
- **FR-032**: A change to a sent PTM message's date, time, location, teacher, or audience MUST require a new PTM message that references the earlier one; the earlier message and its delivery results MUST remain unchanged, and the correction MUST be audited.

#### Audience and Recipient Validation

- **FR-033**: The system MUST support the audiences defined in Audiences and Recipient Resolution: whole-school guardians, one class, selected individuals, and all staff, each resolved from authoritative school records in the actor's scope.
- **FR-034**: Every recipient MUST resolve through a verified relationship to the audience — a verified guardian link to an actively enrolled student, an active enrolment for a student account, or an active staff record. Unverified or pending links MUST be excluded and counted, never messaged.
- **FR-035**: A recipient MUST have a contact usable for the selected channel, validated for presence and format before any attempt. A missing or malformed contact MUST produce a Not Deliverable result with an actionable reason and MUST NOT block other recipients or channels.
- **FR-036**: Channel consent MUST be honoured: a recipient without recorded WhatsApp consent, or who has withdrawn consent for any channel, MUST be skipped on that channel with a recorded reason while other channels and recipients proceed. Email and SMS do not require recorded opt-in under this feature.
- **FR-037**: A recipient MUST appear at most once per channel for one message. When two audience members share a contact and the template contains no student-specific placeholder, exactly one delivery MUST be produced for that contact; when the template contains student-specific placeholders, one message per student MUST be produced so no message mixes two students' details.
- **FR-038**: An audience that resolves to zero eligible recipients MUST block sending with a clear reason and MUST create no delivery record.
- **FR-039**: An actor MUST NOT address an audience outside their granted scope, and MUST NOT resolve recipients outside it. Such a request MUST be denied and audited.
- **FR-040**: The audience summary MUST be accurate at the moment of sending, and any difference between the previewed count and the snapshotted count MUST be shown rather than hidden.

#### Delivery, Channels, and Status

- **FR-041**: The system MUST send only after validation passes and, where FR-005 requires it, after approval. A Draft, Pending Approval, Scheduled, Cancelled, or rejected message MUST NOT be sent.
- **FR-042**: The system MUST create one delivery per recipient and selected channel and attempt each independently, so one recipient's or channel's failure does not prevent other attempts.
- **FR-043**: The system MUST allow only email, SMS, and WhatsApp channels and MUST allow selecting or using a channel only when the school has enabled and configured it. When an enabled channel becomes unavailable at send time, its deliveries MUST resolve as not deliverable with a clear reason, and no other channel may be substituted automatically.
- **FR-044**: The system MUST record for every delivery: message reference and version, recipient reference, channel, contact used, attempt count, last attempt time, status, and a non-sensitive failure reason.
- **FR-045**: The system MUST treat a delivery as Sent only when the channel accepts the message, MUST record the acceptance time, and MUST NOT record or display any read receipt, handset-delivery confirmation, or claim that the recipient opened the message.
- **FR-046**: Per-delivery statuses MUST be Pending, Sent, Failed, Not Deliverable, or Cancelled, and MUST be shown with text labels rather than color alone.
- **FR-047**: The system MUST derive the message-level result from its deliveries: Completed only when every delivery is Sent or Cancelled, Partially Failed when at least one delivery succeeded and at least one Failed or was Not Deliverable, Failed when no delivery succeeded, and never Completed while any delivery is Pending.
- **FR-048**: The system MUST allow sending one message over multiple channels and MUST keep each channel's result independent, including for the same recipient.
- **FR-049**: The system MUST show an authorized sender the delivery list for a message with per-recipient channel status and an accurate summary of Sent, Pending, Failed, Not Deliverable, and Cancelled counts, limited to the actor's scope.
- **FR-050**: The system MUST keep message content and recipient contact detail out of ordinary logs, error messages, file names, and notification text, and MUST express failure reasons without exposing private content.

#### Failure Handling and Retry

- **FR-051**: The system MUST make at most three automatic attempts in total for one delivery, all within 15 minutes of the first attempt, with increasing delay between attempts, and MUST stop retrying as soon as an attempt succeeds.
- **FR-052**: When the third attempt fails or the 15-minute window elapses, the system MUST mark the delivery Failed with a non-sensitive reason and MUST make no further automatic attempt for that delivery.
- **FR-053**: The system MUST NOT automatically retry a failure that is permanent, such as an invalid contact or a withdrawn consent, and MUST show it as Not Deliverable with the corrective action.
- **FR-054**: The system MUST allow an authorized sender to retry a Failed or Not Deliverable delivery, or resend a Sent one, only as an explicit action with a recorded reason, after the contact or channel condition is corrected, and MUST record the new attempt without altering earlier attempts.
- **FR-055**: A delivery failure MUST leave the message, its content, its audience snapshot, other deliveries, and all history intact and retrievable.
- **FR-056**: The system MUST show a channel outage or repeated failure as an actionable condition in the delivery list, MUST NOT present a failed send as successful, and MUST continue attempting unaffected recipients and channels.

#### Duplicate Prevention and Idempotency

- **FR-057**: The system MUST make sending idempotent per message, audience snapshot, channel, and recipient, so a repeated or concurrent send request produces exactly one delivery per recipient and channel and returns the existing result.
- **FR-058**: The system MUST send no additional message automatically after a delivery has succeeded, and MUST prevent a manual retry from producing a second send for a delivery that is already Sent unless it is the explicit, reasoned resend defined in FR-054.
- **FR-059**: The system MUST resolve each audience member once per channel under the deduplication rule in FR-037 and MUST NOT create duplicate recipient entries when a student is selected twice or belongs to more than one selected class.
- **FR-060**: A scheduled message MUST fire exactly once, including when more than one scheduling process is active or the send is triggered again near its scheduled time.
- **FR-061**: The system MUST warn and require explicit confirmation when the same author submits a message with the same title, audience, channels, and send time as an existing unsent message, and MUST record the confirmed duplicate separately rather than merging or silently discarding it.

#### Notice Board

- **FR-062**: The system MUST show an authenticated reader a notice board containing active notices whose snapshotted audience includes them, newest first, with title, body, audience label, and publish time.
- **FR-063**: A guardian MUST see only school-wide guardian notices and notices for classes containing their verified children; a student MUST see only school-wide student notices and notices for their own class; a staff member MUST see only school-wide staff notices and all-staff notices. A reader who belongs to no matching audience MUST see an empty board, not another audience's notices.
- **FR-064**: The notice board MUST be served only to an authenticated user, MUST NOT be reachable by an unauthenticated public link, and MUST NOT display recipient lists, contact details, or delivery results.
- **FR-065**: Withdrawing a notice MUST require an authorized actor and a reason, MUST remove it from every reader's board, and MUST retain the notice, its audience snapshot, its delivery results, and the withdrawal as history. Withdrawal MUST NOT be presented as recalling messages already accepted by a channel.
- **FR-066**: The notice board MUST state each notice's publish time in the school's configured time zone and present the board with text-based status and complete keyboard operation.

#### Privacy, Audit, Validation, and Accessibility

- **FR-067**: The system MUST re-check permission and scope for every template change, approval, send, cancel, retry, resend, withdrawal, and history access, and MUST audit denied sensitive attempts without disclosing protected content.
- **FR-068**: The system MUST keep guardian and staff contact detail, message content, template content, consent state, and delivery results private, MUST show contact detail only to actors who need it to send or fix delivery, and MUST never expose one guardian's detail to another guardian or to a student.
- **FR-069**: The system MUST create an append-only audit event for template creation, version change, activation and deactivation, message creation, approval and rejection, scheduling, send start, each delivery attempt, retry, resend, cancellation, withdrawal, audience resolution, history access, and every denied sensitive action.
- **FR-070**: Each audit event MUST record the actor or automatic trigger, permission context, timestamp, action, affected message or template and version, audience summary where applicable, before-and-after context where applicable, reason where required, outcome, and a correlation reference, without recording message body content or contact detail.
- **FR-071**: No ordinary user, author, sender, approver, template manager, or history reviewer MAY alter or delete audit events, sent messages, delivery records, or template versions.
- **FR-072**: The system MUST validate required fields, message kind, title and body presence, template activation state, placeholder resolution, audience eligibility and scope, contact presence and format, consent, channel enablement, channel length limits, PTM meeting fields, send time, approval separation, lifecycle transition, and duplicate conditions before committing any change.
- **FR-073**: A rejected or failed action MUST create no partial message, audience snapshot, template version, or delivery record, and MUST return a clear, non-sensitive message naming the corrective action.
- **FR-074**: The system MUST commit audience snapshot creation, message state change, and delivery record creation atomically, or leave the previous consistent state unchanged.
- **FR-075**: Messaging and board interfaces MUST be keyboard operable, expose meaningful labels and field-error relationships, preserve visible focus, avoid color-only status, and remain usable at the project's supported viewport sizes.
- **FR-076**: User-facing message and board text, dates, and times MUST be externalised so additional authorised languages can be configured without changing domain logic, and MUST use the school's configured language, time zone, and Pakistani school terminology where applicable.
- **FR-077**: Sending to a large audience MUST show visible progress and accurate Pending counts, and MUST NOT present the message as complete while deliveries remain Pending.

### Key Entities

- **Message Template**: A reusable message definition. Key attributes: name, description, supported channels, email subject where applicable, body, activation state, current version reference, created by, and created at.
- **Template Version**: An immutable snapshot of template content. Key attributes: template reference, version number, channels, subject, body, placeholders used, actor, change time, and activation state at that version.
- **Message**: One authored school communication. Key attributes: kind (notice or PTM message), title, body, template version where used, audience definition, selected channels, lifecycle state, author, scope, scheduled or actual send time, approval context, audience snapshot, delivery summary, and creation time.
- **Audience Snapshot**: The resolved recipient set frozen when sending begins. Key attributes: audience definition, resolved recipients, excluded unverified links, per-channel deliverability counts, resolution time, and a link to the roster version used.
- **PTM Detail**: Structured meeting information attached to a PTM message. Key attributes: meeting date, start time, location, class, teacher, correction link to a prior PTM message where applicable, and change reason.
- **Recipient**: One addressee of a message. Key attributes: name, role context (guardian, student, staff), relationship reference, contact per channel availability, and consent state. Contact detail is sensitive and minimally disclosed.
- **Delivery Record**: The per-recipient, per-channel outcome of a message. Key attributes: message and version, recipient reference, channel, contact used, status, attempt count, first and last attempt time, acceptance time, non-sensitive failure reason, retry eligibility, and resend reason.
- **Delivery Attempt**: One send attempt inside a delivery record. Key attributes: attempt number, channel, timestamp, trigger type, actor where applicable, result, and non-sensitive failure reason.
- **Consent Record**: A recipient's recorded channel permission. Key attributes: recipient reference, channel, consent state, source, recorded time, withdrawal time, and actor.
- **Approval Decision**: The review outcome for a whole-school or all-staff message. Key attributes: message reference, approver, decision, reason where rejected, and decision time.
- **Audit Event**: Append-only evidence of a sensitive action or access. Key attributes: actor or trigger, permission context, timestamp, action, affected record and version, audience summary where applicable, before-and-after context, reason where required, outcome, and correlation reference.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: An authorized author can compose and preview a valid class notice from an active template in under 3 minutes, and at least 95% of trained users complete the task without assistance during acceptance testing.
- **SC-002**: 100% of message previews shown before sending include the audience size and per-channel eligible, excluded, no-contact, invalid-contact, and consent-withdrawn counts.
- **SC-003**: 100% of tested audiences containing unverified guardian links, pending links, inactive staff, or missing relationships exclude those people, and zero messages are sent to an unverified contact.
- **SC-004**: 100% of tested messages with an unresolved placeholder, empty audience, no enabled channel, over-limit body, missing PTM field, or invalid schedule time are blocked before sending with zero delivery records created.
- **SC-005**: An authorized sender can send a notice to 1,000 recipients and see accurate progress while sending, and 95% of deliveries reach a final status (Sent, Failed, or Not Deliverable) within 5 minutes of send start under normal channel availability.
- **SC-006**: 100% of tested repeated send requests, double submissions, concurrent triggers, and scheduled firings produce exactly one delivery per recipient and channel, with zero duplicate messages.
- **SC-007**: 100% of failed deliveries are visible with a non-sensitive, actionable reason within 5 minutes of their final attempt, and zero failed deliveries are reported as successful.
- **SC-008**: 100% of automatic retries stay within three attempts and 15 minutes per delivery, zero retries occur after success, and 100% of manual retries and resends record a reason.
- **SC-009**: 100% of displayed Sent statuses correspond to channel acceptance, and zero statuses claim a read receipt, handset delivery, or guaranteed recipient reading.
- **SC-010**: 100% of tested partial failures leave successful deliveries intact, and the message-level summary matches the underlying delivery counts exactly.
- **SC-011**: 100% of PTM messages require and display a valid meeting date, time, location, class, and assigned teacher, and zero PTM messages are sent to audiences outside the selected class.
- **SC-012**: 100% of template edits preserve the prior version and its content, and 100% of sent messages reference the exact template version used; zero sent messages change when a template is edited.
- **SC-013**: 100% of tested attempts to draft, send, or resolve recipients outside an actor's scope are denied, and zero recipients outside scope are resolved or messaged.
- **SC-014**: 100% of tested attempts by a guardian, student, or staff member to view a notice outside their audience, or by an unauthenticated user to reach the board, are denied with no title, excerpt, or existence disclosed.
- **SC-015**: 100% of template, approval, send, retry, resend, cancel, withdrawal, and denied sensitive actions create the required append-only audit evidence, and an authorized reviewer can reconstruct one tested message from authoring through delivery in under 5 minutes.
- **SC-016**: 100% of whole-school and all-staff messages require an approver different from the author, with zero self-approvals and zero sends before approval.
- **SC-017**: 100% of messages cancelled before sending begin produce zero deliveries, and 100% of cancellations during sending leave already-accepted deliveries unchanged and accurately labelled.
- **SC-018**: 100% of withdrawn notices disappear from every reader's board while remaining retrievable in history with the withdrawal reason.
- **SC-019**: 100% of critical messaging and board interfaces pass keyboard-only task completion, programmatic-label and error-association checks, visible-focus checks, and non-color status checks at the supported viewport sizes.
- **SC-020**: With 2,000 recipients per message and 12 months of retained notices, 95% of delivery-status, message-list, and notice-board views become usable within 3 seconds under normal operating conditions.
- **SC-021**: 100% of tested deduplication cases produce the expected outcome: one delivery per shared contact without student-specific placeholders, and one message per student with student-specific placeholders, with zero cross-child disclosure.
- **SC-022**: At least 90% of acceptance-test guardians can find their most recent class notice on the board within 30 seconds without assistance.

## Assumptions

- **Status meaning (owner decision)**: "Sent" means the channel accepted the message. Read receipts and handset-delivery confirmation are not assumed to exist, so the school's evidence is acceptance plus its own delivery record.
- **Retry policy (owner decision)**: Three automatic attempts inside 15 minutes is the whole automatic policy. Anything later is a deliberate, authorized, reasoned retry, so no unbounded background sender exists.
- **In-system notice board (owner decision)**: Notices are visible to authenticated guardians, staff, and students where student accounts exist, scoped to their own audience. This extends the literal text of MSG-01 and is recorded as an owner-approved inline amendment to `Requirements.md`, following the ADM-06 precedent.
- **Channel enablement is external**: Email, SMS, and WhatsApp are used only through channels the school has already enabled and configured. Provider selection, contracts, credentials, APIs, pricing, and plan limits belong to deployment configuration and are not chosen or described by this feature.
- **WhatsApp conditions**: WhatsApp is used only where the school has enabled it, each recipient has recorded consent, and content follows the school's approved WhatsApp message format. Email and SMS do not require a recorded opt-in under this feature, but any recorded withdrawal for a channel is honored. Enabling WhatsApp Business, obtaining provider approval, and template pre-approval are operational dependencies, not product behaviour defined here.
- **Text-only content**: Messages authored here are plain text with approved placeholders. Attachments, images, documents, and generated files are not part of this feature.
- **Authoritative rosters**: Guardian links, student enrolment, class and section membership, staff records, assigned teachers, and contact values come from the owning modules. This feature consumes them and does not create or correct them, except that an authorized contact correction made through the owning module applies to future messages.
- **Audience snapshot**: Audience membership freezes when sending begins, so a notice is reproducible even after enrolments or staff change.
- **No quiet hours or throttling policy**: The school has no approved sending-hours or rate policy captured in `Requirements.md`, so none is invented; the only timing rules are the stated send time, bounded retry, and the school time zone.
- **Approval scope**: A second authorized approver is required only for whole-school and all-staff audiences, where one mistake reaches the entire school. Class, selected-individual, multi-class, and PTM messages use the sender's granted permission alone; no recipient-count threshold adds approval.
- **Language**: English is the base interface language; all message and board text is externalised so additional authorised languages can be configured, consistent with SET-03.
- **Time zone**: All send times, publish times, and delivery timestamps are evaluated and displayed in the school's configured time zone rather than a device time.
- **Retention**: Templates, messages, audience snapshots, delivery records, withdrawals, and audit events are retained under the approved school retention policy; no specific duration is invented here.
- **Recipient accounts**: Guardians, staff, and students who open the notice board are already authenticated users. This feature does not create accounts, verify identities, reset passwords, or define authentication.
- **Scale**: A single message may address up to several thousand recipients in one school scope, and the school sends in ordinary school-hour bursts rather than continuous high-volume campaigns.
- **One school scope**: The feature serves one school with its campuses and classes; cross-school messaging and multi-tenant consolidation are not assumed.

## Dependencies

- **Roles & Permissions (ROL-01, ROL-02, ROL-03)**: Supplies users, configurable roles, messaging permissions, and organisational scope. This feature consumes those controls and does not create roles, permissions, or users.
- **New Admission and Student records (ADM-01, STU-01)**: Supply student identity, class and section enrolment, and student accounts used for class and student audiences and for the notice board. This feature does not create or edit student records.
- **Guardian links**: Verified guardian-to-student relationships and guardian contact values are required for every guardian audience. An unverified link is excluded; this feature does not verify or repair links.
- **Staff Records (STF-01)**: Supplies active staff identity and work contact values for all-staff audiences and staff board visibility.
- **Academic Structure and Teacher Assignment (ACD-02, ACD-03)**: Supply active classes, sections, academic session, and the teacher assigned to each class, needed for class audiences and PTM validation.
- **School Settings (SET-02, SET-03)**: Supply school identity, time zone, configured language, school name used in placeholders, and the configured channel enablement and channel length limits.
- **Channel configuration and consent**: The school must have enabled at least one of email, SMS, or WhatsApp, and WhatsApp requires recorded recipient consent. This feature delivers through those channels but does not select, contract, or configure providers.
- **Template placeholder sources**: Approved placeholders must be resolvable from authoritative records; a placeholder without a source is not offered for use.
- **Message authoring by other modules**: Fee reminders (FEE-09), event communications (EVT), payslip email (STF-04), and dashboard notifications (DSH-02) may later request delivery through this feature. This feature defines the messaging service and its outcomes; it does not define those modules' content, triggers, or audiences.

## Exclusions

The following are explicitly out of scope for this feature:

- Selecting, contracting, configuring, or naming an email, SMS, or WhatsApp provider; provider APIs, credentials, sender identities, phone-number provisioning, sandbox setup, pricing plans, per-message cost estimation, and plan limits.
- WhatsApp Business onboarding, business verification, provider approval, opt-in campaigns, and channel-specific template pre-approval processes.
- Two-way messaging: replies, inbound messages, inboxes, conversations, auto-replies, chatbots, and delivery of responses back to the school.
- Marketing campaigns, bulk promotional sends, drip or recurring sequences, A/B testing, audience segmentation analytics, and message personalisation beyond approved placeholders.
- Attachments, images, documents, PDFs, spreadsheets, voice notes, video, and any non-text content.
- Read receipts, handset-delivery confirmation, open tracking, link tracking, and engagement reporting.
- Push notifications, in-app chat, dashboard or portal notification widgets, and any DSH-02 pending-work alert behaviour.
- Public or unauthenticated notice pages, web links to notices, social-media publishing, and website syndication.
- Fee reminders (FEE-09), event communications (EVT), payslip email (STF-04), and any other module's message content, triggers, templates, or audiences.
- Creating, editing, verifying, merging, or deleting guardian links, student records, staff records, class membership, teacher assignment, or contact values; contact-verification services and phone-number or email lookup.
- Bulk contact import, contact de-duplication across families, and any address-book or CRM capability.
- Translating message content, per-recipient language selection, and multilingual template authoring beyond the school's configured language.
- Message analytics, engagement dashboards, sentiment analysis, delivery benchmarking, and cross-school comparison.
- Notification preference management and per-user channel preference screens; only recorded channel withdrawals supplied by the owning consent/settings source are honored.
- Recurring schedules, automated reminders to non-responders, RSVP collection, and PTM attendance tracking.
- Approval chains beyond the single second-actor approval for whole-school and all-staff messages, and any delegation, expiry, or escalation workflow.
- Message, notice, delivery-record, template-version, or audit-event deletion, and message or delivery export in any file format.
- SMS or WhatsApp character-segmentation logic, cost calculation, and provider failover between vendors.

## Traceability

| Requirement ID | Source requirement | Coverage |
|----------------|--------------------|----------|
| MSG-01 | Notices & PTM messages / message templates | User Stories 1, 2, 4, 5, and 6; FR-001 through FR-020, FR-026 through FR-040, FR-061 through FR-077; Message Template, Template Version, Message, Audience Snapshot, PTM Detail, Recipient, Approval Decision, and Audit Event entities; SC-001 through SC-004, SC-006, SC-011 through SC-018, SC-021, and SC-022 |
| MSG-02 | Message delivery via WhatsApp, email or SMS | User Stories 1, 3, 4, 5, and 7; FR-021 through FR-025 and FR-041 through FR-077; Message, Audience Snapshot, Recipient, Delivery Record, Delivery Attempt, Consent Record, and Audit Event entities; SC-002, SC-005, SC-007 through SC-010, SC-013 through SC-017, SC-019, and SC-020 |

**Owner decision trace**: The in-system notice board for guardians, staff, and students (US6, FR-062 through FR-066, SC-014, SC-018, SC-022) was confirmed by the product owner on 2026-12-07 and is recorded in the owner-approved MSG-01 amendment in `Requirements.md`. Scheduling and delivery-outcome semantics are recorded in the same amendment. Notification preference management remains explicitly out of scope because MSG-01 and MSG-02 do not authorize preference management.

### Requirement-to-Actor Mapping

| Actor | MSG-01 coverage | MSG-02 coverage |
|-------|-----------------|-----------------|
| Message author | Draft notices, PTM messages, template selection, audience and channel choice | No send or status rights without separate grants |
| Message sender | Send, schedule, cancel, and review messages within scope | Send over enabled channels, view per-channel delivery status, retry and resend with reason |
| Message approver | Approve or reject whole-school and all-staff messages; never their own | No delivery rights unless separately granted |
| Template manager | Create, version, activate, and deactivate templates | No delivery rights unless separately granted |
| Notice board reader | View only active notices for their own audience | No access to recipient lists, contacts, or delivery results |
| Message history reviewer | Read-only review of templates and messages within grant | Read-only review of audience snapshots and delivery attempts, masked contacts |

### Requirement-to-Scenario Coverage

| Requirement group | Primary user stories | Primary success criteria |
|-------------------|----------------------|--------------------------|
| Actors, scope, and approval (FR-001 to FR-009) | US1, US6, US7 | SC-013, SC-014, SC-016, SC-019 |
| Message templates (FR-010 to FR-017) | US2 | SC-003, SC-012 |
| Notice and message creation (FR-018 to FR-027) | US1, US5 | SC-001, SC-004, SC-017 |
| PTM messages (FR-028 to FR-032) | US5 | SC-011, SC-021 |
| Audience and recipient validation (FR-033 to FR-040) | US4, US5 | SC-002, SC-003, SC-021 |
| Delivery, channels, and status (FR-041 to FR-050) | US3 | SC-005, SC-009, SC-010, SC-020 |
| Failure handling and retry (FR-051 to FR-056) | US3, US7 | SC-007, SC-008, SC-010 |
| Duplicate prevention (FR-057 to FR-061) | US1, US3 | SC-006, SC-008 |
| Notice board (FR-062 to FR-066) | US6 | SC-014, SC-018, SC-019, SC-022 |
| Privacy, audit, validation, accessibility (FR-067 to FR-077) | US1 to US7 | SC-013, SC-014, SC-015, SC-019, SC-020 |

### Constitution Compliance

- **Requirements authority**: All product behaviour traces to MSG-01 or MSG-02. Every other requirement ID appears only as a dependency or an explicit exclusion. The owner decisions on 2026-12-07 (status meaning, retry policy, notice board, scheduling, and delivery outcomes) are recorded as approved amendments in `Requirements.md` rather than silently broadening scope.
- **Least privilege and privacy**: Permission-based actors, scope limits, own-audience board visibility, approval for whole-school audiences, masked contact detail, and denied-access behaviour are explicit in FR-001 through FR-009, FR-034 through FR-039, FR-063, FR-064, and FR-068.
- **Historical integrity and auditability**: Versioned templates, frozen audience snapshots, immutable sent messages, retained delivery attempts, non-recallable sends stated plainly, and append-only audit evidence are required by FR-014, FR-022, FR-025, FR-032, FR-044, FR-055, FR-065, and FR-069 through FR-071.
- **Validation and reliability**: Field, placeholder, audience, consent, channel, approval, transition, idempotency, atomicity, and concurrency requirements are defined in FR-020, FR-023, FR-024, FR-034 through FR-040, FR-057 through FR-061, and FR-072 through FR-074.
- **No unsupported scope**: FR-026 and the Exclusions section prevent provider selection, pricing, attachments, chat, campaigns, read receipts, public notice pages, and other unsupported communication behaviour from entering the feature.
- **Accessibility and context**: FR-046, FR-066, FR-075, and FR-076 with SC-019 define verifiable interface, non-color status, time-zone, and localisation outcomes.
