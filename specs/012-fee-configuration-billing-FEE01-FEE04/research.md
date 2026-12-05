# Research: Fee Configuration and Billing (FEE-01–FEE-04)

**Date**: 2026-12-05  
**Feature**: `specs/012-fee-configuration-billing/spec.md`

## 1. Effective-Dated Fee Amount Changes

- **Decision**: Model fee type amounts as versioned records (`FeeTypeAmountVersion`) with `effectiveFrom` date and optional `effectiveTo` (derived/closed by next version). The current/default amount is the latest active version effective on or before the relevant date.
- **Rationale**: Satisfies FR-003 (future effective date, historical records retain original amounts) and Constitution VI (no silent rewrite of history). Student fee records/challans snapshot the resolved amount at generation time.
- **Alternatives considered**:
  - Overwrite `amount` on FeeType: rejected (destroys history).
  - Store effective date only on FeeType without versions: rejected (cannot represent multiple scheduled changes/auditably).
  - Copy amount into every record only with no version table: insufficient for configuration audit and future scheduling.

## 2. Immutable Issued Records

- **Decision**: Use two-layer immutability. Application layer exposes no update/delete endpoints for issued StudentFeeRecord/Challan fields. Persistence layer enforces via DB trigger/constraint preventing UPDATE of immutable columns and preventing DELETE for issued/void rows (except never; rows remain). Allowed transitions are narrow: StudentFeeRecord `active -> withdrawn` or `active -> superseded` metadata only; Challan `issued -> void` via controlled void command that sets void metadata fields only.
- **Rationale**: Constitution VI requires historical integrity; FR-008/FR-014 require immutability. DB-level guard protects against application bugs.
- **Alternatives considered**:
  - Application-only immutability: rejected (insufficient defense).
  - Soft-delete rows: rejected (would hide history).
  - Event sourcing only: rejected as unnecessary complexity for this scope.

## 3. Challan Numbering Under Concurrency

- **Decision**: Use a `ChallanSequence` row per academic year/scope with transactional increment (`SELECT ... FOR UPDATE`) or DB sequence plus formatted number; store final `challan_number` with unique constraint. Format `CHL-<AcademicYear>-<Sequential>` zero-padded (6 digits). Numbers are never reused, including voided/replacement challans.
- **Rationale**: FR-012 requires unique, sequential, never-reused number. Transactional allocation prevents gaps/duplicates under concurrent billing runs; unique constraint is final guard.
- **Alternatives considered**:
  - Timestamp-based number only: rejected (collision risk under concurrency; not clearly sequential).
  - UUID: rejected (not human-readable/sequential per requirement).
  - App-memory counter: rejected (not safe across instances/restarts).

## 4. Billing Run Idempotency and Duplicate Prevention

- **Decision**: Create a `BillingRun` record (idempotency key derived from actor + scope + academic session + frequency + billing period + fee type selection hash + due date). Within a transaction chunk, check for existing active challan by unique business key (`student_id`, `academic_session_id`, `billing_period_key`, `frequency`, `fee_type_set_hash` or normalized line signature) before insert. DB unique constraint on active-challan business key enforces race safety. Duplicates are reported as skipped; no second active challan created.
- **Rationale**: FR-015/SC-005 require zero duplicate active challans; Constitution VII requires race-condition handling.
- **Alternatives considered**:
  - Pre-check only: rejected (race window).
  - Unique on student+period only: too strict when different fee type sets are legitimately separate (not in this scope) but we use frequency+period+student+active status to match clarified rule.
  - Blanket lock on whole billing run: rejected (hurts throughput).

## 5. Void-and-Reissue Correction Model

- **Decision**: Correction is a single authorized command `voidAndReissueChallan` executed atomically: validate original is issued/active, require reason, mark original `void` with void metadata, generate new challan with new number and `original_challan_id` link, copy corrected line items as new immutable lines, write audit events for void and issue. No in-place edit.
- **Rationale**: Clarification Q1/FR-014/FR-015. Preserves audit trail and immutability.
- **Alternatives considered**:
  - Editable challan: rejected.
  - Separate void then manual recreate without linkage: rejected (loses linkage/increases error).
  - Void only with no reissue in scope: rejected by clarification.

## 6. Pro-ration for Mid-Session Transfer

- **Decision**: Pro-rate by calendar days: `prorated = round_to_currency(period_amount * remaining_days / total_days_in_period)`. `remaining_days` counts from transfer effective date through period end (inclusive/exclusive rule fixed in domain; default inclusive start day). Store calculation inputs on the fee record line for auditability.
- **Rationale**: Assumption in spec; makes result deterministic and testable.
- **Alternatives considered**:
  - Monthly flat proration: rejected (less fair/ambiguous).
  - No proration: rejected (businessly unfair).
  - Manual amount entry: rejected (error-prone, weak audit).

## 7. Frequency-to-Period Calculation

- **Decision**: One billing run selects one frequency and one period. Amount rules:
  - Monthly fee, Monthly run: 1 × monthly amount.
  - Monthly fee, Quarterly run: 3 × monthly amount.
  - Monthly fee, Annual run: 12 × monthly amount (or session months count; default 12, configurable later only via requirements change).
  - Quarterly fee, Quarterly run: 1 × quarterly amount.
  - Annual fee, Annual run: 1 × annual amount.
  - One-time fee, One-time run: 1 × one-time amount; only once per student per session.
  Unsupported combinations are rejected with validation error.
- **Rationale**: Clarification Q5/FR-016; deterministic and testable.
- **Alternatives considered**:
  - Mixed-frequency billing run: rejected by clarification.
  - Arbitrary date-range proration engine: rejected (over-scope/complex).

## 8. Due Date Behavior

- **Decision**: Due date is a required billing-run input selected by Accountant/Billing Clerk; stored on BillingRun and copied to each generated challan. No automatic due-date calculation in this scope.
- **Rationale**: Clarification Q2/FR-011/FR-013.
- **Alternatives considered**:
  - End-of-period automatic due date: rejected.
  - Issue-date + configured offset: rejected (adds config scope).

## 9. Permission Mapping

- **Decision**: Map actions to ROL-managed permission codes (names finalized during implementation against existing catalog): Fee Admin gets fee-type and class-assignment manage/view; Accountant/Billing Clerk gets billing generate, challan view, void/reissue; read-only roles get scoped view permissions. All checks server-side.
- **Rationale**: Clarification Q3/FR-019; Constitution III/IV.
- **Alternatives considered**:
  - Single combined role: rejected (weak separation of duties).
  - Client-only hiding: rejected.

## 10. Integration Boundaries

- **Decision**: Consume read contracts/events: Academics (sessions/classes), Students (enrollment/transfer/withdrawal), Settings (school profile), Identity/Roles (authz). Fee module owns no copies of foreign records except immutable references/identifiers and snapshot fields required on challan (student name/ID/class, school profile snapshot) for historical document integrity.
- **Rationale**: Constitution II and VI; challan must remain readable even if source display fields later change.
- **Alternatives considered**:
  - Live-join everything at render time: rejected for issued challan historical integrity.
  - Duplicate full source tables: rejected.

## 11. Migration & Rollback

- **Decision**: Single forward migration `0012_fee_configuration_billing` creates tables, constraints, indexes, and audit table. Rollback is drop of new tables only if no production data exists; after production use, rollback uses forward-fix migration (no destructive down migration).
- **Rationale**: Constitution IX and financial/audit integrity.
- **Alternatives considered**:
  - Destructive down migration in production: rejected.

## Resolved Clarifications

No remaining NEEDS CLARIFICATION items. All Phase 0 unknowns resolved.