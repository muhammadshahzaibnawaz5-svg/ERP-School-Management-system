# Implementation Plan: Student Attendance Approval, Percentage, and Low-Attendance Alerts

**Branch**: `007-student-attendance-ACD05` | **Date**: 2026-12-04 | **Spec**: [spec.md](./spec.md)

**Input**: Feature specification from `/specs/007-student-attendance-ACD05/spec.md`

**Scope gate**: This plan implements only ACD-05 (Student attendance view and approve and calculate percentage and send low attendence alerts to students). Attendance capture under `TCH-03`, device-based attendance (`DEV-01`, `DEV-02`), teacher self-attendance (`TCH-08`), staff attendance and leave (`STF-03`), examinations, marks, results, report cards, test sessions, subjects, sections, timetable, enrollment, and finance are not planned. Academic structure (ACD-01 through ACD-04), student identity and membership, message delivery (`MSG-01`, `MSG-02`), settings, authorization, and audit are consumed, not redefined. `Requirements.md` remains unchanged.

## Summary

Deliver the student attendance module of the School ERP: authorized approvers decide recorded class attendance, students and authorized staff view approved attendance, every student's session-to-date percentage is derived from approved records and the session's published working-day calendar, and each student receives one low-attendance alert per continuous below-threshold period. Attendance is corrected only through a reasoned, superseding version, working-day changes from a newer published calendar are absorbed without rewriting history, and every sensitive action commits atomically with append-only audit evidence.

**Technical approach**: One NestJS module (`student-attendance`) inside the existing npm-workspaces modular monolith, with PostgreSQL 16 as the store and one forward-only migration (`0007_student_attendance`). Four tables: versioned attendance records with a partial unique index enforcing one current version per student, class offering, and date; effective-dated threshold configuration per session; one alert-state row per student and offering that makes the below-threshold episode deterministic; and immutable alert history with a unique episode key so a duplicate alert is physically impossible. Percentages are derived per request from indexed approved records and the academic-structure working-date read model; no percentage is materialized, so "exactly one current calculation" is true by construction. Alert evaluation runs synchronously in the same transaction for the per-student events (approval, rejection, correction) and as one bounded set-based session sweep for threshold changes and calendar revisions becoming current; there is no queue, worker, or scheduler. Notification delivery is delegated to `MSG-01`/`MSG-02` through a port, and a delivery failure never reverses an approval. The API is versioned, additive, private (`no-store`), and exposes stable record, offering, threshold, and alert identifiers so later academic features can reference them without changing this module.

## Technical Context

**Language/Version**: TypeScript 5.x on Node.js 24 LTS (API); React 19 + TypeScript 5.x (attendance and approval UI).

**Primary Dependencies**: NestJS 11, Prisma 6, PostgreSQL 16, Zod, Pino, React 19, Vite 7, TanStack Query, React Hook Form, Radix UI primitives, i18next, Vitest, Supertest, Testcontainers, Playwright, OpenAPI/JSON-Schema validation. Consumed-not-added: existing authentication and session policy, existing role/permission catalog and authorization guard, existing academic-structure session/class/offering/calendar read model, existing student directory identity and class membership, existing school-settings time zone and locale presentation, existing notification templates and delivery (`MSG-01`/`MSG-02`), existing append-only audit writer.

**Storage**: PostgreSQL 16 (`lms_app`). One migration `backend/prisma/migrations/0007_student_attendance/migration.sql` creates `student_attendance_record`, `student_attendance_threshold`, `student_attendance_alert_state`, and `student_attendance_alert`, with enums, partial unique indexes, check constraints, version-chain triggers, and references to the existing `audit_event` table through the audit boundary. No second database, cache, search engine, queue, file store, or percentage materialization is introduced.

**Testing**: Vitest unit and application tests; Supertest HTTP contract tests; Testcontainers PostgreSQL for the current-version index, version-chain trigger, batch atomicity, alert uniqueness, threshold history, concurrent decisions, and audit atomicity; JSON-Schema tests for audit, academic-structure read, student-directory, and notification models; OpenAPI validation; Playwright for keyboard, focus, state, responsive, and text-enlargement journeys; a scripted usability and comprehension study for SC-001 and SC-008; a seeded scale fixture for SC-011 and SC-012.

**Target Platform**: Linux container runtime for the API; managed PostgreSQL 16 in deployment; developer machines via Docker Compose. Supported browsers are the school's approved desktop and tablet browsers. Supported CSS viewport widths are 320, 360, 768, 1024, 1280, and 1440 px, with representative heights of 568, 640, 1024, 800, 900, and 900 px; documented layout breakpoints are 480, 768, and 1024 px. Text enlargement to 200% and reflow at 400% (at a 1280 px viewport) must preserve content and actions. The contrast target is WCAG 2.2 AA: at least 4.5:1 for normal text and 3:1 for large text and user-interface components. Automated checks plus a manual keyboard and screen-reader review cover every critical journey.

**Project Type**: Web application (REST API + SPA) delivered as the npm-workspaces modular monolith established by `specs/001-roles-permissions/plan.md` and extended by `specs/006-academic-structure-ACD01-ACD04/plan.md`.

**Performance Goals** (delivery checks, not new product requirements): single-record read and one student's percentage p95 ≤ 300 ms; class attendance list p95 ≤ 400 ms; class percentage page p95 ≤ 700 ms; approval, rejection, and correction including audit p95 ≤ 500 ms; alert creation and notification enqueue p95 ≤ 400 ms; threshold change sweep for 5,000 students p95 ≤ 8 s; calendar-publication sweep p95 ≤ 10 s. These targets size indexes and fixtures; they add no product scope.

**Constraints**:

- No attendance-capture route, field, or screen; no device, biometric, RFID, QR, teacher self-attendance, staff attendance, examination, mark, result, subject, or timetable table, field, or route is introduced.
- Decisions and configuration are allowed only while the session is Active. Draft sessions deny with `session_not_active`; Closed and Archived sessions are read-only with `session_closed`.
- Only a current Approved record counts. Pending, rejected, and unrecorded working dates are excluded from both counts and disclosed as awaiting approval; the percentage is session-to-date from the session start date through the calculation date.
- Exactly two attendance values exist, `present` and `absent`. Any other captured value fails closed with `unsupported_attendance_value`; extending the set requires a `Requirements.md` amendment.
- One current record version exists per student, offering, and date. Approving or rejecting an already Approved record is idempotent; a correction supersedes and preserves the prior version.
- Only the current Published calendar revision determines eligible dates. A Draft revision, a missing revision, or an unavailable academic-structure port fails closed; no percentage is presented as current.
- Attendance has no delete operation. Records, thresholds, alerts, alert state, and audit events are retained; corrections supersede, thresholds close, and alerts are append-only.
- Every protected route requires an authenticated principal and an explicit attendance capability for the active school context; deny by default and re-check at execution time.
- The school-local date is resolved from settings. Date-sensitive operations fail closed with `settings_unavailable` if the time zone cannot be resolved; UTC is never substituted.
- All state changes and their audit events commit in one transaction; an audit-write failure aborts the change with `503 audit_unavailable`.
- Notification delivery failure never reverses or blocks an approval, correction, threshold change, or calendar publication. An operational idempotent retry command handles alerts without a message reference.
- Responses are private and uncached (`Cache-Control: no-store`); no attendance response is served from a shared cache.
- Alert evaluation is synchronous and set-based; no queue, worker, or scheduler is added.

**Scale/Scope**: Planning assumption for one school branch: ≤ 10 sessions of history, ≤ 200 reusable classes, ≤ 2,000 offerings, ≤ 5,000 students, ≤ 90 working dates per session, ≤ 450,000 current record versions per session, ≤ 500 attendance alerts per session, and ≤ 60 concurrent authorized staff. These figures size indexes, fixtures, and timeouts; they add no product scope.

## Constitution Check

*GATE: evaluated before Phase 0 research and re-evaluated after Phase 1 design.*

| Principle | Pre-research gate | Evidence / planned enforcement |
|---|---|---|
| I. Requirements authority and traceability | PASS | Behavior maps only to ACD-05 and named upstream inputs (`TCH-03`, `STU-01`, `STU-02`, `MSG-01`, `MSG-02`). Every route, field, transition, and test cites an FR or SC; capture, device attendance, and other modules remain excluded. |
| II. Module ownership and separation | PASS | `student-attendance` owns record versions, threshold versions, alert state, and alerts. Academic structure owns sessions, offerings, and working dates; the student directory owns identity and membership; messaging owns delivery; audit owns persistence. One-way read ports only. |
| III. Least-privilege access control | PASS | Seven independent capability slots on existing roles, deny-by-default. Recording under `TCH-03` grants no decision or correction right. No new product role or permission definition. |
| IV. Authentication and authorization enforcement | PASS | Authenticated principal on every route; server-side guard re-checks capability, school context, and target. Supplied student, record, status, percentage, threshold, and role claims are rejected as substitutes for authorization. |
| V. Privacy and secure data handling | PASS | Only the student identifier, class context, dates, values, counts, and delivery outcome needed for ACD-05 cross the boundary. Allowlisted responses, `no-store`, no guardian data, no message bodies, and denials disclose no protected details. |
| VI. Immutable auditability and historical integrity | PASS | Append-only audit in the same transaction for every decision, correction, threshold change, alert creation, delivery failure, and denial. Rejected and superseded versions, closed threshold versions, and alerts are preserved; no delete path exists. |
| VII. Validation and duplicate prevention | PASS | Zod boundary validation plus a partial unique index for one current version, a unique episode key for one alert, effective-dated threshold uniqueness, checks on values and reasons, and concurrency tests for decisions, corrections, and alert creation. |
| VIII. Test-first verification | PASS | Unit tests for percentage arithmetic, rounding, eligibility, and episodes; integration tests with real PostgreSQL for constraints and atomicity; authorization matrix; contract tests; Playwright journeys; serialized fixtures; scale fixture; scripted usability evidence. |
| IX. Reliability, recovery, observability | PASS | One transaction per command; fail-closed dependency reads with safe codes; structured logs carry correlation ids and safe identifiers; existing encrypted backup and restore cover the new tables and audit evidence. |
| X. Accessible, localizable interfaces | PASS | Keyboard-operable attendance, approval, correction, settings, denial, and history journeys; visible focus; programmatic names; associated feedback; non-color meaning; WCAG 2.2 AA contrast; documented viewports; 200% text enlargement and 400% reflow; externalized strings; school-local dates and percentages. |

No gate fails. No exception is required and no requirements amendment is needed.

## Design Overview

### Component ownership

| Component | Accountable owner | Owns | Explicitly does not own |
|---|---|---|---|
| `student-attendance` domain | Student Attendance lead (Backend) | Record-version rules, approval and rejection transitions, correction chain, percentage arithmetic, threshold versions, alert episodes, eligibility intersection | Attendance capture, session/class/calendar definitions, student identity or membership, message delivery, audit storage |
| `student-attendance` application | Student Attendance lead (Backend) | Approve, reject, correct, view, calculate, configure threshold, evaluate alerts, sweep, operational retry | Capture screens, device handling, teacher self-attendance |
| `student-attendance` API | Student Attendance lead (Backend) | Versioned routes, DTOs, Problem Details, pagination, `no-store`, optimistic version checks | Business rules of consumed modules |
| `student-attendance` UI | Student Attendance lead (Frontend) | Student attendance and percentage view, class attendance and approval screen, correction dialog, settings form, alert history, state panels | Attendance marking, student profile editing, message template editing |
| existing `academic-structure` read port | Academic Structure owner | Session window and status, offering and class, current Published revision, working dates, holidays, revision-published event | Attendance records, percentages, alerts |
| existing `student-directory` read port | Student Records owner | Student identity, class membership period, student-account link | Attendance decisions, percentages, alerts |
| existing `notification` port | Communication owner | Template rendering, channel delivery, retries, delivery status | Alert episode rules, percentage calculation, attendance decisions |
| existing `authorization` | Identity and access owner | Capability decisions for the current school context | Capability definitions added here |
| existing `settings-read` port | Settings owner | School time zone, base locale, date presentation | Attendance dates and percentages |
| existing `audit` | Security and audit owner | Append-only event persistence and restricted reading | Feature decisions |

Dependency direction is one-way: `student-attendance` → academic structure, student directory, notification, settings, authorization, audit. None of those modules imports `student-attendance` internals in this feature.

### Core domain rules

**Record identity and versions.** A record identifies one student, one session-class offering, one attendance date, one value, one status, the recorder, and the recording time. Every version is retained. `UNIQUE (offering_id, student_id, attendance_date) WHERE superseded_at IS NULL` makes "one current version" a database fact. A decision mutates decision columns and increments `version`. A correction inserts a new current row with `supersedes_id`, sets `superseded_at` and `superseded_by_id` on the prior row, and carries a required reason. A rejected row is superseded when the date is recorded again. A trigger blocks changes to the recorded identity, recorded value, recorder, dates, and supersession link, and blocks every delete.

**Approval and rejection.** Only a Pending record is decided. A decision requires `attendance.approve` or `attendance.reject` and an Active session. The date must be a working date in the current Published revision, not in the future in the school-local date, inside the session, and inside the student membership. Approving an Approved record is an idempotent no-op. A rejection requires a non-blank reason, leaves the recorded value and recorder intact, never counts as present, and permits the date to be recorded again. A batch approval of selected records or all pending records for one offering and date is atomic; `expectedPendingCount` or per-record `version` detects a concurrent change, and the whole batch is rejected with `409 stale_version` with no partial decision.

**Percentage.** `percentage = round(present × 1000 / counted) / 10` with half-away-from-zero, where `counted` is eligible dates with a current Approved Present or Absent record and `present` is those with Approved Present. Pending, rejected, and unrecorded eligible dates are excluded from both counts and reported as `awaiting`. The period is the session start date through the calculation date; a date filter affects only listed records. `state` is `not_available` when `counted = 0`, `provisional` when `awaiting > 0`, otherwise `final`. An exactly-equal percentage is `at` the threshold, never `below`. Percentages are derived on request from a grouped aggregate; acceptance of a record and a calendar revision become current are reflected immediately with no stored value to refresh.

**Eligibility.** A date is eligible only when it is inside the session's inclusive range, inside the student's membership, inside the current Published revision's working weekdays, not covered by a holiday in that revision, and not later than the calculation date. A date that a newer revision makes non-working stops being eligible while its approved row remains readable history; a date that becomes working becomes eligible and joins `awaiting` until it has an approved record.

**Threshold.** Each session has one effective threshold version: a whole number 1–100, default 75, and a minimum eligible working dates, whole number 1–100, default 15. The default is not persisted. A change closes the current row with `effective_to` and inserts a new row with `effective_from`. Prior alerts keep the threshold and minimum snapshot that produced them. The change applies to later calculations only and triggers one session sweep.

**Alert episodes.** `student_attendance_alert_state` holds one row per student and offering with `is_below`, `episode_id`, and `alerted_in_episode`. Evaluation locks the row and computes the percentage:

- at or above the threshold: the episode ends; `is_below = false` and `alerted_in_episode = false`;
- below and not previously below: a new `episode_id` begins; nothing is sent yet unless the minimum condition is met in the same evaluation;
- below, not yet alerted, minimum elapsed condition met, and at least one Approved record: insert one alert for the episode and mark it alerted;
- below and already alerted: no message.

`UNIQUE (offering_id, student_id, episode_id)` makes a duplicate alert impossible; insertion uses `ON CONFLICT DO NOTHING`, and only the inserting transaction enqueues the message. An alert is never retracted, and no recovery message exists. The minimum condition is met when at least the configured number of eligible working dates has elapsed from the session start date through the calculation date, or when the calculation date is the student's final eligible working date in the session.

**Alert triggers.** Per-student evaluation runs synchronously inside approval, rejection, and correction transactions. Threshold and minimum changes and a calendar revision becoming current run a session-wide set-based sweep in the same request transaction; the sweep aggregates counts by student in one grouped query, then updates state and inserts alerts. It is idempotent and safe to repeat, and an operational command can re-run it after a failed request. There is no queue, worker, or scheduled job.

### API surface

All routes are under `/api/v1`, return `application/json` except Problem Details, and set `Cache-Control: no-store`. Mutating requests carry `version`. A mismatch returns `409 stale_version` without state change. List endpoints use `page` and `pageSize` (1–100, default 25) with stable ordering.

| Area | Routes |
|---|---|
| Class records | `GET /sessions/{sessionId}/attendance/records` (offering, date range, status, history flag); `GET /sessions/{sessionId}/attendance/records/{recordId}` |
| Approvals | `POST /sessions/{sessionId}/attendance/approvals` (selected records or all pending for one offering and date); `POST /sessions/{sessionId}/attendance/records/{recordId}/rejection`; `POST /sessions/{sessionId}/attendance/records/{recordId}/corrections` |
| Percentages | `GET /sessions/{sessionId}/attendance/percentages` (offering, optional student, paginated) |
| Settings | `GET /sessions/{sessionId}/attendance/settings`; `PUT /sessions/{sessionId}/attendance/settings` |
| Alert history | `GET /sessions/{sessionId}/attendance/alerts` (offering, optional student, delivery state) |
| Self-service | `GET /me/attendance`; `GET /me/attendance/alerts` |
| Operations | Idempotent retry command for alerts without a message reference; idempotent session sweep command payload; no product route and no scheduler |

### Approval and decision path

1. Guard resolves the principal, active school context, target offering, and `attendance.approve` (or `attendance.reject`).
2. Resolve the session window and status from academic structure; require Active.
3. Resolve the school-local date; require the attendance date to be on or before it, inside the session, and inside the student membership.
4. Resolve the current Published revision and require the date to be a working date; a Draft or missing revision fails closed.
5. Lock the selected current rows in deterministic id order; verify `version` or `expectedPendingCount`.
6. Update each Pending row to Approved or Rejected with the decision actor, time, and reason, incrementing `version`; an already Approved row is counted as skipped.
7. Lock and re-evaluate `student_attendance_alert_state` for each affected student in the same transaction.
8. Insert the audit events in the same transaction; a failure aborts everything.

### Correction path

1. Require `attendance.correct` and an Active session.
2. Lock the current row and require Approved; pending or rejected returns `409 invalid_status_transition`.
3. Require a non-blank reason and a valid Present or Absent value.
4. Mark the current row superseded and insert the new Approved current version with `supersedes_id`, the corrector, and the reason.
5. Re-evaluate the alert state in the same transaction; at most one alert results.
6. Insert the audit event in the same transaction.

### Alert delivery path

1. The alert row commits with the calculation snapshot, threshold and minimum snapshot, counts, calculation date, and calendar revision.
2. The notification port is asked to enqueue the low-attendance template for the linked student with localized parameters.
3. The returned message reference, delivery state, attempt count, time, and safe failure code are recorded on the alert row.
4. A failure never rolls back the approval, correction, threshold change, or publication; the operational retry command re-enqueues alerts that lack a message reference, and retries cannot create a second alert.
5. An unavailable notification boundary returns a recorded failure and leaves alert delivery `pending`/`failed`; no attendance state is blocked.

### Permission wiring (dependency, not product scope)

| Protected action | Capability slot | Notes |
|---|---|---|
| View one's own approved attendance, percentage, and alerts | `attendance.own.view` | Linked student only; unlinked or ambiguous returns `403 student_link_unavailable` |
| View class records, statuses, counts, and percentages | `attendance.class.view` | Read-only administrative scope |
| Approve pending records | `attendance.approve` | Working dates only; no correction right |
| Reject pending records | `attendance.reject` | Reason required; independent of approval |
| Correct an approved record | `attendance.correct` | Reason required; independent of approval |
| Configure threshold and alert minimum | `attendance.threshold.manage` | Cannot decide attendance |
| View alert history and delivery outcome | `attendance.alert_history.view` | Cannot edit, delete, resend, or fabricate |

Record reads accept `attendance.class.view`; own reads require `attendance.own.view` and a resolved account link. Slots are wiring aliases mapped to grants owned by Roles & Permissions. Absent a catalog mapping, every call is denied. No role, permission definition, or administration screen is added.

### Concurrency and idempotency

| Race | Control | Result |
|---|---|---|
| Two approvers decide one record | Conditional update on `status = 'pending'` and `version`; row lock | One decision; the other gets `409 stale_version` or `409 already_decided` with one audit event |
| Two batch approvals overlap | Row locks in id order plus `expectedPendingCount` | One accepted batch; the other `409 stale_version`; no partial state |
| Two corrections of one record | Row lock plus partial unique index on the current version | One correction accepted; the other `409 stale_version`; one current version |
| Approval and correction interleave | Correction requires the current row to be Approved and locked | One linear order; no lost update |
| Two alert evaluations for one student | `student_attendance_alert_state` row lock plus unique episode key | One alert; a second evaluation is a no-op |
| Calendar sweep and a per-student approval overlap | State row lock; alert inserted with `ON CONFLICT DO NOTHING` | One alert per episode; percentages both current |
| Two threshold changes | Current-row lock plus effective-dated uniqueness | One current configuration; one stale response |
| Threshold change and a sweep | Threshold row snapshot read in the sweep transaction | Alerts use a single consistent threshold |

### Audit behavior

The feature appends to the existing append-only audit boundary in the same transaction as each change. Actions are `attendance.approved`, `attendance.rejected`, `attendance.corrected`, `attendance.threshold.changed`, `attendance.minimum.changed`, `attendance.alert.created`, `attendance.alert.delivery_failed`, and `attendance.access.denied`. Each event carries actor, action, server time, school context, target, outcome, safe reason or submitted reason, correlation id, and a privacy-minimized before/after snapshot of value, status, decision actor, dates, threshold, minimum, percentage, counts, calculation metadata, and delivery state. No guardian, contact, credential, or message body is written. A denied action still denies when the audit writer is unavailable. Triggers protect rejected and superseded versions, threshold history, and alert rows from ordinary mutation or deletion.

### Compatibility with academic structure and later modules

- Session and offering identifiers, record and alert identifiers, and threshold version identifiers are stable UUIDs exposed in versioned read contracts.
- Working dates are read from the academic-structure port only; this module never copies weekdays or holidays except as an immutable alert snapshot.
- Alert snapshots cite the Published revision that produced them, so a historical alert is reproducible after later revisions.
- The migration is forward-only and additive; no existing column is repurposed and no record is destructively rewritten.
- Later timetable, examination, and marks features add their own tables and reference offerings; this module adds nothing to their concepts.

### Known dependency gaps

- **Student identity and membership:** No approved student-module specification exists yet. The plan consumes `StudentDirectoryPort.getStudentMembership(studentId, offeringId)` and `resolveStudentAccount(principal)`. Until the owner supplies it, approval, percentage, and alerting fail closed with `503 student_membership_unavailable`, and the own-attendance route returns `403 student_link_unavailable` for unlinked or ambiguous accounts. Tests use a deterministic fixture; production has no fixture fallback.
- **Student portal link:** The own-attendance and own-alert routes need the account-to-student link. Until it exists, those routes deny as above.
- **Notification templates and delivery:** `MSG-01`/`MSG-02` are not yet specified. The plan defines the required template code, payload, and delivery summary in `contracts/notification.schema.json`. Until the boundary exists, alerts are created with `delivery_state = pending` and no message reference; the operational retry command reports the boundary as unavailable; approvals and corrections proceed.
- **School time zone:** The settings boundary must supply the IANA zone. Until it does, date-sensitive operations fail closed with `503 settings_unavailable`; no UTC or browser zone is substituted.
- **Audit schema:** The plan reuses the existing writer and documents the fields it relies on; if the writer uses different column names, the adapter maps them, and the feature never writes the audit table directly.

## Validation and Test Strategy

| Area | What is proved | Level |
|---|---|---|
| Record identity and versions | One current version per student, offering, and date; rejected and superseded history retained; no delete; recorded identity and value immutable | Unit, integration, concurrency |
| Approval | Selected and all-pending batches atomic; idempotent re-approval; reason required for rejection; non-working, future, out-of-session, and out-of-membership dates rejected | Unit, integration, concurrency |
| Corrections | Approved-only, reason required, superseding version current and prior readable, independent capability, one current version under concurrent correction | Unit, integration, authorization, concurrency |
| Percentage | Approved-only counts; session-to-date scope; membership and session bounds; holiday, weekend, missing, pending, rejected, and zero-count cases; one-decimal rounding; exact-threshold not below | Unit, property-style fixtures, integration |
| Alerts | One alert per episode; recovery ends the episode; exact-threshold silence; minimum elapsed rule; threshold and calendar snapshots; no retraction; no recovery message | Unit, integration, concurrency, contract |
| Calendar revisions | Holiday added and removed; approved rows retained as history; date becomes eligible and joins awaiting; sweep bounded and idempotent | Integration with academic-structure fixture |
| Session lifecycle | Active-only decisions; Closed and Archived read-only; final calculation disclosed as provisional when records remain unapproved | Unit, integration |
| Authorization | Allow and deny for seven capabilities; cross-context denial; unlinked and ambiguous student accounts; recorder without approval or correction; revocation after screen load | Authorization matrix, integration |
| Audit and atomicity | One correlated event per decision, correction, threshold change, alert, delivery failure, and denial; audit failure rolls back; history triggers block mutation | Audit fault injection, integration |
| Contracts | OpenAPI, Problem Details, audit, academic-structure read, student-directory, and notification schemas; extra fields rejected | Contract |
| Accessibility | Keyboard-only student view, approval, rejection, correction, settings, alert history, denial, and read-only journeys; focus, names, associated errors, no color-only meaning, supported viewports, 200% text, 400% reflow | Playwright + axe, manual keyboard, manual screen-reader |
| Performance and scale | Command, list, percentage page, threshold sweep, and publication sweep budgets; 200 classes, 5,000 students, 90 dates per session, two sessions remain coherent and searchable | Load test with seeded fixtures |
| Usability and comprehension | SC-001 first-attempt completion within 3 minutes; SC-008 correct percentage, provisional state, and threshold status after one review | Scripted study with representative users |
| Scope | No capture, device attendance, teacher self-attendance, staff, examination, marks, results, report-card, test-session, subject, section, or enrollment surface | Scope review |

### Success-criterion coverage

| Criterion | Primary proof |
|---|---|
| SC-001 | Scripted usability study with 12 representative approvers |
| SC-002 | Percentage fixtures across weekend, holiday, boundary, membership, future, absent, pending, rejected, missing, and zero-count cases |
| SC-003 | Threshold boundary tests at exactly the threshold and at 0.1 below |
| SC-004 | Alert-sequence integration tests for continuously below, recovery, and new drop |
| SC-005 | Authorization matrix, cross-context, and self-only tests |
| SC-006 | Audit fault injection for every sensitive action and denial |
| SC-007 | Transaction failure and dependency-failure tests |
| SC-008 | Scripted comprehension check with 12 representative students |
| SC-009 | Playwright/axe at documented viewports, 200% text enlargement, 400% reflow, manual keyboard and screen-reader review |
| SC-010 | Scope review against the explicit exclusions |
| SC-011 | Seeded scale fixture, class-page and student-view timing, alert-history coherence |
| SC-012 | Notification fixture timing plus duplicate-alert protection |

## Project Structure

### Documentation (this feature)

```text
specs/007-student-attendance-ACD05/
├── plan.md              # This file
├── research.md          # Phase 0 output
├── data-model.md        # Phase 1 output
├── quickstart.md        # Phase 1 output
├── contracts/
│   ├── student-attendance.openapi.yaml
│   ├── audit-event.schema.json
│   ├── academic-structure-read.schema.json
│   ├── academic-calendar-event.schema.json
│   ├── settings-read.schema.json
│   ├── student-directory.schema.json
│   └── notification.schema.json
├── checklists/requirements.md
└── tasks.md             # /speckit.tasks output, not created here
```

### Source code (repository root)

```text
backend/
├── prisma/
│   ├── schema.prisma
│   └── migrations/0007_student_attendance/migration.sql
├── src/
│   ├── student-attendance/
│   │   ├── api/                     # controllers, DTOs, Problem Details, no-store, version guard
│   │   ├── application/             # approve, reject, correct, view, percentage, settings, alert evaluation, sweep, retry
│   │   ├── domain/                  # eligibility intersection, percentage arithmetic, episode state machine, thresholds
│   │   ├── adapters/                # academic-structure read, student directory, notification, settings, audit write
│   │   ├── persistence/             # Prisma repositories, transactions, constraint mapping, batch aggregates
│   │   ├── cli/                     # idempotent alert retry and session sweep commands (no queue)
│   │   └── student-attendance.module.ts
│   ├── academic-structure/          # existing owner of sessions, offerings, and working dates
│   ├── audit/                       # existing append-only writer (reused)
│   ├── authorization/               # existing policy guard (reused)
│   ├── identity/                    # existing principal adapter (reused)
│   └── settings/                    # existing settings boundary (reused)
└── test/
    ├── unit/
    ├── integration/
    ├── authorization/
    ├── concurrency/
    ├── contract/
    ├── audit/
    ├── scale/
    ├── usability/
    └── fixtures/student-attendance/
frontend/
├── src/features/student-attendance/
│   ├── pages/                       # student attendance, class attendance, approval, correction, settings, alert history
│   ├── components/                  # status panels, percentage chart-free summary, approval table, correction dialog, threshold form
│   └── hooks/                       # queries, optimistic-version handling, conflict display, alert delivery state
└── e2e/
docs/
├── student-attendance.md            # approver and student procedure, percentage and alert semantics
└── verification/
    ├── student-attendance-release.md
    ├── student-attendance-traceability.md
    ├── student-attendance-usability.md
    └── student-attendance-scope-audit.md
```

**Structure Decision**: One feature module inside the modular monolith, matching `001-roles-permissions`, `004-new-admission`, `005-student-portal`, and `006-academic-structure`. Domain rules stay independent of the consumed boundaries through narrow adapters. PostgreSQL is the only store and the only source of version, episode, and history truth. No background worker is added; sweeps and retries are synchronous or operational idempotent commands.

## Complexity and Trade-offs

No constitution violation requires justification. Deliberate choices:

| Decision | Why it is the simplest sufficient option | Rejected alternative |
|---|---|---|
| Partial unique index for the current record version | Makes "one current version" survive concurrent approvers and correctors | Application-only check (race-prone across API replicas) |
| Version chain in one table | Preserves the prior value and makes the supersession link explicit without a second identity table | Mutable row with audit-only trail (FR-016 requires readable prior version) |
| Derived percentage, no materialization | Always current, no refresh job, no staleness, and reproducible from counts | Stored percentage column (fan-out, staleness, second source of truth) |
| One alert-state row per student and offering | Makes the episode rule deterministic without storing every calculation | Deriving episodes from alert timestamps (cannot detect recovery) |
| Unique episode key on alerts | Duplicate alert becomes physically impossible | Deduplicating in the notification layer (cannot know episodes) |
| Effective-dated threshold versions | Preserves the threshold that produced every prior alert | Updating the threshold in place (rewrites alert history semantics) |
| Synchronous set-based session sweep | No queue, worker, or scheduler; one transaction and one sweep path | Background queue (new infrastructure and a second failure mode) |
| Operational idempotent retry command | Recovers alerts without a message reference without new infrastructure | Retry queue for delivery (duplicates messaging ownership) |
| Two attendance values, fail closed | Honors `TCH-03` capture without inventing leave or late rules | Guessed late/half-day weights (invented product rules) |
| Active-session-only decisions | Keeps decisions inside the operational session and matches the closed-session read-only rule | Allowing future-session decisions (ambiguous eligibility and calendar) |

## Success-Criterion Measurement (SC-001, SC-008)

- **Participants**: 32 representative users, none involved in building the feature: 12 authorized approvers from at least two existing roles with `attendance.approve`, and 20 students whose accounts are linked to prepared student identities.
- **SC-001**: Each approver reviews one prepared class date with ten pending records, approves the correct records, and rejects one with a reason on the first attempt. At least 11 of 12 (90%) complete without facilitator correction within 3 minutes from the first interactive screen.
- **SC-008**: After one review of their prepared attendance view, each student states their percentage, whether it is final or provisional, and whether they are at or below the threshold. At least 19 of 20 answer all three correctly, using a fixture where one student is provisional, one is not available, one is below, and one is exactly at the threshold.
- **Evidence**: protocol, prepared data, timings, per-participant results, and exclusions recorded in `docs/verification/student-attendance-usability.md`.

## Post-Design Constitution Re-check

| Principle | Post-design result | Design evidence |
|---|---|---|
| I. Traceability | PASS | Every route, table, and test maps to ACD-05 and a named FR/SC; no adjacent academic concept is added |
| II. Module ownership | PASS | Ownership table; one-way read adapters for academic structure, student directory, notification, settings, audit, authorization |
| III. Least privilege | PASS | Seven independent capabilities, deny-by-default, recorder without decision right |
| IV. AuthN/AuthZ | PASS | Server-side guard per route; context and target re-resolved; supplied status, percentage, threshold, and identity never trusted |
| V. Privacy | PASS | Allowlisted responses, `no-store`, identifier-only audit, no message bodies or guardian data, denial reveals no record |
| VI. Immutable auditability | PASS | Transactional audit; version-chain, threshold-history, and alert triggers; no delete path |
| VII. Validation/duplicates | PASS | Partial unique index, episode key, threshold uniqueness, checks, concurrency tests |
| VIII. Test-first | PASS | Unit/integration/contract/authorization/concurrency/audit/E2E/scale/usability coverage mapped to FRs and SCs |
| IX. Reliability | PASS | One transaction per command, fail-closed dependencies, safe codes, existing backup/restore covers new tables |
| X. Accessibility/localization | PASS | Keyboard/focus/name/contrast/reflow requirements, documented viewports, externalized strings, school-local dates |

**Result**: all gates pass; planning may proceed to task generation. No unresolved `NEEDS CLARIFICATION` remains.
