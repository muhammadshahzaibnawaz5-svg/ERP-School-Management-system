# Quickstart / Validation Guide: Fee Reminders

**Feature**: `specs/014-fee-reminders`  
**Date**: 2026-12-07  
**Scope**: FEE-09 only. This guide validates reminder eligibility, timing, recipient resolution, delivery, duplicate prevention, failure handling, history/audit, privacy, and portal display. It does not validate billing, collection, payments, receipts, adjustments, or new messaging providers.

## Prerequisites

- Node.js 24 LTS, npm workspaces, Docker (PostgreSQL 16).
- Existing FEE-01-FEE-05 data: academic session `2026-2027`, classes, enrolled students, issued non-void challans with due dates, and current dues.
- Existing source contracts verified by the T008a-T008i verification tests: FEE-05 bulk dues read, Admission/Student recipient directory, MSG-02 capabilities/dispatch/confirmation, STU-03 read adapter, ROL permission mapping, and Settings values. Missing contracts block implementation.
- Existing Admission/Student data: active student portal accounts, verified guardian links, consent/opt-out flags, and opaque contact references.
- MSG-02 sandbox configured for at least two of SMS, email, and WhatsApp. Delivery confirmation is available for at least one channel; at least one channel is intentionally disabled to test capability skipping.
- Settings: school time zone `Asia/Karachi`, PKR, base locale, daily send window `09:00-11:00`, strictly increasing backoff values (for example 60 s, 300 s, 900 s), and retention >= 10 years.
- Operations: approved RPO/RTO and backup frequency. If they are missing, the release gate fails.
- ROL-configured test users:
  - `fee.admin` - `fee.reminder.view`, `fee.reminder.view_all`, `fee.reminder.send`, `fee.reminder.suppress`
  - `accountant` - `fee.reminder.view`, `fee.reminder.send` within class scope
  - `finance.admin` - `fee.reminder.view`, `fee.reminder.view_all`, `fee.reminder.send`, `fee.reminder.suppress`, `fee.reminder.audit.view`
  - `principal` - view/send/suppress/audit where granted
  - `viewer` - `fee.reminder.view` only
  - `auditor` - `fee.reminder.audit.view` only
  - `student` - `student.fee_reminders.view` and own portal account
  - `guardian` - verified external contact with consent
- A test clock or fixture date override for the school date. The application must still use the server/school time zone, not a client-supplied date.

## Setup

1. Install dependencies: `npm install`
2. Start local services: `docker compose up -d postgres`
3. Apply migrations: `npx prisma migrate deploy` (includes `0014_fee_reminders`)
4. Seed fixtures: `npm run seed -- fee-reminders`
5. Start the API and web app: `npm run dev`
6. Open the staff app and sign in as each test user. Open the student portal as `student`.

## Automated Verification

| Command | What it proves |
|---|---|
| `npm run test:unit -- fee-reminders` | Due-state classification, cycle trigger, consolidation, overdue sequence/cap, recipient preference/fallback, retry/backoff, suppression, masking, permission guards |
| `npm run test:integration -- fee-reminders` | Prisma constraints, append-only triggers, transaction rollback, queue leasing, source adapter failures, policy seed |
| `npm run test:contract -- fee-reminders` | OpenAPI/JSON-Schema conformance for staff API, dues read, recipient read, MSG-02 dispatch/delivery/capabilities, portal read, and domain events |
| `npm run test:concurrency -- fee-reminders` | Repeated scheduler ticks, concurrent manual sends, shared-contact dedupe, retry-vs-cancellation, worker crash/lease expiry, duplicate dispatch idempotency |
| `npm run test:e2e -- fee-reminders` | Worklist filters, manual send/resend, suppression, history, portal own-only view, no payment action |
| `npm run test:a11y -- fee-reminders` | Keyboard, labels, focus, errors, non-color status, responsive layouts, 200% text/400% reflow |
| `npm run test:security -- fee-reminders` | IDOR, cross-student denial, permission matrix, audit-evidence access, no raw contact in responses/logs |
| `npm run test:performance -- fee-reminders` | 5,000-student cycle, worklist p95, 500-event history, external acceptance target |
| `npm run test:operations -- fee-reminders` | Backup/restore, retention cleanup, append-only preservation, scheduler/worker recovery |

All database, concurrency, and delivery-state tests must run against PostgreSQL (Testcontainers or Compose), not an in-memory substitute.

## End-to-End Scenarios

### S1 - Worklist eligibility and due states

1. Create students with: unpaid future fee, approaching-due fee, due-today fee, overdue fee, partially paid fee, fully paid fee, voided-only fee, zero-outstanding fee, and missing-due-date fee.
2. Sign in as `fee.admin` and open the fee reminder worklist.
3. Filter by class, session, due state, reminder status, and date range.
4. Open one student's detail.

**Expected**: Exactly the eligible students appear; paid/voided/zero-outstanding are absent; missing due date is flagged as a data issue, not guessed; multiple items appear once per student with total outstanding and most urgent due date/state; no edit affordance exists.

### S2 - Approaching-due generation and consolidation

1. Set a student's fee due date to school date + 7.
2. Run the scheduler tick inside the send window.
3. Add a second outstanding fee with a different due date.
4. Run the same tick again.
5. Inspect the reminder, recipients, and history.

**Expected**: One approaching reminder per student for the cycle; one in-system recipient and one external recipient per eligible guardian; no duplicate on the repeated tick; the reminder lists all outstanding items without double-counting; the most urgent due state classifies the reminder.

### S3 - Due-date and overdue cadence, cap

1. Move the school date to the due date and run the cycle.
2. Advance one week at a time and run the cycle three more times while the fee remains unpaid.
3. Run a fifth overdue cycle.
4. Inspect history and the worklist.

**Expected**: Due-date reminder on the due date; weekly overdue reminders 1, 2, and 3; no fourth overdue reminder; the cap is visible; the next reminder status shows capped/stopped; history preserves each reminder and amount snapshot.

### S3a - Overdue fee plus another fee due today

1. Create fee A overdue with its next overdue cadence five days away.
2. Create fee B due today for the same student.
3. Run the cycle twice.
4. Inspect the reminder and fee A's overdue sequence.

**Expected**: Exactly one reminder is generated today; it is classified `OVERDUE`; fee B is included as a covered obligation; fee A's overdue count is unchanged; the second tick creates no duplicate. Advance to fee B's next date and assert the expected next cycle.

### S4 - Partial payment and new sequence

1. On an overdue fee, record a partial payment through FEE-05.
2. Run the next overdue cycle.
3. Change the due date through the owning billing/collection flow.
4. Run the next cycle.
5. Add a new fee obligation.
6. Run the next cycle.

**Expected**: The partial payment updates the outstanding amount but does not reset the overdue count; the changed due date starts a new overdue sequence with its own count; the new obligation starts a new sequence; the prior sequence and count remain in history.

### S5 - Recipient resolution, consent, opt-out, duplicate contacts

1. Prepare one student with an active portal account and three guardians: one preferred email, one preferred SMS with email fallback, one opted out.
2. Prepare two guardians who share the same normalized email.
3. Run the cycle.
4. Inspect recipients, masked contacts, and history.

**Expected**: Student gets in-system reminder; consenting guardians get one preferred channel each; opted-out guardian gets no external message; shared contact gets one message and both guardians are recorded as covered; duplicate channel attempts are skipped; no raw contact appears in staff responses or logs.

### S6 - Preferred channel, retry, fallback

1. Configure the preferred email channel to return a transient failure twice, then accept.
2. Configure the SMS fallback to accept.
3. Run the delivery worker and advance the test clock through the configured backoff.
4. Inspect attempts.

**Expected**: Initial email attempt plus retries with strictly increasing delays; email accepts before fallback, so SMS is not used; if email exhausts retries, SMS fallback is attempted and one successful external message is recorded; no duplicate reminder.

### S7 - Permanent failure, exhaustion, staff resend

1. Configure the preferred channel to return a permanent invalid-contact failure.
2. Configure all remaining enabled channels to fail transiently through their retry limits.
3. Run the worker to exhaustion.
4. Sign in as `fee.admin` and resend the failed recipient.
5. Repeat the resend request with the same `Idempotency-Key`.

**Expected**: Permanent failure is not retried on that channel; fallback proceeds; after all channels/retries are exhausted the recipient/reminder is `FAILED` with a safe reason; staff can resend; the resend is audited and does not create a new reminder or consume an overdue-cap slot; repeated request returns the original outcome.

### S8 - Manual send, duplicate, and resend rules

1. As `accountant`, manually send to an eligible student with no reminder for the current cycle.
2. Repeat the same request with the same idempotency key.
3. Make a second manual send to the same student/cycle with a different key.
4. Make the same student's preferred channel fail, then manually send again.
5. Manually send to a student whose most urgent overdue sequence is at the 3-reminder cap.
6. Manually send to a suppressed student.

**Expected**: First send creates one reminder and counts toward the cap; replay returns the same result; the second send is an audited no-op resend linked to the same reminder (`NO_FAILED_RECIPIENTS`) because no recipient failed; after a failure, the next manual send re-queues only failed recipients; capped and suppressed students return `422` with a safe code; no new reminder or duplicate external message is created.

### S9 - Suppression and lift

1. As `finance.admin`, suppress a student with a reason.
2. Run the cycle.
3. Lift the suppression with a reason.
4. Run the next cycle.
5. Repeat with an obligation-level suppression on one of two obligations.

**Expected**: No reminder while suppressed; pending reminders cancelled; history shows suppression and lift; after lift, the next cycle resumes the same overdue sequence with its existing count; obligation-level suppression excludes only that obligation and lets the other govern; dues are unchanged.

### S10 - Idempotency, concurrency, and shared contacts

1. Run two scheduler ticks concurrently for the same school date.
2. Submit two manual sends for the same student/cycle concurrently.
3. Create two guardians with the same normalized contact and run the cycle.
4. Kill a delivery worker after it leases a channel attempt; let the lease expire; start another worker.
5. Replay the same MSG-02 dispatch ID.

**Expected**: One reminder per student/cycle; one recipient per delivery target; one channel attempt per recipient/channel; one successful external message per shared contact; the expired lease is resumed without duplicate dispatch; replay returns the same logical result.

### S11 - Send-time stale-data safety

1. Generate a reminder for an approaching fee.
2. Before the worker sends, fully pay the fee.
3. Run the worker.
4. Repeat with a partial payment that changes the amount before any recipient is sent.
5. Repeat with a due-date change after one recipient has already been sent.

**Expected**: Fully paid/voided pending reminder is cancelled with a reason; no stale amount is sent. Partial payment before any send recalculates the pending snapshot. If a recipient was already sent, the sent content is not edited; remaining queued attempts are cancelled as superseded; the next cycle uses current data.

### S12 - History, audit, privacy, permissions

1. Generate successful, failed, cancelled, suppressed, and retried reminders.
2. As `viewer`, open history and confirm no send/suppress controls.
3. As `accountant` scoped to one class, request another class's student/history and a school-wide list.
4. As `auditor`, read audit evidence; then read it without `fee.reminder.audit.view`.
5. Inspect API responses and logs for raw contacts or message bodies.

**Expected**: History shows recipient, masked channel, status, amount snapshot, due date, timestamps, failure reason, actor/system, correlation; no event can be edited/deleted; scoped users are denied cross-class and school-wide access; audit evidence requires the permission and appends `REMINDER_AUDIT_VIEWED`; no raw contacts or sensitive message content appear in responses/logs.

### S13 - Student portal own-only view

1. Sign in as `student` with own reminders.
2. Confirm the portal shows type, amount, due date, due state, school name, and concise instruction.
3. Attempt to access another student's reminder by changing a client identifier.
4. Confirm no payment, challan, receipt, adjustment, or waiver action exists.
5. Simulate an external delivery failure and confirm the portal does not claim external delivery.

**Expected**: Only own reminders are visible; server-side identity is authoritative; another student's data is denied; the view is informational only; portal availability is not presented as external delivery confirmation.

### S14 - Time zone, send window, midnight, DST

1. Set the school time zone and send window in Settings.
2. Run the scheduler just before, at, and after the window.
3. Move the fixture clock across local midnight.
4. Run the cycle during a DST transition if the configured zone observes it.

**Expected**: The school time zone decides the calendar day and window; no client date is used; a reminder outside the window moves to the next available window and recalculates its type; no duplicate is created; midnight/DST boundaries are deterministic.

### S15 - Performance and scale

1. Seed 5,000 students, 100 classes, 10 sessions, and up to 50 outstanding items per student.
2. Run a full cycle with a mix of recipients and failures.
3. Measure generation/dispatch time, worklist p95, and 500-event history time.

**Expected**: Initial generation and dispatch <= 10 minutes; worklist p95 <= 800 ms; 500-event history <= 5 s; at least 95% of external reminders with a valid guardian are accepted by the preferred or fallback channel within the send window; one failure does not block successful students.

### S16 - Backup, restore, retention

1. Confirm encrypted backups include reminders, recipients, channel attempts, delivery attempts, history, audit, and policy.
2. Restore into a clean environment and verify row counts, statuses, and append-only rows.
3. Restore to a point within the approved RPO and complete the restore within the approved RTO.
4. Confirm ordinary cleanup jobs cannot purge history/audit inside the retention period.
5. Confirm no raw contact appears in backup metadata or ordinary logs.

**Expected**: Restore preserves reminder and audit integrity within the approved RPO/RTO; retention is at least 10 years or the longer school policy; no duplicate or false sent state appears after recovery. Missing or unapproved RPO/RTO fails the release gate.

### S17 - Accessibility and UX

1. Complete worklist review, manual send, resend, suppression, and history filtering with keyboard only.
2. Check programmatic labels, error associations, visible focus, and status not conveyed by color alone.
3. Test supported viewports, 200% text enlargement, and 400% reflow.
4. Run automated accessibility checks and a manual screen-reader pass.

**Expected**: All controls are keyboard operable; labels/errors are programmatic; focus is visible; status has text/icon meaning; layouts remain usable; no hidden required action or horizontal page scroll except a labeled table region.

## Validation Matrix

| Case | Expected |
|---|---|
| Student has no outstanding non-voided fee | Not eligible; no reminder |
| Fee fully paid/voided/zero-outstanding | Excluded; pending reminder cancelled |
| Missing or invalid due date | No timed reminder; data issue surfaced |
| Multiple items, same student | One consolidated reminder per cycle; total outstanding; most urgent due date/state |
| Approaching at 7 days | One approaching reminder |
| Becomes eligible at 3 days before due | Next cycle sends approaching; no backdate |
| Due date today | Due reminder; not approaching |
| Becomes eligible after due date | Overdue classification; no retroactive approaching |
| Partial payment | Amount updates; overdue count unchanged |
| New due date/new obligation | New overdue sequence with its own 3-reminder limit |
| Fourth overdue cycle | No reminder; cap visible |
| Student suppressed | No reminder; pending cancelled; history preserved |
| Obligation suppressed | Only that obligation excluded; other obligations may govern |
| No portal account | No in-system recipient; external may still send |
| No verified/consenting guardian | No external message; worklist shows no deliverable recipient |
| Guardian opted out | No external message; in-system remains where available |
| Shared normalized contact | One message; guardians recorded as covered; duplicate attempts skipped |
| Preferred channel fails transiently | Retry current channel with increasing delays |
| Preferred channel permanent failure | No retry on that channel; fallback if available |
| All channels/retries exhausted | Recipient/reminder failed; staff resend required; no duplicate success |
| Provider accepts, no delivery confirmation | Status `SENT`, never `DELIVERED` |
| Duplicate scheduler tick | Existing reminder returned; no duplicate |
| Concurrent manual sends | One reminder; one success; clear conflict/replay |
| Manual send at overdue cap | `422`; no new cap slot |
| Duplicate manual send, no failed recipients | Audited no-op resend; existing reminder; no new message or cap slot |
| Manual resend of failed reminder | Same reminder; audited; no additional cap slot |
| Resend of delivered/sent recipient | No new message; no second successful message |
| Payment between generation and send | Pending cancelled/recalculated; no stale amount |
| Amount changes after send | Sent content unchanged; next cycle uses current amount |
| Staff without `fee.reminder.send` | Denied server-side |
| Scoped user requests school-wide data | Denied; no data disclosed |
| Student requests another student's reminder | Denied; no data disclosed |
| Audit evidence without permission | Denied |
| Raw contact in response/log | Test failure; privacy violation |
| History edit/delete | Rejected by append-only protection |
| Retention cleanup inside period | Rejected/no purge |

## Concurrency and Reliability Checks

- Run two scheduler ticks for the same school date in parallel; assert one reminder per student/cycle and no duplicate recipient/channel attempts.
- Run two manual sends for the same student/cycle in parallel; assert one reminder and one audited outcome.
- Run a delivery worker and a cancellation/suppression in parallel; assert no send after cancellation and no stale success.
- Kill a worker after lease acquisition but before dispatch; assert lease expiry resumes work without duplicate dispatch.
- Kill a worker after provider acceptance but before local commit; assert idempotent replay reconciles the same dispatch and does not create a second message.
- Force a unique conflict on `(student_id, cycle_date)`; assert the existing reminder is returned or a clean conflict, never a duplicate.
- Force a unique conflict on `(reminder_id, channel, delivery_key)`; assert shared-contact dedupe, not a second message.
- Replay a staff command with the same idempotency key and same hash; assert the original outcome. Replay with a different hash; assert `409`.
- Simulate source timeout/malformed data; assert no generation, no false sent state, and a failed run/alert.
- Simulate one recipient failure among many; assert other recipients/students complete and the failed one is visible.

## Accessibility and UX Checks

- Keyboard-only worklist filters, row detail, manual send, resend, suppression, lift, and history filters.
- Visible focus and logical tab order.
- Programmatic labels for all controls and associated error messages.
- Status conveyed by text/icon, not color alone.
- Table headers and captions; responsive behavior at supported widths.
- 200% text enlargement and 400% reflow; no hidden required action; horizontal scroll only in a labeled table region.
- Screen-reader pass for worklist, reminder detail, recipient/attempt status, and confirmation/error messages.
- No payment, challan, receipt, adjustment, or waiver action appears in any reminder view.

## Performance Checks

- 5,000-student cycle initial generation/dispatch <= 10 minutes.
- Worklist p95 <= 800 ms; history 500 events <= 5 s.
- 95% external acceptance within the send window for valid guardians.
- Scheduler re-check interval <= 5 minutes during the window.
- No N+1 source calls; bounded bulk reads and batched writes.
- Queue backlog and provider rate limits do not block the generation cycle.

## Operations Checks

- Encrypted backup includes reminder history/audit and policy; restore preserves append-only rows and statuses.
- Approved RPO/RTO, backup frequency, and restore-drill evidence are recorded; missing or unapproved values fail the release gate.
- Retention cleanup cannot purge inside the approved period.
- Scheduler/worker runbook covers stuck leases, source outage, provider outage, and failed-run alerts.
- Metrics/alerts cover candidates, generated, sent, accepted, delivered, failed, retried, fallback, suppressed, no-recipient, queue backlog, source latency, and provider error rate.
- Logs contain correlation IDs and safe codes only; no raw contacts, message bodies, or excessive PII.

## Done Criteria

- All automated suites pass against PostgreSQL.
- All end-to-end scenarios produce the expected outcomes.
- No duplicate reminder or duplicate successful external message under repeated/concurrent runs.
- No stale amount/due date is sent.
- No false `DELIVERED` status.
- No cross-student or cross-scope data exposure.
- History/audit are append-only and retrievable for the retention period.
- Worklist/history/portal views pass accessibility checks.
- Performance targets are met at the 5,000-student scale.
