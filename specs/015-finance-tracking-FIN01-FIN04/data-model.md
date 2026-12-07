# Data Model: Finance Tracking and Money Recording

**Feature**: `specs/015-finance-tracking`  
**Date**: 2026-12-07  
**Source spec**: [spec.md](./spec.md)  

## Design Principles

- **Module Ownership**: Finance owns manual non-fee income, manual general expenses, categories, approval rules, source inbox receipts, source posting links, correction links, export records, and audit events. Fees and Staff & Salary own their source transactions; Finance stores read-only source projections.
- **Monetary Precision**: All monetary fields use `decimal(14,2)` in PKR. Currency conversion and multi-currency storage are excluded.
- **Immutable Transactions**: Posted transactions are immutable. Corrections use an explicit `CorrectionLink` combining a reversal transaction (`transaction_kind = REVERSAL`) and an optional replacement transaction (`transaction_kind = STANDARD`).
- **Append-Only Evidence**: Audit events, source event receipts, reconciliation runs, and export records are append-only.
- **Strict Validation**: Normalized unique categories, snapshot approval rules, self-approval prevention, exactly-once source inbox guards, and single-session reporting boundaries are enforced at the database level.

---

## Entities

### 1. MoneyCategory

Defines reporting and grouping categories for money movements.

| Field | Type | Required | Notes |
|---|---|---:|---|
| `id` | UUID | Yes | Primary Key |
| `name` | string(120) | Yes | Category display name (e.g., "Rent", "Air Conditioning", "Student Fee Collection") |
| `normalized_name` | string(120) | Yes | Lowercase, trimmed string used for uniqueness check |
| `direction` | enum | Yes | `IN` (Income) or `OUT` (Expense) |
| `origin_type` | enum | Yes | `MANUAL` (User-created) or `SOURCE_OWNED` (System-seeded for Fees/Staff) |
| `source_module` | enum | No | `FEES` or `STAFF_SALARY`; required if `origin_type = SOURCE_OWNED` |
| `is_active` | boolean | Yes | Default `true`; inactive categories cannot be selected for new manual entries |
| `created_by` | UUID | Yes | FK reference to user who created category |
| `created_at` | timestamptz | Yes | System creation timestamp |
| `deactivated_by` | UUID | No | FK reference to user who deactivated category |
| `deactivated_at` | timestamptz | No | Timestamp of deactivation |

**Indexes & Constraints**:
- `UNIQUE (direction, normalized_name)`
- `CHECK (origin_type = 'SOURCE_OWNED' AND source_module IS NOT NULL) OR (origin_type = 'MANUAL' AND source_module IS NULL)`

---

### 2. ApprovalRule

Defines monetary threshold rules requiring explicit independent approval before posting manual transactions.

| Field | Type | Required | Notes |
|---|---|---:|---|
| `id` | UUID | Yes | Primary Key |
| `scope_type` | enum | Yes | `DIRECTION` (applies to all IN or OUT) or `CATEGORY` (applies to specific category) |
| `direction` | enum | Yes | `IN` or `OUT` |
| `category_id` | UUID | No | FK to `MoneyCategory`; required if `scope_type = CATEGORY` |
| `threshold_amount` | decimal(14,2) | Yes | Minimum amount requiring approval (`>= 0.00`) |
| `required_permission` | string(80) | Yes | Permission key required to approve (default: `finance.transaction.approve`) |
| `version` | integer | Yes | Version number for rule audit history |
| `effective_from` | date | Yes | Start date of rule validity |
| `effective_to` | date | No | End date of rule validity (null = currently active) |
| `is_active` | boolean | Yes | Default `true` |
| `created_by` | UUID | Yes | User who created rule |
| `created_at` | timestamptz | Yes | System creation timestamp |

**Indexes & Constraints**:
- `CHECK (threshold_amount >= 0.00)`
- `CHECK (scope_type = 'CATEGORY' AND category_id IS NOT NULL) OR (scope_type = 'DIRECTION' AND category_id IS NULL)`

---

### 3. MoneyTransaction

Core financial record representing a single money movement (manual non-fee income, manual expense, or ingested source transaction).

| Field | Type | Required | Notes |
|---|---|---:|---|
| `id` | UUID | Yes | Primary Key |
| `transaction_reference` | string(40) | Yes | Unique reference identifier (e.g., `FIN-2026-000001`) |
| `direction` | enum | Yes | `IN` or `OUT` |
| `origin_type` | enum | Yes | `MANUAL`, `FEES`, or `STAFF_SALARY` |
| `transaction_kind` | enum | Yes | `STANDARD` or `REVERSAL` |
| `category_id` | UUID | Yes | FK to `MoneyCategory` |
| `amount` | decimal(14,2) | Yes | Transaction amount (`> 0.00`) |
| `currency` | char(3) | Yes | Fixed `PKR` |
| `transaction_date` | date | Yes | Date transaction occurred (in school time zone) |
| `entry_timestamp` | timestamptz | Yes | Server timestamp of entry |
| `academic_session_id` | UUID | Yes | Foreign reference to Academics session |
| `payment_method` | enum | Yes | `CASH`, `BANK_TRANSFER`, `CHEQUE`, or `OTHER` |
| `payer_reference` | string(200) | No | Payer name or identifier (for manual money-in) |
| `payee_vendor` | string(200) | No | Payee or vendor name (required for manual money-out) |
| `description` | string(500) | No | Expense description (required for manual money-out) |
| `external_reference` | string(200) | No | Cheque number, bank transfer reference, or external receipt # |
| `note` | string(1000) | No | Additional internal notes |
| `status` | enum | Yes | `PENDING`, `POSTED`, `REJECTED`, or `REVERSED` |
| `approval_state` | enum | Yes | `NOT_REQUIRED`, `PENDING`, `APPROVED`, or `REJECTED` |
| `approval_rule_snapshot` | jsonb | No | Snapshot of applicable rule, threshold, and permission at submission |
| `created_by` | UUID | No | FK to user who recorded entry (null for system source postings) |
| `created_by_system` | boolean | Yes | `true` if ingested from source module; `false` if recorded manually |
| `approved_by` | UUID | No | FK to independent user who approved entry |
| `approved_at` | timestamptz | No | Timestamp of approval |
| `rejected_by` | UUID | No | FK to user who rejected entry |
| `rejected_at` | timestamptz | No | Timestamp of rejection |
| `rejection_reason` | string(500) | No | Mandatory reason if rejected |
| `student_id` | UUID | No | Optional reference to Student (for fee transactions) |
| `staff_id` | UUID | No | Optional reference to Staff (for staff money transactions) |
| `business_fingerprint` | string(64) | No | Hash of `(direction, amount, transaction_date, category_id, payment_method, payer/payee)` for duplicate detection |
| `duplicate_confirmed` | boolean | Yes | Default `false`; set to `true` if recorder confirmed intentional duplicate |
| `correlation_id` | string(128) | Yes | Correlation ID for audit tracing |
| `created_at` | timestamptz | Yes | Database record creation timestamp |
| `updated_at` | timestamptz | Yes | Database record update timestamp |

**Indexes & Constraints**:
- `UNIQUE (transaction_reference)`
- `CHECK (amount > 0.00)`
- `CHECK (currency = 'PKR')`
- `CHECK (origin_type = 'MANUAL' AND payee_vendor IS NOT NULL AND description IS NOT NULL) OR (direction = 'IN' OR origin_type != 'MANUAL')` (Payee and description required for manual expense)
- `CHECK (payment_method IN ('CHEQUE', 'BANK_TRANSFER') AND external_reference IS NOT NULL) OR (payment_method NOT IN ('CHEQUE', 'BANK_TRANSFER'))`
- `INDEX idx_fin_tx_session_date (academic_session_id, transaction_date)`
- `INDEX idx_fin_tx_status_direction (status, direction)`
- `INDEX idx_fin_tx_category (category_id)`
- `INDEX idx_fin_tx_fingerprint (business_fingerprint)`

---

### 4. SourceEventReceipt

Inbox log ensuring exactly-once ingestion of domain events from Fees and Staff & Salary.

| Field | Type | Required | Notes |
|---|---|---:|---|
| `id` | UUID | Yes | Primary Key |
| `source_event_id` | string(128) | Yes | Unique event ID generated by source outbox |
| `source_module` | enum | Yes | `FEES` or `STAFF_SALARY` |
| `event_type` | string(80) | Yes | e.g., `fees.receipt.posted`, `staff.payroll.posted`, `fees.reversal.posted` |
| `source_record_type` | string(60) | Yes | e.g., `PAYMENT_RECEIPT`, `PAYROLL_POSTING`, `PAYMENT_REVERSAL` |
| `source_record_reference` | string(128) | Yes | Primary key or reference in source module |
| `source_status` | string(40) | Yes | `POSTED` or `REVERSED` |
| `payload_hash` | string(64) | Yes | SHA-256 hash of normalized event payload |
| `status` | enum | Yes | `RECEIVED`, `PROCESSING`, `PROCESSED`, `DUPLICATE`, `REJECTED`, `QUARANTINED` |
| `transaction_id` | UUID | No | FK to `MoneyTransaction` created from this receipt |
| `failure_code` | string(60) | No | Error code if processing failed/quarantined |
| `failure_reason_safe` | string(500) | No | Safe error description (no sensitive PII or salary breakdown) |
| `received_at` | timestamptz | Yes | Timestamp received |
| `processed_at` | timestamptz | No | Timestamp processing completed |
| `correlation_id` | string(128) | Yes | Correlation ID |

**Indexes & Constraints**:
- `UNIQUE (source_event_id)`
- `UNIQUE (source_module, source_record_type, source_record_reference, event_type)`
- `INDEX idx_source_receipt_status (status)`

---

### 5. SourcePostingLink

Read-only link establishing lineage between a Finance `MoneyTransaction` and an ingested source posting.

| Field | Type | Required | Notes |
|---|---|---:|---|
| `id` | UUID | Yes | Primary Key |
| `transaction_id` | UUID | Yes | FK to `MoneyTransaction` |
| `source_event_receipt_id` | UUID | Yes | FK to `SourceEventReceipt` |
| `source_module` | enum | Yes | `FEES` or `STAFF_SALARY` |
| `source_record_type` | string(60) | Yes | Source entity name |
| `source_record_reference` | string(128) | Yes | Source entity ID/reference |
| `source_event_type` | string(80) | Yes | Source event identifier |
| `source_status` | string(40) | Yes | Source transaction status (`POSTED` / `REVERSED`) |
| `source_amount` | decimal(14,2) | Yes | Amount in source record |
| `source_timestamp` | timestamptz | Yes | Timestamp source transaction was committed |
| `received_at` | timestamptz | Yes | Timestamp ingested |
| `data_as_of` | timestamptz | Yes | Timestamp representing source data freshness |

**Indexes & Constraints**:
- `UNIQUE (transaction_id)`
- `UNIQUE (source_event_receipt_id)`
- `INDEX idx_source_link_ref (source_module, source_record_reference)`

---

### 6. CorrectionLink (Reversal Link)

Explicit relationship model connecting an original manual transaction to its reversal transaction and optional replacement transaction.

| Field | Type | Required | Notes |
|---|---|---:|---|
| `id` | UUID | Yes | Primary Key |
| `original_transaction_id` | UUID | Yes | FK to `MoneyTransaction` being corrected |
| `reversal_transaction_id` | UUID | Yes | FK to `MoneyTransaction` executing reversal |
| `replacement_transaction_id` | UUID | No | FK to `MoneyTransaction` representing revised record (if money movement occurred) |
| `reason` | string(500) | Yes | Mandatory explanation for correction |
| `actor_user_id` | UUID | Yes | FK to user who initiated correction |
| `created_at` | timestamptz | Yes | Timestamp correction was recorded |

**Indexes & Constraints**:
- `UNIQUE (original_transaction_id)`
- `UNIQUE (reversal_transaction_id)`
- `UNIQUE (replacement_transaction_id)`
- `CHECK (original_transaction_id != reversal_transaction_id)`
- `CHECK (replacement_transaction_id IS NULL OR (replacement_transaction_id != original_transaction_id AND replacement_transaction_id != reversal_transaction_id))`

---

### 7. SourceSyncCheckpoint

Tracks sync status and data freshness for external source modules.

| Field | Type | Required | Notes |
|---|---|---:|---|
| `source_module` | enum | Yes | Primary Key (`FEES` or `STAFF_SALARY`) |
| `last_success_at` | timestamptz | Yes | Timestamp of last successful event or totals pull |
| `last_attempt_at` | timestamptz | Yes | Timestamp of last sync attempt |
| `status` | enum | Yes | `HEALTHY`, `DEGRADED`, `UNAVAILABLE` |
| `last_error_code` | string(60) | No | Error code if degraded/unavailable |
| `updated_at` | timestamptz | Yes | Checkpoint update timestamp |

---

### 8. SourceReconciliationRun

Audit record of automated or manual reconciliation checks comparing Finance source-linked totals against source module posted totals.

| Field | Type | Required | Notes |
|---|---|---:|---|
| `id` | UUID | Yes | Primary Key |
| `source_module` | enum | Yes | `FEES` or `STAFF_SALARY` |
| `academic_session_id` | UUID | Yes | Academics session checked |
| `period_start` | date | Yes | Start date of check period |
| `period_end` | date | Yes | End date of check period |
| `finance_gross_in` | decimal(14,2) | Yes | Finance total IN for source |
| `finance_gross_out` | decimal(14,2) | Yes | Finance total OUT for source |
| `finance_net` | decimal(14,2) | Yes | Finance net for source |
| `source_gross_in` | decimal(14,2) | Yes | Source module reported IN |
| `source_gross_out` | decimal(14,2) | Yes | Source module reported OUT |
| `source_net` | decimal(14,2) | Yes | Source module reported net |
| `difference_amount` | decimal(14,2) | Yes | Absolute difference between Finance and Source |
| `status` | enum | Yes | `MATCH`, `MISMATCH`, `SOURCE_UNAVAILABLE` |
| `data_as_of` | timestamptz | Yes | Data freshness timestamp |
| `checked_at` | timestamptz | Yes | Timestamp check ran |
| `correlation_id` | string(128) | Yes | Correlation ID |

---

### 9. FinanceRequest (Idempotency Record)

Prevents duplicate execution of HTTP write commands.

| Field | Type | Required | Notes |
|---|---|---:|---|
| `id` | UUID | Yes | Primary Key |
| `actor_user_id` | UUID | Yes | User submitting request |
| `idempotency_key` | string(128) | Yes | Header key value |
| `request_type` | enum | Yes | `CREATE_TRANSACTION`, `APPROVE`, `REJECT`, `REVERSE`, `CREATE_CATEGORY`, `CREATE_RULE`, `CREATE_EXPORT` |
| `request_hash` | string(64) | Yes | SHA-256 hash of request payload |
| `result_entity_type` | string(60) | No | Entity type created/updated |
| `result_entity_id` | UUID | No | Entity ID created/updated |
| `outcome_code` | integer | Yes | HTTP status code returned |
| `response_json` | jsonb | No | Cached response DTO |
| `created_at` | timestamptz | Yes | Creation timestamp |

**Indexes & Constraints**:
- `UNIQUE (actor_user_id, idempotency_key)`

---

### 10. ExportRecord

Tracks finance report export jobs, metadata, permission checks, and physical file references.

| Field | Type | Required | Notes |
|---|---|---:|---|
| `id` | UUID | Yes | Primary Key |
| `report_type` | enum | Yes | `MONEY_IN`, `MONEY_OUT_EXPENSES`, `CONSOLIDATED`, `STUDENT_FEE`, `STAFF_MONEY` |
| `format` | enum | Yes | `PDF` or `EXCEL` |
| `academic_session_id` | UUID | Yes | Report session filter |
| `date_from` | date | Yes | Report start date |
| `date_to` | date | Yes | Report end date |
| `filters` | jsonb | Yes | JSON payload of active report filters |
| `status` | enum | Yes | `QUEUED`, `PROCESSING`, `COMPLETED`, `FAILED`, `DENIED`, `EXPIRED` |
| `row_count` | integer | No | Total rows rendered in export |
| `totals_summary` | jsonb | No | Summary of gross in, gross out, reversals, net |
| `data_as_of` | timestamptz | No | Data freshness timestamp |
| `incomplete_data` | boolean | Yes | `true` if any source was degraded during query |
| `requested_by` | UUID | Yes | User who requested export |
| `requested_at` | timestamptz | Yes | Timestamp requested |
| `completed_at` | timestamptz | No | Timestamp export completed |
| `failure_code` | string(60) | No | Error code if export failed |
| `failure_reason_safe` | string(500) | No | Safe error description |
| `artifact_storage_key` | string(500) | No | Private storage reference path |
| `artifact_sha256` | string(64) | No | SHA-256 checksum of physical file |
| `artifact_size_bytes` | bigint | No | Physical file size in bytes |
| `expires_at` | timestamptz | No | Timestamp physical artifact is eligible for storage purge |

**Indexes & Constraints**:
- `INDEX idx_export_requested_by (requested_by)`
- `INDEX idx_export_status (status)`

---

### 11. FinanceAuditEvent

Append-only audit evidence for all financial operations, approvals, administrative changes, and sensitive access attempts.

| Field | Type | Required | Notes |
|---|---|---:|---|
| `id` | UUID | Yes | Primary Key |
| `actor_user_id` | UUID | No | User executing action (null for system jobs) |
| `actor_role_context` | string(80) | No | Primary role of user at time of action |
| `action` | string(80) | Yes | e.g., `TRANSACTION_RECORDED`, `TRANSACTION_APPROVED`, `TRANSACTION_REVERSED`, `EXPORT_REQUESTED`, `EXPORT_DOWNLOADED` |
| `affected_entity_type` | string(60) | Yes | Entity name (e.g., `MoneyTransaction`, `ExportRecord`) |
| `affected_entity_id` | UUID | Yes | ID of affected entity |
| `transaction_id` | UUID | No | Linked `MoneyTransaction` ID if applicable |
| `student_id` | UUID | No | Optional student reference |
| `staff_id` | UUID | No | Optional staff reference |
| `amount` | decimal(14,2) | No | Transaction amount (aggregate level only) |
| `before_state` | jsonb | No | Safe previous state summary (no sensitive salary breakdown) |
| `after_state` | jsonb | No | Safe updated state summary |
| `reason` | string(500) | No | Business reason provided |
| `source_reference` | string(128) | No | Source entity reference if source-linked |
| `outcome` | enum | Yes | `SUCCESS`, `DENIED`, `VALIDATION_FAILED`, `ERROR` |
| `correlation_id` | string(128) | Yes | Tracing correlation ID |
| `occurred_at` | timestamptz | Yes | Timestamp of action |

**Indexes & Constraints**:
- `INDEX idx_fin_audit_tx (transaction_id)`
- `INDEX idx_fin_audit_entity (affected_entity_type, affected_entity_id)`
- `INDEX idx_fin_audit_actor (actor_user_id)`
- `INDEX idx_fin_audit_time (occurred_at)`

---

## Derived Read Models

### FinanceReportView (In-Memory DTO)

Aggregated presentation model used uniformly by the web UI and PDF/Excel export renderers.

```typescript
interface FinanceReportView {
  reportType: 'MONEY_IN' | 'MONEY_OUT_EXPENSES' | 'CONSOLIDATED' | 'STUDENT_FEE' | 'STAFF_MONEY';
  academicSessionId: string;
  sessionName: string;
  dateFrom: string; // YYYY-MM-DD
  dateTo: string;   // YYYY-MM-DD
  filtersApplied: Record<string, unknown>;
  dataAsOf: string; // ISO 8601
  incompleteDataWarning: boolean;
  degradedSources: string[];
  summary: {
    totalGrossIn: string;       // "150000.00"
    totalGrossOut: string;      // "45000.00"
    totalReversalsIn: string;   // "0.00"
    totalReversalsOut: string;  // "5000.00"
    totalNetIn: string;         // "150000.00"
    totalNetOut: string;        // "40000.00"
    netCashFlow: string;        // "110000.00"
    currency: 'PKR';
    totalRows: number;
  };
  rows: FinanceReportRow[];
}

interface FinanceReportRow {
  transactionId: string;
  transactionReference: string;
  transactionDate: string;
  direction: 'IN' | 'OUT';
  originType: 'MANUAL' | 'FEES' | 'STAFF_SALARY';
  categoryName: string;
  amount: string;
  paymentMethod: 'CASH' | 'BANK_TRANSFER' | 'CHEQUE' | 'OTHER';
  status: 'POSTED' | 'REVERSED';
  isReversal: boolean;
  partyReference?: string;       // Payer name, Payee/Vendor, or anonymized staff reference
  description?: string;
  externalReference?: string;
  sourceRecordReference?: string;
  studentDetails?: {             // Gated by finance.student_fee.view
    studentId: string;
    studentName: string;
    admissionNumber: string;
    className: string;
  };
  staffDetails?: {               // Gated by staff.salary.view
    staffId: string;
    staffName: string;
    employeeCode: string;
    designation: string;
  };
}
```

---

## State Transition Rules

```text
[Manual Record Created]
       │
       ├── Amount < Threshold ──> [POSTED] ──(Correction Command)──> [REVERSED] (Original)
       │                                                                └──> [POSTED] (Reversal Tx)
       │                                                                └──> [PENDING/POSTED] (Replacement Tx)
       │
       └── Amount >= Threshold ─> [PENDING] ──(Approve)──> [POSTED] ──> [REVERSED] (via Correction)
                                       │
                                       └──(Reject)───> [REJECTED] (Terminal)

[Source Event Ingested]
       │
       ├── EventType = *.posted ───> [POSTED] ──(Source Reversal Event)──> [REVERSED] (Original)
       │                                                                    └──> [POSTED] (Reversal Tx)
       │
       └── EventType = *.reversed ─> [QUARANTINED] (If original missing)
```

1. **`PENDING`**: Can transition to `POSTED` (via approval) or `REJECTED` (via rejection).
2. **`POSTED`**: Immutable. Can transition to `REVERSED` only via explicit correction command or ingested source reversal.
3. **`REJECTED`**: Terminal state. Cannot be approved, edited, or reversed.
4. **`REVERSED`**: Terminal state. Cannot be re-reversed or edited.
5. **Reversal Transactions (`transaction_kind = REVERSAL`)**: Created in `POSTED` state; cannot be reversed.
