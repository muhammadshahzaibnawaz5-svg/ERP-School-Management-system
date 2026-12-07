# Data Model: Fee Collection and Adjustments

**Feature**: `specs/013-fee-collection-adjustments`  
**Date**: 2026-12-05  
**Source spec**: [spec.md](./spec.md)

## Design Principles

- Billing (FEE-01–FEE-04) owns challans and challan lines. Collection owns payments, allocations, adjustments, receipts, reversals, history, and collection audit events.
- Dues are derived, not stored as an editable balance. A due item is an issued, non-void billing challan line.
- Financial records are immutable. Corrections use status changes plus append-only reversal/history records; no deletion or silent overwrite.
- Every monetary value is `decimal(14,2)` in PKR. Percentages are `decimal(5,2)` from 0.00 to 100.00.
- Foreign identities (student, class, session, user, school) are referenced by ID; printable documents store display snapshots for historical integrity.
- All writes are transactional and all sensitive actions append audit and history events.

## Derived Read Models

### FeeDueItem (derived, not persisted)

A projection over an issued, non-void `challanLineId`.

| Field | Type | Notes |
|---|---|---|
| id | UUID | Equals `challanLineId` |
| challanId | UUID | Billing challan |
| challanNumber | string | Snapshot from billing |
| studentId | UUID | |
| academicSessionId | UUID | |
| classId | UUID | |
| studentName | string | Display snapshot |
| className | string | Display snapshot |
| feeTypeId | UUID | |
| feeTypeName | string | Display snapshot |
| chargeDescription | string | Fee type name or line description |
| originalAmount | decimal(14,2) | Challan line amount |
| adjustedAmount | decimal(14,2) | Sum of approved, non-reversed target applications |
| paidAmount | decimal(14,2) | Sum of allocations from POSTED payments |
| outstandingAmount | decimal(14,2) | `max(0, original - adjusted - paid)` |
| dueDate | date | From challan |
| billingPeriodStart / End | date | From billing |
| settlementStatus | enum | `UNPAID`, `PARTIALLY_SETTLED`, `SETTLED_BY_PAYMENT`, `SETTLED_BY_ADJUSTMENT`, `OVERDUE`, `VOIDED` |
| isOverdue | boolean | Outstanding > 0 and due date passed |
| currency | string | `PKR` |

**Derivation**:
- `paid = SUM(FeePaymentAllocation.amount WHERE FeePayment.status = POSTED)`
- `adjusted = SUM(FeeAdjustmentTarget.applied_amount WHERE FeeAdjustmentRequest.status = APPROVED)`
- `outstanding = max(0, original_amount - adjusted - paid)`
- A voided challan is excluded from collectible totals and shown only in history.

### StudentFeeStatement (derived)

Per student and academic session: opening balance, due items, total charges, total approved adjustments, total successful payments, total reversals, closing balance, receipts, and status counts. Staff see this through `fee.history.view`; students/parents see the restricted `ParentFeeStatement` projection.

## Persisted Entities

### 1. FeeStudentAccount

Concurrency anchor; does not store a balance.

| Field | Type | Required | Notes |
|---|---|---:|---|
| id | UUID | Yes | PK |
| student_id | UUID | Yes | |
| academic_session_id | UUID | Yes | |
| lock_version | bigint | Yes | Incremented on financial writes |
| created_at | timestamptz | Yes | |
| updated_at | timestamptz | Yes | |

**Uniqueness**: `UNIQUE(student_id, academic_session_id)`.

### 2. FeePayment

| Field | Type | Required | Notes |
|---|---|---:|---|
| id | UUID | Yes | PK |
| student_id | UUID | Yes | |
| academic_session_id | UUID | Yes | Session-scoped payment |
| amount | decimal(14,2) | Yes | > 0.00 |
| method | enum | Yes | `CASH`, `BANK_TRANSFER`, `CHEQUE` |
| payment_reference | string(120) | Conditional | Required for bank transfer/cheque; normalized for uniqueness |
| received_at | timestamptz | Yes | Actual receipt date/time; future dates rejected |
| collector_user_id | UUID | Yes | From authenticated principal, not client input |
| status | enum | Yes | `POSTED`, `REVERSED` |
| idempotency_key | string(128) | Yes | Unique |
| business_fingerprint | string(64) | Yes | Hash of student, amount, method, reference |
| posted_at | timestamptz | Yes | |
| reversed_at | timestamptz | No | |
| reversed_by | UUID | No | |
| created_at | timestamptz | Yes | |

**Constraints**:
- `UNIQUE(idempotency_key)`.
- Partial unique index on `(method, payment_reference)` where method in (`BANK_TRANSFER`, `CHEQUE`) and status = `POSTED`.
- `CHECK(amount > 0)`.
- `CHECK(method = 'CASH' OR payment_reference IS NOT NULL AND length(trim(payment_reference)) > 0)`.
- Reversal fields required when status = `REVERSED`.

### 3. FeePaymentAllocation

| Field | Type | Required | Notes |
|---|---|---:|---|
| id | UUID | Yes | PK |
| payment_id | UUID | Yes | FK to FeePayment |
| challan_id | UUID | Yes | Billing challan reference |
| challan_line_id | UUID | Yes | Due item identity |
| amount | decimal(14,2) | Yes | > 0.00 |
| allocated_at | timestamptz | Yes | |

**Constraints**:
- `UNIQUE(payment_id, challan_line_id)`.
- `CHECK(amount > 0)`.
- Sum of allocations for a payment must equal payment amount (enforced in transaction).
- Allocations are never edited or deleted; reversal changes the parent payment status.

### 4. FeeReceipt

| Field | Type | Required | Notes |
|---|---|---:|---|
| id | UUID | Yes | PK |
| receipt_number | string(30) | Yes | Default `RCP-<AcademicYear>-<Sequential>`; Settings may configure the format with a safe fallback |
| payment_id | UUID | Yes | One receipt per payment |
| student_id | UUID | Yes | |
| academic_session_id | UUID | Yes | |
| student_name_snapshot | string(200) | Yes | |
| student_identifier_snapshot | string(100) | Yes | |
| class_name_snapshot | string(100) | Yes | |
| session_label_snapshot | string(50) | Yes | |
| amount | decimal(14,2) | Yes | |
| method | enum | Yes | |
| payment_reference | string(120) | No | |
| collector_name_snapshot | string(200) | Yes | |
| received_at | timestamptz | Yes | |
| issued_at | timestamptz | Yes | |
| remaining_balance_at_issue | decimal(14,2) | Yes | |
| school_name_snapshot | string(200) | Yes | |
| school_address_snapshot | string(500) | No | |
| school_logo_snapshot_url | string(500) | No | |
| status | enum | Yes | `ISSUED`, `VOID` |
| voided_at | timestamptz | No | |
| voided_by | UUID | No | |
| void_reason | string(500) | No | |
| reversal_request_id | UUID | No | |
| created_at | timestamptz | Yes | |

**Constraints**:
- `UNIQUE(receipt_number)`.
- `UNIQUE(payment_id)`.
- `CHECK(status <> 'VOID' OR (voided_at IS NOT NULL AND voided_by IS NOT NULL AND void_reason IS NOT NULL))`.
- Financial and display fields immutable after insert; only void metadata may change.

### 5. FeeReceiptLine

Immutable snapshot of each allocation shown on the receipt.

| Field | Type | Required | Notes |
|---|---|---:|---|
| id | UUID | Yes | PK |
| receipt_id | UUID | Yes | FK |
| challan_id | UUID | Yes | |
| challan_number_snapshot | string(30) | Yes | |
| challan_line_id | UUID | Yes | |
| fee_type_name_snapshot | string(120) | Yes | |
| amount | decimal(14,2) | Yes | |

**Constraints**: `UNIQUE(receipt_id, challan_line_id)`; amount > 0.

### 6. FeeReceiptSequence

| Field | Type | Required | Notes |
|---|---|---:|---|
| academic_year_label | string(20) | Yes | Composite PK |
| last_number | bigint | Yes | Transactional increment |
| updated_at | timestamptz | Yes | |

### 7. FeeReceiptPrint

| Field | Type | Required | Notes |
|---|---|---:|---|
| id | UUID | Yes | PK |
| receipt_id | UUID | Yes | FK |
| printed_by | UUID | Yes | |
| printed_at | timestamptz | Yes | |
| is_reprint | boolean | Yes | |
| idempotency_key | string(128) | No | Optional replay key |
| created_at | timestamptz | Yes | |

### 8. FeeAdjustmentRequest

| Field | Type | Required | Notes |
|---|---|---:|---|
| id | UUID | Yes | PK |
| student_id | UUID | Yes | |
| academic_session_id | UUID | Yes | |
| adjustment_type | enum | Yes | `DISCOUNT`, `CONCESSION`, `SCHOLARSHIP`, `WAIVER`, `CORRECTION` |
| value_type | enum | Yes | `FIXED`, `PERCENTAGE` |
| fixed_value | decimal(14,2) | Conditional | Required when `FIXED` |
| percentage_value | decimal(5,2) | Conditional | 0.00–100.00 when `PERCENTAGE` |
| reason | string(500) | Yes | |
| effective_from | date | Yes | Must cover each target billing period |
| effective_to | date | Yes | Must cover each target billing period |
| supporting_reference | string(200) | No | |
| status | enum | Yes | `PENDING`, `APPROVED`, `REJECTED`, `CANCELLED`, `REVERSED` |
| requester_user_id | UUID | Yes | |
| requested_at | timestamptz | Yes | |
| approval_decision_id | UUID | No | |
| calculated_amount | decimal(14,2) | No | Nominal total at decision |
| applied_amount | decimal(14,2) | No | Actual financial effect |
| idempotency_key | string(128) | Yes | Unique |
| business_key | string(64) | Yes | Hash of student, sorted targets, type, period, value |
| reversed_at | timestamptz | No | |
| reversed_by | UUID | No | |
| created_at | timestamptz | Yes | |

**Constraints**:
- Exactly one of `fixed_value` / `percentage_value` is populated.
- `UNIQUE(idempotency_key)`.
- Partial unique index on `business_key` where status in (`PENDING`, `APPROVED`).
- Effective period must overlap/cover each target line's billing period.
- Only one `APPROVED` state transition; approvals are idempotent.

### 9. FeeAdjustmentTarget

| Field | Type | Required | Notes |
|---|---|---:|---|
| id | UUID | Yes | PK |
| adjustment_id | UUID | Yes | FK |
| challan_id | UUID | Yes | |
| challan_line_id | UUID | Yes | Due item |
| fee_type_name_snapshot | string(120) | Yes | |
| original_amount | decimal(14,2) | Yes | At request |
| base_outstanding_at_decision | decimal(14,2) | No | After posted payments |
| nominal_amount | decimal(14,2) | No | Before cap |
| already_applied_before | decimal(14,2) | No | Prior approved applications |
| applied_amount | decimal(14,2) | No | Actual effect |
| cap_reason | enum | No | `NONE`, `OUTSTANDING_LIMIT`, `PERCENTAGE_LIMIT` |
| created_at | timestamptz | Yes | |

**Uniqueness**: `UNIQUE(adjustment_id, challan_line_id)`.

### 10. FeeApprovalDecision

| Field | Type | Required | Notes |
|---|---|---:|---|
| id | UUID | Yes | PK |
| subject_type | enum | Yes | `ADJUSTMENT`, `PAYMENT_REVERSAL`, `ADJUSTMENT_REVERSAL` |
| subject_id | UUID | Yes | |
| decision | enum | Yes | `APPROVED`, `REJECTED` |
| approver_user_id | UUID | Yes | |
| approver_role_context | string(100) | No | |
| approval_limit_amount | decimal(14,2) | No | Limit at decision |
| decision_note | string(500) | Yes for rejection; recommended for approval | |
| resulting_balance_effect | decimal(14,2) | No | |
| decided_at | timestamptz | Yes | |

**Constraints**: `UNIQUE(subject_type, subject_id)`; approver must differ from requester; amount effect must not exceed limit.

### 11. FeeReversalRequest

| Field | Type | Required | Notes |
|---|---|---:|---|
| id | UUID | Yes | PK |
| target_type | enum | Yes | `PAYMENT`, `ADJUSTMENT` |
| target_id | UUID | Yes | |
| student_id | UUID | Yes | |
| academic_session_id | UUID | Yes | |
| amount | decimal(14,2) | Yes | Amount restored |
| reason | string(500) | Yes | Mandatory |
| requested_by | UUID | Yes | |
| requested_at | timestamptz | Yes | |
| status | enum | Yes | `PENDING`, `APPROVED`, `REJECTED`, `CANCELLED` |
| approval_decision_id | UUID | No | |
| completed_at | timestamptz | No | |
| idempotency_key | string(128) | Yes | Unique |

**Constraints**: `UNIQUE(idempotency_key)`; partial unique index on `(target_type, target_id)` where status in (`PENDING`, `APPROVED`); requester may not approve.

### 12. FeeHistoryEvent

Append-only student statement event.

| Field | Type | Required | Notes |
|---|---|---:|---|
| id | UUID | Yes | PK |
| student_id | UUID | Yes | |
| academic_session_id | UUID | Yes | |
| event_type | enum | Yes | `CHARGE`, `ADJUSTMENT_REQUESTED`, `ADJUSTMENT_APPROVED`, `ADJUSTMENT_REJECTED`, `ADJUSTMENT_REVERSED`, `PAYMENT_POSTED`, `PAYMENT_REVERSED`, `RECEIPT_ISSUED`, `RECEIPT_VOIDED`, `CORRECTION` |
| source_type | string(50) | Yes | |
| source_id | UUID | Yes | |
| amount | decimal(14,2) | No | Absolute effect |
| direction | enum | No | `DEBIT`, `CREDIT`, `NEUTRAL` |
| before_balance | decimal(14,2) | No | |
| after_balance | decimal(14,2) | No | |
| actor_user_id | UUID/null | Yes | |
| occurred_at | timestamptz | Yes | |
| reason | string(500) | No | |
| decision_note | string(500) | No | |
| outcome | string(50) | Yes | |
| visibility | enum | Yes | `STAFF_ONLY`, `PARENT_VISIBLE` |
| linked_original_id | UUID | No | |
| linked_replacement_id | UUID | No | |
| correlation_id | string(100) | No | |

**Rules**: append-only; no update/delete. Parent queries filter `visibility = PARENT_VISIBLE` and never select internal notes or approver identities.

### 13. FeeCollectionAuditEvent

Append-only security/accountability record.

| Field | Type | Required | Notes |
|---|---|---:|---|
| id | UUID | Yes | PK |
| actor_user_id | UUID/null | Yes | |
| actor_role_context | string(100) | No | |
| action | string(80) | Yes | e.g. `PAYMENT_POSTED`, `RECEIPT_VOIDED`, `ADJUSTMENT_APPROVED`, `HISTORY_VIEWED`, `AUDIT_VIEWED` |
| affected_entity_type | string(50) | Yes | |
| affected_entity_id | UUID | Yes | |
| student_id | UUID | No | |
| amount | decimal(14,2) | No | |
| before_balance | decimal(14,2) | No | |
| after_balance | decimal(14,2) | No | |
| reason | string(500) | No | |
| approval_reference | UUID | No | |
| outcome | string(50) | Yes | |
| correlation_id | string(100) | No | |
| occurred_at | timestamptz | Yes | |

**Rules**: append-only; no secrets or excessive PII; audit-evidence reads append `AUDIT_VIEWED`, and staff history reads append `HISTORY_VIEWED`.

### 14. FeeChallanPaymentState

Collection-owned projection consumed by billing's void guard.

| Field | Type | Required | Notes |
|---|---|---:|---|
| challan_id | UUID | Yes | PK |
| student_id | UUID | Yes | |
| academic_session_id | UUID | Yes | |
| has_posted_payments | boolean | Yes | |
| posted_payment_count | int | Yes | |
| last_payment_at | timestamptz | No | |
| updated_at | timestamptz | Yes | |

Updated in the same transaction as payment posting/reversal. Billing reads it through the collection contract; no direct table access.

## Adjustment Calculation Algorithm

At approval, under the student account lock:

1. Load the target challan lines from billing and verify issued/non-void.
2. `post_payment_base = max(0, original_amount - posted_payment_allocations)`.
3. `sum_pct = min(100.00, sum of approved percentage rates for the line including the new request)`.
4. `percentage_total = round(post_payment_base * sum_pct / 100, 2)`.
5. `fixed_total = sum of approved fixed values for the line including the new request`.
6. `defined_order_total = min(post_payment_base, percentage_total + fixed_total)`.
7. `already_applied = sum of applied amounts from approved, non-reversed adjustments for the line`.
8. `allowed_increment = max(0, defined_order_total - already_applied)`.
9. `applied_amount = min(nominal_amount_of_new_request, allowed_increment)`.
10. Record `nominal_amount`, `base_outstanding_at_decision`, `already_applied_before`, `applied_amount`, and `cap_reason`. If `applied_amount` is zero, reject the approval with a clear over-adjustment error.
11. The request total and approval limit use the sum of applied target amounts.

This preserves prior approved applications and enforces percentage-first, fixed-second totals without rewriting history.

## Relationships

- FeeStudentAccount 1..* FeePayment (by student/session).
- FeePayment 1..* FeePaymentAllocation.
- FeePayment 1..1 FeeReceipt.
- FeeReceipt 1..* FeeReceiptLine.
- FeeReceipt 1..* FeeReceiptPrint.
- FeeAdjustmentRequest 1..* FeeAdjustmentTarget.
- FeeAdjustmentRequest 0..1 FeeApprovalDecision.
- FeeReversalRequest 0..1 FeeApprovalDecision.
- FeePayment/FeeAdjustmentRequest 1..* FeeHistoryEvent (by source).
- All sensitive actions 1..* FeeCollectionAuditEvent.

## State Transitions

### FeePayment
`POSTED -> REVERSED` (authorized reversal only). `REVERSED` is terminal; the row and allocations remain.

### FeeAdjustmentRequest
`PENDING -> APPROVED | REJECTED | CANCELLED`; `APPROVED -> REVERSED`; `REJECTED`, `CANCELLED`, `REVERSED` terminal.

### FeeReceipt
`ISSUED -> VOID` (only through payment reversal). `VOID` terminal; number never reused.

### FeeReversalRequest
`PENDING -> APPROVED | REJECTED | CANCELLED`; `APPROVED` completes the reversal and is terminal.

## Validation and Index Summary

- Money: `> 0`, two-decimal precision, PKR only; zero/negative/over-precision rejected.
- Date/time: valid, `received_at` not in the future; effective period covers target billing periods.
- Referential integrity: student/session/class/challan line must exist and match; voided challans and settled lines rejected.
- Payment amount equals sum of allocations; no allocation exceeds line outstanding; no overpayment.
- Adjustment nominal/applied amount never exceeds target outstanding; no negative balance.
- Approval: requester ≠ approver; role and limit checked server-side; idempotent decisions.
- Duplicate: unique idempotency keys, receipt number, posted bank/cheque reference via partial unique index, adjustment business key, reversal target.
- Indexes: `(student_id, academic_session_id, status)` on payments, `(challan_line_id, status)` on allocations, `(student_id, academic_session_id, occurred_at)` on history, `(student_id, academic_session_id, status)` on adjustments, `(challan_id)` on payment-state projection.

## Migration Notes

- Migration `0013_fee_collection_adjustments` creates enums, tables, constraints, indexes, and outbox support in dependency order.
- Add immutability triggers for receipt financial/display columns, payment financial columns, and receipt lines; allow only documented status/void metadata updates.
- Add append-only triggers for history and audit tables.
- No billing table changes. Backfill none. Rollback only before production data; otherwise forward-fix.
