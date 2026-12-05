# Implementation Plan: Teacher Workspace

**Branch**: `011-teacher-workspace-TCH01-TCH08` | **Date**: 2026-12-05 | **Spec**: [spec.md](./spec.md)

**Input**: Feature specification from `/specs/011-teacher-workspace-TCH01-TCH08/spec.md`

**Scope gate**: This plan implements the Teacher Workspace as a role-focused integration layer over approved source modules (Academics ACD, Staff & Salary STF, School Events EVT). It provides authorized read access and write delegation for teacher-assigned classes, personal attendance and marks, and leave submission. The workspace enforces assignment-based authorization and privacy boundaries across source modules, with per-section failure isolation. No source records are duplicated; the workspace composes read models from owner module APIs only.

## Summary

Deliver a teacher-authenticated workspace that provides class performance visibility, personal professional information, and class management functions (attendance, marks, leave, events) while strictly respecting source-module ownership. Teachers access only their assigned classes and their own records. The workspace adds no owned tables or migrations; it composes read models from narrow contracts and delegates writes through authorized adapters. Attendance and marks submitted by teachers route to Academics approval pipelines; leave requests route to Staff & Salary; own attendance marking records to Staff & Salary.

## Technical Context

**Language/Version**: TypeScript 5.x on Node.js 24 LTS (API); React 19 + TypeScript 5.x (Workspace UI).

**Primary Dependencies**: NestJS 11, Prisma 6 (existing audit/identity adapters only; no workspace schema), Zod, Pino, React 19, Vite 7, TanStack Query, React Hook Form (existing sign-in shell only), Radix UI primitives, i18next, Vitest, Supertest, Testcontainers, Playwright, OpenAPI/JSON-Schema validation. Consumed-not-added: existing authentication and session policy, existing role/permission catalog and authorization guard (`teacher.workspace.access`, `teacher.attendance.mark`, `teacher.marks.entry`, `teacher.leave.submit`, `teacher.self.attendance.mark`, `teacher.events.view`), existing Academics read boundary and teacher assignment read model (ACD-03), existing Staff & Salary read and write boundaries (STF-01 to STF-04), existing School Events read boundary (EVT-01, EVT-03), existing Settings presentation/time-zone boundary, existing append-only audit writer.

**Storage**: No workspace-owned tables and no `0011_teacher_workspace` migration. PostgreSQL 16 backs the existing identity, audit, and source modules. The workspace performs no writes except audit events through the existing audit boundary and delegated write operations (attendance/marks submission to Academics, leave submission to Staff & Salary, own attendance marking to Staff & Salary). Source modules retain ownership of their records.

**Testing**: Vitest unit and application tests; Supertest HTTP tests; Testcontainers PostgreSQL for adapter-boundary and session/identity integration; JSON-Schema contract tests for every source fixture; OpenAPI validation for workspace API; Playwright for sign-in, navigation, state, privacy, keyboard, responsive, text-enlargement, and sign-out journeys; fault-injected adapters for timeout, malformed payload, and partial failure; authorization matrix tests across assigned-class and privacy boundary scenarios.

**Target Platform**: Linux container runtime for the API; managed PostgreSQL 16 in deployment; developer machines via Docker Compose. Supported browsers are the school's approved desktop and tablet browsers. The supported CSS viewport widths are 320, 360, 768, 1024, 1280, and 1440 px, with representative heights of 568, 640, 1024, 800, 900, and 900 px respectively. Documented layout breakpoints are 480, 768, and 1024 px. Required content and actions remain available at every supported viewport without horizontal page scrolling; only a data table may scroll inside a labeled, keyboard-reachable region. Text enlargement to 200% and reflow at 400% (at a 1280 px viewport) must preserve all content and actions. The contrast target is WCAG 2.2 AA: at least 4.5:1 for normal text and 3:1 for large text and user-interface components. Automated checks and a manual keyboard and screen-reader review cover every critical state and journey.

**Project Type**: Web application (REST API + SPA) delivered as the npm-workspaces modular monolith established by `specs/001-roles-permissions/plan.md`.

**Performance Goals** (delivery checks, not new product requirements): a section read p95 ≤ 800 ms with healthy sources; home p95 ≤ 1.2 s when all sections are healthy; source adapter timeout 2 s; first workspace view after successful sign-in ≤ 2 s at the target scale. No request performs per-record source calls; each section performs one bounded source read.

**Constraints**:
- No unauthenticated workspace route. Sign-in, session issuance, lockout, expiry, and sign-out remain the existing authentication boundary.
- No client-supplied teacher, class, section, session, or record identifier is accepted. The workspace API has no `{teacherId}` or `{classId}` path or query parameter for scoping reads.
- Only approved attendance, approved marks, and published results are rendered; unapproved or unpublished values must not cross the source contract.
- Salary and personal financial information is strictly isolated to the signed-in teacher; no peer salary exposure.
- Attendance marking (TCH-03, TCH-08) is restricted to the current school day; marking for past or future dates is denied at UI and API layers.
- Assigned-class boundaries: teachers may only access data for classes assigned by Academics (ACD-03). Unassigned class/subject access is denied at UI and API layers with audit logging.
- Leave requests (TCH-05) route to Staff & Salary (STF-03) accept/reject workflow; the workspace displays current status only.
- Event information (TCH-07) displays only published events where the teacher is in the target audience (EVT-01, EVT-03).
- The workspace never fabricates or implies source data; empty, not-yet-available, and unavailable states are distinct.
- All write operations (attendance marking, mark entry, leave submission, self-attendance) generate secure, append-only audit logs through the existing audit writer.

**Scale/Scope**: Planning assumption for one school branch: ≤ 5,000 teacher accounts, ≤ 300 concurrent workspace users at peak, ≤ 150 assigned classes per branch, ≤ 50 students per class, ≤ 100 marks per assessment, ≤ 20 leave requests per session, and ≤ 50 event reminders in a window. These figures size fixtures and timeouts; they add no product scope and no pagination requirement.

## Constitution Check

*GATE: evaluated before Phase 0 research and re-evaluated after Phase 1 design.*

| Principle | Pre-research gate | Evidence / planned enforcement |
|---|---|---|
| I. Requirements authority and traceability | PASS | Behavior maps only to TCH-01 through TCH-08. Every section and state cites an FR; all academic, salary, attendance, mark, leave, and event content remains a source dependency. No source records are duplicated. |
| II. Module ownership and separation | PASS | `teacher-workspace` owns composition, access-resolution rules, presentation states, and privacy filters only. Identity owns the account link; Academics owns enrollment, attendance, marks, results, class assignments; Staff & Salary owns salary, leave, attendance logs, and payroll; Events owns audience and lifecycle; Audit owns event persistence. No source tables are read directly. |
| III. Least-privilege access control | PASS | One base workspace capability plus separately assignable section capabilities (`teacher.attendance.mark`, `teacher.marks.entry`, `teacher.leave.submit`, `teacher.self.attendance.mark`, `teacher.events.view`), deny-by-default. No new role and no broadened permission. Teachers access only assigned classes and their own records. |
| IV. Authentication and authorization enforcement | PASS | Existing authenticated principal on every route; server-side guard re-checks identity, class assignment, and capability on every read. No client identity or record identifier is trusted. |
| V. Privacy and secure data handling | PASS | Closed source contracts, response allowlists, no IDs in URLs, no shared cache, `no-store`, privacy-minimized logs and audit. Other teachers' salary data never enters the response model. Assigned-class boundaries enforced. |
| VI. Immutable auditability | PASS | Existing append-only audit writer for denials, write delegations, and policy-required reads. No workspace update/delete path exists for source records. Audit failure cannot create a false successful security event. |
| VII. Validation and duplicate prevention | PASS | Every source payload is validated against a closed JSON schema; malformed or unexpected fields yield unavailable, never partial rendering. No new mutable entity is introduced that duplicates source state. |
| VIII. Test-first verification | PASS | Unit tests for state mapping and window calculation; contract tests for all source models; integration for partial failure and audit; authorization matrix; Playwright journeys; accessibility and usability evidence. |
| IX. Reliability, recovery, observability | PASS | Per-section timeouts and isolation; no stale fallback; truthful unavailable states; correlated structured logs and metrics; existing backup/restore covers the only written data (audit). |
| X. Accessible, localizable interfaces | PASS | Keyboard-operable sections and states, focus management, programmatic names, non-color cues, WCAG 2.2 AA contrast, documented viewports/breakpoints, 200% text enlargement and 400% reflow, automated checks plus manual keyboard/screen-reader review, externalized strings, PKR and school time-zone presentation. |

No gate fails. No exception is required and no requirements amendment is needed.

## Design Overview

### Component Ownership

| Component | Accountable owner | Owns | Explicitly does not own |
|---|---|---|---|
| `teacher-workspace` domain | Teacher Workspace lead (Backend) | Access-resolution rules, section state mapping, assigned-class boundary enforcement, privacy filtering, summary composition, write delegation to source adapters | Student identity, enrollment, attendance, marks, results, salary, events, settings, credentials |
| `teacher-workspace` application | Teacher Workspace lead (Backend) | Home, attendance, marks, leave, events use cases; independent section authorization | Source domain rules, approval workflows |
| `teacher-workspace` API | Teacher Workspace lead (Backend) | Read-only routes, response DTOs, Problem Details, `no-store` headers | Authentication endpoints, record identifiers |
| `teacher-workspace` UI | Teacher Workspace lead (Frontend) | Landing shell, home, section pages, state panels, reminder cards, cache clearing on sign-out | Credential verification, source data |
| existing `identity`/`auth` | Identity and access owner | Principal, account lifecycle, session, lockout, teacher role and permissions, account-to-teacher link | Teacher academic or salary data |
| existing `authorization` | Identity and access owner | Capability decisions for the current school context | Capability definitions inside source modules |
| existing `academics-read` port | Academics owner | Active session, current enrollment, approved attendance and percentage, approved marks, published results, class assignments | Portal presentation or state labels |
| existing `staff-salary-read` port | Staff & Salary owner | Teacher salary details, leave balances, leave history, arrival/departure logs | Portal presentation or state labels |
| existing `events-read` port | School Events owner | Published audience-matched events, current schedule, lifecycle, cancellation state | Portal presentation or state labels |
| existing `audit` | Security and audit owner | Append-only event persistence and retention | Portal decisions |

### Access-Resolution Path

1. The existing authentication boundary establishes the session and principal. Missing, expired, revoked, or disabled sessions return `401` with no workspace data.
2. The guard requires the existing teacher role and the base capability `teacher.workspace.access`. A non-teacher account is denied with `403` and no data.
3. `IdentityDirectory.resolveTeacherAccount(userId, contextId)` returns exactly one active link: `linked`, `not_linked`, or `ambiguous`. Zero active links or multiple active links deny the whole workspace with `403`. The workspace never guesses a teacher from username, e-mail, name, or a client value.
4. `AcademicsRead.getTeacherClassAssignment(contextId, teacherId)` returns `active`, `no_active_session`, `unresolved`, or the list of assigned class-offering IDs. `no_active_session` and `unresolved` keep the workspace shell available but make academic sections and enrollment-dependent event reminders unavailable.
5. `StaffSalaryRead.getTeacherPersonalProfile(contextId, teacherId)` returns salary details, leave balances, and arrival/departure logs for the signed-in teacher only. No peer data is included.
6. `SchoolEventsRead.getTeacherEvents(contextId, teacherId)` returns published events where the teacher is in the target audience, within the seven-day reminder window.
7. Each section requires its own capability: `teacher.attendance.mark`, `teacher.marks.entry`, `teacher.leave.submit`, `teacher.self.attendance.mark`, or `teacher.events.view`. A missing grant is denied at the section boundary and shown as `not_granted` on home. A visible link or earlier success never substitutes for a current grant.
8. All source calls receive the server-derived `contextId`, `teacherId`, and (where applicable) `sessionId`. No source call receives a client-supplied identifier.

### Teacher Identity Mapping

The canonical mapping is a single active link from an immutable user identifier to one teacher identifier in the active school context. It is owned by the existing identity boundary and consumed through the workspace API. Cardinality is exactly one active link; zero (`not_linked`) or more than one (`ambiguous`) fails closed. Lifecycle: a disabled account is rejected by authentication; an ended enrollment is rejected by the Academics context check. Neither condition deletes retained records. Freshness: re-resolved on every protected request. A short request-scoped memoization is allowed; no cross-request cache. Provisioning: remains with existing user administration. The workspace adds no account, role, password, recovery, or linking screen.

### Source Read Models and State Ownership

Every source supplies a closed, versioned success model. The workspace composes read models from source adapters and maps source states to presentation states. The workspace never recalculates, infers, or modifies source data.

| Source | Success States | What the source decides | What the workspace must never do |
|---|---|---|---|
| Academics context | `active`, `no_active_session`, `unresolved` | Active academic session, current enrollment, class assignments, approved attendance and percentage, approved marks, published results | Guess a session, class, or section; include unapproved entries; recalculate percentages |
| Attendance (class-wise) | `available`, `empty`, `not_yet_available` | Approval, entries, percentage for assigned classes | Include unapproved entries; recalculate percentage; include another class's attendance |
| Marks (test/exam) | `available`, `empty`, `not_yet_available` | Approval, subject, assessment, score, total, grade for assigned subjects/classes | Show unapproved values; estimate; zero-fill; rank across students |
| Leave requests | `pending`, `accepted`, `rejected` | Accept/reject decision by Staff & Salary (STF-03) | Approve or reject leave directly; compute status independently |
| Self-attendance | `present`, `absent` | Arrival/departure timestamp recording by Staff & Salary (STF-03) | Edit or delete marked timestamps independently; infer status |
| Events | `available`, `empty` | Published audience match, current schedule, lifecycle, cancellation | Compute audience; include completed events as upcoming; add registration or cost |

JSON schemas forbid additional properties. An unexpected field is a contract violation, not something to ignore, because ignoring it could silently accept data the workspace must not expose. Contract violations are logged without payload content and produce `unavailable`.

**Cross-field validation**: JSON Schema validates structure, enums, bounds, and closed objects, but it cannot compare sibling numeric or temporal values. Each adapter therefore runs explicit cross-field validators after schema validation: `score <= total` for marks and result subjects, `activeSession.endsOn >= startsOn`, fee `remainingAmount > 0.00`, and the active-session match for attendance, marks, and results. A failed cross-field check is a contract violation mapped to `unavailable` with `reason: contract_invalid`; it is never rounded, clamped, or repaired.

### Context and Section State Rules

| Context state | Attendance / marks / leave / self-attendance | Events | Home |
|---|---|---|---|
| `active` | Request the source; render its `available`, `empty`, or `not_yet_available` state | Request Events with the seven-day window and enrollment scope | Loaded identity, context, per-section summaries |
| `no_active_session` | `unavailable` with reason `no_active_session`; do not call Academics academic reads | `unavailable` with reason `no_active_session`; do not guess audience | Fee and event summaries available when granted |
| `unresolved` | `unavailable` with reason `enrollment_unresolved`; do not call academic reads | `unavailable` with reason `enrollment_unresolved`; do not guess audience | Fee and event summaries available when granted |
| identity `not_linked` / `ambiguous` | `denied` for the whole workspace | `denied` | `403`, no data |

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

### Home Composition

`GET /workspace/home` is the only aggregate read. It resolves identity and context once, checks each section capability, calls Fees (Staff & Salary) for its summary only when the teacher grant exists, and calls Events in parallel only when the context is active and the event grant exists; a missing grant is `not_granted` without a source call, and a non-active context makes the event summary `unavailable` without an Events call. It does not call attendance, marks, or results: their navigation is available whenever the context is active and the grant exists. This avoids three unnecessary source calls on every home load.

- Fee summary: up to three items in the order supplied by Staff & Salary, with the full visible count. Each item uses the same fields and state rules as the fee section.
- Event summary: up to three nearest reminders, ordered by current start time, with cancellation notices after upcoming reminders; the full visible count is included.
- A summary never includes a hidden, unapproved, unpublished, untargeted, or other-teacher item.
- If a summary source fails, only that summary shows `unavailable`; the other sections and the rest of home remain usable. No stale summary is substituted.
- A section with no grant shows `not_granted` and no summary content. A summary in `empty`, `unavailable`, or `not_granted` carries no item array and no `totalCount`, so a hidden or unknown count is never disclosed.

## Execution Phases

### Phase 0: Outline & Research

1. **Extract unknowns from Technical Context** above:
   - For each NEEDS CLARIFICATION → research task
   - For each dependency → best practices task
   - For each integration → patterns task

2. **Generate and dispatch research agents**:

   ```text
   For each unknown in Technical Context:
     Task: "Research {unknown} for Teacher Workspace context"
   For each technology choice:
     Task: "Find best practices for {tech} in teacher workspace domain"
   ```

3. **Consolidate findings** in `research.md` using format:
   - Decision: [what was chosen]
   - Rationale: [why chosen]
   - Alternatives considered: [what else evaluated]

**Output**: research.md with all NEEDS CLARIFICATION resolved

### Phase 1: Design & Contracts

**Prerequisites:** `research.md` complete

1. **Extract entities from feature spec** → `data-model.md`:
   - Entity name, fields, relationships
   - Validation rules from requirements
   - State transitions if applicable

2. **Define interface contracts** (if project has external interfaces) → `/contracts/`:
   - Identify what interfaces the project exposes to users or other systems
   - Document the contract format appropriate for the project type
   - Examples: public APIs for libraries, command schemas for CLI tools, endpoints for web services, grammars for parsers, UI contracts for applications
   - Skip if project is purely internal (build scripts, one-off tools, etc.)

3. **Create quickstart validation guide** → `quickstart.md`:
   - Document runnable validation scenarios that prove the feature works end-to-end
   - Include prerequisites, setup commands, test/run commands, and expected outcomes
   - Use links or references to contracts and data model details instead of duplicating them
   - Do not include full implementation code, model/service/controller bodies, migrations, or complete test suites
   - Keep this artifact as a validation/run guide; implementation details belong in `tasks.md` and the implementation phase

**Output**: data-model.md, /contracts/*, quickstart.md

## Key rules

- Use absolute paths for filesystem operations; use project-relative paths for references in documentation
- ERROR on gate failures or unresolved clarifications

## Done When

- [ ] Plan workflow executed and design artifacts generated
- [ ] Extension hooks dispatched or skipped according to the rules in Mandatory Post-Execution Hooks above
- [ ] Completion reported to user with branch, plan path, and generated artifacts