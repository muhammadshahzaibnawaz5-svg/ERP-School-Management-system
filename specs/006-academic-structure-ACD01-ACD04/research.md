# Research: Academic Structure and Calendar Planning

**Feature**: `006-academic-structure` | **Date**: 2026-12-04 | **Plan**: [plan.md](./plan.md)

All Technical Context unknowns and spec clarifications are resolved here. No item remains `NEEDS CLARIFICATION`.

---

## R1 — Scope boundary and module position

**Decision**: Implement ACD-01 through ACD-04 exactly as specified in one NestJS module (`academic-structure`) inside the established npm-workspaces modular monolith. Consume authentication, authorization, teacher identity/eligibility, settings time zone, and audit as one-way dependencies.

**Rationale**: The requirements name only structure, sessions, classes, calendars, working days, holidays, and teacher-to-class assignment. The constitution forbids introducing subjects, sections, timetable, attendance, examinations, marks, results, report cards, or test sessions. The stack and layout are already fixed by `specs/001-roles-permissions/plan.md` and reused by later plans.

**Alternatives considered**: A separate service (rejected: no need for independent deployment or scaling; adds transactions, operations, and contract overhead); including timetable or attendance foundations (rejected: explicit exclusions and scope authority).

---

## R2 — Sessions do not overlap; only one is Active

**Decision**: Enforce session non-overlap with a PostgreSQL `EXCLUDE USING gist (context_id WITH =, daterange(starts_on, ends_on, '[]') WITH &&)` constraint. Enforce one Active session per context with `UNIQUE (context_id) WHERE status = 'active'`. Activation runs in one transaction after locking the session row and re-checking prerequisites.

**Rationale**: FR-008 and FR-009 are cardinality and overlap rules that must survive concurrent requests across API replicas. A database constraint is deterministic; application checks alone race.

**Alternatives considered**: Application-only overlap checks (rejected: race-prone); a unique year label (rejected: dates, not labels, define overlap); allowing overlaps and selecting an active one later (rejected: FR-008 and the spec's active-context clarity).

---

## R3 — Normalized identity and permanent code uniqueness

**Decision**: Store `code` as entered and `normalized_code` as NFKC, trim, collapse internal whitespace, and case-fold. Enforce `UNIQUE (context_id, normalized_code)` for sessions and classes across all retained rows. Keep an inactive or archived code reserved forever by never deleting used rows.

**Rationale**: FR-007 and FR-012 require normalization and prohibit reuse. Storing the normalized key separately makes the uniqueness rule explicit and indexable.

**Alternatives considered**: Case-insensitive `citext` only (rejected: does not collapse internal whitespace or NFKC variants); application-only normalization (rejected: concurrent writes could create variants).

---

## R4 — Session date changes validate every dependent record

**Decision**: A Draft session's date range may change only when every holiday in any calendar revision and every teacher assignment still lies entirely inside the new inclusive range. The service checks inside the transaction, names all conflicting records, and rejects with `409 dependent_records_outside_session`. A trigger locks the code and date range after activation.

**Rationale**: Spec clarification Q1 and FR-008. This preserves the "no silent clipping" rule while allowing safe extension or correction of a Draft. Activation locking prevents later structural drift.

**Alternatives considered**: Rejecting any date change after the first dependent record (rejected: unnecessarily blocks legitimate extensions and corrections); auto-clipping dependents (rejected: silently rewrites academic history); requiring dependents to be removed first (rejected: forces cancellation of valid records).

---

## R5 — Calendar revisions own complete snapshots

**Decision**: Model a calendar identity per session and revision rows beneath it. Each revision owns its own working-weekday rows and holiday rows. Creating a new revision copies the current Published revision forward; a Draft revision is the only mutable revision. Publishing supersedes the prior current revision; published and superseded revisions are trigger-protected.

**Rationale**: Spec clarification Q2 and FR-016, FR-019, FR-021, FR-024, FR-025. Revision-local snapshots make overlap checks simple and historical calendars exactly reproducible. They resolve the earlier ambiguity where a holiday referenced a calendar but overlap was checked per revision.

**Alternatives considered**: Holidays at calendar level with a revision change log (rejected: reconstructing any historical state requires replaying edits); a mutable shared holiday set (rejected: editing a Draft could alter published history); storing revisions as JSON only (rejected: no per-holiday identity, indexing, or exclusion constraints).

---

## R6 — One Draft and one current Published revision per calendar

**Decision**: `UNIQUE (calendar_id) WHERE status = 'draft'` and `UNIQUE (calendar_id) WHERE status = 'published'`. Earlier publications transition to `superseded`, retaining all content. A Draft may be discarded only before publication.

**Rationale**: FR-024 and FR-025 require a single current revision and preserved history. Enforcing the cardinality in the database prevents concurrent publish or duplicate-draft races.

**Alternatives considered**: Allowing multiple drafts (rejected: ambiguous edit target); allowing multiple current published revisions and selecting by timestamp (rejected: no single authoritative current result).

---

## R7 — Working dates are derived, not stored

**Decision**: Derive working dates from the session range, the revision's weekday rows, and the revision's holiday rows. Expose a preview for a selected revision and a working-dates read for the current Published revision. Do not create a `working_day` or calendar-day table.

**Rationale**: FR-018 and FR-022 define a pure function of immutable revision data. At the planning scale (≤ 10 sessions, one-year ranges), derivation is cheap and cannot become stale. It also guarantees that an unpublished Draft never leaks into operational working-day results.

**Alternatives considered**: Materialized working-day rows (rejected: must be recomputed on every holiday/weekday change, creates stale results); caching the derived result (rejected: invalidation complexity with no measured need).

---

## R8 — Holidays are revision-scoped and non-overlapping within a revision

**Decision**: Store holidays with `revision_id`, name, inclusive start/end, and timestamps. Enforce `EXCLUDE USING gist (revision_id WITH =, daterange(starts_on, ends_on, '[]') WITH &&)`. Enforce the session bound with a trigger that joins the parent session. Holidays on non-working weekdays remain rows and remain visible.

**Rationale**: FR-019–FR-022. An exclusion constraint makes exact and partial overlaps deterministic under concurrency, while the session-bound trigger prevents silent clipping. Keeping weekend holidays visible matches the acceptance scenario.

**Alternatives considered**: Application-only overlap checks (rejected: race-prone); deleting weekend holidays (rejected: FR-022 requires them retained); allowing overlaps and resolving by priority (rejected: no priority rule exists).

---

## R9 — Assignment records are immutable; status is derived

**Decision**: Store teacher, offering, effective start/end, `ended_on`, `cancelled_at`, actor/time, and reason. Do not store a mutable status that can go stale. Derive `Planned`, `Active`, `Ended`, or `Cancelled` from the school-local date and terminal fields. Ending early sets `ended_on` without changing the recorded `effective_to`. Cancelling a future assignment sets `cancelled_at`. No endpoint edits teacher, offering, or effective dates.

**Rationale**: Spec clarification Q3, FR-029 and FR-031. Derivation avoids a daily transition job and prevents a stale "Active" label after the end date. Preserving the recorded period satisfies historical integrity.

**Alternatives considered**: Stored status updated by a nightly job (rejected: stale within the day and adds a scheduler); in-place edits (rejected: destroys history and complicates overlap); replacing the whole row (rejected: loses the correction chain).

---

## R10 — Live assignment overlap uses the effective actual end

**Decision**: Enforce an exclusion constraint over `daterange(effective_from, COALESCE(ended_on, effective_to), '[]')` for rows with `cancelled_at IS NULL`, scoped by context, teacher, and offering. Ending early shrinks the occupied range so a legitimate replacement may start after the early end.

**Rationale**: FR-029 prohibits date sharing only for Planned/Active records. Using the actual end preserves that rule while allowing correction by end/recreate. The EXCLUDE constraint handles concurrent creation.

**Alternatives considered**: Overlap over the originally recorded period even after early end (rejected: blocks a legitimate replacement); application-only checks (rejected: races); per-teacher global overlap (rejected: FR-030 allows one teacher on different classes).

---

## R11 — Eligibility loss is an idempotent application command

**Decision**: Consume a teacher eligibility model with `{teacherId, eligible, effectiveOn, reasonCode}`. Apply changes as: cancel when `effectiveOn <= effective_from`; end with `ended_on = effectiveOn` when the loss falls inside a live range; no-op when the assignment ended earlier or is already terminal. Record `teacher_ineligible` and audit. Expose the command in-process to the teacher directory and provide the operational `npm run academics:reconcile-eligibility` command for missed changes.

**Rationale**: Spec clarification Q5 and FR-032. The rule must be deterministic and replay-safe because eligibility may change outside this module. The command form avoids a queue and keeps the transaction local.

**Alternatives considered**: Blocking the directory's eligibility change (rejected: this module does not own teacher state); automatic cancellation on every read (rejected: reads would write and race); ignoring eligibility after creation (rejected: leaves an ineligible teacher shown as current).

**Known dependency gap**: No Staff and Salary specification exists yet. Until an approved teacher directory supplies eligibility and teacher-account links, production assignment creation fails closed and own-assignment view denies. Tests use fixtures only; there is no production fallback.

---

## R12 — Code and name edit locks

**Decision**: Session code is editable only while Draft and locked at activation; session display name is editable until Closed/Archived. Class code is editable until the first offering references the class; class display name is editable until Archived. Database triggers enforce code and date locks, with service-level validation for friendly errors.

**Rationale**: Spec clarification Q4 and FR-007, FR-010, FR-011, FR-012. Codes are durable references; names are labels. The split preserves reference clarity without freezing harmless corrections too early.

**Alternatives considered**: Immutable codes from creation (rejected: blocks correction of an unused draft); editable codes forever (rejected: historical reports would show shifting identifiers); locking names at activation (rejected: harmless label corrections remain useful).

---

## R13 — Offerings are soft-removed to protect history

**Decision**: An offering for a session/class pair is unique. Removing it sets `removed_at`/`removed_by`; it is blocked while a Planned or Active assignment references it. Ended or cancelled assignments keep a valid reference. Removed offerings appear only in historical views.

**Rationale**: FR-014 requires removal to be blocked by a live assignment but FR-015 and the constitution require historical assignments to retain their target. Hard deletion would break the reference; a soft state satisfies both.

**Alternatives considered**: Hard delete only when unreferenced (rejected: still breaks nothing but creates two removal semantics); disallowing removal entirely (rejected: FR-013/FR-014 require removing unreferenced offerings).

---

## R14 — Unused-Draft deletion is narrow and audited

**Decision**: Permit hard deletion only for a Draft session with no offerings, calendar revisions, holidays, or assignments; a never-published Draft calendar revision of an open calendar; and a holiday inside a Draft revision. Every deletion writes audit evidence. Used sessions, classes, offerings, and assignments are never hard-deleted.

**Rationale**: FR-037 and FR-015. Narrow deletion supports correcting mistakes without creating a soft-delete surface or eroding history. The calendar identity created with the session is removed with the empty Draft session.

**Alternatives considered**: Soft-delete flags on every table (rejected: every query must filter, and unused drafts gain history they should not have); no deletion at all (rejected: FR-037 explicitly permits unused Draft deletion).

---

## R15 — Authorization slots and teacher self-service

**Decision**: Seven capability slots: `academic.structure.view`, `academic.structure.manage`, `academic.calendar.manage`, `academic.calendar.publish`, `academic.assignment.manage`, `academic.lifecycle.manage`, `academic.assignment.own.view`. Administrative reads require the view capability; teacher self-service requires only the own-view capability plus a resolved teacher-account link.

**Rationale**: FR-003–FR-005 and FR-033 require separable least-privilege grants and a distinct own-view path. No new role is defined.

**Alternatives considered**: One `academic.manage` grant (rejected: violates least privilege and FR-003); relying on the general view capability for teachers (rejected: FR-033 limits teachers to their own assignments and context).

---

## R16 — School-local date boundary

**Decision**: Resolve the IANA school time zone through the settings adapter and compute the current local date server-side for activation, close, assignment derivation, and request windows. If the time zone cannot be resolved, fail date-sensitive operations with `503 settings_unavailable`.

**Rationale**: FR-010's activation window, FR-031's date transitions, and FR-034's close rule are school-local calendar rules. UTC or browser time would produce wrong-day decisions near midnight or across time zones. Failing closed is safer than silently choosing a zone.

**Alternatives considered**: Store a time-zone snapshot per record (rejected: stale and not authoritative); use the server's UTC date (rejected: wrong local day); use browser time (rejected: untrusted and not server-authoritative).

---

## R17 — Audit event content and transaction boundary

**Decision**: Reuse the existing append-only audit writer. Append one event per success, rejection, denial, lifecycle action, and eligibility-driven change in the same transaction as the state change. Include actor, action, server time, context, target type/id, outcome, safe reason code, correlation id, and privacy-minimized before/after snapshots. Do not include teacher profiles, credentials, or unrelated personal data.

**Rationale**: FR-038, FR-039, and Constitution VI. A successful state change must not exist without evidence; a denied change must still be accountable. Identifiers and dates are sufficient to investigate without duplicating private data.

**Alternatives considered**: Asynchronous audit writing (rejected: allows success without evidence); feature-local audit table (rejected: splits accountability and bypasses retention); full row snapshots (rejected: unnecessary and increases exposure).

---

## R18 — Compatibility for later academic features

**Decision**: Publish stable UUIDs and versioned read contracts for sessions, classes, offerings, calendar revisions, holidays, and assignments. Expose working dates for the current Published revision. Keep the migration additive and do not add subjects, sections, rooms, periods, attendance, examinations, marks, results, or test sessions. Later modules add their own tables and reference these identifiers.

**Rationale**: The user asked to preserve compatibility without implementing later features. Stable identifiers plus additive schema are the minimum compatibility contract. Pre-creating later concepts would violate scope and module ownership.

**Alternatives considered**: Adding nullable subject/section/room columns now (rejected: speculative and would imply ownership); exposing internal tables to later modules (rejected: violates module boundaries); freezing a monolithic academic schema now (rejected: prevents each later feature from owning its rules).

---

## R19 — Validation and performance approach

**Decision**: Test-first at five levels: unit (normalization, date math, working-date and status derivation), integration with real PostgreSQL (exclusion constraints, partial unique indexes, triggers, transactions, audit atomicity, copy-forward), authorization matrix, contract tests, and Playwright journeys. Add a seeded scale fixture for SC-014 and a scripted study for SC-001/SC-011. Budgets: command p95 ≤ 500 ms, publish ≤ 800 ms, list ≤ 400 ms, preview ≤ 500 ms, reconciliation ≤ 5 s.

**Rationale**: Constitution VIII and IX require evidence at the level that proves each behavior. Overlap, concurrency, immutability, and atomicity cannot be proved by mocks. The budgets are delivery checks sized to the planning scale, not product promises.

**Alternatives considered**: Mock-only persistence tests (rejected: cannot prove constraints or transaction boundaries); E2E-only coverage (rejected: too slow and imprecise for boundary and concurrency rules); no scale fixture (rejected: SC-014 would be unmeasured).

---

## Resolved clarifications

| Clarification | Resolution | Where enforced |
|---|---|---|
| Draft session date changes after dependents exist | Allow only when all holidays and assignments remain inside the new range; reject and name conflicts | FR-008; `dependent_records_outside_session`; R4; integration tests |
| Holiday ownership across revisions | Each revision owns a full copied snapshot; prior revisions immutable | FR-019/FR-024/FR-025; R5; revision copy-forward tests |
| Assignment correction | Cancel or end plus create a new immutable record | FR-031; R9; immutability trigger and tests |
| Code and name edit windows | Session code locks at activation; class code locks at first offering; names until Closed/Archived | FR-007/FR-011; R12; trigger tests |
| Eligibility loss | Cancel Planned, end Active on the loss date, preserve history, block new assignments | FR-032; R11; idempotent reconciliation tests |
