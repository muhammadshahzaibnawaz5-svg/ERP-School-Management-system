# Data Model: New Admission

**Feature**: `004-new-admission` | **Date**: 2026-12-03 | **Plan**: [plan.md](./plan.md)

Single database (`lms_app`), PostgreSQL 16. Identifiers are UUID v7 (time-ordered). Timestamps are `timestamptz` in UTC and presented using existing conventions. Money is `numeric(12,2)` with an explicit ISO-4217 currency (`PKR` in scope). Private school data is stored only where a requirement needs it.

**Ownership note**: `admission_*` tables are owned by the admission module. `audit_event` is owned by the audit module and only appended to. Class/department options and class fees are **not** copied into owned master data; only the selected identifiers and the fee value displayed at submission are snapshotted onto the application.

---

## 1. Enumerations

### 1.1 `admission_application_status`

| Stored | User-facing | Persisted | Notes |
|---|---|---|---|
| — | `Draft` | No | Unsaved browser form state; never a row, never listed, never printable, no evidence (FR-011). The stored status column has no `draft` member. |
| `submitted` | `Submitted` | Yes | Recorded, immutable, terminal in this feature (FR-013) |

No other application status exists. `submitted` rows are never voided, withdrawn, or deleted through this feature.

### 1.2 `optional_step_kind`

`test`, `interview`.

### 1.3 `optional_step_status`

| Stored | User-facing | Meaning |
|---|---|---|
| `not_required` | `Not Required` | Staff deliberately decided the step does not apply (FR-018) |
| `recorded` | `Recorded` | Approved outcome captured with actor and time (FR-019) |
| — (derived) | `Superseded` | A later record replaced this one; content preserved (FR-020). Derived from `superseded_at`; not a stored status value. |

### 1.4 `class_fee_status`

`available`, `unavailable` (no configured fee, or the fee reader could not answer — FR-033).

### 1.5 `print_outcome`

`issued`, `failed`, `unavailable`.

### 1.6 `duplicate_match_basis`

`identity_number`, `name_dob_contact`.

### 1.7 Safe failure / reason codes

`validation_failed`, `definition_changed`, `option_unavailable`, `duplicate_acknowledgement_required`, `duplicate_acknowledgement_invalid`, `duplicate_match_set_changed`, `application_not_submitted`, `application_not_found`, `step_not_permitted`, `concurrent_step_record`, `reason_required`, `print_presentation_unavailable`, `print_render_failed`, `history_unavailable`, `permission_denied`, `audit_unavailable`.

---

## 2. Entities

### 2.1 `admission_application`

One recorded application.

| Column | Type | Rules |
|---|---|---|
| `id` | uuid PK | Server-generated v7 |
| `context_id` | uuid NOT NULL | Active school context, resolved server-side |
| `form_definition_version` | text NOT NULL | Version validated at submission |
| `applicant_values` | jsonb NOT NULL | Field values exactly as submitted, keys restricted to the approved definition |
| `identity_number_raw` | text NULL | As entered |
| `identity_number_normalized` | text NULL | Uppercased, trimmed, separators removed; index for duplicate lookup |
| `applicant_name_raw` | text NOT NULL | |
| `applicant_name_normalized` | text NOT NULL | Case-folded, whitespace-collapsed, punctuation-stripped |
| `applicant_dob` | date NULL | |
| `applicant_contact_raw` | text NULL | |
| `applicant_contact_normalized` | text NULL | Digits only, country prefix normalized |
| `class_id` | uuid NOT NULL | Must exist in the academic option set current at submission |
| `department_id` | uuid NULL | Required iff department options exist for the class |
| `class_fee_amount` | numeric(12,2) NULL | Snapshot of the displayed amount (FR-034) |
| `class_fee_currency` | char(3) NOT NULL | `PKR` |
| `class_fee_status` | enum | Section 1.4 |
| `submitted_by_user_id` | uuid NOT NULL | From authenticated principal (FR-015) |
| `submitted_at` | timestamptz NOT NULL | Authoritative server clock, defaults to `now()` (FR-015) |
| `idempotency_key` | text NOT NULL | Client-supplied, 8–128 chars, opaque |
| `request_fingerprint` | bytea NOT NULL | SHA-256 over the canonical request: form-definition version, class id, department id, and applicant values sorted by definition key after the definition's normalization, serialized as UTF-8 JSON without insignificant whitespace. A same-key request with a different fingerprint is rejected as `idempotency_key_conflict` |
| `correlation_id` | uuid NOT NULL | Shared by response, logs, audit |
| `created_at` | timestamptz NOT NULL | Equals `submitted_at` |

Constraints and indexes:

- `UNIQUE (context_id, idempotency_key)` — exactly-once submission (FR-009).
- `CHECK (class_fee_status = 'available') = (class_fee_amount IS NOT NULL)`.
- `CHECK (class_fee_amount IS NULL OR class_fee_amount >= 0)`.
- `CHECK (length(btrim(idempotency_key)) BETWEEN 8 AND 128)`.
- Indexes: `(context_id, submitted_at DESC)` for the list; `(context_id, identity_number_normalized)` where not null; `(context_id, applicant_name_normalized, applicant_dob, applicant_contact_normalized)` for the duplicate triple.
- Trigger `admission_application_immutable`: `BEFORE UPDATE OR DELETE` raises an exception. There is no update path; the row is written once.
- Cross-context references are rejected: `class_id` and `department_id` must belong to the same `context_id`, checked in the service and re-verified by a composite foreign key where the option tables carry `context_id`.

**Transitions**:

```text
(unsaved form) ──valid submit──▶ submitted   (terminal)
(unsaved form) ──discard/leave──▶ (no row)
```

A `submitted` row never leaves `submitted`.

### 2.2 `admission_duplicate_acknowledgement`

Recorded proof that a potential duplicate was shown and deliberately accepted (FR-010).

| Column | Type | Rules |
|---|---|---|
| `id` | uuid PK | |
| `context_id` | uuid NOT NULL | |
| `application_id` | uuid NOT NULL UNIQUE FK → `admission_application.id` | One acknowledgement per application |
| `matched_application_ids` | uuid[] NOT NULL | 1–20 identifiers, capped and ordered (most recent first) |
| `match_basis` | enum | Section 1.6 |
| `match_set_digest` | bytea NOT NULL | SHA-256 over the ordered matched ids plus the normalized match keys |
| `acknowledged_by_user_id` | uuid NOT NULL | Must equal the submitting user |
| `acknowledged_at` | timestamptz NOT NULL | At or before `submitted_at` |
| `correlation_id` | uuid NOT NULL | |

Rules: append-only; no update or delete path. Acknowledging never links, merges, or modifies either application.

### 2.3 `admission_optional_step_record`

One decision or outcome for one step of one application; successive rows form a preserved chain.

| Column | Type | Rules |
|---|---|---|
| `id` | uuid PK | |
| `context_id` | uuid NOT NULL | |
| `application_id` | uuid NOT NULL FK | Parent must be `submitted` |
| `step_kind` | enum | Section 1.2 |
| `status` | enum | Section 1.3 (`not_required` \| `recorded`) |
| `payload` | jsonb NULL | Validated against the approved step definition; required iff `recorded` |
| `step_definition_version` | text NOT NULL | |
| `supersedes_id` | uuid NULL UNIQUE FK → same table | Prior record in this chain |
| `superseded_by_id` | uuid NULL FK → same table | Set when replaced |
| `superseded_at` | timestamptz NULL | Set with `superseded_by_id` |
| `correction_reason` | text NULL | Non-blank, 10–500 chars; required iff `supersedes_id IS NOT NULL` |
| `recorded_by_user_id` | uuid NOT NULL | |
| `recorded_at` | timestamptz NOT NULL | Server clock |
| `correlation_id` | uuid NOT NULL | |

Constraints and indexes:

- `UNIQUE (application_id, step_kind) WHERE superseded_at IS NULL` — exactly one current record per step; a concurrent second recording fails cleanly (FR-018/FR-019 edge case).
- `CHECK (status <> 'recorded' OR payload IS NOT NULL)`.
- `CHECK (status <> 'not_required' OR payload IS NULL)` — a not-required decision carries no payload but MAY supersede a prior record, so a correction can replace a recorded outcome with a not-required decision or the reverse (FR-020).
- `CHECK ((supersedes_id IS NULL) = (correction_reason IS NULL))` and `CHECK (correction_reason IS NULL OR length(btrim(correction_reason)) BETWEEN 10 AND 500)`.
- `CHECK ((superseded_at IS NULL) = (superseded_by_id IS NULL))`.
- Application-level rule enforced in the repository transaction: `supersedes_id` must reference a record with the same `application_id` and `step_kind`, and the superseding row must be the only current row afterward.
- No delete path. Supersession updates only `superseded_by_id`, `superseded_at` on the prior row — never its `payload`, actor, or time.

**Transitions (per `step_kind`)**:

```text
(no record) ──record outcome────────▶ recorded (current)
(no record) ──mark not required─────▶ not_required (current)
recorded | not_required ──supersede──▶ new current row; prior row superseded
```

Steps are independent: a test chain never implies or creates an interview chain, and an application with no rows for either step is complete and printable.

### 2.4 `admission_print_record`

Evidence of one print attempt (FR-023).

| Column | Type | Rules |
|---|---|---|
| `id` | uuid PK | |
| `context_id` | uuid NOT NULL | |
| `application_id` | uuid NOT NULL FK | |
| `actor_user_id` | uuid NOT NULL | Holder of `admission.application.print` at request time |
| `requested_at` | timestamptz NOT NULL | |
| `outcome` | enum | Section 1.5 |
| `print_presentation_version` | text NULL | Null only when unavailable before rendering |
| `document_digest` | bytea NULL | SHA-256 of the rendered document; null unless `issued` |
| `document_byte_length` | integer NULL | |
| `failure_code` | enum NULL | Section 1.7 subset |
| `correlation_id` | uuid NOT NULL | |

Rules: append-only; unlimited rows per application; no update or delete path; no applicant content stored (the digest proves identity of the rendered document).

### 2.5 `audit_event` (existing table, reused)

Appended by the audit module for each action listed in the plan. Admission-relevant fields: `actor_user_id`, `action`, `occurred_at`, `context_id`, `application_id`, `step_kind` (nullable), `outcome`, `reason_code`, `correlation_id`, plus `privacy_context jsonb` limited to `{matchSetDigest, documentDigest, printPresentationVersion, formDefinitionVersion, stepDefinitionVersion}`.

Rules: append-only trigger blocks `UPDATE`/`DELETE`; no applicant field values; history reads are themselves audited.

---

## 3. Derived display model

The application detail view and print model are projections, not stored state:

```text
applicationView(app) =
  submitted ? { id, submittedAt, submittedBy, class, department?, fee: feeSnapshot(app), optionalSteps: currentSteps(app) }
            : never   // no draft rows exist
```

```text
currentSteps(app) = for each kind in {test, interview}:
  current = record where application_id = app.id and step_kind = kind and superseded_at is null
  present current ? { kind, status, payload?, actor, at, historyCount } : { kind, status: null }   // explicitly absent
```

`feeSnapshot(app)` renders `amount + currency` when `class_fee_status = 'available'`, otherwise the explicit no-fee statement. It never re-reads the fee configuration, so a later fee change cannot alter an old application or its reprint (FR-034).

---

## 4. Invariants (tested)

1. An `admission_application` row exists if and only if a submission succeeded; no draft rows exist anywhere.
2. `UNIQUE (context_id, idempotency_key)` holds under concurrency; 100 identical submissions yield one row.
3. `submitted_at` equals the server clock at insertion and is never updated; `submitted_by_user_id` equals the authenticated principal.
4. `admission_application` rows cannot be updated or deleted by any application path.
5. `class_fee_status = 'available'` implies a non-null, non-negative amount and a currency; the amount is never accepted from a request body.
6. A `recorded` step has a payload; a `not_required` step has none.
7. At most one current optional-step record exists per `(application_id, step_kind)`.
8. Supersession preserves the prior payload, actor, and timestamp; only replacement metadata changes, and a non-blank reason (10–500) exists.
9. A duplicate acknowledgement, when present, belongs to exactly one application, names the same submitting user, and cites a match set whose digest matches the stored digest.
10. Print records are append-only and never exceed one per attempt; an `issued` record carries a document digest.
11. Every material change has an audit event sharing its `correlation_id`; a missing audit write aborts the change.
12. Option and fee references belong to the same `context_id` as the application.
13. No admission table stores applicant documents, attachments, or file references.
