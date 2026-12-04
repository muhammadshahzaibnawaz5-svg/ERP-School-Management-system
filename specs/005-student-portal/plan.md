# Implementation Plan: Student Portal

**Branch**: `005-student-portal` | **Date**: 2026-12-03 | **Spec**: [spec.md](./spec.md)

**Input**: Feature specification from `/specs/005-student-portal/spec.md`

**Scope gate**: This plan implements only STU-01 (Login), STU-02 (View attendance, marks, results), STU-03 (Fee reminders), and STU-04 (Events reminders). The portal is read-only. Profile editing, self-registration, self-service credential recovery, guardian or staff access, messaging, course enrollment, payments, fee adjustments, attendance or mark correction, event registration, downloads, exports, prior-session academic history, and staff administration are not planned. `Requirements.md` remains unchanged.

## Summary

Deliver a student-only, read-only portal inside the existing modular monolith. The student signs in through the existing authentication boundary; the portal resolves exactly one student identity server-side and composes five source-owned read models: attendance, marks, results, fee reminders, and event reminders. Each section is separately authorized, separately loaded, and independently degrades to an explicit empty, not-yet-available, or unavailable state.

**Technical approach**: One NestJS module (`student-portal`) with React pages. The module owns no academic, fee, event, or identity data and adds no tables or migrations. It reads through narrow, contract-validated adapters owned by Identity, Academics, Fees, School Events, Settings, and Audit. The authenticated session supplies the user; the identity adapter resolves the single student link; Academics supplies the active session and enrollment context; every source decides approval, publication, audience, lifecycle, and overdue state. The portal maps those source states to presentation states, validates every payload with a closed JSON schema, and never recalculates a percentage, mark, grade, balance, due status, audience, or schedule. No server cache, shared cache, background job, outbox, or denormalized copy is introduced, so the portal cannot present stale or another student's data. Home composes fee and event summaries in parallel with per-source isolation; the other sections remain usable when one source fails.

## Technical Context

**Language/Version**: TypeScript 5.x on Node.js 24 LTS (API); React 19 + TypeScript 5.x (portal UI).

**Primary Dependencies**: NestJS 11, Prisma 6 (existing audit/identity adapters only; no portal schema), Zod, Pino, React 19, Vite 7, TanStack Query, React Hook Form (existing sign-in shell only), Radix UI primitives, i18next, Vitest, Supertest, Testcontainers, Playwright, OpenAPI/JSON-Schema validation. Consumed-not-added: existing authentication and session policy, existing role/permission catalog, identity directory and student-account link, Academics read boundary, Fees read boundary, School Events read boundary, Settings presentation/time-zone boundary, existing append-only audit writer.

**Storage**: No portal-owned tables and no `0005_student_portal` migration. PostgreSQL 16 backs the existing identity, audit, and source modules. The portal performs no writes except audit events through the existing audit boundary. Source modules retain ownership of their records.

**Testing**: Vitest unit and application tests; Supertest HTTP tests; Testcontainers PostgreSQL for audit-boundary and session/identity integration; JSON-Schema contract tests for every source fixture; OpenAPI validation for the portal API; Playwright for sign-in, navigation, state, privacy, keyboard, responsive, text-enlargement, and sign-out journeys; fault-injected adapters for timeout, malformed payload, and partial failure; an executed 12-student usability and comprehension study for SC-008/SC-009.

**Target Platform**: Linux container runtime for the API; managed PostgreSQL 16 in deployment; developer machines via Docker Compose. Supported browsers are the school's approved desktop and tablet browsers. The supported CSS viewport widths are 320, 360, 768, 1024, 1280, and 1440 px, with representative heights of 568, 640, 1024, 800, 900, and 900 px respectively. Documented layout breakpoints are 480, 768, and 1024 px. Required content and actions remain available at every supported viewport without horizontal page scrolling; only a data table may scroll inside a labeled, keyboard-reachable region. Text enlargement to 200% and reflow at 400% (at a 1280 px viewport) must preserve all content and actions. The contrast target is WCAG 2.2 AA: at least 4.5:1 for normal text and 3:1 for large text and user-interface components. Automated checks and a manual keyboard and screen-reader review cover every critical state and journey.

**Project Type**: Web application (REST API + SPA) delivered as the npm-workspaces modular monolith established by `specs/001-roles-permissions/plan.md`.

**Performance Goals** (delivery checks, not new product requirements): a section read p95 ≤ 800 ms with healthy sources; home p95 ≤ 1.2 s when fee and event summaries are healthy; source adapter timeout 2 s; first interactive portal view after successful sign-in ≤ 2 s at the target scale. No request performs per-record source calls; each section performs one bounded source read.

**Constraints**:
- No unauthenticated portal route. Sign-in, session issuance, lockout, expiry, and sign-out remain the existing authentication boundary.
- No client-supplied student, class, section, session, or record identifier is accepted. The portal API has no `{studentId}` path or query parameter.
- Only approved attendance, approved marks, and published results are rendered; unapproved or unpublished values must not cross the source contract.
- Fee reminders are informational; no payment, challan, receipt, adjustment, or waiver surface exists.
- Event reminders are informational; no registration, RSVP, ticket, cost, or messaging surface exists.
- Responses set `Cache-Control: no-store`; the client never persists portal query data.
- Source modules own all data and all domain state. The portal only maps and presents.
- The portal never fabricates data or falls back to a fixture in production. Source failure yields an explicit unavailable state, not an empty state.
- No new product role or broadened student permission. Capability slots are wiring aliases to the existing catalog.

**Scale/Scope**: Planning assumption for one school branch: ≤ 5,000 student portal accounts, ≤ 500 concurrent portal users at peak, ≤ 300 attendance entries per student per session, ≤ 100 marks, ≤ 10 results, ≤ 50 outstanding fee items, and ≤ 50 event reminders in a window. These figures size fixtures and timeouts; they add no product scope and no pagination requirement.

## Constitution Check

*GATE: evaluated before Phase 0 research and re-evaluated after Phase 1 design.*

| Principle | Pre-research gate | Evidence / planned enforcement |
|---|---|---|
| I. Requirements authority and traceability | PASS | Behavior maps only to STU-01–STU-04. Every section and state cites an FR; all academic, fee, event, and identity content remains a source dependency. |
| II. Module ownership and separation | PASS | `student-portal` owns composition, access boundary, presentation states, and privacy filters only. Identity owns the account link; Academics owns enrollment, attendance, marks, results; Fees owns dues; Events owns audience and lifecycle; Audit owns event persistence. No source tables are read directly. |
| III. Least-privilege access control | PASS | One base portal capability plus five separately assignable section capabilities, deny-by-default. No new role and no broadened permission. |
| IV. Authentication and authorization enforcement | PASS | Existing authenticated principal on every route; server-side guard re-checks identity, student link, enrollment, capability, and section on every read. No client identity or record identifier is trusted. |
| V. Privacy and secure data handling | PASS | Closed source contracts, response allowlists, no IDs in URLs, no shared cache, `no-store`, privacy-minimized logs and audit. Other students' data never enters the response model. |
| VI. Immutable auditability | PASS | Existing append-only audit writer for denials, ended-enrollment detection, and policy-required reads. No portal update/delete path exists. Audit failure cannot create a false successful security event. |
| VII. Validation and duplicate prevention | PASS | Every source payload is validated against a closed JSON schema; malformed or unexpected fields yield unavailable, never partial rendering. No new mutable entity is introduced. |
| VIII. Test-first verification | PASS | Unit tests for state mapping and window calculation; contract tests for all source models; integration for partial failure and audit; authorization matrix; Playwright journeys; accessibility and usability evidence. |
| IX. Reliability, recovery, observability | PASS | Per-section timeouts and isolation; no stale fallback; truthful unavailable states; correlated structured logs and metrics; existing backup/restore covers the only written data (audit). |
| X. Accessible, localizable interfaces | PASS | Keyboard-operable sections and states, focus management, programmatic names, non-color cues, WCAG 2.2 AA contrast, documented viewports/breakpoints, 200% text enlargement and 400% reflow, automated checks plus manual keyboard/screen-reader review, externalized strings, PKR and school time-zone presentation. |

No gate fails. No exception is required and no requirements amendment is needed.

## Design Overview

### Component ownership

| Component | Accountable owner | Owns | Explicitly does not own |
|---|---|---|---|
| `student-portal` domain | Student Portal lead (Backend) | Access-resolution rules, section state mapping, seven-day window calculation, privacy filtering, summary composition | Student identity, enrollment, attendance, marks, results, fees, events, settings, credentials |
| `student-portal` application | Student Portal lead (Backend) | Home, attendance, marks, results, fee, event use cases; independent section authorization | Source domain rules |
| `student-portal` API | Student Portal lead (Backend) | Read-only routes, response DTOs, Problem Details, `no-store` headers | Authentication endpoints, record identifiers |
| `student-portal` UI | Student Portal lead (Frontend) | Login landing shell, home, section pages, state panels, reminder cards, cache clearing on sign-out | Credential verification, source data |
| existing `identity`/`auth` | Identity and access owner | Principal, account lifecycle, session, lockout, student role and permissions, account-to-student link | Student academic or fee data |
| existing `authorization` | Identity and access owner | Capability decisions for the current school context | Capability checks inside source modules |
| `academics-read` port | Academics owner | Active session, current enrollment, approved attendance and percentage, approved marks, published results and report-card content | Portal presentation or state labels |
| `fees-read` port | Fees owner | Outstanding items, remaining amounts, due dates, overdue status, currency | Payment, bills, receipts, adjustments |
| `events-read` port | School Events owner | Published audience-matched events, current schedule, lifecycle, cancellation state | Registration, cost, messaging |
| `settings-read` port | Settings owner | School time zone, base locale, PKR presentation | Portal text |
| existing `audit` | Security and audit owner | Append-only event persistence and retention | Portal decisions |

### Access-resolution path

1. The existing authentication boundary establishes the session and principal. Missing, expired, revoked, or disabled sessions return `401` with no portal data.
2. The guard requires the existing student role and the base capability `student.portal.access`. A non-student account is denied with `403` and no data.
3. `IdentityDirectory.resolveStudentAccount(userId, contextId)` returns exactly one active link: `linked`, `not_linked`, or `ambiguous`. Zero active links or multiple active links deny the whole portal with `403`. The portal never guesses a student from username, e-mail, name, or a client value.
4. `AcademicsRead.getAcademicContext(contextId, studentId)` returns `active`, `no_active_session`, `enrollment_ended`, or `unresolved`. `enrollment_ended` denies the whole portal and asks the existing session boundary to revoke the user's active sessions. `no_active_session` and `unresolved` keep the portal shell and fee reminders available but make academic sections and enrollment-dependent event reminders unavailable.
5. Each section requires its own capability: `student.attendance.view`, `student.marks.view`, `student.results.view`, `student.fee_reminders.view`, or `student.event_reminders.view`. A missing grant is denied at the section boundary and shown as `not_granted` on home. A visible link or earlier success never substitutes for a current grant.
6. All source calls receive the server-derived `contextId`, `studentId`, and (where applicable) `sessionId`. No source call receives a client-supplied identifier.

### Student identity mapping

The canonical mapping is a single active link from an immutable user identifier to one student identifier in the active school context. It is owned by the existing identity boundary and consumed through `contracts/identity-read.schema.json`.

- **Resolution key**: authenticated `user_id` plus server-resolved `context_id`; never username, e-mail, display name, admission number, or a request parameter.
- **Cardinality**: exactly one active link. Zero (`not_linked`) or more than one (`ambiguous`) fails closed.
- **Lifecycle**: a disabled account is rejected by authentication; an ended enrollment is rejected by the Academics context check. Neither condition deletes retained records.
- **Freshness**: re-resolved on every protected request. A short request-scoped memoization is allowed; no cross-request cache.
- **Provisioning**: remains with existing user administration. The portal adds no account, role, password, recovery, or linking screen.

**Known dependency gap**: `specs/001-roles-permissions` and `ROL-01`–`ROL-03` create roles, assign permissions, and create users, but do not define student-account linkage or user-to-role assignment. This plan consumes the existing identity boundary's `StudentAccountLink` contract; until an approved boundary supplies both the link and the student role assignment, the portal denies access. Development and tests use a deterministic fixture implementation of the same contract; production has no fixture fallback.

### Source read models and state ownership

Every source supplies a closed, versioned success model. The Academics contract additionally carries a required `kind` discriminator because it defines four related models. Transport failure, timeout, a non-2xx response, or schema-invalid output is converted by the adapter to `unavailable`; the portal does not inspect source internals. The Academics adapter also verifies that every attendance, marks, or results response carries the active `activeSession.sessionId`; a mismatch is a contract violation and yields `unavailable`, never prior-session data.

| Source | Success states | What the source decides | What the portal must never do |
|---|---|---|---|
| Academics context | `active`, `no_active_session`, `enrollment_ended`, `unresolved` | Active academic session, current enrollment, class/section | Guess a session, class, or section |
| Attendance | `available`, `empty`, `not_yet_available` | Approval, entries, percentage | Include unapproved entries, recalculate percentage, infer from marks |
| Marks | `available`, `empty`, `not_yet_available` | Approval, subject, assessment, score, total, grade | Show unapproved values, estimate, zero-fill, rank |
| Results | `published`, `empty`, `not_yet_available` | Publication, report-card content, totals, grade | Show unpublished content, compute position/rank |
| Fees | `available`, `empty` | Outstanding items, remaining amount, due date, overdue status, currency | Compute balance or overdue state, add payment actions |
| Events | `available`, `empty` | Published audience match, current schedule, lifecycle, cancellation | Compute audience, include completed events as upcoming, add registration or cost |

The JSON schemas forbid additional properties. An unexpected field is a contract violation, not something to ignore, because ignoring it could silently accept data the portal must not expose. Contract violations are logged without payload content and produce `unavailable`.

**Cross-field validation**: JSON Schema validates structure, enums, bounds, and closed objects, but it cannot compare sibling numeric or temporal values. Each adapter therefore runs explicit cross-field validators after schema validation: `score <= total` for marks and result subjects, `totalScore <= totalMax` when both are supplied, `activeSession.endsOn >= startsOn`, event `endsAt >= startsAt` when present, fee `remainingAmount > 0.00`, and the active-session match for attendance, marks, and results. A failed cross-field check is a contract violation mapped to `unavailable` with `reason: contract_invalid`; it is never rounded, clamped, or repaired. Negative tests in T011 and T025 and adapter tasks T027–T029 prove this path.

### Context and section state rules

| Context state | Attendance / marks / results | Fee reminders | Event reminders | Home |
|---|---|---|---|---|
| `active` | Request the source; render its `available`, `empty`, or `not_yet_available` state | Request Fees | Request Events with the seven-day window and enrollment scope | Loaded identity, context, fee summary, event summary |
| `no_active_session` | `unavailable` with reason `no_active_session`; do not call Academics academic reads | Request Fees normally when granted | `unavailable` with reason `no_active_session`; do not guess audience | Fee summary attempted when granted; academic and event navigation unavailable |
| `unresolved` | `unavailable` with reason `enrollment_unresolved`; do not call academic reads | Request Fees normally when granted | `unavailable` with reason `enrollment_unresolved`; do not guess audience | Fee summary attempted when granted; academic and event navigation unavailable |
| `enrollment_ended` | `denied` for the whole portal; revoke session | `denied` | `denied` | `403`, no data |
| identity `not_linked` / `ambiguous` | `denied` for the whole portal | `denied` | `denied` | `403`, no data |

Section mapping:

| Source result | Portal state | Values visible | Retry |
|---|---|---|---|
| `available` / `published` | `available` | Only the returned, already-approved or already-published fields | Not needed |
| `empty` | `empty` | None | Safe refresh |
| `not_yet_available` | `not_yet_available` | None; no implied or zero value | Safe refresh |
| Timeout, 5xx, malformed payload, contract violation | `unavailable` | None; no stale or partial value | Safe retry |
| Missing capability | `denied` on the section route; `not_granted` on home | None | Not offered |
| No active session / unresolved enrollment | `unavailable` | None | Safe retry after context is restored |

`available`, `empty`, `not_yet_available`, and `unavailable` are distinct in text and behaviour. A source-reported empty collection is never converted to unavailable; a source failure is never converted to empty. If Settings cannot supply the school time zone, event reminders are `unavailable` because the seven-day window cannot be computed safely; attendance, marks, results, and fee reminders can still load using the approved base locale and PKR convention.

### Home composition

`GET /portal/home` is the only aggregate read. It resolves identity and context once, checks each section capability, calls Fees for its summary only when the fee grant exists, and calls Events in parallel only when the context is active and the event grant exists; a missing grant is `not_granted` without a source call, and a non-active context makes the event summary `unavailable` without an Events call. It does not call attendance, marks, or results: their navigation is available whenever the context is active and the grant exists. This avoids three unnecessary source calls on every home load.

- Fee summary: up to three items in the order supplied by Fees, with the full visible count. Each item uses the same fields and state rules as the fee section.
- Event summary: up to three nearest reminders, ordered by current start time, with cancellation notices after upcoming reminders; the full visible count is included.
- A summary never includes a hidden, unapproved, unpublished, untargeted, or other-student item.
- If a summary source fails, only that summary shows `unavailable`; the other sections and the rest of home remain usable. No stale summary is substituted.
- A section with no grant shows `not_granted` and no summary content. A summary in `empty`, `unavailable`, or `not_granted` carries no item array and no `totalCount`, so a hidden or unknown count is never disclosed.
- When the context is `no_active_session` or `unresolved`, academic and event navigation is only `unavailable` or `not_granted`, the event summary is never `available` or `empty`, and fee navigation/summary may still load within its grant. Home itself remains a successful shell with per-summary states.

### Privacy enforcement

- **Identity from session only**: no student, class, section, session, or record identifier in path, query, or body. Direct-object requests to another student therefore have no identifier to exploit.
- **Response allowlists**: DTOs expose only display fields required by the view; internal UUIDs, source metadata, audience rules, approval state, and diagnostics are excluded.
- **No cross-student aggregates**: no class list, average, position, rank, or comparative statistic is present in any contract.
- **No client caching**: `Cache-Control: no-store`, `Pragma: no-cache`, no ETag on private responses, no service worker, and no persisted query cache. On sign-out, 401, or session expiry the client clears TanStack Query caches; `pageshow` revalidates a restored page.
- **Logs and errors**: structured logs carry correlation id, route, section, outcome, duration, and source name only. Student names, amounts, scores, attendance statuses, event titles, and raw payloads are never logged. Problem Details carry a safe code, a short static explanation capped at 200 characters, and a correlation id, never a stack trace, raw source text, or validation detail.
- **Audit minimization**: actor user id, context id, student id when resolved, action, section, outcome, reason code, and time only. No display name, amount, score, or event title.

### Audit behaviour

The existing authentication boundary owns sign-in success, sign-in failure, sign-out, session expiry, and lockout events. The portal appends to the same audit boundary:

- `portal.read` for each policy-required successful section or home read, with `section` and the resulting state;
- `portal.access.denied` for a non-student account, missing link, ambiguous link, missing capability, or direct unauthorized request;
- `portal.access.revoked` when an ended enrollment is detected and session revocation is requested.

A home read is one `portal.read` with `section: home`; its overall `sectionState` is `available` when the home shell is returned, and `summaryStates.fees` and `summaryStates.events` record each summary's independent `available`, `empty`, `unavailable`, or `not_granted` outcome. A section read records its own resulting state. `studentId` is required on every `portal.read` because identity has resolved before a successful or unavailable read is audited. Authentication-boundary sign-in success, sign-in failure, sign-out, session expiry, and lockout events remain owned by the existing audit boundary; the portal reuses and verifies them rather than duplicating them.

Every event carries the actor, context, correlation id, outcome, and a safe reason code. A required successful read is returned only after its audit event is accepted: if the writer fails, the portal returns `503 audit_unavailable` with no data and raises one privacy-safe alert. A denial still denies even if the audit writer is unavailable; the portal raises an alert rather than claiming a successful security event. No audit row is ever updated or deleted by this feature. Release evidence verifies that the existing audit backup and restore process preserves append-only events.

### Permission wiring (dependency, not product scope)

| Protected action | Capability slot | Notes |
|---|---|---|
| Enter the portal / load home | `student.portal.access` | Base gate; non-student roles denied |
| View attendance | `student.attendance.view` | Independent of marks and results |
| View marks | `student.marks.view` | Independent of attendance and results |
| View results | `student.results.view` | Independent of marks |
| View fee reminders | `student.fee_reminders.view` | Summary and section share the grant |
| View event reminders | `student.event_reminders.view` | Summary and section share the grant |

Slots are aliases mapped to grants owned by Roles & Permissions. Absent a catalog mapping, every call is denied (FR-001–FR-005). No role, permission definition, or administration screen is added.

### States (only those the requirements need)

| Actor-visible state | Persisted? | Meaning | Leaves to |
|---|---|---|---|
| `signed-out` | No | No authenticated session | `authenticated` after sign-in |
| `denied` | No | Authenticated but not a linked, active student, or missing the base capability | Terminal for the request; new sign-in or corrected provisioning |
| `active context` | No | One student, active session, current enrollment | `no_active_session` or `unresolved` if context changes |
| `no_active_session` | No | Identity resolved, no active academic session | `active context` when a session starts |
| `unresolved` | No | Enrollment or context could not be determined safely | `active context` on retry |
| `enrollment_ended` | No | Student left, graduated, or transferred | Terminal; session revoked |
| `available` | No | Source returned displayable records | Refresh |
| `empty` | No | Source explicitly reports no applicable records | Refresh if records may appear |
| `not_yet_available` | No | Source reports records exist but are not approved or published | Refresh after approval/publication |
| `unavailable` | No | Context missing or source could not be read safely | Safe retry |
| `not_granted` | No | Capability for the section is absent | Terminal until grants change |

### Design-level requirement coverage

| Requirement group | Design evidence |
|---|---|
| FR-001-FR-009 (session, identity, independent authorization, denial, sign-out) | Access-resolution path; permission wiring; privacy enforcement; existing authentication/session boundary |
| FR-010-FR-014 (read-only attendance, approved values, no recalculation, state distinction) | Ownership table; source read models; attendance state mapping; no-cache rule |
| FR-015-FR-020 (approved marks, published results, no ranking, empty/unavailable) | Source read models; marks/results state mapping; closed contracts; privacy enforcement |
| FR-021-FR-025 (current fee reminders, PKR, overdue text, informational only) | Fees read model; section state rules; privacy enforcement; trade-off table |
| FR-026-FR-031 (audience, window, lifecycle, no registration) | Events read model; home composition; seven-day window; section state rules |
| FR-032-FR-037 (own-record context, privacy minimization, safe states, accessibility, localization) | Viewer/context models; privacy enforcement; state table; validation strategy; presentation settings |
| FR-038-FR-039 (audit evidence, no new role or broadened access) | Audit behaviour; permission wiring; known dependency gap |
| FR-040 (home summary obeys section rules) | Home composition; source state rules; state table |
| FR-041-FR-042 (active session only; no-session/unresolved is unavailable) | Active-session/enrollment context; context and section state rules; source contracts |

## Validation and Test Strategy

| Area | What is proved | Level |
|---|---|---|
| Identity mapping | Linked, absent, ambiguous, disabled, and ended-enrollment cases; no username/name fallback; no client identifier accepted | Unit, integration, authorization |
| Session boundary | Missing/expired/revoked session returns 401 with no data; sign-out clears server and client state; back/bfcache reveals nothing | Integration, Playwright |
| Source contracts | Every fixture validates against its JSON schema; extra fields, missing fields, wrong `kind`, wrong enum, and malformed values are rejected as unavailable | Contract, unit |
| Attendance | Only approved entries and supplied percentage are shown; unapproved values never cross the boundary; no recalculation | Integration, contract, E2E |
| Marks and results | Unapproved marks and unpublished results are absent; no zero, estimate, rank, or comparative value; published report-card content matches source | Integration, contract, E2E |
| Fee reminders | Current amount, due date, overdue text, PKR formatting; no payment/challan/receipt/adjustment action | Integration, E2E |
| Event reminders | Published/audience-matched only; seven-day school-time window; postponed current schedule; cancelled notice without upcoming schedule; completed excluded; no registration/cost | Integration, contract, E2E |
| State distinction | Empty, not-yet-available, unavailable, and loaded are textually and visually distinct; unavailable offers safe retry; no stale/partial data | Integration, fault injection, Playwright |
| Context failure | No active session or unresolved enrollment makes academic and event content unavailable, not empty; fee reminders still load | Integration, contract, E2E |
| Session integrity | An attendance, marks, or results response with a `sessionId` different from the active context is rejected as `unavailable`; prior-session data is never rendered | Contract, fault injection, E2E |
| Failure isolation | One source timeout/malformed response leaves other sections usable; home shows a per-summary unavailable state | Integration, fault injection |
| Authorization | Base and five section capabilities, allow and deny; non-student, unlinked, ambiguous, ended; two accounts on one device; direct URL, query, and body injection | Authorization matrix, Playwright |
| Privacy and cache | No internal IDs or other-student data in responses; no-store headers; no persisted query cache; logs and audit carry no values | Contract, negative tests, log capture |
| Audit | Every denial and policy-required read produces one correlated event; home records overall state plus independent fee/event summary states; required reads carry `studentId`; authentication-boundary events are verified; audit failure blocks a required successful read and never produces a false success | Audit fault injection |
| Accessibility | Keyboard-only home and every section/state; visible focus; programmatic names; associated feedback; no color-only meaning; WCAG 2.2 AA contrast; supported viewports and breakpoints; 200% text enlargement and 400% reflow; no hidden required action or horizontal page scroll except a labeled table | Playwright + axe automated checks, manual keyboard review, manual screen-reader review |
| Localization | English base, externalized strings, school time zone, PKR and local date/time presentation | Integration, manual review |
| Performance | Section and home p95 targets; one bounded source call per section; no N+1 (delivery check, not a product success criterion) | Load test with fixture adapters |
| Recovery | Existing audit backup and restore preserve append-only portal evidence and introduce no portal-owned data | Release evidence with the existing audit boundary |
| Scope | No profile, messaging, enrollment, payment, registration, correction, export, or staff surface | Scope review |

### Success-criterion coverage

| Criterion | Primary proof |
|---|---|
| SC-001 | Authorization matrix, sign-in E2E, usability study |
| SC-002 | Authorization matrix, two-account session test, response snapshots |
| SC-003 | Attendance contract and integration fixtures, E2E |
| SC-004 | Marks/results contract and integration fixtures, E2E |
| SC-005 | Fee contract and integration fixtures, E2E |
| SC-006 | Event lifecycle and window fixtures, E2E |
| SC-007 | Fault-injected state suite, Playwright state journeys |
| SC-008 | Executed scripted usability study with 12 representative students, not proxies |
| SC-009 | Executed scripted comprehension check with the same 12 students |
| SC-010 | Playwright/axe run at documented viewports, 200% text enlargement and 400% reflow, plus manual keyboard and screen-reader review |
| SC-011 | Scope review against the explicit exclusions |
| SC-012 | Audit fault injection and event assertions |
| SC-013 | Home summary vs section consistency tests |
| SC-014 | Active-session fixtures and prior-session denial tests |
| SC-015 | No-session and unresolved-enrollment fixtures |

## Project Structure

### Documentation (this feature)

```text
specs/005-student-portal/
├── plan.md              # This file
├── research.md          # Phase 0 output
├── data-model.md        # Phase 1 output
├── quickstart.md        # Phase 1 output
├── contracts/
│   ├── student-portal.openapi.yaml
│   ├── identity-read.schema.json
│   ├── academics-read.schema.json
│   ├── fees-read.schema.json
│   ├── events-read.schema.json
│   ├── settings-read.schema.json
│   └── portal-audit-event.schema.json
├── checklists/requirements.md
└── tasks.md             # /speckit.tasks output, not created here
```

### Source code (repository root)

```text
backend/
├── src/
│   ├── student-portal/
│   │   ├── api/                     # controllers, DTOs, Problem Details, no-store interceptor
│   │   ├── application/             # home, attendance, marks, results, fees, events use cases
│   │   ├── domain/                  # access rules, state mapping, window, summary, privacy filters
│   │   ├── adapters/                # identity, academics, fees, events, settings, audit ports + HTTP/fixture implementations
│   │   └── student-portal.module.ts
│   ├── auth/                        # existing authentication/session boundary (reused)
│   ├── authorization/               # existing capability policy (reused)
│   ├── identity/                    # existing principal and student-account link boundary (reused)
│   └── audit/                       # existing append-only writer (reused)
└── test/
    ├── unit/
    ├── integration/
    ├── authorization/
    ├── contract/
    ├── audit/
    └── fixtures/student-portal/     # source read-model fixtures and fault controls
frontend/
├── src/features/student-portal/
│   ├── pages/                       # login landing, home, attendance, marks, results, fees, events
│   ├── components/                  # section shell, state panels, reminder cards, context header
│   └── hooks/                       # queries, cache clearing, session-expiry handling
└── e2e/
docs/
├── student-portal.md                # student procedure, states, privacy and support notes
└── verification/
    ├── student-portal-release.md    # acceptance evidence per SC
    ├── student-portal-accessibility.md # automated and manual accessibility evidence
    ├── student-portal-traceability.md
    ├── student-portal-usability.md  # SC-008/SC-009 protocol and results
    └── student-portal-scope-audit.md
```

**Structure Decision**: One feature module inside the existing modular monolith. The portal has no persistence layer because it owns no data. Six narrow adapters isolate the external owners so each can be contract-tested, fault-injected, and replaced without touching access or presentation rules. Fixture implementations are selected only by explicit test/development configuration; production startup requires real adapters and never falls back to fixtures.

## Complexity and Trade-offs

No constitution violation requires justification. Deliberate choices:

| Decision | Why it is the simplest sufficient option | Rejected alternative |
|---|---|---|
| Read-through with no portal tables | Source modules retain ownership; no copying, no migration, no stale data, no new privacy surface | Materialized portal read tables with refresh jobs (duplicate ownership, staleness, retention) |
| No shared cache | Private academic/financial data must not be reused across users or requests; sources are authoritative | Redis or HTTP cache (invalidation and privacy risk) |
| One endpoint per section plus one home endpoint | Independent authorization and failure isolation; home avoids three unnecessary academic calls | One large dashboard endpoint (couples all sources, harder to isolate) |
| Source-computed state | Approval, publication, audience, overdue, and grade are source domain rules | Portal inference from raw records (would violate ownership and risk disclosure) |
| Closed JSON contracts with extra-property rejection | Prevents accidental exposure of new source fields and catches integration drift | Permissive DTOs (silently accept fields that may be private) |
| Home summaries capped at three | Concise home without inventing pagination or a second data set; full lists remain in sections | Returning every fee/event on home (defeats summary purpose) |
| 200 response with explicit `unavailable` for source failure | Keeps per-section state and safe retry in the normal UI path while logging/alerting the failure | 5xx for every source failure (breaks partial home and section isolation) |
| Existing authentication, no new login service | STU-01 needs student sign-in, not a second credential system | Portal-specific password store or recovery flow (security and scope expansion) |
| Fixture adapters only in test/dev | Enables contract-first delivery before source modules exist | Production defaults to sample data (fabrication and privacy violation) |

## Success-Criterion Measurement (SC-008, SC-009)

- **Participants**: 12 representative students from at least two classes, none involved in building the feature, recruited directly rather than represented by staff proxies; prepared accounts and data cover attendance, marks, a published result, fee reminders, and event reminders.
- **SC-008**: the study is executed, not merely scripted. Each participant signs in and locates attendance, marks or results, fee reminders, and event reminders on the first attempt within two minutes. At least 11 of 12 (90%) complete without facilitator correction within two minutes; the median time from successful sign-in to the first relevant section is ≤ 60 seconds.
- **SC-009**: after viewing a fee reminder, each participant states the remaining amount, due date, and that payment is not made in the portal; after viewing an event reminder, each states the event date and current status. At least 11 of 12 answer correctly on the first response.
- **Evidence**: protocol, timings, individual results, and any exclusion decisions recorded in `docs/verification/student-portal-usability.md`; the release task runs the study and records the outcome.

## Post-Design Constitution Re-check

| Principle | Post-design result | Design evidence |
|---|---|---|
| I. Traceability | PASS | Every endpoint, state, contract, and test maps to STU-01–STU-04 and a named FR/SC; no new capability |
| II. Module ownership | PASS | Ownership table; read-only adapters; no portal tables; source contracts are closed |
| III. Least privilege | PASS | Base + five section capabilities, deny-by-default, no new role |
| IV. AuthN/AuthZ | PASS | Session-only identity, execution-time guard, no client identifiers, ended-enrollment revocation |
| V. Privacy | PASS | Allowlisted DTOs, no-store, no cache, no values in logs/audit, fixture isolation |
| VI. Immutable auditability | PASS | Existing append-only writer; denials and required reads evidenced; no mutation path |
| VII. Validation | PASS | Closed JSON schemas with required `kind` discriminator and session cross-check, problem details, extra-property rejection |
| VIII. Test-first | PASS | Contract, integration, authorization, fault injection, E2E, accessibility, usability coverage |
| IX. Reliability | PASS | Timeouts, per-section isolation, truthful unavailable states, no stale fallback, correlation ids |
| X. Accessibility/localization | PASS | Keyboard/focus/name tests, WCAG 2.2 AA contrast, documented viewports/breakpoints, 200% text enlargement and 400% reflow, manual keyboard and screen-reader review, externalized strings, school time zone and PKR presentation |

**Result**: all gates pass; planning may proceed to task generation. No unresolved `NEEDS CLARIFICATION` remains.
