# Research: Roles and Permissions

**Feature**: `001-roles-permissions` | **Date**: 2026-12-03 | **Plan**: [plan.md](./plan.md)

This research resolves technical choices needed to deliver only literal ROL-01/02/03 behavior. It does not create product roles, permission definitions, credentials, lifecycle operations, or integrations.

## R1. Runtime and architecture

- **Decision**: Node.js 24 LTS with TypeScript 5.x, a NestJS modular monolith for the API, and a React/Vite SPA for administration.
- **Rationale**: One language reduces toolchain overhead; module boundaries support the constitution's ownership and testability requirements.

## R2. Persistence

- **Decision**: PostgreSQL 16 with Prisma 6 plus raw SQL for unique indexes, constraints, and audit immutability triggers.
- **Rationale**: Transactions, relational integrity, and enforceable normalized uniqueness are required for ROL-01/02/03.

## R3. Existing identity and authorization boundary

- **Decision**: Consume the existing authenticated principal and authorization policy. Use a local test double only in automated tests.
- **Rationale**: Authentication methods, administrator types, credentials, and account recovery are outside this feature. Server-side authorization must still be re-evaluated at submission.

## R4. Validation and normalization

- **Decision**: Normalize identifiers with Unicode NFKC, trim, collapse internal whitespace, and case-fold. Store display and normalized values. Reject blank or over-length input at the server boundary.
- **Rationale**: This supports FR-004, FR-011, and constitutional duplicate prevention without defining new business identity rules.

## R5. Permission catalog ownership

- **Decision**: The permission catalog is an existing read-only dependency. This feature reads active entries and never seeds, creates, edits, groups, or deletes permission definitions.
- **Rationale**: FR-020 and the source requirements do not authorize permission-definition management.

## R6. Transactions and duplicate prevention

- **Decision**: Each mutation runs in one transaction. Database unique constraints are the final arbiter for normalized role/user identifiers and role-permission associations. A mixed-validity assignment is rejected as a whole.
- **Rationale**: FR-007–FR-014 and the constitution require no partial state and race-safe duplicate prevention.

## R7. Audit boundary

- **Decision**: Write exactly one safe append-only audit event for every successful, invalid, duplicate, and denied baseline operation. The existing audit platform owns auditor access, retention, backup, and maintenance.
- **Rationale**: FR-015/FR-016 and Constitution VI require evidence without introducing audit-management scope.

## R8. API and error contract

- **Decision**: REST under `/api/v1/access`, OpenAPI 3.1, RFC 7807 Problem Details, stable error codes, and correlation IDs.
- **Rationale**: The contract is explicit, safe, and straightforward for the UI and tests.

## R9. UI and accessibility

- **Decision**: React 19, Vite 7, TanStack Query, React Hook Form, Radix UI primitives, and i18next. English is the base language; strings are externalized. Automated checks are supplemented by manual keyboard and screen-reader review.
- **Rationale**: Constitution X and SC-006/SC-007/SC-009 require accessible, measurable primary journeys.

## R10. Testing and operations

- **Decision**: Vitest, Supertest, Testcontainers PostgreSQL, Playwright, OpenAPI validation, a representative-admin usability study, encrypted monitored backups, and tested restore evidence.
- **Rationale**: Constitution VIII/IX and the measurable success criteria require deterministic behavior, recovery evidence, and user-outcome measurement.

## Alternatives rejected

- Permission-definition seeding in this feature: conflicts with FR-020.
- Password/session/account-recovery implementation: out of scope.
- User-role assignment, direct user permissions, revocation, status transitions, and audit UI: not present in literal ROL-01/02/03.
- Microservices or event sourcing: unnecessary for the stated scale and transaction boundary.
