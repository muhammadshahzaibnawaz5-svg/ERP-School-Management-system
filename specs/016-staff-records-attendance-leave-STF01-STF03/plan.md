# Implementation Plan: Staff Records, Attendance and Leave

**Branch**: `016-staff-records-attendance-leave` | **Date**: 2026-12-07 | **Spec**: [spec.md](./spec.md)

**Input**: Feature specification from `/specs/016-staff-records-attendance-leave/spec.md`

**Scope gate**: This plan implements only STF-01 and STF-03: staff records and complete field history, employment periods and lifecycle transitions, daily staff attendance, staff leave submission and withdrawal, leave acceptance or rejection, controlled corrections, privacy-scoped history, and append-only audit evidence. It does not implement payroll, salary configuration or calculation, allowances, deductions, payslips, leave balances or accrual, shifts, hours, overtime, device attendance, teacher-specific screens, notifications, or a general organization-management system.

## Summary

Deliver Staff Records, Attendance and Leave inside the established TypeScript/NestJS/Prisma/PostgreSQL/React modular monolith. One `staff-management` module owns stable staff identity, current staff projections, immutable profile versions, staff-number reservations, effective-dated employment periods and supervisor assignment, attendance version chains, leave requests, immutable decision chains, accepted-leave day snapshots, and staff-domain history. The shared authorization and audit modules remain the owners of permission grants and audit persistence; Academics owns the working calendar; Settings owns the school time zone and locale.

The design keeps fast current-state rows separate from immutable history. Every accepted staff-field change creates a full before-and-after version, including protected contact values. Attendance has exactly one current value per staff member and school-local date; manual commands accept only Present or Absent, while Approved Leave is created only by a successful leave acceptance. Leave acceptance locks and validates the request and every affected staff-date, then commits the decision, scheduled-day snapshots, attendance versions, history, and audit as one transaction. Corrections never edit prior evidence: attendance creates a superseding version, and a terminal leave-decision correction creates a separately authorized superseding decision with a mandatory reason and atomically restores or replaces affected attendance.

## Technical Context

**Language/Version**: TypeScript 5.x on Node.js 24 LTS (API); React 19 with TypeScript 5.x (staff web UI)

**Primary Dependencies**: NestJS 11, Prisma 6, PostgreSQL 16, Zod, Pino, React 19, Vite 7, TanStack Query, React Hook Form, Radix UI primitives, i18next, Vitest, Supertest, Testcontainers, Playwright, OpenAPI 3.0.3, and JSON Schema 2020-12. Consumed boundaries: ROL permission catalog and authorization guard, ACD-04 staff working-calendar read model, Settings school time zone/locale/retention, identity principal and organizational scope, Teacher Workspace adapter commands where later enabled, and the shared append-only audit writer.

**Storage**: PostgreSQL 16. Migration `0016_staff_records_attendance_leave` owns staff records, profile versions, staff-number reservations, employment periods and lifecycle transitions, attendance record/version chains, leave requests, decision chains, accepted-leave day snapshots, and idempotency receipts. Full audit events remain in the shared audit store. No payroll, salary, payslip, device, or notification tables are added.

**Testing**: Vitest unit/domain/property tests; Supertest protected HTTP tests; Testcontainers PostgreSQL integration tests for uniqueness, exclusion constraints, append-only enforcement, transaction rollback, and concurrency; OpenAPI and JSON Schema contract tests; authorization/IDOR and confidentiality tests; Playwright end-to-end, responsive, and accessibility tests; performance tests at 10,000 staff and one academic year of attendance; backup/restore and retention evidence.

**Target Platform**: Linux server with managed PostgreSQL 16 and responsive staff web clients on the school's approved desktop and tablet browsers. All date-sensitive behavior uses the authoritative school IANA time zone.

**Project Type**: Web application (REST API plus SPA) in the existing npm-workspaces modular monolith.

**Performance Goals**: Staff create/update/transition, attendance record/correction, and leave submit/decision API p95 at or below 800 ms when dependencies are healthy. At least 95% of authorized staff searches and one-month attendance or leave-history views at the 10,000-staff/one-year fixture become usable within 3 seconds. No list or history operation performs per-row dependency calls; all large collections use bounded server-side pagination.

**Constraints**: Deny by default; actor and scope are server-derived and re-evaluated at commit. All staff fields, including prior contact values, are retained in protected history. Staff numbers remain reserved to one stable identity across history. Lifecycle states are Draft, Active, Inactive, and Ended. Daily attendance values are Present, Absent, and Approved Leave only. Manual recorders cannot set Approved Leave. Attendance correction and terminal leave-decision correction require reasons and append new evidence. Re-employment creates a new non-overlapping employment period. Leave uses one decision stage; self-decision is forbidden. Rejection requires a reason; acceptance note is optional. Calendar/settings/audit failure causes date-sensitive writes to fail closed. Private responses use `Cache-Control: no-store`. No payroll, salary, payslip, leave-balance, time-clock, device, or notification behavior.

**Scale/Scope**: Up to 10,000 staff identities, approximately 2.6 million current attendance dates per 260-day school year, immutable correction history, 500 concurrent staff-management users at peak, and retention according to approved school/legal policy. Search, month views, decision queues, history, and audit reads are indexed and paginated.

**Unknowns**: No unresolved product clarification. RPO/RTO, backup frequency, and exact retention duration remain approved operations-policy release gates rather than values invented by this plan. The older Teacher Workspace leave schema has incompatible fixed leave categories and date rules; its future adapter must be versioned before integration.

## Constitution Check (Pre-Design)

| Principle | Assessment | Evidence and enforcement |
|---|---|---|
| I. Requirements authority and traceability | PASS | All product behavior maps to STF-01 or STF-03 through FR-001–FR-032 and SC-001–SC-014. Payroll, device, notification, and teacher-interface behavior is excluded. |
| II. Module ownership and separation | PASS | Staff Management owns staff/employment/attendance/leave state. ROL owns grants, ACD-04 owns the calendar, Settings owns time context, Audit owns audit persistence, and Teacher Workspace only delegates through contracts. |
| III. Least-privilege access control | PASS | Separate record, sensitive-history, attendance, leave-decision, correction, and audit capabilities are combined with school, department, direct-supervisor, and object scope. No fixed role is introduced. |
| IV. Authentication and authorization enforcement | PASS | Every protected operation resolves the trusted principal, current grants, target scope, and assignment server-side immediately before commit; no client actor, role, supervisor, or status is trusted. |
| V. Privacy and secure data handling | PASS | Current and historical projections are field-allowlisted; prior contact values require a separate sensitive-history capability; attendance recorders never receive leave reasons; logs/audit do not duplicate private values; responses are non-cacheable. |
| VI. Immutable auditability and historical integrity | PASS | Staff/profile/employment, attendance, leave decisions, and accepted-day evidence are append-only or versioned. Corrections supersede rather than overwrite. Domain history and audit remain distinct and correlated. |
| VII. Validation and duplicate prevention | PASS | Staff-number reservations, non-overlapping employment periods, one current attendance result per staff/date, one effective decision, idempotency receipts, optimistic versions, and transactional re-checks prevent duplicates and partial state. |
| VIII. Test-first verification | PASS | Unit, integration, contract, authorization, concurrency, confidentiality, E2E, accessibility, performance, and recovery suites are defined before implementation. |
| IX. Reliability, recovery, and observability | PASS WITH RELEASE GATES | Writes are atomic; dependency failure is explicit; safe logs/metrics identify conflicts and latency; backups cover owned records. Approved RPO/RTO, backup frequency, retention, and restore-drill evidence are required before release. |
| X. Accessible, localizable, context-correct interfaces | PASS | Keyboard, focus, programmatic labels/errors, non-color status, responsive/reflow checks, externalized text, and authoritative school-local dates are part of the validation guide. |

**Pre-design result**: No constitutional violation or exception is required. Operations-policy values and the Teacher Workspace adapter version are dependencies, not permission to invent product behavior.

## Project Structure

### Documentation (this feature)

```text
specs/016-staff-records-attendance-leave/
├── plan.md
├── spec.md
├── research.md
├── data-model.md
├── quickstart.md
├── checklists/
│   └── requirements.md
└── contracts/
    ├── staff-records.openapi.yaml
    ├── staff-work-calendar-read.schema.json
    ├── staff-audit-event.schema.json
    └── staff-permissions.md
```

### Target Source Layout

The repository currently contains specifications only. Implementation follows the modular-monolith layout established by specs 012–015:

```text
apps/
├── api/
│   └── src/
│       ├── modules/
│       │   ├── staff-management/
│       │   │   ├── domain/             # staff lifecycle, periods, attendance/leave state rules
│       │   │   ├── application/        # commands, queries, projections, transaction orchestration
│       │   │   ├── infrastructure/     # Prisma repositories, constraints, ROL/calendar/audit adapters
│       │   │   ├── http/               # controllers, DTOs, guards, Problem Details, presenters
│       │   │   ├── ports/              # identity/scope, ROL, ACD-04, Settings, Audit, teacher adapter
│       │   │   └── contracts/          # generated/validated OpenAPI and JSON Schema types
│       │   ├── identity-access/         # existing authentication/authorization owner
│       │   ├── academics/               # existing ACD-04 calendar owner
│       │   ├── settings/                # existing school time-zone/locale owner
│       │   ├── teacher-workspace/       # delegating adapter only; no Staff table writes
│       │   └── audit/                   # existing append-only audit owner
│       └── shared/
└── web/
    └── src/
        └── features/
            └── staff-management/
                ├── records/
                ├── attendance/
                ├── leave/
                ├── history/
                ├── api/
                ├── hooks/
                └── components/

packages/
└── contracts/
    └── src/
        └── staff-management/

prisma/
└── migrations/
    └── 0016_staff_records_attendance_leave/

tests/
└── staff-management/
    ├── unit/
    ├── integration/
    ├── contract/
    ├── authorization/
    ├── confidentiality/
    ├── concurrency/
    ├── e2e/
    ├── a11y/
    ├── performance/
    └── operations/
```

**Structure decision**: One state-owning `staff-management` module keeps staff, employment, attendance, and leave invariants in one transactional boundary. Payroll remains a separate future owner. ACD-04, ROL, Settings, identity/scope, audit, and Teacher Workspace are accessed only through narrow ports; no private source table is read or written.

## Design Overview

### Ownership and boundaries

| Concern | Owner | Staff Management responsibility |
|---|---|---|
| Staff identity, current personnel fields, staff-number history | Staff Management | Own stable identity, current projection, immutable versions, search, and protected history. |
| Employment periods, status, department/designation, direct supervisor | Staff Management | Own effective-dated periods and assignment needed for STF-01 and clarified supervisor scope; no organization tree. |
| Staff attendance | Staff Management | Own manual Present/Absent records, corrections, and Approved Leave derived from decisions. |
| Leave requests and decisions | Staff Management | Own self-submission, withdrawal, one-stage decisions, decision corrections, day snapshots, and history. |
| Roles, grants, and authorization policy | ROL / Identity Access | Staff declares capabilities and object/scope requirements; no role CRUD. |
| Working days and holidays | Academics ACD-04 | Staff reads the published staff-calendar revision; no calendar copies or edits. |
| School time zone, locale, retention policy | Settings | Staff consumes authoritative values and fails closed when date-sensitive values are unavailable. |
| Teacher-specific submission and self-attendance UI | Teacher Workspace | A future adapter delegates to versioned Staff contracts; no direct Staff persistence. |
| Device attendance | DEV | No port, table, or workflow in this feature. |
| Salary, payroll, and payslips | Future Staff & Salary scope | Entirely excluded from this design and every contract/projection. |
| Security audit persistence | Shared Audit | Staff writes privacy-minimized append-only events in the same transaction boundary. |

### Staff and employment lifecycle

- `StaffRecord` is the stable identity and current projection. Each accepted change increments `recordVersion` and writes an immutable `StaffRecordVersion` containing full before/after values.
- `StaffNumberReservation` permanently binds every normalized current or historical staff number to one StaffRecord, preventing reuse by another identity.
- Draft has no active employment period. Draft → Active creates the first `EmploymentPeriod`. Active → Inactive and Inactive → Active stay in the same period. Active/Inactive → Ended closes the period. Ended → Active is an explicit re-employment action that creates a new non-overlapping period.
- Direct supervisor is optional, effective-dated employment data. It cannot point to the same staff member, must resolve to an eligible in-scope staff identity, and does not create a transitive organization hierarchy.
- A backdated profile or lifecycle operation locks the staff identity and verifies that the resulting employment/state history does not contradict attendance or leave. Contradictory changes return a conflict and write no partial history.

### Attendance workflow

- A manual create accepts only Present or Absent for an Active in-scope staff member on a published scheduled workday that is not in the future.
- `StaffAttendanceRecord` is the stable staff/date identity; immutable `StaffAttendanceVersion` rows hold values and correction history. A unique constraint permits at most one current version per staff/date.
- A correction requires `staff.attendance.correct`, the expected current version, and a non-empty reason. It writes a new version, links the superseded version, appends audit evidence, and commits atomically.
- Approved Leave is never accepted from a manual attendance request. It is created only by leave acceptance and carries the leave request/decision/day reference.
- Staff/date locks are acquired in deterministic date order for leave acceptance and corrections so concurrent writes yield one success and a safe retryable conflict, never last-write-wins.

### Leave workflow and correction

- An Active staff member submits their own request with category code, inclusive dates, and private reason. The server snapshots the school-local submission date and calendar revision. Pending requests may be withdrawn only by the requester.
- An assigned supervisor or staff administrator with `staff.leave.decide` and matching scope may accept or reject in one stage. The requester cannot decide their own request. Rejection requires a reason; approval note is optional.
- Acceptance locks the request and all covered staff/dates, re-checks employment, calendar, overlap, and Present conflicts, then inserts the immutable decision, one `LeaveRequestDay` per scheduled workday, Approved Leave attendance versions, history, and audit in one transaction.
- A later calendar revision does not rewrite the accepted-day snapshot. Current calendar data is used only for new or corrected decisions.
- A decided request is never edited. A separately authorized correction uses `staff.leave.correct`, requires a reason and expected decision version, and appends a new `LeaveDecision` that supersedes the prior effective decision. Accepted → Rejected restores the prior manual attendance version when one existed, or clears the derived current attendance through an append-only clear event; Rejected → Accepted performs the normal atomic acceptance checks. Same-outcome correction may correct only the decision reason/note. The original decision and day snapshot remain historical.
- A Withdrawn request has no decision and cannot be corrected; the requester must submit a new request.

### Permissions and privacy

- Proposed capability keys are defined in `contracts/staff-permissions.md` and mapped by ROL; they are not fixed roles.
- `staff.record.manage` does not imply sensitive history, attendance correction, leave decision, leave correction, or audit access.
- Prior contact values require `staff.history.sensitive.view`; ordinary history may disclose changed field names and permitted non-contact values only.
- Attendance recorders receive staff number/name, active eligibility, date/calendar result, and attendance value only. They never receive contact history or leave-reason text.
- Leave decision-makers receive the request, relevant employment eligibility, dates/calendar, and attendance conflicts only. Requesters receive only their own requests and outcomes.
- Audit reviewers receive privacy-minimized evidence and references, not duplicated contact values or leave text. Every protected history/audit read is itself audited.
- Every private response is field-allowlisted, scope-filtered, non-cacheable, and protected against identifier probing; ordinary logs contain identifiers and safe codes only.

### Concurrency, idempotency, and failure behavior

- State-changing POST commands require `Idempotency-Key`; the same key and same payload returns the original result, while a different payload returns `409 idempotency_conflict`.
- Updates, transitions, withdrawals, corrections, and decisions require `expectedVersion` or `If-Match`. Stale commands return `409 stale_version`.
- Database uniqueness/exclusion constraints enforce staff-number ownership, non-overlapping periods, one current attendance version, one effective decision, and one idempotency result.
- A staff change and its history/audit, an attendance change and its version/audit, and a leave decision with all affected dates/audit commit as single transactions. Audit failure produces `503 audit_unavailable` and preserves the previous state.
- Missing authoritative calendar, time-zone, identity/scope, or authorization data fails closed with a safe `503` and no state change. Protected denials do not reveal whether a target exists.

### Contracts

- `staff-records.openapi.yaml`: protected staff, lifecycle, history, attendance, leave, decision, correction, and audit-read operations with Problem Details, idempotency, version, scope, and `no-store` semantics.
- `staff-work-calendar-read.schema.json`: minimal ACD-04 read contract for published calendar revision, school-local date range, working weekdays, exceptions, and per-date working status.
- `staff-audit-event.schema.json`: privacy-minimized append-only event contract referencing domain history/decision/version records rather than duplicating private values.
- `staff-permissions.md`: capability, scope, projection, and deny-by-default matrix.
- The existing Teacher Workspace leave schema is not imported unchanged because its fixed categories and future-date restriction are not authorized by STF-01/STF-03. A versioned adapter is a later integration task.

### Observability and operations

- Structured logs and metrics include correlation ID, operation, safe actor/target references, outcome/reason code, latency, conflict counts, dependency failures, and audit-write failures. Contact values and leave/rejection text are excluded.
- Alerts cover repeated audit failure, calendar/settings unavailability, elevated authorization denials, constraint/conflict spikes, and p95/search latency budget breaches.
- Encrypted, access-controlled backups cover all Staff-owned tables and protected history. Restore drills must prove current projections, version chains, accepted-day links, and audit references remain consistent.
- RPO/RTO, backup schedule, retention duration, and restoration frequency require approved operations-policy values before release.

## Phase 0 Research (output: research.md)

Research resolves the following decisions without unresolved markers:

- Reuse the established TypeScript/NestJS/Prisma/PostgreSQL/React modular-monolith stack.
- Keep one state-owning Staff Management module; payroll remains a separate excluded owner.
- Use current projections plus immutable domain versions, not generic audit as business history or full event sourcing.
- Reserve historical staff numbers to a single stable identity.
- Model temporary inactivity separately from ended employment and create a new period on re-employment.
- Version attendance, derive Approved Leave only from accepted leave, and serialize staff/date conflicts.
- Snapshot accepted leave days against the calendar revision used at decision time.
- Correct terminal decisions only with a separately authorized superseding decision and mandatory reason.
- Keep complete private domain history separate from privacy-minimized audit evidence.
- Consume ROL, ACD-04, Settings, identity/scope, and Audit through narrow fail-closed contracts.
- Use granular capabilities, server-side object scope, idempotency, optimistic versions, and database constraints.
- Use the established test stack; do not add a search engine, queue, new service, or device port at current scale.

## Phase 1 Design (outputs: data-model.md, contracts/, quickstart.md)

- **Data model**: StaffRecord, StaffNumberReservation, StaffRecordVersion, EmploymentPeriod, StaffLifecycleTransition, StaffAttendanceRecord, StaffAttendanceVersion, LeaveRequest, LeaveDecision, LeaveRequestDay, StaffOperationReceipt, and the shared AuditEvent reference; fields, relationships, constraints, privacy classification, indexes, lifecycle transitions, and correction chains.
- **Contracts**: OpenAPI for current records, lifecycle, history, attendance, leave, decisions/corrections, and audit reads; JSON Schemas for ACD-04 calendar reads and audit writes; capability and privacy matrix.
- **Quickstart**: end-to-end validation for record history, lifecycle/re-employment, supervisor scope, attendance statuses/corrections, leave submission/withdrawal/decisions/corrections, atomic accepted days, calendar revisions, confidentiality, audit rollback, concurrency, performance, accessibility, recovery, and explicit payroll exclusion.

## Post-Design Constitution Check

| Principle | Post-design result | Design evidence |
|---|---|---|
| I. Requirements authority and traceability | PASS | Every owned entity, operation, and scenario maps to STF-01/STF-03 through the spec; adjacent module behavior appears only as a dependency or exclusion. |
| II. Module ownership and separation | PASS | One Staff owner; calendar, grants, settings, audit, teacher UI, devices, and payroll retain separate ownership through explicit boundaries. |
| III. Least privilege | PASS | Permission contract separates current record, sensitive history, attendance record/correction, own leave, decision, decision correction, and audit read with object scope. |
| IV. Authentication and authorization | PASS | OpenAPI requires authenticated principal and server-derived actor/scope; commands re-check authorization at commit; protected denials prevent existence disclosure. |
| V. Privacy | PASS | Full contact history exists only in protected domain versions; field projections, no-store responses, safe audit references, and log exclusions prevent broad duplication or exposure. |
| VI. Audit and historical integrity | PASS | Profile, employment, attendance, leave, correction, and audit evidence is append-only/versioned with explicit supersession; ordinary deletion is absent. |
| VII. Validation and duplicate prevention | PASS | Unique reservations/current versions/effective decisions, non-overlap constraints, expected versions, idempotency, deterministic locks, and no-partial-state tests are defined. |
| VIII. Test-first verification | PASS | Quickstart maps the complete critical journey to unit, integration, contract, authorization, confidentiality, concurrency, E2E, accessibility, performance, and recovery evidence. |
| IX. Reliability, recovery, observability | PASS WITH RELEASE GATES | Atomic commands, fail-closed dependencies, metrics/alerts, encrypted backup, and restore checks are designed; approved RPO/RTO, cadence, retention, and drill evidence remain release gates. |
| X. Accessibility/localization | PASS | OpenAPI errors and UI journeys require accessible field feedback, keyboard/focus/reflow checks, externalized labels, and school-local dates. |

**Post-design result**: Phase 1 introduces no constitutional violation. Planning may proceed to tasks. Release remains blocked until operations-policy values and recovery evidence are approved and any Teacher Workspace adapter uses the versioned Staff contract.

## Dependencies and Release Risks

- **ROL mapping**: Every proposed capability must be registered or mapped in the existing permission catalog. Missing grants deny by default; the feature must not hard-code job titles.
- **Identity and scope**: The trusted principal, school/department scope, staff-account link, and direct-supervisor relationship must resolve unambiguously. Missing or ambiguous identity fails closed.
- **ACD-04 calendar**: The published staff working calendar and revision must be available for attendance and leave decisions. The feature must not copy editable calendar rows or substitute host/browser dates.
- **Settings**: Authoritative IANA time zone, locale, and approved retention policy are required. Missing time zone blocks date-sensitive writes.
- **Audit**: The shared writer must participate in the command transaction or provide equivalent atomic durability. Audit failure blocks the sensitive mutation.
- **Teacher Workspace compatibility**: Its current fixed leave categories/date restriction and three-status view must be versioned before delegation; Staff does not adopt unsupported constraints or expose salary/leave-balance fields.
- **Operations approval**: RPO/RTO, backup frequency, exact retention, and restore-drill schedule require approval and evidence before release.
- **Data volume**: Indexed PostgreSQL is the default. A search engine or cache may be proposed only if the 10,000-staff/one-year performance fixture proves the 3-second outcome cannot be met.
- **Payroll boundary**: Contract and schema reviews must fail if salary, payroll, allowance, deduction, payslip, leave-balance, or payroll-impact fields or operations appear.

## Done When

- [x] Plan workflow executed through Phase 0 and Phase 1 design.
- [x] Constitution gates evaluated before and after design with no unapproved violation.
- [x] All product and design unknowns are resolved.
- [x] `research.md`, `data-model.md`, `contracts/`, and `quickstart.md` generated and cross-checked.
- [x] Extension hooks checked according to the skill workflow.
- [ ] Approved operations-policy values and recovery evidence are required before release, not before task generation.
- [ ] `$speckit-tasks` remains the next workflow and is not executed by this plan.
