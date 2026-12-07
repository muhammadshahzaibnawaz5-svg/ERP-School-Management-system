# Phase 0 Research: Staff Records, Attendance and Leave

**Feature**: `016-staff-records-attendance-leave`  
**Date**: 2026-12-07  
**Sources**: [spec.md](./spec.md), [constitution](../../.specify/memory/constitution.md), established plans and contracts for Roles & Permissions, Academic Structure, Student Attendance, Teacher Workspace, Fees, and Finance.

## 1. Application architecture and stack

**Decision**: Implement the feature in the existing npm-workspaces modular monolith using TypeScript 5.x on Node.js 24 LTS, NestJS 11, Prisma 6, PostgreSQL 16, Zod, Pino, React 19, Vite 7, TanStack Query, React Hook Form, Radix UI, and i18next. Use Vitest, Supertest, Testcontainers, Playwright, OpenAPI 3.0.3, and JSON Schema 2020-12 for verification.

**Rationale**: This is the established stack in the most recent state-owning LMS plans. Staff lifecycle, attendance, leave acceptance, history, and audit require atomic changes across related records; keeping them in the modular monolith allows one transactional boundary without adding deployment or consistency risk.

**Alternatives considered**:

- A separate Staff microservice and database: rejected because it adds distributed transactions and new operations without a current requirement.
- A new queue or background worker: rejected because no in-scope command is long-running; bounded history/search reads and synchronous commands are sufficient.
- A new search engine or shared response cache: rejected until indexed PostgreSQL testing fails the 3-second scale target; private records should not enter a broad cache.

## 2. Module ownership and payroll boundary

**Decision**: Use one `staff-management` module to own staff records, employment periods, direct-supervisor assignment, staff history, attendance, leave requests, decisions, corrections, and domain evidence. Keep salary, payroll, allowances, deductions, payslips, leave balances, devices, and notifications absent.

**Rationale**: STF-01 and STF-03 are transactionally coupled around one staff identity. Payroll belongs to STF-02/STF-04 and must not appear in schemas, routes, permissions, UI projections, or audit payloads. Teacher Workspace remains an integration layer and must delegate rather than write Staff tables.

**Alternatives considered**:

- A combined staff-and-payroll module: rejected as explicit scope expansion.
- Separate staff, attendance, and leave services: rejected because atomic leave-to-attendance updates would become distributed.
- Put the feature inside Teacher Workspace: rejected because that workspace is actor-facing composition, not the STF source of truth.

## 3. Current projections plus immutable domain history

**Decision**: Keep current rows for ordinary reads and append immutable domain versions/events for reconstruction. Use `StaffRecord` plus `StaffRecordVersion`, `EmploymentPeriod` plus lifecycle events, `StaffAttendanceRecord` plus immutable versions, and `LeaveRequest` plus immutable decision chains. Reuse the shared audit writer instead of treating audit as business history.

**Rationale**: STF-01 and the clarification require complete before-and-after history for every staff field, including contact details. Current projections make routine lists fast; immutable versions preserve exact evidence. Audit has different privacy, access, and operational concerns and should reference domain history rather than duplicate sensitive values.

**Alternatives considered**:

- Mutable current rows plus audit JSON only: rejected because business history would depend on a security log and would duplicate privacy responsibilities.
- Full event sourcing: rejected as unnecessary complexity for the stated reconstruction and correction needs.
- Soft deletion only: rejected because it does not preserve field-level and lifecycle history.

## 4. Staff-number uniqueness and stable identity

**Decision**: Normalize every staff number and reserve every current or historical number permanently to one stable StaffRecord through `StaffNumberReservation`. A staff number may be corrected for the same identity but cannot be reassigned to a different identity.

**Rationale**: A current-only unique index would permit reuse after a number change and make historical attendance, leave, and audit references ambiguous. Re-employment must retain the same stable identity and add a new period rather than create an unrelated record.

**Alternatives considered**:

- Unique current staff number only: rejected because historical references could later identify a different person.
- Immutable staff number: rejected because the clarified spec requires history for every field, including staff number corrections.
- New StaffRecord on re-employment: rejected because it fragments history for the same person.

## 5. Employment periods, lifecycle, and supervisor scope

**Decision**: Model Draft, Active, Inactive, and Ended as explicit lifecycle states. Draft → Active creates the first EmploymentPeriod; temporary Active ↔ Inactive changes remain in that period; Active/Inactive → Ended closes it; Ended → Active creates a new non-overlapping period. Store an optional direct supervisor as effective-dated employment data and preserve its history.

**Rationale**: Start/end dates alone cannot express temporary inactivity. A direct-supervisor relationship is required to enforce the clarified attendance-recorder and leave-decision scope, but a full organization tree is not required. Backdated changes must lock the staff identity and validate affected attendance and leave before committing.

**Alternatives considered**:

- Derive lifecycle solely from employment dates: rejected because Inactive would be indistinguishable from Ended.
- Infer supervisor from department or role: rejected because neither proves a reporting relationship.
- Build a transitive organization hierarchy: rejected as scope expansion beyond STF-01/STF-03.

## 6. Attendance versioning and Approved Leave provenance

**Decision**: Use one stable attendance identity per staff member and school-local date with immutable `StaffAttendanceVersion` rows. Manual commands accept only Present or Absent. Approved Leave is server-created only from an effective accepted leave decision and carries its request, decision, and accepted-day references. Every correction requires a reason and supersedes the current version atomically.

**Rationale**: This satisfies the clarified three-status set while preventing attendance recorders from fabricating an approval. A partial unique current-version constraint plus expected-version checks makes concurrent record/correction behavior deterministic and preserves all prior values.

**Alternatives considered**:

- Update attendance in place and rely on audit: rejected because correction history must remain directly readable.
- Separate attendance and correction tables: rejected because one version chain expresses the current value and provenance more consistently.
- Permit manual Approved Leave: rejected because it would bypass the leave decision workflow.

## 7. Leave request, decision, accepted-day snapshot, and correction

**Decision**: Keep LeaveRequest, LeaveDecision, and LeaveRequestDay separate. Acceptance snapshots each scheduled workday and calendar revision used, then writes the decision and all Approved Leave attendance versions atomically. A terminal decision is never edited. A separately authorized correction requires `staff.leave.correct`, expected version, and a mandatory reason; it appends a superseding LeaveDecision and atomically restores, clears, or creates affected attendance versions.

**Rationale**: A date range alone cannot prove which dates were working days when the decision was made. Calendar changes must not rewrite historical accepted leave. FR-018 permits an authorized linked correction but does not justify in-place changes. A superseding decision preserves original evidence and provides deterministic attendance repair.

**Correction rules**:

- Accepted → Rejected: restore the prior manual version for each day when one existed; otherwise append a clear event so there is no current attendance value for that day.
- Rejected → Accepted: run the same employment, calendar, overlap, and Present-conflict checks as an initial acceptance, then create the day snapshots and Approved Leave versions.
- Same outcome: allow only correction of the decision reason or note; attendance remains unchanged.
- Withdrawn: cannot be decision-corrected; the requester submits a new request.

**Alternatives considered**:

- Directly edit a terminal request or decision: rejected because it destroys the original outcome.
- Recalculate accepted days from the current calendar on every read: rejected because calendar revisions would silently rewrite history.
- Require a new unrelated request for every correction: rejected because an accepted-to-rejected correction still needs an explicit link and attendance restoration.

## 8. Concurrency, idempotency, and atomic audit

**Decision**: Require an idempotency key for state-changing POST commands, expected versions for updates/transitions/decisions/corrections, database constraints for uniqueness, and deterministic staff/date locking. Commit the domain change, history/version, and shared audit event as one atomic outcome.

**Rationale**: Repeated requests, concurrent attendance changes, and competing leave decisions must produce one authoritative result. Leave acceptance spans multiple dates and must be all-or-nothing. Audit failure must not allow an unaudited sensitive mutation.

**Alternatives considered**:

- Pre-checks without constraints: rejected as race-prone.
- Last-write-wins: rejected because it silently loses decisions and correction evidence.
- Global attendance locking: rejected because it serializes unrelated staff unnecessarily.
- Asynchronous leave-to-attendance propagation: rejected because it creates the partial-state window prohibited by FR-020.

## 9. Permissions and confidentiality

**Decision**: Use granular ROL-mapped capabilities with object and organizational scope. Separate current-record view/manage, ordinary history, sensitive contact history, attendance view/record/correct, own leave submit/view, leave queue/decision/correction, leave history, and audit read. Apply field allowlists and `Cache-Control: no-store`; audit protected history/audit reads.

**Rationale**: The clarified actors are permission sets, not fixed product roles. Retaining old contact values raises confidentiality risk, so their history needs a distinct permission and projection. Attendance recorders do not need leave reasons; leave decision-makers do not need contact history; audit reviewers need references and safe context rather than duplicate private payloads.

**Alternatives considered**:

- One broad `staff.manage` capability: rejected because it violates least privilege.
- Hard-coded HR, Principal, or Supervisor roles: rejected because ROL owns configurable role composition.
- UI-only masking: rejected because direct API access would bypass it.
- Full contact/leave text in logs or audit: rejected because domain history already preserves authorized evidence.

## 10. Calendar, settings, teacher, and device integrations

**Decision**: Consume ACD-04 through a minimal published staff-calendar read contract and Settings through authoritative time-zone/locale reads. Date-sensitive writes fail closed when either is unavailable. Teacher Workspace may later use a versioned Staff command/read adapter; device integration has no port or placeholder in this feature.

**Rationale**: Staff must not create a second calendar owner or use browser/host time. The older Teacher Workspace leave schema fixes categories and date rules that are not approved by the active STF spec, so it cannot be imported unchanged. DEV-01/DEV-02 are explicitly excluded and speculative interfaces would violate the simplest-design rule.

**Alternatives considered**:

- Copy editable holidays into Staff: rejected because copies drift after calendar revisions.
- Reuse the class-offering calendar contract unchanged: rejected because staff attendance is not class-scoped.
- Adopt the existing teacher leave enum/date restriction: rejected because it would silently broaden or contradict STF-01/STF-03.
- Add a generic device event endpoint now: rejected as unused scope.

## 11. Reliability, observability, and operations

**Decision**: Use structured safe logs/metrics for operation, correlation, actor/target references, status/reason codes, latency, conflicts, dependency failures, and audit failures. Back up owned current and history tables with encryption and access controls; verify restoration of version chains and references. Treat RPO/RTO, backup frequency, exact retention, and restore cadence as release gates requiring approved policy.

**Rationale**: The constitution requires recoverability and observable failures but the product requirements do not authorize invented recovery or retention values. Private contact history and leave text must not enter ordinary diagnostics.

**Alternatives considered**:

- Invent fixed retention or RPO/RTO values in the plan: rejected because those values require product/operations authority.
- Log raw payloads for troubleshooting: rejected because it multiplies private information exposure.
- Allow date-sensitive writes during calendar/settings outage: rejected because future/workday validation would be unreliable.

## 12. Verification strategy

**Decision**: Use failing-first unit/domain tests for state rules; Testcontainers integration tests for constraints, history, locks, atomicity, and rollback; Supertest/OpenAPI/JSON Schema contract tests; permission/IDOR/confidentiality matrices; concurrent command tests; Playwright E2E/accessibility/responsive tests; scale tests at 10,000 staff and one school year; and backup/restore checks.

**Rationale**: The highest risks are unauthorized access, private history leakage, lost updates, partial multi-day acceptance, and irrecoverable history. Each needs evidence at the boundary that can fail independently.

**Alternatives considered**:

- Unit tests only: rejected because database constraints, transactions, authorization, and interface contracts are central to correctness.
- Coverage percentage as the release gate: rejected because behavior-focused evidence is required.

## Research Resolution

All technical-context unknowns are resolved. The following are release dependencies rather than product ambiguities:

- approved RPO/RTO, backup frequency, retention duration, and restore-drill schedule;
- ROL mapping for the declared capabilities;
- published ACD-04 staff-calendar and Settings time-zone availability;
- shared audit atomicity;
- versioned Teacher Workspace compatibility if that adapter is enabled.
