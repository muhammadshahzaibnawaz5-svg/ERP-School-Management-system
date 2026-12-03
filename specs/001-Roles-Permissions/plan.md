# Implementation Plan: Roles and Permissions

**Branch**: `001-roles-permissions` | **Date**: 2026-12-03 | **Spec**: [spec.md](./spec.md)

**Input**: Feature specification from `/specs/001-roles-permissions/spec.md`

**Scope gate**: This plan implements only the literal ROL-01, ROL-02, and ROL-03 rows in `Requirements.md`. No amendment is assumed or required. Revocation, status changes, role assignment to users, direct user permissions, permission-definition CRUD, credentials, and audit UI are not planned.

## Summary

Deliver a server-authoritative access-administration capability for the School ERP: authorized administrators create roles, assign existing catalog permissions to roles, and create users. Every mutation is authorized at execution time, validated and duplicate-safe, atomic, safe on denial, accessible, and recorded in an append-only audit trail. Existing identity, permission-catalog, and audit-platform boundaries remain dependencies rather than product scope.

## Technical Context

**Language/Version**: TypeScript 5.x on Node.js 24 LTS; React 19 + TypeScript 5.x for the administration UI.

**Dependencies**: NestJS 11, Prisma 6, PostgreSQL 16, Zod, `jose`, Pino, React 19, Vite 7, TanStack Query, React Hook Form, Radix UI primitives, i18next, Vitest, Supertest, Testcontainers, Playwright, and OpenAPI validation.

**Storage**: PostgreSQL 16 in Docker for local/test environments and managed PostgreSQL in deployment. Relational tables cover users, roles, existing permissions, role-permission assignments, and append-only audit events. Raw SQL migrations provide normalized unique indexes, partial active-assignment uniqueness, check constraints, and audit immutability triggers.

**Identity and authorization**: The application consumes the existing authenticated principal and authorization policy. A local test double may be used only in automated tests; no password, credential, session, or account-recovery product is introduced.

**Testing**: Vitest for unit/application tests; Supertest and Testcontainers PostgreSQL for integration, authorization, concurrency, and audit tests; Playwright plus manual screen-reader review for accessible end-to-end flows; OpenAPI contract validation; a usability study for SC-006/SC-007.

**Reliability and operations**: State changes and their audit inserts are transactional. Backups must be encrypted, access-controlled, monitored, and restored on a defined schedule. Recovery objectives and backup frequency must be documented before release.

**Project Type**: Web application (REST API + SPA) delivered as an npm-workspaces modular monolith.

## Constitution Check

| Principle | Result | Evidence / gate |
|---|---|---|
| I. Requirements authority and traceability | PASS | Product scope maps only to ROL-01/02/03; every task must carry a source or named constitutional safeguard. |
| II. Module ownership and separation | PASS | `identity`, `access-administration`, `audit`, and `persistence` have explicit owners and one shared effective-permission query owner. |
| III. Least-privilege access control | PASS | Existing authorization policy is enforced server-side and deny-by-default; this feature defines no new role or privilege. |
| IV. Authentication and authorization enforcement | PASS | Existing principal is authenticated before protected work; authorization and target state are re-read at submission. |
| V. Privacy and secure data handling | PASS | Safe Problem Details, minimal payloads, no secrets in logs/audit, and no protected-detail leakage on denial. |
| VI. Immutable auditability | PASS | Every baseline attempt emits one safe append-only event; platform owns auditor access and retention. |
| VII. Validation and duplicate prevention | PASS | Zod plus database constraints, normalized keys, transactions, negative tests, and concurrency tests. |
| VIII. Test-first verification | PASS | Unit, integration, authorization, negative, contract, E2E, usability, and manual accessibility tests precede implementation. |
| IX. Reliability, recovery, observability | PASS | Transactional changes, encrypted/monitored backups, measurable recovery objectives, structured logs, and restore evidence are tasked. |
| X. Accessible, localizable interfaces | PASS | Keyboard, focus, screen-reader, responsive, English/i18n, and non-color acceptance evidence is required. |

## Project Structure

```text
package.json
docker-compose.yml
backend/
├── package.json
├── tsconfig.json
├── prisma/
│   ├── schema.prisma
│   ├── migrations/0001_roles_permissions/migration.sql
│   └── fixtures/permission-catalog.json        # test/dependency fixture; not product CRUD
├── src/
│   ├── main.ts
│   ├── app.module.ts
│   ├── common/
│   ├── identity/                              # adapter to existing identity boundary
│   ├── access-administration/
│   │   ├── roles/
│   │   ├── permissions/                       # read-only catalog + shared effective query
│   │   ├── users/
│   │   ├── assignments/
│   │   └── access-administration.module.ts
│   ├── audit/                                  # append-only writer adapter
│   └── persistence/
└── test/
    ├── unit/
    ├── integration/
    ├── authorization/
    ├── concurrency/
    ├── audit/
    └── contract/
frontend/
├── package.json
├── vite.config.ts
├── src/
│   ├── app/
│   ├── features/access-administration/
│   │   ├── roles/
│   │   ├── users/
│   │   └── permissions/
│   ├── components/
│   ├── lib/
│   └── i18n/
└── e2e/
docs/
├── roles-and-permissions.md
├── runbooks/access-administration.md
└── verification/roles-permissions-release.md
```

**Structure Decision**: A modular monolith keeps transactions local while maintaining module boundaries. The access-administration module owns role, assignment, and user invariants; the permissions submodule owns read-only catalog access and one shared effective-permission query; the audit module owns append-only writing; identity remains an adapter to the existing security boundary.

## Governance and Traceability

- **Source requirements**: ROL-01 (create roles), ROL-02 (assign permissions), ROL-03 (create users).
- **No scope amendment**: `Requirements.md` remains the sole product authority and is not modified by this feature.
- **Supporting safeguards**: FR-001–FR-022, Constitution III–X, and the contracts provide delivery safeguards without defining new product roles, permission definitions, lifecycle operations, or integrations.
- **Permission catalog ownership**: The feature reads an existing catalog. Catalog rows are supplied by the owning platform or a test fixture; this feature does not create permission definitions.
- **Audit ownership**: The feature writes events through the existing audit boundary. Auditor access, retention policy, backup policy, and maintenance operations remain platform responsibilities and are verified by contract/integration tests.

## Validation and Test Strategy

| Area | What is proved | Level |
|---|---|---|
| Authorization denial | Unauthenticated and unauthorized requests return safe 401/403 outcomes with no state change | Integration and authorization matrix |
| Validation | Missing, blank, over-length, and malformed identifiers/fields are rejected safely | Unit, integration, and negative tests |
| Duplicate prevention | Normalized duplicate roles/users and duplicate active role-permission pairs cannot be created, including races | Unit, integration, concurrency |
| Atomicity | Mixed-validity requests and failed audit writes leave no partial state | Integration and rollback tests |
| Audit | Exactly one event per success, validation failure, duplicate, and denial; no secrets; append-only boundary | Audit integration tests |
| Contract | OpenAPI schemas, Problem Details, status codes, and safe errors | Contract tests |
| End-to-end | Keyboard-only role creation, permission assignment, user creation, denial, focus, names, and non-color cues | Playwright plus manual screen-reader review |
| Usability | SC-006 task completion/time and SC-007 outcome recognition with representative administrators | Usability test evidence |
| Recovery | Encrypted backup, restore, monitoring, retention, and documented recovery objectives | Operational integration/recovery tests |

## Performance and Scale Validation

Performance targets are delivery-quality checks, not new product requirements: p95 at or below 300 ms for single-record commands including audit, p95 at or below 500 ms for paginated reads, and 50 concurrent authorized administrators at the plan's target scale. These targets must be documented as operational acceptance evidence and must not be treated as additional product scope.

## Complexity Tracking

No constitution violations require justification. The selected structure is the smallest design that satisfies the three source requirements and the applicable delivery safeguards.
