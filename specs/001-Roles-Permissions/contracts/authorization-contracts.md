# Authorization and Administration Contracts

**Feature**: `001-roles-permissions` | **Date**: 2026-12-03

This contract preserves the existing authentication and authorization boundary while defining the server-side checks required for literal ROL-01/02/03 operations. It does not define administrator types, permission definitions, credentials, or lifecycle operations.

## Caller Principal

```text
CallerPrincipal
  userId: uuid
  username: string
  isAuthenticated: boolean
  isActive: boolean
  correlationId: uuid
```

The principal is resolved from trusted server-side identity and authorization data. Client-supplied roles, permissions, and actor IDs never grant authority.

## Policy Contract

```text
AuthorizationPolicy
  assertAuthenticated(principal?): CallerPrincipal
  assertCanCreateRole(principal): void
  assertCanAssignPermissions(principal, requestedPermissionCodes[]): void
  assertCanCreateUser(principal): void
```

### Decision Rules

| Operation | Required condition | Deny result |
|---|---|---|
| Create role | Authenticated caller authorized by existing policy | `401 AUTH_REQUIRED` or `403 FORBIDDEN` |
| Assign permission | Authenticated caller authorized by existing policy; requested catalog permissions valid | `401 AUTH_REQUIRED`, `403 FORBIDDEN`, or `400 VALIDATION_ERROR` |
| Create user | Authenticated caller authorized by existing policy | `401 AUTH_REQUIRED` or `403 FORBIDDEN` |
| Any mutation | Current target, catalog, authorization, and duplicate state valid at submission | `400 VALIDATION_ERROR`, `404 NOT_FOUND`, `409 DUPLICATE`, or `409 CONFLICT` |

## Administration Service Contract

Every command runs inside one database transaction:

1. Resolve the trusted principal and correlation ID.
2. Validate request shape at the server boundary.
3. Re-read target and catalog state.
4. Authorize the specific operation using the existing policy.
5. Enforce normalization, uniqueness, and referential invariants.
6. Apply the mutation.
7. Write exactly one safe audit event.
8. Commit; on any failure, roll back mutation and audit write.

```text
AccessAdministrationService
  listPermissions(query): Page<Permission>
  listRoles(query): Page<RoleSummary>
  createRole(cmd): RoleDetail
  getRole(roleId): RoleDetail
  assignRolePermissions(cmd): RoleDetail
  listUsers(query): Page<UserSummary>
  createUser(cmd): UserDetail
  getUser(userId): UserDetail
```

## Error Contract

Errors use RFC 7807 Problem Details with a stable `code` and correlation ID:

| Code | HTTP | Meaning |
|---|---:|---|
| `AUTH_REQUIRED` | 401 | Missing or invalid authentication |
| `FORBIDDEN` | 403 | Authenticated but not authorized |
| `VALIDATION_ERROR` | 400 | Missing or invalid input |
| `DUPLICATE` | 409 | Normalized identifier or active assignment already exists |
| `NOT_FOUND` | 404 | Target not found for an authorized request |
| `CONFLICT` | 409 | Concurrent or state conflict |

Protected-resource 403/404 responses must not disclose whether a specific role, permission, user, or policy exists beyond what the caller is allowed to know.

## Security Boundaries

- Authorization is enforced server-side at every protected operation; UI visibility is not an authorization control.
- Authentication and authorization are re-evaluated immediately before commit.
- The permission catalog is read-only to this feature.
- No direct user permissions, user-role assignment, revocation, status change, credential flow, or permission-definition CRUD exists in this contract.
- A failed authorization or audit write produces no partial state.

## Concurrency Contract

| Scenario | Control | Expected outcome |
|---|---|---|
| Parallel duplicate role/user create | Normalized unique index + transaction | One success; other `409 DUPLICATE` |
| Same permission assigned twice in parallel | Unique role-permission index | One success/no-change; no duplicate association |
| Mixed valid/invalid assignment | Validate whole request before commit | No partial assignment |
| Authorization changes during request | Re-read policy at submission | Current decision prevails; no partial state |

## Audit Contract

Every baseline administration attempt writes exactly one `audit_events` row containing occurred time, actor/caller context, action, safe target, outcome, correlation ID, safe before/after context, and safe error metadata. Passwords, tokens, secrets, and unnecessary private data are excluded. The existing audit platform owns auditor access, retention, backup, and maintenance.
