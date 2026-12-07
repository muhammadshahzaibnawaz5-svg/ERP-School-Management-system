# Implementation Plan: Salary and Payslips

**Branch**: `017-salary-payslips` | **Date**: 2026-12-07 | **Spec**: [spec.md](./spec.md)

**Input**: Feature specification from `/specs/017-salary-payslips/spec.md`

**Scope gate**: This plan implements only STF-02 (Salary Configuration & Calculation) and STF-04 (Salary lists & Payslips via PDF and send via emails): effective-dated basic-salary configuration, attendance-derived deductions, calendar-day proration, one run per pay period with separated approval and release, salary lists with PDF export, PDF payslips, tracked email delivery with bounded retries and failures, correction versioning, and append-only audit evidence. It does **not** implement income tax, statutory deductions, loans, advances, bonuses, overtime, arrears, benefits, bank transfers or payment files, Finance posting, attendance recording, leave approval, leave-category administration, pay-period administration, Excel/CSV salary export, or non-email delivery channels. `Requirements.md` remains unchanged.

## Summary

Deliver Salary and Payslips inside the established TypeScript/NestJS/Prisma/PostgreSQL/React modular monolith as one state-owning `staff-salary` module. The module owns salary configurations, the single run per pay period and its immutable versions, calculated lines with per-segment proration evidence and per-day deduction evidence, salary-list PDF export records, PDF payslips with content snapshots, delivery jobs/attempts/state, correction cases, and salary audit references. STF-01 owns staff identity and the verified work email; STF-03 owns attendance, approved leave, and leave-category values; the approved leave policy supplies the paid/unpaid classification; ACD-04 owns the scheduled working calendar; Settings owns the school time zone, currency context, locale, and retention; ROL owns capabilities and scope; the shared audit writer owns audit persistence; the email transport boundary sends the attachment.

The design deliberately separates five concerns: a minimal salary basis (one monthly basic, no components), a deterministic calculation with fixed rounding stages, a controlled approval-and-release chain with no self-approval, an immutable document and delivery history that can be corrected but never rewritten, and strict field projection so a delivery operator can operate without ever seeing salary amounts. Exactly one run root exists per pay period; corrections append a new run version and payslip version. Approved amounts, input snapshots, payslip bytes, and delivery attempts are frozen. Email delivery is durable and bounded: three automatic attempts inside 15 minutes, transport acceptance as the only "sent" evidence, and an explicit reasoned resend afterward.

## Technical Context

**Language/Version**: TypeScript 5.x on Node.js 24 LTS (API and worker loops); React 19 with TypeScript 5.x (staff web UI)

**Primary Dependencies**: NestJS 11, Prisma 6, PostgreSQL 16, Zod, Pino, `decimal.js` for exact money arithmetic, React 19, Vite 7, TanStack Query, React Hook Form, Radix UI primitives, i18next, Vitest, Supertest, Testcontainers, Playwright, OpenAPI 3.0.3, JSON Schema 2020-12, the existing shared document-rendering service (HTML template to A4 PDF), the existing shared private file store, and the existing shared append-only audit writer. Consumed boundaries: ROL permission catalog/guard, STF-01 staff identity and verified work email, STF-03 attendance and approved leave days, approved leave-policy classification, ACD-04 published staff work calendar, SET-02/SET-03 school profile, time zone, currency, locale and retention, and the MSG-02 email transport boundary (or the configured school SMTP relay until MSG-02 exists). ExcelJS is deliberately **not** added.

**Storage**: PostgreSQL 16. Migration `0017_salary_payslips` owns pay periods, salary configurations, salary runs and versions, run lines, line segments, chargeable-day deductions, export records, payslips, payslip content snapshots, delivery state, delivery jobs, delivery attempts, correction cases, and idempotency receipts. Payslip PDFs and salary-list PDFs live in non-public private storage; only metadata, object keys, and digests are stored in PostgreSQL. No upstream module table is read or written.

**Testing**: Vitest unit/property tests for rounding, proration, chargeable-day precedence, and state machines; Supertest protected HTTP tests; Testcontainers PostgreSQL integration tests for exclusion constraints, immutability triggers, one-run-per-period, one-current-payslip, leasing, and rollback; OpenAPI and JSON Schema contract tests including the payslip render model; authorization, IDOR, and confidentiality tests for every capability; concurrency tests for duplicate run creation, double approval, double release, duplicate send, and worker reclaim; Playwright end-to-end, responsive, and accessibility tests; PDF content tests by text extraction; performance tests at 500 staff per run and 1,000 staff across 24 periods; backup/restore and retention evidence.

**Target Platform**: Linux server with managed PostgreSQL 16 and non-public object/file storage, plus responsive staff web clients on approved desktop and tablet browsers. All date-sensitive behavior uses the authoritative school IANA time zone; no browser or server host time zone is authoritative.

**Project Type**: Web application (REST API plus SPA) in the existing npm-workspaces modular monolith.

**Performance Goals**: Run creation, calculation for 500 staff, submit, approve, reject, release, and payslip-generation enqueue p95 at or below 800 ms when dependencies are healthy. A 500-staff calculation completes within 60 seconds (SC-004); a salary list opens and becomes usable within 3 seconds; salary-list, payslip-history, and delivery-status views are usable within 3 seconds at 1,000 staff × 24 periods for 95% of requests (SC-019); 95% of payslip emails are accepted within 5 minutes of sending (SC-011); delivery status reflects a final failure within 5 minutes of the last attempt. PDF generation for one payslip completes within 10 seconds; a 500-payslip batch completes within 10 minutes with visible progress. No list or history read performs per-row upstream calls.

**Constraints**: Deny by default with server-derived actor, scope, staff link, and object state re-evaluated at commit. One monthly basic salary in PKR; no components, allowances, bonuses, overtime, tax, loans, or manual deductions. Deductions only for scheduled working days recorded Absent or covered by approved unpaid leave; one deduction per date with unpaid leave taking precedence. Calendar-day proration with HALF_UP 2-decimal rounding at the stages defined in FR-010/FR-012/FR-013. `numeric(18,2)` storage; decimal strings at the API boundary. One run root per school pay period; recalculation only in draft/rejected-derived state. Approval requires a different actor and freezes amounts plus input snapshot; release is a separate audited permission; no payslip email before `ISSUED`. Payslip PDF is attached to email; no signed-link or portal-only delivery. Three automatic attempts within a 15-minute window, then `FAILED`; only a reasoned authorized resend continues. `SENT` means transport acceptance only. Private responses use `Cache-Control: no-store`; no public file URLs; salary amounts and recipient addresses are excluded from logs, errors, notification subjects, file names, and audit payloads.

**Scale/Scope**: Up to 1,000 staff identities, 24 pay periods per year, one run per period, 500 staff in a typical run, corrections per period, three bounded automatic attempts plus deliberate resends per payslip version, and 100 concurrent salary users at peak. Indexed PostgreSQL is sufficient; no cache, broker, search engine, or separate service is introduced.

**Unknowns**: No unresolved product clarification. Release gates rather than invented values: approved RPO/RTO, backup cadence and private-file retention; an available paid/unpaid leave-category classification provider; and a STF-01 attestation of the verified work email. Absent these, the affected lines block submission or the affected delivery is `NOT_DELIVERABLE`.

## Constitution Check (Pre-Design)

| Principle | Assessment | Evidence and enforcement |
|---|---|---|
| I. Requirements authority and traceability | PASS | All behavior maps to STF-02/STF-04 through FR-001–FR-063 and SC-001–SC-022. Tax, loans, bonuses, overtime, bank transfer, Finance posting, Excel/CSV, and non-email channels are excluded, and the plan adds no product actor or workflow. |
| II. Module ownership and separation | PASS | One `staff-salary` owner for configurations, runs, lists, payslips, delivery, and corrections. STF-01, STF-03, ACD-04, Settings, ROL, MSG-02, and Audit are consumed through narrow ports; no upstream table is read directly. |
| III. Least-privilege access control | PASS | Fourteen separable capabilities with object scope; delivery and generation do not imply salary visibility; approval, release, and correction are distinct; recipient access is self-scoped. |
| IV. Authentication and authorization enforcement | PASS | Every endpoint resolves the trusted principal and re-checks capability, scope, and object state before commit; preparer/approver separation and release gating are server-enforced. |
| V. Privacy and secure data handling | PASS | Field allowlists per projection, delivery views without amounts, private file storage with digests, no public URLs, `no-store` responses, and exclusion of amounts/addresses from logs and audit. |
| VI. Immutable auditability and historical integrity | PASS | Effective-dated configuration with close-once ranges, frozen approved versions and snapshots, immutable payslip bytes, supersession links, immutable attempts, reasoned corrections, and append-only audit. |
| VII. Validation and duplicate prevention | PASS | Exclusion constraints, one-run-per-period unique index, one-current-payslip partial index, unique attempt numbers, idempotency receipts, expected-version transitions, and transactional totals verification. |
| VIII. Test-first verification | PASS | Unit/property, integration, contract, authorization, confidentiality, concurrency, calculation, E2E, accessibility, performance, and operations suites are defined before implementation in `quickstart.md`. |
| IX. Reliability, recovery, and observability | PASS WITH RELEASE GATES | Atomic commands, fail-closed dependencies, durable leased delivery, safe metrics/alerts, and backup/restore checks are designed. RPO/RTO, backup cadence, and file retention require approved operations values before release. |
| X. Accessible, localizable, context-correct interfaces | PASS | Keyboard, focus, labels/error association, non-color status, responsive viewports, externalized text, school-local periods, and unambiguous PKR presentation are validation scenarios. |

**Pre-design result**: No constitutional violation or exception. The three non-trivial mechanisms (decimal rounding stages, a run-root/version model, and a PostgreSQL-leased delivery worker) are minimum designs for measurable requirements and are recorded in Complexity Tracking rather than treated as exceptions.

## Project Structure

### Documentation (this feature)

```text
specs/017-salary-payslips/
├── plan.md
├── spec.md
├── research.md
├── data-model.md
├── quickstart.md
├── checklists/
│   └── requirements.md
└── contracts/
    ├── salary-payslips.openapi.yaml
    ├── payroll-sources.schema.json
    ├── payslip-document.schema.json
    ├── salary-audit-event.schema.json
    └── salary-permissions.md
```

### Target Source Layout

The repository currently contains specifications only. Implementation follows the modular-monolith layout established by specs 012–016:

```text
apps/
├── api/
│   └── src/
│       ├── modules/
│       │   ├── staff-salary/
│       │   │   ├── domain/             # configuration ranges, calculation, rounding, run state rules
│       │   │   ├── application/        # commands, queries, projections, transaction orchestration
│       │   │   ├── infrastructure/     # Prisma repositories, private file store, transport/audit adapters
│       │   │   ├── http/               # controllers, DTOs, guards, Problem Details, presenters
│       │   │   ├── jobs/               # delivery leasing/retries, payslip generation, list export
│       │   │   ├── ports/              # staff, attendance/leave, leave policy, calendar, settings, audit, email
│       │   │   └── contracts/          # generated/validated OpenAPI and JSON Schema types
│       │   ├── staff-management/        # existing STF-01/STF-03 owner (read only)
│       │   ├── academics/               # existing ACD-04 calendar owner (read only)
│       │   ├── settings/                # existing time zone/currency/locale/retention owner
│       │   ├── identity-access/          # existing authentication/authorization owner
│       │   ├── documents/               # existing shared HTML-to-PDF rendering owner
│       │   └── audit/                   # existing append-only audit owner
│       └── shared/
└── web/
    └── src/
        └── features/
            └── staff-salary/
                ├── configuration/
                ├── runs/
                ├── lists/
                ├── payslips/
                ├── delivery/
                ├── history/
                ├── api/
                ├── hooks/
                └── components/

packages/
└── contracts/
    └── src/
        └── staff-salary/

prisma/
└── migrations/
    └── 0017_salary_payslips/

tests/
└── staff-salary/
    ├── unit/
    ├── integration/
    ├── contract/
    ├── authorization/
    ├── confidentiality/
    ├── concurrency/
    ├── calculation/
    ├── e2e/
    ├── a11y/
    ├── performance/
    └── operations/
```

**Structure decision**: One state-owning `staff-salary` module keeps configuration, calculation, approval, release, document, and delivery invariants in one transactional boundary and one confidentiality domain. Salary is deliberately absent from the Staff module, which must not expose payroll fields. Upstream modules are accessed only through the closed read contracts in `contracts/payroll-sources.schema.json` and settings/role ports.

## Design Overview

### Ownership and boundaries

| Concern | Owner | Staff Salary responsibility |
|---|---|---|
| Monthly basic salary and its effective history | Staff Salary (STF-02) | Own configuration rows, close-once ranges, overlap prevention, and backdating guards |
| Pay period and run identity | Staff Salary | Derive the school-local month, enforce one run root per period |
| Calculation, deductions, proration | Staff Salary | Own the deterministic calculation, line evidence, flags, and frozen input snapshot |
| Approval and release | Staff Salary | Own state transitions, separation of duties, and the delivery gate |
| Salary lists and PDF export | Staff Salary (STF-04) | Own list projection, export record, and PDF generation |
| Payslips and content snapshots | Staff Salary | Own generation, immutable document versions, and supersession |
| Delivery attempts, retries, status | Staff Salary | Own job/attempt/state records and the bounded retry policy |
| Email transport | MSG-02 / configured school relay | Send the prepared message and attachment; return acceptance or a classified failure |
| Staff identity, employment, verified work email | STF-01 | Read only, fail closed |
| Attendance, approved leave, leave category codes | STF-03 | Read only; never recorded or corrected here |
| Leave category paid/unpaid classification | Approved leave policy source | Read only; `UNCLASSIFIED` blocks the run |
| Scheduled working days and holidays | ACD-04 | Read the published revision used for the calculation |
| School identity, time zone, currency, locale, retention | Settings | Consume authoritative values; fail closed when date-sensitive data is unavailable |
| Capabilities and scope | ROL / Identity Access | Declare capabilities; no role CRUD |
| Audit persistence | Shared Audit | Write privacy-minimized events inside the command transaction |
| Finance posting | Finance (FIN-01/FIN-03) | Not implemented; an approved total may be exposed later as a read-only source |
| Tax, loans, bonuses, overtime, bank transfers | Excluded | No field, table, route, permission, or UI surface |

### Salary configuration model

- A configuration row is one monthly basic salary with `effective_from`, nullable `effective_to`, PKR currency, actor, time, and an optional backdating reason.
- Creating a new configuration closes the currently open row at `new.effective_from − 1` in the same transaction. Only that close-once column change is permitted; amounts and actor fields are immutable and no delete path exists.
- A PostgreSQL exclusion constraint on the staff/date range makes overlap physically impossible, including concurrent submissions. A rejected submission writes no row.
- Configuration changes that would land inside an approved or issued pay period are rejected before insert and routed to the correction workflow.
- The ordered rows are the salary-configuration history: prior amounts and effective ranges remain readable, never overwritten.

### Calculation and monetary precision

The calculation is intentionally small and fully deterministic:

1. **Coverage**: intersect the pay period, the employment period, and each configuration's effective range. Segments must be contiguous, non-overlapping, and sum to the covered calendar days.
2. **Proration**: `prorated_basic = round_half_up(Σ exact(monthly_basic × segment_days ÷ period_days), 2)`. A fully covered unchanged month equals the monthly basic exactly.
3. **Daily rate**: `round_half_up(monthly_basic_in_force(date) ÷ scheduled_working_days_in_period, 2)`, where the denominator is the full-period count from the frozen ACD-04 revision.
4. **Chargeable days**: only scheduled working days inside covered employment; one entry per date; approved unpaid leave wins over an Absent record. Paid leave, pending/rejected leave, holidays, and non-working days never reduce pay.
5. **Deductions**: per-kind sum of 2-decimal day amounts; `total_deductions = absence + unpaid_leave`.
6. **Net**: `net_pay = total_earnings − total_deductions`, HALF_UP to 2 decimals. A negative result flags `NEGATIVE_NET_PAY` and blocks submission and approval.
7. **Totals**: run totals are recomputed and verified against line sums in the same transaction.

`decimal.js` is used at 20 significant digits with `ROUND_HALF_UP`; persisted money is `numeric(18,2)`; the API carries decimal strings. No binary float participates. Each line persists its segments and each chargeable day, so SC-005 can be reconciled to PKR 0.01 after later configuration or calendar changes.

Blocking flags are data, not exceptions: `NO_EFFECTIVE_CONFIGURATION`, `EMPLOYMENT_NOT_COVERED`, `AMBIGUOUS_EMPLOYMENT`, `MISSING_ATTENDANCE`, `MISSING_LEAVE_CLASSIFICATION`, `NEGATIVE_NET_PAY`, `AMOUNT_OUT_OF_BOUNDS`, `CURRENCY_MISMATCH`. Any flag blocks submission; approval re-checks the frozen version.

### Pay periods and run identity

- The pay period is derived from the school IANA time zone as a `(year, month)` row with start/end dates; it is upserted when the first run is created. There is no pay-period administration screen, manual open/close, or deletion.
- Exactly one `SalaryRun` root exists per `(school_id, pay_period_id)`, enforced by a unique constraint. A repeated or concurrent create returns the existing run with `200` rather than creating a duplicate.
- Run versions hang from the root. "Locked" is derived from the latest version state, not stored as an editable flag.

### Approval, release, and corrections

```text
DRAFT ──calculate──> CALCULATED ──submit──> SUBMITTED ──approve──> APPROVED ──release──> ISSUED
  ▲                                             │
  └──────────── reject (reason) ────────────────┘
```

- Submission requires zero flags. The submission records actor and time and prevents further preparer edits.
- Approval requires `staff.payroll.approve`, a fully valid version, and an approver different from `prepared_by`. It is a conditional state transition with `expectedVersion`, so concurrent approvals produce one decision and one conflict. Self-approval and automatic approval are denied and audited.
- Approval freezes amounts, totals, calendar revision, and `input_snapshot`; later configuration, staff, or calendar changes cannot alter the version.
- Release requires `staff.payroll.release` and moves `APPROVED → ISSUED`; only then may payslips be emailed. Approval never sends or releases.
- Rejection requires a reason and returns the run to editable draft work; the rejection remains recorded on the version.
- A correction requires `staff.payroll.correct` and a non-empty reason, targets an `APPROVED` or `ISSUED` version, opens one correction case, and creates a new draft run version linked by `supersedes_version_id`. The replacement still needs a different approver and a separate release. Prior versions, payslips, and attempts remain intact.

### Payslip document and PDF contract

- A payslip is generated only from an `APPROVED` or `ISSUED` run line, one current payslip per staff member per run version (partial unique index).
- Generation builds an immutable `PayslipContentSnapshot` and validates it against `contracts/payslip-document.schema.json`. That snapshot is the single source for the PDF, the in-app view, and content tests.
- The PDF is rendered by the shared document-rendering service from a fixed A4 template: school identity, period, staff name/number, designation and department, monthly basic and proration, each deduction with kind/days/amount, total earnings, total deductions, net pay in PKR, document version, generation time, and the confidentiality notice. All amounts are text, not images.
- The file is stored in private non-public storage with a SHA-256 digest and byte size; downloads are authorized, audited, and time-bounded. No public URL or signed public link exists.
- Repeated generation returns the existing current payslip and creates no duplicate current version.
- Corrections create a new payslip version that supersedes the prior document; the prior file and record remain retrievable and visibly superseded.

### Salary list and export

- The on-screen list and the PDF export share one server-side query and projection for a run version, so totals cannot drift.
- The list is available for `APPROVED` and `ISSUED` versions to salary-permitted viewers; unapproved lists remain limited to the preparer and approver.
- Export requires `staff.salary.list.export`, is allowed only for `APPROVED`/`ISSUED`, and records an `ExportRecord` with actor, filters, line count, digest, and outcome. The export is generated as a bounded background job and downloaded through an authorized endpoint.
- No Excel or CSV export exists.

### Email delivery boundary, retries, and truthfulness

- `PayslipEmailTransport` is the only outbound boundary. The production adapter attaches exactly one recipient's PDF and sends through MSG-02's delivery mechanism when available, otherwise the configured school SMTP relay. The transport returns acceptance or a classified failure (`invalid_address`, `mailbox_unavailable`, `rate_limited`, `transport_timeout`, `permanent_rejection`).
- A send or resend enqueues one `PayslipDeliveryJob` for the payslip version. A PostgreSQL-leased worker claims due jobs with `FOR UPDATE SKIP LOCKED`, so restarts and multiple instances cannot double-send.
- Attempt 1 sends on request; attempts 2 and 3 are scheduled with increasing delay inside a **15-minute window** measured from attempt 1. A crashed lease is reclaimed without reusing an attempt number. After the third failure or window expiry the payslip is `FAILED`; no further automatic attempt occurs.
- `SENT` requires transport acceptance. Provider acceptance is not reported as delivery, reading, or receipt. A failure leaves the payslip, run, and amounts unchanged, and the document stays downloadable by authorized users.
- Sending requires `ISSUED`; a missing, invalid, unverified, or superseded recipient blocks with `NOT_DELIVERABLE`. Resend requires `staff.payslip.deliver` and a recorded reason. Duplicate automatic triggers are suppressed by delivery state and unique active-job/attempt constraints.

### Confidentiality and authorization

- Capabilities are separable and scope-checked: `staff.salary.configure`, `staff.salary.view` (shared with Finance), `staff.salary.config_history.view`, `staff.salary.list.export`, `staff.payroll.prepare`, `staff.payroll.approve`, `staff.payroll.release`, `staff.payroll.correct`, `staff.payslip.generate`, `staff.payslip.deliver`, `staff.payslip.delivery.view`, `staff.payslip.view_own`, `staff.payroll.history.view`, `staff.salary.audit.view`.
- Delivery endpoints return recipient identity, period, state, attempt count, timestamps, and a safe failure code — never basic salary, deductions, net pay, or payslip content.
- History and audit projections omit amounts unless `staff.salary.view` is also granted; recipient addresses are excluded from audit entirely.
- Own-payslip routes resolve the staff link from the session and ignore client-supplied staff identifiers.
- Denials do not reveal whether a salary, run, payslip, or delivery record exists. Amounts and addresses never enter logs, error details, notification subjects, or file names; private responses are `no-store`.

### Concurrency, idempotency, and failure behavior

- State-changing POSTs require `Idempotency-Key`; the same key and payload returns the original response, a different payload returns `409 idempotency_conflict`.
- State transitions require `expectedVersion`; stale commands return `409 stale_version`. Approval, release, and supersession are conditional updates, not read-then-write.
- Unique/exclusion constraints enforce one run per period, one current payslip per staff/version, one chargeable day per line/date, one decision, one active delivery job, and unique attempt numbers.
- Calculation, submission freezing, approval, payslip version creation, delivery-attempt recording, and audit commits are transactional; audit failure returns `503 audit_unavailable` and preserves prior state.
- Missing calendar, time zone, identity, attendance, classification, or permission data fails closed with a safe `503`/`403` and no partial state.

### Contracts

- `contracts/salary-payslips.openapi.yaml`: protected configuration, run, list/export, payslip, delivery, own-payslip, and history operations with Problem Details, idempotency, expected versions, and private cache semantics.
- `contracts/payroll-sources.schema.json`: closed upstream reads for staff identity/employment/verified email, attendance days, leave days, calendar revision, and leave classification; amounts and free-text reasons are structurally absent.
- `contracts/payslip-document.schema.json`: the immutable payslip render model shared by PDF, UI, and tests.
- `contracts/salary-audit-event.schema.json`: privacy-minimized audit event with no amount or recipient-address field.
- `contracts/salary-permissions.md`: capability matrix, separation-of-duty rules, and field projections.

### Observability and operations

- Structured logs and metrics include correlation id, operation, safe actor/target references, run version, outcome/reason code, latency, conflict counts, flag counts, dependency failures, delivery queue depth, retry counts, and audit failures. Amounts, addresses, and payslip content are excluded.
- Alerts cover repeated audit failure, missing calendar/settings data, elevated authorization denials, approval/constraint conflicts, delivery failure spikes, queue age beyond the retry window, and p95 latency budget breaches.
- Encrypted, access-controlled backups cover all owned tables and private files. Restore drills must prove configurations, version chains, payslip supersession, and attempt history remain consistent and readable.
- Approved RPO/RTO, backup cadence, private-file retention, and restore-drill frequency are release gates, not inventable product values.

## Phase 0 Research (output: [research.md](./research.md))

Research resolves these decisions without unresolved markers:

- Reuse the established TypeScript/NestJS/Prisma/PostgreSQL/React modular monolith and `decimal.js`; add no service, broker, cache, or PDF engine.
- One `staff-salary` owner for STF-02/STF-04; STF-01/STF-03/ACD-04/Settings/ROL/MSG-02/Audit are consumed through narrow ports.
- Effective-dated configuration with close-once ranges and an exclusion constraint; no configuration CRUD bypass.
- Fixed HALF_UP rounding stages and a `numeric(18,2)` money boundary.
- One chargeable entry per date with unpaid leave taking precedence over absence.
- Derived pay period, one run root per period, versions rather than parallel runs.
- Explicit approval separation plus a separate audited release gate; corrections append linked versions.
- Immutable payslip content snapshots rendered through the shared document service into private storage.
- Shared-query salary-list PDF export with an export record; no Excel/CSV.
- PostgreSQL-leased delivery jobs with a three-attempt, fifteen-minute window and transport-acceptance truthfulness.
- Capability separation so delivery operators and history reviewers do not automatically see amounts.
- Domain history separate from privacy-minimized audit; fail-closed upstream and classification dependencies.

## Phase 1 Design (outputs: [data-model.md](./data-model.md), [contracts/](./contracts/), [quickstart.md](./quickstart.md))

- **Data model**: `PayPeriod`, `SalaryConfiguration`, `SalaryRun`, `SalaryRunVersion`, `SalaryRunLine`, `SalaryRunLineSegment`, `SalaryRunLineDeduction`, `ExportRecord`, `Payslip`, `PayslipContentSnapshot`, `PayslipDeliveryState`, `PayslipDeliveryJob`, `DeliveryAttempt`, `CorrectionCase`, `SalaryRequest`, plus shared `AuditEvent` references; enums, constraints, indexes, state machines, calculation invariants, and privacy classification.
- **Contracts**: OpenAPI for every protected operation; closed upstream read schemas; payslip render model; audit event; capability/privacy matrix.
- **Quickstart**: thirteen validation scenarios covering configuration and history, calculation and flags, proration, approval/separation/release, list and PDF export parity, payslip content, email retries and failures, corrections, confidentiality/audit, accessibility, performance, recovery, and scope-exclusion scanning.

## Post-Design Constitution Check

| Principle | Post-design result | Design evidence |
|---|---|---|
| I. Traceability | PASS | Every owned table, operation, and scenario maps to STF-02/STF-04; adjacent behavior appears only as a dependency or exclusion; no tax, loan, bonus, overtime, bank-transfer, Finance-posting, or Excel capability exists. |
| II. Module ownership | PASS | One state owner; staff, attendance/leave, classification, calendar, settings, roles, transport, and audit retain separate ownership through closed contracts. |
| III. Least privilege | PASS | Fourteen capabilities separate configuration, viewing, preparation, approval, release, correction, generation, delivery, export, own-payslip, history, and audit; scope is object-level. |
| IV. Authentication/authorization | PASS | OpenAPI requires an authenticated session on every path; commands re-check capability, scope, separation, and state at commit; own-payslip identity comes from the session only. |
| V. Privacy | PASS | Salary amounts confined to `staff.salary.view` projections; delivery views amount-free; private files and digests; no-store; logs/audit free of amounts and addresses. |
| VI. Audit and historical integrity | PASS | Configurations close-once, approved versions frozen, payslip bytes immutable, attempts immutable, supersession links, reasoned corrections, append-only audit. |
| VII. Validation and duplicates | PASS | Exclusion constraint, one-run and one-current-payslip indexes, one-chargeable-day unique key, unique attempt numbers, idempotency receipts, conditional transitions. |
| VIII. Test-first | PASS | Quickstart enumerates failing-first unit, calculation, integration, contract, authorization, confidentiality, concurrency, E2E, accessibility, performance, and operations evidence. |
| IX. Reliability and recovery | PASS WITH RELEASE GATES | Atomic commands, fail-closed dependencies, durable lease reclaim, safe metrics/alerts, backup and restore checks designed; operations-policy values remain release gates. |
| X. Accessibility/localization | PASS | Keyboard/focus/labels/error association/non-color status, responsive viewports, externalized text, school time zone, and unambiguous PKR presentation are specified and tested. |

**Post-design result**: Phase 1 introduces no constitutional violation and no exception is required. Release remains blocked until operations-policy values are approved, the classification provider and verified-email attestation are available, and recovery evidence is recorded.

## Complexity Tracking

No constitutional violation requires justification. The following mechanisms are recorded because they are the deliberate minimum for measurable requirements:

| Mechanism | Why needed | Simpler alternative rejected because |
|---|---|---|
| `decimal.js` + fixed rounding stages | SC-005/SC-020 require reconcilable PKR 0.01 outcomes across proration and per-day deductions | Binary floats and ad-hoc rounding produce different net pay for identical inputs |
| Run root plus immutable versions | FR-009/FR-043–FR-048 require one run per period and preserved corrections | A second run per correction violates one-run-per-period; in-place edits destroy approved evidence |
| PostgreSQL-leased delivery jobs | Retries occur minutes later and must survive restarts at 500-recipient scale | In-request sends lose attempts; timers are non-durable; a broker adds infrastructure without current need |
| Background payslip/list PDF jobs | A 500-document batch must not occupy an HTTP request | Synchronous generation risks timeouts, memory spikes, and partial output |
| Close-once `effective_to` write | An open-ended configuration would make every later change an overlap | Deriving ranges from start dates cannot represent a bounded current salary |

## Dependencies and Release Risks

- **ROL mapping**: Every capability in `contracts/salary-permissions.md` must be registered or mapped. Missing grants deny by default; no job title is hard-coded.
- **STF-01 verified email**: Delivery requires a verified work-email attestation. If the staff read cannot expose it, payslips are `NOT_DELIVERABLE` rather than sent to an unverified address. An additive read field is required before release.
- **STF-03 attendance and leave**: Calculation depends on authoritative attendance results and approved leave days. Missing rows block the run; the feature never infers Present or Absent.
- **Leave-category classification**: No current owner stores paid/unpaid classification. The `LeavePolicyPort` must be backed by an approved policy source; until then, `UNCLASSIFIED` blocks submission. This is the largest integration gap and must be resolved by an approved additive read, not a salary-module category table.
- **ACD-04 calendar**: A published calendar revision and full-period scheduled working days are required; the calculation freezes the revision used. Missing calendar fails closed.
- **Settings**: IANA time zone, currency context, school identity, locale, and retention are required; date-sensitive commands fail closed without a time zone.
- **Audit**: The shared writer must participate in the command transaction or provide equivalent atomic durability.
- **MSG-02 boundary**: No MSG-02 implementation exists yet. The transport port isolates the choice; the configured school relay may serve until MSG-02 lands. Changing providers must not change attempt or status semantics.
- **Operations approval**: RPO/RTO, backup frequency, private-file retention, and restore-drill evidence are required before release.
- **PDF renderer**: The shared document service must produce deterministic A4 output with text amounts and readable fonts; if it cannot, adding an engine is a reviewed decision, not a silent substitution.
- **Finance boundary**: Finance may later consume an approved run total as read-only money-out. This feature does not post, reconcile, or expose a finance API, and contract review must fail if payroll posting appears.

## Done When

- [x] Plan workflow executed through Phase 0 research and Phase 1 design.
- [x] Constitution gates evaluated before and after design with no unapproved violation.
- [x] All product and design unknowns resolved or recorded as explicit release gates.
- [x] `research.md`, `data-model.md`, `contracts/`, and `quickstart.md` generated and cross-checked.
- [x] Contract syntax validated (JSON parse, YAML parse, internal `$ref` resolution).
- [x] Extension hooks checked according to the skill workflow.
- [ ] `$speckit-tasks` remains the next workflow and is not executed by this plan.
- [ ] Operations-policy values, the classification provider, and the verified-email attestation are confirmed before release, not before task generation.
