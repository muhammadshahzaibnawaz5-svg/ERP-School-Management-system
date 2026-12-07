# Data Model: Fee Reminders

**Feature**: `specs/014-fee-reminders`  
**Date**: 2026-12-07  
**Source spec**: [spec.md](./spec.md)

## Design Principles

- Fee Reminders owns reminder policy, cycles, reminder/recipient snapshots, channel attempts, suppression, history, and audit. It does not own dues, contacts, delivery transport, portal presentation, roles, or settings.
- Dues are consumed from FEE-05 and never stored as an editable balance. A reminder stores a snapshot only for message content and historical evidence.
- A reminder cycle is one per student per school date. `FeeReminder` is unique on `(student_id, cycle_date)`.
- A reminder is consolidated across all active outstanding obligations and classified by the most urgent due state.
- Overdue sequences preserve the 3-reminder cap across partial payments; a new due date or new fee obligation starts a new sequence.
- Sent reminder snapshots are immutable. Pending reminders may be recalculated or cancelled. Corrections are new history/audit events, never silent edits.
- External contacts are represented by opaque references, normalized hashes, and masked addresses. Raw guardian addresses stay with the owning directory.
- History and audit are append-only. No ordinary update or delete.
- All monetary values are `decimal(14,2)` in PKR. Dates use `date`; timestamps use `timestamptz`.
- Foreign identities (student, class, session, user, school) are referenced by ID. Display snapshots preserve what was shown.

## 1. ReminderPolicy

Seeded, versioned policy. No policy-management UI or approval workflow is introduced by FEE-09.

| Field | Type | Required | Notes |
|---|---|---:|---|
| id | UUID | Yes | PK |
| policy_version | string(20) | Yes | Unique |
| lead_days | int | Yes | Must be 7 |
| due_date_enabled | boolean | Yes | Must be true |
| overdue_interval_days | int | Yes | Must be 7 |
| max_overdue_reminders | int | Yes | Must be 3 |
| retry_max_attempts | int | Yes | Must be 3 additional attempts |
| backoff_seconds | int[] | Yes | Exactly 3 values; each strictly greater than the previous |
| send_window_start_local | time | Yes | School-local |
| send_window_end_local | time | Yes | School-local; after start |
| enabled_channels | enum[] | Yes | Subset of `SMS`, `EMAIL`, `WHATSAPP` |
| fallback_order | enum[] | Yes | Ordered enabled channels |
| retention_years | int | Yes | >= 10 |
| effective_from | date | Yes | |
| approval_reference | string(200) | No | Requirements/policy reference |
| is_active | boolean | Yes | Exactly one active row |
| created_at | timestamptz | Yes | |
| created_by | UUID | No | System/migration actor |

**Constraints**:
- `UNIQUE(policy_version)`.
- Partial unique index on `is_active` where `is_active = true`.
- `lead_days = 7`, `overdue_interval_days = 7`, `max_overdue_reminders = 3`, `retry_max_attempts = 3`.
- `backoff_seconds` has exactly three positive values in strictly increasing order.
- `send_window_start_local < send_window_end_local`.
- `enabled_channels` is non-empty and a subset of supported MSG-02 channels.
- `fallback_order` contains only enabled channels and no duplicates.
- `retention_years >= 10`.

## 2. ReminderRun

Tracks one scheduler tick/window for operations and idempotency. It is not the per-student cycle.

| Field | Type | Required | Notes |
|---|---|---:|---|
| id | UUID | Yes | PK |
| run_key | string(40) | Yes | Unique, e.g. `2026-12-07:09:00` |
| school_date | date | Yes | School-local date |
| window_start | timestamptz | Yes | |
| window_end | timestamptz | Yes | |
| policy_version | string(20) | Yes | Active policy at run |
| status | enum | Yes | `RUNNING`, `COMPLETED`, `COMPLETED_WITH_FAILURES`, `FAILED` |
| candidate_count | int | Yes | |
| generated_count | int | Yes | |
| skipped_count | int | Yes | |
| failed_count | int | Yes | |
| failure_code | string(80) | No | Safe code only |
| correlation_id | string(100) | Yes | |
| started_at | timestamptz | Yes | |
| completed_at | timestamptz | No | |

**Constraints**: `UNIQUE(run_key)`; counts >= 0; `completed_at >= started_at` when present.  
**Indexes**: `(school_date, status)`, `(started_at)`.

## 3. FeeReminder

One consolidated reminder for one student on one school date.

| Field | Type | Required | Notes |
|---|---|---:|---|
| id | UUID | Yes | PK |
| student_id | UUID | Yes | |
| academic_session_id | UUID | Yes | |
| class_id | UUID | Yes | Snapshot of current class at creation |
| cycle_date | date | Yes | School-local date |
| reminder_type | enum | Yes | `APPROACHING`, `DUE`, `OVERDUE` |
| overdue_sequence_id | UUID | Conditional | Required when `OVERDUE` |
| overdue_ordinal | int | Conditional | 1-3 when `OVERDUE` |
| status | enum | Yes | `SCHEDULED`, `QUEUED`, `SENT`, `DELIVERED`, `PARTIALLY_DELIVERED`, `FAILED`, `CANCELLED`, `SUPPRESSED` |
| total_outstanding_snapshot | decimal(14,2) | Yes | > 0 |
| currency | char(3) | Yes | `PKR` |
| most_urgent_due_date_snapshot | date | Yes | Valid due date |
| due_state_snapshot | enum | Yes | `APPROACHING`, `DUE_TODAY`, `OVERDUE` |
| student_name_snapshot | string(200) | Yes | |
| class_name_snapshot | string(120) | Yes | |
| school_name_snapshot | string(200) | Yes | |
| item_count | int | Yes | > 0 |
| scheduled_at | timestamptz | Yes | |
| sent_at | timestamptz | No | First successful send/availability |
| last_outcome_at | timestamptz | No | |
| cancelled_at | timestamptz | No | |
| cancellation_reason | string(500) | No | Required when cancelled |
| created_by | UUID | No | Null for system |
| created_by_system | boolean | Yes | |
| manual_send_reason | string(500) | No | Required for a new manual send |
| correlation_id | string(100) | Yes | |
| created_at | timestamptz | Yes | |
| updated_at | timestamptz | Yes | |

**Constraints**:
- `UNIQUE(student_id, cycle_date)`.
- `total_outstanding_snapshot > 0`, `item_count > 0`.
- If `reminder_type = OVERDUE`, both `overdue_sequence_id` and `overdue_ordinal` are required and `overdue_ordinal` is 1-3.
- If `reminder_type != OVERDUE`, both overdue fields are null.
- `due_state_snapshot` must agree with `reminder_type` (`APPROACHING`/`DUE_TODAY`/`OVERDUE`).
- `cancelled_at` requires `cancellation_reason`.
- A sent reminder's snapshot fields (`total_outstanding_snapshot`, `most_urgent_due_date_snapshot`, `due_state_snapshot`, `student_name_snapshot`, `class_name_snapshot`, `school_name_snapshot`, `item_count`, `reminder_type`, `overdue_sequence_id`, `overdue_ordinal`) are immutable. Status may advance; later changes are new history events.

**Indexes**: `(status, scheduled_at)`, `(student_id, created_at desc)`, `(academic_session_id, status)`, `(class_id, cycle_date)`, `(overdue_sequence_id)`.

**Cycle trigger rules**:
- Approaching: scheduled lead date is `due_date - 7`. If the lead date has passed but the due date has not, the next cycle sends one approaching reminder.
- Due: scheduled date is `due_date`. If the due-date window is missed and the fee is now overdue, the next cycle recalculates the reminder to overdue; no retroactive due reminder is sent.
- Overdue: scheduled date is `due_date + 7 * (overdue_count + 1)` for counts 0, 1, 2. If the cadence date has passed, the next cycle sends the next ordinal once; no backfill.
- A cycle with no eligible trigger produces no reminder.

## 4. ReminderObligation

Snapshot of one fee obligation covered by a reminder. Supports history, item detail, and approaching/due sent checks.

| Field | Type | Required | Notes |
|---|---|---:|---|
| id | UUID | Yes | PK |
| reminder_id | UUID | Yes | FK |
| student_id | UUID | Yes | |
| obligation_id | UUID | Yes | Billing challan line identity |
| description_snapshot | string(200) | Yes | |
| outstanding_amount_snapshot | decimal(14,2) | Yes | > 0 |
| due_date_snapshot | date | Yes | Valid due date |
| due_state_snapshot | enum | Yes | `APPROACHING`, `DUE_TODAY`, `OVERDUE`, `NOT_YET_APPROACHING` |
| included_reason | enum | Yes | `TRIGGER`, `CONTEXT` |
| created_at | timestamptz | Yes | |

**Constraints**: `UNIQUE(reminder_id, obligation_id)`; amount > 0; due date required for included timed items.  
**Indexes**: `(student_id, obligation_id, due_date_snapshot)`, `(reminder_id)`.

## 5. OverdueSequence

A logical overdue run with its own 3-reminder limit.

| Field | Type | Required | Notes |
|---|---|---:|---|
| id | UUID | Yes | PK |
| student_id | UUID | Yes | |
| business_key | string(64) | Yes | Hash of sequence-start obligation IDs and due dates |
| anchor_due_date | date | Yes | Earliest active linked due date |
| status | enum | Yes | `OPEN`, `CLOSED` |
| overdue_count | int | Yes | 0-3 |
| started_at | timestamptz | Yes | |
| closed_at | timestamptz | No | |
| closure_reason | string(80) | No | `SETTLED`, `VOIDED`, `SUPERSEDED`, `NO_ACTIVE_OBLIGATIONS` |
| created_at | timestamptz | Yes | |
| updated_at | timestamptz | Yes | |

**Constraints**: `UNIQUE(student_id, business_key)`; `overdue_count BETWEEN 0 AND 3`; `closed_at` requires `closure_reason`.  
**Indexes**: `(student_id, status, anchor_due_date)`, `(status, anchor_due_date)`.

**Suppression rule**: Suppression pauses reminder generation; it does not close, reset, or replace an overdue sequence. When suppression is lifted, the same sequence resumes with its existing `overdue_count`. A suppressed sequence may remain `OPEN` for the duration of the suppression.

## 6. OverdueSequenceObligation

Links a sequence to the obligations and due dates it covers.

| Field | Type | Required | Notes |
|---|---|---:|---|
| id | UUID | Yes | PK |
| sequence_id | UUID | Yes | FK |
| student_id | UUID | Yes | |
| obligation_id | UUID | Yes | |
| due_date_at_link | date | Yes | |
| active | boolean | Yes | |
| linked_at | timestamptz | Yes | |
| deactivated_at | timestamptz | No | |
| deactivation_reason | string(80) | No | `SETTLED`, `VOIDED`, `SUPERSEDED` |

**Constraints**: `UNIQUE(sequence_id, obligation_id)`; deactivated link requires reason.  
**Indexes**: `(sequence_id, active, due_date_at_link)`, `(obligation_id, active)`.

**Sequence rules**:
- A new obligation, or a changed due date for an obligation, creates a new sequence and a new link. The old link is deactivated as `SUPERSEDED` if the same obligation changed.
- A partial payment does not change the sequence or its count.
- A settlement/void deactivates the link but does not reset the remaining sequence; if no active links remain, the sequence closes.
- Multiple open sequences are allowed. The most urgent open sequence is the one with the earliest active `due_date_at_link`. The consolidated reminder uses that sequence's count.
- Creating a new overdue reminder increments the selected sequence. A manual resend of the same reminder does not. A new manual send that creates a new cycle for the selected sequence counts and is rejected at 3.

## 7. ReminderRecipient

A resolved recipient for a reminder. For external delivery, a recipient may cover multiple guardians who share a normalized contact.

| Field | Type | Required | Notes |
|---|---|---:|---|
| id | UUID | Yes | PK |
| reminder_id | UUID | Yes | FK |
| recipient_type | enum | Yes | `STUDENT`, `GUARDIAN` |
| recipient_ref | string(128) | Yes | Opaque student-account or guardian/delivery reference |
| guardian_refs | jsonb | No | Array of guardian references covered by a shared contact |
| relationship | string(50) | No | Guardian relationship |
| delivery_mode | enum | Yes | `IN_SYSTEM`, `EXTERNAL` |
| preferred_channel | enum | Conditional | `PORTAL` for in-system; `SMS`, `EMAIL`, `WHATSAPP` for external |
| channel_order | jsonb | Conditional | Ordered external channels after preference |
| consent_state | enum | Yes | `GRANTED`, `DENIED`, `UNKNOWN`, `NOT_APPLICABLE` |
| opt_out_state | enum | Yes | `NONE`, `OPTED_OUT` |
| status | enum | Yes | `PENDING`, `QUEUED`, `SENT`, `DELIVERED`, `FAILED`, `SKIPPED`, `OPTED_OUT` |
| masked_address | string(120) | No | Masked only |
| resolved_at | timestamptz | Yes | |
| last_outcome_at | timestamptz | No | |
| created_at | timestamptz | Yes | |
| updated_at | timestamptz | Yes | |

**Constraints**:
- `UNIQUE(reminder_id, recipient_type, recipient_ref)`.
- `IN_SYSTEM` requires `preferred_channel = PORTAL`, `consent_state = NOT_APPLICABLE`, `opt_out_state = NONE`.
- `EXTERNAL` requires an external preferred channel, `consent_state = GRANTED`, `opt_out_state = NONE` for deliverable rows. Opted-out/denied guardians are represented as `OPTED_OUT`/`SKIPPED` and have no channel attempts.
- A `GUARDIAN` row may list multiple `guardian_refs` only when they share a normalized contact; the shared contact is the delivery target.

**Indexes**: `(reminder_id, status)`, `(recipient_ref)`, `(reminder_id, delivery_mode)`.

## 8. ReminderChannelAttempt

One attempt set for one recipient on one channel. This is the unit that owns retries, fallback, and the lease.

| Field | Type | Required | Notes |
|---|---|---:|---|
| id | UUID | Yes | PK |
| recipient_id | UUID | Yes | FK |
| reminder_id | UUID | Yes | Denormalized for unique guard |
| channel | enum | Yes | `SMS`, `EMAIL`, `WHATSAPP` |
| delivery_key | string(64) | Yes | Normalized contact hash |
| contact_ref | string(128) | Yes | Opaque reference resolved by MSG-02 |
| masked_address | string(120) | Yes | Masked only |
| automatic_attempt_count | int | Yes | 0-4 |
| manual_resend_count | int | Yes | >= 0 |
| status | enum | Yes | `QUEUED`, `IN_PROGRESS`, `ACCEPTED`, `DELIVERED`, `FAILED`, `CANCELLED` |
| next_retry_at | timestamptz | No | Queue visibility |
| lease_owner | string(100) | No | Worker ID |
| lease_until | timestamptz | No | Crash recovery |
| last_failure_code | string(80) | No | Safe code |
| last_failure_reason_safe | string(500) | No | Safe text |
| created_at | timestamptz | Yes | |
| updated_at | timestamptz | Yes | |

**Constraints**:
- `UNIQUE(recipient_id, channel)`.
- `UNIQUE(reminder_id, channel, delivery_key)` prevents two recipients on the same normalized contact/channel from producing duplicate messages.
- `automatic_attempt_count BETWEEN 0 AND 4`.
- `status = FAILED` only after all fallback channels are exhausted for that recipient or the recipient is permanently undeliverable.
- A channel attempt cannot be created for an unverified, unconfigured, or opted-out channel.

**Indexes**: `(status, next_retry_at)`, `(lease_until)`, `(recipient_id, status)`, `(reminder_id, channel)`.

## 9. ReminderDeliveryAttempt

One actual dispatch try. Multiple rows form the attempt set.

| Field | Type | Required | Notes |
|---|---|---:|---|
| id | UUID | Yes | PK |
| channel_attempt_id | UUID | Yes | FK |
| attempt_no | int | Yes | Starts at 1 per channel attempt |
| attempt_kind | enum | Yes | `INITIAL`, `RETRY`, `FALLBACK`, `MANUAL_RESEND` |
| status | enum | Yes | `QUEUED`, `ACCEPTED`, `DELIVERED`, `FAILED_TRANSIENT`, `FAILED_PERMANENT`, `CANCELLED` |
| dispatch_idempotency_key | string(128) | Yes | Unique |
| provider_message_id | string(200) | No | From MSG-02 |
| failure_code | string(80) | No | Safe code |
| failure_reason_safe | string(500) | No | Safe text |
| queued_at | timestamptz | Yes | |
| attempted_at | timestamptz | No | |
| completed_at | timestamptz | No | |

**Constraints**: `UNIQUE(channel_attempt_id, attempt_no)`; `UNIQUE(dispatch_idempotency_key)`; `attempt_no >= 1`.  
**Indexes**: `(status, attempted_at)`, `(provider_message_id)`, `(channel_attempt_id)`.

**Delivery truthfulness**:
- `ACCEPTED` means MSG-02/provider accepted the dispatch.
- `DELIVERED` is set only by a delivery-confirmation event.
- A retry creates a new `ReminderDeliveryAttempt` row but updates the same `ReminderChannelAttempt`.
- A manual resend creates a new attempt set/rows on the same reminder; it does not create a new reminder.

## 10. ReminderSuppression

| Field | Type | Required | Notes |
|---|---|---:|---|
| id | UUID | Yes | PK |
| student_id | UUID | Yes | |
| obligation_id | UUID | No | Required for obligation scope |
| scope | enum | Yes | `STUDENT`, `OBLIGATION` |
| reason | string(500) | Yes | Mandatory |
| suppressed_by | UUID | Yes | |
| suppressed_at | timestamptz | Yes | |
| lifted_by | UUID | No | |
| lifted_at | timestamptz | No | |
| lift_reason | string(500) | No | Required when lifted |
| created_at | timestamptz | Yes | |

**Constraints**:
- `scope = STUDENT` requires `obligation_id IS NULL`.
- `scope = OBLIGATION` requires `obligation_id IS NOT NULL`.
- Partial unique index on `(student_id, COALESCE(obligation_id, '00000000-0000-0000-0000-000000000000'::uuid)) WHERE lifted_at IS NULL`.
- `lifted_at` requires `lifted_by` and `lift_reason`.

**Indexes**: `(student_id, lifted_at)`, `(obligation_id, lifted_at)`.

## 11. ReminderRequest

Idempotency record for staff commands.

| Field | Type | Required | Notes |
|---|---|---:|---|
| id | UUID | Yes | PK |
| actor_user_id | UUID | Yes | |
| idempotency_key | string(128) | Yes | Client header |
| request_type | enum | Yes | `MANUAL_SEND`, `RESEND`, `SUPPRESS`, `LIFT_SUPPRESSION` |
| student_id | UUID | Yes | |
| reminder_id | UUID | No | For resend/suppression |
| request_hash | string(64) | Yes | Hash of normalized request |
| status | enum | Yes | `ACCEPTED`, `REJECTED` |
| outcome_code | string(80) | Yes | Safe code |
| result_reminder_id | UUID | No | |
| created_at | timestamptz | Yes | |

**Constraints**: `UNIQUE(actor_user_id, idempotency_key)`. Replay with the same key and hash returns the stored outcome; same key with a different hash returns `409`. A duplicate manual send with no failed recipients is stored as an accepted `RESEND` request with outcome `NO_FAILED_RECIPIENTS`; it does not change reminder state or create an attempt.  
**Indexes**: `(student_id, created_at)`, `(reminder_id)`.

## 12. ReminderHistoryEvent

Append-only operational evidence.

| Field | Type | Required | Notes |
|---|---|---:|---|
| id | UUID | Yes | PK |
| event_type | enum | Yes | See below |
| reminder_id | UUID | Conditional | Required for reminder history events; absent only on condition events |
| student_id | UUID | Yes | |
| academic_session_id | UUID | No | |
| recipient_id | UUID | Conditional | Required for reminder history events; absent only on condition events |
| channel | enum | Conditional | `PORTAL`, `SMS`, `EMAIL`, `WHATSAPP`; required for reminder history events |
| masked_address | string(120) | No | Masked only; reminder history events where a channel exists |
| status | string(50) | Yes | Safe status label |
| amount_snapshot | decimal(14,2) | Conditional | Required for reminder history events |
| due_date_snapshot | date | Conditional | Required for reminder history events |
| reminder_type | enum | Conditional | Required for reminder history events |
| cycle_date | date | Yes | |
| condition | string(80) | Conditional | Required for pre-reminder condition events |
| actor_user_id | UUID | No | Null for system |
| actor_system | boolean | Yes | |
| reason | string(500) | No | |
| failure_code | string(80) | No | |
| correlation_id | string(100) | No | |
| occurred_at | timestamptz | Yes | |

**Event types**: `SCHEDULED`, `QUEUED`, `ATTEMPT_QUEUED`, `ATTEMPT_ACCEPTED`, `DELIVERED`, `ATTEMPT_FAILED`, `RETRY_SCHEDULED`, `FALLBACK_SELECTED`, `RECALCULATED`, `CANCELLED`, `SUPPRESSED`, `SUPPRESSION_LIFTED`, `MANUAL_SEND`, `RESEND`, `RECIPIENT_UNRESOLVED`, `NO_DELIVERABLE_RECIPIENT`.

**Rules**: append-only; no update/delete. Reminder history events require `reminder_id`, `recipient_id`, `channel`, `amount_snapshot`, `due_date_snapshot`, and `reminder_type`. Pre-reminder condition events (`RECIPIENT_UNRESOLVED`, `NO_DELIVERABLE_RECIPIENT`) require `condition`, `cycle_date`, `status`, `actor_system`, and `occurred_at`; they may omit reminder/recipient/channel/amount/due-date/type. History access is recorded in `ReminderAuditEvent`, not as a reminder history entry. Indexes: `(reminder_id, occurred_at)`, `(student_id, occurred_at)`, `(event_type, occurred_at)`, `(channel, occurred_at)`.

## 13. ReminderAuditEvent

Append-only security/accountability record. No amounts or contact details.

| Field | Type | Required | Notes |
|---|---|---:|---|
| id | UUID | Yes | PK |
| actor_user_id | UUID | No | Null for system |
| actor_role_context | string(100) | No | |
| action | string(80) | Yes | e.g. `REMINDER_MANUAL_SEND`, `REMINDER_RESEND`, `REMINDER_SUPPRESSED`, `REMINDER_HISTORY_VIEWED`, `REMINDER_AUDIT_VIEWED` |
| affected_entity_type | string(50) | Yes | |
| affected_entity_id | UUID | Yes | |
| student_id | UUID | No | |
| outcome | string(50) | Yes | |
| reason_code | string(80) | No | Safe code |
| correlation_id | string(100) | No | |
| occurred_at | timestamptz | Yes | |

**Rules**: append-only; no secrets or excessive PII. Indexes: `(student_id, occurred_at)`, `(action, occurred_at)`.

## 14. Derived FeeReminderWorklistItem

Not persisted. Derived from FEE-05 dues plus current reminder state. No editable balance.

| Field | Type | Notes |
|---|---|---|
| student_id | UUID | |
| student_name | string | |
| class_id / class_name | UUID / string | |
| academic_session_id / session_label | UUID / string | |
| total_outstanding | decimal(14,2) | Derived from source |
| currency | string | PKR |
| most_urgent_due_date | date | |
| due_state | enum | `NOT_YET_APPROACHING`, `APPROACHING`, `DUE_TODAY`, `OVERDUE`, `SETTLED`, `VOIDED`, `MISSING_DUE_DATE` |
| next_reminder_date | date | Null when no timed reminder |
| next_reminder_status | enum | Scheduled/queued/sent/delivered/partial/failed/cancelled/suppressed |
| last_reminder_outcome | string | |
| last_reminder_at | timestamptz | |
| deliverable_recipient_state | enum | `AVAILABLE`, `NO_EXTERNAL_RECIPIENT`, `NO_PORTAL_ACCOUNT`, `RESOLUTION_FAILED` |
| suppression_state | enum | `NONE`, `STUDENT_SUPPRESSED`, `OBLIGATION_SUPPRESSED` |
| data_issues | array | `MISSING_DUE_DATE`, `INVALID_DUE_DATE`, `NO_ACTIVE_OBLIGATION` |
| item_count | int | |

**Rules**: one row per student; total outstanding is the source total; item detail is available separately; missing/invalid due dates are flagged, not guessed.

## State Transitions

### FeeReminder

```text
SCHEDULED -> QUEUED -> SENT -> DELIVERED
                         \-> PARTIALLY_DELIVERED
                         \-> FAILED
SCHEDULED/QUEUED -> CANCELLED
SCHEDULED/QUEUED -> SUPPRESSED
FAILED -> QUEUED            (audited manual resend of failed recipients)
PARTIALLY_DELIVERED -> QUEUED (audited manual resend of failed recipients)
```

Rules:
- `DELIVERED` requires delivery confirmation for every external recipient; if only in-system is available, status is `SENT`.
- `PARTIALLY_DELIVERED` means at least one external recipient succeeded and at least one failed.
- `FAILED` means every external recipient failed (or no deliverable external recipient) and no external recipient succeeded. In-system availability may still be `SENT`.
- `CANCELLED`/`SUPPRESSED` cancel pending attempts; sent history is preserved.
- A duplicate manual send with no failed recipients is an audited no-op resend: it returns the existing reminder, creates no new delivery attempt, and does not change state or consume a cap slot.
- A sent reminder's snapshot fields are immutable.

### ReminderRecipient

```text
PENDING -> QUEUED -> SENT -> DELIVERED
                    \-> FAILED
PENDING/QUEUED -> SKIPPED
PENDING/QUEUED -> OPTED_OUT
FAILED -> QUEUED   (manual resend only)
```

### ReminderChannelAttempt

```text
QUEUED -> IN_PROGRESS -> ACCEPTED -> DELIVERED
                      \-> FAILED
                      \-> FAILED_TRANSIENT | FAILED_PERMANENT
QUEUED/IN_PROGRESS -> CANCELLED
```

- `ACCEPTED` provisionally stops fallback while no failure event exists; `DELIVERED` only on confirmation.
- A later delivery-failure event may move `ACCEPTED -> FAILED`; fallback resumes only when no other external channel has succeeded.
- `FAILED` after automatic retries are exhausted and fallback is exhausted, or permanent failure with no fallback.
- A manual resend may move `FAILED -> QUEUED` with a new attempt set.

### ReminderDeliveryAttempt

```text
QUEUED -> ACCEPTED -> DELIVERED
       \-> FAILED_TRANSIENT
       \-> FAILED_PERMANENT
       \-> CANCELLED
ACCEPTED -> FAILED_TRANSIENT | FAILED_PERMANENT
```

### OverdueSequence

```text
OPEN -> CLOSED
```

Closure reasons: `SETTLED`, `VOIDED`, `SUPERSEDED`, `NO_ACTIVE_OBLIGATIONS`.

### ReminderSuppression

```text
ACTIVE -> LIFTED
```

No delete. A lifted suppression remains in history.

## Relationships

- `FeeReminder` 1..* `ReminderObligation`.
- `FeeReminder` 1..* `ReminderRecipient`.
- `ReminderRecipient` 1..* `ReminderChannelAttempt`.
- `ReminderChannelAttempt` 1..* `ReminderDeliveryAttempt`.
- `OverdueSequence` 1..* `OverdueSequenceObligation`.
- `FeeReminder` 0..1 `OverdueSequence` (when overdue).
- `FeeReminder` 1..* `ReminderHistoryEvent`.
- `ReminderSuppression` is scoped to a student or obligation, independent of a single reminder.
- `ReminderRequest` links a staff command to its resulting reminder where applicable.

## Duplicate-Prevention and Integrity Summary

| Guard | Constraint |
|---|---|
| One reminder per student per cycle | `UNIQUE(FeeReminder.student_id, cycle_date)` |
| One recipient per reminder/type/ref | `UNIQUE(ReminderRecipient.reminder_id, recipient_type, recipient_ref)` |
| One channel attempt per recipient/channel | `UNIQUE(ReminderChannelAttempt.recipient_id, channel)` |
| One delivery target per reminder/channel/contact | `UNIQUE(ReminderChannelAttempt.reminder_id, channel, delivery_key)` |
| One attempt number per channel attempt | `UNIQUE(ReminderDeliveryAttempt.channel_attempt_id, attempt_no)` |
| One dispatch per idempotency key | `UNIQUE(ReminderDeliveryAttempt.dispatch_idempotency_key)` |
| One staff command per actor/key | `UNIQUE(ReminderRequest.actor_user_id, idempotency_key)` |
| One active suppression per scope | Partial unique index on student + obligation where `lifted_at IS NULL` |
| One active policy | Partial unique index on `is_active` where true |
| No duplicate overdue sequence start | `UNIQUE(OverdueSequence.student_id, business_key)` |

## Privacy and Retention Rules

- No raw guardian contact address is stored in reminder tables. `contact_ref` is opaque; `delivery_key` is a normalized hash; `masked_address` is display-only.
- Staff and student projections are separate. Staff history shows masked contacts; student projection shows no contacts or internal notes.
- Ordinary logs and errors contain IDs, statuses, and safe reason codes only.
- History/audit retention is at least 10 years or longer school policy. Cleanup jobs must not purge inside retention.
- Append-only triggers reject update/delete on history and audit. Sent reminder snapshot fields are protected by application rules and, where practical, a database trigger.

## Migration Notes

- Migration `0014_fee_reminders` creates only new tables, indexes, constraints, triggers, and the seeded policy row.
- No source table changes and no historical reminder backfill.
- Existing outstanding dues become eligible on the next cycle after enablement.
- Rollback before production is a schema rollback; after production, forward fixes preserve history/audit.
