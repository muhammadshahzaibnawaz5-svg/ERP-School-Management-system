# Implementation Plan: New Admission

**Branch**: `004-new-admission` | **Date**: 2026-12-03 | **Spec**: [spec.md](./spec.md)

**Input**: Feature specification from `/specs/004-new-admission/spec.md`

**Scope gate**: This plan implements ADM-01 (applications submission), ADM-02 (admission test, optional), ADM-03 (interview, optional), ADM-04 (Print Application), ADM-05 (record user and time), and ADM-06 (class and department selection with the class fee shown and printed). ADM-06 is in the approved spec and in `Requirements.md` as of 2026-12-03; nothing else is planned. Public or guardian submission, document upload, payments, fee calculation or assignment, merit lists, decisions, admission numbering, student conversion, notification, bulk import, reports, and audit administration remain out of scope and are not planned here.

## Summary

Deliver a staff-only admission desk: an authorized officer captures an application on the internal form, selects the applicant's class and department, sees the read-only class fee configured for that class, and submits once. The submission records the application, the applicant values under the approved form definition, the selected class and department, the class fee as displayed, and the responsible user and authoritative time, together with an append-only audit event. Authorized staff may later record or supersede an optional admission test or interview, and may print a submitted application — with class, department, fee, submitter, and submission time — as many times as needed, each print evidenced.

**Technical approach**: One NestJS module (`admission`) inside the existing modular monolith, with PostgreSQL 16 as the store. Submission is a single transaction that validates against a versioned form definition read from an approved configuration adapter, performs a normalized duplicate lookup and records the submitter's explicit acknowledgement, inserts the application with its fee snapshot and evidence, and appends the audit event — with a unique `(context_id, idempotency_key)` constraint making retries collapse to one application. Drafts are never persisted server-side; the unsaved form is client state only. Optional steps use one append-only table with a supersession chain and a partial unique index for the current record per step. Printing renders a server-built print model through the shared document presentation with print CSS; the browser produces the paper or PDF, and the feature records issuance, not delivery.

## Technical Context

**Language/Version**: TypeScript 5.x on Node.js 24 LTS (API); React 19 + TypeScript 5.x (Admissions UI).

**Primary Dependencies**: NestJS 11, Prisma 6, PostgreSQL 16, Zod, Pino, React 19, Vite 7, TanStack Query, React Hook Form, Radix UI primitives, i18next, Vitest, Supertest, Testcontainers, Playwright, OpenAPI validation. Consumed-not-added: existing identity/authorization policy and catalog, existing append-only audit writer, academic configuration adapter (classes, departments), fee configuration reader (class fee), shared document presentation with school branding.

**Storage**: PostgreSQL 16 (`lms_app`), schema for `admission_*` tables plus reuse of the existing `audit_event` table. No new database, queue, cache, search engine, file store, or PDF engine is introduced. Applicant documents are out of scope, so no file storage is touched.

**Testing**: Vitest unit and application tests; Testcontainers PostgreSQL for integration, concurrency, authorization, and audit atomicity; Supertest for HTTP contracts; JSON-schema validation for the print model, audit event, and consumed configuration; Playwright for keyboard, focus, duplicate-warning, print, and history journeys; a scripted usability study for SC-007/SC-008.

**Target Platform**: Linux container runtime for the API; managed PostgreSQL 16 in deployment; developer machines via Docker Compose. Desktop browser at the admission counter is the supported working environment.

**Project Type**: Web application (REST API + SPA) delivered as the npm-workspaces modular monolith established by `specs/001-roles-permissions/plan.md`.

**Performance Goals** (delivery checks, not new product requirements): submission p95 ≤ 800 ms including duplicate lookup and audit write; class/department option and class-fee read p95 ≤ 200 ms; application list p95 ≤ 300 ms; print document generation p95 ≤ 1.5 s.

**Constraints**:
- No unauthenticated route, public link, or guardian-facing endpoint for admission.
- Client-supplied role, permission, submitter identity, submission time, class fee, or application state is never trusted.
- All applicant personal data is private: no applicant values in logs, metrics, error messages, or audit payloads beyond what is required.
- A submitted application's content and evidence are immutable; the API exposes no update or delete path for them.
- Class fee is read-only reference data from the fee configuration owner; this feature creates no fee record, bill, or payment.
- Printing must not mutate any record; only a print record row is appended.

**Scale/Scope**: Planning assumption for one school branch: ≤ 300 applications per working day, ≤ 20,000 applications per academic session, ≤ 400 users, ≤ 60 classes, ≤ 5 departments. These figures size fixtures and indexes; they add no product scope.

## Constitution Check

*GATE: evaluated before Phase 0 research and re-evaluated after Phase 1 design.*

| Principle | Pre-research gate | Evidence / planned enforcement |
|---|---|---|
| I. Requirements authority and traceability | PASS | Behavior maps to ADM-01–ADM-06 only; every task will cite an FR or a named constitutional safeguard; configuration, print presentation, and fee data stay dependencies. |
| II. Module ownership and separation | PASS | `admission` owns applications, optional steps, print records, and submission evidence; academics owns class/department options; fees owns class fee values; audit owns event persistence; authorization owns grants. Dependency direction is one-way (admission → read adapters, audit, authorization). |
| III. Least-privilege access control | PASS | Six separately assignable capability slots on existing roles, deny-by-default, no new role or permission definition. |
| IV. Authentication and authorization enforcement | PASS | Existing authenticated principal; server-side guard on every route; execution-time re-check of capability and school context; no trust in client claims. |
| V. Privacy and secure data handling | PASS | Applicant values only in the application row and its print document; no drafts stored server-side; response minimization; no applicant data in audit payloads or logs; no file storage. |
| VI. Immutable auditability | PASS | Append-only audit event per submission, optional-step record/supersession, print issuance, denial, rejection, and failure; evidence written in the same transaction as the state it proves; no update/delete path. |
| VII. Validation and duplicate prevention | PASS | Zod boundary schemas plus database checks; versioned form definition validated server-side; normalized duplicate lookup with explicit acknowledgement; unique idempotency key; concurrency tests. |
| VIII. Test-first verification | PASS | Unit tests for validators, fee snapshot, and print model; integration for exactly-once submission, duplicate acknowledgement, supersession, print; authorization matrix; contract tests; Playwright journeys. |
| IX. Reliability, recovery, observability | PASS | Transactional submission; audit failure prevents false success; safe failure codes with correlation ids; structured logs; existing backup/restore cover these tables. |
| X. Accessible, localizable interfaces | PASS | Keyboard-operable form, duplicate dialog, optional-step controls, print action, history; associated errors; non-color cues; externalized strings; existing date/time and PKR presentation. |

No gate fails, so no exception is required and `Requirements.md` needs no further amendment.

## Design Overview

### Component ownership

| Component | Accountable owner | Owns | Explicitly does not own |
|---|---|---|---|
| `admission` domain | Admissions module lead (Backend) | Submission rules, duplicate criteria, fee snapshot semantics, optional-step chain, print model assembly | Form field inventory, class/department values, fee amounts, print styling |
| `admission` application | Admissions module lead (Backend) | Use cases: submit, list/get, record optional step, supersede, authorize print, read history | Authorization decisions, audit storage |
| `admission` API | Admissions module lead (Backend) | Routes, DTOs, Problem Details mapping, idempotency handling | Business rules |
| `admission` UI | Admissions module lead (Frontend) | Form, duplicate warning, optional-step panel, print view, history view | Fee configuration, academic structure |
| `academic-config` adapter | Academics owner | Read-only class and department options for the active session, with a version | Creating or editing classes/departments |
| `class-fee` reader | Fees owner | Read-only amount and currency for a class in the active session | Fee calculation, assignment, discount, billing |
| `document presentation` | Documents owner | Branding and print layout used by the print model renderer | Application content |
| existing `audit` | Security and audit owner | Append-only event persistence, restricted reading | Retention configuration, deletion |
| existing `authorization` | Identity and access owner | Capability grants for the current school context | Capability definitions added here |
| existing `identity` | Identity owner | Authenticated principal | Account lifecycle |

### Submission path

1. UI keeps the form in client state; nothing is written until submit (FR-011). Leaving with unsaved values triggers the discard warning (FR-012).
2. `POST /api/v1/admissions/applications` receives the values, the selected class/department, the client `Idempotency-Key`, and — when the duplicate prompt was shown — the server-issued acknowledgement token. The server also computes a canonical `request_fingerprint` (definition version, class, department, normalized applicant values) so a replay is distinguishable from a conflicting reuse of the same key.
3. Guard resolves the principal, the active school context, and `admission.application.submit`.
4. The application service loads the current form definition version and the class/department options version, validates every field server-side (FR-006), and rejects with field-level errors that carry no other applicant data (FR-007).
5. The class fee is read from the fee configuration adapter. A missing amount, missing class, or adapter failure yields `feeStatus: unavailable` and the submission proceeds (FR-033); a read amount is attached as a snapshot (FR-032, FR-034).
6. Duplicate lookup runs on the normalized columns inside the same transaction. Matches return `409 duplicate_warning` with a server-computed `matchSetDigest` and a short-lived acknowledgement token (operational default lifetime 15 minutes, matching the confirmation lifetime used elsewhere in the platform); resubmission with a valid token and unchanged match set proceeds, and the acknowledgement is written (FR-010). The token cannot be minted client-side.
7. One transaction inserts `admission_application` (with class, department, fee snapshot, submitter, authoritative `submitted_at`), the `admission_duplicate_acknowledgement` when applicable, and the `audit_event`. The unique `(context_id, idempotency_key)` constraint turns a retry into a read of the existing application rather than a second insert (FR-008, FR-009).
8. Success returns the application identity and summary; a repeat with the same idempotency key returns the same identity with `200` and `replayed: true` (FR-009).

**Why no server-side draft:** FR-011 requires a draft to be invisible as an application, uncountable, and free of submission evidence. Storing incomplete applicant personal data that can never be listed or printed adds privacy exposure (Constitution V) with no requirement behind it. The form is client state; the only persisted admission record is a submitted application.

### Optional-step path

- `POST /admissions/applications/{id}/optional-steps/{stepKind}` with `stepKind ∈ {test, interview}` records either a `not_required` decision or a `recorded` outcome validated against the approved step definition for that kind (FR-019).
- `POST /admissions/applications/{id}/optional-steps/{stepKind}/supersede` requires a non-blank reason and writes a new current record pointing at the previous one, marking the prior `superseded_at`/`superseded_by_id` (FR-020). Content of the prior row is never rewritten.
- A partial unique index on `(application_id, step_kind) WHERE superseded_at IS NULL` makes "one current record per step" a database fact, so a concurrent duplicate recording fails cleanly instead of duplicating (Edge Cases).
- Steps are independent: recording a test never creates or implies an interview and vice versa (FR-017, FR-018).

### Printing path

1. `GET /admissions/applications/{id}/print-document` requires `admission.application.print`, a submitted application, and an available presentation version.
2. The service assembles a `PrintDocumentModel` from the application and its current optional-step records (recorded, not-required, superseded excluded), and renders server-side HTML with print CSS through the shared document presentation, stamped with the school branding for the active context (FR-022).
3. Before returning bytes, one `admission_print_record` row and one audit event are written inside a transaction with the render result: `issued`, `failed`, or `unavailable` (FR-023, FR-024).
4. Failure outcomes are explicit: `409 application_not_submitted`, `403` for missing capability, `503 print_presentation_unavailable`, `500 print_render_failed`; each carries a correlation id and no applicant data.
5. Reprints are unlimited and reason-free; each creates its own print record and leaves earlier ones intact.

**Print boundary (recorded limitation, not a hidden assumption):** the feature can prove that a print document was generated and delivered to the browser, and can fail loudly when it cannot. It cannot observe paper output, a cancelled print dialog, or a printer jam; SC-006 is therefore measured against issued documents that match the recorded application and against truthful failure reporting, consistent with the spec assumption that physical delivery is not tracked. Save-as-PDF is the browser's own affordance and is not a separate feature path.

**Canonical terms**: a *print document* is the rendered content produced for one request, a *print record* is the evidence row for one attempt, and a *printed copy* is what the user puts on paper or saves as PDF.

### Audit behavior

- One transaction covers each material change plus its audit event; a failed audit insert rolls the change back (FR-025).
- Actions: `admission.application.submitted`, `admission.application.replayed`, `admission.application.submit_rejected`, `admission.application.submit_denied`, `admission.application.duplicate_acknowledged`, `admission.application.viewed`, `admission.optional_step.recorded`, `admission.optional_step.superseded`, `admission.optional_step.denied`, `admission.application.print_issued`, `admission.application.print_failed`, `admission.print.denied`, `admission.history.viewed`, `admission.history.denied`. `admission.application.viewed` and `admission.history.viewed` are appended only when the existing read-audit policy requires them (FR-026); otherwise no feature-specific read event is written.
- Each event carries actor, action, server timestamp, school context, application identity, outcome, and a safe reason code; the submission event additionally carries the submission evidence and the duplicate match-set digest when an acknowledgement occurred (FR-024, FR-027).
- Applicant field values are referenced through the application, never copied into audit payloads; the print event records the document digest and presentation version, not its content.
- History reads require `admission.history.view` and are themselves audited; history is read-only and offers no export or deletion (FR-026).

### Permission wiring (dependency, not product scope)

| Protected action | Capability slot | Notes |
|---|---|---|
| Submit an application | `admission.application.submit` | Re-checked at execution; client-supplied identity ignored |
| View an application | `admission.application.view` | Minimal summary fields in list results |
| Record a test | `admission.test.record` | Independent of interview capability |
| Record an interview | `admission.interview.record` | Independent of test capability |
| Print an application | `admission.application.print` | Evaluated before any document bytes are produced |
| Read admission history | `admission.history.view` | Repeated denials are audited without revealing existence |

Slots are wiring aliases mapped to grants owned by the Roles & Permissions feature. Absent a catalog mapping, every call is denied (FR-001–FR-003). No role, permission definition, or administration screen is added.

### States (only those the requirements need)

| Actor-visible state | Persisted? | Meaning | Leaves to |
|---|---|---|---|
| `Draft` | No (client form only) | Unsaved work; not an application, not listed, not printable, no evidence | `Submitted` on valid submit; discarded otherwise |
| `Submitted` | Yes | Recorded application with immutable content and evidence | Terminal in this feature |
| optional step `Not Required` | Yes (row) | Staff deliberately decided the step does not apply, with user and time | `Recorded` only by a superseding record |
| optional step `Recorded` | Yes (row) | Approved outcome captured with user and time | Superseded by a newer record |
| optional step `Superseded` | Derived | An earlier record replaced by a newer one; content preserved | Terminal |
| print `Issued` / `Failed` / `Unavailable` | Yes (row) | Outcome of one print attempt | Terminal per attempt |

## Validation and Test Strategy

| Area | What is proved | Level |
|---|---|---|
| Form validation | Required, normalized, formatted, length, allowed-value and cross-field rules from the definition; unknown fields rejected | Unit + integration |
| Class/department | Exactly one class from current options; department required iff options exist; free text and stale option values rejected | Unit + integration |
| Class fee display | Snapshot recorded; missing/failed read yields `unavailable` and still submits; amount never accepted from the client | Unit + integration with a stubbed fee reader |
| Duplicate warning | Match on identity number, or on normalized name + date of birth + contact; acknowledgement token required; forged, expired, or stale-set token rejected; no merge or overwrite | Unit + integration + concurrency |
| Exactly-once | 100 identical submissions with one idempotency key produce one application; concurrent duplicate keys lose safely | Concurrency with real PostgreSQL |
| Optional steps | Independent, optional, `not_required` recorded, supersession preserves prior content and reason, concurrent second recording rejected | Unit + integration + concurrency |
| Printing | Print model matches recorded values including class, department, fee and submitter; unpublished or draft application blocked; failure outcomes truthful; reprint appends and leaves earlier records | Unit + integration + contract |
| Authorization | Allow and deny for all six capabilities, including revocation between opening the form and submitting | Authorization matrix |
| Privacy | No applicant values in logs, error bodies, audit payloads, or list results beyond permitted summary fields | Contract + negative tests |
| Audit | Every material change, denial, rejection, and failure produces one correlated event; audit-writer failure prevents success and raises one alert | Fault-injected audit tests |
| Accessibility | Keyboard-only submission, correction, duplicate acknowledgement, optional-step recording, printing, and history with visible focus and associated errors | Playwright + manual screen-reader review |
| Presentation | Dates, times, currency (PKR), and labels follow existing conventions; strings externalized | Integration + manual review |
| Usability | SC-007 first-attempt submission rate and median time; SC-008 optional-step status recognition | Scripted study, 12 participants |

## Project Structure

### Documentation (this feature)

```text
specs/004-new-admission/
├── plan.md              # This file
├── research.md          # Phase 0 output
├── data-model.md        # Phase 1 output
├── quickstart.md        # Phase 1 output
├── contracts/
│   ├── admissions.openapi.yaml
│   ├── admission-config.schema.json
│   ├── print-document.schema.json
│   └── audit-event.schema.json
├── checklists/requirements.md
└── tasks.md             # /speckit.tasks output, not created here
```

### Source code (repository root)

```text
backend/
├── prisma/
│   ├── schema.prisma
│   └── migrations/0004_new_admission/migration.sql   # tables, checks, partial unique indexes, immutability trigger
├── src/
│   ├── admission/
│   │   ├── api/                     # controllers, DTOs, Problem Details, idempotency guard
│   │   ├── application/             # submit, list/get, optional-step record/supersede, print, history use cases
│   │   ├── domain/                  # validation, duplicate criteria, fee snapshot, step chain, print model
│   │   ├── adapters/               # academic-config read, class-fee read, print presentation, audit write
│   │   ├── persistence/             # Prisma repositories, transactions
│   │   └── admission.module.ts
│   ├── audit/                       # existing append-only writer (reused)
│   ├── authorization/               # existing policy guard (reused)
│   └── identity/                    # existing principal adapter (reused)
└── test/
    ├── unit/
    ├── integration/
    ├── concurrency/
    ├── authorization/
    ├── contract/
    └── audit/
frontend/
├── src/features/admission/
│   ├── components/                  # form sections, class/department picker, fee panel, duplicate dialog, step panel
│   ├── pages/                       # new application, application list, application detail, print preview, history
│   └── hooks/
└── e2e/
docs/
├── admissions.md                    # staff procedure, states, optional steps, printing behavior
└── verification/
    ├── admission-release.md         # acceptance evidence per SC
    ├── admission-traceability.md    # ADM/FR/SC to task and test matrix
    ├── admission-usability.md       # SC-007/SC-008 protocol and results
    └── admission-scope-audit.md     # SC-011 exclusions review
```

**Structure Decision**: One feature module (`admission`) inside the modular monolith, matching `001-roles-permissions`. Read adapters isolate the three external owners (academic configuration, class fee, print presentation) so each can be stubbed, fault-injected, and replaced without touching domain rules. Prisma stays the only data-access path; there is no second database and no background worker, because nothing here is long-running.

## Complexity and Trade-offs

No constitution violation requires justification. Deliberate small choices:

| Decision | Why it is the simplest sufficient option | Rejected alternative |
|---|---|---|
| No persisted drafts | FR-011 forbids draft visibility and evidence; storing incomplete personal data adds exposure with no requirement | Server-side draft table with visibility rules and cleanup jobs |
| Duplicate warning + recorded acknowledgement, not a block | `Requirements.md` defines no uniqueness policy, merge rule, or override authority; a block would invent one | Hard unique constraint on applicant identity (rejects legitimate namesakes) |
| Class fee snapshotted at submission | Keeps reprints faithful to what the officer and applicant saw (FR-034) | Live fee lookup at print time (silently changes history) |
| HTML print document + browser print | Reuses the shared presentation and adds no PDF engine or headless browser to the runtime | Server-side PDF rendering (new runtime dependency, duplicate layout logic) |
| Single optional-step table with `step_kind` | One chain rule, one index, one code path for both optional steps | Two near-identical tables |
| Existing audit table | Reuses the append-only writer and retention policy | Feature-local audit store (splits accountability) |

## Success-Criterion Measurement (SC-007, SC-008)

Neither criterion is provable by functional tests, so the plan fixes the method the constitution requires:

- **Participants**: 12 representative authorized staff per run, from at least two roles holding `admission.application.submit`, none involved in building the feature; prepared applicant data covers one application with no optional steps.
- **SC-007**: each participant submits a complete application on the first attempt. Time is measured from the form becoming interactive to the success confirmation, excluding the duplicate dialog if it appears; median MUST be ≤ 5 minutes and at least 11 of 12 (90%) MUST complete without facilitator correction.
- **SC-008**: each participant is shown optional-step summaries for three applications — none required, test recorded, interview superseded — in randomized order and must state the status and next action; at least 11 of 12 MUST answer correctly on the first response, with no color-only cues.
- **Evidence**: protocol, timings, and results recorded in `docs/verification/admission-usability.md`.

## Post-Design Constitution Re-check

| Principle | Post-design result | Design evidence |
|---|---|---|
| I. Traceability | PASS | Components, contracts, and tests map to ADM-01–ADM-06; configuration and fee values remain dependencies |
| II. Module ownership | PASS | Ownership table; admission reads academics, fees, and documents through narrow adapters and owns only its own tables |
| III. Least privilege | PASS | Six capability slots, deny-by-default, no new roles; history separately gated |
| IV. AuthN/AuthZ | PASS | Guard on every route; execution-time capability and context re-check; submitter and time come from the session and server clock |
| V. Privacy | PASS | No server drafts, minimal responses, no applicant values in logs/audit, no file storage, print document authorization before bytes |
| VI. Immutable auditability | PASS | Transactional events, append-only tables, immutability triggers, no update/delete routes, print issuance evidenced |
| VII. Validation/duplicates | PASS | Server-authoritative definition validation, normalized duplicate lookup with server-bound acknowledgement, unique idempotency key |
| VIII. Test-first | PASS | Each acceptance scenario has an assigned test level, including concurrency, audit failure, and printing |
| IX. Reliability | PASS | Single-transaction submission, truthful print outcomes, correlation ids, no partial or false success |
| X. Accessibility/localization | PASS | Dedicated UX tests, externalized strings, existing PKR/date conventions |

**Result**: all gates pass; planning may proceed to task generation.
