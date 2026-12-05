# Implementation Plan: Fee Configuration and Billing

**Branch**: `012-fee-configuration-billing` | **Date**: 2026-12-05 | **Spec**: [spec.md](./spec.md)
**Input**: Feature specification from `/specs/012-fee-configuration-billing/spec.md`

## Summary

Deliver the Fee Configuration and Billing capability for FEE-01 through FEE-04 only: fee type configuration, class fee assignment, student fee record generation/ledger, billing runs, and immutable challan issuance with controlled void-and-reissue correction. The design uses a modular-monolith boundary that owns fee configuration, fee assignment, fee records, challans, and billing audit events while consuming identity/roles, academics sessions/classes, student enrollment/transfer/withdrawal, and school profile as external module contracts. Collection, discounts, receipts, reminders, gateways, and accounting posting are explicitly out of scope.

## Technical Context

**Language/Version**: TypeScript 5.x on Node.js 24 LTS (API); React 19 + TypeScript 5.x (admin UI)  
**Primary Dependencies**: NestJS 11, Prisma 6, PostgreSQL 16, Zod, Pino, React 19, Vite 7, TanStack Query, React Hook Form, Radix UI primitives, i18next, Vitest, Supertest, Testcontainers, Playwright, OpenAPI/JSON-Schema validation. Consumed existing boundaries: authentication/session, role-permission guard (ROL), academics session/class read model (ACD-02/ACD-03), student enrollment/transfer/withdrawal events (ADM/STU), school profile read model (SET-02), append-only audit writer.  
**Storage**: PostgreSQL 16. This feature owns new tables for fee types, fee type amount versions/effective dates, class fee assignments, student fee records/lines, billing runs, challans/challan lines, challan number sequence, and fee/billing audit events. No collection/payment tables.  
**Testing**: Vitest unit/domain tests; Supertest API tests; Testcontainers PostgreSQL integration tests for uniqueness, immutability, concurrency, and transaction rollback; JSON-Schema/OpenAPI contract tests; Playwright for admin/billing workflows, accessibility, responsive, and print-preview challan checks.  
**Target Platform**: Linux container runtime; managed PostgreSQL 16; modern desktop/tablet browsers used by school staff.  
**Project Type**: Web application (REST API + SPA) in existing npm-workspaces modular monolith.  
**Performance Goals**: Fee type CRUD < 30s operator completion (API p95 < 500ms); class assignment upsert p95 < 500ms per item and bulk 50 classes × 10 fee types < 5 min; fee record generation < 10s per enrollment (p95 < 1s); billing run for 500 students/10 classes < 2 min with batched transaction chunks.  
**Constraints**: FEE-01..FEE-04 only; no collection/discounts/receipts/reminders/gateway/accounting. Deny-by-default server-side authorization. Issued student fee records and issued/void challans are immutable (no in-place field edits). Corrections are void-and-reissue only with reason and linkage. One billing run = one frequency + one billing period. Due date selected per billing run. Challan number format `CHL-<AcademicYear>-<Sequential>`, globally unique, never reused. No client-supplied actor/amount authority.  
**Scale/Scope**: 5,000 students, 100 classes, 20 fee types, 10 academic sessions; billing runs up to 500 students per batch; 10-year challan number retention.

## Constitution Check

*GATE: Must pass before Phase 0 research. Re-check after Phase 1 design.*

| Principle | Gate | Status | Evidence |
|---|---|---|---|
| I. Requirements authority & traceability | Every behavior maps to FEE-01..FEE-04; no scope expansion | PASS | Spec traceability FR-001..FR-019 mapped to FEE-01..FEE-04/All; exclusions list blocks FEE-05..FEE-09/FIN/STF/EVT/ADM payment flows. |
| II. Module ownership & separation | Fee/billing owns only fee config/assignment/records/challans; no foreign private table writes | PASS | Data model owns `fee_*` tables only; reads academics/student/settings/roles via contracts; no direct writes to source modules. |
| III. Least-privilege access control | Deny-by-default; role split enforced | PASS | FR-019 + Authorized Actors section; permissions `fee.type.manage`, `fee.assignment.manage`, `fee.billing.generate`, `fee.challan.void_reissue`, `fee.records.view` (names illustrative; actual IDs must come from ROL catalog). |
| IV. AuthN/AuthZ enforcement | Server-side on every action; no client-trusted identity | PASS | All contracts require authenticated principal; actor from session; resource scope checked server-side; no client-supplied role/amount. |
| V. Privacy & secure data handling | Minimize student/financial PII; no secrets/PII in logs | PASS | Challan/record views scoped by permission; exports/print use same auth; logs contain IDs/status/reason codes, no full student financial payload dumps. |
| VI. Immutable auditability & historical integrity | Sensitive actions append-only; no silent overwrite | PASS | Fee record/challan immutable after issue; void creates new audit event + linked replacement; amount changes effective-dated, not rewritten; audit table append-only. |
| VII. Validation & duplicate prevention | Server validation, uniqueness, race handling, no partial state | PASS | DB unique constraints for fee type/session, class assignment, active challan identity, challan number; transactions; idempotency key for billing run. |
| VIII. Test-first verification | Tests before implementation; required suites | PASS | Quickstart defines failing-first unit/integration/contract/auth/a11y tests; concurrency and immutability cases included. |
| IX. Reliability, recovery, observability | Atomic operations; no partial success; safe errors; backup/restore | PASS | Billing run transactional per chunk with run status; void+reissue atomic; structured logs/metrics; migration rollback plan; backup covers new tables. |
| X. Accessible, localizable, context-correct UI | Keyboard/focus/contrast/responsive/localized | PASS | UI requirements in quickstart/contracts; PKR formatting presentation-only; externalized strings; English base; no horizontal scroll except labeled table region. |

**Post-design re-check**: PASS (no violations introduced). Data model uses append-only/versioned records and DB constraints; contracts expose no collection endpoints; no new role invented beyond ROL-managed permissions.

## Project Structure

### Documentation (this feature)

```text
specs/012-fee-configuration-billing/
├── plan.md
├── research.md
├── data-model.md
├── quickstart.md
├── contracts/
│   ├── fee-types.openapi.yaml
│   ├── class-fee-assignments.openapi.yaml
│   ├── student-fee-records.openapi.yaml
│   ├── billing-challans.openapi.yaml
│   └── fee-billing-domain-events.schema.json
└── tasks.md              # created by /speckit.tasks (not this command)
```

### Source Code (repository root)

```text
apps/
├── api/
│   └── src/
│       ├── modules/
│       │   ├── fee-billing/
│       │   │   ├── domain/           # entities, value objects, state rules
│       │   │   ├── application/      # use cases: configure, assign, generate records, bill, void/reissue
│       │   │   ├── infrastructure/   # Prisma repos, adapters, audit writer integration
│       │   │   └── http/             # controllers, DTOs, guards, presenters
│       │   ├── academics/            # existing read contract consumer
│       │   ├── students/             # existing read contract consumer
│       │   ├── identity-access/      # existing authz
│       │   └── settings/             # existing school profile consumer
│       └── shared/
└── web/
    └── src/
        ├── features/fee-billing/
        │   ├── pages/
        │   ├── components/
        │   ├── api/
        │   ├── hooks/
        │   └── types/
        └── shared/

packages/
└── contracts/
    └── src/fee-billing/

prisma/
├── migrations/
│   └── 0012_fee_configuration_billing/
└── schema.prisma

tests/
├── unit/fee-billing/
├── integration/fee-billing/
├── contract/fee-billing/
└── e2e/fee-billing/
```

**Structure Decision**: Use the existing modular-monolith web app shape (API + web + shared contracts) consistent with prior specs. Fee/billing code is isolated under a `fee-billing` module/feature; source-module dependencies flow through read ports/adapters only.

## Phase 0 Research (output: research.md)

Research tasks dispatched and resolved:
- Effective-dated fee amount versioning without mutating historical records.
- Immutable issued-record enforcement (DB + application).
- Challan numbering uniqueness under concurrency.
- Billing run idempotency/duplicate prevention.
- Void-and-reissue linkage model.
- Pro-ration rule (calendar days) for mid-session transfer.
- Frequency-to-period amount calculation rules.
- Permission mapping to existing ROL model.

All unknowns resolved in `research.md` with no remaining NEEDS CLARIFICATION.

## Phase 1 Design (outputs: data-model.md, contracts/, quickstart.md)

- **Data model**: Defines FeeType, FeeTypeAmountVersion, ClassFeeAssignment, StudentFeeRecord, StudentFeeRecordLine, BillingRun, Challan, ChallanLine, ChallanSequence, FeeBillingAuditEvent; constraints, indexes, state transitions, immutability rules.
- **Contracts**: OpenAPI contracts for fee type config, class assignments, student fee records, billing/challan operations; domain-event schema for enrollment/transfer/withdrawal consumption and audit events.
- **Quickstart**: Runnable validation scenarios for config, assignment, enrollment record generation, billing run, duplicate prevention, void/reissue, permissions, and accessibility checks.

## Complexity Tracking

No constitution violations requiring justification.
