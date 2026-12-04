# Research: Student Portal

**Feature**: `005-student-portal` | **Date**: 2026-12-03 | **Plan**: [plan.md](./plan.md)

All Technical Context unknowns are resolved here. No item remains `NEEDS CLARIFICATION`.

---

## R1 — Architecture and scope boundary

**Decision**: Build one `student-portal` module in the existing NestJS/React modular monolith. It is a read-through composition layer: it owns access resolution, state mapping, home summaries, privacy filtering, and presentation, but no academic, fee, event, or identity records. It adds no tables, migration, cache, queue, or background worker.

**Rationale**: STU-01–STU-04 require a student-facing view of data other modules already own. Copying records into portal tables would duplicate ownership, create staleness, and expand the private-data surface for no requirement. Read-through composition is the smallest design that satisfies the spec and Constitution II.

**Alternatives considered**: A materialized portal schema with refresh jobs (rejected: duplicate ownership, stale data, more retention and security work); a separate portal service with its own database (rejected: new deployment and consistency burden with no current need); direct table reads across modules (rejected: violates module boundaries and bypasses source state rules).

---

## R2 — Student identity mapping

**Decision**: Resolve the student from the authenticated `user_id` and server-resolved `context_id` through a single `IdentityDirectory.resolveStudentAccount` contract. Exactly one active link is required. Zero active links (`not_linked`) or multiple active links (`ambiguous`) deny the whole portal. The link is owned by the existing identity/student-provisioning boundary; the portal never creates, edits, infers, or accepts it from the client.

**Rationale**: The spec requires one account to resolve to exactly one student and forbids caller-supplied identity. Using username, e-mail, name, or admission number would be a guess and could cross-link students. A dedicated contract makes the security boundary explicit and testable.

**Alternatives considered**: Deriving the student from the login username (rejected: names are not unique or immutable and can change); storing the mapping in a portal-owned table (rejected: provisioning would become portal scope and duplicate identity ownership); embedding a student id in a client token (rejected: client-controlled and hard to revoke).

**Known dependency gap**: `001-roles-permissions` and `ROL-01`–`ROL-03` define role creation, permission assignment, and user creation only. They do not supply user-to-role assignment or a student-to-account link. The portal consumes the identity boundary contract and fails closed until an approved boundary supplies both. Development and tests use a fixture implementation; production has no fallback. This is a dependency to close before release, not a reason to invent a mapping inside the portal.

---

## R3 — Source read contracts and state ownership

**Decision**: Every source returns a closed, versioned success model with an explicit state. The Academics contract also carries a required `kind` discriminator because it defines four related models:

- Academics context: `active`, `no_active_session`, `enrollment_ended`, `unresolved`.
- Attendance: `available`, `empty`, `not_yet_available`.
- Marks: `available`, `empty`, `not_yet_available`.
- Results: `published`, `empty`, `not_yet_available`.
- Fees: `available`, `empty`.
- Events: `available`, `empty`.

Transport failure, timeout, non-2xx, or schema-invalid output is mapped by the portal adapter to `unavailable`. The portal never derives approval, publication, audience, overdue status, percentage, grade, or schedule.

**Rationale**: These are source domain decisions. If the portal inferred them, it would duplicate Academics, Fees, and Events rules and could expose unapproved or unpublished values. Explicit states also keep `empty`, `not_yet_available`, and `unavailable` distinct as FR-014, FR-020, FR-030, FR-034, and FR-042 require.

**Alternatives considered**: Raw record lists with `approved` flags for the portal to filter (rejected: unapproved values cross the boundary and filtering logic is duplicated); a single `null` for empty and error (rejected: violates the required state distinction); portal-side audience matching from event audience definitions (rejected: leaks audience rules and duplicates Events ownership).

---

## R4 — Active session and enrollment context

**Decision**: Academics supplies the active session, current enrollment, class/section, and an explicit context state. Every academic section response echoes the active `sessionId`; the portal rejects a mismatch as a contract violation and shows `unavailable`, never prior-session data. `enrollment_ended` denies the portal and triggers session revocation. `no_active_session` and `unresolved` keep the portal shell and fee reminders available but make attendance, marks, results, and enrollment-dependent event reminders unavailable. The portal never guesses a session, class, section, or audience.

**Rationale**: This implements the five clarifications and FR-041/FR-042 directly. A student who has left, graduated, or transferred must lose access, while a temporary context failure must not be misreported as "no records."

**Alternatives considered**: Treating a missing session as empty (rejected: implies no records and contradicts the clarification); falling back to the most recent session (rejected: exposes prior-session data and guesses); denying the entire portal when Academics is unavailable (rejected: fee reminders do not depend on enrollment and the spec requires per-section isolation).

---

## R5 — Failure isolation, timeouts, and no stale fallback

**Decision**: Each portal section reads only its own source. Home resolves identity and context once, calls Fees for its summary only when the fee grant exists, and calls Events in parallel only when the context is active and the event grant exists; a missing grant is `not_granted` without a source call, and a non-active context makes the event summary `unavailable` without an Events call. It does not call the three academic sources. Adapters enforce a 2-second timeout, validate the payload, and map any failure to `unavailable`. There is no automatic retry, shared cache, or stale fallback; the UI offers a safe retry. One failed source never blocks another section.

**Rationale**: The spec requires per-section unavailable states and forbids presenting stale or partial data as current. Read-through without a cache makes stale data structurally impossible. A bounded timeout prevents one slow dependency from consuming the request budget.

**Alternatives considered**: A shared Redis cache (rejected: cross-user privacy risk and invalidation complexity); a circuit breaker (rejected: no current need at this scale and it adds state); retrying every read (rejected: can amplify an outage and delay the truthful unavailable state); a single all-or-nothing dashboard call (rejected: violates failure isolation).

---

## R6 — Privacy and client cache controls

**Decision**: No student identifier appears in any URL or request body. Responses use allowlisted DTOs, `Cache-Control: no-store`, `Pragma: no-cache`, and no ETag. The client uses in-memory TanStack Query without persistence, clears all portal queries on sign-out/401/expiry, and revalidates on `pageshow`. Logs contain correlation id, route, section, outcome, duration, and source name only. Audit events contain identifiers and outcomes, never names, amounts, scores, dates, or event titles.

**Rationale**: The portal is the most privacy-sensitive student surface. Removing identifiers from requests eliminates a class of direct-object attacks; removing caching removes cross-account and back-button leakage. Constitution V and the spec's privacy requirements demand minimization at every layer, including logs and audit.

**Alternatives considered**: Student id in the URL (rejected: IDOR surface and easier to leak in logs/referrers); browser-stored query cache for speed (rejected: next student on the same device could see it); ETag/304 (rejected: private data should not be revalidated from a shared cache); returning source ids for navigation (rejected: unnecessary and expands the attack surface).

---

## R7 — Audit and fail-closed reads

**Decision**: Reuse the existing append-only audit writer. Authentication events remain owned by the authentication boundary and are reused and verified, not duplicated. The portal appends `portal.read` for policy-required successful reads, `portal.access.denied` for denials, and `portal.access.revoked` when ended enrollment triggers revocation. A home read records the overall home `sectionState` plus independent `summaryStates.fees` and `summaryStates.events`; every `portal.read` carries `studentId`. A required successful read returns data only after the audit write succeeds; otherwise it returns `503 audit_unavailable` with no data. A denial still denies if the writer fails and raises a safe alert. Release evidence verifies that the existing audit backup and restore preserves append-only portal events.

**Rationale**: FR-038 and SC-012 require evidence without secrets. Blocking a successful read on audit failure prevents a false success; blocking a denial is unnecessary because the security outcome is already denial.

**Alternatives considered**: Fire-and-forget audit for reads (rejected: can produce unrecorded successful access); writing student values into audit for investigation (rejected: unnecessary privacy exposure); a portal-owned audit table (rejected: splits accountability and violates reuse).

---

## R8 — Home summaries and reminder presentation

**Decision**: Home shows concise fee and event summaries plus section navigation. Fee items keep the order supplied by Fees and are limited to three with a full visible count. Events are ordered by current start time, nearest first; cancellation notices follow upcoming reminders. A summary uses the same source call and state rules as its section, never a separate copy. Summary items link to the dedicated section, not to a hidden record. A summary carries `totalCount` only when `available`; `empty`, `unavailable`, and `not_granted` summaries carry no items and no hidden count. A `not_granted` section and its summary agree in both directions. When the context is `no_active_session` or `unresolved`, academic and event navigation and the event summary are never `available` or `empty`, while fees can still load within the grant.

**Rationale**: The clarification requires a home summary plus dedicated sections. A cap of three keeps the home concise without inventing pagination. Using the same source call and state prevents the summary from disagreeing with the section, which SC-013 checks.

**Alternatives considered**: Full lists on home (rejected: not concise, duplicates the section); a separately cached summary (rejected: staleness and inconsistency); sorting fees in the portal (rejected: Fees owns the item order and due status); putting cancellation notices among upcoming events (rejected: FR-029 requires they not appear as upcoming).

---

## R9 — Time zone, language, and PKR presentation

**Decision**: Use the existing Settings boundary for the school time zone and base locale. Compute the seven-day event window in that time zone, inclusive of the current local day, and pass explicit `from`/`to` instants to Events. Format dates, times, numbers, and PKR using the active locale via `Intl` and externalized strings. The portal computes no monetary arithmetic.

**Rationale**: FR-028 and FR-037 require school-local time and PKR presentation. Computing the window in UTC or the browser's time zone could include or exclude the wrong events. Formatting is presentation, not recalculation. If the school time zone cannot be resolved, event reminders are unavailable rather than guessed; the other sections can still use the approved base locale and PKR convention.

**Alternatives considered**: Browser-local time zone (rejected: students may travel or devices may be misconfigured); fixed PKR string formatting (rejected: bypasses the approved locale convention); source-formatted display strings (rejected: couples presentation to source modules and duplicates localization).

---

## R10 — Contract-first delivery before source modules exist

**Decision**: Define JSON-Schema contracts for all source read models and an OpenAPI contract for the portal API. Implement fixture adapters that satisfy the same contracts for development, automated tests, and the quickstart. Fixture selection requires explicit `PORTAL_SOURCE_MODE=fixture`; `NODE_ENV=test` alone does not enable fixtures. Production startup refuses fixture mode and fails if real adapters are not configured.

**Rationale**: Academics, Fees, Events, and the identity link are not implemented yet. Contract-first adapters let the portal be built and verified without copying source data or inventing a second source of truth. Explicit fixture gating prevents sample data from reaching production.

**Alternatives considered**: Waiting for all source modules (rejected: blocks delivery and hides contract ambiguities); building temporary source tables inside the portal (rejected: violates ownership); a production sample-data mode (rejected: fabricated records and privacy violation).

---

## R11 — Scale, performance, and no pagination

**Decision**: Size for ≤ 5,000 student accounts, ≤ 500 concurrent users, ≤ 300 attendance entries, ≤ 100 marks, ≤ 10 results, ≤ 50 fee items, and ≤ 50 event reminders per student. Return current-session lists without pagination; each section makes one bounded source call. Targets: section p95 ≤ 800 ms, home p95 ≤ 1.2 s, adapter timeout 2 s.

**Rationale**: The feature only shows the active session, so lists are naturally bounded. Pagination would add product behaviour not in the requirements. The targets are delivery checks, not new product scope.

**Alternatives considered**: Pagination for attendance/marks (rejected: not required and complicates the state model); a read cache to hit p95 (rejected: privacy and staleness); one source call per attendance row (rejected: N+1 and latency).

---

## R12 — Testing and evidence

**Decision**: Use unit tests for state mapping, window calculation, privacy filters, and summary limits; contract tests for every source fixture and the OpenAPI, including wrong-session rejection and cross-field failures; integration tests for guard, audit, timeout, malformed payload, partial home, and dynamic source changes while signed in; an authorization matrix for base and five section capabilities; Playwright for sign-in, sections, states, two-account isolation, sign-out/back, keyboard, documented viewports, text enlargement, and axe checks; fault injection for source and audit failures; a manual keyboard and screen-reader review; an executed 12-student usability study for SC-008/SC-009 (not staff proxies); existing audit backup/restore verification; and a scope review for SC-011.

**Rationale**: The constitution requires test-first evidence at unit, integration, contract, authorization, and end-to-end levels. Several criteria (state distinction, privacy, partial failure, context failure) cannot be proved by a single happy-path test.

**Alternatives considered**: Happy-path E2E only (rejected: does not prove denials, privacy, or state distinctions); mocked-only tests (rejected: contract drift would go unnoticed); manual-only verification (rejected: not repeatable or reviewable).

---

## R13 — Dependency and rollout risks

**Decision**: Treat the following as explicit release dependencies: identity student-link and student-role assignment; Academics context/attendance/marks/results read interfaces; Fees dues read interface; Events audience/schedule/lifecycle read interface; Settings time zone/locale; session revocation; audit writer and audit backup/restore. `ROL-01`–`ROL-03` do not satisfy the identity or role-assignment dependency; an approved boundary must supply both. Release only after each dependency supplies its contract. If a runtime source is unavailable, the portal shows its explicit unavailable state; if identity or audit is unavailable, the portal fails closed with no data.

**Rationale**: The portal cannot be safer or more complete than its dependencies. Making the gaps visible prevents a silent fallback to sample data or a guessed identity. Fail-closed behaviour for identity and audit is required by the access and evidence boundaries.

**Alternatives considered**: A portal-owned copy of source data to remove dependencies (rejected: duplicate ownership and staleness); a soft launch with sample data (rejected: fabricated private records); treating missing dependencies as empty (rejected: violates FR-042 and misleads students).

---

## R14 — Responsive and accessible verification

**Decision**: Support CSS viewport widths 320, 360, 768, 1024, 1280, and 1440 px with documented breakpoints at 480, 768, and 1024 px. Verify at 200% text enlargement and 400% reflow (at a 1280 px viewport) with no lost content or required action. Required actions and content must not require horizontal page scrolling; only a data table may scroll inside a labeled, keyboard-reachable region. Meet WCAG 2.2 AA contrast (4.5:1 normal text, 3:1 large text and UI components). Use Playwright and axe automated checks plus a manual keyboard and screen-reader review of every critical journey and state.

**Rationale**: Constitution X requires documented viewport sizes and breakpoints, responsive and text-enlargement testing, adequate contrast, and manual keyboard and screen-reader review. A mobile-only or desktop-only check would miss the failures the constitution explicitly names.

**Alternatives considered**: A single desktop viewport (rejected: does not prove responsive behavior); automated axe alone (rejected: does not prove keyboard or assistive-technology usability); horizontal scrolling for all content (rejected: hides required actions and violates Constitution X).

---

## R15 — Cross-field source validation

**Decision**: Keep JSON Schema for structure, closed objects, enums, bounds, and required fields. Add shared adapter validators for sibling comparisons that JSON Schema cannot express: `score ≤ total`, `totalScore ≤ totalMax` when both are supplied, `activeSession.endsOn ≥ startsOn`, `endsAt ≥ startsAt` when present, `remainingAmount > 0.00`, and the active-session match. A failed check is `contract_invalid` mapped to `unavailable`; the value is never clamped, rounded, or repaired.

**Rationale**: A schema-valid payload can still be logically impossible. Accepting it would present a negative balance, an impossible score, or a reversed schedule as current data. The adapter is the correct boundary because the portal must not change source values.

**Alternatives considered**: Custom JSON Schema `$data` references (rejected: not part of the selected 2020-12 contract toolchain); deriving or clamping values in the portal (rejected: recalculates source data and violates FR-019); trusting source validation alone (rejected: no cross-module evidence and no protection against contract drift).

---

## Resolved unknowns

| Technical Context item | Resolution |
|---|---|
| Identity mapping | R2, `identity-read.schema.json` |
| Active session and enrollment | R4, `academics-read.schema.json` |
| Attendance/marks/results state | R3, `academics-read.schema.json` |
| Active-session response integrity | R4/R12, `academics-read.schema.json` |
| Fee reminder state | R3, `fees-read.schema.json` |
| Event audience, window, lifecycle | R3/R8/R9, `events-read.schema.json` |
| Failure isolation | R5 |
| Privacy and cache | R6 |
| Audit | R7 |
| Presentation and time zone | R9 |
| Source availability before modules exist | R10, R13 |
| Scale/performance | R11 |
| Test evidence | R12 |
| Responsive and accessibility evidence | R14 |
| Cross-field source validation | R15 |

No `NEEDS CLARIFICATION` remains.
