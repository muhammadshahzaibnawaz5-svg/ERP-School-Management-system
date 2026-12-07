# Implementation Plan: Finance Tracking and Money Recording

**Branch**: `015-finance-tracking` | **Date**: 2026-12-07 | **Spec**: [spec.md](./spec.md)  
**Input**: Feature specification from `/specs/015-finance-tracking/spec.md`

**Scope gate**: This plan implements FIN-01 through FIN-04 only: manual non-fee money recording, general expenses, student fee and staff-related money tracking from source modules, five finance reports with PDF and Excel export, per-report export permissions, reversal-only correction with linked replacement, and append-only audit. It does not implement fee billing or collection, payroll calculation, payslips, formal accounting ledgers, bank reconciliation, budgets, tax, multi-currency, attachments, period locking, or a new messaging/export delivery channel.

## Summary

Deliver Finance Tracking inside the existing TypeScript/NestJS/Prisma/PostgreSQL/React modular monolith. Finance owns manual non-fee income, manual general expenses, money categories, approval thresholds, the read-only source-posting projection, correction links, report/export records, and audit. Fees owns student fee receipts, refunds, reversals, and student fee context. Staff & Salary owns payroll, staff-related payments, reversals, and salary detail. Finance consumes their posted events and reconciliation totals through closed contracts and never edits source data.

The design separates five concerns: manual money recording, source-posting ingestion, correction/reversal, permission-scoped reporting/export, and append-only evidence. Manual records are immutable after posting. A correction is one atomic command that creates a linked reversal and, when the money movement still occurred, a linked replacement. Source postings are ingested exactly once from a unique source event and source-record identity. Reports are always scoped to one academic session and one date range, and every export is generated from the same server-side filtered query as the on-screen result. Export permission is granted separately for each of the five report types; salary detail additionally requires salary permission.

## Technical Context

**Language/Version**: TypeScript 5.x on Node.js 24 LTS (API); React 19 + TypeScript 5.x (staff web UI)

**Primary Dependencies**: NestJS 11, Prisma 6, PostgreSQL 16, Zod, Pino, React 19, Vite 7, TanStack Query, React Hook Form, Radix UI, i18next, Vitest, Supertest, Testcontainers, Playwright, OpenAPI 3.0.3, JSON Schema 2020-12, ExcelJS for XLSX generation, and the existing shared document-rendering service for PDF output. Consumed boundaries: Fees posted receipts/refunds/reversals, Staff & Salary posted payroll/staff payments/reversals, ROL permission catalog, Settings school profile/time zone/currency/locale/retention, Academics sessions/classes, Student identity and scope, Staff identity and salary permission, and the shared append-only audit writer.

**Storage**: PostgreSQL 16. New tables in migration `0015_finance_tracking` for categories, approval rules, money transactions, source event receipts, source posting links, correction links, source checkpoints, reconciliation runs, finance requests/idempotency, export records, and finance audit events. Private export artifacts live in non-public storage; only metadata is stored in PostgreSQL. No source-module tables are changed.

**Testing**: Vitest unit/domain tests; Supertest API tests; Testcontainers PostgreSQL integration tests for constraints, immutability, transaction rollback, source inbox idempotency, export jobs, and append-only behavior; JSON-Schema/OpenAPI contract tests; concurrency suites for duplicate source delivery, concurrent approval/reversal, and repeated export requests; Playwright end-to-end and accessibility tests; security/IDOR tests; performance tests at 10,000 report rows and 5,000 students/500 staff scale; backup/restore and retention rehearsal evidence.

**Target Platform**: Linux server + responsive staff web clients; school-local deployment supported by the existing stack. PDF/Excel export and source-event processing run as bounded jobs in the same modular-monolith deployment with PostgreSQL-backed leasing.

**Project Type**: Web application (REST API + SPA) in an npm-workspaces modular monolith.

**Performance Goals**: Manual transaction create/approve/reverse API p95 <= 800 ms. A 10,000-row report loads on screen within 30 seconds; PDF and Excel exports of the same report complete within 2 minutes. Source-event ingestion p95 <= 2 seconds per event and a 1,000-event backfill completes within 10 minutes. Export job status is observable within 2 seconds. Report queries use server-side pagination and aggregate reads; no per-row source calls.

**Constraints**: PKR only, one configured currency, no conversion. One academic session per transaction/report; cross-session reports require separate reports. Manual money-out requires payee/vendor and description; cheque/bank transfer requires an external reference. Posted transactions are immutable; corrections are full reversal plus optional linked replacement; no partial reversal, direct amount edit, or reversal chain. Source postings are already approved and are never re-approved in Finance. Source events are exactly-once and cannot be manually recreated. Approval thresholds are snapshotted at submission; self-approval is denied; no emergency bypass. Per-report export permission is mandatory; salary detail requires salary permission. No public export links, attachments, OCR, period locking, offline mode, or source-table access. Financial, source, reversal, export, and audit evidence retained at least 10 years or longer school policy.

**Scale/Scope**: 5,000 students, 500 staff, 100 classes, 10 academic sessions, 50,000 finance transactions per session, 10,000-row report pages/exports, 500 concurrent finance users in peak collection periods, five report types in PDF and Excel, and 10-year retention. The design supports repeated source delivery, concurrent approvals/reversals, export retries, reconciliation runs, and partial source outages.

**Unknowns**: None requiring product clarification. Staff & Salary has no implementation specification yet, and Fees currently excludes refund execution; both are release-gate dependencies. Phase 0 defines the required contracts and the release condition without inventing product scope.

## Constitution Check (Pre-Design)

| Gate | Assessment | Evidence |
|---|---|---|
| I. Requirements authority and traceability | PASS | Every behavior maps to FIN-01-FIN-04 through spec FR-001-FR-048/SC-001-SC-020; no scope expansion. |
| II. Module ownership and separation | PASS | Finance owns manual records, categories, approvals, source inbox/projection, corrections, exports, and audit. Fees/Staff & Salary own source records and salary detail. Cross-module access is through closed event/read contracts only. |
| III. Least-privilege access control | PASS | Deny-by-default permission keys for transaction, approval, reversal, category, approval-rule, report, per-report export, audit, and reconciliation access; existing salary permission for salary detail; no new product roles. |
| IV. Authentication and authorization enforcement | PASS | Every staff and system operation is authorized server-side; actor, scope, session, amount, approval rule, source identity, and export permission are server-derived; hiding UI controls is not an authorization control. |
| V. Privacy and secure data handling | PASS | Salary and student fee detail are separately gated; reports/exports apply the same projection and redaction rules; export files are private; no salary breakdown, raw student data, or financial payloads in ordinary logs/errors. |
| VI. Immutable auditability and historical integrity | PASS | Posted transactions are immutable; corrections preserve the original and create linked reversal/replacement evidence; audit and source/reconciliation records are append-only; no silent rewrite. |
| VII. Validation and duplicate prevention | PASS | Unique source event and source-record identity; unique actor/idempotency key; transaction fingerprint and audited duplicate confirmation; DB constraints and transactions; no partial state. |
| VIII. Test-first verification | PASS | Unit, integration, contract, concurrency, E2E, accessibility, security, performance, and operations suites are defined before implementation. |
| IX. Reliability, recovery, and observability | GATE | Atomic writes, PostgreSQL-backed inbox/export jobs, idempotent retries, source checkpoints, reconciliation runs, safe failure states, backup/restore, and retention are designed. RPO/RTO and backup frequency require operations approval before release. |
| X. Accessible, localizable, context-correct interfaces | PASS | Keyboard-operable screens, programmatic labels/errors, visible focus, non-color status, responsive layouts, school time zone, PKR, and externalized English-base labels. |

**Result**: No gate failures. Constitution IX remains a release gate pending operations approval of RPO/RTO, backup frequency, and private export-artifact retention. Cross-module event/read contracts, the PostgreSQL inbox, and the private export queue are deliberate integration choices documented in Complexity Tracking.

## Project Structure

### Documentation (this feature)

```text
specs/015-finance-tracking/
├── plan.md
├── spec.md
├── research.md
├── data-model.md
├── quickstart.md
├── checklists/
│   └── requirements.md
└── contracts/
    ├── finance.openapi.yaml
    ├── finance-source-posting.schema.json
    ├── finance-source-reconciliation.schema.json
    └── finance-permissions.md
```

### Target Source Layout

The repository currently contains specifications only. Implementation follows the modular-monolith layout established by specs 012-014:

```text
apps/
├── api/
│   └── src/
│       ├── modules/
│       │   ├── finance/
│       │   │   ├── domain/                  # transaction, correction, approval, category rules
│       │   │   ├── application/             # record, approve, reject, reverse, ingest, report, export
│       │   │   ├── infrastructure/          # Prisma repos, private file store, source adapters
│       │   │   ├── http/                    # staff controllers, DTOs, guards, presenters
│       │   │   ├── jobs/                    # source-event inbox, export generation, reconciliation
│       │   │   ├── ports/                   # fees, staff-salary, settings, academics, identity, audit
│       │   │   └── contracts/               # generated/validated contract types
│       │   ├── fee-collection/              # existing FEE-05-FEE-08 owner
│       │   ├── fee-billing/                 # existing FEE-01-FEE-04 owner
│       │   ├── staff-salary/                # future STF-02/STF-04 owner
│       │   ├── identity-access/             # existing authz
│       │   ├── academics/                   # existing session/class read model
│       │   ├── students/                    # existing student identity/scope
│       │   └── settings/                    # existing school profile/time zone/currency
│       └── shared/
└── web/
    └── src/
        └── features/
            └── finance/
                ├── transactions/
                ├── approvals/
                ├── categories/
                ├── reports/
                ├── exports/
                ├── reconciliation/
                ├── audit/
                ├── api/
                ├── hooks/
                └── components/

packages/
└── contracts/
    └── src/
        └── finance/                         # shared API/event/read-port types

prisma/
└── migrations/
    └── 0015_finance_tracking/

tests/
└── finance/
    ├── unit/
    ├── integration/
    ├── contract/
    ├── concurrency/
    ├── e2e/
    ├── a11y/
    ├── performance/
    ├── security/
    └── operations/
```

**Structure decision**: Keep Finance as one feature module with submodules by responsibility. Consume Fees and Staff & Salary through source-event and reconciliation read contracts; consume Academics, Student, Staff, Settings, ROL, and audit through read ports. Do not read source tables directly, copy editable fee/payroll amounts, create a second payroll/fee owner, or add a public export path.

## Design Overview

### Ownership and boundaries

| Concern | Owner | Finance responsibility |
|---|---|---|
| Student fee receipt, refund, reversal, dues, receipts | Fees | Ingest posted movements and reversals through the source-posting contract; display read-only; never recalculate or edit. |
| Payroll, staff-related payment, payroll reversal, salary detail, payslips | Staff & Salary | Ingest posted movements and reversals; display read-only; salary detail only with salary permission; never calculate payroll or generate payslips. |
| Student identity, class/session context, enrollment scope | Admission/Student/Academics | Read IDs and display context; no student master-data edits. |
| Roles, permissions, scopes, time-limited Auditor access | ROL | Declare permission keys and map to the existing catalog; no new roles. |
| School profile, currency, time zone, locale, retention | Settings | Read presentation/calendar/retention policy; never use client time or client currency. |
| Manual non-fee income, general expenses, categories, approval rules, corrections, source inbox/projection, reports/exports, audit | Finance | Own all Finance state and evidence. |

### Money record lifecycle

- **Manual transaction**: A server-validated command creates either `POSTED` (below threshold) or `PENDING` (at/above threshold). Pending records are excluded from totals. An independent approver posts or rejects. Posted records are immutable.
- **Source transaction**: A source event creates one read-only `POSTED` transaction with a source link. A source reversal creates one linked reversal and marks the original `REVERSED`. Finance never re-approves source records.
- **Correction**: One command creates a linked reversal with a mandatory reason. If the underlying money movement still occurred, it also creates a linked replacement, which follows normal manual approval rules. Reversal-only is used when the original was entirely erroneous. No partial reversal, direct amount edit, or reversal of a reversal.
- **Source reversal**: The owning module posts the reversal; Finance ingests it exactly once and preserves both records. Finance does not expose a manual reversal action for source records.

### Source-posting ingestion

- Source modules publish a versioned event with `eventId`, event type, source module, source record type/reference, source status, source timestamp, amount, currency, transaction date, payment method, permitted student/staff reference, and correlation ID.
- Finance writes the event to `SourceEventReceipt` under a unique `source_event_id` and a unique `(source_module, source_record_type, source_record_reference, event_type)` guard, then creates the transaction and source link in the same database transaction.
- A duplicate delivery returns the existing result. A conflicting or invalid event is rejected/quarantined with a safe reason, not counted, and visible for investigation.
- A source checkpoint records the last successful data time. Reports show an incomplete-data flag when a source is unavailable or stale.
- A reconciliation run compares Finance source-linked totals with source-module posted totals for the same session/period. A mismatch is stored and surfaced; it is never silently ignored.

### Approval rules

- Rules are versioned, effective-dated, and scoped by direction or category. At submission, Finance resolves the most specific active rule (category over direction, latest effective version) and snapshots the rule, threshold, scope, and required permission on the transaction.
- A transaction at or above the applicable threshold becomes `PENDING`. The recorder cannot approve their own record. If no independent approver is available, the record remains pending; no auto-approval and no bypass.
- A later rule change does not retroactively alter a submitted record. Rule changes and decisions are audited.

### Reports and exports

- Five report types: money-in, money-out/expenses, consolidated money-in versus money-out, student fee tracking, and staff-related money tracking.
- Required filters: date range and academic session. Optional report-appropriate filters: direction, category, source module, payment method, status. Student fee may filter by class/student. Staff-related money may filter by staff only for users with salary permission.
- Every query is server-scoped to one academic session and the caller's permission scope. Cross-session requests are rejected or require separate reports.
- The on-screen report and both export formats use one report contract and one query path. PDF includes school name, title, date range, filters, generated-by/time, data-as-of, totals, detail rows, and page numbers. Excel includes matching rows/totals, clear headers, and a summary.
- Exports are private, asynchronous where needed, and downloadable only through an authorized endpoint. A failed or stale export is never shown as complete or downloadable.
- Export permission is separate for each report type: `finance.export.money_in`, `finance.export.money_out`, `finance.export.consolidated`, `finance.export.student_fee`, `finance.export.staff_money`. Salary detail additionally requires `staff.salary.view`; student fee detail additionally requires `finance.student_fee.view`. Permission for one report type never grants another.

### Permissions and privacy

- Deny by default and enforce server-side at the operation and object level: school, session, class, student, staff, source module, report type, and record state.
- Proposed permission keys: `finance.view`, `finance.transaction.record`, `finance.transaction.approve`, `finance.transaction.reverse`, `finance.category.manage`, `finance.approval_rule.manage`, `finance.student_fee.view`, `finance.staff_money.view`, `finance.audit.view`, `finance.reconciliation.view`, and the five export keys above. Salary detail consumes `staff.salary.view`.
- Auditor access is time-limited and read-only. An Auditor export requires the explicit per-report export permission.
- Salary amounts are redacted or aggregated without `staff.salary.view`. Student fee detail is gated by `finance.student_fee.view`. Exports apply the same projection as the on-screen report. No public links and no salary breakdown in logs/errors/audit.

### Audit and retention

- Every manual create/post/approve/reject/reverse, category/rule change, source ingestion/quarantine, export request/completion/failure/denial, audit read, and denied sensitive action appends an audit event.
- Audit events record actor/system, role context, timestamp, action, affected record, safe before/after or change context, reason, source reference, outcome, and correlation ID. They are append-only and hidden from ordinary users.
- Financial records, source links, correction links, export metadata, reconciliation evidence, and audit events are retained at least 10 years or longer school policy. Export artifacts are private and have a documented operational retention; metadata remains for the financial retention period.

### Reliability and operations

- Writes use serializable/transactional boundaries. Source inbox, transaction creation, source link, audit, and checkpoint update are atomic. Reversal + optional replacement + correction link + audit are atomic.
- Export jobs use a PostgreSQL-backed lease. Interrupted jobs resume idempotently. A failed export is retryable and never downloadable as complete.
- Source outages produce an incomplete-data warning, not stale totals presented as current. Reconciliation mismatch creates an investigation record and an alert.
- Structured logs include IDs, statuses, source module, report type, and safe reason codes; they never include salary detail, full student financial payloads, or export contents.
- Encrypted backups cover finance tables and private export artifacts. Restore drills and retention-cleanup evidence are release gates.

## Phase 0 Research (output: research.md)

Resolved decisions:

- Source integration uses versioned outbox events plus a reconciliation read contract; no private source-table access.
- Exactly-once ingestion uses a unique source-event inbox, source-record/event identity, and a single database transaction.
- Manual transactions use an immutable posted record, effective approval snapshot, and server-derived duplicate fingerprint.
- Corrections are full reversal plus optional linked replacement in one atomic command; no partial reversal or reversal chain.
- Categories are reporting labels with source-owned rows protected from manual use and edits.
- Reports use one session, one date range, a shared query contract, and one projection for screen/PDF/Excel.
- Exports are private asynchronous artifacts with per-report permissions, stale/failure truthfulness, and audit.
- Reconciliation compares Finance source-linked totals with source posted totals and stores mismatch evidence.
- Staff & Salary and Fees refunds are release-gate dependencies defined by contract, not assumed implementations.
- Test, privacy, retention, recovery, and performance strategy are fixed before implementation.

All product unknowns are resolved in the spec clarifications; no `NEEDS CLARIFICATION` remains.

## Phase 1 Design (outputs: data-model.md, contracts/, quickstart.md)

- **Data model**: `MoneyCategory`, `ApprovalRule`, `MoneyTransaction`, `SourceEventReceipt`, `SourcePostingLink`, `CorrectionLink`, `SourceSyncCheckpoint`, `SourceReconciliationRun`, `FinanceRequest`, `ExportRecord`, `FinanceAuditEvent`, and derived `FinanceReportView`; constraints, indexes, state transitions, immutability, and privacy rules.
- **Contracts**: staff OpenAPI for transactions, approvals, categories, rules, reports, exports, source health, reconciliation, and audit; source-posting JSON Schema; source-reconciliation JSON Schema; permission matrix.
- **Quickstart**: runnable validation scenarios for manual recording, approval/self-approval, category/validation rules, source ingestion/exactly-once, source reversal, correction/replacement, report filters, PDF/Excel parity, export permissions/redaction, audit/privacy, reconciliation/stale data, performance, retention, and restore.

## Post-Design Constitution Check

| Gate | Post-design result |
|---|---|
| I. Traceability | PASS - data model, contracts, and quickstart map to FIN-01-FIN-04 through FR-001-FR-048/SC-001-SC-020. |
| II. Ownership | PASS - Finance owns only manual records, source projection, corrections, reports/exports, and audit; source tables are never written. |
| III. Least privilege | PASS - permission matrix separates transaction, approval, reversal, category, report, per-report export, salary detail, audit, and reconciliation access. |
| IV. Server enforcement | PASS - every command derives actor, scope, session, amount, rule, source identity, and export permission server-side. |
| V. Privacy | PASS - separate salary/student-fee projections; private export artifacts; no sensitive payloads in ordinary logs/errors. |
| VI. Audit/history | PASS - append-only audit; posted records immutable; reversal/replacement links preserve history. |
| VII. Duplicates | PASS - unique source-event/source-record identity, unique actor/idempotency key, transaction fingerprint, and audited duplicate confirmation. |
| VIII. Test-first | PASS - quickstart defines failing-first unit/integration/contract/concurrency/E2E/a11y/security/performance/operations checks. |
| IX. Reliability | GATE - atomic ingestion/correction, PostgreSQL-backed export jobs, source checkpoints, reconciliation, backups, and alerts are designed. RPO/RTO and backup frequency require operations approval before release. |
| X. Accessibility/localization | PASS - keyboard/labels/focus/non-color status, responsive layouts, school time zone/PKR/locale, externalized labels. |

**Result**: No design violations introduced. Constitution IX remains a release gate until the proposed RPO/RTO, backup frequency, and export-artifact retention are approved by operations. No new product role or source-module write is introduced.

## Complexity Tracking

| Design choice | Why needed | Simpler alternative rejected because |
|---|---|---|
| Source-event inbox plus reconciliation read contract | Enforces source ownership and exactly-once ingestion while proving totals match. | Direct source-table reads or a shared editable ledger create a second source of truth and break module boundaries. |
| One atomic reversal + optional replacement command | Preserves immutable history and makes a real correction defensible in one operation. | In-place edits or reversal-only for a real money movement would lose the corrected record or create unlinked history. |
| PostgreSQL-backed export job queue | Avoids a new broker while supporting 10,000-row PDF/Excel generation, retries, and status truthfulness. | A new queue service adds operational complexity without a current need at school scale. |
| Private export storage + authorized download endpoint | Keeps financial reports out of public links and applies the same permission boundary as the screen. | Public URLs or email attachment delivery would leak data and violate FIN-02 privacy expectations. |
| Versioned, snapshot approval rules | Preserves the rule in force at submission and prevents retroactive threshold changes. | Reading the current rule at approval time would change historical outcomes and weaken audit evidence. |
| Source-owned categories protected from manual use | Prevents Finance from recording fee/payroll money through a generic manual path. | A single free-text category would allow duplicate fee/payroll records and violate FIN-03 ownership. |

## Dependencies and Risks

These are release gates, not assumptions. If a source contract is missing, the owning module must add it; Finance must not query source tables or stub production data.

- **Fees posted/reversal contract**: 013 provides payment-posted/reversed events, but its spec explicitly excludes refund execution. Finance needs posted fee receipts, refunds, and reversals. A Fees refund contract/feature is a release gate; if refunds remain out of scope, FIN-03's refund scenario requires a requirements amendment rather than a Finance workaround.
- **Staff & Salary contract**: no Staff & Salary implementation specification exists yet. STF-02/STF-04 must expose posted payroll/staff-payment events and reversal events with source references, payroll period context, staff reference, amount, currency, date, and payment method. Until then, staff-related money tracking cannot be released.
- **Source reconciliation totals**: Fees and Staff & Salary must expose session/period posted and reversal totals. Without it, the mismatch warning and SC-005 cannot pass.
- **ROL mapping**: proposed permission keys must be mapped to the existing catalog. Missing mapping denies by default.
- **Settings**: school name, PKR currency, time zone, locale, and retention must be configured. Missing time zone blocks date-boundary correctness.
- **Academics/Student/Staff**: session/class/student/staff references and scope must be readable. Missing scope data prevents safe row filtering.
- **Private export storage**: the deployment must provide non-public storage with authorization checks, backup, and cleanup. If unavailable, export release is blocked.
- **Operations**: RPO/RTO, backup frequency, export-artifact retention, scheduler/worker deployment, and restore drills require approved values and evidence before release.
- **Data quality**: stale or malformed source events, duplicate contacts/IDs, and missing source totals must surface as warnings or quarantine, never as invented records.

## Done When

- [ ] Plan workflow executed and design artifacts generated.
- [ ] Extension hooks checked; no `.specify/extensions.yml` exists, so no hooks were run.
- [ ] Constitution gates pass before and after design, except Constitution IX, which remains a release gate until RPO/RTO, backup frequency, and export-artifact retention are approved.
- [ ] All `NEEDS CLARIFICATION` items are resolved.
- [ ] `research.md`, `data-model.md`, `contracts/`, and `quickstart.md` are present.
- [ ] Plan workflow complete; `/speckit.tasks` is the next command and is not part of this plan.
