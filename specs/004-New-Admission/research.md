# Research: New Admission

**Feature**: `004-new-admission` | **Date**: 2026-12-03 | **Plan**: [plan.md](./plan.md)

All Technical Context unknowns are resolved here. No item remains `NEEDS CLARIFICATION`.

---

## R1 — Scope boundary

**Decision**: Implement ADM-01 through ADM-06 exactly as specified. Treat the form field inventory, class and department options, class fee values, optional-step definitions, and print styling as approved external configuration.

**Rationale**: The spec fixes the behavior (who may act, what is valid, what is recorded, what prints, what may never change) and defers content to owners. ADM-06 is in `Requirements.md` as of 2026-12-03, so planning it is not an expansion.

**Alternatives considered**: Interpreting "admission" broadly to include decisions, merit, or conversion (rejected: not in `Requirements.md`); defining a default field list here (rejected: would invent product content and diverge from configuration).

---

## R2 — Staff-only submission, no server-side drafts

**Decision**: One authenticated route for staff holding `admission.application.submit`. The unsaved form lives in browser state; the only persisted admission record is a submitted application.

**Rationale**: FR-004 forbids public, applicant-facing, and self-service channels. FR-011 requires a draft to be invisible as an application and free of evidence, and FR-012 only requires a discard warning. Persisting partial applicant personal data that can never be listed or printed adds privacy exposure with no requirement behind it (Constitution V). Keeping drafts client-side also removes a whole class of "stale draft" edge cases.

**Alternatives considered**: Server-persisted drafts with owner-only visibility (rejected: new state, new cleanup policy, new privacy surface); session-cached drafts on the server (rejected: same exposure with weaker guarantees than no storage).

**Trade-off accepted**: a lost browser session loses unsubmitted work. FR-012 mitigates accidental loss, and nothing in ADM-01 promises resumable drafts.

---

## R3 — Exactly-once submission

**Decision**: Require a client `Idempotency-Key` per submission attempt and enforce `UNIQUE (context_id, idempotency_key)` in `admission_application`. Insert the application, its duplicate acknowledgement (if any), and its audit event in one transaction. A repeat key returns the existing application with `200` and `replayed: true`.

**Rationale**: FR-009 demands at most one application for one confirmed intent under double click, refresh, retry, or delayed response. A database constraint is the only mechanism that survives concurrent requests across API replicas; application-level checks alone race.

**Alternatives considered**: Request-body hash as the idempotency basis (rejected: two genuinely different applicants on the same desk could theoretically collide, and a corrected retry would be treated as a new application); in-memory deduplication (rejected: not multi-instance safe).

---

## R4 — Duplicate handling: warn, acknowledge, record

**Decision**: Compare `identity_number_normalized` and the normalized triple (`name`, `date_of_birth`, `contact`). On a match, return `409 duplicate_warning` with a server-computed `matchSetDigest`, a short-lived signed acknowledgement token binding that digest, the caller, and the context. Accept the submission only when the token matches the current match set, and persist the acknowledgement with the application.

**Rationale**: FR-010 requires a warning and explicit acknowledgement, and forbids silent blocking, merging, or overwriting. `Requirements.md` defines no uniqueness rule or override authority, so a hard constraint would invent policy. Binding the token to the match-set digest prevents a client from acknowledging one match set and submitting against another, and prevents skipping the warning entirely.

**Alternatives considered**: A unique index on official identity number (rejected: guards duplicate entry but also blocks legitimate cases the requirements do not address, and produces an unhelpful hard error); client-side duplicate detection (rejected: trivially bypassed); no duplicate handling (rejected: violates FR-010 and Constitution VII).

---

## R5 — Optional steps as one append-only chain

**Decision**: One table `admission_optional_step_record` with `step_kind ∈ {test, interview}`. Each row is either `not_required` or `recorded` with a validated payload and its recording user and time. A `supersede` writes a new current row and stamps the previous with `superseded_at` / `superseded_by_id` plus the correction reason. A partial unique index on `(application_id, step_kind) WHERE superseded_at IS NULL` guarantees one current record per step.

**Rationale**: FR-017–FR-020 need independence, deliberate absence, and preserved correction with a reason. One table keeps the chain rule and its index in one place instead of duplicating logic across two near-identical tables, and the partial index converts a concurrency edge case into a deterministic rejection.

**Alternatives considered**: Two separate tables (rejected: duplicated rules and migration churn); update-in-place on correction (rejected: destroys the prior record, violating FR-020 and Constitution VI); storing steps as JSON on the application (rejected: no per-record actor/time, no chain, no constraint).

---

## R6 — Class, department, and class fee

**Decision**: Read class and department options from the academic configuration adapter as a versioned option set; require exactly one class and require a department only when options exist. Read the class fee from the fee configuration reader and store a snapshot on the application: `class_id`, `department_id`, `class_fee_amount`, `class_fee_currency`, `class_fee_status ∈ {available, unavailable}`. Never accept an amount from the client. A missing or failed fee read records `unavailable`, prints the explicit statement, and does not block submission.

**Rationale**: FR-031–FR-034 and ADM-06. Snapshotting is what makes reprints faithful after a fee change; `unavailable` keeps an unreachable fee configuration from blocking the admission counter, which FR-033 requires.

**Alternatives considered**: Live fee lookup when printing (rejected: reprint would disagree with the submitted record); optional class (rejected: FR-031 requires a class); free-text class or department (rejected: breaks reporting and the approved-option rule); blocking submission when the fee is missing (rejected: FR-033).

---

## R7 — Print representation and delivery

**Decision**: Build a `PrintDocumentModel` server-side (application identity, applicant values as submitted, class, department, fee snapshot or no-fee statement, submitter, submission time, current optional-step outcomes) and render HTML with print CSS through the shared document presentation. Serve it from `GET /admissions/applications/{id}/print-document`; the browser produces paper or PDF. Write one `admission_print_record` with `issued`, `failed`, or `unavailable` and one audit event per attempt.

**Rationale**: FR-022 and FR-023 require an authorized, faithful, repeatable copy and truthful outcomes. HTML plus print CSS reuses the presentation owner and adds no PDF engine or headless Chromium to production.

**Alternatives considered**: Server-generated PDF (rejected for now: new runtime dependency, duplicated layout logic, and ADM-04 does not require a file); client-side rendering from API JSON (rejected: the printed content would be assembled outside the authorized boundary and would drift from the shared presentation).

**Known limitation**: paper output, a cancelled print dialog, and a printer jam are unobservable. The feature evidences issuance and fails loudly when a document cannot be produced. This is recorded in `plan.md` and measured that way in `quickstart.md`; the spec's assumption already states delivery is not tracked.

---

## R8 — Audit content and history

**Decision**: Reuse the existing append-only audit writer. Write one event per submission, replay, rejection, denial, duplicate acknowledgement, optional-step record or supersession, print issuance or failure, and history read, in the same transaction as the change. Payload: actor, action, server time, context, application identity, outcome, safe reason code; plus the duplicate match-set digest on submission and the document digest and presentation version on print. No applicant field values.

**Rationale**: FR-024–FR-027 and Constitution VI. Referencing applicant values through the application keeps audit rows small and avoids spreading private data; a digest proves what was acknowledged or printed without storing the content twice.

**Alternatives considered**: Full before/after applicant snapshots per event (rejected: duplicates private data and was explicitly excluded in the spec clarification); a feature-local audit table (rejected: splits accountability and bypasses retention policy); asynchronous audit writing (rejected: allows success without evidence, which FR-025 forbids).

---

## R9 — Authorization wiring

**Decision**: Six capability slots — `admission.application.submit`, `admission.application.view`, `admission.test.record`, `admission.interview.record`, `admission.application.print`, `admission.history.view` — mapped to grants owned by the existing Roles & Permissions feature. Deny by default; re-check at execution; no new role, permission definition, or administration UI.

**Rationale**: FR-001–FR-003 require separate, least-privilege grants on existing foundations. The specification explicitly excludes role and permission administration.

**Alternatives considered**: A single `admission.manage` grant (rejected: violates least privilege and FR-002); new admission-specific roles (rejected: `Requirements.md` defines none).

---

## R10 — Configuration and option versions

**Decision**: Persist `form_definition_version`, `step_definition_version`, and `print_presentation_version` used at the time of each write. Validate against the version current at the moment of the request; reject with `definition_changed` when the client's loaded version no longer matches and the submitted values fail under the current one.

**Rationale**: FR-006 and the edge case requiring validation against the current definition. Storing the version makes later reproduction and history interpretation possible without re-deriving which rules applied.

**Alternatives considered**: No version tracking (rejected: makes historical interpretation guesswork); locking the definition at form open (rejected: would accept values the current definition rejects).

---

## R11 — Performance and scale targets

**Decision**: Submission p95 ≤ 800 ms; option and fee reads p95 ≤ 200 ms; list p95 ≤ 300 ms; print document p95 ≤ 1.5 s. Size for ≤ 300 applications per working day, ≤ 20,000 per session, ≤ 60 classes.

**Rationale**: Delivery checks that keep a counter interaction responsive without turning into product commitments. Figures come from a single-branch private-school profile and are recorded as planning assumptions.

**Alternatives considered**: No targets (rejected: SC-007's five-minute budget needs a responsive form to be meaningful); high-throughput targets (rejected: no requirement and no evidence of demand).

---

## R12 — Verification approach

**Decision**: Test-first at four levels: unit (validators, fee snapshot, step chain, print model), integration with real PostgreSQL (transactionality, uniqueness, immutability trigger, audit atomicity, adapter failure), authorization matrix (allow and deny for six capabilities), and Playwright journeys (form, duplicate dialog, optional steps, printing, history) plus a scripted study for SC-007/SC-008.

**Rationale**: Constitution VIII requires evidence at the level that proves each acceptance criterion, and the feature has several behaviors (exactly-once, immutability, audit atomicity, concurrency of optional steps) that only a real database proves.

**Alternatives considered**: Mock-only persistence tests (rejected: cannot prove constraints or transaction boundaries); E2E-only coverage (rejected: too slow and imprecise for boundary and concurrency rules).
