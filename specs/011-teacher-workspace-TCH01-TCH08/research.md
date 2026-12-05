# Research: Teacher Workspace Technical Decisions

**Research Date**: 2026-12-05  
**Feature**: Teacher Workspace (TCH-01 through TCH-08)  
**Spec**: specs/011-teacher-workspace-TCH01-TCH08/spec.md

## Resolution of Technical Unknowns

### 1. Access-Resolution Architecture
- **Decision**: Use server-side guard with capability-based authorization, re-resolving identity and class assignment on every protected request. No client-supplied identifiers for scoping.
- **Rationale**: Enforces least-privilege access control (Constitution Principle III) and prevents unauthorized cross-teacher or cross-class data exposure. Matches existing patterns in Student Portal (005-student-portal) and Exams-Marks (008-exams-marks-test-sessions).
- **Alternatives considered**:
  - Client-supplied teacherId/classId in API paths — rejected: violates constitution (Principle IV: client-supplied ownership claims must not be trusted); enables IDOR risks.
  - Server-side memoization across requests — rejected for core reads: could stale-assignments persist if class changes mid-term; short request-scoped memoization only allowed.

### 2. Source-Contract Strategy
- **Decision**: Narrow, versioned JSON-schema contracts for each source module (Academics read port, Staff & Salary read port, School Events read port). Workspace never reads source tables directly; all data flows through adapter layers.
- **Rationale**: Preserves module ownership (Constitution Principle II: A module MUST NOT read or modify another module's private state except through an approved, documented interface). Enables independent evolution of source modules.
- **Alternatives considered**:
  - Direct PostgreSQL queries across modules — rejected: violates module separation; duplicates ownership; breaks constitution traceability.
  - Shared denormalized cache — rejected: introduces stale-data risk; complicates failure isolation; violates principle of distinct empty/unavailable/empty states.

### 3. Write Delegation Pattern
- **Decision**: Delegated writes through source-adapter commands. Attendance/marks submission → Academics adapter; leave submission → Staff & Salary adapter; own attendance marking → Staff & Salary adapter. Workspace never writes to source tables directly.
- **Rationale**: Source modules own their records (Constitution Principle II). Write delegation ensures audit integrity and ownership boundaries are maintained. All writes commit atomically with append-only audit through existing audit writer.
- **Alternatives considered**:
  - Workspace-owned write models with later sync — rejected: would duplicate source records; violates "no source records duplicated" requirement; creates merge complexity.
  - Direct workspace writes to source tables — rejected: violates module ownership; no workspace-owned tables per constitution and storage constraints.

### 4. Per-Section Failure Isolation
- **Decision**: Each workspace section (attendance, marks, leave, events, self-attendance) operates independently. A failure in one section renders only that section `unavailable` with safe retry; other sections remain usable. Home composition never substitutes stale summaries.
- **Rationale**: Constitution Principle IX (Reliability, Recovery, and Observability): operations that change state must be atomic or have tested recovery; errors must not produce silent partial success. Matches Student Portal pattern.
- **Alternatives considered**:
  - Global workspace failure on any source issue — rejected: degrades UX; a temporary Academics unavailability should not block leave submission or event viewing.
  - Fallback to cached stale data — rejected: violates Principle V (Privacy); could present another teacher's data as current; contradicts empty/unavailable distinction.

### 5. Attendance Marking Day Restriction
- **Decision**: Attendance marking (TCH-03, TCH-08) restricted to current school day only. Past and future day marking denied at UI and API layers. Historical corrections require Staff & Salary (STF-03) review.
- **Rationale**: Operational clarity; prevents backdated or future-fabricated attendance; aligns with Staff & Salary attendance policies (STF-03, DEV-02).
- **Alternatives considered**:
  - Allow marking for any day with justification — rejected: complicates API; opens validation edge cases; not aligned with school operational policies.
  - Auto-fill past attendance — rejected: violates Principle VII (Validation); would infer data not sourced from teacher observation.

### 6. Assigned-Class Boundary Enforcement
- **Decision**: AcademicsRead.getTeacherClassAssignment returns assigned class-offering IDs; workspace UI/API denies access to unassigned classes at both read and write layers. Audit event recorded for boundary violations.
- **Rationale**: Constitution Principle III (Least-Privilege Access Control): teachers receive minimum data access required for duties; access denied by default when no explicit permission grants it. Matches TCH-03 and TCH-04 scope.
- **Alternatives considered**:
  - Read-only viewing of unassigned classes — rejected: could imply entitlement; no UI pattern in existing modules; creates ambiguity about "view vs edit" boundaries.
  - Soft permission with warning — rejected: insufficient guard; teachers may attempt operations on unassigned data; audit logging insufficient to prevent violations.

### 7. Salary Privacy Isolation
- **Decision**: StaffSalaryRead.getTeacherPersonalProfile returns signed-in teacher's own record only. No peer salary data in any response. Response allowlists exclude all salary fields except teacher's own.
- **Rationale**: Constitution Principle V (Privacy and Secure Data Handling): salary information classified as private; access, display, export only for authorized purpose. Matches FR-008 and SC-003 requirements.
- **Alternatives considered**:
  - Department-wide salary summaries — rejected: violates privacy; not aligned with TCH-02 scope; could expose identifiable peer data.
  - Peer comparison with anonymized bands — rejected: introduces complexity beyond scope; not required by TCH-02; opens new permission model.

### 8. Event Audience Targeting
- **Decision**: SchoolEventsRead.getTeacherEvents returns published events where teacher is in target audience, within seven-day reminder window. Non-matching events never shown or hinted at.
- **Rationale**: Constitution Principle X (Accessible, Localizable, and Context-Correct Interfaces): seven-day window in school's local time; event audience targeting owned by Events module (EVT-01, EVT-03).
- **Alternatives considered**:
  - All-published events listed — rejected: violates audience scoping; events outside teacher's role/context not relevant; contradicts TCH-07 scope.
  - No seven-day window — rejected: loses practical value; contradicts EVT-03 reminder semantics.

### 9. Audit Event Structure for Workspace Writes
- **Decision**: All write delegations (attendance/marks submission, leave submission, own attendance marking) generate append-only audit events through existing audit writer. Events contain: actor, action, timestamp, affected entity, outcome, and sufficient before/after context. No secrets or excessive private data.
- **Rationale**: Constitution Principle VI (Immutable Auditability and Historical Integrity): sensitive actions MUST create append-only audit event; audit events protected from alteration/deletion.
- **Alternatives considered**:
  - Omit before/after for write delegations — rejected: insufficient for accountability; violates Principle VI; would fail authorization tests per Principle VIII.
  - Separate workspace audit table — rejected: duplicates audit ownership; violates Principle II (module separation); existing audit writer is authoritative.

### 10. Home Summary Composition
- **Decision**: Home `GET /workspace/home` resolves identity/context once, checks each section capability in parallel, composes fee and event summaries from same source values as dedicated sections. Summary never includes hidden/unapproved/unpublished/other-teacher items. Failed summary source shows `unavailable` only for that section; rest of home usable.
- **Rationale**: Constitution Principle IX (Reliability): operations must not produce silent partial success; preserves UX when one source is temporarily unavailable. Matches Student Portal home composition pattern.
- **Alternatives considered**:
  - Aggregate all section data into home — rejected: increases source call count; amplifies failure impact; contradicts per-section isolation principle.
  - Fabricate summary items from last-known data — rejected: violates Principle V (Privacy); could present stale or another teacher's data; contradicts "no stale or fabricated data" requirement.

## Research Summary

All technical unknowns from the Technical Context have been resolved with concrete decisions, rationale grounded in the project constitution, and considered alternatives documented. No unresolved NEEDS CLARIFICATION markers remain in the specification.

**Research Status**: Complete — all decisions recorded in research.md, ready for Phase 1 design (data-model.md, contracts/, quickstart.md).