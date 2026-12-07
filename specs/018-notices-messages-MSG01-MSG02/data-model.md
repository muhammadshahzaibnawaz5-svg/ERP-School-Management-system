# Data Model: Notices and Messages

The messaging module owns the entities below. Student, guardian, staff, class, teacher assignment, school settings, permissions, and channel configuration remain authoritative in their owning modules and are referenced through stable identifiers.

## Message Template

Reusable definition with `template_id`, name, description, supported channels, email subject where applicable, active/deactivated state, current version, creator, and timestamps. Templates are never deleted. Activation requires non-empty text, valid placeholders, channel limits, and required email subject.

## Template Version

Immutable content snapshot with `template_version_id`, template reference, monotonically increasing version, body, subject, supported channels, placeholder set, actor, change time, and activation state. A sent or in-progress message references the exact version and is unaffected by later edits. Concurrent saves use optimistic conflict detection so one save creates the next version.

## Message

Authored notice or PTM message with `message_id`, kind, title, body or rendered-content reference, template version, audience definition, selected channels, author, permission scope, lifecycle state, approval context, scheduled/actual times, audience snapshot reference, delivery summary, and creation time. Lifecycle is constrained to the transitions in FR-024. Sent content is immutable; corrections create a new message linked to the prior one.

## PTM Detail

Required for PTM messages: meeting date, start time, location, selected class, assigned teacher, optional correction link to an earlier PTM message, and change reason. Validation requires an active class, current-session consistency, assigned teacher, valid future time when scheduled, and non-empty location. PTM audience is the selected class's verified guardians plus students with accounts.

## Audience Snapshot

Frozen send-time resolution with `snapshot_id`, audience definition, school/scope, roster references/version, resolved recipient entries, exclusions by reason, per-channel counts, resolution time, and correlation reference. It freezes recipient identity and contact values at send start; later roster/contact changes affect only future messages.

## Recipient Snapshot

A private, message-local addressee record containing recipient reference, role context, relationship reference, normalized contact values needed for selected channels, consent evidence needed for WhatsApp, eligibility and exclusion reason, and student-specific rendering key where applicable. Full contacts are masked outside authorized send/fix views.

## Delivery Record

One recipient/channel outcome with `delivery_id`, message/version and snapshot references, recipient reference, channel, contact snapshot reference, stable idempotency key, status (`Pending`, `Sent`, `Failed`, `Not Deliverable`, `Cancelled`), attempt count, first/last attempt times, acceptance time, retry eligibility, provider reference, non-sensitive failure class, and resend lineage. Unique constraint: one automatic delivery per message version, snapshot, recipient, and channel.

## Delivery Attempt

Append-only attempt with `attempt_id`, delivery reference, attempt number, trigger (`automatic`, `manual_retry`, `manual_resend`), actor/worker, start/completion time, provider correlation, normalized result, non-sensitive failure reason, and acceptance time where applicable. Maximum automatic attempts are three within 15 minutes; earlier attempts remain unchanged.

## Outbox Dispatch

Durable work item created atomically with the message send transaction. Contains delivery reference, claim lease, next-attempt time, attempt type, status, worker correlation, and last error category. Claiming is safe under concurrent workers; completion is idempotent.

## Consent Record

Reference to authoritative recipient/channel consent with state, source, recorded time, withdrawal time, and actor. WhatsApp requires recorded opt-in. Email and SMS do not require recorded opt-in under this feature, but a recorded withdrawal for any channel makes that channel Not Deliverable.

## Approval Decision

Whole-school/all-staff approval record with message reference, approver, decision, rejection reason where applicable, timestamp, and permission context. Approver must differ from author; no count-based approval threshold exists.

## Audit Event

Append-only event for authoring, template changes, approval, audience resolution, scheduling, send start, each attempt, retry/resend, cancellation, withdrawal, history access, and denied sensitive action. Stores actor/trigger, permission context, timestamp, affected entity/version, outcome, reason, audience summary where needed, and correlation reference. It excludes message bodies and contact detail.

## State and summary rules

- `Sent` means only that the configured channel accepted the submission.
- `Completed` requires every delivery to be `Sent` or `Cancelled`; `Partially Failed` requires at least one success and at least one failure/not-deliverable; `Failed` means none succeeded; a message cannot be complete while any delivery is pending.
- Permanent contact, consent, disabled-channel, or policy errors are `Not Deliverable` and are never automatically retried.
- Cancellation changes only not-yet-accepted deliveries; accepted deliveries remain `Sent`.
- Notice-board visibility uses the snapshotted audience and authenticated reader scope; withdrawal hides the notice but never recalls an accepted channel send.
