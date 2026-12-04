# Data Model: Student Portal

**Feature**: `005-student-portal` | **Date**: 2026-12-03 | **Plan**: [plan.md](./plan.md)

The Student Portal owns no academic, fee, event, identity, session, or settings data. It also owns no portal-specific business table. This document defines the **external read models** the portal consumes, the **portal view models** it returns, and the state rules that connect them. Source modules retain ownership of every record.

**Ownership note**: `identity`, `academics`, `fees`, `events`, `settings`, and `audit` are separate module boundaries. The portal reads them through the contracts in `contracts/` and never queries their tables directly. The only write performed by this feature is an append to the existing audit boundary. There is no `0005_student_portal` migration.

---

## 1. Ownership and persistence

| Data | Owner | Portal access | Stored by portal? |
|---|---|---|---|
| Account, credentials, session, student role, account-to-student link | Existing identity and access boundary | Read one resolved link and current grants | No |
| Active academic session, enrollment, class, section | Academics | Read current context | No |
| Attendance entries and percentage | Academics | Read approved entries and supplied percentage | No |
| Marks and grades | Academics | Read approved marks | No |
| Results and report-card content | Academics | Read published results | No |
| Outstanding fee items, amounts, due dates, overdue status | Fees | Read current reminders | No |
| Events, audience, schedule, lifecycle | School Events | Read published audience-matched reminders | No |
| Time zone, locale, PKR presentation | Settings | Read presentation settings | No |
| Audit evidence | Existing audit module | Append and read through the audit boundary | No |

Consequences:

- No portal table, view, materialized view, cache, queue, or outbox.
- No source row is copied, denormalized, or snapshotted.
- No portal data survives a request except an audit event.
- Removing the feature removes routes and presentation only; it requires no data rollback.

---

## 2. Contract conventions

All source read models are closed JSON objects with `additionalProperties: false` and a required `contractVersion`.

- `contractVersion`: `"1.0"` until an approved breaking change.
- Identifiers are UUIDs when present, but the portal response models do not expose internal identifiers.
- Timestamps are ISO-8601 `date-time` values with an offset; the portal presents them in the school time zone.
- Dates are ISO-8601 `date` values without a time zone.
- Money is a decimal string with exactly two fraction digits and an explicit `PKR` currency. The portal formats but never adds, subtracts, allocates, or adjusts.
- Percentages are decimal strings supplied by the owner; the portal never recalculates them.
- A source success model has no `unavailable` member. Timeout, non-2xx, malformed JSON, or schema violation is converted by the portal adapter to the portal state `unavailable`.
- Arrays are bounded for safety: attendance ≤ 400 entries, marks ≤ 200, results ≤ 20, fee items ≤ 100, event reminders ≤ 100. These are delivery safety bounds, not product pagination rules.

---

## 3. Enumerations

### 3.1 Academic context state

| Value | Meaning | Portal effect |
|---|---|---|
| `active` | An active session and exactly one current enrollment exist | Academic and event sections may load |
| `no_active_session` | Identity is resolved but the school has no active academic session | Academic and event sections show unavailable; fee reminders still load |
| `enrollment_ended` | The student left, graduated, transferred, or otherwise has a known ended enrollment | Whole portal denied; active sessions revoked |
| `unresolved` | Enrollment cannot be determined safely (source failure, no enrollment row, or multiple current enrollments) | Academic and event sections show unavailable; fee reminders still load |

### 3.2 Portal section state

| Value | Meaning | Values present? |
|---|---|---|
| `available` | Source returned displayable records | Yes |
| `empty` | Source explicitly reports no applicable records | No |
| `not_yet_available` | Source reports records exist but are not approved or published | No |
| `unavailable` | Context missing, source failed, or payload was invalid | No |
| `denied` | The caller lacks the capability or is not an allowed student | No |
| `not_granted` | Home-only state for a section capability the student does not hold | No |

### 3.3 Home summary state

`available`, `empty`, `unavailable`, `not_granted`.

A home summary carries:
- `available`: one to three items plus the full visible `totalCount` (at least 1).
- `empty`: no items and no `totalCount`; the UI states that nothing applies.
- `unavailable`: no items and no `totalCount`; a safe reason and retry are shown.
- `not_granted`: no items, no `totalCount`, no `asOf`, and reason `permission_not_granted`; no source call is made.

A hidden or unknown count is never disclosed. The section navigation state for the matching section is `not_granted` exactly when its summary is `not_granted`.

### 3.4 Reason codes

`no_active_session`, `enrollment_unresolved`, `source_unavailable`, `contract_invalid`, `permission_not_granted`, `account_not_linked`, `account_link_ambiguous`, `enrollment_ended`, `not_a_student`, `audit_unavailable`.

Reason codes are stable, non-sensitive, and mapped to externalized UI text.

### 3.5 Event lifecycle

`published`, `postponed`, `cancelled`. `completed` is excluded by the Events contract and never reaches the portal.

---

## 4. External read models

### 4.1 `StudentAccountLink`

Contract: `contracts/identity-read.schema.json`. Owner: existing identity boundary.

| Field | Type | Rules |
|---|---|---|
| `contractVersion` | string | `"1.0"` |
| `state` | enum | `linked`, `not_linked`, `ambiguous` |
| `student` | object, optional | Required iff `state = linked`; absent otherwise |
| `student.studentId` | UUID | Immutable student identifier; used only for source calls |
| `student.displayName` | string | 1–200 characters; shown as the student's own name |
| `student.studentNumber` | string, optional | Display identifier supplied by identity; 1–50 characters |

Rules:

- Exactly one active link per `(context_id, user_id)`.
- One student has at most one active portal link in the active context.
- `not_linked` and `ambiguous` deny the whole portal.
- No client input can supply, override, or select the link.
- The portal never derives the student from username, e-mail, name, or admission number.

### 4.2 `AcademicContext`

Contract: `contracts/academics-read.schema.json`. Owner: Academics.

| Field | Type | Rules |
|---|---|---|
| `kind` | string | `"academicContext"` |
| `contractVersion` | string | `"1.0"` |
| `state` | enum | Section 3.1 |
| `reason` | enum, optional | `source_unavailable`, `missing_enrollment`, `multiple_enrollments`; required for `unresolved` |
| `activeSession` | object, optional | Required iff `state = active` |
| `activeSession.sessionId` | string (UUID) | Opaque active-session identifier; must equal the `sessionId` on academic section responses |
| `activeSession.name` | string | Display name, 1–100 characters |
| `activeSession.startsOn` | date | |
| `activeSession.endsOn` | date | `endsOn ≥ startsOn`; enforced by the adapter cross-field validator |
| `enrollment` | object, optional | Required iff `state = active` |
| `enrollment.className` | string | 1–100 characters |
| `enrollment.sectionName` | string, optional | 1–100 characters |
| `endedReason` | enum, optional | `left`, `graduated`, `transferred`, `completed`; required iff `state = enrollment_ended` |
| `asOf` | date-time | Source observation time |

Rules:

- `active` requires one active session and exactly one current enrollment.
- `no_active_session` means the calendar has no active session; the portal must not select a past or future session.
- `enrollment_ended` is a known, authoritative end, not a source failure. A missing enrollment record alone is not an ended enrollment; the owner must supply an authoritative end reason.
- `unresolved` is the safe state for a source failure, missing enrollment, or multiple enrollments. It is not `empty`.
- The Academics owner must distinguish a known ended enrollment from an unresolved lookup; the portal cannot infer leaver status from the absence of a row.
- Every attendance, marks, or results source response must carry the same `sessionId` as `activeSession.sessionId`. A mismatch is a contract violation and yields `unavailable`; prior-session data is never shown.

### 4.3 `AttendanceReadModel`

Contract: `contracts/academics-read.schema.json`. Owner: Academics.

| Field | Type | Rules |
|---|---|---|
| `kind` | string | `"attendance"` |
| `contractVersion` | string | `"1.0"` |
| `state` | enum | `available`, `empty`, `not_yet_available` |
| `sessionId` | string (UUID) | Must equal `activeSession.sessionId` |
| `sessionName` | string | Active session display name |
| `entries` | array, optional | Required and non-empty iff `state = available`; forbidden otherwise |
| `entries[].date` | date | |
| `entries[].statusCode` | string | Owner's stable status code, 1–50 characters |
| `entries[].statusLabel` | string | Owner-supplied display label, 1–100 characters |
| `percentage` | string, optional | Required iff `state = available`; decimal 0–100, at most two decimals; supplied, never computed |
| `asOf` | date-time | Source observation time |

Rules:

- Only approved entries may appear. The source must filter before returning.
- `not_yet_available` means records exist but none are approved; no entry or percentage may be present.
- `empty` means no applicable record exists; no entry or percentage may be present.
- Entry order is the owner's order; the portal does not reorder.

### 4.4 `MarksReadModel`

Contract: `contracts/academics-read.schema.json`. Owner: Academics.

| Field | Type | Rules |
|---|---|---|
| `kind` | string | `"marks"` |
| `contractVersion` | string | `"1.0"` |
| `state` | enum | `available`, `empty`, `not_yet_available` |
| `sessionId` | string (UUID) | Must equal `activeSession.sessionId` |
| `sessionName` | string | Active session display name |
| `marks` | array, optional | Required and non-empty iff `state = available`; forbidden otherwise |
| `marks[].subjectName` | string | 1–100 characters |
| `marks[].assessmentName` | string | 1–100 characters |
| `marks[].score` | number | ≥ 0; cross-field invariant `score ≤ total` enforced by the adapter |
| `marks[].total` | number | > 0; `score ≤ total` |
| `marks[].gradeLabel` | string, optional | Supplied grade label, 1–50 characters |
| `asOf` | date-time | Source observation time |

Rules:

- Only approved marks may appear.
- `not_yet_available` means marks exist but none are approved; no mark may be present.
- The portal does not estimate, zero-fill, curve, rank, or compare.

### 4.5 `ResultsReadModel`

Contract: `contracts/academics-read.schema.json`. Owner: Academics.

| Field | Type | Rules |
|---|---|---|
| `kind` | string | `"results"` |
| `contractVersion` | string | `"1.0"` |
| `state` | enum | `published`, `empty`, `not_yet_available` |
| `sessionId` | string (UUID) | Must equal `activeSession.sessionId` |
| `sessionName` | string | Active session display name |
| `results` | array, optional | Required and non-empty iff `state = published`; forbidden otherwise |
| `results[].title` | string | 1–100 characters |
| `results[].termName` | string, optional | 1–100 characters |
| `results[].publishedAt` | date-time | |
| `results[].subjects` | array | 1–50 items |
| `results[].subjects[].subjectName` | string | 1–100 characters |
| `results[].subjects[].score` | number | ≥ 0; cross-field invariant `score ≤ total` enforced by the adapter |
| `results[].subjects[].total` | number | > 0; `score ≤ total` |
| `results[].subjects[].gradeLabel` | string, optional | 1–50 characters |
| `results[].totalScore` | number, optional | Supplied; the portal does not compute; cross-field invariant `totalScore ≤ totalMax` when both are supplied |
| `results[].totalMax` | number, optional | Supplied; > 0 |
| `results[].percentage` | string, optional | Supplied; decimal 0–100, at most two decimals |
| `results[].gradeLabel` | string, optional | Supplied |
| `results[].remarks` | string, optional | Published report-card remark, ≤ 500 characters |
| `asOf` | date-time | Source observation time |

Rules:

- Only published results may appear.
- `not_yet_available` means results exist but none are published; no value, grade, or report-card content may be present.
- No position, rank, class average, or comparative statistic is allowed in this model.
- No file, download, print, or export reference is allowed.

### 4.6 `FeeRemindersReadModel`

Contract: `contracts/fees-read.schema.json`. Owner: Fees.

| Field | Type | Rules |
|---|---|---|
| `contractVersion` | string | `"1.0"` |
| `state` | enum | `available`, `empty` |
| `items` | array, optional | Required and non-empty iff `state = available`; forbidden otherwise |
| `items[].description` | string | 1–200 characters |
| `items[].remainingAmount` | string | Decimal with exactly two fraction digits; strictly greater than `0.00`; Fees returns `empty` when nothing is outstanding |
| `items[].currency` | string | `"PKR"` |
| `items[].dueDate` | date | |
| `items[].dueStatus` | enum | `upcoming`, `overdue`; supplied by Fees |
| `asOf` | date-time | Source observation time |

Rules:

- Only the student's own outstanding items may appear.
- `dueStatus` is owned by Fees; the portal does not compare dates or compute overdue days.
- No payment, challan, receipt, bill, discount, adjustment, waiver, or installment field is allowed.
- Item order is the owner's order; the portal does not reorder.

### 4.7 `EventRemindersReadModel`

Contract: `contracts/events-read.schema.json`. Owner: School Events.

| Field | Type | Rules |
|---|---|---|
| `contractVersion` | string | `"1.0"` |
| `state` | enum | `available`, `empty` |
| `items` | array, optional | Required and non-empty iff `state = available`; forbidden otherwise |
| `items[].title` | string | 1–200 characters |
| `items[].lifecycle` | enum | `published`, `postponed`, `cancelled` |
| `items[].currentSchedule` | object or null | Required for `published` and `postponed`; null for `cancelled` |
| `items[].currentSchedule.startsAt` | date-time | Current schedule |
| `items[].currentSchedule.endsAt` | date-time, optional | ≥ `startsAt` when present; enforced by the adapter cross-field validator |
| `items[].currentSchedule.location` | string, optional | ≤ 200 characters |
| `items[].originalStartsAt` | date-time | Used only for ordering cancellation notices and window inclusion |
| `asOf` | date-time | Source observation time |

Rules:

- The source returns only published events whose audience includes the student's current enrollment and whose current or original schedule intersects the requested window.
- A postponed event carries only its current schedule.
- A cancelled event carries no current schedule; the portal shows a cancellation notice, never an upcoming event.
- A completed event is never returned.
- No audience rule, cost, registration, RSVP, ticket, or messaging field is allowed.

### 4.8 `PresentationSettings`

Contract: `contracts/settings-read.schema.json`. Owner: Settings.

| Field | Type | Rules |
|---|---|---|
| `contractVersion` | string | `"1.0"` |
| `timeZone` | string | IANA time zone, e.g. `Asia/Karachi` |
| `locale` | string | Base approved locale, e.g. `en-PK` |
| `currency` | string | `"PKR"` |

Rules: the portal uses `timeZone` for the seven-day window and date/time display; `locale` for number, date, and currency formatting. It introduces no new locale rule and performs no monetary arithmetic. If the time zone cannot be resolved safely, event reminders are `unavailable`; the portal never guesses a window. Attendance, marks, results, and fee reminders can still load using the approved base locale and PKR convention.

### 4.9 `PortalAuditEvent`

Contract: `contracts/portal-audit-event.schema.json`. Owner: existing audit boundary.

| Field | Type | Rules |
|---|---|---|
| `contractVersion` | string | `"1.0"` |
| `occurredAt` | date-time | Server time |
| `actorUserId` | UUID | Authenticated principal |
| `contextId` | UUID | Active school context |
| `studentId` | UUID | Required for every `portal.read` after identity resolution; absent only for denials before a student is resolved |
| `action` | enum | `portal.read`, `portal.access.denied`, `portal.access.revoked` |
| `section` | enum, optional | `home`, `attendance`, `marks`, `results`, `fees`, `events` |
| `outcome` | enum | `success`, `denied`, `unavailable`, `revoked` |
| `reasonCode` | enum, optional | Section 3.4 |
| `sectionState` | enum, optional | The resulting state for a section read; for `section: home`, the overall home shell state (`available` when the shell is returned) |
| `summaryStates` | object, optional | Required for `section: home`; `fees` and `events` each carry `available`, `empty`, `unavailable`, or `not_granted` |
| `correlationId` | UUID | Shared by response, logs, and audit |

Rules: append-only; no names, amounts, scores, dates, event titles, or payloads. A home read is one event with an overall shell `sectionState` plus independent `summaryStates`; a section read has its own `sectionState` and no `summaryStates`. Authentication-boundary sign-in success, sign-in failure, sign-out, session expiry, and lockout events are reused and verified, not duplicated by the portal. A missing required audit write prevents a successful read from returning data.

---

## 5. Portal view models

### 5.1 Viewer and context

| Field | Type | Rules |
|---|---|---|
| `viewer.displayName` | string | The resolved student's own display name |
| `viewer.studentNumber` | string, optional | The student's own display identifier if supplied |
| `context.state` | enum | `active`, `no_active_session`, `unresolved` |
| `context.sessionName` | string | Required iff `state = active`; forbidden otherwise |
| `context.className` | string | Required iff `state = active`; forbidden otherwise |
| `context.sectionName` | string, optional | Only when `state = active` |
| `context.reason` | enum | Required and equal to `no_active_session` when state is `no_active_session`, or `enrollment_unresolved` when state is `unresolved`; forbidden for `active` |

No internal UUID or source identifier is exposed in the viewer or context. A context that is not `active` permits only `unavailable` academic and event views, never `available` or `empty`.

### 5.2 Home view

```text
HomeView {
  viewer: { displayName, studentNumber? }
  context: { state, sessionName?, className?, sectionName?, reason? }
  sections: {
    attendance: { state: available | unavailable | not_granted, reason? }
    marks:      { state: available | unavailable | not_granted, reason? }
    results:    { state: available | unavailable | not_granted, reason? }
    fees:       { state: available | unavailable | not_granted, reason? }
    events:     { state: available | unavailable | not_granted, reason? }
  }
  feeSummary: {
    state: available | empty | unavailable | not_granted
    asOf?: date-time
    totalCount?: integer
    items?: [{ description, remainingAmount, currency, dueDate, dueStatus }]
    reason?: reasonCode
  }
  eventSummary: {
    state: available | empty | unavailable | not_granted
    asOf?: date-time
    totalCount?: integer
    items?: [{ title, startsAt?, lifecycle, location? }]
    reason?: reasonCode
  }
}
```

Rules:

- Section navigation state is `available` when the context permits the section and the grant exists; it is not a claim that the section has records.
- When available, `feeSummary` and `eventSummary` each contain one to three items and the full visible count. They use the same source state rules as their sections.
- `empty`, `unavailable`, and `not_granted` summaries contain no item array and no `totalCount`; an unknown or hidden count is never disclosed. `not_granted` also contains no `asOf` or source call.
- A summary never contains an item that would be hidden in its section.
- A summary source failure affects only that summary; other sections remain usable.
- `not_granted` sections have no summary content, and the matching summary is `not_granted`; the converse also holds.
- When the context is `no_active_session` or `unresolved`, academic and event navigation is only `unavailable` or `not_granted`, and the event summary is only `unavailable` or `not_granted`; fee navigation and summary may still load within the grant.
- A home response remains a successful shell when only one summary is unavailable.

### 5.3 Section views

All section views share:

```text
{ context, state, asOf?, retryable, ...state-specific fields }
```

| Section | State-specific fields |
|---|---|
| Attendance | `entries?: [{ date, statusCode, statusLabel }]`, `percentage?` |
| Marks | `marks?: [{ subjectName, assessmentName, score, total, gradeLabel? }]` |
| Results | `results?: [ResultView]` |
| Fees | `items?: [{ description, remainingAmount, currency, dueDate, dueStatus }]` |
| Events | `items?: [{ title, startsAt?, endsAt?, location?, lifecycle }]` |

Rules:

- The active session name is carried once by `context.sessionName`; section views do not duplicate it.
- `retryable` is true only for `unavailable`.
- `empty`, `not_yet_available`, and `unavailable` carry no data arrays and no values.
- An attendance, marks, or results source response whose `sessionId` differs from the context's `activeSession.sessionId` is a contract violation and is presented as `unavailable`; prior-session data is never shown.
- Fees can load when the academic context is `no_active_session` or `unresolved`; events are unavailable because they require a current enrollment and active session. Neither section ever requires a guessed academic context.
- A cancelled event has no `startsAt`/`endsAt`; it is rendered as a cancellation notice.
- No section view exposes a student identifier, source identifier, approval flag, audience rule, or payment/registration action.

---

## 6. State transitions

### 6.1 Access

```text
anonymous
  └─ valid sign-in ─▶ authenticated
authenticated
  ├─ not student role / base capability absent ─▶ denied
  ├─ identity not_linked / ambiguous ────────────▶ denied
  ├─ context enrollment_ended ───────────────────▶ denied + revoke sessions
  └─ identity linked + student role ─────────────▶ context resolving
context resolving
  ├─ active ─────────────────────────────────────▶ portal active
  ├─ no_active_session ──────────────────────────▶ portal shell, academic/event unavailable
  └─ unresolved ─────────────────────────────────▶ portal shell, academic/event unavailable
```

`denied` and `enrollment_ended` are terminal for the request. A later corrected provisioning or a new valid enrollment requires a new sign-in and a fresh resolution.

### 6.2 Section

```text
active context + grant
  └─ source available ─────▶ available
  └─ source empty ─────────▶ empty
  └─ source not approved/published ─▶ not_yet_available
  └─ timeout / source error / invalid contract ─▶ unavailable

no_active_session or unresolved
  └─ attendance / marks / results / events ─▶ unavailable
  └─ fees ─────────────────────────────────▶ available | empty | unavailable (source-dependent)

no grant
  └─ direct request ─▶ denied
  └─ home ───────────▶ not_granted
```

A state never silently transitions from `unavailable` to `empty` on retry; the retry must obtain a real source result.

### 6.3 Enrollment end while signed in

```text
portal active ── Academics reports enrollment_ended ──▶ deny request
             └─ request existing session revocation ──▶ all portal sessions invalid
             └─ append portal.access.revoked ────────▶ evidence
```

If revocation is unavailable, the current request is still denied and an alert is raised; the portal never continues to serve data.

---

## 7. Invariants (tested)

1. The portal owns no persistent table; a schema inspection finds no `student_portal_*` table and no 005 migration.
2. Every protected read derives `contextId` and `studentId` from the authenticated session and exactly one identity link; no request parameter supplies either.
3. The portal never returns data for `not_linked`, `ambiguous`, non-student, disabled, or `enrollment_ended` access.
4. Only approved attendance, approved marks, and published results cross the source boundary; unapproved or unpublished values are absent, not zero, blank, or estimated.
5. The portal does not recalculate attendance percentage, marks, totals, grades, fee balances, overdue status, event audience, or event schedule.
6. `available`, `empty`, `not_yet_available`, and `unavailable` are mutually distinct in data shape and UI text; only `available` carries records.
7. No source failure is converted to `empty`; no source empty is converted to `unavailable`.
8. A source timeout, non-2xx, malformed payload, extra property, missing required field, or invalid enum produces `unavailable` and no partial rendering.
9. One section failure does not prevent other sections from loading; home returns a per-summary state.
10. All portal responses set `Cache-Control: no-store` and contain no internal identifiers, source metadata, other-student values, ranks, averages, or positions.
11. Academic and enrollment-dependent event content is limited to the active session and current enrollment; no prior-session record is returned.
12. Home summary items are a subset of the corresponding section's visible items and use the same source state; `empty`, `unavailable`, and `not_granted` summaries carry no `totalCount`.
13. `not_granted` section navigation and the matching summary agree in both directions; non-active contexts never return `available` or `empty` academic or event navigation or event summaries.
14. Every denial and policy-required read produces one correlated audit event; every `portal.read` carries `studentId`, and a home read carries overall `sectionState` plus independent `fees`/`events` `summaryStates`; a required successful read returns no data if the audit write fails.
15. Cross-field values are accepted only when `score ≤ total`, `totalScore ≤ totalMax` when both are supplied, `endsOn ≥ startsOn`, `endsAt ≥ startsAt` when present, and `remainingAmount > 0.00`; otherwise the adapter returns `unavailable`.
16. No seeded fixture or sample data is reachable when fixture mode is not explicitly enabled; production requires real adapters.
17. No payment, challan, receipt, registration, RSVP, messaging, correction, or export action exists in any view model or route.

---

## 8. Validation rules

| Input/model | Rule | Failure result |
|---|---|---|
| Session | Must be authenticated, unexpired, unrevoked, and for the active context | `401`, no data |
| Base capability / student role | Must be present | `403`, no data |
| Identity link | Exactly one active link | `403`, no data |
| Academic context | Enum and required fields per state | `unavailable` for academic/event sections; denial for ended |
| Source JSON | Closed schema, version `1.0`, required fields, enums, bounds | `unavailable`, alert |
| Amount | `^(?!0+\.00$)\d{1,12}\.\d{2}$`; strictly greater than `0.00` | Contract invalid → `unavailable` |
| Percentage | Decimal 0–100, at most two fraction digits | Contract invalid → `unavailable` |
| Score/total | Non-negative; total > 0; `score ≤ total`; `totalScore ≤ totalMax` when both supplied | Contract invalid → `unavailable` |
| Dates | ISO `date`; timestamps offset-bearing; `endsOn ≥ startsOn`; event `endsAt ≥ startsAt` when present | Contract invalid → `unavailable` |
| Hidden summary count | `totalCount` is absent for `empty`, `unavailable`, and `not_granted`; present only for `available` | Contract invalid → `unavailable` |
| Arrays | Bounded by Section 2 | Contract invalid → `unavailable` |
| Unknown response field | Rejected because `additionalProperties: false` | `unavailable`, alert |
| Client identifier parameter | Not part of any route; ignored/rejected by routing | `400` or `404`, no data |

The portal validates structure and safety, not source business rules. JSON Schema enforces closed objects, enums, bounds, and required fields; the adapter additionally enforces cross-field comparisons that JSON Schema cannot express, rejecting the whole payload rather than clamping or repairing it. Approval, publication, audience, lifecycle, due status, grade, and percentage are owner decisions.

---

## 9. Migration and retention implications

- **Migration**: none. No table, column, index, trigger, or seed is created by this feature.
- **Identity link**: if the existing identity boundary chooses to store the link, that table is owned and migrated by that boundary, not by `005`.
- **Audit**: the existing append-only table and retention policy are reused. Portal audit events contain no academic, fee, or event values.
- **Source indexes**: any index needed for the read contracts belongs to the source module.
- **Rollback**: remove the portal routes, UI, and adapters. No portal data exists to roll back; audit events remain under the audit retention policy.
- **Backup/recovery**: the portal adds no new persistent data. Existing backup and restore of audit and source modules apply; release evidence verifies that restored portal audit events remain append-only and privacy-minimized.
- **Production data**: never used in development or tests; fixtures are synthetic and contract-shaped.
