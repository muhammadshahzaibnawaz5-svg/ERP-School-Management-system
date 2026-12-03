---

description: "Dependency-ordered TDD task list for literal ROL-01/ROL-02/ROL-03"
---

# Tasks: Roles and Permissions

**Input**: Design documents from `specs/001-roles-permissions/`

**Scope gate**: `Requirements.md` is the sole product authority and remains limited to ROL-01, ROL-02, and ROL-03. Do not implement revocation, status changes, role assignment to users, direct user permissions, permission-definition CRUD, credentials, or audit UI.

**TDD rule**: For each story, write and observe the listed unit, integration, authorization, negative, contract, and end-to-end tests fail for the intended reason before implementing the corresponding behavior.

## Phase 1: Setup (Shared Infrastructure)

- [ ] T001 Verify that `Requirements.md` contains only ROL-01, ROL-02, and ROL-03 and record the literal-scope decision in `docs/verification/roles-permissions-release.md` (ROL-01, ROL-02, ROL-03; Constitution I)
- [ ] T002 [P] Create npm-workspace declarations and scripts in `package.json` for `backend` and `frontend` (ROL-01, ROL-02, ROL-03; Constitution VIII)
- [ ] T003 [P] Install and configure NestJS, Prisma, PostgreSQL client, Zod, `jose`, Pino, Vitest, Supertest, Testcontainers, and OpenAPI validation in `backend/package.json` and `backend/tsconfig.json` (ROL-01, ROL-02, ROL-03; plan Technical Context)
- [ ] T004 [P] Install and configure React, Vite, TanStack Query, React Hook Form, Radix UI, i18next, Playwright, and frontend test scripts in `frontend/package.json` and `frontend/vite.config.ts` (ROL-01, ROL-02, ROL-03; FR-021, FR-022)
- [ ] T005 [P] Define PostgreSQL local/test services, encrypted-backup test configuration, non-secret environment variables, and backup ownership placeholders in `docker-compose.yml` and `.env.example` (FR-014–FR-016; Constitution IX)
- [ ] T006 [P] Configure backend Vitest/Testcontainers/Supertest/OpenAPI runners and frontend Playwright/usability runners in `backend/test/vitest.config.ts`, `backend/test/testcontainers.ts`, `backend/test/supertest.ts`, and `frontend/playwright.config.ts` (Constitution VIII, X)
- [ ] T007 [P] Document literal scope, local setup, existing identity/catalog/audit dependencies, and test commands in `README.md` from `specs/001-roles-permissions/quickstart.md` (ROL-01, ROL-02, ROL-03; Constitution I, IX)

**Checkpoint**: Dependencies install, tests launch, the existing catalog/audit/identity boundaries are configured, and no unsupported scope is present.

---

## Phase 2: Foundational (Blocking Prerequisites)

### Tests first

- [ ] T008 [P] Add unit tests for Unicode NFKC, trimming, whitespace collapse, case-folding, required fields, and role/user length boundaries in `backend/test/unit/common/normalization.spec.ts` (FR-004, FR-011, FR-012)
- [ ] T009 [P] Add authorization-policy unit tests for authentication, operation-specific authorization, deny-by-default, execution-time recheck, and safe denial in `backend/test/unit/identity/authorization-policy.spec.ts` (FR-001, FR-002, FR-013, FR-017)
- [ ] T010 [P] Add Testcontainers integration tests for tables, foreign keys, normalized unique indexes, unique role-permission associations, and transaction atomicity in `backend/test/integration/persistence/schema-invariants.spec.ts` (FR-004, FR-008, FR-009, FR-011, FR-014)
- [ ] T011 [P] Add audit tests for exactly one event per success, validation failure, duplicate, and denial; safe fields; no secrets; append-only behavior in `backend/test/audit/audit-baseline.spec.ts` (FR-015, FR-016)
- [ ] T012 [P] Add OpenAPI/RFC 7807 contract tests for all baseline routes, status codes, correlation IDs, and protected-resource disclosure rules in `backend/test/contract/openapi-contract.spec.ts` using `specs/001-roles-permissions/contracts/openapi.yaml` (FR-001, FR-002, FR-017)
- [ ] T013 [P] Add audit-failure rollback and mixed-validity assignment rollback tests in `backend/test/integration/transactions/rollback.spec.ts` (FR-008, FR-014–FR-016, SC-004, SC-005)
- [ ] T014 [P] Add encrypted backup, access control, monitoring, restore completeness, and measurable recovery-objective checks in `backend/test/integration/recovery/backup-restore.spec.ts` (FR-014–FR-016; Constitution IX)
- [ ] T015 [P] Add automated accessibility harness plus manual screen-reader/keyboard review protocol in `frontend/e2e/accessibility-baseline.spec.ts` and `docs/verification/accessibility-review.md` (FR-021, FR-022; Constitution X)
- [ ] T016 [P] Define and instrument the representative-administrator usability study for first-attempt completion, median time, and outcome recognition in `frontend/test/usability/roles-permissions-study.spec.ts` and `docs/verification/usability-protocol.md` (SC-006, SC-007)

### Implementation

- [ ] T017 Create Prisma models for users, roles, existing permissions, role-permission assignments, and audit events in `backend/prisma/schema.prisma` exactly matching `specs/001-roles-permissions/data-model.md` (FR-004, FR-005, FR-009, FR-011, FR-015, FR-016)
- [ ] T018 Create the greenfield migration with tables, foreign keys, normalized unique indexes, role-permission uniqueness, check constraints, and audit immutability trigger in `backend/prisma/migrations/0001_roles_permissions/migration.sql`; do not seed permission definitions (FR-004, FR-009, FR-011, FR-016, FR-020)
- [ ] T019 Implement Prisma client lifecycle and one-transaction command runner in `backend/src/persistence/prisma.service.ts` and `backend/src/persistence/transaction-runner.ts` (FR-008, FR-014–FR-016)
- [ ] T020 Implement normalization, server validation, correlation IDs, RFC 7807 Problem Details, and safe error mapping in `backend/src/common/normalization.ts`, `backend/src/common/validation.pipe.ts`, `backend/src/common/problem-details.ts`, and `backend/src/common/correlation-id.ts` (FR-012, FR-017)
- [ ] T021 Implement the adapter to the existing authenticated principal and operation-specific authorization policy in `backend/src/identity/identity.adapter.ts`, `backend/src/identity/caller-principal.ts`, and `backend/src/identity/authorization-policy.ts` (FR-001, FR-002, FR-013, FR-017)
- [ ] T022 Implement append-only audit writing, safe payload projection, auditor-access adapter, and platform-retention boundary in `backend/src/audit/audit.service.ts`, `backend/src/audit/auditor-access.adapter.ts`, and `backend/src/audit/audit.module.ts` (FR-015, FR-016; Constitution VI, IX)
- [ ] T023 Register common, identity, persistence, audit, and access-administration modules in `backend/src/main.ts` and `backend/src/app.module.ts`, including global validation and Problem Details handling (ROL-01, ROL-02, ROL-03; Constitution II, IV)

**Checkpoint**: Foundation tests pass, platform-owned permission/audit boundaries are explicit, and all user-story tests can run against a real transaction boundary.

---

## Phase 3: User Story 1 - Create a Role (Priority: P1) 🎯 MVP

**Goal**: Create exactly one valid, uniquely normalized role with no initial permissions (ROL-01; FR-003–FR-005).

**Independent Test**: Authorized valid creation succeeds once; invalid, duplicate, unauthenticated, unauthorized, repeated, and audit-failure requests produce no partial state and one safe audit event.

### Tests first

- [ ] T024 [P] [US1] Add unit tests for role command validation, normalization, default active representation, optional description, and no-initial-permissions invariant in `backend/test/unit/access-administration/roles/create-role.spec.ts` (ROL-01; FR-003, FR-004, FR-005, FR-012)
- [ ] T025 [P] [US1] Add integration tests for successful role creation, persisted normalized name, no assignments, audit event, and parallel duplicate outcome in `backend/test/integration/access-administration/roles/create-role.spec.ts` (ROL-01; FR-003–FR-005, FR-014, FR-015, SC-001, SC-003, SC-005)
- [ ] T026 [P] [US1] Add authorization tests for unauthenticated, unauthorized, and authorized role creation in `backend/test/authorization/access-administration/roles/create-role.spec.ts` (ROL-01; FR-001, FR-002, FR-017)
- [ ] T027 [P] [US1] Add negative tests for blank, over-length, normalized-duplicate, forged actor/default-state, and audit-failure role creation in `backend/test/integration/access-administration/roles/create-role.negative.spec.ts` (ROL-01; FR-004, FR-012–FR-016, SC-003, SC-004, SC-005)
- [ ] T028 [P] [US1] Add OpenAPI contract tests for role list/detail/create and Problem Details in `backend/test/contract/access-administration/roles.contract.spec.ts` (ROL-01; FR-001, FR-002, FR-003, FR-017)
- [ ] T029 [P] [US1] Add keyboard-only, focus, screen-reader-name, error-association, and non-color Playwright coverage for `/access/roles/new` in `frontend/e2e/roles-create.spec.ts` (ROL-01; FR-021, FR-022, SC-006, SC-009)

### Implementation

- [ ] T030 [US1] Define role request/response schemas, normalized-name value object, and safe projections in `backend/src/access-administration/roles/role.schemas.ts` and `backend/src/access-administration/roles/role.types.ts` (ROL-01; FR-003–FR-005)
- [ ] T031 [US1] Implement role repository and create/list/detail service behavior in `backend/src/access-administration/roles/role.repository.ts` and `backend/src/access-administration/roles/role.service.ts` using transaction, policy, normalization, and audit boundaries (ROL-01; FR-003–FR-005, FR-013–FR-016)
- [ ] T032 [US1] Implement role list, detail, and creation controllers with server-side authorization and Problem Details in `backend/src/access-administration/roles/role.controller.ts` (ROL-01; FR-001–FR-004, FR-017)
- [ ] T033 [P] [US1] Implement role API/query hooks and safe errors in `frontend/src/features/access-administration/roles/role.api.ts` and `frontend/src/lib/api-client.ts` (ROL-01; FR-017, FR-021, FR-022)
- [ ] T034 [P] [US1] Implement accessible role list, create form, and detail shell in `frontend/src/features/access-administration/roles/RoleListPage.tsx`, `frontend/src/features/access-administration/roles/CreateRolePage.tsx`, and `frontend/src/features/access-administration/roles/RoleDetailPage.tsx` (ROL-01; FR-003, FR-021, FR-022)

**Checkpoint**: US1 is independently demonstrable and is the recommended MVP.

---

## Phase 4: User Story 2 - Assign Permissions to a Role (Priority: P1)

**Goal**: Add existing valid catalog permissions to a role exactly once while preserving prior assignments (ROL-02; FR-006–FR-009, FR-020).

**Independent Test**: Authorized valid assignment succeeds additively; duplicate, invalid, mixed-validity, stale, unauthenticated, and unauthorized requests leave assignment state unchanged and produce safe audit evidence.

### Tests first

- [ ] T035 [P] [US2] Add unit tests for request shape, active catalog filtering, additive set behavior, duplicate handling, and assignment preservation in `backend/test/unit/access-administration/assignments/assign-permissions.spec.ts` (ROL-02; FR-006, FR-007, FR-009, FR-020)
- [ ] T036 [P] [US2] Add integration tests for assignment persistence, existing-assignment preservation, safe audit before/after context, and atomic multi-permission requests in `backend/test/integration/access-administration/assignments/assign-permissions.spec.ts` (ROL-02; FR-006–FR-009, FR-014–FR-016, SC-001, SC-004, SC-005)
- [ ] T037 [P] [US2] Add authorization tests for authenticated allow, unauthenticated deny, unauthorized deny, and current-policy recheck in `backend/test/authorization/access-administration/assignments/assign-permissions.spec.ts` (ROL-02; FR-001, FR-002, FR-013, FR-017)
- [ ] T038 [P] [US2] Add negative and concurrency tests for unknown/inactive permission, missing role, duplicate IDs, duplicate active assignment, parallel assignment, forged claims, and audit rollback in `backend/test/integration/access-administration/assignments/assign-permissions.negative.spec.ts` and `backend/test/concurrency/assign-permissions-race.spec.ts` (ROL-02; FR-007–FR-009, FR-013, FR-014, SC-003, SC-004, SC-005)
- [ ] T039 [P] [US2] Add OpenAPI contract tests for read-only permission catalog and role-permission assignment in `backend/test/contract/access-administration/permissions.contract.spec.ts` (ROL-02; FR-006, FR-008, FR-017, FR-020)
- [ ] T040 [P] [US2] Add keyboard-only, screen-reader, focus, mixed-validity, duplicate, and denial Playwright coverage in `frontend/e2e/role-permission-assignment.spec.ts` (ROL-02; FR-006–FR-009, FR-021, FR-022, SC-006, SC-009)

### Implementation

- [ ] T041 [US2] Implement read-only catalog repository/service and one shared effective assignment projection in `backend/src/access-administration/permissions/permission.repository.ts`, `backend/src/access-administration/permissions/permission.service.ts`, and `backend/src/access-administration/permissions/effective-permissions.query.ts` (ROL-02; FR-006, FR-020)
- [ ] T042 [US2] Implement additive assignment transaction logic, duplicate-safe uniqueness handling, current authorization checks, and exactly-one audit event in `backend/src/access-administration/assignments/role-permission.service.ts` (ROL-02; FR-006–FR-009, FR-013–FR-017)
- [ ] T043 [US2] Implement permission catalog and assignment controllers in `backend/src/access-administration/permissions/permission.controller.ts` and `backend/src/access-administration/assignments/role-permission.controller.ts` (ROL-02; FR-001, FR-002, FR-006, FR-008, FR-017, FR-020)
- [ ] T044 [P] [US2] Implement catalog queries, assignment mutation, in-flight submit protection, and safe error mapping in `frontend/src/features/access-administration/permissions/permission.api.ts` and `frontend/src/features/access-administration/roles/role-permission.api.ts` (ROL-02; FR-017, FR-021, FR-022)
- [ ] T045 [P] [US2] Implement accessible permission catalog and additive role-assignment panel in `frontend/src/features/access-administration/permissions/PermissionCatalogPage.tsx` and `frontend/src/features/access-administration/roles/RolePermissionsPanel.tsx` (ROL-02; FR-006, FR-007, FR-021, FR-022)

**Checkpoint**: US2 is independently testable and does not create permission definitions or direct user permissions.

---

## Phase 5: User Story 3 - Create a User (Priority: P2)

**Goal**: Create exactly one valid, uniquely normalized user under existing account-policy rules (ROL-03; FR-010–FR-012, FR-019).

**Independent Test**: Authorized valid creation succeeds once; duplicate, invalid, unauthenticated, unauthorized, repeated, and audit-failure requests create no partial user state and produce safe audit evidence.

### Tests first

- [ ] T046 [P] [US3] Add unit tests for username/display-name/email validation, normalization, required fields, and safe projection in `backend/test/unit/access-administration/users/create-user.spec.ts` (ROL-03; FR-010–FR-012)
- [ ] T047 [P] [US3] Add integration tests for one successful user creation, persisted normalized identifier, account-policy fields, audit after-state, and atomic rollback in `backend/test/integration/access-administration/users/create-user.spec.ts` (ROL-03; FR-010, FR-014–FR-016, SC-001, SC-004, SC-005)
- [ ] T048 [P] [US3] Add authorization tests for authenticated allow, unauthenticated deny, unauthorized deny, and forged actor claims in `backend/test/authorization/access-administration/users/create-user.spec.ts` (ROL-03; FR-001, FR-002, FR-013, FR-017)
- [ ] T049 [P] [US3] Add negative and concurrency tests for blank/over-length fields, malformed email, duplicate normalized username, repeated creates, and audit failure in `backend/test/integration/access-administration/users/create-user.negative.spec.ts` and `backend/test/concurrency/create-user-race.spec.ts` (ROL-03; FR-011–FR-014, SC-003, SC-004, SC-005)
- [ ] T050 [P] [US3] Add OpenAPI contract tests for user list/detail/create and safe Problem Details in `backend/test/contract/access-administration/users.contract.spec.ts` (ROL-03; FR-010–FR-012, FR-017)
- [ ] T051 [P] [US3] Add keyboard-only, screen-reader, focus, field-error, duplicate, and denial Playwright coverage in `frontend/e2e/users-create.spec.ts` (ROL-03; FR-010–FR-012, FR-021, FR-022, SC-006, SC-009)

### Implementation

- [ ] T052 [US3] Define user request/response schemas, normalized username value object, and safe projections in `backend/src/access-administration/users/user.schemas.ts` and `backend/src/access-administration/users/user.types.ts` (ROL-03; FR-010–FR-012)
- [ ] T053 [US3] Implement user repository and atomic create/list/detail service behavior in `backend/src/access-administration/users/user.repository.ts` and `backend/src/access-administration/users/user.service.ts` using existing account policy, transaction, authorization, and audit boundaries (ROL-03; FR-010–FR-017, FR-019)
- [ ] T054 [US3] Implement user list, detail, and creation controllers in `backend/src/access-administration/users/user.controller.ts` with server-side authorization and safe errors (ROL-03; FR-001, FR-002, FR-010–FR-017)
- [ ] T055 [P] [US3] Implement user API/query hooks and safe Problem Details mapping in `frontend/src/features/access-administration/users/user.api.ts` and `frontend/src/features/access-administration/users/user.queries.ts` (ROL-03; FR-017, FR-021, FR-022)
- [ ] T056 [P] [US3] Implement accessible users list, create-user form, and user-detail view using only account-policy fields in `frontend/src/features/access-administration/users/UserListPage.tsx`, `frontend/src/features/access-administration/users/CreateUserPage.tsx`, and `frontend/src/features/access-administration/users/UserDetailPage.tsx` (ROL-03; FR-010, FR-019, FR-021, FR-022)

**Checkpoint**: US3 is independently testable and does not assign roles, credentials, or direct permissions.

---

## Phase 6: User Story 4 - Protect Administrative Actions (Priority: P1)

**Goal**: Protect every baseline operation with server-side authorization, safe denial, execution-time recheck, and audit evidence (FR-001, FR-002, FR-013, FR-015–FR-017).

**Independent Test**: Every baseline endpoint returns safe 401/403 behavior for unauthenticated/unauthorized callers, changes no state, and writes one safe denial audit event.

### Tests first

- [ ] T057 [P] [US4] Add the complete 401/403 authorization matrix for every role, permission, and user endpoint in `backend/test/authorization/access-administration/authorization-matrix.spec.ts` (FR-001, FR-002, FR-017)
- [ ] T058 [P] [US4] Add negative tests for forged actor/role/permission claims, protected-existence leakage, double-submit, and authorization changes between request start and commit in `backend/test/integration/access-administration/authorization-negative.spec.ts` (FR-013, FR-014, FR-017)
- [ ] T059 [P] [US4] Add audit outcome-matrix tests proving exactly one event for success, validation failure, duplicate, and denial across all three operations in `backend/test/audit/access-administration-outcome-matrix.spec.ts` (FR-015, FR-016, SC-005)
- [ ] T060 [P] [US4] Add Playwright coverage for forbidden states, safe messages, no partial success, focus restoration, and non-color cues in `frontend/e2e/access-denied.spec.ts` (FR-017, FR-021, FR-022, SC-002, SC-007, SC-009)

### Implementation

- [ ] T061 [US4] Apply the shared authorization guard and Problem Details filter to the already-created role, permission, and user controllers in `backend/src/common/authorization.guard.ts`, `backend/src/common/problem-details.filter.ts`, and `backend/src/access-administration/access-administration.module.ts` (FR-001, FR-002, FR-013, FR-017)
- [ ] T062 [US4] Implement frontend protected routes, authoritative 401/403/409 mapping, safe denial state, and focus restoration in `frontend/src/app/ProtectedRoute.tsx`, `frontend/src/lib/api-errors.ts`, and `frontend/src/components/PermissionDeniedState.tsx` (FR-017, FR-021, FR-022)
- [ ] T063 [P] [US4] Add representative-admin usability instrumentation and outcome-recognition reporting to `frontend/src/lib/usability-metrics.ts` and `frontend/test/usability/roles-permissions-study.spec.ts` (SC-006, SC-007)
- [ ] T064 [P] [US4] Add manual screen-reader and keyboard acceptance evidence for all three primary journeys to `docs/verification/accessibility-review.md` (FR-021, FR-022, SC-009)

**Checkpoint**: All baseline endpoints are protected without adding administrator roles, permission definitions, or unsupported lifecycle operations.

---

## Phase 7: Polish, Migration, Documentation & Final Validation

- [ ] T065 [P] Add migration apply/backup/restore verification and evidence in `backend/test/integration/migrations/roles-permissions-migration.spec.ts` and `docs/verification/roles-permissions-release.md` (FR-014–FR-016; Constitution IX)
- [ ] T066 [P] Add OpenAPI drift and route-scope checks proving no revoke/status/user-role/permission-definition endpoints exist in `backend/test/contract/openapi-drift.spec.ts` (ROL-01, ROL-02, ROL-03; FR-018, FR-019, FR-020, SC-008)
- [ ] T067 [P] Add encrypted backup configuration, monitoring, ownership, recovery objectives, and restore runbook evidence in `docs/runbooks/access-administration.md` and `docs/verification/recovery-review.md` (FR-014–FR-016; Constitution IX)
- [ ] T068 [P] Add module ownership, public boundaries, permission model, failure behavior, and operational assumptions to `docs/roles-and-permissions.md` (ROL-01, ROL-02, ROL-03; Constitution II)
- [ ] T069 Run backend unit/integration/authorization/negative/contract/audit/recovery suites and frontend unit/E2E/usability/accessibility suites; record reproducible results in `docs/verification/roles-permissions-release.md` (SC-001, SC-002, SC-003, SC-004, SC-005, SC-006, SC-007, SC-008, SC-009; Constitution VIII–X)
- [ ] T070 Perform final source traceability review in `docs/verification/roles-permissions-release.md` mapping every task and behavior to ROL-01, ROL-02, ROL-03, FR-001–FR-022, SC-001–SC-009, or a named constitutional safeguard; confirm no unsupported scope exists (Constitution I)
- [ ] T071 Obtain independent review sign-off for authorization, audit, privacy, migration/recovery, accessibility, usability, documentation, and constitution compliance in `docs/verification/roles-permissions-release.md` (Constitution I–X)

---

## Dependencies & Execution Order

- **Phase 1 (T001–T007)**: T001 confirms literal source scope; setup tasks may then run in parallel.
- **Phase 2 (T008–T023)**: Tests T008–T016 precede foundation implementations T017–T023 and block all stories.
- **US1 (T024–T034)**: First story and MVP; depends on Phase 2.
- **US2 (T035–T045)**: Depends on US1 role persistence and contract surfaces; tests precede assignment implementation.
- **US3 (T046–T056)**: Depends only on Phase 2 and existing account-policy boundary; it does not depend on user-role assignment.
- **US4 (T057–T064)**: Authorization matrix is written first; T061 route wiring occurs only after T032, T043, and T054 controllers exist.
- **Polish (T065–T071)**: Depends on all desired story checkpoints; recovery, audit, accessibility, usability, and scope checks must pass before release.

### Safe Parallel Opportunities

After T001: T002–T007.

After Phase 2: story test suites T024–T029, T035–T040, T046–T051, and T057–T060 can be authored in parallel in separate files.

After the relevant tests fail: frontend and backend implementation tasks marked `[P]` can proceed in parallel within each story.

### Independent Test Criteria

| Story | Pass condition |
|---|---|
| US1 | Exactly one valid role with no permissions; invalid, duplicate, denied, repeated, and audit-failure requests leave no partial state. |
| US2 | Only valid existing permissions are added once; existing assignments are preserved; mixed/duplicate/denied requests are atomic and safe. |
| US3 | Exactly one valid user is created under existing account rules; invalid/duplicate/denied requests leave no partial state. |
| US4 | Every baseline endpoint safely denies unauthenticated/unauthorized requests and records one safe denial event. |

## Implementation Strategy

### MVP First

1. Complete T001–T023.
2. Complete US1 tests T024–T029 before T030–T034.
3. Validate and demo US1 independently.

### Incremental Delivery

1. Add US2 additive assignment.
2. Add US3 user creation.
3. Complete US4 protection across all baseline endpoints.
4. Complete migration/recovery, audit, usability, accessibility, documentation, traceability, and independent review tasks.

## Notes

- Every task has a direct ROL, FR, SC, plan, or named constitutional trace.
- No task creates permission definitions, assigns roles to users, assigns direct user permissions, revokes assignments, changes status, manages credentials, exposes audit UI, or adds reports/notifications/integrations.
- `[P]` means different files and no dependency on incomplete work.
