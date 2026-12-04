# Implementation Plan: Academic Structure and Calendar Planning

**Branch**: `006-academic-structure` | **Date**: 2026-12-04 | **Spec**: [spec.md](./spec.md)

**Input**: Feature specification from `/specs/006-academic-structure/spec.md`

**Scope gate**: This plan implements only ACD-01 (Structure & Planning), ACD-02 (Sessions, classes, academic calendars), ACD-03 (Assign teacher to classes), and ACD-04 (Working days, holidays). Timetable, attendance, examinations, marks, results, report cards, test sessions, subjects, sections, rooms, enrollment, and promotion are not planned. Existing authentication, authorization, teacher identity, settings, and audit boundaries are consumed, not redefined. `Requirements.md` remains unchanged.

## Summary

Deliver the academic structure module of the School ERP: authorized planners create non-overlapping academic sessions and reusable classes, offer classes in a session, publish a revision-controlled calendar of working weekdays and holidays, and assign eligible teachers to session-class offerings for dated periods. Every change is authorized at execution time, validated for inclusive-date overlap and lifecycle rules, written atomically with append-only audit evidence, and preserved as history rather than destructively rewritten.

**Technical approach**: One NestJS module (`academic-structure`) inside the existing npm-workspaces modular monolith, with PostgreSQL 16 as the store and one forward-only migration (`0006_academic_structure`). PostgreSQL `daterange` exclusion constraints make session overlap, holiday overlap, and live teacher-assignment overlap database facts; partial unique indexes enforce one Active session and at most one Draft and one current Published calendar revision per session. Sessions, classes, offerings, calendar revisions, working weekdays, holidays, and assignments are separate owned tables. Working dates and assignment lifecycle states are derived at read time from the school-local date supplied by the settings boundary; no materialized working-day table and no background queue are introduced. Calendar revision snapshots are copied forward so a published revision is immutable. Teacher eligibility is consumed through a narrow directory adapter; an idempotent reconciliation command cancels or ends affected assignments. The API is versioned, additive, and exposes stable session, class, offering, revision, and assignment identifiers so later academic features can reference them without changing this module.

## Technical Context

**Language/Version**: TypeScript 5.x on Node.js 24 LTS (API); React 19 + TypeScript 5.x (academic administration UI).

**Primary Dependencies**: NestJS 11, Prisma 6, PostgreSQL 16 with `btree_gist`, Zod, Pino, React 19, Vite 7, TanStack Query, React Hook Form, Radix UI primitives, i18next, Vitest, Supertest, Testcontainers, Playwright, OpenAPI/JSON-Schema validation. Consumed-not-added: existing authentication and session policy, existing role/permission catalog and authorization guard, existing teacher directory with account linking and eligibility, existing school-settings time zone and locale presentation, existing append-only audit writer.

**Storage**: PostgreSQL 16 (`lms_app`). One migration `backend/prisma/migrations/0006_academic_structure/migration.sql` creates `academic_session`, `academic_class`, `session_class_offering`, `academic_calendar`, `academic_calendar_revision`, `academic_working_weekday`, `academic_holiday`, and `teacher_assignment`, plus enums, indexes, exclusion constraints, lifecycle triggers, and references to the existing `audit_event` table through the audit boundary. No second database, cache, search engine, queue, file store, or materialized working-day table is introduced.

**Testing**: Vitest unit and application tests; Supertest HTTP contract tests; Testcontainers PostgreSQL for exclusion constraints, partial uniqueness, triggers, transactions, concurrency, and audit atomicity; JSON-Schema tests for the audit event, settings read model, and teacher-directory models; OpenAPI validation; Playwright for keyboard, focus, state, responsive, and text-enlargement journeys; a scripted usability and comprehension study for SC-001 and SC-011; a seeded scale fixture for SC-014.

**Target Platform**: Linux container runtime for the API; managed PostgreSQL 16 in deployment; developer machines via Docker Compose. Supported browsers are the school's approved desktop and tablet browsers. The supported CSS viewport widths are 320, 360, 768, 1024, 1280, and 1440 px, with representative heights of 568, 640, 1024, 800, 900, and 900 px respectively. Documented layout breakpoints are 480, 768, and 1024 px. Required content and actions remain available at every supported viewport without horizontal page scrolling; only a data table may scroll inside a labeled, keyboard-reachable region. Text enlargement to 200% and reflow at 400% (at a 1280 px viewport) must preserve all content and actions. The contrast target is WCAG 2.2 AA: at least 4.5:1 for normal text and 3:1 for large text and user-interface components. Automated checks and a manual keyboard and screen-reader review cover every critical journey.

**Project Type**: Web application (REST API + SPA) delivered as the npm-workspaces modular monolith established by `specs/001-roles-permissions/plan.md`.

**Performance Goals** (delivery checks, not new product requirements): single-record create/update/lifecycle command p95 ≤ 500 ms including audit; calendar publish p95 ≤ 800 ms; paginated list p95 ≤ 400 ms; full-session calendar preview p95 ≤ 500 ms at the planning scale; teacher eligibility reconciliation of 2,000 live assignments p95 ≤ 5 s. These targets size indexes and fixtures; they add no product scope.

**Constraints**:
- No timetable period, subject, section, room, attendance, examination, mark, result, or test-session table, route, or field is introduced.
- Every protected route requires an authenticated principal and an explicit capability for the active school context; deny by default and re-check at execution time.
- Client-supplied context, actor, lifecycle state, derived working-day result, assignment status, teacher eligibility, or historical status is never trusted.
- The school-local date is resolved from the settings boundary. Date-sensitive writes and reads fail closed with `settings_unavailable` if the time zone cannot be resolved; UTC is never substituted.
- Session and class codes are unique after trim, internal-whitespace collapse, and case folding. Codes of archived or inactive records are never reused.
- A published calendar revision is immutable. A new change creates a new Draft revision copied from the current Published revision.
- A teacher assignment's teacher, offering, and effective dates are immutable. Correction is cancel/end plus recreate.
- Used records are never hard-deleted. Only an unused Draft session with no dependent record, a never-published Draft calendar revision of an open calendar, and a holiday inside a Draft revision may be removed, and each removal is audited. `data-model.md` §Deletion rule is the canonical enumeration, including removal of the unused Draft's empty calendar identity with it.
- All state changes and their audit events commit in one transaction. An audit-write failure aborts the change.
- Responses are private and uncached (`Cache-Control: no-store`); no academic structure response is served from a shared cache.

**Scale/Scope**: Planning assumption for one school branch: ≤ 10 sessions of history, ≤ 200 reusable classes, ≤ 2,000 offerings, ≤ 2,000 teacher assignments, ≤ 500 holidays across revisions, ≤ 5,000 existing teachers in the directory, and ≤ 60 concurrent authorized administrators. These figures size indexes, fixtures, and timeouts; they add no product scope.

## Constitution Check

*GATE: evaluated before Phase 0 research and re-evaluated after Phase 1 design.*

| Principle | Pre-research gate | Evidence / planned enforcement |
|---|---|---|
| I. Requirements authority and traceability | PASS | Behavior maps only to ACD-01–ACD-04. Every endpoint, field, transition, and test cites an FR or SC; teacher identity, settings, authorization, and audit remain dependencies. |
| II. Module ownership and separation | PASS | `academic-structure` owns sessions, classes, offerings, calendars, revisions, working weekdays, holidays, and assignments. Teacher identity/eligibility and teacher-account links are read adapters. Settings owns time zone. Audit owns event persistence. No cross-module table access. |
| III. Least-privilege access control | PASS | Seven independent capability slots on existing roles, deny-by-default. No new product role or permission definition. Teacher own-view is separate from administrative assignment access. |
| IV. Authentication and authorization enforcement | PASS | Authenticated principal on every route; server-side guard re-checks capability, context, and record scope per request. Client-supplied school, actor, state, status, and eligibility are rejected. |
| V. Privacy and secure data handling | PASS | Only the teacher identifier and class/session context needed for assignment cross the boundary. Responses are allowlisted, private, and `no-store`. Audit payloads contain identifiers, dates, outcomes, and safe reason codes, not teacher personal profiles. Denials disclose no record details. |
| VI. Immutable auditability and historical integrity | PASS | Append-only audit event in the same transaction as every mutation, denial, lifecycle transition, and eligibility-driven cancellation/end. Published revisions and recorded assignment periods are immutable; used records are ended, cancelled, closed, inactivated, or archived, never overwritten or deleted. |
| VII. Validation and duplicate prevention | PASS | Zod boundary validation plus database uniqueness, exclusion constraints, partial unique indexes, check constraints, and lifecycle triggers. Normalized codes, inclusive overlap rules, concurrent races, and no-partial-state outcomes are tested. |
| VIII. Test-first verification | PASS | Unit tests for normalization and date derivation; integration tests with real PostgreSQL for constraints and transactions; authorization matrix; contract tests; Playwright journeys; serialized calendar fixtures; scale fixture; scripted usability evidence. |
| IX. Reliability, recovery, observability | PASS | One transaction per command; failed audit or dependency read yields a safe failure with no partial state; structured logs carry correlation id and safe identifiers; existing encrypted backup/restore covers the new tables and audit evidence. |
| X. Accessible, localizable interfaces | PASS | Keyboard-operable structure, calendar, assignment, state, and denial journeys; visible focus; programmatic names; associated feedback; non-color meaning; WCAG 2.2 AA contrast; documented viewports; 200% text enlargement and 400% reflow; externalized strings; school-local dates and PKR-free academic data. |

No gate fails. No exception is required and no requirements amendment is needed.

## Design Overview

### Component ownership

| Component | Accountable owner | Owns | Explicitly does not own |
|---|---|---|---|
| `academic-structure` domain | Academic Structure lead (Backend) | Session/class identity and lifecycle, offering availability, calendar revision rules, working-date derivation, assignment lifecycle and overlap rules | Teacher identity/eligibility, teacher-account links, school time zone, authorization grants, audit storage |
| `academic-structure` application | Academic Structure lead (Backend) | Create/update/delete sessions and classes; offering add/remove; calendar revision create/edit/publish/preview; assignment create/end/cancel; eligibility reconciliation; own-assignment read | Teacher profile management, timetable, attendance, examinations |
| `academic-structure` API | Academic Structure lead (Backend) | Versioned routes, DTOs, Problem Details, pagination, `no-store`, optimistic version checks | Business rules of consumed modules |
| `academic-structure` UI | Academic Structure lead (Frontend) | Session/class list and forms, offering picker, calendar editor and preview, assignment list/form, lifecycle confirmation, read-only history states | Teacher profile editing, timetable, attendance |
| existing `authorization` | Identity and access owner | Capability decisions for the current school context | Capability definitions added here |
| existing `identity` | Identity owner | Authenticated principal | Teacher-account provisioning |
| existing `teacher-directory` port | Staff and Salary owner | Stable teacher identity, eligibility, eligibility effective date/reason, teacher-account link | Academic assignments, classes, sessions |
| existing `settings-read` port | Settings owner | School time zone, base locale, date presentation | Academic dates and calendar rules |
| existing `audit` | Security and audit owner | Append-only event persistence and restricted reading | Feature decisions |

Dependency direction is one-way: `academic-structure` → authorization, teacher directory, settings, audit. None of those modules imports `academic-structure` internals in this feature.

### Core domain rules

**Sessions.** A session has a stable UUID, display name, normalized unique code, inclusive start/end dates, and `Draft → Active → Closed → Archived` lifecycle. Sessions are non-overlapping across the whole school context, including Closed and Archived history; a PostgreSQL exclusion constraint on the inclusive `daterange` enforces it. Only one session may be Active, enforced by a partial unique index. A Draft session is editable. Activation requires the current school-local date inside the range, at least one offering whose class is Active, a current Published calendar revision with at least one working weekday, and no other Active session. Activation locks the code and date range permanently. Close is allowed only on or after the end date; Closed and Archived are read-only except the archival metadata transition.

**Classes and offerings.** A reusable class has a stable UUID, display name, normalized unique code, and `Active → Inactive → Active` or `Inactive → Archived` lifecycle. A class code becomes immutable when the first offering references it; a display name remains editable until Archived. An offering is the unique `(session, class)` association. It is available only while the class is Active and the session is Draft or Active. Removing an offering sets `removed_at` and blocks new assignments; an offering with a Planned or Active assignment cannot be removed. Historical assignments keep a valid reference to a removed offering.

**Calendar.** Each session owns exactly one calendar identity, created in the same transaction as the session. A calendar holds a sequence of revisions. At most one Draft revision and one current Published revision exist per calendar; earlier Published revisions become `Superseded` and are immutable. A Draft revision owns a complete snapshot of working weekdays and holidays. Creating a revision copies the current Published revision forward, or starts empty when nothing is published. Publishing validates at least one working weekday, holiday bounds, no holiday overlap, and a non-closed session, then supersedes the prior current revision in the same transaction.

**Working dates.** A date is working when it lies inside the session's inclusive range, its school-local ISO weekday is in the revision's working set, and it is not covered by any holiday in that revision. Holidays on non-working weekdays remain visible but do not reduce the count. Working dates are derived on read; there is no stored working-day table to become stale.

**Assignments.** An assignment references one teacher identifier, one offering, inclusive effective start/end dates, and immutable recorded period. Its lifecycle is derived from the school-local date and terminal fields:

```text
cancelled_at IS NOT NULL                               → Cancelled
ended_on IS NOT NULL AND local_date > ended_on         → Ended
local_date < effective_from                            → Planned
local_date <= COALESCE(ended_on, effective_to)         → Active
otherwise                                              → Ended
```

`effective_to` always preserves the originally recorded end date. Ending early sets `ended_on` and a reason; cancelling a future assignment sets `cancelled_at` and a reason. Neither changes the recorded teacher, offering, effective dates, or prior evidence. The same teacher and offering may not have two live assignments sharing a date, enforced by an exclusion constraint over `daterange(effective_from, COALESCE(ended_on, effective_to), '[]')` for rows without `cancelled_at`. Different teachers on one class and one teacher on different classes remain allowed.

**Eligibility loss.** When the teacher directory reports that a teacher is no longer eligible from date `E`, the reconciliation command applies, idempotently and in one transaction:

- assignment ends before `E`, or is already Ended/Cancelled → unchanged;
- `E <= effective_from` → cancel, with reason `teacher_ineligible`;
- `effective_from < E <= COALESCE(ended_on, effective_to)` → end with `ended_on = E` and reason `teacher_ineligible`;
- outcomes are audited; a repeat for the same teacher and effective date produces no additional change.

The teacher directory invokes the in-process application command when eligibility changes. An operational command `npm run academics:reconcile-eligibility` reads eligibility for teachers holding live assignments and applies missed changes. The command is idempotent and introduces no queue or scheduled product behavior.

### Session edit restrictions

- Draft session name is editable. Draft session code is editable while no other session owns the normalized code.
- Draft session dates may change only when every holiday in any revision and every assignment remains entirely inside the new range. The response names each conflicting record and the transaction leaves the session and dependents unchanged.
- Activated sessions keep their code and dates immutable; display name remains editable until Closed or Archived.
- Closed and Archived sessions are read-only except Closed → Archived and archival metadata.
- Deleting a session is allowed only for a Draft with no offerings, no calendar revisions, no holidays, and no assignments; the transaction also deletes its empty calendar identity.

### Code and name edit restrictions

| Record | Code | Display name | Enforced by |
|---|---|---|---|
| Session | Editable only while Draft; locked at activation | Editable until Closed/Archived | Lifecycle trigger + service validation |
| Class | Editable only before the first offering references the class | Editable until Archived | Lifecycle trigger + service validation |

Normalization is NFKC, trim, collapse internal whitespace, and case-fold. Uniqueness spans all retained records, so inactive and archived codes cannot be reused.

### Calendar revision and working-date flow

1. `POST /academic/sessions/{id}/calendar/revisions` creates the single Draft revision by copying the current Published revision's weekday rows and holiday rows (or an empty snapshot when none is published).
2. `PUT .../revisions/{revisionId}/working-weekdays` replaces the Draft weekday set atomically.
3. Holiday create/update/delete operates only on the Draft revision. Holiday ranges must lie inside the session and may not overlap another holiday in the same revision.
4. `GET .../calendar/preview` returns the working dates, counts, and holiday explanations for a selected Draft or Published revision.
5. `POST .../revisions/{revisionId}/publish` validates and publishes. The prior current revision becomes `Superseded`; every earlier Published revision remains viewable with its own weekdays and holidays.
6. `GET /academic/sessions/{id}/working-dates` returns derived working dates for the current Published revision and is the stable read contract later academic features consume.

### API surface

All routes are under `/api/v1/academic`, return `application/json` except Problem Details, and set `Cache-Control: no-store`. Mutating requests include a `version` for optimistic concurrency on sessions, classes, and calendar revisions; a mismatch returns `409 stale_version` without changing state. List endpoints use `page` and `pageSize` (1–100, default 25) with stable ordering.

| Area | Routes |
|---|---|
| Sessions | `GET/POST /sessions`; `GET/PATCH/DELETE /sessions/{id}`; `POST /sessions/{id}/activate`, `/close`, `/archive` |
| Classes | `GET/POST /classes`; `GET/PATCH /classes/{id}`; `POST /classes/{id}/inactivate`, `/reactivate`, `/archive` |
| Offerings | `GET/POST /sessions/{id}/offerings`; `DELETE /sessions/{id}/offerings/{offeringId}` (soft removal) |
| Calendar | `GET /sessions/{id}/calendar`; `GET/POST /sessions/{id}/calendar/revisions`; `GET/DELETE /sessions/{id}/calendar/revisions/{revisionId}` (Draft only); `PUT .../working-weekdays`; `POST .../holidays`; `PATCH/DELETE .../holidays/{holidayId}`; `POST .../publish`; `GET .../preview`; `GET /sessions/{id}/working-dates` |
| Assignments | `GET/POST /assignments`; `GET /assignments/{id}`; `POST /assignments/{id}/end`; `POST /assignments/{id}/cancel`; `GET /me/assignments` |
| Eligibility | In-process `ApplyTeacherEligibilityChanges` command and operational reconciliation command; payload schema in `contracts/teacher-directory.schema.json` |

### Assignment creation and transition path

1. Guard resolves the authenticated principal, active school context, and `academic.assignment.manage`.
2. The service loads the offering and session, verifies the session is Draft or Active, the offering is not removed, the class is Active, and the dates lie inside the session and are ordered.
3. `TeacherDirectoryPort.getTeacherEligibility` must return eligible; an unavailable or ineligible result blocks creation with no row.
4. The row is inserted with the recorded dates and terminal fields null. The exclusion constraint rejects a live overlap for the same teacher and offering; the transaction returns the conflicting assignment identity.
5. The audit event is inserted in the same transaction. A failure returns `503 audit_unavailable` and no assignment.
6. `end` requires the derived Active state and an effective end date on or after today and no later than `effective_to`; `cancel` requires the derived Planned state. Both record a non-blank reason.

### Permission wiring (dependency, not product scope)

| Protected action | Capability slot | Notes |
|---|---|---|
| View structure, sessions, classes, offerings, published calendars, assignment summaries | `academic.structure.view` | Read-only administrative scope |
| Manage sessions, classes, and offerings | `academic.structure.manage` | Includes Draft edits and offering add/remove |
| Manage Draft calendar revisions, weekdays, and holidays | `academic.calendar.manage` | Cannot publish |
| Publish a calendar revision | `academic.calendar.publish` | Independent of calendar management |
| Create, end, and cancel assignments; view administrative assignment detail | `academic.assignment.manage` | Assignment manager scope |
| Activate, close, and archive sessions | `academic.lifecycle.manage` | Cannot bypass prerequisites or overlap rules |
| View one's own current and future assignments | `academic.assignment.own.view` | Teacher self-service; no other teacher's records |

Assignment read routes accept either `academic.structure.view` or `academic.assignment.manage`; mutations require `academic.assignment.manage`. Slots are wiring aliases mapped to grants owned by Roles & Permissions. Absent a catalog mapping, every call is denied. No role, permission definition, or administration screen is added.

### Audit behavior

The feature appends to the existing append-only audit boundary in the same transaction as each change. Actions include session created/updated/activated/closed/archived/deleted, class created/updated/inactivated/reactivated/archived, offering added/removed, calendar revision created/discarded/published, working weekdays changed, holiday added/updated/removed, assignment created/ended/cancelled/eligibility-ended/eligibility-cancelled, denied, and rejected. Each event carries actor, action, server time, school context, target type/id, outcome, safe reason code, correlation id, and privacy-minimized before/after snapshots containing codes, names, dates, weekdays, holiday names, statuses, and teacher/offering identifiers. No teacher profile, credential, or unrelated personal data is written.

Published revisions, superseded revisions, and the recorded immutable columns of an assignment are protected by triggers from `UPDATE`/`DELETE`; ordinary feature users cannot alter audit evidence. A denied action still denies when the audit writer is unavailable and raises one privacy-safe alert.

### Compatibility with later academic features

- Every session, class, offering, calendar revision, holiday, and assignment exposes a stable UUID plus stable codes/dates in versioned read contracts.
- `GET /sessions/{id}/working-dates` and the published revision identifier are the working-day boundary later attendance features will consume.
- Offerings and assignments are the stable link between teachers/classes and future timetable, attendance, examination, and marks modules. Those modules add their own tables and reference these identifiers; this feature does not add their concepts.
- Later features may add subjects, sections, rooms, periods, enrollment, and timetable tables. This module will not pre-create those concepts; additive foreign keys and read adapters preserve compatibility without reinterpretation.
- The migration is forward-only and additive. No existing column is repurposed, and no record is destructively rewritten.
- Calendar revisions are immutable after publication, so later academic records can cite the exact revision that was in force.

### Known dependency gaps

- **Teacher account link:** FR-033 requires an authenticated teacher to see only their own assignments. No existing approved specification yet defines a user-to-teacher link. The plan consumes `TeacherDirectoryPort.resolveTeacherAccount`; until an approved boundary supplies the link, the own-assignment route denies access in production with `403 teacher_link_unavailable` for `not_linked` and `ambiguous` links, and `503 teacher_directory_unavailable` when the directory cannot answer. Tests use a deterministic fixture implementation; production has no fixture fallback.
- **Teacher eligibility source:** No Staff and Salary feature specification exists yet. The plan defines the eligibility read model and change payload it requires. Until the directory supplies it, assignment creation fails closed with `teacher_eligibility_unavailable`, and the eligibility reconciliation command has nothing to apply.
- **School time zone:** The settings boundary must supply the school's IANA time zone. Until it does, date-sensitive operations fail closed with `settings_unavailable`; no UTC or browser time zone is substituted.
- **Audit schema:** The plan reuses the existing append-only writer and documents the fields the feature relies on. If the existing writer uses different column names, the adapter maps them; the feature never writes the audit table directly.

## Validation and Test Strategy

| Area | What is proved | Level |
|---|---|---|
| Normalization and uniqueness | Session/class codes reject blank, whitespace-only, case/whitespace variants; inactive and archived codes cannot be reused; concurrent identical creates yield one row | Unit, integration, concurrency |
| Session boundaries | Inclusive overlap blocks shared boundary dates; adjacent sessions accepted; reversed dates rejected; Draft date change blocked when a holiday or assignment would fall outside | Unit, integration, concurrency |
| Session lifecycle | Activation prerequisites, single Active session, code/date locking at activation, close only on/after end, Closed/Archived read-only, unused-Draft deletion only | Unit, integration, authorization |
| Classes and offerings | Class code lock at first offering, name edit until Archived, inactive/archived class cannot be newly offered, used offering cannot be removed while live assignment exists, history preserved | Unit, integration |
| Calendar revisions | Exactly one calendar per session; one Draft and one current Published; copy-forward snapshot; published/superseded immutability; prior revision unaffected by Draft edits | Unit, integration, concurrency |
| Working-day derivation | Session boundary, selected weekday, holiday override, holiday on weekend, one-day/multi-day holiday, count correctness | Unit, property-style boundary fixtures, integration |
| Holidays | Reversed dates, out-of-session dates, exact duplicates, partial overlaps, adjacent ranges, same-revision overlap constraint | Unit, integration, concurrency |
| Assignment rules | Live overlap rejection for same teacher/offering, non-overlapping reassignment, different teachers/classes allowed, in-session bounds, immutable recorded period | Unit, integration, concurrency |
| Assignment lifecycle | Planned/Active/Ended/Cancelled derivation at date boundaries; end only when Active; cancel only when Planned; close leaves no current assignment after session end | Unit, integration |
| Eligibility loss | Planned cancel, Active end, no-op for ended/expired, idempotent replay, reason/audit, new assignment blocked | Unit, integration, fault-injected adapter |
| Authorization | Allow/deny for seven capabilities; cross-context denial; teacher own-only; revocation after screen load; denial leaves no state and reveals no record | Authorization matrix, integration |
| Audit and atomicity | Every mutation/denial/failure produces one correlated event; audit failure rolls back; published revision/assignment triggers block mutation | Audit fault injection, integration |
| Contracts | OpenAPI, Problem Details, audit schema, settings schema, teacher-directory schema; extra fields rejected | Contract |
| Accessibility | Keyboard-only session, class, offering, calendar, publish, assignment, end/cancel, denial, and read-only journeys; focus, names, associated errors, no color-only meaning, supported viewports, 200% text, 400% reflow | Playwright + axe, manual keyboard, manual screen-reader |
| Performance and scale | Command/list/preview/reconciliation budgets; seeded 10 sessions, 200 classes, 2,000 assignments, 500 holidays remain searchable and coherent | Load test with seeded fixtures |
| Usability and comprehension | SC-001 first-attempt completion within 10 minutes; SC-011 correct identification of active session, current revision, holiday effect, and current assignment | Scripted study with representative planners |
| Scope | No timetable, attendance, examination, marks, results, report-card, test-session, subject, section, room, or enrollment surface | Scope review |

### Success-criterion coverage

| Criterion | Primary proof |
|---|---|
| SC-001 | Scripted usability study with 12 representative planners |
| SC-002 | Inclusive-boundary integration and property-style date fixtures |
| SC-003 | Normalization and concurrent identity tests; session-class pair uniqueness |
| SC-004 | Working-date derivation fixtures across boundary/weekday/weekend/holiday cases |
| SC-005 | Holiday validation and exclusion-constraint tests |
| SC-006 | Assignment overlap, reassignment, and allowed multi-teacher/multi-class tests |
| SC-007 | Activation, single-Active, close, read-only, and history-preservation tests |
| SC-008 | Authorization matrix and teacher own-view Playwright journey |
| SC-009 | Audit fault-injection tests for success, rejection, and denial paths |
| SC-010 | Transaction failure and dependency-failure tests |
| SC-011 | Scripted comprehension check with 12 representative users |
| SC-012 | Playwright/axe at documented viewports, 200% text enlargement, 400% reflow, manual keyboard and screen-reader review |
| SC-013 | Scope review against explicit exclusions |
| SC-014 | Seeded scale fixture and list/search coherence checks |

## Project Structure

### Documentation (this feature)

```text
specs/006-academic-structure/
├── plan.md              # This file
├── research.md          # Phase 0 output
├── data-model.md        # Phase 1 output
├── quickstart.md        # Phase 1 output
├── contracts/
│   ├── academic-structure.openapi.yaml
│   ├── audit-event.schema.json
│   ├── settings-read.schema.json
│   └── teacher-directory.schema.json
├── checklists/requirements.md
└── tasks.md             # /speckit.tasks output, not created here
```

### Source code (repository root)

```text
backend/
├── prisma/
│   ├── schema.prisma
│   └── migrations/0006_academic_structure/migration.sql
├── src/
│   ├── academic-structure/
│   │   ├── api/                     # controllers, DTOs, Problem Details, no-store, version guard
│   │   ├── application/             # session, class, offering, calendar, assignment, eligibility use cases
│   │   ├── domain/                  # code normalization, date ranges, lifecycle, working-date, status derivation
│   │   ├── adapters/                # teacher-directory, settings-read, audit write
│   │   ├── persistence/             # Prisma repositories, transactions, constraint mapping
│   │   ├── cli/                     # operational eligibility reconciliation command (idempotent, no queue)
│   │   └── academic-structure.module.ts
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
    └── fixtures/academic-structure/
frontend/
├── src/features/academic-structure/
│   ├── pages/                       # sessions, classes, session detail, calendar editor, assignment list/detail
│   ├── components/                  # lifecycle actions, offering picker, weekday selector, holiday editor, preview, state panels
│   └── hooks/                       # queries, optimistic-version handling, conflict display
└── e2e/
docs/
├── academic-structure.md            # planner procedure, lifecycle, calendar and assignment semantics
└── verification/
    ├── academic-structure-release.md
    ├── academic-structure-traceability.md
    ├── academic-structure-usability.md
    └── academic-structure-scope-audit.md
```

**Structure Decision**: One feature module inside the modular monolith, matching `001-roles-permissions`, `004-new-admission`, and `005-student-portal`. Domain rules stay independent of the three external boundaries through narrow adapters. PostgreSQL is the only store and the only source of overlap/uniqueness truth. No background worker is added; eligibility reconciliation is an idempotent command invoked by the directory owner or operations.

## Complexity and Trade-offs

No constitution violation requires justification. Deliberate choices:

| Decision | Why it is the simplest sufficient option | Rejected alternative |
|---|---|---|
| Exclusion constraints for date overlap | Makes session, holiday, and live-assignment overlap a database fact that survives concurrent writers | Application-only overlap checks (race-prone across API replicas) |
| Partial unique indexes for one Active session and one Draft/Published revision | Enforces the lifecycle cardinality without triggers or polling | Periodic consistency job (stale window, extra infrastructure) |
| Derived working dates and assignment status | No stale materialization, no daily job, and the school-local date is applied once per request | Stored working-day rows or nightly status updater (staleness, drift, scheduler) |
| Revision-owned holiday snapshot | Keeps published history immutable and makes overlap checks revision-local | Shared holidays with change logs (complex history reconstruction) |
| Soft offering removal | Preserves assignment history and avoids invalid foreign keys | Hard delete (would corrupt historical assignments) |
| Immutable assignments with end/cancel | Preserves the recorded period and correction evidence | In-place date edits (destroys history and complicates overlap) |
| Optimistic `version` checks | Prevents silent lost updates without locking screens | Last-writer-wins (silent loss) or long-lived locks (operational friction) |
| No materialized working-date cache | Session calendars are small and derived per request at planning scale | Cache/table (invalidation and staleness risk) |
| No background queue | Nothing in this feature is long-running; eligibility reconciliation is a bounded command | Queue/outbox (new infrastructure with no requirement) |

## Success-Criterion Measurement (SC-001, SC-011)

Neither criterion is provable by functional tests alone, so the plan fixes the method the constitution requires:

- **Participants**: 12 representative authorized planners from at least two existing roles holding `academic.structure.manage` and `academic.calendar.publish`, none involved in building the feature; prepared teacher, class, and session identities.
- **SC-001**: each participant creates a session, adds three prepared classes, selects working weekdays, adds two holidays, publishes the calendar, and assigns one prepared teacher on the first attempt. At least 11 of 12 (90%) complete without facilitator correction within 10 minutes from the first interactive screen.
- **SC-011**: after one review of prepared views, each participant states the active session, the current Published revision, whether a named holiday removes a working day, and whether a named assignment is current. At least 11 of 12 answer all four correctly.
- **Evidence**: protocol, prepared data, timings, per-participant results, and exclusions recorded in `docs/verification/academic-structure-usability.md`.

## Post-Design Constitution Re-check

| Principle | Post-design result | Design evidence |
|---|---|---|
| I. Traceability | PASS | Every route, table, transition, and test maps to ACD-01–ACD-04 and a named FR/SC; no adjacent academic concept is added |
| II. Module ownership | PASS | Ownership table; one-way adapters for teacher directory, settings, audit, authorization; no cross-module tables |
| III. Least privilege | PASS | Seven independent capabilities, deny-by-default, separate teacher own-view, no new role |
| IV. AuthN/AuthZ | PASS | Server-side guard per route; context and target re-resolved; client status/date/eligibility never trusted |
| V. Privacy | PASS | Allowlisted responses, `no-store`, identifier-only audit, no teacher profile, denial reveals no record |
| VI. Immutable auditability | PASS | Transactional audit; trigger-protected published revisions and assignment recorded columns; lifecycle actions replace deletion |
| VII. Validation/duplicates | PASS | Normalized codes, exclusion constraints, partial unique indexes, checks, triggers, concurrency tests |
| VIII. Test-first | PASS | Unit/integration/contract/authorization/concurrency/audit/E2E/scale/usability coverage mapped to FRs and SCs |
| IX. Reliability | PASS | Single transaction per command, fail-closed dependencies, safe failure codes, existing backup/restore covers new tables |
| X. Accessibility/localization | PASS | Keyboard/focus/name/contrast/reflow requirements, documented viewports, externalized strings, school-local dates |

**Result**: all gates pass; planning may proceed to task generation. No unresolved `NEEDS CLARIFICATION` remains.
