# Quickstart: Validate Academic Structure and Calendar Planning

**Feature**: `006-academic-structure` | **Date**: 2026-12-04

Proves the feature end to end on a developer machine: create non-overlapping sessions and reusable classes, offer classes, publish revision-controlled calendars, derive working days, assign eligible teachers, end or cancel without losing history, deny without disclosure, and preserve the prior valid state on failure.

Contract and model references: [contracts/academic-structure.openapi.yaml](./contracts/academic-structure.openapi.yaml), [contracts/audit-event.schema.json](./contracts/audit-event.schema.json), [contracts/settings-read.schema.json](./contracts/settings-read.schema.json), [contracts/teacher-directory.schema.json](./contracts/teacher-directory.schema.json), [data-model.md](./data-model.md).

## Prerequisites

| Requirement | Check |
|---|---|
| Node.js 24 LTS and npm 10+ | `node -v` |
| Docker with Compose | `docker compose version` |
| Free local ports `5432` (PostgreSQL) and `3000` (API) | `docker compose ps` |
| Repository installed | `npm ci` |
| Playwright browsers | `npx playwright install chromium` |
| School settings fixture with IANA `Asia/Karachi` | seeder output includes `timeZone: Asia/Karachi` |
| Teacher-directory fixture with eligible, ineligible, unlinked, and ambiguous accounts | seeder output includes the fixture teacher ids |

Do not substitute UTC or the browser time zone. The fixture's school-local date is the basis for activation, close, assignment lifecycle, and current/future views.

## Setup

```bash
# 1. Start PostgreSQL 16
docker compose up -d postgres

# 2. Apply migrations, including 0006_academic_structure
npm run db:migrate --workspace backend

# 3. Load deterministic fixtures:
#    settings time zone, teacher directory states, teacher-account links,
#    10 sessions, 200 classes, revisions, 500 holidays, 2,000 assignments
npm run seed:academic-structure-fixtures --workspace backend

# 4. Start the API and UI
npm run start:dev --workspace backend
npm run dev --workspace frontend
```

Expected after setup:

- `GET /api/v1/health` returns `200`.
- The seeder prints the school-local date, the fixture session/class/revision/offering/assignment ids, the teacher ids, and the admin principal names. Record them.
- The active fixture session starts 30 days before the school-local date and ends 150 days after it; future, closed, and archived fixtures do not overlap.
- The fixture contains one school context only. A second context is used only to prove cross-context denial.

Seed principals (development only):

| Token variable | Capabilities |
|---|---|
| `$TOKEN_VIEWER` | `academic.structure.view` |
| `$TOKEN_STRUCTURE` | `academic.structure.view`, `academic.structure.manage` |
| `$TOKEN_CALENDAR` | `academic.structure.view`, `academic.calendar.manage` |
| `$TOKEN_PUBLISHER` | `academic.structure.view`, `academic.calendar.publish` |
| `$TOKEN_ASSIGN` | `academic.structure.view`, `academic.assignment.manage` |
| `$TOKEN_LIFECYCLE` | `academic.structure.view`, `academic.lifecycle.manage` |
| `$TOKEN_TEACHER` | `academic.assignment.own.view` |
| `$TOKEN_NONE` | none of the above |
| `$TOKEN_OTHER_CONTEXT` | all capabilities, different school context |

Obtain a token with `npm run token --workspace backend -- --principal <name>`.

## Fast verification (automated)

```bash
# Normalization, invalid dates, working-date derivation, assignment lifecycle, eligibility rules
npx vitest run test/unit --workspace backend

# Exclusion constraints, partial unique indexes, triggers, copy-forward, audit atomicity,
# concurrent duplicates/overlaps, failure recovery
npx vitest run test/integration test/concurrency test/audit --workspace backend

# Seven-capability allow/deny matrix, cross-context denial, teacher own-only
npx vitest run test/authorization --workspace backend

# OpenAPI, Problem Details, audit, settings, and teacher-directory schemas
npx vitest run test/contract --workspace backend

# Keyboard, focus, state, responsive, text-enlargement, reflow, denial, validation journeys
npm run e2e --workspace frontend -- --project=chromium

# Seeded SC-014 plan: 10 sessions, 200 classes, 2,000 assignments, 500 holidays
npm run test:scale --workspace backend
```

All suites must pass before the manual scenarios. The usability and comprehension studies for SC-001 and SC-011 follow the protocol in [plan.md](./plan.md#success-criterion-measurement-sc-001-sc-011) and record evidence in `docs/verification/academic-structure-usability.md`.

## Scenario 1 — Sessions, classes, offerings, and identity conflicts (SC-002, SC-003, SC-008)

1. With `$TOKEN_STRUCTURE`, create a Draft session with a unique code and valid inclusive dates.
2. Create three classes; add each to the Draft session.
3. Attempt the same session code with different spacing and letter case.
4. Attempt the same class code with different case.
5. Add the same class to the same session again.
6. Create a second session whose start date equals the first session's end date, then one whose start date is the next day.

**Expected**:

- `201` for the session, classes, and three offerings; each offering references the reusable class rather than duplicating it.
- Duplicate session/class codes return `409 duplicate_code`, name the existing record, and create nothing.
- The duplicate offering returns `409 offering_exists`.
- The shared-boundary session returns `409 session_overlap` and names the conflicting session; the next-day session is accepted.
- No partial session, class, or offering exists after any rejection.

## Scenario 2 — Draft date change validates every dependent record (FR-008)

1. On a Draft session with offerings, create a calendar revision with one holiday near the end of the range, then create an assignment near the start.
2. `PATCH /academic/sessions/{id}` with `startsOn` one day after the assignment start and `endsOn` one day before the holiday end, plus the current `version`.
3. Repeat with a new range that contains both dependents.
4. Repeat with a stale `version`.

**Expected**:

- The invalidating change returns `409 dependent_records_outside_session`, lists every conflicting holiday and assignment in `conflicts`, and leaves the session and dependents unchanged.
- The containing change returns `200` and increments the version.
- The stale version returns `409 stale_version` with no change.

## Scenario 3 — Revision-owned working days and holidays (SC-004, SC-005, FR-025)

1. With `$TOKEN_CALENDAR`, create a Draft revision for the Draft session; record its `version`.
2. Set working weekdays to Monday–Friday using that revision `version`; confirm the returned version increments.
3. Add a one-day holiday on a selected working weekday; add a multi-day holiday on selected weekdays; add a holiday that falls entirely on Saturday/Sunday.
4. Add a holiday that exactly duplicates an existing holiday, then one that partially overlaps it, then one whose range ends after the session ends.
5. Preview the Draft revision across session boundaries and holidays.

**Expected**:

- The preview marks the working-weekday holiday and every date in the multi-day holiday as non-working with the holiday reason.
- The weekend-only holiday is stored, shows `affectsWorkingCount: false`, and does not reduce the count.
- Duplicate/partial overlaps return `409 holiday_overlap` and identify the conflicting holiday; an out-of-session range returns `409 holiday_outside_session`. The revision is unchanged.
- Every derived date and count matches: inside session, selected weekday, and not covered by a holiday.
- `GET /academic/sessions/{sessionId}/working-dates` returns `409`/`no_published_calendar` while no revision is Published; it never exposes the Draft.

## Scenario 4 — Publish, revise, and preserve history (SC-004, SC-007)

1. With `$TOKEN_PUBLISHER`, publish the valid Draft revision using its current `version`.
2. Read the calendar and working dates.
3. With `$TOKEN_CALENDAR`, create a new Draft revision; confirm weekdays and holidays are copied forward.
4. Change a working weekday and remove a holiday in the new Draft, using its `version` for each edit.
5. Re-read the prior Published revision and the operational working dates.
6. Publish the replacement with `$TOKEN_PUBLISHER` using the new Draft's current `version`.

**Expected**:

- The first publish makes the revision the sole current Published revision; prior working dates now use it.
- The new Draft contains the complete copied snapshot. Editing it does not change the prior Published revision or the operational working dates.
- Publishing the replacement marks the prior revision `superseded`; it remains readable with its original weekdays and holidays.
- A Draft with no working weekday cannot be published: `409 missing_working_weekday`.
- A Published or Superseded revision cannot be edited or deleted: `409 published_revision_immutable`; only a never-published Draft of an open calendar can be discarded.

## Scenario 5 — Assign, reject overlap, end, cancel, and preserve history (SC-006)

1. With `$TOKEN_ASSIGN`, assign the eligible fixture teacher to an offered class for an in-range period.
2. Assign the same teacher to the same offering for an exactly overlapping period, then for a partially overlapping period.
3. Assign a second eligible teacher to the same offering for an overlapping period; assign the first teacher to a different offered class for an overlapping period.
4. End the first assignment with an effective end date and reason; then create a later non-overlapping assignment for the same teacher and offering.
5. Create a future assignment and cancel it with a reason. Attempt to cancel the now-Ended assignment and to change an assignment's dates.

**Expected**:

- The first assignment is `201`; its lifecycle is `planned` if it starts in the future, otherwise `active`.
- Exact and partial overlaps for the same teacher and offering return `409 assignment_overlap` and name the conflicting assignment.
- Different teachers on the same class and the same teacher on different classes are accepted (FR-030).
- Ending preserves the recorded period and sets the derived lifecycle to `ended`; no later date treats it as current. The replacement is accepted because it starts after the early end.
- Cancellation sets `cancelled` and preserves the prior state. Cancelling an Ended assignment or editing recorded teacher/offering/dates returns `409 invalid_state_transition` or `409 reason_required`.

## Scenario 6 — Teacher eligibility loss and recovery (FR-032)

1. Create a Planned assignment for the eligible fixture teacher whose start is in the future.
2. Create an Active assignment for the same or another eligible fixture teacher with a range spanning today.
3. Send a `TeacherEligibilityChangeBatch` with `eligible: false` and an effective date before the Planned start and inside the Active range.
4. Replay the same batch; also run `npm run academics:reconcile-eligibility --workspace backend`.
5. Attempt a new assignment for either teacher.
6. Send an `eligible: true` change and create a new future assignment.

**Expected**:

- The Planned assignment becomes `cancelled` with reason `teacher_ineligible`; the Active assignment becomes `ended` on the eligibility-loss date with the same reason. History and the original periods remain.
- The replay produces zero additional changes and no duplicate audit evidence.
- New assignments for the ineligible teacher return `409 teacher_ineligible` and create nothing.
- After the eligible-again change, a new future assignment is accepted; prior cancellations/endings remain unchanged.
- If the teacher directory is unavailable, assignment creation returns `503 teacher_eligibility_unavailable` and creates nothing.

## Scenario 7 — Code and name locks (FR-007, FR-011)

1. On a Draft session, change its code and display name.
2. Activate it, then attempt to change its code, dates, and display name; close and archive it and attempt the same.
3. Create a class with no offering and change its code and name.
4. Add it to a session, then attempt to change its code; change its name.
5. Inactivate, reactivate, and archive the class; attempt name and code changes after archival.

**Expected**:

- Draft session code/name changes succeed; activation locks code and dates; the display name remains editable until Closed; Closed/Archived reject all but the archival transition.
- Class code change succeeds before the first offering and returns `409 code_locked` afterward; the display name remains editable until Archived.
- Inactive and Archived codes cannot be reused by a new class or session: `409 duplicate_code`.
- Every permitted and rejected change is audited.

## Scenario 8 — Lifecycle, activation prerequisites, and read-only history (SC-007)

1. Try to activate a Draft with no offering, then one with only an Inactive class offering, then one without a Published calendar, then one with a Published calendar with no working weekday.
2. Complete the prerequisites and activate using the current session `version`. Attempt to activate the already-Active fixture session or a second Draft.
3. After the end date, close the session using its current `version`; attempt a calendar edit, offering add/remove, assignment creation, and class archive that still depends on current data.
4. Archive the Closed session using its current `version` and attempt any change.

**Expected**:

- Each incomplete activation returns `409` with the specific code (`dependent_records_exist`, `no_available_offering`, `no_published_calendar`, `missing_working_weekday`) and no state change.
- A second activation returns `409 active_session_exists`; neither session changes.
- Close is rejected before the end date and accepted on/after it. Closing closes the calendar; calendar/assignment/offering changes are rejected; the session and history remain readable.
- Archiving preserves every class, offering, revision, holiday, and assignment; zero assignments are current after the end date (SC-007).

## Scenario 9 — Teacher self-service and authorization boundaries (SC-008)

1. With `$TOKEN_TEACHER`, call `GET /academic/me/assignments`; compare against the linked teacher's current/future assignments.
2. Attempt to call the administrative assignment list, session list, class list, calendar list, and any lifecycle route with the same token.
3. Call each route with `$TOKEN_NONE`, with `$TOKEN_OTHER_CONTEXT`, and after revoking the needed capability mid-session.
4. For a linked teacher with an ended or cancelled assignment, confirm it is absent from the current/future view but remains in administrative history.

**Expected**:

- The teacher sees only their own current and future assignments and the session/class context needed to understand them; no other teacher's id or assignment appears.
- Every administrative route returns `403` for the own-view-only token; no record details are disclosed and nothing changes.
- No token returns `403` (or `401` when unauthenticated) with a correlated Problem Details body; cross-context calls reveal nothing.
- Ended/cancelled history is absent from self-service and present in the administrative view.

## Scenario 10 — Fast failure, audit evidence, and recovery (SC-009, SC-010)

1. For a successful create, publish, activate, close, end, cancel, and permitted deletion, inspect the appended audit event through the existing audit reader (owner-only SQL in development if no reader is exposed).
2. For a duplicate, overlap, denial, invalid transition, and validation failure, inspect the rejected/denied event.
3. Inject an audit-writer failure during a create/publish/end; inject a settings-time-zone failure during activation/close; inject a teacher-directory failure during assignment creation.
4. Repeat the request after the dependency recovers.

**Expected**:

- Every successful change has exactly one correlated event with actor, action, server time, target, outcome, before/after safe context, and reason where required.
- Rejected and denied actions create evidence with a safe reason and no protected record details; no partial row exists.
- Audit failure returns `503 audit_unavailable` and rolls back the whole change. Settings failure returns `503 settings_unavailable`; teacher failure returns `503 teacher_eligibility_unavailable`; the prior valid state remains current.
- Retrying after recovery produces one correctly recorded result.

## Scenario 11 — Accessibility and local date presentation (SC-012, FR-042–FR-044)

1. Complete the create-session, add-offering, edit-calendar, publish, assign, end/cancel, denial, and validation journeys by keyboard only.
2. Repeat at 320, 360, 768, 1024, 1280, and 1440 px widths, at 200% text enlargement, and at 400% reflow (1280 px viewport).
3. Use a screen reader on the same journeys; check names, roles, descriptions, focus order, associated errors, and status announcements.
4. Verify contrast and that Draft/Active/Inactive/Ended/Closed/Cancelled/Archived are distinguishable in text, not color alone.

**Expected**:

- Every required action is reachable with visible focus; no required action is hidden; no page-level horizontal scrolling occurs except inside a labeled, keyboard-reachable data table.
- Feedback is associated with its field or action; no meaning relies on color; contrast meets WCAG 2.2 AA.
- Dates and weekdays follow the school's approved locale and local date conventions while stored/comparison values remain unambiguous.

## Scenario 12 — Scale and reviewability (SC-014)

1. Run the seeded SC-014 fixture (10 sessions, 200 classes, 2,000 assignments, 500 holidays).
2. Search sessions/classes by normalized code variants; filter assignments by session, class, teacher, lifecycle, and effective date; page through all results; open details.
3. Compare the displayed counts and records against direct read of the fixture's known expected sets.
4. Measure the p95 budgets: list ≤ 400 ms, single command ≤ 500 ms, publish ≤ 800 ms, preview ≤ 500 ms, reconciliation ≤ 5 s.

**Expected**:

- Every record is searchable and reviewable; none is missing, duplicated, or misattributed.
- Lifecycle filters and current/future filters agree with the school-local date.
- The response headers are private (`Cache-Control: no-store`); no stale Draft result is presented as current.
- Budgets pass on the documented development hardware; failures identify the index or query to correct.

## Scenario 13 — Scope boundary (SC-013)

1. Review routes, database tables, UI navigation, and generated clients.
2. Search for timetable, period, subject, section, room, attendance, examination, mark, result, report card, test-session, enrollment, and teacher-profile behavior.

**Expected**: zero matches inside this feature. Only the stable identifiers and published read contracts that later features may consume exist.
