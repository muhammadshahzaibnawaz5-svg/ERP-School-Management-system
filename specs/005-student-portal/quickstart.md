# Quickstart: Validate Student Portal

**Feature**: `005-student-portal` | **Date**: 2026-12-03

Proves the feature end to end on a developer machine: sign in as a student, reach only that student's portal, view approved attendance, approved marks, published results, fee reminders, and event reminders; verify empty, not-yet-available, and unavailable states; prove per-section failure isolation, authorization, privacy, audit, accessibility, and the context-failure rules.

Contract and model references: [contracts/student-portal.openapi.yaml](./contracts/student-portal.openapi.yaml), [contracts/identity-read.schema.json](./contracts/identity-read.schema.json), [contracts/academics-read.schema.json](./contracts/academics-read.schema.json), [contracts/fees-read.schema.json](./contracts/fees-read.schema.json), [contracts/events-read.schema.json](./contracts/events-read.schema.json), [contracts/settings-read.schema.json](./contracts/settings-read.schema.json), [contracts/portal-audit-event.schema.json](./contracts/portal-audit-event.schema.json), [data-model.md](./data-model.md).

## Prerequisites

| Requirement | Check |
|---|---|
| Node.js 24 LTS and npm 10+ | `node -v` |
| Docker with Compose | `docker compose version` |
| Free local ports `5432` (PostgreSQL) and `3000` (API) | `docker compose ps` |
| Repository installed | `npm ci` |

## Setup

```bash
# 1. Start PostgreSQL 16 for the existing identity/audit boundary
docker compose up -d postgres

# 2. Apply the existing migrations. 005 has no migration of its own.
npm run db:migrate --workspace backend

# 3. Load deterministic portal fixtures: linked students, non-student, unlinked,
#    ambiguous, locked, left/graduated/transferred enrollment, no active session,
#    unresolved enrollment, approved/unapproved attendance and marks,
#    published/unpublished results, fees, events, and settings.
npm run seed:portal-fixtures --workspace backend

# 4. Start the API in fixture-source mode (development/test only).
#    Production requires real adapters and refuses to start without them.
PORTAL_SOURCE_MODE=fixture npm run start:dev --workspace backend

# 5. Start the UI
npm run dev --workspace frontend
```

On PowerShell, set the variable in the current shell before starting the API:

```powershell
$env:PORTAL_SOURCE_MODE = "fixture"
npm run start:dev --workspace backend
```

Expected after setup:

- `GET /api/v1/health` returns `200`.
- The seeder prints the fixture manifest and tokens. Record them; the scenarios compare against the manifest.
- No `student_portal_*` table exists and there is no `0005_student_portal` migration. `\dt` in PostgreSQL shows only existing identity/audit tables and any source fixtures owned by their test adapters.

Seed principals (development only):

| Token variable | Identity / data | Capabilities |
|---|---|---|
| `$TOKEN_STUDENT_A` | Linked student A, active session, approved attendance and marks, published result, outstanding fees, targeted events | base + five section grants |
| `$TOKEN_STUDENT_B` | Different linked student with different values | base + five section grants |
| `$TOKEN_STUDENT_PENDING` | Linked student with recorded-but-unapproved attendance and marks and an unpublished result | base + five section grants |
| `$TOKEN_STUDENT_EMPTY` | Linked student with deliberately empty sources | base + five section grants |
| `$TOKEN_STUDENT_NO_SESSION` | Linked student with an active enrollment but no active academic session | base + five section grants |
| `$TOKEN_STUDENT_UNRESOLVED` | Linked student whose enrollment context cannot be resolved | base + five section grants |
| `$TOKEN_STUDENT_LEAVER` | Linked student whose enrollment ended because they left | base + five section grants |
| `$TOKEN_STUDENT_GRADUATED` | Linked student whose enrollment ended on graduation | base + five section grants |
| `$TOKEN_STUDENT_TRANSFERRED` | Linked student whose enrollment ended on transfer | base + five section grants |
| `$TOKEN_STUDENT_LOCKED` | Account locked by the existing authentication boundary | existing auth state; no portal grant is evaluated |
| `$TOKEN_STUDENT_UNLINKED` | Authenticated account with no student link | base capability |
| `$TOKEN_STUDENT_AMBIGUOUS` | Authenticated account with two links | base capability |
| `$TOKEN_STUDENT_PARTIAL` | Linked student with only `student.attendance.view` | attendance only |
| `$TOKEN_STAFF` | Authenticated non-student account | none of the portal capabilities |
| `$TOKEN_NONE` | Authenticated account with no portal capabilities | none |

Obtain a token with `npm run token --workspace backend -- --principal <name>`. Tokens are a test transport for the existing authentication boundary; the portal contract does not prescribe bearer versus cookie.

## Fast verification (automated)

```bash
# State mapping, window calculation, privacy filters, summary limits
npx vitest run test/unit --workspace backend

# Guard, section endpoints, audit, partial home, source timeout/malformed payload, wrong-session rejection
npx vitest run test/integration test/audit --workspace backend

# Base + five section capabilities, identity link, ended enrollment, direct requests
npx vitest run test/authorization --workspace backend

# Every source fixture against its JSON schema; portal responses against OpenAPI
npx vitest run test/contract --workspace backend

# Sign-in, home, every section, states, two-account isolation, sign-out/back, keyboard,
# responsive viewports, text enlargement, and axe checks
npm run e2e --workspace frontend -- --grep "student portal"
```

All suites must pass before the manual scenarios.

## Scenario 1 — Sign in and reach only my own home (SC-001, SC-013)

1. Sign in as `$TOKEN_STUDENT_A` and open `/portal`.
2. Inspect the viewer name, context (active session, class, section), section navigation, fee summary, and event summary.
3. Open `/portal` as `$TOKEN_STUDENT_B` in a separate session.

**Expected**: each student sees only their own name, context, reminders, and sections. Home shows a concise fee summary and event summary (at most three items each) plus a full visible count only in the `available` state; `empty`, `unavailable`, and `not_granted` summaries expose no items and no hidden total. Each summary item opens its dedicated section. No internal identifier is present anywhere in the response or URL.

## Scenario 2 — Attendance visibility and states (SC-003, SC-014)

1. Open `/portal/attendance` as `$TOKEN_STUDENT_A`, then `$TOKEN_STUDENT_PENDING`, `$TOKEN_STUDENT_EMPTY`, `$TOKEN_STUDENT_NO_SESSION`, and `$TOKEN_STUDENT_UNRESOLVED`.
2. Compare the percentage and entries with the fixture manifest.
3. Restart with `PORTAL_SOURCE_MODE=fixture PORTAL_FIXTURE_FAIL=attendance:wrong_session` and reload the section as A.

**Expected**:

- A: `state: available`, only approved entries, percentage exactly the supplied value, no recalculation, no other student or class list.
- PENDING: `state: not_yet_available`, no entries, no percentage, no zero or partial value.
- EMPTY: `state: empty`, no entries, no percentage.
- NO_SESSION: `state: unavailable`, `reason: no_active_session`, `retryable: true`; not empty.
- UNRESOLVED: `state: unavailable`, `reason: enrollment_unresolved`, `retryable: true`; not empty.
- Wrong session: `state: unavailable`, `retryable: true`; the prior-session payload is rejected as a contract violation and no entry or percentage is rendered.
- No response contains a prior-session entry or a session selector.

## Scenario 3 — Marks and results visibility (SC-004, SC-014)

1. Open `/portal/marks` and `/portal/results` as A, PENDING, and EMPTY.
2. Inspect the raw JSON for unapproved values, zero-filled values, ranks, positions, or class averages.

**Expected**:

- A: only approved marks and only published results; subject, assessment, score, total, grade, and report-card content match the fixture; no rank, position, average, or comparison.
- PENDING: marks `not_yet_available` and results `not_yet_available`; no score, grade, or report-card content.
- EMPTY: each section `empty`; no invented score, grade, rank, or result.
- No prior-session record and no file/download/print link.

## Scenario 4 — Fee reminders are informational (SC-005, SC-009)

1. Open `/portal/fee-reminders` as A and EMPTY.
2. Check the amount, currency, due date, and overdue text.

**Expected**:

- A: each item shows the student's own description, remaining amount in PKR, due date, and `upcoming` or `overdue`; overdue is stated in text, not color alone. No payment, challan, receipt, adjustment, waiver, or dispute action exists.
- EMPTY: `state: empty` with the explicit no-outstanding-fees message; no zero-amount or historical reminder presented as current.
- No other student's amount, description, or due date is present.

## Scenario 5 — Event reminders and lifecycle (SC-006)

1. Open `/portal/event-reminders` as A.
2. Change fixture lifecycle states through the fixture manifest: published, postponed, cancelled, completed, outside the seven-day window, and audience-mismatched.
3. Reload the section and home.
4. With a student signed in, change an approved mark to unapproved, a fee amount, an event from published to postponed, and the active class/session in the fixture manifest; reload without signing in again.

**Expected**:

- Only published, audience-matched events inside the seven-day school-time window appear, ordered nearest first.
- Postponed shows only the current schedule.
- Cancelled appears only as a cancellation notice, never with an upcoming schedule.
- Completed and audience-mismatched events do not appear or hint at existence.
- No registration, RSVP, ticket, cost, or messaging action exists.
- Home event summary is a subset of the section and uses the same ordering.
- The changed values replace the prior values with no mixed or stale content; an unresolvable change becomes `unavailable`, never a guess.

## Scenario 6 — Authorization and no object identifiers (SC-001, SC-002)

1. Call every portal route without a token and with `$TOKEN_NONE`, `$TOKEN_STAFF`, `$TOKEN_STUDENT_UNLINKED`, `$TOKEN_STUDENT_AMBIGUOUS`, `$TOKEN_STUDENT_LEAVER`, `$TOKEN_STUDENT_GRADUATED`, and `$TOKEN_STUDENT_TRANSFERRED`.
2. As A, request `/portal/attendance?studentId=<B>`, add a `studentId` body to a GET, and try `/portal/attendance/<B>`.
3. Sign in as A, open a section, then sign in as B in the same browser profile; use Back, open a new tab to A's old URL, and let a session expire.

**Expected**:

- Unauthenticated → `401`, no data.
- Non-student, unlinked, ambiguous, or left/graduated/transferred enrollment → `403`, no data; each ended-enrollment case also triggers session revocation.
- Missing section capability (PARTIAL on marks) → `403` on the section route and `not_granted` on home; attendance still loads.
- Identifier query/body attempts are ignored or rejected; the path form has no matching route. B never sees A's data; Back/new tab after sign-out or expiry reveals nothing.
- Every non-enrollment denial produces one `portal.access.denied` audit event with no values; each ended-enrollment case produces one `portal.access.revoked` event with no values.

## Scenario 7 — Per-section failure isolation (SC-007, SC-012)

1. Restart the API with `PORTAL_SOURCE_MODE=fixture PORTAL_FIXTURE_FAIL=attendance`.
2. Open home, attendance, marks, fees, and events as A.

**Expected**: attendance is `unavailable` with `retryable: true`; home still shows the student's context, fee summary, event summary, and other sections. No stale or partial attendance is shown. Marks, fees, and events load normally. Restart without the flag and retry; attendance recovers without a stale value.

3. Repeat with `PORTAL_FIXTURE_FAIL=marks:malformed` and `PORTAL_FIXTURE_FAIL=fees`.

**Expected**: the affected section is `unavailable`; the other sections remain usable; the malformed payload is logged without its content and produces one safe alert per contract violation. Home shows `source_unavailable` only for the affected summary.

4. With the portal open, change an approved attendance/mark, fee amount, event lifecycle, and active session/class through the fixture manifest; reload each affected view.

**Expected**: each view re-reads the current source and shows the new current value or `unavailable`; no old and new values are mixed, and no prior-session or prior-amount value is retained as current.

## Scenario 8 — No active session or unresolved enrollment (SC-015)

1. Open home, attendance, marks, results, events, and fees as `$TOKEN_STUDENT_NO_SESSION`.
2. Repeat as `$TOKEN_STUDENT_UNRESOLVED`.

**Expected**:

- Context is `no_active_session` or `unresolved` (with reason `enrollment_unresolved` for the latter); academic sections and event reminders are `unavailable` with the matching reason and a safe retry, never `empty`.
- Fee reminders still load normally because they do not depend on enrollment.
- No session, class, section, or event audience is guessed; no prior-session data is shown.
- Home shows fee summary and an unavailable event summary; academic and event navigation is unavailable.

## Scenario 9 — Identity and enrollment denials (SC-001)

1. Call `/portal/home` as `$TOKEN_STUDENT_LEAVER`, `$TOKEN_STUDENT_GRADUATED`, `$TOKEN_STUDENT_TRANSFERRED`, `$TOKEN_STUDENT_UNLINKED`, `$TOKEN_STUDENT_AMBIGUOUS`, and `$TOKEN_STAFF`.
2. Attempt to sign in with `$TOKEN_STUDENT_LOCKED`, a disabled account, invalid credentials, and repeated failed attempts.

**Expected**: `403` for each authenticated-but-ineligible case with no data; `401` (or the existing authentication boundary's lockout response) for invalid credentials, disabled accounts, and a locked account with a single non-sensitive message and no portal data. Each left/graduated/transferred case triggers `portal.access.revoked` and session revocation. If revocation is unavailable, the request still returns no data and raises an alert. Retained records are untouched.

## Scenario 10 — Privacy, caching, and logs (SC-002)

1. Inspect response headers and bodies for every section.
2. Sign out, use Back, reopen a bookmarked section, and inspect the browser cache/storage.
3. Capture API logs and audit events for a full journey.

**Expected**:

- Every response has `Cache-Control: no-store` and `Pragma: no-cache`; no ETag, no persisted query data, no protected page after sign-out/Back.
- No internal UUID, source id, approval flag, audience rule, or other-student value appears in a response.
- Logs contain correlation id, route, section, outcome, duration, and source name only; no names, amounts, scores, attendance statuses, or event titles.
- Audit contains identifiers, outcomes, section states, and home `summaryStates` only; every `portal.read` carries `studentId`, and section reads carry no `summaryStates`; no names, amounts, scores, attendance statuses, event titles, or payloads are present.

## Scenario 11 — Audit failure does not create a false success (SC-012)

1. Restart with `PORTAL_SOURCE_MODE=fixture PORTAL_FIXTURE_FAIL=audit`.
2. Open a policy-required successful section as A.
3. Attempt a non-enrollment denial as `$TOKEN_STUDENT_UNLINKED` and an ended-enrollment request as `$TOKEN_STUDENT_LEAVER`.

**Expected**: the successful read returns `503 audit_unavailable` with no portal data and one correlated alert. The unlinked denial still returns `403`; it does not claim a successful event. The ended-enrollment request still returns no data and raises an alert rather than claiming a successful revocation. No partial success is reported. Restore the existing audit backup into a test database and confirm restored portal events remain append-only and contain no student values.

## Scenario 12 — Accessibility and usability (SC-008, SC-009, SC-010)

```bash
# Runs every configured viewport project, including 320, 360, 768, 1024, 1280, 1440 px,
# 200% text enlargement, 400% reflow, and axe checks.
npm run e2e --workspace frontend -- --grep "student portal"
```

Run the keyboard-only journey at the documented viewports, then a manual keyboard review and a manual screen-reader review of home, every section, every state, denial, and retry. Check WCAG 2.2 AA contrast (4.5:1 normal text, 3:1 large text and UI components). Then run the protocol in `docs/verification/student-portal-usability.md` with 12 representative students (not proxies): ≥ 90% locate all sections on the first attempt within two minutes, median time to the first section ≤ 60 seconds, and ≥ 90% correctly state the fee amount/due date/no-payment fact and the event date/status.

**Expected**: all journeys are keyboard operable with visible focus, programmatic names, associated feedback, sufficient contrast, and no meaning conveyed by color alone. At 200% text enlargement and 400% reflow, all content and required actions remain available with no horizontal page scroll except a labeled data-table region. English base strings, school time zone, and PKR presentation follow the active settings.

## Known boundary

Academics, Fees, Events, and the identity student link are separate modules and are not implemented by this feature. `ROL-01`–`ROL-03` cover role creation, permission assignment, and user creation only; they do not supply user-to-role assignment or a student-to-account link. The quickstart uses deterministic, contract-valid fixture adapters selected only by `PORTAL_SOURCE_MODE=fixture`; production startup requires real adapters and has no fixture fallback. If a real source is unavailable at runtime, the portal shows its explicit per-section unavailable state; it never substitutes sample, cached, or guessed data.
