# Phase 0 Research: Finance Tracking and Money Recording

**Feature Branch**: `015-finance-tracking`  
**Date**: 2026-12-07  
**Spec**: [spec.md](./spec.md)  
**Plan**: [plan.md](./plan.md)  

## 1. Source Integration Pattern & Module Separation

### Decision
Finance consumes posted transactions and reversals from Fees (FEE-01..FEE-08) and Staff & Salary (STF-01..STF-04) via asynchronous domain events and transactional outbox/inbox processing. Finance does not directly query or write source-module database tables. Source modules retain full ownership of billing, payments, receipts, refunds, payroll, payslips, and staff compensation details. Finance provides a read-only projection of source money movements and consolidated reporting.

### Rationale
- **Module Ownership**: Aligns with Constitution Principle II (Module Ownership and Separation) and `modules.md` (Finance — Money Tracking). Source modules own their domain state; Finance owns consolidated money tracking.
- **Data Integrity & Coupling**: Querying source tables directly would tie Finance to internal source schema representations and risk reads during uncommitted or intermediate states. Event-driven outbox delivery ensures source transactions are posted and committed before Finance ingests them.
- **Auditability**: Ingesting explicit event payloads with unique source references creates a clear, audit-provable lineage between source postings and consolidated finance views.

### Alternatives Considered
- *Direct Cross-Module Database Queries / Joins*: Rejected because it breaks domain boundaries, creates tight schema coupling, complicates session-scoped reporting across modules, and risks reading unposted draft records.
- *Synchronous API Calls during Source Writes*: Rejected because a failure in Finance would block source business operations (e.g., failing a student fee payment or payroll posting if Finance ingestion fails).

---

## 2. Ingestion Integrity, Exactly-Once Processing, and Idempotency

### Decision
Source events are received through a dedicated `SourceEventReceipt` inbox table. Finance uses a composite unique constraint `(source_module, source_record_type, source_record_reference, event_type)` alongside the global `source_event_id` unique constraint. The inbox ingestion, transaction record creation, and source posting link creation execute within a single database transaction.

### Rationale
- **Exactly-Once Guarantee**: Network retries or duplicate event publishes from source outboxes are safely deduplicated at the database constraint level.
- **Atomicity**: The transaction guarantees that Finance never creates a source event receipt without creating the corresponding `MoneyTransaction` and `SourcePostingLink`, ensuring zero lost postings or orphan receipts.
- **Idempotent Response**: Re-delivering an already processed event returns `PROCESSED` without duplicating financial entries.

### Alternatives Considered
- *In-Memory Deduplication*: Rejected because process restarts or horizontal scaling would allow duplicate ingestion.
- *At-Least-Once without Database Guards*: Rejected because it leads to duplicate financial totals, corrupting reports and violating SC-004.

---

## 3. Manual Recording & Correction Model

### Decision
Posted transactions in Finance are strictly immutable. Corrections to posted manual transactions are performed via an explicit, atomic correction command that creates a linked reversal transaction (direction opposite, amount equal, `transaction_kind = REVERSAL`) and, when the money movement still occurred, a linked replacement transaction (`transaction_kind = STANDARD`). Reversals require a mandatory reason. Reversals of manual transactions below threshold execute immediately; replacements above threshold enter `PENDING` approval status.

### Rationale
- **Immutable Financial Trail**: Satisfies Constitution Principle VI (Immutable Auditability) and FR-004. In-place edits, direct balance adjustments, or silent deletions are forbidden.
- **Defensible Accounting Practice**: Atomic linkage via `CorrectionLink` preserves the original transaction, documents the reversal reason, and links the replacement, ensuring full audit traceability.
- **Approval Consistency**: Replacement transactions represent new manual money movements and must follow standard approval rules based on snapshot thresholds.

### Alternatives Considered
- *In-Place Updates with Audit Logs*: Rejected because updating financial rows breaks historical statement integrity and violates explicit spec requirements.
- *Partial Reversals*: Rejected as specified in Scope Boundaries; partial adjustments add unnecessary complexity and risk uncalibrated chain dependencies. Reversal must be full; any revised amount belongs in the replacement.

---

## 4. Approval Threshold Resolution, Snapshotting, and Self-Approval Prevention

### Decision
Approval rules are configured with scope (DIRECTION or CATEGORY), threshold amount, required permission, and effective date range. At transaction submission, Finance resolves the most specific active rule (CATEGORY takes precedence over DIRECTION; latest effective date takes precedence) and snapshots the rule ID, threshold, scope, and required permission onto `MoneyTransaction.approval_rule_snapshot`. Approvals check that `actor_user_id != created_by` (server-enforced) and that the actor holds `finance.transaction.approve`.

### Rationale
- **Historical Integrity**: Snapshotting prevents retroactive rule edits from altering the approval requirements of historical or pending transactions.
- **Strict Separation of Duties**: Server-side self-approval checks prevent staff from recording and approving their own financial entries, fulfilling FR-003 and SC-003.
- **Determinism**: Specific precedence rules prevent ambiguous threshold resolution when overlapping rules exist.

### Alternatives Considered
- *Dynamic Rule Evaluation at Approval Time*: Rejected because changing a rule threshold while a transaction is pending could cause state inconsistencies or bypass expected approvals.
- *Client-Side Self-Approval Hiding Only*: Rejected because UI controls can be bypassed; authorization MUST be enforced on the API server.

---

## 5. Category Architecture (Manual vs Source-Owned Categories)

### Decision
Finance manages `MoneyCategory` entities categorized by direction (`IN` or `OUT`) and origin type (`MANUAL` or `SOURCE_OWNED`). Source-owned categories (e.g., `STUDENT_FEE_COLLECTION`, `STUDENT_FEE_REFUND`, `STAFF_PAYROLL`) are system-seeded, mapped to source event types, and protected against manual selection or user edits. Manual categories (e.g., `RENT`, `UTILITIES`, `AIR_CONDITIONING`, `DONATIONS`) are managed by authorized finance administrators and enforced via normalized unique name checks (`(direction, normalized_name)`).

### Rationale
- **Prevent Manual Pollution**: Protecting source-owned categories prevents users from manually recording pseudo-fee or pseudo-payroll transactions, maintaining clean separation.
- **Reporting Clarity**: Strict category normalization prevents near-duplicate categories (e.g., "Rent" vs "RENT ") from distorting report grouping and search.
- **Rule Scoping**: Scoped categories allow fine-grained approval rules (e.g., lower approval threshold for Rent expenses than general repairs).

### Alternatives Considered
- *Free-Text Category Names*: Rejected because it leads to inconsistent reporting, typos, and broken threshold matching.
- *Shared Category Pool*: Rejected because manual entries could accidentally select internal source categories, confusing source reconciliation.

---

## 6. Report Contracts, Single-Session Scope, and Filter Constraints

### Decision
All five finance reports (Money-In, Money-Out/Expenses, Consolidated, Student Fee Tracking, Staff-Related Money Tracking) query a single, consistent reporting projection layer. Every query mandates `academic_session_id` and a valid date range (`date_from`, `date_to`). Cross-session reporting is explicitly forbidden in a single report view; cross-session analysis requires separate report executions.

### Rationale
- **Academic Session Isolation**: School financial cycles operate strictly within academic session boundaries. Mixing session data distorts term-based financial tracking.
- **Unified Query Path**: Screen views and export generators consume the exact same underlying SQL query and aggregation service, guaranteeing 100% data parity between on-screen data and PDF/Excel exports (SC-008).
- **Performance**: Mandating session and date range filters enables efficient database index utilization on `(academic_session_id, transaction_date)`.

### Alternatives Considered
- *Multi-Session Aggregation in V1*: Rejected per explicit spec scope exclusions; cross-session reconciliation introduces complex boundary definitions beyond V1 practical tracking.
- *Separate Queries for UI and Export*: Rejected because slight differences in query logic or default pagination between UI and export lead to data mismatches.

---

## 7. Export Engine Architecture (PDF/Excel Parity, Private Storage, Async Processing)

### Decision
Exports are executed via a background worker using PostgreSQL-backed job leasing (`ExportRecord`). PDF exports are generated using the existing shared document-rendering service (HTML template to PDF); Excel exports are generated using a thin `ExcelJS` adapter. Generated export files are saved to non-public, access-controlled local/object storage. Users download export files via signed, authorized API endpoints (`/finance/exports/{id}/download`). No public URLs are issued.

### Rationale
- **Scalability & Responsiveness**: Large reports (up to 10,000 rows) can take time to render. Asynchronous job execution prevents HTTP request timeouts and keeps the UI responsive (SC-007).
- **Security & Privacy**: Storing artifacts in non-public storage with signed download checks prevents unauthorized URL sharing, complying with Constitution Principle V (Privacy) and FR-032.
- **Export Parity**: Using unified DTO data sources for both PDF and Excel ensures identical summary totals, row counts, and filter header metadata (FR-012, SC-008).

### Alternatives Considered
- *Synchronous In-Memory PDF/Excel Stream*: Rejected because generating a 10,000-row PDF in an HTTP handler risks server memory spikes and gateway timeouts.
- *Public Storage Bucket Links*: Rejected due to severe data leakage risks; financial documents must never be publicly accessible.

---

## 8. Permissions, Redaction, and Privacy Boundaries

### Decision
Finance introduces granular permission keys (`finance.view`, `finance.transaction.record`, `finance.transaction.approve`, `finance.transaction.reverse`, `finance.category.manage`, `finance.approval_rule.manage`, `finance.student_fee.view`, `finance.staff_money.view`, `finance.audit.view`, `finance.reconciliation.view`). Export permission is granted separately for each report type (`finance.export.money_in`, `finance.export.money_out`, `finance.export.consolidated`, `finance.export.student_fee`, `finance.export.staff_money`). Detailed salary tracking requires the external `staff.salary.view` permission; without it, staff money reports display aggregated totals only without individual staff salary details.

### Rationale
- **Least-Privilege Access**: Satisfies Constitution Principle III. View access to general finance does not automatically grant export capability or sensitive salary visibility.
- **Report-Specific Export Control**: Fulfills explicit requirement FR-032 (5 separate export permissions). A user authorized to export Money-In cannot export Staff-Related Money unless explicitly granted `finance.export.staff_money`.
- **Privacy Protection**: Redacting individual staff salary breakdowns for users without `staff.salary.view` prevents unauthorized exposure of sensitive payroll details (FR-044).

### Alternatives Considered
- *Single Master Export Permission*: Rejected because it violates explicit spec FR-032 and least-privilege principles.
- *Client-Side Salary Redaction*: Rejected because unredacted payload data sent to the client can be inspected in network tools. Redaction MUST occur on the server.

---

## 9. Source Reconciliation & Stale Data Observability

### Decision
Finance maintains a `SourceSyncCheckpoint` tracking `last_success_at` and module status (`HEALTHY`, `DEGRADED`, `UNAVAILABLE`) for Fees and Staff & Salary. If a source is degraded or unreachable, reports display a prominent "Incomplete Data Warning" banner with the source name and `data_as_of` timestamp. Additionally, scheduled or on-demand `SourceReconciliationRun` jobs compare Finance source-linked totals against source-module posted totals for the session/period. Mismatches are flagged for investigation.

### Rationale
- **Data Integrity Observability**: Fulfills SC-005 and FR-048. Users making financial decisions must be explicitly warned if source postings are delayed or incomplete.
- **Audit Defensibility**: Persistent reconciliation run evidence proves that Finance data matches source system postings at specified audit checkpoints.

### Alternatives Considered
- *Blocking Reports on Source Degradation*: Rejected because users still need access to manual finance records and available source history even if a live source feed is temporarily lagging.
- *Silent Degradation*: Rejected because reporting incomplete totals as accurate creates severe financial misreporting.

---

## 10. Performance, Scaling, and Aggregation Strategy

### Decision
Database indexes are created on `(academic_session_id, transaction_date)`, `(category_id)`, `(source_module, source_record_reference)`, and `(status, direction)`. Aggregate queries use PostgreSQL native aggregation (`SUM`, `COUNT`) grouped by date/category/source. Report DTOs use cursor-based or offset pagination for on-screen tables (default 50 rows per page), while background export jobs stream database cursors directly into PDF/Excel renderers in chunks of 1,000 rows.

### Rationale
- **Scale Goals**: Meets performance criteria SC-007 (10,000-row report loads in UI within 30s; PDF/Excel export completes within 2 minutes).
- **Memory Optimization**: Cursor streaming during export prevents memory consumption from scaling linearly with row count.

### Alternatives Considered
- *In-Memory Filtering and Aggregation*: Rejected because pulling tens of thousands of raw transaction rows into Node.js memory for aggregation causes high garbage collection overhead and slow response times.

---

## 11. Data Retention, Backup, and Recovery

### Decision
Finance records (`MoneyTransaction`, `CorrectionLink`, `SourceEventReceipt`, `SourcePostingLink`, `ExportRecord`, `FinanceAuditEvent`, `SourceReconciliationRun`) are retained for a minimum of 10 years (or per school policy) in accordance with SC-017. Hard deletion is forbidden. Private export files are retained for an operational period (default 90 days), while export metadata and log entries remain permanently for 10 years. Database backups include all Finance tables and are tested via scheduled automated restore drills.

### Rationale
- **Regulatory Compliance**: Fulfills SC-017 and standard institutional audit requirements for financial document retention.
- **Operational Storage Management**: Retaining export metadata for 10 years preserves the audit trail while allowing large physical PDF/Excel files to be purged after 90 days (or re-generated on demand from the retained transaction data).

### Alternatives Considered
- *Indefinite File Storage*: Rejected due to unnecessary storage cost bloating over 10 years; export files can be regenerated from immutable transaction records if required.

---

## 12. Comprehensive Testing Strategy

### Decision
The implementation will be verified through a multi-tiered test suite before release:
1. **Unit/Domain Tests**: Category normalization, approval rule resolution, snapshotting, self-approval prevention logic, and state transition guards.
2. **Integration Tests (Testcontainers)**: PostgreSQL migration, constraint validation, transaction rollback, source inbox deduplication, and search/filter queries.
3. **Contract Tests**: Verification of OpenAPI endpoints and JSON Schema compliance for `finance-source-posting` and `finance-source-reconciliation`.
4. **Concurrency Tests**: Parallel source event delivery, simultaneous approval/reversal requests, and concurrent export generation jobs.
5. **E2E & Accessibility Tests (Playwright)**: Full workflow testing (manual record -> pending -> approval -> report -> export) and WCAG 2.1 AA compliance checks.
6. **Security/IDOR & Performance Tests**: Authorization bypass attempts, salary redaction checks, and 10,000-row export stress testing.

### Rationale
- **Quality Assurance**: Fulfills Constitution Principle VIII (Test-First Verification) and guarantees all 20 success criteria (SC-001..SC-020) are automatically validated.

---

## 13. Source Module Dependency & Release Gate Management

### Decision
The Finance module requires contracts with Fees (FEE-01..FEE-08) and Staff & Salary (STF-01..STF-04). 
- **Fees Refund Contract Gap**: Feature 013 (Fee Collection & Adjustments) explicitly excluded refund execution. The Finance spec includes fee refund tracking. The `finance-source-posting` contract specifies the `fees.refund.posted` event structure. If the Fees module does not emit refund events, Finance will ingest posted receipts and reversals while keeping refund ingestion ready as a release gate.
- **Staff & Salary Module Absence**: Staff & Salary has no active spec in the codebase. The `finance-source-posting` contract defines the exact payroll and staff payment events required. Staff-related money tracking in Finance will be gated until Staff & Salary provides compliance with this contract.

### Rationale
- **Clean Boundaries**: Finance defines its input contract clearly without waiting for or coupling to unbuilt internal implementations of external modules.
- **Graceful Release Gating**: Allows Finance manual recording, category management, general expenses, fee collection tracking, and reports to be deployed even if Staff & Salary is deployed in a later phase.

---

## 14. Currency, Calendar, and Time Zone Rules

### Decision
All monetary values are strictly `decimal(14,2)` formatted in Pakistani Rupee (PKR) as specified in Settings. Currency conversion and multi-currency support are explicitly excluded. All date calculations (e.g., transaction date validation, report filter ranges, data-as-of timestamps) use the school's configured time zone from Settings rather than server local time or UTC client time.

### Rationale
- **Consistency**: Eliminates date boundary skew where transactions recorded late at night are assigned to the wrong financial day due to UTC offset differences.
- **Financial Precision**: `decimal(14,2)` prevents floating-point rounding errors in currency calculations.
