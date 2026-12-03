# Quickstart: Roles and Permissions

**Feature**: `001-roles-permissions` | **Date**: 2026-12-03 | **Plan**: [plan.md](./plan.md)

This guide validates literal ROL-01/02/03 behavior after implementation. It assumes the existing identity, authorization, permission-catalog, and audit-platform boundaries are configured.

## Prerequisites

- Node.js 24 LTS and npm 11+
- Docker Desktop / Docker Engine 29+
- A modern desktop browser
- Existing authenticated test principal and existing permission-catalog fixture
- Encrypted backup and restore target for recovery validation

## Local Setup

```powershell
npm install
docker compose up -d db
npm run db:migrate --workspace backend
npm run dev --workspace backend
npm run dev --workspace frontend
```

Expected local endpoints:

| Service | URL |
|---|---|
| API | `http://localhost:3000/api/v1` |
| UI | `http://localhost:5173` |
| PostgreSQL | `localhost:5432` |

Do not place credentials or tokens in source control, fixtures, logs, or audit payloads.

## Validation Scenarios

### Scenario 1: Role creation (ROL-01)

1. Authenticate as an existing authorized administrator.
2. Create role `Registrar` via `POST /access/roles`.
3. Fetch the role detail.

Expected: one active role exists with no permissions and one safe audit event.

### Scenario 2: Role validation and duplicate prevention

1. Submit a blank or over-length role name.
2. Submit the same normalized role name again, including whitespace/case variation.

Expected: `400 VALIDATION_ERROR` for invalid input, `409 DUPLICATE` for normalized duplicates, no partial rows, and one audit event per attempt.

### Scenario 3: Permission assignment (ROL-02)

1. Select active permissions from the existing catalog.
2. Assign them via `POST /access/roles/{roleId}/permissions`.
3. Repeat the same assignment and submit a mixed valid/invalid set.

Expected: valid permissions are added once, existing assignments remain, repeated assignment produces no duplicate, mixed sets are rejected atomically, and safe audit events exist.

### Scenario 4: User creation (ROL-03)

1. Authenticate as an existing authorized administrator.
2. Create user `alice` using existing account-policy fields.
3. Repeat with the same normalized username and with invalid fields.

Expected: one user is created for valid input; duplicate and invalid requests create no additional record and disclose no account secrets.

### Scenario 5: Authorization denial and stale state

1. Call every `/access/*` mutation without authentication.
2. Call each mutation as an authenticated caller lacking the specific authorization.
3. Change target or catalog state between form display and submission.

Expected: 401/403 or documented validation/conflict outcomes, no protected-detail leakage, no state change on rejection, and one safe audit event per attempt.

### Scenario 6: Accessibility and recovery

1. Complete role creation, permission assignment, and user creation with keyboard only.
2. Repeat with a screen reader and 200% text at 320px width.
3. Create an encrypted backup, restore it in a non-production environment, and verify role, user, assignment, and audit completeness.

Expected: all primary tasks remain usable, errors are associated and announced, no required meaning depends on color, and restored data is complete and consistent.

## Test Commands

```powershell
npm run test --workspace backend
npm run test:integration --workspace backend
npm run test:authorization --workspace backend
npm run test:contract --workspace backend
npm run test --workspace frontend
npm run e2e --workspace frontend
npm run test:usability --workspace frontend
```

## Related Artifacts

- [spec.md](./spec.md)
- [plan.md](./plan.md)
- [research.md](./research.md)
- [data-model.md](./data-model.md)
- [contracts/openapi.yaml](./contracts/openapi.yaml)
- [contracts/authorization-contracts.md](./contracts/authorization-contracts.md)
- [contracts/ui-contracts.md](./contracts/ui-contracts.md)
