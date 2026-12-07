# Feature Specification: Fee Reminders

**Feature Branch**: `014-fee-reminders`

**Created**: 2026-12-07

**Status**: Draft

**Input**: User description: "Create the Fee Reminders feature using only FEE-09 from Requirements.md. Cover reminders for students whose fees remain unpaid or are approaching the payment date. Define authorized actors, recipient identification, due and approaching-due behavior, timing requiring clarification, duplicate-reminder prevention, delivery or display expectations only where supported, failure handling, reminder history, privacy, assumptions, dependencies, exclusions, traceability, and measurable success criteria."

## Clarifications

### Session 2026-12-07

- Q: What timing policy should apply to approaching-due and overdue fee reminders? (FR-010) → A: Send 7 calendar days before the due date, again on the due date, then weekly while overdue, stopping after 3 overdue reminders or when the fee is settled, voided, or suppressed. All times use the school time zone and one consolidated reminder per student per cycle.
- Q: Who should receive fee reminders? → A: The student receives in-system notification reminders in the student portal; verified guardians receive external fee reminders through the supported SMS, email, and WhatsApp channels, deduplicated by normalized contact.
- Q: When a guardian has multiple enabled channels, how should reminders be delivered? → A: Use one preferred verified channel per guardian, with fallback to another enabled channel only if delivery fails; at most one successful external message per guardian per reminder.
- Q: Should authorized staff be able to send a manual fee reminder at any time? → A: Staff may manually send to any currently eligible student. The manual reminder is audited and counts toward the same duplicate and cap rules as an automatic reminder.
- Q: What retry policy should apply when a reminder channel fails temporarily? → A: Retry up to 3 times in addition to the initial attempt, with increasing delays on the current channel, then fall back to the next enabled channel; if all enabled channels and retries are exhausted, mark the reminder failed and require authorized staff to resend. Permanent failures are not retried.
- Q: Should a partial payment or a changed due date reset the 3-overdue-reminder limit? → A: A partial payment does not reset the limit. Only a new due date or a new fee obligation starts a new overdue sequence.

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Identify students with unpaid or approaching-due fees (Priority: P1)

A fee administrator, accountant, or authorized finance viewer opens the fee reminder worklist, filters by class, academic session, due state, and reminder status, and sees every student whose fees are unpaid or approaching the payment date, with the outstanding amount, due date, current due state, and whether a reminder is scheduled, sent, failed, or suppressed.

**Why this priority**: The worklist is the operational source of truth for FEE-09. Without it, staff cannot know which students need a reminder or whether one was already sent.

**Independent Test**: Create students with unpaid, partially paid, paid, approaching-due, due-today, overdue, voided, and missing-due-date fees; verify the worklist includes exactly the eligible students, shows correct amounts and due states, excludes settled and voided obligations, and applies class and session scope.

**Acceptance Scenarios**:

1. **Given** a student has an outstanding non-voided fee due in the future, **When** the worklist is viewed, **Then** the student appears with the outstanding amount, due date, and approaching or not-yet-approaching state as of the school's current date.
2. **Given** a student has fully paid or has only voided charges, **When** the worklist is viewed, **Then** the student is not shown as owing a current fee.
3. **Given** a student has multiple outstanding fee items, **When** the worklist is viewed, **Then** the student appears once with the total outstanding amount and the earliest relevant due date, and the individual items are available in detail.
4. **Given** a user lacks permission to view school-wide fee data, **When** the worklist is requested, **Then** access is denied and no student, amount, or due date is disclosed.
5. **Given** a student's fee changes after the worklist is loaded, **When** the worklist is refreshed, **Then** the amount, due state, and next reminder status reflect the current data and no stale amount is shown as current.

---

### User Story 2 - Send approaching-due reminders to verified recipients (Priority: P1)

The system identifies students whose unpaid fees are approaching the payment date and sends one reminder per student, per reminder cycle, to the student's portal and to each eligible verified guardian through the guardian's preferred external channel, with fallback only if that channel fails. The reminder states the student, the outstanding amount, the due date, and that payment is approaching, without exposing any other student's information.

**Why this priority**: Approaching-due reminders are the core value of FEE-09: they give families time to pay before the due date.

**Independent Test**: Prepare students with approaching-due, paid, partially paid, voided, and missing-due-date fees; verify exactly the eligible students receive one reminder per cycle per recipient, with one successful external message per guardian and no duplicate on fallback, the content is correct, no duplicate is created on repeated runs, and settled students receive nothing.

**Acceptance Scenarios**:

1. **Given** an outstanding fee is within the approved approaching-due window, **When** the reminder cycle runs, **Then** one reminder is generated for the student and delivered or displayed to each eligible recipient.
2. **Given** a student paid the outstanding amount before the scheduled send, **When** the cycle runs, **Then** no approaching-due reminder is sent and the pending reminder is cancelled with a recorded reason.
3. **Given** the same reminder cycle runs twice or two staff trigger it concurrently, **When** the cycle is processed, **Then** the student receives at most one reminder per recipient, fallback attempts do not create a second reminder, at most one external message succeeds per guardian, and the repeated request returns the existing result or a clear conflict.
4. **Given** a student has no eligible verified external recipient, **When** the cycle runs, **Then** no external message is sent, the worklist shows that no deliverable external recipient exists, and the condition is recorded.
5. **Given** a fee has no due date, **When** the cycle runs, **Then** no approaching-due reminder is guessed or sent and the missing due date is surfaced as a data issue.
6. **Given** an authorized staff member manually sends a reminder to a currently eligible student, **When** the action completes, **Then** the reminder is audited, uses the same duplicate rules, and counts toward the applicable duplicate and overdue cap rules.

---

### User Story 3 - Send overdue reminders and stop when the fee is settled (Priority: P2)

After the payment date passes, the system continues to remind the student's eligible recipients at the approved cadence while the fee remains unpaid. Reminders stop when the obligation is settled, voided, or suppressed with a recorded reason, and the history preserves every reminder that was sent.

**Why this priority**: Overdue follow-up is the second half of FEE-09 and must not become spam or continue after the debt is cleared.

**Independent Test**: Take an unpaid fee past its due date, run the overdue cycles, record a partial payment and then a full payment, and verify the cadence, amount updates, that the partial payment does not reset the 3-reminder cap, the stop condition, and the history.

**Acceptance Scenarios**:

1. **Given** an unpaid fee is past its due date, **When** the approved overdue cadence is reached, **Then** an overdue reminder is generated with the current outstanding amount and the original due date.
2. **Given** a partial payment is recorded, **When** the next overdue reminder is generated, **Then** it shows the remaining amount, does not repeat the pre-payment amount as current, and does not reset the 3-overdue-reminder count.
3. **Given** the fee is fully settled or voided, **When** the next cycle runs, **Then** no further reminder is sent and the stop reason is recorded.
4. **Given** an authorized staff member suppresses reminders for a student with a recorded reason, **When** the next cycle runs, **Then** no reminder is sent and the suppression is visible in history.
5. **Given** a student has both approaching-due and overdue items, **When** a reminder is generated, **Then** the reminder is classified by the most urgent due state and lists the outstanding items without double-counting.

---

### User Story 4 - Review reminder history and delivery outcomes (Priority: P2)

An authorized staff member views an append-only reminder history for a student, class, date range, reminder type, channel, and status. The history shows what was scheduled, what was sent, what was delivered where the channel confirms it, what failed and why, and who or what triggered it.

**Why this priority**: Staff need evidence to answer parent questions, investigate failures, and prove that reminders were not duplicated or silently dropped.

**Independent Test**: Generate successful, failed, cancelled, suppressed, and retried reminders; verify every event appears once with recipient, channel, status, timestamps, amount snapshot, due date, and failure reason, and that no event can be edited or deleted.

**Acceptance Scenarios**:

1. **Given** reminders were scheduled, sent, delivered, failed, cancelled, and suppressed, **When** the history is viewed, **Then** each event appears with its status, recipient, channel, amount snapshot, due date, and timestamp.
2. **Given** a delivery failed, **When** the history is viewed, **Then** the failure reason and retry outcome are shown and the reminder is never presented as delivered.
3. **Given** a reminder was sent and the fee was later paid, **When** the history is viewed, **Then** the original reminder remains visible with its original amount snapshot and the later settlement is not rewritten into it.
4. **Given** a user lacks permission to view reminder history, **When** the history is requested, **Then** access is denied and no recipient contact or fee amount is disclosed.
5. **Given** a staff member filters history by class, date range, type, channel, or status, **When** the filter is applied, **Then** only matching events are shown and totals reconcile to the unfiltered history.

---

### User Story 5 - Recipient views only their own reminder (Priority: P3)

A student receives an in-system notification in the student portal, and a verified guardian receives an external reminder through an enabled channel. Each recipient sees only that student's reminder information; the student portal presentation is owned by STU-03. The reminder is informational and does not collect payment, generate a challan, or expose another student's data.

**Why this priority**: Recipient-facing visibility completes the reminder loop, but the portal presentation is owned by STU-03 and is secondary to correct generation and delivery.

**Independent Test**: Sign in as a student with own reminders and receive external reminders as a guardian; also test another student's reminders, a failed delivery, and no reminders. Verify only own data is visible, amounts and due dates are correct, and no payment action is offered.

**Acceptance Scenarios**:

1. **Given** a student and guardian are eligible for a reminder, **When** the reminder is delivered, **Then** the student sees the in-system portal notification and each consenting guardian receives the external reminder, with only that student's amount, due date, and due state shown.
2. **Given** another student has an outstanding fee, **When** a student views their own reminder or a guardian receives an external reminder, **Then** no other student's name, amount, due date, or contact is visible.
3. **Given** a reminder delivery failed, **When** the student views the portal or staff view the history, **Then** the portal does not claim the message was delivered and the staff history records the failure.
4. **Given** a reminder is displayed, **When** a student interacts with it, **Then** no payment, challan, receipt, adjustment, or waiver action is offered by this feature.

---

### Edge Cases

- **Multiple outstanding items with different due dates**: One consolidated reminder per student per cycle, classified by the most urgent due state, with item detail available and no double-counting.
- **Payment between generation and send**: The pending reminder is cancelled or recalculated; no stale amount is sent.
- **Partial payment before send**: The reminder shows the current remaining amount; the previous amount remains only in history, and the 3-overdue-reminder count is not reset.
- **New due date or new fee obligation**: A new due date or a new fee obligation starts a new overdue sequence; the prior sequence's count is preserved in history.
- **Fee fully paid, voided, or adjusted to zero**: No new reminder is generated; the pending reminder is cancelled; history is preserved.
- **Challan voided or replaced**: The obligation is excluded from current reminders; a pending reminder is cancelled if no other outstanding item remains.
- **Due date changed**: The pending reminder is recalculated; if the item is no longer approaching or overdue, the pending reminder is cancelled.
- **Due date missing or invalid**: No timed reminder is guessed; the worklist flags the data issue.
- **Fee becomes eligible inside the approaching window**: The next cycle generates an approaching-due reminder; no earlier reminder is backdated.
- **Fee becomes eligible after the due date**: It is classified overdue; no approaching-due reminder is generated retroactively.
- **No verified recipient or consent**: No external message is sent; staff visibility remains; the worklist shows the condition.
- **Multiple guardians or duplicate contact values**: Each distinct verified recipient receives at most one reminder per cycle, with at most one successful external message across preferred and fallback channels; normalized duplicates are suppressed.
- **Guardian contact changes between cycles**: The next reminder uses the current verified contact; the old contact is not reused.
- **Recipient opts out of external reminders**: No external message is sent; in-system display remains where the recipient has portal access; the opt-out is recorded.
- **Messaging channel unavailable**: The reminder falls back to the next enabled channel; if all channels are unavailable, it remains queued or failed with a reason; retries do not duplicate; staff see the status.
- **Invalid or bounced contact**: A permanent failure is recorded and not retried indefinitely; staff can correct the contact through the owning module.
- **Transient channel failure**: The system retries up to 3 times in addition to the initial attempt with increasing delays on the current channel, then falls back to the next enabled channel. If all channels and retries are exhausted, it marks the reminder failed and requires staff resend; no duplicate successful message is created.
- **Student transfers class or withdraws with an outstanding balance**: Current obligations remain visible; reminders continue only while an eligible recipient and active obligation exist, unless suppressed with a reason.
- **Student has one overdue fee and another fee due today**: One consolidated reminder is generated for the student. It is classified by the most urgent due state and includes both obligations. The less urgent due date does not create a second reminder and does not advance the overdue sequence's cadence or cap.
- **Suppression during an overdue sequence**: Suppression pauses reminder generation but does not close, reset, or replace the overdue sequence. After lift, the same sequence resumes with its existing count.
- **Student has siblings**: Reminders are per student; no combined sibling reminder is created by this feature.
- **Concurrent generation or manual send**: At most one scheduled reminder per student, cycle, and recipient; fallback attempts remain part of the same reminder; a new manual send is audited and counts toward the cap, while a duplicate manual send or a manual retry of an existing reminder does not consume an additional cap slot.
- **Reminder generated near midnight or a daylight-saving change**: The school's configured time zone decides the calendar day and send window.
- **Amount changes after a reminder is sent**: The sent message is not edited; the next reminder reflects the current amount; history preserves the snapshot.
- **Reminder content cannot be localized for the recipient**: The approved base language is used; no untranslated placeholder or internal code is shown.
- **System interruption during a reminder cycle**: Completed reminders remain; incomplete work resumes idempotently; no duplicate is created.

## Requirements *(mandatory)*

### Authorized Actors & Permissions

- **Fee Administrator**: May view the worklist and reminder history and may manually send or resend reminders. May not change fee amounts, dues, payments, or the approved reminder timing policy.
- **Accountant / Billing Clerk**: May view the worklist, manually send or resend reminders, and view reminder history for students within the assigned scope. May not change reminder policy unless separately granted.
- **Finance Admin / Principal / School Owner**: May view the worklist and reminder history and may manually send or resend reminders where explicitly permitted; may suppress reminders with a recorded reason. No fee or payment changes.
- **School Administrator / Authorized Viewer**: May view the worklist and history only where the role explicitly permits; no send, resend, or suppress actions.
- **Student / Parent / Guardian**: The student may view only their own reminders in the student portal; a verified guardian may receive only external reminders for their verified child. Neither may access another student's data or perform staff actions, and this feature does not introduce a guardian portal.
- **Read-only reviewer (for example, an auditor)**: May view reminder history and audit evidence only where a role configured in Roles & Permissions explicitly grants read-only access; no operational actions.
- **System (automated reminder process)**: May generate and send reminders according to the approved policy; every system action is recorded as a system actor with a correlation reference.
- Role names above refer to the existing roles configured through Roles & Permissions. This feature MUST NOT create new product roles or privileges beyond the permissions needed for FEE-09.
- All access and actions MUST be enforced at the authoritative server boundary using roles and permissions from Roles & Permissions. Hiding a control in the interface is not an authorization control.

### Eligibility and Due-State Rules

- A student is eligible for a reminder only when the student has at least one outstanding, non-voided fee obligation with a valid due date and an amount greater than zero.
- Outstanding amount MUST be derived from the authoritative fee dues source; this feature MUST NOT calculate, edit, or infer balances.
- Due states MUST include at least: not yet approaching, approaching due, due today, overdue, settled, voided, and missing due date.
- "Approaching due" MUST mean an outstanding fee whose due date falls within the approved lead time before the due date, measured in the school's configured time zone.
- "Due today" MUST mean an outstanding fee whose due date is the current school date.
- "Overdue" MUST mean an outstanding fee whose due date is before the current school date.
- A student with multiple outstanding items MUST appear once in the worklist with a total outstanding amount and the most urgent due date; item-level detail MUST remain available.
- Settled, fully adjusted, voided, or zero-outstanding obligations MUST NOT produce current reminders.
- A fee with no due date MUST NOT be treated as approaching or overdue; it MUST be surfaced as a data issue for staff.
- The worklist MUST be filterable by student, class, academic session, due state, reminder status, and date range, and MUST respect the user's scope.

### Reminder Timing and Generation

- The system MUST generate one consolidated reminder per eligible student per reminder cycle, covering all outstanding items included in that cycle, and MUST classify it by the most urgent due state among those items.
- The system MUST send an approaching-due reminder at the approved lead time before the due date, a due-date reminder on the due date, and overdue reminders at the approved cadence after the due date, subject to the approved stop condition.
- The approved timing policy is 7 calendar days before the due date, a due-date reminder, then weekly overdue reminders, stopping after 3 overdue reminders or when the fee is settled, voided, or suppressed. The system MUST NOT use a different lead time, cadence, or stop condition without an approved requirements or policy change.
- The 3-overdue-reminder limit applies to each overdue sequence. A partial payment does not reset the limit. A new due date or a new fee obligation starts a new sequence. When a student has multiple overdue sequences, the consolidated reminder is classified by the most urgent sequence and that sequence's limit applies.
- Reminder generation MUST use the school's configured time zone and current date; it MUST NOT use a client-supplied date or time.
- Reminder generation MUST re-check eligibility at send time; a reminder that is no longer eligible MUST be cancelled or recalculated and MUST NOT be sent with stale data.
- If a fee amount, due date, or settlement status changes, pending reminders MUST be recalculated or cancelled; sent reminders MUST NOT be edited.
- The system MUST NOT send reminders for a student, obligation, or cycle that has been suppressed by an authorized actor with a recorded reason.
- The system MUST allow an authorized actor to manually send a reminder to any currently eligible student, or to resend an existing reminder. A manual send MUST require a reason, be audited, count toward the same duplicate and overdue cap rules as an automatic reminder, and MUST NOT create a duplicate scheduled reminder for the same student, cycle, and recipient. A manual send that would duplicate an existing reminder MUST be treated as a resend linked to that reminder and MUST NOT consume an additional cap slot. A manual retry of an existing reminder MUST NOT consume an additional cap slot.
- Reminder generation MUST be idempotent: repeating the same cycle or request MUST return the existing result or a clear conflict and MUST NOT create a second reminder for the same student, cycle, and recipient; fallback channels are attempts of the same reminder.

### Recipient Identification and Delivery

- Eligible recipients MUST be resolved from authoritative student and guardian data: the student's active portal account for in-system notification, and each active, verified guardian contact with consent for external fee reminders. External guardian reminders use one preferred verified channel per guardian, selected from the enabled SMS, email, and WhatsApp channels, with fallback to another enabled channel only if the preferred channel fails; the student receives the in-system portal notification.
- The preferred channel MUST come from the guardian's verified channel preference. If no preference is recorded, the school's configured channel order is used. Fallback follows the school's configured channel order after the preferred channel, skipping channels without a verified address or with an opt-out.
- A recipient MUST be considered deliverable on a channel only when that channel has a verified address and the recipient has not opted out.
- The feature MUST NOT invent, guess, or harvest contact details. If no eligible recipient exists, no external message is sent and the worklist MUST show that no deliverable recipient exists.
- Each recipient MUST receive only the reminder for the student they are authorized to see; combined sibling or family reminders are not created by this feature.
- Duplicate contact values MUST be normalized and deduplicated so one recipient does not receive the same reminder twice on the same channel.
- The feature MUST use only channels supported by the existing Messaging module (email, SMS, or WhatsApp) where that module is configured and authorized. It MUST NOT add a new channel, provider, gateway, or payment link.
- In-system display MUST be available to authorized staff through the worklist and history, and to students through the existing student portal or notification surface where STU-03 is available. Guardians receive external reminders and do not gain a new portal surface.
- A reminder MUST show at least: student name or approved identifier, outstanding amount in the school's currency format, due date, due state, school name, and a concise instruction to contact the school. External messages MUST minimize detail to what is necessary for the reminder.
- Delivery status MUST distinguish at least: scheduled, queued, sent, delivered (only where the channel confirms delivery), failed, cancelled, and suppressed. The system MUST NOT report "delivered" without confirmation from the channel.
- A failed attempt on the preferred channel followed by a successful fallback MUST be recorded as one reminder with multiple delivery attempts and one successful external message.
- Delivery MUST respect the recipient's verified opt-out for external channels; in-system display remains available where the recipient has portal access.
- Reminder content and display MUST be accessible, keyboard operable where interactive, not rely on color alone, and use the approved base language and locale conventions.

### Duplicate-Reminder Prevention

- The system MUST enforce at most one scheduled reminder per student, reminder cycle, and recipient; fallback channels are delivery attempts of that same reminder, not additional reminders.
- The system MUST enforce at most one delivery attempt set per reminder per recipient and channel; retries MUST update the existing attempt record and MUST NOT create a new reminder.
- The system MUST allow at most one successful external message per student, reminder cycle, and guardian across preferred and fallback channels.
- Concurrent generation, repeated reminder cycles, repeated staff requests, and network retries MUST NOT create duplicate reminders or duplicate external messages.
- Duplicate prevention MUST hold when a student has multiple outstanding fee items: the consolidation rule MUST produce one reminder per cycle, not one per item.
- A manual send or resend MUST be allowed only as a deliberate, audited action with a reason; a resend MUST link to the original reminder, and neither may be confused with an automatic duplicate.
- A reminder that is cancelled because the fee was settled, voided, or rescheduled MUST NOT be sent later by a stale retry.
- Duplicate prevention MUST use normalized recipient contact values and MUST treat case, spacing, and formatting differences as the same contact where the channel treats them as the same address.

### Failure Handling

- If the authoritative fee data is unavailable or malformed, the system MUST NOT generate or send reminders from stale or partial data; it MUST record the failure, alert authorized staff, and leave no false "sent" status.
- If recipient resolution fails or no eligible recipient exists, the system MUST record the condition, show it in the worklist, and MUST NOT send an external message.
- If a channel rejects or fails a message, the system MUST record the failure reason, retry only transient failures up to 3 times in addition to the initial attempt with increasing delays, and stop retrying permanent failures such as invalid or opted-out contacts. If the current channel's retries are exhausted or the failure is permanent, the system MUST proceed to fallback; only when all enabled channels and retries are exhausted is the reminder marked failed and staff resend required. A delivery failure reported after provider acceptance MUST be treated as a channel failure for fallback and status purposes unless another external channel has already succeeded.
- Retries apply to the current channel before fallback. Fallback to the next enabled channel occurs only after the current channel's retries are exhausted or the failure is permanent.
- A permanent failure on one channel MUST NOT prevent fallback to a different enabled channel with a verified address, unless the recipient has opted out of external reminders entirely.
- If the preferred external channel fails, the system MUST attempt the next enabled channel in the approved fallback order and record each attempt; a successful fallback MUST end further fallback attempts for that reminder.
- If every enabled external channel fails, the reminder MUST be marked failed with the last failure reason and MUST be visible to authorized staff for manual resend.
- A retry MUST use the same reminder and attempt record and MUST NOT create a duplicate reminder or duplicate successful message.
- A partial cycle failure MUST NOT block successful reminders for other students; each student, recipient, and channel MUST have an independent status.
- If the system is interrupted during generation or delivery, completed reminders MUST remain, incomplete work MUST resume idempotently, and no duplicate MUST be created.
- If a reminder is cancelled after it was sent, the system MUST NOT claim the message was unsent; it MUST record the cancellation or supersession and stop future reminders.
- A failed delivery MUST be visible to authorized staff with enough non-sensitive context to investigate and resend.

### Reminder History and Audit

- The system MUST keep an append-only reminder history for every scheduled, sent, delivered, failed, cancelled, suppressed, manually sent, and manually resent reminder.
- Each reminder history entry MUST record at least: reminder reference, student, fee items or obligations covered, amount snapshot, due date, reminder type, cycle, recipient, channel, status, scheduled time, sent time, delivery time where confirmed, failure reason, actor or system, and correlation reference. A pre-reminder condition event that occurs before a recipient or channel can be resolved MUST instead record the student, cycle, triggering obligation, condition, actor or system, timestamp, reason, and correlation reference, and MUST be labeled as a condition event rather than a delivery history entry.
- Reminder history MUST NOT be edited or deleted by ordinary users; corrections MUST be recorded as new cancellation, suppression, or resend entries that preserve the original.
- Authorized staff MUST be able to filter history by student, class, academic session, date range, reminder type, channel, and status.
- Students MUST be able to view only their own reminder history where the portal surface supports it; guardians receive external reminders and do not gain a new portal surface. Neither may see internal notes, other recipients' contacts, or audit-only detail.
- Reminder history and delivery evidence MUST be retained for at least the approved fee-history retention period, assumed to be ten years unless school policy requires longer.
- Every sensitive reminder action, including manual send, resend, suppression, delivery failure, and history access where supported, MUST create an audit event with actor, role context, timestamp, action, affected student, outcome, and correlation reference.

### Privacy and Data Protection

- Fee and recipient information MUST be treated as private and accessed only for the authorized reminder purpose.
- Staff MUST see only the students, classes, and history within their permitted scope; school-wide access requires an explicit grant.
- Recipients MUST see only their own or their verified child's reminder and MUST NOT receive another student's name, amount, due date, contact, or existence.
- External reminder content MUST minimize personal and financial detail to what is necessary; it MUST NOT include internal notes, other students' data, full fee history, or sensitive identifiers beyond an approved student reference.
- Contact details MUST be masked in staff-facing lists where full details are not needed and MUST NOT be written to ordinary logs or included in error messages.
- Access to reminder history and audit evidence MUST itself be authorized and audited where supported.
- Reminder data MUST be retained and disposed of according to the approved fee-history retention and privacy policy.

### Functional Requirements

- **FR-001**: System MUST derive the fee reminder worklist from authoritative outstanding, non-voided fee obligations and MUST NOT allow direct editing of amounts, dues, or settlement status.
- **FR-002**: System MUST show for each worklist student the student identity, class, academic session, total outstanding amount, most urgent due date, due state, and next reminder status.
- **FR-003**: System MUST classify each outstanding fee as not yet approaching, approaching due, due today, overdue, settled, voided, or missing due date using the school's configured date and time zone.
- **FR-004**: System MUST include only students with at least one outstanding, non-voided obligation greater than zero and a valid due date in timed reminder eligibility.
- **FR-005**: System MUST exclude settled, fully adjusted, voided, zero-outstanding, and missing-due-date obligations from current reminders and MUST surface missing due dates as a data issue.
- **FR-006**: System MUST consolidate multiple outstanding items for one student into one reminder per cycle, classified by the most urgent due state, with item-level detail available and no double-counting.
- **FR-007**: System MUST provide a filterable worklist by student, class, academic session, due state, reminder status, and date range within the user's authorized scope.
- **FR-008**: System MUST generate an approaching-due reminder within the approved lead time before the due date for each eligible student. A less urgent obligation's approaching date does not create a separate reminder when a consolidated reminder is generated for the student in that cycle; it is included in the consolidated reminder.
- **FR-009**: System MUST generate a due-date reminder on the due date for each eligible student that remains unpaid. When a more urgent consolidated reminder is generated in the same cycle, the due-date obligation is included in that reminder; the less urgent due date does not advance or consume the most urgent overdue sequence's cap.
- **FR-010**: System MUST apply the approved timing policy for approaching-due and overdue reminders: a reminder 7 calendar days before the due date, a reminder on the due date, and weekly overdue reminders until the fee is settled, voided, or suppressed, with a maximum of 3 overdue reminders per student per overdue sequence. A partial payment MUST NOT reset the limit; a new due date or a new fee obligation MUST start a new sequence.
- **FR-011**: System MUST re-check eligibility at send time and MUST cancel or recalculate a pending reminder when the fee is settled, voided, adjusted to zero, rescheduled, or otherwise no longer eligible.
- **FR-012**: System MUST NOT send a reminder with a stale amount, stale due date, or stale due state.
- **FR-013**: System MUST resolve the student's active portal account for in-system notification and each active, verified guardian contact with consent for external reminders, and MUST NOT invent or guess contact details.
- **FR-014**: System MUST deduplicate normalized recipient contact values and MUST create at most one reminder per student, cycle, and recipient; fallback channels are attempts of the same reminder, and at most one external message per recipient may succeed.
- **FR-015**: System MUST use only existing Messaging-module channels where configured and authorized and MUST NOT add a new channel, provider, gateway, or payment link.
- **FR-016**: System MUST display reminders to authorized staff in the worklist and history, to the student through the existing student portal or notification surface, and to guardians through enabled external channels.
- **FR-017**: System MUST include in each reminder at least the student identity, outstanding amount in the school's currency format, due date, due state, school name, and a concise contact instruction, and MUST minimize external detail.
- **FR-018**: System MUST record delivery status as scheduled, queued, sent, delivered only where confirmed, failed, cancelled, or suppressed, and MUST NOT report delivered without confirmation.
- **FR-019**: System MUST honor verified recipient opt-out for external channels while preserving in-system display where the recipient has portal access.
- **FR-020**: System MUST enforce duplicate prevention for scheduled generation, repeated reminder cycles, concurrent triggers, retries, and multiple outstanding items.
- **FR-021**: System MUST record every retry against the existing reminder and attempt record and MUST NOT create a duplicate reminder or duplicate successful message.
- **FR-022**: System MUST allow an authorized actor to manually send a reminder to a currently eligible student or resend an existing reminder only as an audited action with a reason; a new manual send MUST count toward the duplicate and overdue cap rules, a manual send that would duplicate an existing reminder MUST be treated as a resend and MUST NOT consume an additional cap slot, and a retry of an existing reminder MUST NOT consume an additional cap slot.
- **FR-023**: System MUST allow an authorized actor to suppress reminders for a student or obligation with a mandatory reason, and MUST record the suppression in history.
- **FR-024**: System MUST NOT generate or send reminders from unavailable, stale, or malformed fee data and MUST record the failure without a false success status.
- **FR-025**: System MUST record recipient-resolution failure and no-deliverable-recipient conditions in the worklist and history.
- **FR-026**: System MUST retry transient channel failures up to 3 times in addition to the initial attempt with increasing delays, move to the next enabled channel after the current channel's retries are exhausted or the failure is permanent, stop retrying permanent failures, mark the reminder failed only after all enabled channels and retries are exhausted, require authorized staff to resend, and expose the failure reason to authorized staff. A delivery failure reported after provider acceptance MUST follow the same fallback path unless another external channel already succeeded.
- **FR-027**: System MUST process a reminder cycle so that one failure does not block other students, recipients, or channels and each outcome is independently recorded.
- **FR-028**: System MUST recover from interruption idempotently without duplicate reminders or lost completed work.
- **FR-029**: System MUST keep an append-only reminder history with reminder reference, student, covered items, amount snapshot, due date, type, cycle, recipient, channel, status, timestamps, failure reason, actor or system, and correlation reference.
- **FR-030**: System MUST make reminder history immutable to ordinary users and MUST record corrections as new cancellation, suppression, or resend entries.
- **FR-031**: System MUST allow authorized staff to filter reminder history by student, class, academic session, date range, type, channel, and status.
- **FR-032**: System MUST restrict reminder history and recipient data to authorized staff and to the recipient's own or verified child's records; access to another student's records MUST be denied.
- **FR-033**: System MUST minimize external reminder content and MUST NOT include internal notes, other students' data, full fee history, or unnecessary sensitive identifiers.
- **FR-034**: System MUST mask recipient contact details in staff-facing lists where full details are not needed and MUST NOT write full contact details or sensitive message content to ordinary logs or errors.
- **FR-035**: System MUST create an append-only audit event for every sensitive reminder action, including manual send, resend, suppression, delivery failure, and history access where supported, with actor, role context, timestamp, action, affected student, outcome, and correlation reference.
- **FR-036**: System MUST enforce all Authorized Actors & Permissions rules server-side for every view, send, resend, suppress, and history action; client-supplied roles, student identity, recipient identity, amounts, and due states MUST NOT be trusted.
- **FR-037**: System MUST validate all reminder input and state at the authoritative server boundary for required fields, valid due date, positive outstanding amount, eligible recipient, allowed channel, allowed state transition, and duplicate rules, and MUST leave no partial reminder on rejection.
- **FR-038**: System MUST retain reminder history and delivery evidence for at least the approved fee-history retention period, assumed to be ten years unless school policy requires longer.
- **FR-039**: System MUST use the school's configured time zone, currency, and locale for due-state calculation, amount formatting, and date display, and MUST NOT use a client-supplied date or time.
- **FR-040**: System MUST make reminder displays and interactive controls keyboard operable, expose programmatic labels and errors, preserve visible focus, avoid color-only status, and remain usable at the supported viewport sizes.

### Key Entities

- **Fee Reminder**: A scheduled or sent reminder for one student's outstanding fee obligations in one cycle. Key attributes: reminder reference, student, covered fee items or obligations, amount snapshot, due date, reminder type (approaching, due, overdue), cycle, overdue sequence reference, status, scheduled time, sent time, actor or system, correlation reference.
- **Reminder Policy**: The approved timing and channel configuration defined by this specification. Key attributes: lead time, due-date behavior, overdue cadence, stop condition (maximum 3 overdue reminders per sequence; a partial payment does not reset it), enabled channels, preferred-channel and fallback order, retry policy (up to 3 retries in addition to the initial attempt, with increasing delays), effective period, approval reference.
- **Reminder Recipient**: A resolved eligible recipient for a reminder. Key attributes: student, relationship (student or guardian), delivery mode (in-system or external), recipient reference, preferred channel, channel address, consent or opt-out state, eligibility status, resolution time.
- **Reminder Delivery Attempt**: One attempt to deliver a reminder to a recipient on a channel. Key attributes: reminder reference, recipient, channel, attempt number, status, channel reference where available, failure reason, attempt time, next retry time.
- **Reminder History Event**: An append-only event for scheduling, sending, delivery, failure, cancellation, suppression, or resend. Key attributes: event type, reminder reference, student, recipient, channel, amount snapshot, due date, actor or system, timestamp, reason, outcome, correlation reference. A pre-reminder condition event may omit reminder, recipient, channel, amount, and due date and instead record the condition, cycle, and triggering obligation.
- **Fee Reminder Worklist Item**: A derived operational view of a student's current reminder need. Key attributes: student, class, session, total outstanding, most urgent due date, due state, next reminder status, last reminder outcome, deliverable-recipient state.

### Cross-Cutting Acceptance Scenarios

1. **Eligibility and settlement**: **Given** a student has paid, voided, or zero-outstanding fees, **When** the reminder cycle runs, **Then** no current reminder is generated and any pending reminder is cancelled with a recorded reason.
2. **Duplicate safety**: **Given** the same cycle is run repeatedly or concurrently, **When** generation and delivery complete, **Then** at most one reminder exists per student, cycle, and recipient, at most one external message succeeds across preferred and fallback channels, and no duplicate external message is sent.
3. **Stale-data safety**: **Given** a fee changes between generation and send, **When** the reminder is processed, **Then** the stale reminder is cancelled or recalculated and no old amount or due date is sent as current.
4. **Delivery truthfulness**: **Given** a channel fails or cannot confirm delivery, **When** the outcome is recorded, **Then** the reminder is shown as failed or sent, never as delivered without confirmation, and staff can see the reason.
5. **Privacy and scope**: **Given** a staff user or recipient requests data outside their permitted scope, **When** the request is processed, **Then** access is denied server-side and no student, amount, contact, or existence is disclosed.
6. **History integrity**: **Given** any reminder action, **When** it completes, **Then** an append-only history and audit event exist with actor or system, timestamp, recipient, channel, amount snapshot, outcome, and correlation reference, and ordinary users cannot edit or delete them.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: 100% of students with at least one outstanding, non-voided fee and a valid due date appear in the worklist within 5 minutes of the fee data becoming available.
- **SC-002**: 100% of eligible approaching-due, due-date, and overdue reminders are generated within the approved timing window, or the next available send window with the reminder type recalculated when the scheduled window is unavailable, with zero missed scheduled cycles in acceptance testing.
- **SC-003**: Zero duplicate reminders are created for the same student, cycle, and recipient under repeated runs, concurrent triggers, retries, and multiple outstanding items; at most one external message succeeds per guardian across preferred and fallback channels.
- **SC-004**: 100% of reminders that are no longer eligible at send time are cancelled or recalculated; zero reminders are sent with a stale amount, due date, or due state.
- **SC-005**: At least 95% of external reminders with a valid guardian are accepted by the preferred or fallback channel within the approved send window; 100% of accepted, failed, retried, and fallback outcomes are recorded.
- **SC-006**: 100% of failed deliveries are visible to authorized staff with a failure reason, and zero failed deliveries are presented as delivered.
- **SC-007**: 100% of reminder actions have an append-only history entry with recipient, channel, status, amount snapshot, due date, timestamp, and actor or system.
- **SC-008**: Zero cross-student data exposures occur in recipient-facing reminders and staff views; 100% of authorization tests prove both allowed and denied cases.
- **SC-009**: An authorized staff member can identify all students with unpaid or approaching-due fees for a class and see their next reminder status in under 30 seconds.
- **SC-010**: A reminder cycle covering 5,000 students completes its initial generation and dispatch within 10 minutes without duplicate reminders and without blocking successful students when some recipients fail; retries continue asynchronously under the retry policy.
- **SC-011**: 100% of settled, voided, zero-outstanding, suppressed, or opted-out cases produce no further external reminder for the affected student or channel.
- **SC-012**: 100% of external reminders contain only the approved minimum data and no internal notes, other students' data, full fee history, or unnecessary sensitive identifiers.
- **SC-013**: All reminder worklist, history, and recipient-facing reminder views are keyboard operable, expose programmatic labels and errors, preserve visible focus, and avoid color-only status at the supported viewport sizes.
- **SC-014**: At least 95% of authorized staff can complete the routine worklist review and reminder send or resend task without support escalation.
- **SC-015**: 100% of reminder history and delivery evidence is retained for the approved retention period and remains retrievable for audit.
- **SC-016**: 100% of transient channel failures follow the 3-retry policy with increasing delays; 100% of reminders whose retries and fallback channels are exhausted are marked failed, visible to authorized staff, and require a staff resend, with zero duplicate successful messages.
- **SC-017**: 100% of partial payments preserve the existing overdue-reminder count, and 100% of new due dates or new fee obligations start a new overdue sequence with its own 3-reminder limit.

## Assumptions

- **Fee data dependency**: FEE-05 (student fee dues) and FEE-04 (billing and challans) provide the outstanding amount, due date, obligation identity, and settlement or void status. This feature consumes that data and does not calculate or edit balances.
- **Fee history dependency**: FEE-07 provides the historical context needed to reconcile a reminder with later settlement or adjustment; this feature does not rewrite fee history.
- **Student and guardian data**: Student identity, enrollment, class, guardian relationships, verified contacts, and consent or opt-out state come from the Admission and Student modules. This feature does not create or edit contact records.
- **Portal dependency**: STU-03 owns the student-facing fee reminder presentation. This feature owns reminder generation, recipient resolution, delivery, deduplication, failure handling, and reminder history; it does not redesign the portal.
- **Messaging dependency**: MSG-02 provides email, SMS, or WhatsApp delivery where configured and authorized. This feature adds no new channel, provider, gateway, or payment link.
- **Roles and permissions**: Roles, permissions, and scope boundaries come from ROL-01 and ROL-02. This feature does not invent new product roles or privileges.
- **Settings**: School name, time zone, currency, locale, and retention policy come from Settings. The school uses Pakistani Rupees (PKR) and the approved Pakistani school context.
- **Timing policy**: The approved policy is 7 calendar days before the due date, a due-date reminder, then weekly overdue reminders, stopping after 3 overdue reminders or when the fee is settled, voided, or suppressed. The policy is fixed by this specification; a different policy requires an approved requirements or policy change.
- **Consolidation default**: One consolidated reminder per student per cycle is the default to avoid spam; item-level detail remains available to staff and to students where the portal supports it.
- **Recipient default**: The student's active portal account receives in-system notifications; all active, verified guardians with fee-reminder consent receive external reminders through one preferred verified channel with fallback to another enabled channel only on failure, deduplicated by normalized contact. No sibling or family combined reminder is created.
- **Retention**: Reminder history and delivery evidence are retained for at least ten years or the approved school retention policy, whichever is longer.
- **Manual send**: Authorized staff may manually send a reminder to any currently eligible student. A new manual send is audited and counts toward the same duplicate and overdue cap rules as an automatic reminder; a manual send that would duplicate an existing reminder is treated as a resend and does not consume an additional cap slot, and retrying an existing reminder does not consume an additional cap slot.
- **Retry policy**: Transient channel failures are retried up to 3 times in addition to the initial attempt with increasing delays on the current channel. The school configures the exact backoff intervals, and each retry delay MUST be longer than the previous one. If the current channel's retries are exhausted or the failure is permanent, the system falls back to the next enabled channel. If all enabled channels and retries are exhausted, the reminder is marked failed and requires authorized staff to resend. Permanent failures such as invalid or opted-out contacts are not retried.
- **Overdue cap**: The 3-overdue-reminder limit applies to each overdue sequence. A partial payment does not reset the count; a new due date or a new fee obligation starts a new sequence.
- **Channel preference**: The guardian's verified preferred channel is used first; if none is recorded, the school's configured channel order applies. Fallback follows the same order, skipping channels without a verified address or with an opt-out.
- **Send window**: The school configures a daily send window in its time zone. A reminder scheduled for a calendar date is sent within that date's send window; if the window is unavailable, the next available window is used and the reminder type is recalculated.
- **No payment action**: A reminder is informational. It does not collect payment, generate a challan, issue a receipt, apply an adjustment, or provide a payment link.
- **No legal dunning**: This feature does not implement legal debt collection, credit reporting, penalties, late fees, or interest.

## Dependencies

- **Fee Configuration and Billing (FEE-01 through FEE-04)**: Provides issued, non-voided challans, fee lines, totals, due dates, and status.
- **Fee Collection and Adjustments (FEE-05 through FEE-08)**: Provides outstanding dues, payments, adjustments, reversals, receipts, and fee history.
- **Student Portal (STU-01, STU-03)**: Provides the student-facing reminder display and recipient authentication surface.
- **Messaging (MSG-02)**: Provides the existing email, SMS, or WhatsApp delivery channels where configured and authorized.
- **Admission and Student modules (ADM, STU)**: Provide student identity, enrollment, class placement, guardian relationships, verified contacts, and consent state.
- **Academics (ACD-02)**: Provides academic sessions and classes for scope and filtering.
- **Roles & Permissions (ROL-01, ROL-02)**: Provides roles, permissions, and scope enforcement.
- **Settings (SET-02, SET-03)**: Provides school profile, time zone, currency, locale, and retention policy.
- **Shared audit capability**: Provides append-only audit storage and access controls for sensitive actions.
- **Notification and display surface**: Provides in-system delivery where the student portal or notification center is available; this feature owns the reminder record and status.

## Exclusions

The following are explicitly **out of scope** for this feature (FEE-09 only):

- **Fee configuration, class fee assignment, student fee record generation, billing runs, and challan issuance** (FEE-01 through FEE-04) — owned by the billing feature.
- **Fee collection, payment recording, receipts, discounts, adjustments, scholarships, waivers, reversals, and fee history ownership** (FEE-05 through FEE-08) — owned by the collection and adjustment feature.
- **Student portal login, attendance, marks, results, and event reminders** (STU-01, STU-02, STU-04) — owned by the student portal and events features.
- **New messaging channels, providers, gateways, or payment links** — only existing MSG-02 channels are used where configured.
- **Online payment, card processing, mobile-wallet processing, or gateway callbacks** — not authorized by FEE-09.
- **Late fees, penalties, interest, credit balances, refunds, legal debt collection, or credit reporting** — not authorized by FEE-09.
- **Staff salary, payroll, payslips, or staff reminders** (STF-02, STF-04) — out of scope.
- **Event reminders, event fees, or event lifecycle** (STU-04, EVT-02, EVT-03) — out of scope.
- **Attendance alerts or academic notifications** (ACD-05) — out of scope.
- **General finance money recording, expense tracking, accounting entries, or finance exports** (FIN-01 through FIN-04) — out of scope.
- **Combined sibling or family reminders, marketing messages, or general-purpose announcements** — this feature is limited to one student's fee reminder.
- **Reminder policy approval workflow beyond the existing role permission** — no new approval workflow is introduced.
- **Student or guardian contact management** — contact records are owned by the Admission and Student modules.
- **Redesign of the student portal or messaging user interface** — only the reminder content, status, and behavior are owned here.

## Traceability

| Requirement ID | Source | Description |
|----------------|--------|-------------|
| FR-001, FR-002, FR-003, FR-004, FR-005, FR-006, FR-007 | FEE-09 | Worklist, eligibility, due states, and filtering |
| FR-008, FR-009, FR-010, FR-011, FR-012 | FEE-09 | Approaching-due, due-date, and overdue reminder timing and freshness |
| FR-013, FR-014, FR-015, FR-016, FR-017, FR-018, FR-019 | FEE-09 | Recipient identification, delivery or display, and opt-out |
| FR-020, FR-021, FR-022, FR-023 | FEE-09 | Duplicate prevention, resend, and suppression |
| FR-024, FR-025, FR-026, FR-027, FR-028 | FEE-09 | Failure handling and recovery |
| FR-029, FR-030, FR-031, FR-032 | FEE-09 | Reminder history, immutability, filtering, and access |
| FR-033, FR-034, FR-035, FR-036, FR-037 | FEE-09 | Privacy, audit, authorization, and validation |
| FR-038, FR-039, FR-040 | FEE-09 | Retention, locale and time zone, and accessibility |
