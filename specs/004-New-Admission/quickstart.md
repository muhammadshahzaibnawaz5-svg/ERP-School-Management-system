# Quickstart: Validate New Admission

**Feature**: `004-new-admission` | **Date**: 2026-12-03

Proves the feature end to end on a developer machine: submit an application with class, department, and class fee; reject invalid input; warn on a duplicate and record the acknowledgement; record and supersede optional steps; print and reprint; and confirm that every failure path produces a truthful outcome with evidence.

Contract and model references: [contracts/admissions.openapi.yaml](./contracts/admissions.openapi.yaml), [contracts/admission-config.schema.json](./contracts/admission-config.schema.json), [contracts/print-document.schema.json](./contracts/print-document.schema.json), [contracts/audit-event.schema.json](./contracts/audit-event.schema.json), [data-model.md](./data-model.md).

## Prerequisites

| Requirement | Check |
|---|---|
| Node.js 24 LTS and npm 10+ | `node -v` |
| Docker with Compose | `docker compose version` |
| Free local ports `5432` (PostgreSQL) and `3000` (API) | `docker compose ps` |
| Repository installed | `npm ci` |

## Setup

```bash
# 1. Start PostgreSQL 16
docker compose up -d postgres

# 2. Apply migrations, including 0004_new_admission
npm run db:migrate --workspace backend

# 3. Load deterministic fixtures: 2 form-definition versions, 3 classes (one with Science/Arts,
#    one without departments, one with no configured fee), 4 existing applications, step definitions
npm run seed:admission-fixtures --workspace backend

# 4. Start the API and UI
npm run start:dev --workspace backend
npm run dev --workspace frontend
```

Expected after setup:

- `GET /api/v1/health` returns `200`.
- The seeder prints the form-definition version, class-options version, and the seeded application ids. Record them; the scenarios compare against them.
- `admission_application` contains exactly the seeded submitted rows and no drafts.

Seed principals (development only):

| Token variable | Capabilities |
|---|---|
| `$TOKEN_OFFICER` | `admission.application.submit`, `admission.application.view` |
| `$TOKEN_TESTER` | `admission.test.record` |
| `$TOKEN_PANEL` | `admission.interview.record` |
| `$TOKEN_PRINT` | `admission.application.print` |
| `$TOKEN_AUDIT` | `admission.history.view` |
| `$TOKEN_NONE` | none of the above |

Obtain a token with `npm run token --workspace backend -- --principal <name>`.

## Fast verification (automated)

```bash
# Domain validation, fee snapshot, duplicate criteria, step chain, print model
npx vitest run test/unit --workspace backend

# Transactionality, uniqueness, immutability trigger, adapter failure, audit atomicity
npx vitest run test/integration test/audit --workspace backend

# Capability allow/deny matrix and idempotency/optional-step concurrency
npx vitest run test/authorization test/concurrency --workspace backend

# OpenAPI and JSON-schema contracts
npx vitest run test/contract --workspace backend

# Keyboard, focus, duplicate dialog, print, history journeys
npm run e2e --workspace frontend -- --project=chromium
```

All suites must pass before the manual scenarios.

## Scenario 1 — Submit with class, department, and class fee (SC-001, SC-005, SC-012)

1. `GET /admissions/class-options` with `$TOKEN_OFFICER`; note the Science class id, its `Science` department id, and its fee amount.
2. Open the form, select that class; confirm the fee panel shows the configured amount in PKR and is not editable.
3. Change the class to one with no configured fee; confirm the panel switches to the explicit no-fee statement, then change back.
4. Submit with a fresh `Idempotency-Key`.

**Expected**: `201` with `status: Submitted`, the class, department, fee snapshot, `submittedBy` equal to the authenticated officer, and a server timestamp. `GET /admissions/applications/{id}` returns identical class, department, fee, submitter, and time.

## Scenario 2 — Invalid submission records nothing (SC-002)

1. Submit with a required field blank, an out-of-range value, an unknown field key, and an invalid class id — one attempt each.
2. Submit with `formDefinitionVersion` from an older definition whose values fail the current one.

**Expected**: `400 validation_failed` (or `409 definition_changed`) with per-field codes, no applicant values echoed beyond the submitted field, no application row created, and no success indication. The form keeps the entered values.

## Scenario 3 — Duplicate warning requires acknowledgement (FR-010, SC-001)

1. Submit an application whose identity number matches a seeded application.

**Expected**: `409 duplicate_warning` with a token and the matched application id. Submitting the same body **without** the token repeats the warning. Submitting with a **forged** or expired token returns `400 duplicate_acknowledgement_invalid`. Submitting with the valid token returns `201`, creates one application and one `admission_duplicate_acknowledgement`, and links or modifies neither record.

## Scenario 4 — Double submission and retry produce one application (FR-009, SC-001)

1. Send the same request body with the same `Idempotency-Key` five times sequentially and five times concurrently.
2. Send the same key with a different applicant name.

**Expected**: one application; four sequential repeats return `200 replayed: true` for the same id; the concurrent set yields one `201` and otherwise `200`; the changed body returns `409 idempotency_key_conflict` with no second application.

## Scenario 5 — Optional steps are independent and may be absent (SC-005)

1. Submit an application and record neither step.
2. Record a test outcome with `$TOKEN_TESTER`.
3. Attempt to record an interview with `$TOKEN_TESTER`.

**Expected**: the application is complete and printable with both steps showing no record; the test is recorded with actor and time; the interview attempt returns `403` and records nothing.

## Scenario 6 — Supersession preserves history (FR-020)

1. Record a test outcome, then supersede it with a corrected outcome and a reason.
2. Attempt a supersession with a 5-character reason, then a direct second `record` for the same step.

**Expected**: `201` for the correction; the prior record retains its original payload, actor, and time and shows as superseded; the short reason returns `400 reason_required`; the direct second record returns `409 concurrent_step_record`; `GET /history` shows both records in order.

## Scenario 7 — Print and reprint (SC-006, SC-012)

1. `GET /admissions/applications/{id}/print-document` with `$TOKEN_PRINT`.
2. Repeat it.

**Expected**: `200 text/html` each time, with `X-Print-Record-Id` and `X-Document-Digest`; the document shows applicant values, class, department, fee (or the no-fee statement), submitter, submission time, and current optional-step outcomes; two distinct print records exist and neither altered the application. Attempt the same call for a non-existent id (`404`), with `$TOKEN_NONE` (`403`, no bytes), and with the print presentation disabled via fixture (`503`, one `failed`/`unavailable` print record).

## Scenario 8 — Change the class fee after submission (SC-012)

1. Change the class's configured fee through the fee module fixture (not through this feature).
2. Re-read the application and reprint it.

**Expected**: the application still shows the fee recorded at submission, and the reprint matches it exactly; only a new application submitted after the change shows the new amount.

## Scenario 9 — Authorization boundaries (SC-004)

For each route, call it with `$TOKEN_NONE`, with a token for a different context, and after revoking the needed capability mid-session.

**Expected**: `403` for every case, zero state change, zero document bytes, no applicant values, and an audit event with `outcome: denied` for each attempt. A revoked capability prevents submission even if the form was already open.

## Scenario 10 — Evidence failure prevents success (SC-009)

1. With the audit writer fault-injected to fail, submit an application, record a step, and print.

**Expected**: each request fails with a safe `audit_unavailable` outcome and correlation id; no application, step record, or print record is committed; one correlated privacy-safe alert is raised per failure.

## Scenario 11 — Accessibility journey (SC-010)

```bash
npm run e2e --workspace frontend -- --project=chromium --grep "admission"
```

**Expected**: submit, correct errors, acknowledge a duplicate, record and supersede a step, print, and read history entirely by keyboard with visible focus, programmatically associated errors, and no meaning conveyed by color alone.

## Scenario 12 — Usability study (SC-007, SC-008)

Run the protocol in `docs/verification/admission-usability.md` with 12 representative staff: ≥ 90% submit a complete application on the first attempt with a median of ≤ 5 minutes, and ≥ 90% correctly identify the optional-step status of three prepared applications.

## Known boundary

The feature evidences that a print document was generated and delivered to the browser. It cannot observe paper output, a cancelled print dialog, or a printer jam; those outcomes are outside ADM-04 and are recorded as a limitation in `plan.md` rather than simulated as success.
