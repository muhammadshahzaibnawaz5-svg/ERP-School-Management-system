# Research: Fee Reminders (FEE-09)

**Date**: 2026-12-07  
**Feature**: `specs/014-fee-reminders/spec.md`  
**Scope**: FEE-09 only. This research resolves the design choices needed for planning; it does not add product requirements.

## 1. Authoritative Dues and Snapshot Boundary

- **Decision**: Outstanding amount, due date, obligation identity, and settlement/void state come from the FEE-05 dues read model. Fee Reminders never calculates, edits, or stores an editable balance. At reminder creation it stores a snapshot of the covered obligations, total outstanding, most urgent due date, and due state for history and message content. At send time it re-reads the source and cancels or recalculates a pending reminder if the source changed.
- **Rationale**: FEE-05 owns dues; FEE-04 owns challans and void state. A local balance would become a second source of truth and could send stale or contradictory amounts. A snapshot is still required so history shows what was actually sent after later payments.
- **Alternatives considered**:
  - Query billing/collection tables directly: rejected; violates module ownership and bypasses FEE-05 derivation rules.
  - Store a reminder-owned balance: rejected; creates drift and a second financial truth.
  - Recompute history from current dues: rejected; history must preserve the amount at send time.

## 2. Reminder Cycle Definition and Consolidation

- **Decision**: A reminder cycle is one per student per school date. `FeeReminder` is unique on `(student_id, cycle_date)`. A cycle is triggered when any active obligation reaches its next approved reminder date. The reminder is classified by the most urgent due state and includes all active outstanding obligations for context. A less urgent trigger does not advance the most urgent overdue sequence's cadence or consume an overdue-cap slot. If the most urgent overdue sequence is capped, no reminder is generated even when another obligation triggers.
- **Rationale**: This guarantees one consolidated reminder per student per cycle, even when several items share a trigger date. It prevents multiple messages for multiple items and gives the scheduler a stable idempotency key. Any-trigger prevents a second obligation's approaching or due-date event from being silently skipped, while most-urgent classification and cap gating preserve the overdue cadence.
- **Alternatives considered**:
  - One reminder per obligation: rejected; creates duplicate messages and violates consolidation.
  - One reminder per global run for every student: rejected; a student with no trigger would receive unnecessary messages.
  - Most-urgent-only trigger: rejected; an overdue fee can suppress another fee's due-date event, contradicting FR-009 and SC-002.
  - Backfill all missed cycles: rejected; it would spam families and contradict the next-available-window rule.

## 3. Due-State and Trigger Algorithm

- **Decision**: Compute due state from the school date and each obligation's due date: `missing due date`, `settled`, `voided`, `overdue` (`due_date < school_date`), `due today` (`due_date = school_date`), `approaching` (`due_date - 7 <= school_date < due_date`), or `not yet approaching`. Exclude missing, settled, voided, and zero-outstanding obligations from timed reminders. Order active obligations by urgency (overdue > due today > approaching > not yet approaching), then due date, then stable obligation ID. Any active obligation's next reminder date can trigger the cycle:
  - approaching: `due_date - 7`; if the obligation became eligible inside the window, or the scheduled lead date was missed while the due date has not passed, use the next cycle date;
  - due: `due_date`; if the due-date window was missed and the fee is now overdue, recalculate to overdue at the next window rather than sending a retroactive due reminder;
  - overdue: `due_date + 7 * (overdue_count + 1)` for counts 0, 1, 2; if the cadence date was missed, use the next cycle date for the next ordinal.
  If the next reminder date is today or has passed and the obligation remains eligible, generate one consolidated reminder classified by the most urgent obligation. A less urgent trigger does not advance the most urgent overdue count or consume a cap slot. If the most urgent overdue sequence is capped, no reminder is generated. A missed window sends the next ordinal once, never a backfill.
- **Rationale**: The school time zone is authoritative. The algorithm is deterministic and idempotent, handles late eligibility without backdating, and ensures a second obligation's due-date event is not skipped while preserving the most urgent overdue cap.
- **Alternatives considered**:
  - Client-supplied date: rejected; FR-039 forbids it.
  - Most-urgent-only trigger: rejected; can skip a second obligation's due-date event and violate FR-009/SC-002.
  - Approaching reminder every day inside the window: rejected; the policy is one reminder at the lead time, then the due-date reminder.
  - Backfill all missed overdue reminders: rejected; would spam and contradict "next available window."

## 4. Overdue Sequences and the 3-Reminder Cap

- **Decision**: Model `OverdueSequence` plus `OverdueSequenceObligation` links. A new fee obligation, or a changed due date for an obligation, creates a new sequence. A partial payment does not create a sequence and does not reset the count. A settlement/void deactivates the obligation's link but does not reset the remaining sequence; if no active links remain, the sequence closes. Multiple open sequences are allowed. The most urgent open sequence is the one with the earliest active linked due date; the consolidated reminder is classified by that sequence and that sequence's count is used. Creating a new overdue reminder increments the selected sequence. A manual resend of the same reminder does not. A new manual send that creates a new cycle for the selected sequence counts and is rejected at 3.
- **Rationale**: This exactly preserves the clarified rules: partial payment does not reset, new due date/new obligation starts a new sequence, and the most urgent sequence's limit applies when multiple sequences exist.
- **Alternatives considered**:
  - One student-level overdue counter: rejected; cannot distinguish a new sequence from a partial payment.
  - Reset on partial payment: rejected by the clarification.
  - One open sequence per student: rejected; the spec explicitly allows multiple overdue sequences and says the most urgent sequence's limit applies.
  - Count only successful deliveries: rejected; failed attempts and retries are still the same reminder, and counting on creation prevents retry loops from generating extra cap slots.

## 5. Recipient Resolution, Consent, and Deduplication

- **Decision**: Resolve the student's active portal account for in-system delivery. Resolve each active, verified guardian with fee-reminder consent and no opt-out for external delivery. Use one preferred verified channel per guardian; if no preference, use the school channel order. Fallback follows the school order after the preferred channel, skipping unconfigured, unverified, or opted-out channels. Normalize contact values by channel and create at most one delivery target per reminder/channel/normalized contact. If guardians share a contact, one message is sent and the shared guardians are recorded as covered; duplicate attempts are marked skipped. If any linked guardian opted out of that contact, the shared contact is not used.
- **Rationale**: FEE-09 requires authoritative recipient resolution, consent/opt-out, one preferred channel, fallback only on failure, and normalized dedupe. Treating the normalized contact as the delivery target prevents two messages to the same address while preserving guardian coverage in history.
- **Alternatives considered**:
  - Send once per guardian even when contacts match: rejected; duplicate messages to the same address.
  - Guess or construct contacts from student data: rejected; FR-013 forbids inventing contacts.
  - Use all enabled channels simultaneously: rejected; one preferred channel, fallback only on failure.
  - Create a guardian portal: rejected; explicitly out of scope.

## 6. Channel Preference and Fallback

- **Decision**: The guardian's verified preferred channel is first. If absent, the school channel order applies. Fallback order starts after the preferred channel and follows the school order, skipping channels that are unconfigured in MSG-02, unverified for the guardian, or opted out. One successful external message per guardian per reminder stops all further fallback. Provider `ACCEPTED` provisionally stops fallback while no failure event exists; `DELIVERED` is recorded only on confirmation. A later delivery-failure event may move the attempt to `FAILED` and resume fallback only when no other external channel has succeeded.
- **Rationale**: This matches the clarified preferred/fallback rule and avoids duplicate successful messages. It also respects channel availability without inventing a new channel and does not treat provisional acceptance as final delivery.
- **Alternatives considered**:
  - Always use school order: rejected; ignores the guardian's verified preference.
  - Fallback after `ACCEPTED` without a failure event: rejected; would create a second successful message.
  - Parallel channel fan-out: rejected; duplicates and confusing outcomes.

## 7. Retry, Backoff, and Delivery Truthfulness

- **Decision**: Each external channel attempt gets an initial attempt plus up to 3 retries, with strictly increasing configured delays. Retries stay on the current channel. After retries are exhausted or a permanent failure occurs, create the next fallback channel attempt (which gets its own initial + 3 retries). A manual resend is a new audited attempt set and does not count toward the automatic retry cap. Record `ACCEPTED` when the provider accepts; record `DELIVERED` only on a delivery confirmation. A later delivery-failure event moves the attempt to `FAILED` and resumes fallback only when no other external channel succeeded. If all external channels fail, mark the external recipient failed and the reminder failed (or partially delivered if another external recipient succeeded). The in-system recipient may remain sent; the UI must show both truths.
- **Rationale**: FEE-09 requires increasing delays, fallback only after current-channel exhaustion, permanent failures not retried, and no false `DELIVERED`. Separating `ACCEPTED` from `DELIVERED` preserves truthfulness when the provider has no confirmation, and post-acceptance failures still get a fallback path.
- **Alternatives considered**:
  - Retry across channels immediately: rejected; violates "retry current channel before fallback."
  - Infinite retries: rejected; the policy is bounded and staff resend is required after exhaustion.
  - Treat `ACCEPTED` as `DELIVERED`: rejected; FR-018 forbids it.
  - Mark the reminder delivered because the portal shows it: rejected; in-system availability is not external delivery confirmation.

## 8. Manual Send and Resend

- **Decision**: An authorized staff member may manually send to a currently eligible student. The server recomputes the current cycle and most urgent due state. If a reminder exists for that cycle, the action is always recorded as an audited resend linked to that reminder: only failed recipients are re-queued, and if none failed it is a no-op resend that returns the existing reminder and sends nothing. If no reminder exists, create the cycle reminder, count it toward the overdue cap when applicable, and audit it. A resend never creates a new reminder or consumes another cap slot. A manual send to a suppressed student, a capped overdue sequence, or a student with no active obligation is rejected. A manual send with no deliverable recipient creates the reminder record with a no-recipient condition and does not send externally.
- **Rationale**: This implements the clarified manual-send rules while preserving the one-success-per-guardian rule and the overdue cap. It prevents staff from accidentally bypassing duplicate prevention.
- **Alternatives considered**:
  - Allow manual send to bypass the cap: rejected by the clarification.
  - Create a new reminder for a duplicate manual send: rejected; would duplicate. Returning a hard conflict for every duplicate manual send is also rejected; FR-022 requires it to be treated as a resend, though a no-op resend may return the existing result.
  - Allow resend after `DELIVERED`: rejected; would create a second successful external message in the same cycle.
  - Reject manual send when no recipient exists: rejected; the spec says staff may send to any eligible student and the worklist should show the no-recipient condition.

## 9. Suppression

- **Decision**: Authorized staff may suppress a student or a specific obligation with a mandatory reason. Student suppression stops all reminders; obligation suppression excludes that obligation and lets other obligations govern. Pending reminders are cancelled; future cycles do not generate; sent history remains. Suppression pauses reminder generation and does not close, reset, or replace an overdue sequence; after lift, the same sequence resumes with its existing count. Suppression is lifted only by an authorized action with a reason. Suppression does not change dues or payment state.
- **Rationale**: FEE-09 requires suppression with a recorded reason and stop behavior. Scoping to student or obligation matches the requirement and avoids over-suppressing unrelated fees.
- **Alternatives considered**:
  - Delete pending reminders: rejected; history/audit must remain.
  - Suppress only at student level: rejected; the spec allows obligation-level suppression.
  - Treat suppression as a fee adjustment: rejected; it is a reminder preference, not a financial change.

## 10. Idempotency, Concurrency, and Queueing

- **Decision**: Use unique `(student_id, cycle_date)` for reminders; unique `(reminder_id, recipient_type, recipient_ref)` for recipients; unique `(reminder_id, channel, delivery_key)` for channel attempts; unique `(channel_attempt_id, attempt_no)` and a unique dispatch idempotency key for delivery attempts; unique `(actor_user_id, idempotency_key)` for staff commands. Use a PostgreSQL-backed lease queue with `FOR UPDATE SKIP LOCKED`, lease owner/expiry, and bounded batches. Workers re-check reminder state before dispatch. Repeated scheduler ticks and manual requests return the existing result or a conflict.
- **Rationale**: These constraints make duplicate prevention structural, not merely application logic. PostgreSQL leasing avoids a new infrastructure dependency and works at the 5,000-student scale. Lease expiry makes crashes recoverable.
- **Alternatives considered**:
  - Application-only duplicate checks: rejected; race-prone.
  - Redis queue: rejected; additional operational complexity and a second consistency boundary.
  - One global lock for the whole cycle: rejected; serializes work and risks long-held locks.
  - In-memory retry timers: rejected; lost on restart.

## 11. Send-Time Re-Check and Stale Data

- **Decision**: Before every dispatch, re-read the current dues. If no longer eligible, cancel pending attempts and record the reason. If the amount/due date changed and no recipient has been sent, recalculate the pending snapshot. If a recipient has already been sent, do not edit the sent content; cancel remaining queued attempts as superseded and let the next cycle use current data. A cancelled reminder cannot be sent by a stale retry. A sent reminder is never edited.
- **Rationale**: FEE-09 requires no stale amount/due date and no editing of sent messages. This rule prevents inconsistent messages to different recipients of the same reminder.
- **Alternatives considered**:
  - Trust the generation-time snapshot at send: rejected; can send stale data.
  - Recalculate and send a different amount to remaining recipients: rejected; inconsistent with already-sent recipients and confusing.
  - Edit sent history: rejected; history is immutable.

## 12. History and Audit

- **Decision**: Maintain append-only `ReminderHistoryEvent` and `ReminderAuditEvent`. History records reminder, student, covered obligations, amount/due-date snapshots, type, cycle, recipient, masked channel, channel, status, scheduled/sent/delivery times, failure reason, actor/system, and correlation. Audit records actor/system, role context, action, affected student/entity, outcome, reason code, correlation, and timestamp. Ordinary users cannot update/delete. History access and audit-evidence access are authorized and audited where supported. History filters: student, class, session, date range, type, channel, status.
- **Rationale**: FEE-09 requires proof of what was scheduled/sent/failed, immutability, filtering, and audit of sensitive actions. Separating operational history from security audit keeps each purpose clear and privacy-minimal.
- **Alternatives considered**:
  - Mutable status rows only: rejected; loses evidence and violates append-only history.
  - Put full message content in audit: rejected; privacy exposure.
  - Delete cancelled reminders: rejected; history must preserve them.

## 13. Permissions and Scope

- **Decision**: Propose staff permissions `fee.reminder.view`, `fee.reminder.view_all`, `fee.reminder.send`, `fee.reminder.suppress`, and `fee.reminder.audit.view`. Use the existing `student.fee_reminders.view` for the portal read. Map all keys to the existing ROL catalog; do not create roles. Scope dimensions: school/campus, academic session, class, student, and verified guardian/student link. School-wide access requires `fee.reminder.view_all`; otherwise the query is scoped. Deny by default. Manual send/resend requires `fee.reminder.send`; suppression requires `fee.reminder.suppress`; audit evidence requires `fee.reminder.audit.view`.
- **Rationale**: This follows ROL ownership and least privilege. It separates viewing, sending, suppressing, and audit evidence. The portal already defines the student capability.
- **Alternatives considered**:
  - One broad `fee.reminder.manage` permission: rejected; violates least privilege.
  - New product roles: rejected; ROL owns roles.
  - Client-side hiding only: rejected; server enforcement is mandatory.
  - Let guardians use the portal: rejected; no guardian portal.

## 14. Privacy and Contact Handling

- **Decision**: Store opaque contact references, normalized contact hashes, and masked addresses; never store raw guardian addresses in reminder tables. MSG-02 resolves the opaque reference through the contact directory at dispatch time. Do not write raw contacts or sensitive message content to ordinary logs/errors. Use separate staff and student DTOs. Staff worklists show masked contacts only where needed. External content contains only student identity/approved reference, outstanding amount, due date, due state, school name, and a concise contact instruction. Audit contains no amounts or contacts. Retention is at least 10 years or longer school policy.
- **Rationale**: FEE-09 requires privacy, minimization, masking, and no cross-student exposure. Keeping raw contacts with the owning directory reduces breach and log exposure.
- **Alternatives considered**:
  - Store full contact snapshots for convenience: rejected; duplicates PII and increases exposure.
  - Include full fee history in external messages: rejected; over-sharing.
  - Use student name plus all fee item descriptions: rejected; minimize external detail.

## 15. Student Portal Read Model

- **Decision**: Expose a closed read-only projection for STU-03 with reminder ID, type, amount, currency, due date, due state, school name, concise instruction, available time, and status. The portal uses its existing `student.fee_reminders.view` permission and resolves the student server-side. The existing FEE-05 `fees-read` contract remains the dues source; the reminder projection is additive and does not replace it. No payment, challan, receipt, adjustment, or waiver action is exposed.
- **Rationale**: STU-03 owns presentation; Fee Reminders owns reminder records. A separate projection keeps the portal from reading reminder tables and preserves the informational-only rule.
- **Alternatives considered**:
  - Put reminder fields into the existing dues contract: rejected; mixes dues and reminder lifecycle and changes an existing source contract unnecessarily.
  - Let the portal query reminder tables: rejected; violates ownership.
  - Add guardian portal access: rejected; out of scope.

## 16. Failure Handling, Recovery, and Observability

- **Decision**: Stop generation on unavailable/malformed dues; record a failed run and alert staff. If recipient resolution fails, do not send externally; record the condition and show it. Skip unconfigured channels. Isolate failures per student/recipient/channel. Resume workers idempotently after interruption. Cancel queued attempts on cancellation/suppression so stale retries cannot send. Emit structured logs and metrics for candidates, generated, sent, accepted, delivered, failed, retried, fallback, suppressed, no-recipient, queue backlog, source latency, and provider errors. Use correlation IDs. Encrypted backups cover history/audit; restore drills are release evidence.
- **Rationale**: FEE-09 requires no false success, partial-failure isolation, idempotent recovery, and staff visibility. Observability makes failures actionable without exposing PII.
- **Alternatives considered**:
  - Continue with partial dues data: rejected; could send wrong amounts.
  - Fail the whole cycle on one recipient: rejected; violates isolation.
  - Silent retries: rejected; staff need failure visibility.
  - Log full payloads for debugging: rejected; privacy risk.

## 17. Migration and Rollout

- **Decision**: Add migration `0014_fee_reminders` with new tables, indexes, constraints, append-only triggers, and a seeded policy row. Do not alter source tables. Do not backfill historical reminders. Existing outstanding dues become eligible on the next cycle. Enable only after the dues read, recipient directory, MSG-02 capabilities/dispatch/confirmation, STU-03 read adapter, ROL mapping, and Settings values are available. Roll back before production by schema rollback; after production use forward fixes to preserve history/audit.
- **Rationale**: This keeps the feature additive and avoids rewriting source-owned data. No backfill prevents fabricated history.
- **Alternatives considered**:
  - Backfill reminders for past due dates: rejected; would create false history and spam.
  - Change billing/collection tables: rejected; not owned by FEE-09.
  - Hard-delete on rollback after production: rejected; retention and audit integrity.

## 18. Testing Strategy

- **Decision**: Test-first suites:
  - Unit: due-state classification, cycle trigger, most-urgent ordering, consolidation, overdue sequence/cap, recipient preference/fallback, retry/backoff, suppression, permissions, masking.
  - Integration: Prisma constraints, append-only triggers, transaction rollback, queue leasing, source adapter failures, policy seed.
  - Contract: OpenAPI/JSON-Schema conformance for staff API, dues read, recipient read, MSG-02 dispatch/delivery/capabilities, portal read, domain events.
  - Concurrency: repeated scheduler ticks, two manual sends, shared-contact dedupe, retry vs cancellation, worker crash/lease expiry, duplicate dispatch idempotency.
  - E2E: worklist filters, manual send/resend, suppression, history, portal own-only view, no payment action.
  - Security: IDOR, cross-student denial, permission matrix, audit-evidence access, no raw contact in responses/logs.
  - Accessibility: keyboard, labels, focus, errors, non-color status, responsive layouts, 200% text/400% reflow.
  - Performance: 5,000-student cycle <= 10 minutes, worklist p95 <= 800 ms, 500-event history <= 5 s, 95% external acceptance in window.
  - Operations: backup/restore, retention cleanup, append-only preservation, scheduler/worker recovery.
- **Rationale**: These suites map directly to FEE-09 success criteria and constitution gates.
- **Alternatives considered**:
  - Unit-only coverage: rejected; concurrency, provider, and privacy failures are integration-level.
  - In-memory database: rejected; PostgreSQL constraints/locks are part of the design.
  - Manual-only accessibility checks: rejected; automated plus manual evidence is required.

## 19. Performance and Scale

- **Decision**: Bulk-read candidates by school date/class/session, batch reminder creation in bounded transactions, use covering indexes for worklist/history, lease delivery in bounded batches, rate-limit provider concurrency, and schedule retries asynchronously. Targets: 5,000-student cycle initial generation/dispatch <= 10 minutes; worklist p95 <= 800 ms; 500-event history <= 5 s; 95% external acceptance within the send window; scheduler re-check <= 5 minutes during the window.
- **Rationale**: The spec's SC-010 and the school scale require batched reads/writes and non-blocking delivery. The design avoids N+1 source calls and long global locks.
- **Alternatives considered**:
  - Per-student synchronous generation: rejected; too slow and fragile.
  - One giant transaction: rejected; lock contention and long rollback risk.
  - Synchronous provider calls in the cycle: rejected; provider latency would block generation.

## 20. Resolved Unknowns

All technical unknowns are resolved by the decisions above. There are no remaining `NEEDS CLARIFICATION` items. The only deferred configuration values are school-configured operational values explicitly allowed by the spec: exact daily send window, exact increasing backoff intervals, enabled channel subset, and retention longer than ten years. Their absence blocks only the affected behavior; the system must not guess them.
