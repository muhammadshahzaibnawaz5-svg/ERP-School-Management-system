# Data Model: Fee Configuration and Billing

**Feature**: `specs/012-fee-configuration-billing`  
**Date**: 2026-12-05  
**Source spec**: [spec.md](./spec.md)

## Design Principles

- Fee/billing module owns only fee configuration, assignments, fee records, billing runs, challans, and billing audit events.
- Issued financial documents are immutable. Corrections create new linked records/events; no in-place rewrites.
- Foreign entities (academic session, class, student, user, school profile) are referenced by ID and consumed via contracts; challans store required display snapshots for historical integrity.
- All monetary values use decimal currency type (2 decimal places), PKR in presentation only.

## Entities

### 1. FeeType (FEE-01)

| Field | Type | Required | Notes |
|---|---|---:|---|
| id | UUID | Yes | PK |
| academic_session_id | UUID | Yes | FK reference to Academics session |
| name | string(120) | Yes | Normalized for uniqueness (trim/case-fold rule documented) |
| description | string(500) | No | |
| frequency | enum | Yes | `MONTHLY`, `QUARTERLY`, `ANNUALLY`, `ONE_TIME` |
| status | enum | Yes | `ACTIVE`, `INACTIVE` |
| created_at | timestamptz | Yes | |
| created_by | UUID | Yes | actor user ID |
| updated_at | timestamptz | Yes | |
| updated_by | UUID | Yes | |

**Validation**:
- Name unique per academic session (normalized).
- Frequency immutable after first class assignment or record generation? Preferred: mutable only if no dependent issued records; otherwise deactivate and create new type. (Implementation rule; safer default.)
- Status `INACTIVE` blocks new class assignments and new billing/challan generation for that type.

**Uniqueness**: `UNIQUE(academic_session_id, normalized_name)`.

### 2. FeeTypeAmountVersion (FEE-01 / FR-003)

| Field | Type | Required | Notes |
|---|---|---:|---|
| id | UUID | Yes | PK |
| fee_type_id | UUID | Yes | FK to FeeType |
| amount | decimal(12,2) | Yes | >= 0 |
| effective_from | date | Yes | Date amount becomes effective |
| effective_to | date | No | Closed by next version; null = current |
| created_at | timestamptz | Yes | |
| created_by | UUID | Yes | |
| reason | string(300) | No | Recommended for audit clarity |

**Rules**:
- First version created with fee type.
- New version inserted for amount change with future/present effective date; previous open version gets `effective_to = effective_from - 1 day`.
- Existing student fee records/challans retain snapshotted amounts; new generations resolve amount by effective date.
- No update/delete of historical versions.

**Uniqueness**: `UNIQUE(fee_type_id, effective_from)`.

### 3. ClassFeeAssignment (FEE-02)

| Field | Type | Required | Notes |
|---|---|---:|---|
| id | UUID | Yes | PK |
| academic_session_id | UUID | Yes | FK reference |
| class_id | UUID | Yes | FK reference |
| fee_type_id | UUID | Yes | FK to FeeType |
| amount | decimal(12,2) | Yes | Class-specific override; >= 0 |
| status | enum | Yes | `ACTIVE`, `INACTIVE` (inactive when fee type deactivated or admin deactivates assignment) |
| assigned_at | timestamptz | Yes | |
| assigned_by | UUID | Yes | |
| updated_at | timestamptz | Yes | |
| updated_by | UUID | Yes | |

**Validation**:
- FeeType must belong to same academic session and be ACTIVE at assignment time.
- No duplicate assignment for same class + fee type + session.
- No auto-copy across sessions (FR-006).
- Cannot modify if referenced by issued fee records except allowed metadata/status transitions defined by policy; amount changes do not rewrite existing records.

**Uniqueness**: `UNIQUE(academic_session_id, class_id, fee_type_id)`.

### 4. StudentFeeRecord (FEE-03)

| Field | Type | Required | Notes |
|---|---|---:|---|
| id | UUID | Yes | PK |
| student_id | UUID | Yes | FK reference |
| academic_session_id | UUID | Yes | |
| class_id | UUID | Yes | class at generation time |
| source_enrollment_id | UUID | No/Yes | reference for traceability |
| status | enum | Yes | `ACTIVE`, `WITHDRAWN`, `SUPERSEDED` |
| generation_reason | enum | Yes | `ENROLLMENT`, `TRANSFER`, `MANUAL_CORRECTION` |
| supersedes_record_id | UUID | No | previous record for transfer |
| superseded_by_record_id | UUID | No | linkage |
| effective_from | date | Yes | record start / transfer effective date |
| effective_to | date | No | withdrawal/transfer end |
| generated_at | timestamptz | Yes | |
| generated_by | UUID/null | Yes | system actor allowed for auto-gen but must be auditable |
| withdrawn_at | date | No | |
| notes | string(500) | No | |

**Immutability**:
- After creation, financial line amounts/frequency/fee type snapshot cannot change.
- Allowed metadata transitions only: `ACTIVE -> WITHDRAWN` (set withdrawn_at/effective_to), `ACTIVE -> SUPERSEDED` (set superseded_by/effective_to).
- No delete.

**Indexes**: `(student_id, academic_session_id, status)`, `(academic_session_id, class_id)`.

### 5. StudentFeeRecordLine (FEE-03)

| Field | Type | Required | Notes |
|---|---|---:|---|
| id | UUID | Yes | PK |
| student_fee_record_id | UUID | Yes | FK |
| fee_type_id | UUID | Yes | reference |
| class_fee_assignment_id | UUID | Yes | reference |
| fee_type_name_snapshot | string(120) | Yes | immutable snapshot |
| frequency | enum | Yes | snapshot |
| amount | decimal(12,2) | Yes | snapshotted class-specific amount |
| billing_schedule | enum/string | Yes | derived from frequency (monthly/quarterly/annual/one-time) |
| proration_applied | boolean | Yes | default false |
| proration_remaining_days | int | No | |
| proration_total_days | int | No | |
| created_at | timestamptz | Yes | |

**Uniqueness**: `UNIQUE(student_fee_record_id, fee_type_id)`.

### 6. BillingRun (FEE-04)

| Field | Type | Required | Notes |
|---|---|---:|---|
| id | UUID | Yes | PK |
| academic_session_id | UUID | Yes | |
| frequency | enum | Yes | one frequency per run |
| billing_period_key | string(50) | Yes | e.g. `2026-07` monthly, `2026-Q3`, `2026-ANNUAL`, `2026-ONE_TIME` |
| billing_period_start | date | Yes | |
| billing_period_end | date | Yes | |
| due_date | date | Yes | selected by billing staff |
| scope_type | enum | Yes | `STUDENT`, `CLASS`, `SESSION`/`FEE_TYPE` as supported |
| scope_snapshot | jsonb | Yes | selected IDs/filter summary |
| status | enum | Yes | `PENDING`, `COMPLETED`, `COMPLETED_WITH_SKIPS`, `FAILED` |
| total_candidates | int | Yes | |
| total_generated | int | Yes | |
| total_skipped_duplicates | int | Yes | |
| idempotency_key | string(128) | Yes | unique |
| created_at | timestamptz | Yes | |
| created_by | UUID | Yes | |

**Uniqueness**: `UNIQUE(idempotency_key)`.

### 7. Challan (FEE-04)

| Field | Type | Required | Notes |
|---|---|---:|---|
| id | UUID | Yes | PK |
| challan_number | string(30) | Yes | `CHL-<AcademicYear>-<Sequential>` |
| billing_run_id | UUID | No | nullable for controlled manual reissue path; prefer set |
| student_id | UUID | Yes | |
| student_name_snapshot | string(200) | Yes | |
| student_identifier_snapshot | string(100) | Yes | school student ID |
| class_id | UUID | Yes | |
| class_name_snapshot | string(100) | Yes | |
| academic_session_id | UUID | Yes | |
| academic_session_label_snapshot | string(50) | Yes | |
| frequency | enum | Yes | |
| billing_period_key | string(50) | Yes | |
| billing_period_start | date | Yes | |
| billing_period_end | date | Yes | |
| issue_date | date | Yes | |
| due_date | date | Yes | from billing run |
| total_amount | decimal(12,2) | Yes | sum of lines |
| status | enum | Yes | `ISSUED`, `VOID` |
| issued_at | timestamptz | Yes | |
| issued_by | UUID | Yes | |
| voided_at | timestamptz | No | |
| voided_by | UUID | No | |
| void_reason | string(500) | No | required when VOID |
| original_challan_id | UUID | No | set on replacement |
| replacement_challan_id | UUID | No | set on voided original |
| school_name_snapshot | string(200) | Yes | from SET-02 |
| school_address_snapshot | string(500) | No | |
| school_logo_snapshot_url | string(500) | No | reference only |

**Immutability**:
- All fields immutable after insert except controlled void linkage metadata: `status` (ISSUED->VOID), `voided_at/by/reason`, `replacement_challan_id`.
- No delete.

**Uniqueness / constraints**:
- `UNIQUE(challan_number)`.
- Partial unique index for active duplicate prevention: unique on (`student_id`, `academic_session_id`, `billing_period_key`, `frequency`, `fee_line_signature`) where `status='ISSUED'`.
- `CHECK (status <> 'VOID' OR (void_reason IS NOT NULL AND voided_at IS NOT NULL AND voided_by IS NOT NULL))`.

### 8. ChallanLine (FEE-04)

| Field | Type | Required | Notes |
|---|---|---:|---|
| id | UUID | Yes | PK |
| challan_id | UUID | Yes | FK |
| fee_type_id | UUID | Yes | reference |
| fee_type_name_snapshot | string(120) | Yes | |
| frequency | enum | Yes | |
| amount | decimal(12,2) | Yes | amount due for this period |
| created_at | timestamptz | Yes | |

**Uniqueness**: `UNIQUE(challan_id, fee_type_id)` for single-fee-type-per-challan-line; if same fee type could appear multiple times (not expected) use line key.

### 9. ChallanSequence

| Field | Type | Required | Notes |
|---|---|---:|---|
| academic_year_label | string(20) | Yes | PK/component |
| last_number | bigint | Yes | incremented transactionally |
| updated_at | timestamptz | Yes | |

Used to generate `CHL-<AcademicYear>-<Sequential>` safely.

### 10. FeeBillingAuditEvent

| Field | Type | Required | Notes |
|---|---|---:|---|
| id | UUID | Yes | PK |
| entity_type | enum | Yes | `FEE_TYPE`, `CLASS_FEE_ASSIGNMENT`, `STUDENT_FEE_RECORD`, `BILLING_RUN`, `CHALLAN` |
| entity_id | UUID | Yes | |
| action | string(80) | Yes | e.g. `FEE_TYPE_CREATED`, `AMOUNT_VERSION_ADDED`, `ASSIGNMENT_CREATED`, `RECORD_GENERATED`, `CHALLAN_ISSUED`, `CHALLAN_VOIDED`, `CHALLAN_REISSUED` |
| actor_user_id | UUID/null | Yes | null only for system-initiated with system actor marker |
| actor_role_context | string(100) | No | |
| occurred_at | timestamptz | Yes | |
| reason | string(500) | No | required for void |
| before_json | jsonb | No | sensitive-minimized |
| after_json | jsonb | No | sensitive-minimized |
| correlation_id | string(100) | No | request/billing run trace |
| linked_entity_type | string(50) | No | e.g. replacement/original challan |
| linked_entity_id | UUID | No | |

**Rules**: append-only; no update/delete. No secrets/PII beyond necessary identifiers.

## Relationships

- FeeType 1..* FeeTypeAmountVersion
- FeeType 1..* ClassFeeAssignment
- ClassFeeAssignment 1..* StudentFeeRecordLine (reference)
- StudentFeeRecord 1..* StudentFeeRecordLine
- BillingRun 1..* Challan
- Challan 1..* ChallanLine
- Challan 0..1 Challan (original/replacement self-link)
- StudentFeeRecord 0..1 StudentFeeRecord (supersedes/superseded-by)

## State Transitions

### StudentFeeRecord
- `ACTIVE -> WITHDRAWN` (withdrawal event; no further billing)
- `ACTIVE -> SUPERSEDED` (class transfer; new record created)
- `WITHDRAWN` terminal
- `SUPERSEDED` terminal

### Challan
- `ISSUED -> VOID` (authorized void-and-reissue/correction action only)
- `VOID` terminal
- No transition to edited/collected (collection out of scope)

### BillingRun
- `PENDING -> COMPLETED | COMPLETED_WITH_SKIPS | FAILED`
- terminal after completion/failure; rerun creates new BillingRun (idempotency may return existing result for same key).

## Migration Notes

- Migration `0012_fee_configuration_billing` creates enums/tables/constraints/indexes in dependency order.
- Add DB triggers/policies for immutability (challan issued/void rows; student fee record financial columns).
- Add partial unique index for active challan duplicate prevention.
- Backfill: none required for new feature.
- Rollback: only before production data; otherwise forward-fix.
