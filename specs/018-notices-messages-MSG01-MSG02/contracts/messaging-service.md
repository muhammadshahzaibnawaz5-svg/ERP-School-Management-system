# Messaging Service Contract

This contract is provider-neutral and describes the application boundary for UI clients and future modules such as fee reminders or events. It does not select providers or expose provider APIs.

## Commands

### Create or update draft

Input: message kind, title/body or active template version, audience definition, selected channels, PTM detail when applicable, requested send time, actor scope, and request id.

Behavior: authenticate and authorize; validate template, placeholders, audience scope, PTM fields, channel enablement, limits, and schedule. Return the draft reference and validation issues without resolving out-of-scope recipients.

### Preview

Input: draft reference and actor context.

Output: per-channel rendered preview, audience total, eligible/excluded/no-contact/invalid/withdrawn counts, and non-sensitive validation issues. No delivery work is created.

### Submit/send/schedule

Input: message reference, expected version, send mode/time, actor context, request id.

Behavior: re-check authorization and all validation; require independent approval for whole-school/all-staff; resolve and freeze the audience/contact snapshot; create deliveries and outbox work atomically; return message state and correlation reference. Repeated request IDs or equivalent idempotency keys return the existing result.

### Retry or resend

Input: delivery reference, action (`retry` or `resend`), reason, actor context, request id.

Behavior: authorize, require corrected eligibility for retry, preserve prior attempts, append a new attempt lineage, and prevent an implicit duplicate send.

### Cancel/withdraw

Input: message or notice reference, reason where required, actor context, request id.

Behavior: cancel pending work before acceptance; leave accepted deliveries Sent. Withdrawal removes board visibility while retaining history and does not recall channel sends.

## Queries

- Template versions and activation history within scope.
- Message list/detail with lifecycle, approval, audience summary, and delivery summary.
- Delivery list with masked contacts unless the grant permits send/fix detail.
- Authenticated notice board filtered to the reader's snapshotted audiences.
- History/audit reconstruction for explicitly authorized reviewers.

## Error contract

Return stable application categories such as `FORBIDDEN`, `VALIDATION_FAILED`, `OUT_OF_SCOPE`, `NO_ELIGIBLE_RECIPIENTS`, `CHANNEL_UNAVAILABLE`, `APPROVAL_REQUIRED`, `CONFLICT`, `DUPLICATE_REQUEST`, and `INVALID_STATE`. Messages must be corrective and non-sensitive; they must not disclose record existence, message content, contacts, or provider credentials.

## Security and observability

Every command re-checks permission/scope server-side and emits an audit event for sensitive actions and denials. Correlation IDs may appear in diagnostics; message bodies, recipient contacts, and consent details must not appear in ordinary logs.
