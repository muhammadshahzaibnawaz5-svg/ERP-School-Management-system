# Research: Student Attendance Approval, Percentage, and Low-Attendance Alerts

**Feature**: `007-student-attendance-ACD05` | **Date**: 2026-12-04 | **Plan**: [plan.md](./plan.md)

All Technical Context unknowns and spec decisions are resolved here. No item remains `NEEDS CLARIFICATION`.

---

## R1 — Scope boundary and module position

**Decision**: Implement ACD-05 exactly as specified in one NestJS module (`student-attendance`) inside the established npm-workspaces modular monolith. Consume authentication, authorization, academic structure, student identity and class membership, settings, notification delivery, and audit as one-way dependencies. Do not implement attendance capture, teacher self-attendance, device attendance, staff attendance, examinations, marks, or enrollment.

**Rationale**: `Requirements.md` ACD-05 names only viewing, approving, calculating percentages, and alerting students. `modules.md` §5.5B assigns marking to the teacher workflow and keeps attendance reporting under Academics; capture is upstream (`TCH-03`). The stack and layout are already fixed by `specs/001-roles-permissions/plan.md` and reused by `specs/006-academic-structure-ACD01-ACD04/plan.md`.

**Alternatives considered**: A separate attendance service (rejected: no independent scaling, adds distributed transactions and contract overhead); extending the academic-structure module (rejected: ownership separation, and the calendar module must stay free of attendance behavior); building capture inside this module (rejected: `TCH-03` owns it and ACD-05 does not authorize it).

---

## R2 — Records are versioned and corrections supersede

**Decision**: One table, `student_attendance_record`, holds every version. A version is current when `superseded_at IS NULL`, enforced by `UNIQUE (offering_id, student_id, attendance_date) WHERE superseded_at IS NULL`. Approving or rejecting mutates decision columns of the current row. A correction inserts a new current row with `supersedes_id` and marks the prior row `superseded_at` in the same transaction. A rejected record is superseded when the date is recorded again.

**Rationale**: FR-009 through FR-016 and the spec's Key Entities require exactly one current record per student, class, and date while preserving prior values, recorder, reasons, and decision actors. A single table with a partial unique index makes "exactly one current version" a database fact that survives concurrent writers, without a second identity table.

**Alternatives considered**: Separate identity and version tables (rejected: an extra join and a second uniqueness rule for no functional gain); mutable row with an audit-only trail (rejected: FR-016 requires the prior value readable as a distinguishable version); soft delete plus recreate (rejected: loses the unbroken chain and complicates the current-record rule).

---

## R3 — Only approved records count; the percentage is session-to-date

**Decision**: Percentage = `present / counted × 100`, where `counted` is the number of eligible working dates with a current Approved record (Present or Absent) and `present` is the number of those with Approved Present. Pending, rejected, and unrecorded dates are excluded from both counts and reported as awaiting approval. The period always runs from the session start date through the calculation date; a view's date filter affects only listed dates.

**Rationale**: Clarification Q1 (portal shows approved attendance only) and Q2 (session-to-date percentage). Counting unapproved dates would let a teacher's backlog create false low-attendance alerts, which is worse than a delayed true alert. A single canonical period keeps the student view, class view, and alert reproducible from displayed counts (FR-034).

**Alternatives considered**: All eligible working dates in the denominator (rejected by Q1: false alerts); denominator of approved records but percentage for the selected range (rejected by Q2: two values for one student); both session and range figures (rejected: extra UI surface with no requirement).

---

## R4 — Attendance values fail closed

**Decision**: The feature recognizes exactly two approved values, `present` and `absent`. Any other captured value is rejected at the approval boundary with `unsupported_attendance_value`, so it can never be silently treated as present or absent. Extending the value set requires a `Requirements.md` amendment.

**Rationale**: The spec's Assumptions record whole-day Present/Absent capture under `TCH-03`. `modules.md` §7 mentions Present/Absent/Late/Half-day/Leave for staff attendance, but ACD-05 and `Requirements.md` define no student leave, late, or half-day rule. Failing closed is the only option that neither invents scope nor miscounts.

**Alternatives considered**: Treat unknown values as absent (rejected: silently penalizes students and misrepresents capture); map Late/Half-day/Leave with guessed weights (rejected: invents product rules and needs an amendment); exclude unknown values from the denominator (rejected: hides a capture defect).

---

## R5 — Percentage is derived; alert state is stored

**Decision**: Do not store a percentage or working-day materialization. Compute counts from indexed records and the academic-structure working-date read model on demand, in one set-based aggregate per student or per offering list. Store only `student_attendance_alert_state` (one row per student and offering) to remember the current below-threshold episode and whether an alert was already created.

**Rationale**: FR-033 requires exactly one current calculation after every approval, rejection, correction, threshold change, calendar revision, and closure. A derived value is current by construction and cannot go stale; it also honors FR-024/FR-034. Alert episodes cannot be derived without replaying history, so the one small state row is necessary for FR-039.

**Alternatives considered**: Stored percentage column updated per event (rejected: staleness, recalculation fan-out, and a second source of truth); calculation history table (rejected: large write amplification for a value that can be recomputed); deriving episodes from alert timestamps alone (rejected: cannot tell whether the student recovered above the threshold between alerts).

---

## R6 — Alert episodes and one alert per episode

**Decision**: A row in `student_attendance_alert_state` records `is_below`, `episode_id`, `alerted_in_episode`, and the last evaluation context. Every evaluation locks that row, computes the percentage, and updates the episode:

- above or equal to threshold: `is_below = false`, `alerted_in_episode = false`, and the episode ends;
- below and not `is_below`: start a new `episode_id`, set `is_below = true`, `alerted_in_episode = false`;
- below and `is_below` with `alerted_in_episode = false` and the minimum elapsed condition met and at least one approved record: insert one alert with the episode id and set `alerted_in_episode = true`.

`UNIQUE (offering_id, student_id, episode_id)` on the alert table makes a duplicate alert physically impossible even under concurrent evaluations. Insertion uses `ON CONFLICT DO NOTHING`; the inserting transaction records the alert and its audit event, and the message is enqueued only after that transaction commits, so a failed enqueue never rolls back a decision.

**Rationale**: FR-038 through FR-042. The state row is the smallest thing that makes "one alert per continuous below-threshold period" deterministic across approvals, corrections, and sweeps.

**Alternatives considered**: Counting alerts per period (rejected: "period" is exactly the episode); storing every calculation to detect recovery (rejected: write amplification); sending on every below-threshold evaluation and de-duplicating in the message layer (rejected: messaging cannot know episode boundaries and FR-039 is an attendance rule).

---

## R7 — Alert evaluation triggers: per-student events and bounded session sweeps

**Decision**: Evaluate alerts synchronously in the same request for the events that touch one student: approval, rejection, correction, and a threshold or minimum change is a session-wide sweep. On a calendar revision becoming current, run a set-based session sweep that recomputes and evaluates every student whose eligible dates changed. All sweeps are single-transaction, set-based aggregates over indexed records, sized by the planning scale; there is no queue, worker, or scheduler. The sweep is idempotent and safe to repeat, and an operational command can re-run it after a failed request.

**Rationale**: FR-030, FR-033, FR-039, and the edge cases require holiday changes and threshold changes to recalculate and to follow the alert rule; SC-012 requires alerts within 5 minutes of the triggering approval. A per-student synchronous evaluation is milliseconds; a session sweep over 5,000 students is a bounded set-based aggregate at the documented scale. Adding a queue only for rare sweeps would create a second delivery path and new failure modes.

**Alternatives considered**: A background queue or scheduler (rejected: no requirement for asynchronous delivery, and it complicates atomic audit); deferring calendar-change alerts to the next approval (rejected: a student could stay below the threshold with no alert all term); alerting on every scan with deduplication later (rejected: cannot be idempotent and can double-message).

---

## R8 — Idempotency, optimistic versions, and atomicity

**Decision**: Mutating requests carry the record `version`. Decisions use a conditional update on `status = 'pending' AND version = :version`; a miss returns `409 stale_version` or `409 already_decided` without state change. Batch approval locks the selected rows with `FOR UPDATE` in deterministic id order and is all-or-nothing. A correction locks the current row, inserts the superseding version, and updates the alert state in one transaction. Every change writes its audit event in the same transaction; an audit-write failure aborts the change with `503 audit_unavailable`.

**Rationale**: FR-011, FR-013, FR-014, FR-046, and the spec's concurrency edge cases. Database constraints close the race that application checks cannot.

**Alternatives considered**: Last-writer-wins (rejected: silent lost decisions); long-lived pessimistic locks on screens (rejected: operational friction and stale locks); accepting a duplicate approval as a new decision (rejected: FR-014 forbids a second decision or history entry).

---

## R9 — Capability slots are attendance-specific and independent

**Decision**: Seven capability slots map to existing roles: `attendance.own.view`, `attendance.class.view`, `attendance.approve`, `attendance.reject`, `attendance.correct`, `attendance.threshold.manage`, `attendance.alert_history.view`. Capability checks run on the server for every protected route against the active school context and the target offering; client role, student identifier, status, percentage, threshold, and record identifiers are never trusted.

**Rationale**: FR-003, FR-004, FR-007, and FR-018, plus Constitution III and IV. Recording under `TCH-03` grants no decision or correction right.

**Alternatives considered**: One coarse `attendance.manage` slot (rejected: violates independent-capability and least-privilege rules); adding new product roles (rejected: role administration is the dependency); hiding controls client-side only (rejected: authorization must be enforced at the operation).

---

## R10 — Academic structure is consumed through a read port

**Decision**: Consume `academic-structure` through an exported in-process read port: `getSessionWindow`, `getCurrentPublishedCalendar`, `listWorkingDates(sessionId, from, to)`, `isWorkingDate(sessionId, date)`, and `getOffering(sessionId, offeringId)`. The port reads the published revision that is current; a Draft or missing revision fails closed. A calendar revision becoming current raises an in-process event that triggers the session sweep. No attendance table duplicates sessions, classes, offerings, revisions, weekdays, or holidays.

**Rationale**: ACD-01 through ACD-04 own the calendar, and FR-026/FR-030 depend on the current published revision. 006 exposed `GET /sessions/{id}/working-dates` and published revision identifiers precisely so later features could consume them. In-process reads avoid an internal HTTP hop and a second source of truth.

**Alternatives considered**: An internal HTTP call (rejected: unnecessary latency and failure surface inside one deployable); denormalizing working days into attendance (rejected: staleness, and FR-030 requires the current revision); reading academic tables directly (rejected: cross-module ownership violation).

---

## R11 — Alert delivery through the notification boundary, never inside the decision transaction

**Decision**: Alert creation commits an alert row with the calculation snapshot, then calls `NotificationPort.enqueueLowAttendanceAlert(payload)`. The returned message identifier and the delivery state are recorded on the alert row; a delivery failure is recorded as a retryable state with an attempt count. An operational idempotent command re-enqueues alerts that have no message identifier. Delivery failure never rolls back an approval, correction, or calendar publication.

**Rationale**: FR-040, FR-041, and FR-043; `MSG-01`/`MSG-02` own templates and delivery. The messaging module owns retries and provider state, so attendance stores only the reference and outcome needed for its own history.

**Alternatives considered**: Calling the provider directly from attendance (rejected: duplicates messaging ownership); an outbox table plus a worker (rejected: the messaging module already owns delivery and retries; a second outbox is redundant); blocking approval until delivery succeeds (rejected: FR-041 forbids it and would let provider outages stop academic work).

---

## R12 — Attendance dates and the school-local date

**Decision**: Use whole `date` values for attendance dates, interpreted in the school's IANA time zone supplied by the settings boundary. Resolve the school-local date once per request and fail closed with `settings_unavailable` when the time zone cannot be resolved; never substitute UTC or the browser time zone. Timestamps are `timestamptz` in UTC. Percentage values are stored as one-decimal `numeric(5,1)` only on alert snapshots; live percentages are computed.

**Rationale**: FR-012, FR-026, FR-031, FR-051, and Constitution X. The academic-structure plan established the same date handling.

**Alternatives considered**: UTC dates (rejected: a school day near midnight would land on the wrong date); browser time zone (rejected: untrusted client input); storing percentage as a float (rejected: threshold equality must be exact at one decimal).

---

## R13 — Reporting scale is sized without materialization

**Decision**: Index `student_attendance_record` for the two dominant reads: `(offering_id, attendance_date, status) WHERE superseded_at IS NULL` for the class-date view and approval batch, and `(offering_id, student_id, attendance_date) WHERE superseded_at IS NULL` for one student's percentage. Calculate class-wide percentages with one grouped aggregate per page, not one query per student.

**Rationale**: SC-011 (200 classes, 5,000 students, 90 dates per session, 2 views within 2 s) needs bounded page queries. FR-021 requires verifiable counts in the class view, which the same aggregate produces.

**Alternatives considered**: A percentage cache table (rejected in R5); per-student queries in a list (rejected: N+1 at 5,000 students); a separate reporting store (rejected: no requirement and no second database).

---

## R14 — Known dependency gaps

**Decision**: Record what the feature needs from boundaries that no approved specification yet provides, and fail closed until each exists:

| Gap | Required contract | Behavior without it |
|---|---|---|
| Student identity and class membership | `StudentDirectoryPort.getStudentMembership(studentId, offeringId)` returning identity and membership from/to | Deny or fail closed with `student_membership_unavailable`; no percentage, approval, or alert |
| Student portal account link | `StudentDirectoryPort.resolveStudentAccount(principal)` | Own-attendance route returns `403 student_link_unavailable` when unlinked or ambiguous |
| Notification delivery | `NotificationPort.enqueueLowAttendanceAlert` and `getDeliverySummary` | Alert row is created with `delivery_state = pending`; operational retry command records attempts; no rollback of attendance |
| School time zone | Existing settings read boundary | Date-sensitive operations fail closed with `settings_unavailable` |
| Audit writer | Existing append-only writer and field mapping | Every change aborts with `503 audit_unavailable` |

**Rationale**: These are real integration boundaries, not product scope. The 006 plan established the same pattern for the teacher directory. Tests use deterministic fixtures; production never substitutes a fixture.

**Alternatives considered**: Inventing a student module inside attendance (rejected: scope violation); writing to another module's tables (rejected: ownership violation); continuing without membership and assuming all students belong (rejected: silently wrong percentages).
