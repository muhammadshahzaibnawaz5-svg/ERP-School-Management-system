# Quickstart: Validate Student Attendance Approval, Percentage, and Alerts

**Feature**: `007-student-attendance-ACD05` | **Date**: 2026-12-04

Proves the feature end to end on a developer machine: approve and reject recorded attendance, view approved attendance and a session-to-date percentage, calculate across holidays and undecided dates, create one alert per below-threshold period, correct an approved value with history, deny without disclosure, and preserve the prior valid state on failure.

Contract and model references: [student-attendance.openapi.yaml](./contracts/student-attendance.openapi.yaml), [audit-event.schema.json](./contracts/audit-event.schema.json), [academic-structure-read.schema.json](./contracts/academic-structure-read.schema.json), [academic-calendar-event.schema.json](./contracts/academic-calendar-event.schema.json), [settings-read.schema.json](./contracts/settings-read.schema.json), [student-directory.schema.json](./contracts/student-directory.schema.json), [notification.schema.json](./contracts/notification.schema.json), [data-model.md](./data-model.md).

## Prerequisites

| Requirement | Check |
|---|---|
| Node.js 24 LTS and npm 10+ | `node -v` |
| Docker with Compose | `docker compose version` |
| Free local ports `5432` (PostgreSQL) and `3000` (API) | `docker compose ps` |
| Repository installed | `npm ci` |
| Playwright browsers | `npx playwright install chromium` |
| Academic-structure fixture with one Active session and a current Published revision | seeder output includes `sessionId`, `revisionId`, `offeringId` |
| School settings fixture with IANA `Asia/Karachi` | seeder output includes `timeZone: Asia/Karachi` |
| Student-directory fixture with linked, unlinked, and ambiguous accounts | seeder output includes fixture student ids |
| Notification recording fixture | seeder output includes the recording notification endpoint |

Do not substitute UTC or the browser time zone. The fixture's school-local date is the basis for the future-date rule, the calculation date, and alert evaluation.

## Setup

```bash
# 1. Start PostgreSQL 16
docker compose up -d postgres

# 2. Apply migrations, including 0007_student_attendance
npm run db:migrate --workspace backend

# 3. Load deterministic fixtures:
#    one Active session, a Published calendar (Mon-Fri, two holidays),
#    three offerings, ten students with memberships, recorded attendance with
#    mixed pending/approved/rejected values, and a second school context
npm run seed:student-attendance-fixtures --workspace backend

# 4. Start the API and UI
npm run start:dev --workspace backend
npm run dev --workspace frontend
```

Expected after setup:

- `GET /api/v1/health` returns `200`.
- The seeder prints the session-local date, fixture session/offering/student/revision ids, the current threshold (`75`, `15`), and the principal names. Record them.
- The fixture session starts 30 school-local days before today and ends 60 days after today; the two holidays are one single day inside the session and one two-day period on working weekdays.
- The fixture contains one school context. A second context is used only to prove cross-context denial.

Seed principals (development only):

| Token variable | Capabilities |
|---|---|
| `$TOKEN_APPROVER` | `attendance.class.view`, `attendance.approve` |
| `$TOKEN_REJECTER` | `attendance.class.view`, `attendance.reject` |
| `$TOKEN_CORRECTOR` | `attendance.class.view`, `attendance.correct` |
| `$TOKEN_VIEWER` | `attendance.class.view` |
| `$TOKEN_THRESHOLD` | `attendance.threshold.manage` |
| `$TOKEN_ALERT_VIEWER` | `attendance.alert_history.view` |
| `$TOKEN_STUDENT` | `attendance.own.view` (linked student) |
| `$TOKEN_STUDENT_UNLINKED` | `attendance.own.view` (unlinked account) |
| `$TOKEN_NONE` | none of the above |
| `$TOKEN_OTHER_CONTEXT` | all capabilities, different school context |

Obtain a token with `npm run token --workspace backend -- --principal <name>`.

## Fast verification (automated)

```bash
# Percentage arithmetic, threshold comparison, rounding, episode rules,
# eligibility derivation, and fail-closed value handling
npx vitest run test/unit --workspace backend

# Current-version uniqueness, version chain, approval batch atomicity, alert
# uniqueness, threshold history, and audit atomicity against real PostgreSQL
npx vitest run test/integration test/concurrency test/audit --workspace backend

# Seven-capability allow/deny matrix, cross-context denial, and student self-only
npx vitest run test/authorization --workspace backend

# OpenAPI, Problem Details, audit, academic-structure read, student-directory,
# and notification schemas
npx vitest run test/contract --workspace backend

# Student and class attendance, approval, rejection, correction, settings, and denial journeys
npx playwright test test/e2e/attendance
```

## Scenario 1 — Approve and reject recorded attendance

Precondition: the fixture date `d1` is a working date with three pending records.

```bash
SESSION=$SESSION_ID; OFFERING=$OFFERING_ID; D1=$FIXTURE_DATE_1
TOKEN=$TOKEN_APPROVER

# Approve all pending records on d1 atomically
curl -sS -X POST "$API/api/v1/sessions/$SESSION/attendance/approvals" \
  -H "Authorization: Bearer $TOKEN" \
  -H 'Content-Type: application/json' \
  -d "{\"offeringId\":\"$OFFERING\",\"attendanceDate\":\"$D1\",\"selection\":{\"mode\":\"all_pending\",\"expectedPendingCount\":3}}" \
  | jq '{decided, alreadyApproved, statuses: [.records[].status]}'
```

Expected: `decided: 3`, `alreadyApproved: 0`, and every status `approved`.

```bash
# Reject one pending record on d2 with a reason
TOKEN=$TOKEN_REJECTER; D2=$FIXTURE_DATE_2; RECORD=$FIXTURE_PENDING_RECORD
curl -sS -X POST "$API/api/v1/sessions/$SESSION/attendance/records/$RECORD/rejection" \
  -H "Authorization: Bearer $TOKEN" \
  -H 'Content-Type: application/json' \
  -d '{"version":1,"reason":"Marked present by mistake"}' \
  | jq '{status, decision}'
```

Expected: `status: rejected`, a decision actor and time, and the reason preserved.

Reject with an empty reason and expect `422 reason_required` with the record still pending. Reject without `attendance.reject` and expect `403 permission_denied` with no state change. Approve the same batch twice and expect `alreadyApproved` equal to the batch size, no second decision, and one audit action per record.

## Scenario 2 — View approved attendance and percentage

```bash
TOKEN=$TOKEN_STUDENT; STUDENT=$FIXTURE_STUDENT_ID
curl -sS "$API/api/v1/me/attendance?sessionId=$SESSION&offeringId=$OFFERING" \
  -H "Authorization: Bearer $TOKEN" \
  | jq '{percentage, state, present, counted, awaiting, thresholdPercent, comparison, dates}'
```

Expected: only approved dates appear; `percentage` is the one-decimal session-to-date value; `state` is `final` when `awaiting` is `0` and `provisional` when it is greater than `0`; a student with no approved record reports `state: not_available` and `percentage: null`, never zero.

Verify the arithmetic independently:

```text
present  = count of eligible dates with approved Present
counted  = count of eligible dates with approved Present or Absent
awaiting = count of eligible working dates with no approved record
percentage = round(present * 1000 / counted) / 10  when counted > 0
```

Check that a holiday date appears in no count, that a weekend date appears in no count, that a pending date appears in `awaiting` only, and that a rejected date appears in `awaiting` only. Change the date filter and confirm the percentage is unchanged.

As `$TOKEN_STUDENT` request another student's offering and expect `403` with no record details. As `$TOKEN_VIEWER` list class percentages and confirm a page of students with counts that reproduce each percentage, in one request.

## Scenario 3 — Threshold evaluation and alerts

```bash
# Read the effective settings
curl -sS "$API/api/v1/sessions/$SESSION/attendance/settings" -H "Authorization: Bearer $TOKEN_VIEWER" | jq
```

Expected: `thresholdPercent: 75`, `minimumEligibleDates: 15`, `isDefault: true`.

```bash
# Approve absences that place a student below the threshold
curl -sS -X POST "$API/api/v1/sessions/$SESSION/attendance/approvals" \
  -H "Authorization: Bearer $TOKEN_APPROVER" \
  -H 'Content-Type: application/json' \
  -d "{\"offeringId\":\"$OFFERING\",\"attendanceDate\":\"$D3\",\"selection\":{\"mode\":\"selected\",\"records\":[{\"recordId\":\"$ABSENT_RECORD\",\"version\":1}]}}" \
  | jq '.records[0] | {status, value}'

# Read the alert history
curl -sS "$API/api/v1/sessions/$SESSION/attendance/alerts?offeringId=$OFFERING&studentId=$STUDENT" \
  -H "Authorization: Bearer $TOKEN_ALERT_VIEWER" \
  | jq '{total, alerts: [.items[] | {percentage, thresholdPercent, counted, present, awaiting, delivery}]}'
```

Expected: exactly one alert with the one-decimal percentage, the threshold in effect, the counts, the calculation date, the calendar revision, and a delivery state of `sent` or `pending`/`failed` when the notification fixture is configured to fail.

Then:

1. Approve another absence for the same student. Expected: no second alert.
2. Correct records until the percentage is at or above the threshold; no message is sent and the alert is not retracted. Expected: `comparison` becomes `at` or `above`, alert total unchanged.
3. Correct another record to fall below the threshold again. Expected: exactly one new alert.
4. Change a date filter and confirm the alert history and percentage are unchanged.
5. Confirm a pending-only period produces no percentage from unapproved records and no alert.

Change the threshold to `80` as `$TOKEN_THRESHOLD` and confirm: the prior settings row is closed, `80` is effective, one sweep may create at most one alert per student, earlier alerts still show `75`, and a student exactly at `80` is not alerted. Set `thresholdPercent` to `0` and expect `422 threshold_out_of_range`; set `minimumEligibleDates` to `101` and expect `422 minimum_out_of_range`.

## Scenario 4 — Corrections and calendar revisions

```bash
TOKEN=$TOKEN_CORRECTOR
curl -sS -X POST "$API/api/v1/sessions/$SESSION/attendance/records/$APPROVED_RECORD/corrections" \
  -H "Authorization: Bearer $TOKEN" \
  -H 'Content-Type: application/json' \
  -d '{"version":2,"value":"absent","reason":"Student left early and was marked present"}' \
  | jq '{current: .current | {status, value, version, supersedes}, superseded: .superseded | {status, value, supersededBy}}'
```

Expected: a new current Approved `absent` version, the prior Approved `present` version superseded and still readable, and one audit `attendance.corrected` entry.

Verify:

- A correction without a reason returns `422 reason_required` and changes nothing.
- A correction without `attendance.correct` returns `403` even when the caller holds `attendance.approve`.
- Concurrent corrections with the same version yield one accepted correction and one `409 stale_version`, with exactly one current version.
- Correcting a pending record returns `409 invalid_status_transition`.

Publish a newer calendar revision (as the academic-structure publisher) that adds a holiday over two approved dates. Expected: those dates stop counting, the percentage is recalculated, the approved rows remain readable, and the session sweep may create at most one new alert per student. Publish a revision that removes a holiday so a date becomes working. Expected: the date joins `awaiting`, the percentage is unchanged until it has an approved record, and the student view shows the new awaiting count.

Close the session (as the academic-structure lifecycle manager) and confirm every approval, rejection, correction, and threshold change returns `409 session_closed`, while attendance, percentages, and alert history remain readable as `$TOKEN_VIEWER`.

## Scenario 5 — Denial, atomicity, and dependency failure

- Call each protected route as `$TOKEN_NONE` and as `$TOKEN_OTHER_CONTEXT`. Expect `403`, no state change, no protected record details, and one `attendance.access.denied` audit event with a request correlation id.
- Reject an approval batch containing one non-working date. Expect `409 attendance_date_not_working`, no record approved, and the pending count unchanged.
- Approve a future date and a date outside the student membership. Expect `409 future_attendance_date` and `409 attendance_date_outside_membership`, with no state change.
- Deny the audit writer. Expect `503 audit_unavailable` and the prior record status unchanged.
- Make the academic-structure port unavailable. Expect `503 academic_structure_unavailable` and no percentage presented as current.
- Make the student-directory port report `unavailable`. Expect `503 student_membership_unavailable` and no approval.
- Make the notification boundary fail. Expect the alert row to exist with `delivery.state: failed`/`pending`, the approval to remain in force, and an operational retry to enqueue without creating a second alert.
- Approve as two principals with the same record version. Expect one success and one `409 stale_version`, exactly one decision, and one audit event.

## Scenario 6 — Scale and accessibility

```bash
npm run seed:student-attendance-scale --workspace backend
npx vitest run test/scale/attendance --workspace backend
npx playwright test test/e2e/attendance/accessibility
```

Expected:

- 200 classes, 5,000 students, 90 working dates per session, and two sessions remain searchable; class percentage pages and student views return within 2 seconds for 95% of requests.
- The class-list percentages are consistent with the individual student percentage for every sampled student.
- Every journey completes by keyboard with visible focus, programmatic names, associated feedback, WCAG 2.2 AA contrast, no color-only status meaning, 200% text enlargement, and 400% reflow at the documented viewports, with no page-level horizontal scrolling outside the labeled data-table region.

## Expected outcomes summary

| Check | Expected |
|---|---|
| Batch approval | Atomic, idempotent for approved rows, one audit event per decided record |
| Rejection | Required reason, never counted as present, date recordable again |
| Student view | Approved dates only, session-to-date percentage, awaiting count, provisional/not-available text |
| Percentage | Approved present over approved counted dates, one decimal, exact threshold not below |
| Alerts | One per continuous below-threshold period, threshold snapshot, no retraction, no recovery message |
| Correction | Reasoned superseding version, prior value readable, one audit event |
| Calendar revision | Eligibility recalculated, approved records retained, at most one new alert per student |
| Denial | `403` with no protected details and one audit event |
| Failure | Prior valid state current, no partial result, actionable `503`/`409` |
