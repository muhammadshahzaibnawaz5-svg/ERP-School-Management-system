# Implementation Plan: Fee Reminders

**Branch**: `014-fee-reminders` | **Date**: 2026-12-07 | **Spec**: [spec.md](./spec.md)  
**Input**: Feature specification from `/specs/014-fee-reminders/spec.md`

**Scope gate**: This plan implements FEE-09 only: the fee-reminder worklist, reminder eligibility and timing, recipient resolution, in-system and external delivery through existing Messaging channels, duplicate prevention, manual send/resend, suppression, failure handling, and append-only reminder history and audit. It consumes FEE-05 dues, FEE-04 challan status, Admission/Student guardian contacts, MSG-02 delivery, STU-03 portal presentation, ROL permissions, and Settings. It does not implement billing, collection, payments, receipts, adjustments, new messaging channels or providers, payment links, a guardian portal, combined sibling/family reminders, legal dunning, late fees, or unrelated reminders.

## Summary

Deliver a fee-reminder capability inside the existing TypeScript/NestJS/Prisma/PostgreSQL/React modular monolith. The feature owns reminder policy, per-student reminder cycles, reminder and recipient snapshots, channel-attempt state, suppression, history, and audit. Fee balances remain derived from FEE-05; contact records remain owned by Admission/Student; delivery remains owned by MSG-02; student-facing presentation remains owned by STU-03.

The design uses one consolidated reminder per student per school-date cycle. A cycle is triggered when any active obligation reaches its next approved reminder date: 7 calendar days before the due date, the due date, or the next weekly overdue cadence. The reminder is classified by the most urgent due state and covers all outstanding items for context. A trigger caused by a less urgent obligation's approaching or due date does not advance the most urgent overdue sequence's cadence and does not consume an overdue-cap slot. If the most urgent overdue sequence has reached its cap, no reminder is generated even when another obligation triggers. Duplicate safety comes from a unique `(student_id, cycle_date)` reminder key, unique recipient/channel keys, per-channel attempt sets, request idempotency keys, and PostgreSQL `FOR UPDATE SKIP LOCKED` workers. Every external send is an attempt of the same reminder; fallback never creates a second reminder. A failed reminder is visible to staff and can be resent only as an audited action, without consuming another overdue-cap slot.

## Technical Context

**Language/Version**: TypeScript 5.x on Node.js 24 LTS (API); React 19 + TypeScript 5.x (staff web UI)

**Primary Dependencies**: NestJS 11, Prisma 6, PostgreSQL 16, Zod, Pino, React 19, Vite 7, TanStack Query, React Hook Form, Radix UI, i18next, Vitest, Supertest, Testcontainers, Playwright, OpenAPI 3.0.3, JSON Schema 2020-12. Consumed boundaries: FEE-05 fee-dues read model, FEE-04 challan status, Admission/Student recipient directory, MSG-02 messaging dispatch and delivery confirmation, STU-03 portal read surface, ROL permission catalog, Settings school profile/time zone/currency/locale/retention, and the shared append-only audit writer.

**Storage**: PostgreSQL 16. New tables in migration `0014_fee_reminders` for reminder policy, runs, reminders, covered obligations, overdue sequences, recipients, channel attempts, delivery attempts, suppressions, idempotent staff requests, history, and audit. No changes to billing, collection, portal, messaging, student, or role tables. Append-only history and audit triggers; policy seeded by migration.

**Testing**: Vitest unit/domain/property tests; Supertest API tests; Testcontainers PostgreSQL integration tests for constraints, locks, retries, and append-only behavior; JSON-Schema/OpenAPI contract tests; concurrency suites for repeated cycles and manual sends; Playwright end-to-end and accessibility checks; security/IDOR tests; performance tests at 5,000-student scale; backup/restore and retention rehearsal evidence.

**Target Platform**: Linux server + responsive web clients; school-local deployment supported by the existing stack. Background reminder generation and delivery workers run in the same modular monolith deployment with PostgreSQL-backed leasing.

**Project Type**: Web application (REST API + SPA) in an npm-workspaces modular monolith.

**Performance Goals**: Worklist read p95 <= 800 ms; 500-event reminder history <= 5 s; a 5,000-student cycle completes initial generation and dispatch within 10 minutes; at least 95% of external reminders with a valid guardian are accepted by the preferred or fallback channel within the approved send window; scheduler re-check interval <= 5 minutes during the send window; source adapter timeout 2 s with bounded retries.

**Constraints**: PKR only; school time zone and current date are authoritative; one consolidated reminder per student per cycle; 7-calendar-day lead, due-date reminder, weekly overdue cadence, maximum 3 overdue reminders per overdue sequence; partial payment does not reset the cap; a new due date or new fee obligation starts a new sequence; at most one successful external message per guardian per reminder; one preferred channel then fallback only after failure; 3 retries in addition to the initial attempt per channel with strictly increasing configured delays; no new channel/provider/gateway/payment link; no raw contact details in ordinary logs or reminder tables; no client-supplied actor, date, amount, due state, recipient, or channel authority; append-only history and audit; 10-year retention or longer school policy.

**Scale/Scope**: 5,000 students, 100 classes, 10 academic sessions, up to 50 outstanding fee items per student, up to 5,000 reminder candidates per daily cycle, multiple guardians per student, and 10-year reminder-history retention. The design supports repeated scheduler ticks, concurrent manual sends, provider rate limits, and partial-cycle failures.

**Unknowns**: None. Phase 0 resolves all open design questions; no `NEEDS CLARIFICATION` remains.

## Constitution Check (Pre-Design)

| Gate | Assessment | Evidence |
|---|---|---|
| I. Requirements authority and traceability | PASS | Every behavior maps to FEE-09 FR-001-FR-040/SC-001-SC-017; no scope expansion. |
| II. Module ownership and separation | PASS | Fee Reminders owns reminder records, policy, attempts, suppression, history, and audit. FEE-05 owns dues; Admission/Student owns contacts; MSG-02 owns delivery; STU-03 owns portal presentation. Cross-module access is through read/dispatch contracts only. |
| III. Least-privilege access control | PASS | Deny-by-default staff permissions `fee.reminder.view`, `fee.reminder.view_all`, `fee.reminder.send`, `fee.reminder.suppress`, `fee.reminder.audit.view`; existing `student.fee_reminders.view` for portal; no new product roles. |
| IV. Authentication and authorization enforcement | PASS | Every staff and portal action is authorized server-side; actor, scope, student, amount, due state, recipient, and channel are server-derived; hiding UI controls is not an authorization control. |
| V. Privacy and secure data handling | PASS | Opaque contact references and masked addresses; separate staff and student projections; external content minimized; no raw contact or sensitive message content in logs/errors; no guardian portal. |
| VI. Immutable auditability and historical integrity | PASS | Reminder history and audit are append-only; sent reminders are never edited; corrections use cancellation, suppression, resend, or supersession events; snapshots preserve what was sent. |
| VII. Validation and duplicate prevention | PASS | Unique cycle/recipient/channel keys; request idempotency; normalized-contact dedupe; per-channel attempt sets; transactional creation; `FOR UPDATE SKIP LOCKED` delivery leasing. |
| VIII. Test-first verification | PASS | Unit, integration, contract, concurrency, E2E, accessibility, security, performance, and operations suites are defined before implementation. |
| IX. Reliability, recovery, and observability | GATE | Source-failure stop, partial-failure isolation, resumable idempotent workers, retry/fallback state machine, correlation IDs, metrics/alerts, backup/restore, and retention evidence are designed. Recovery objectives and backup frequency require operations approval before release. |
| X. Accessible, localizable, context-correct interfaces | PASS | Keyboard-operable worklist/history, programmatic labels/errors, visible focus, non-color status, responsive layouts; school time zone, PKR, locale, and base-language fallback. |

**Result**: No gate failures; Constitution IX remains a release gate pending operations approval of RPO/RTO and backup frequency. Cross-module read/dispatch ports and the PostgreSQL-backed queue are deliberate integration choices documented in Complexity Tracking; no private-table access or new role is introduced.

## Project Structure

### Documentation (this feature)

```text
specs/014-fee-reminders/
├── plan.md
├── spec.md
├── research.md
├── data-model.md
├── quickstart.md
├── checklists/
│   └── requirements.md
└── contracts/
    ├── fee-reminders.openapi.yaml
    ├── fee-reminder-dues-read.schema.json
    ├── recipient-directory-read.schema.json
    ├── messaging-dispatch.schema.json
    ├── messaging-delivery-event.schema.json
    ├── messaging-capabilities.schema.json
    ├── student-fee-reminders-read.schema.json
    ├── fee-reminder-domain-events.schema.json
    └── fee-reminder-permissions.md
```

### Target Source Layout

The repository currently contains specifications only. The implementation will follow the modular-monolith layout established by specs 012 and 013:

```text
apps/
├── api/
│   └── src/
│       ├── modules/
│       │   ├── fee-billing/                 # existing FEE-01-FEE-04 owner
│       │   ├── fee-collection/              # existing FEE-05-FEE-08 owner
│       │   ├── fee-reminders/
│       │   │   ├── domain/                  # cycle, due-state, recipient, retry, suppression rules
│       │   │   ├── application/             # generate cycle, manual send, resend, suppress, query
│       │   │   ├── infrastructure/          # Prisma repos, source adapters, queue leases
│       │   │   ├── http/                    # staff controllers, DTOs, guards, presenters
│       │   │   ├── workers/                 # scheduler, generation, delivery workers
│       │   │   ├── ports/                   # dues, recipients, messaging, settings, portal, audit
│       │   │   └── contracts/               # generated/validated contract types
│       │   ├── messaging/                   # existing MSG-02 owner
│       │   ├── students/                    # existing Admission/Student owner
│       │   ├── identity-access/             # existing authz
│       │   └── settings/                    # existing settings owner
│       └── shared/
└── web/
    └── src/
        └── features/
            └── fee-reminders/
                ├── worklist/
                ├── history/
                ├── manual-send/
                ├── suppressions/
                ├── api/
                ├── hooks/
                └── components/

packages/
└── contracts/
    └── src/
        └── fee-reminders/                   # shared API/event/read-port types

prisma/
└── migrations/
    └── 0014_fee_reminders/

tests/
└── fee-reminders/
    ├── unit/
    ├── integration/
    ├── contract/
    ├── concurrency/
    ├── e2e/
    ├── a11y/
    ├── performance/
    ├── security/
    └── operations/
```

**Structure decision**: Keep reminders as a feature module with submodules by responsibility. Consume FEE-05 dues and Admission/Student recipients through read-only ports; dispatch through MSG-02; expose a read-only reminder projection for STU-03. Do not read source tables directly, copy balances into reminder-owned editable tables, or create a second messaging channel.

## Design Overview

### Ownership and boundaries

| Concern | Owner | Fee Reminders responsibility |
|---|---|---|
| Outstanding amount, due date, settlement/void state | FEE-05 / FEE-04 | Consume through a closed read contract; snapshot at reminder creation; never edit or recalculate balances. |
| Student identity, class/session, guardian links, verified contacts, consent/opt-out | Admission/Student/Academics | Resolve recipients through a closed read contract; never create or edit contact records. |
| Email, SMS, WhatsApp transport and provider status | MSG-02 | Request one dispatch per attempt; consume accepted/delivered/failed status; no new provider. |
| Student portal presentation | STU-03 | Expose a read-only reminder projection; no portal redesign. |
| Roles, permissions, scope | ROL-01/ROL-02 | Declare required permission keys; map to the existing catalog; no new roles. |
| School name, time zone, currency, locale, retention | Settings | Read presentation and calendar policy; never use client time. |
| Reminder cycle, policy, recipients, attempts, suppression, history, audit | Fee Reminders | Own all reminder state and append-only evidence. |

### Reminder cycle and eligibility

- **Cycle unit**: one per student per school date. `FeeReminder` has a unique `(student_id, cycle_date)`. A cycle is not per obligation, so multiple outstanding items cannot create multiple reminders on the same day.
- **School date**: computed from the Settings time zone at server time. A scheduler tick at the send window start and repeated bounded ticks inside the window use the same cycle date and are idempotent.
- **Any obligation triggers; most urgent classifies**: order active obligations by due state (overdue > due today > approaching > not yet approaching), then by due date, then by stable obligation ID. Any active obligation reaching its next approved reminder date triggers the student's cycle. The most urgent obligation classifies the reminder and determines which overdue sequence/cap applies. A less urgent trigger does not advance the most urgent overdue cadence or consume an overdue-cap slot. If the most urgent overdue sequence is capped, no reminder is generated even when another obligation triggers. All active obligations are included in the consolidated reminder for context.
- **Trigger dates**: approaching = `due_date - 7` calendar days; due = `due_date`; overdue = `due_date + 7 * (overdue_count + 1)` for counts 0, 1, 2. An obligation with no valid due date is excluded from timed reminders and surfaced as a data issue; the next valid obligation may trigger.
- **Approaching catch-up**: if an obligation becomes eligible inside the 7-day window, or the scheduled lead date was missed while the due date has not passed, the next cycle generates one approaching reminder. No earlier reminder is backdated.
- **Due-date catch-up**: if the due-date window is missed and the fee is now overdue, the next available window recalculates the reminder to overdue; it is not sent retroactively as a due-date reminder.
- **Overdue catch-up**: if a scheduled window is missed, the next available window sends the next overdue ordinal once; it does not backfill multiple overdue reminders.
- **Settlement/void/zero adjustment**: excluded from current reminders; a pending reminder is cancelled or recalculated with a reason. A sent reminder remains in history with its snapshot.
- **Class transfer/withdrawal**: outstanding obligations remain visible; reminders continue only while an active obligation and an eligible recipient exist, unless suppressed. History keeps the class snapshot used at send time; the worklist uses current class/enrollment.
- **Due date change**: pending reminder is recalculated; if no longer approaching/overdue, it is cancelled. A sent reminder is not edited.
- **New due date or new obligation**: starts a new overdue sequence with its own 3-reminder limit; the prior sequence and count remain in history.
- **Partial payment**: updates the current outstanding amount and does not reset the overdue count.
- **Suppression**: a student-level suppression stops all reminders; an obligation-level suppression excludes that obligation. Pending reminders are cancelled; future cycles do not generate; history is preserved. Suppression pauses reminder generation and does not close, reset, or replace an overdue sequence. After lift, the same sequence resumes with its existing count.
- **Worklist**: derived from the dues read model, not a stored balance. It shows one row per student with total outstanding, most urgent due date/state, next reminder status, last outcome, deliverable-recipient state, and data issues (for example, missing due date). Filters: student, class, academic session, due state, reminder status, date range, within scope.

### Overdue sequences and the cap

- `OverdueSequence` represents one logical overdue run. `OverdueSequenceObligation` links the sequence to the obligations and due dates it covers.
- A new obligation, or a changed due date for an obligation, creates a new sequence. A settlement/void removes the obligation from the active links without resetting the remaining sequence. If no active links remain, the sequence closes.
- Multiple open sequences are allowed. The most urgent open sequence is the one with the earliest active linked due date. The consolidated reminder is classified by that sequence, and that sequence's limit applies. If its count is 3, no reminder is generated for the student that cycle, even if another sequence has capacity.
- Creating a new overdue reminder increments the selected sequence's count. A partial payment does not. A manual resend of the same reminder does not. A new manual send that creates a new cycle for the most urgent overdue sequence counts and is rejected when the cap is reached.
- The count is preserved in history when a sequence closes or is superseded.

### Recipient resolution

- **Student**: resolve the active portal account from Admission/Student. If active, create one in-system recipient; no external channel is used for the student.
- **Guardians**: resolve active, verified guardian links with fee-reminder consent and no opt-out. One preferred verified channel per guardian; if no preference, use the school channel order. Fallback follows the school order after the preferred channel, skipping unconfigured, unverified, or opted-out channels.
- **Contact privacy**: the reminder module stores opaque contact references, normalized contact hashes, and masked addresses only. MSG-02 resolves the opaque reference through the contact directory at dispatch time. No raw address is stored in reminder tables or ordinary logs.
- **Deduplication**: normalize contact values by channel. At most one delivery target per reminder/channel/normalized contact. If guardians share a normalized contact, one message is sent and the shared guardians are recorded as covered; duplicate recipient/channel attempts are marked skipped with a reason. If any linked guardian opted out of that contact, the shared contact is not used, honoring opt-out.
- **No deliverable recipient**: no external message; the reminder records `NO_DELIVERABLE_RECIPIENT`; the worklist shows the condition. In-system delivery is still created when the student has an active portal account.
- **Contact changes**: the next cycle resolves the current verified contact; old contacts are not reused. A sent message retains only its masked snapshot.

### Delivery, retry, and fallback

- Each external recipient has one or more `ReminderChannelAttempt` rows, one per channel tried. Each channel attempt has up to four automatic delivery attempts: initial + 3 retries with strictly increasing configured delays. A manual resend is a new audited attempt set on the same reminder and does not count toward the automatic retry cap.
- State machine:
  - Channel attempt: `QUEUED -> IN_PROGRESS -> ACCEPTED | DELIVERED | FAILED | CANCELLED`; `ACCEPTED -> FAILED` on a later delivery-failure event.
  - Delivery attempt: `QUEUED -> ACCEPTED | FAILED_TRANSIENT | FAILED_PERMANENT | CANCELLED`; `ACCEPTED -> DELIVERED | FAILED_TRANSIENT | FAILED_PERMANENT` on a later provider event.
  - Recipient: `PENDING -> QUEUED -> SENT -> DELIVERED | FAILED`; `PENDING/QUEUED -> SKIPPED | OPTED_OUT`.
  - Reminder: `SCHEDULED -> QUEUED -> SENT -> DELIVERED | PARTIALLY_DELIVERED | FAILED`; pending states can become `CANCELLED` or `SUPPRESSED`. Sent reminders are not edited; later changes are recorded as supersession/cancellation events.
- **Transient failure**: retry on the current channel while automatic attempts remain; then create the next fallback channel attempt. **Permanent failure**: do not retry the current channel; move to fallback unless the recipient opted out entirely.
- **Success**: provider `ACCEPTED` provisionally stops further fallback while no failure event exists. `DELIVERED` is recorded only on channel confirmation. If a later delivery-failure event arrives and no other external channel has succeeded, the channel attempt becomes `FAILED` and fallback resumes from the next enabled channel. If another channel already succeeded, record the failure but do not fallback or resend to that recipient in the same cycle. If accepted but not confirmed, status is `SENT`, never `DELIVERED`.
- **All external channels exhausted**: recipient `FAILED`, reminder `FAILED` if no external recipient succeeded; if some external recipients succeeded, `PARTIALLY_DELIVERED`. The in-system recipient may remain `SENT`; the worklist shows both truths. Staff can resend only failed recipients.
- **Manual resend**: allowed only for failed or undelivered recipients of an existing reminder; requires permission and reason; creates a new audited attempt set; does not create a new reminder or consume a cap slot; never resends to a `SENT`/`DELIVERED` recipient in the same cycle. This limitation preserves the one-successful-external-message rule.
- **Manual send**: staff selects a currently eligible student. The server recomputes the current cycle and most urgent due state. If a reminder exists for that cycle, the action is always recorded as an audited resend linked to that reminder: failed recipients are re-queued; if none failed, it is a no-op resend that returns the existing reminder and sends nothing. If no reminder exists, it creates one, counts toward the overdue cap when applicable, and is audited. Suppressed students, capped overdue sequences, and students with no active obligation are rejected.
- **Send-time re-check**: before dispatch, re-read current dues. If no longer eligible, cancel pending attempts and record the reason. If amount/due date changed and no recipient has been sent, recalculate the pending snapshot. If a recipient has already been sent, do not edit the sent content; cancel remaining queued attempts as superseded and let the next cycle use current data. This prevents stale amounts and inconsistent messages.

### Idempotency and duplicate prevention

- Natural reminder key: unique `(student_id, cycle_date)`. Repeated scheduler ticks and repeated manual sends return the existing reminder or a clear conflict.
- Recipient key: unique `(reminder_id, recipient_type, recipient_ref)`.
- Channel key: unique `(reminder_id, channel, delivery_key)` where `delivery_key` is the normalized contact hash; this prevents duplicate sends to shared contacts.
- Attempt key: unique `(channel_attempt_id, attempt_no)` and unique dispatch idempotency key. Retries update the channel attempt set and append attempt rows; they never create a new reminder.
- Staff request key: unique `(actor_user_id, idempotency_key)` for manual send, resend, suppress, and lift. Replays return the original outcome.
- Worker lease: `FOR UPDATE SKIP LOCKED` with lease owner/expiry; a crashed worker's lease expires and another worker resumes idempotently.
- At most one successful external message per guardian per reminder; once a channel is delivered, or accepted with no later failure event, no further fallback or resend to that recipient in the same cycle. If an accepted channel later fails and no other channel succeeded, fallback may resume.
- Cancellation/suppression supersedes queued attempts; a stale retry cannot send after cancellation.

### History, audit, and privacy

- `ReminderHistoryEvent` is append-only and records scheduling, queuing, attempts, acceptance, delivery confirmation, failure, retry, fallback, cancellation, suppression, manual send, resend, and recalculation. Pre-reminder condition events (`RECIPIENT_UNRESOLVED`, `NO_DELIVERABLE_RECIPIENT`) are a distinct history variant with condition/cycle fields instead of recipient/channel fields. History access is recorded in `ReminderAuditEvent`, not as a reminder history entry.
- `ReminderAuditEvent` is append-only and records actor/system, role context, action, affected student/entity, outcome, reason code, correlation ID, and timestamp. No amounts or contact details in audit.
- Staff history includes reminder reference, covered obligations, amount/due-date snapshots, type, cycle, recipient, masked channel address, channel, status, timestamps, failure reason, actor/system, and correlation. Filters: student, class, session, date range, type, channel, status.
- Student portal projection includes only the student's own reminder content: type, amount, currency, due date, due state, school name, concise instruction, created/available time, and status. No contact details, internal notes, other students, or staff-only fields.
- Staff and student DTOs are separate server-side projections. Raw contacts never enter reminder tables, logs, errors, or audit. Masked contacts only where needed.
- Retention is at least 10 years or the longer school policy; deletion/cleanup jobs cannot purge history or audit inside retention.

### Failure handling and recovery

- **Dues source unavailable/malformed**: no generation from stale/partial data; the run is marked failed; authorized staff are alerted; no false `SENT`; a later tick retries from a fresh read.
- **Recipient directory unavailable**: no external sends; record `RECIPIENT_RESOLUTION_FAILED`; in-system delivery may proceed if the student account is known; staff see the condition.
- **Messaging capability unavailable**: skip unconfigured channels; if all are unavailable, keep the reminder queued or failed with a reason; no duplicate.
- **Partial cycle failure**: each student/recipient/channel has independent status; one failure does not block others.
- **Interruption**: completed reminders remain; pending work resumes from the queue; unique keys prevent duplicates; a worker crash after provider acceptance is reconciled by dispatch idempotency and delivery status.
- **Stale retry**: cancellation/suppression marks queued attempts `CANCELLED`; workers re-check state before dispatch.
- **Audit failure**: a sensitive action that requires audit evidence fails closed where the constitution requires it; no false success. A denial remains a denial even if audit is unavailable, with an alert.
- **Operations**: structured logs with correlation IDs, metrics for eligible/generated/sent/delivered/failed/retried/fallback/suppressed/no-recipient, queue backlog, source latency, provider error rates, and stale-run alerts. Encrypted backups cover reminder history/audit; restore drill evidence is a release gate.

### Recovery objectives and backup policy

The following values are proposed operational assumptions and MUST be approved by the school's operations owner before release. They are not inferred from FEE-09 product scope.

| Objective | Proposed value | Evidence |
|---|---|---|
| Recovery point objective (RPO) | 15 minutes | Encrypted PostgreSQL WAL/point-in-time recovery or equivalent |
| Recovery time objective (RTO) | 4 hours | Documented restore runbook and timed restore drill |
| Backup frequency | Continuous WAL/PITR plus encrypted daily full backup | Backup job logs and retention records |
| Restore drill | Quarterly and after material storage changes | Signed restore evidence with row-count and consistency checks |

If these values are not approved, the feature MUST NOT be released; the plan must not claim Constitution IX compliance without measurable values.

### Performance and scale

- Bulk-read candidates by school date/class/session; avoid per-student source calls. Batch reminder creation in bounded transactions with unique-key conflict handling.
- Worklist queries use covering indexes and server-side pagination; history is paginated and indexed by student/date/type/channel/status.
- Delivery workers lease bounded batches; provider concurrency is rate-limited; retries are scheduled asynchronously and do not block the cycle.
- 5,000-student cycle target: initial generation/dispatch <= 10 minutes; worklist p95 <= 800 ms; 500-event history <= 5 s; 95% external acceptance within the send window.

### Migration and rollout

- Migration `0014_fee_reminders` adds only new tables, indexes, constraints, append-only triggers, and the seeded policy row. No source table changes.
- No historical reminder backfill. Existing outstanding dues become eligible on the next cycle after enablement; the first cycle creates current reminders only.
- Rollout is blocked until FEE-05 bulk read, Admission/Student recipient directory, MSG-02 dispatch/capability/confirmation, STU-03 read adapter, ROL permission mapping, and Settings values are verified by contract tests. Missing dependencies disable only the affected behavior; they do not create false success.
- Rollback before production is a schema rollback; after production, use forward fixes because history/audit retention must be preserved.

## Phase 0 Research (output: research.md)

Resolved decisions:

- Dues source and snapshot boundary; no local editable balance.
- Daily per-student cycle; any-obligation trigger with most-urgent classification and cap gating.
- Overdue sequence identity, cap, partial-payment persistence, and new-obligation/new-due-date reset.
- Recipient resolution, consent/opt-out, normalized-contact dedupe, and opaque contact references.
- Channel preference/fallback, retry/backoff, delivery truthfulness, and manual resend.
- Idempotency keys, unique constraints, worker leasing, and stale-retry cancellation.
- Staff permissions, scope, and portal read projection.
- Privacy/logging, retention, backup/restore, and observability.
- Test strategy and validation scenarios.

All unknowns resolved in `research.md`; no `NEEDS CLARIFICATION` remains.

## Phase 1 Design (outputs: data-model.md, contracts/, quickstart.md)

- **Data model**: `ReminderPolicy`, `ReminderRun`, `FeeReminder`, `ReminderObligation`, `OverdueSequence`, `OverdueSequenceObligation`, `ReminderRecipient`, `ReminderChannelAttempt`, `ReminderDeliveryAttempt`, `ReminderSuppression`, `ReminderRequest`, `ReminderHistoryEvent`, `ReminderAuditEvent`, and derived `FeeReminderWorklistItem`; constraints, indexes, state transitions, immutability rules.
- **Contracts**: staff OpenAPI; consumed FEE-05 dues read schema; consumed recipient-directory schema; consumed MSG-02 dispatch, delivery-event, and capability schemas; STU-03 reminder read schema; domain-event schema; permission matrix.
- **Quickstart**: runnable validation scenarios for eligibility, timing, consolidation, overdue cap, recipient resolution, fallback/retry, duplicate/concurrency, manual send/resend, suppression, history/audit, portal privacy, stale data, time zone, performance, and operations.

## Post-Design Constitution Check

| Gate | Post-design result |
|---|---|
| I. Traceability | PASS - data model and contracts map to FEE-09 FR-001-FR-040/SC-001-SC-017. |
| II. Ownership | PASS - no source table writes; read/dispatch ports only; STU-03 owns portal presentation. |
| III. Least privilege | PASS - staff permission matrix and existing student portal permission; no new roles. |
| IV. Server enforcement | PASS - every command derives actor, scope, student, amounts, recipients, and channels server-side. |
| V. Privacy | PASS - opaque contact refs, masked snapshots, separate projections, minimized external content. |
| VI. Audit/history | PASS - append-only triggers; sent reminders immutable; corrections are new events. |
| VII. Duplicates | PASS - unique cycle/recipient/channel/request keys; attempt sets; normalized dedupe; leases. |
| VIII. Test-first | PASS - quickstart defines failing-first unit/integration/contract/concurrency/E2E/a11y/security/performance/operations checks. |
| IX. Reliability | GATE - source-failure stop, partial isolation, resumable workers, retries/fallback, backups, and alerts are designed. Recovery objectives and backup frequency are proposed but require operations approval before release. |
| X. Accessibility/localization | PASS - keyboard/labels/focus/non-color status, responsive layouts, school time zone/PKR/locale. |

**Result**: No design violations introduced. Constitution IX remains a release gate until the proposed RPO/RTO and backup frequency are approved by operations. No complexity exception is required beyond the documented cross-module integration and PostgreSQL queue choices.

## Complexity Tracking

| Design choice | Why needed | Simpler alternative rejected because |
|---|---|---|
| Cross-module read/dispatch ports for dues, recipients, messaging, settings, and portal | Enforces module ownership and keeps balances/contacts/delivery with their owners. | Direct table access or copied balances/contacts would create a second source of truth and privacy/synchronization risk. |
| PostgreSQL-backed lease queue instead of Redis | Avoids a new infrastructure dependency; `FOR UPDATE SKIP LOCKED` is sufficient at the 5,000-student scale and preserves transactional idempotency. | Redis adds operational complexity and a second consistency boundary for a school-local deployment. |
| Daily per-student cycle rather than per-obligation cycle | Guarantees one consolidated reminder per student per day and prevents multiple messages when several items trigger together. | Per-obligation cycles create duplicate reminders and spam, contradicting the consolidation requirement. |
| Overdue sequence link table and multiple open sequences | Preserves the 3-reminder cap across partial payments while allowing a new due date/new obligation to start a new sequence. | A single student-level counter cannot distinguish sequences or preserve history correctly. |
| Opaque contact references and masked snapshots | Keeps raw guardian contacts in the owning directory and out of reminder storage/logs. | Storing raw addresses would duplicate PII and increase breach/log exposure. |
| Seeded, versioned reminder policy instead of a policy admin UI | FEE-09 fixes the timing policy and excludes a policy-approval workflow. | A new policy-management workflow expands scope and risks unauthorized timing changes. |

## Dependencies and Risks

These are Phase 0 release gates, not assumptions. If a source contract is missing, the owning module must add a read-only projection; Fee Reminders must not query source tables or stub production data.

- **FEE-05 bulk read**: the existing dues contract is student-oriented. The scheduler needs a bounded bulk read by school date/class/session and obligation state. If not exposed, add a read-only projection in FEE-05; do not query billing/collection tables directly.
- **Recipient directory**: Admission/Student must expose verified contacts, consent/opt-out, preferred channel, and opaque contact references in one bounded read. If consent or verification is unavailable, no external send; the worklist shows the condition.
- **MSG-02**: must expose channel capabilities, a single-dispatch contract with idempotency, and optional delivery confirmation. WhatsApp is used only when configured/authorized; it is not assumed available.
- **STU-03**: must add a reminder read adapter and preserve the existing informational-only fee view. No guardian portal is introduced.
- **ROL**: the proposed permission keys must be mapped to the existing catalog. Missing mapping denies by default.
- **Settings**: time zone, currency, locale, school name, send window, backoff, and retention must be configured. Missing time zone blocks timed generation rather than guessing.
- **Data quality**: missing/invalid due dates, duplicate contacts, shared guardian contacts, and stale enrollment can prevent or misdirect reminders. The worklist surfaces data issues; the feature never guesses.
- **Time zone/DST/midnight**: use the school time zone for calendar dates and windows; test DST transitions and boundary times.
- **Provider limits/outages**: rate limits, transient failures, and delivery-confirmation gaps can delay or limit delivery. Retries/fallback are bounded; accepted-but-unconfirmed remains `SENT`.
- **Privacy/regulatory**: fee and guardian data are sensitive. Contact masking, minimized external content, scoped access, and retention controls are release gates.
- **Scale**: 5,000 students and 50 items each require bulk reads, indexes, batched writes, and queue leasing. Performance tests must prove the 10-minute cycle target.
- **Operations**: scheduler/worker deployment, queue monitoring, backup/restore, and retention cleanup require runbooks and release evidence.

## Done When

- [x] Plan workflow executed and design artifacts generated.
- [x] Extension hooks checked; no `.specify/extensions.yml` exists, so no hooks were run.
- [x] Constitution gates pass before and after design, except Constitution IX, which remains a release gate until RPO/RTO and backup frequency are approved.
- [x] All `NEEDS CLARIFICATION` items are resolved.
- [x] `research.md`, `data-model.md`, `contracts/`, and `quickstart.md` are present.
- [x] Plan workflow complete; `/speckit.tasks` is the next command and is not part of this plan.
