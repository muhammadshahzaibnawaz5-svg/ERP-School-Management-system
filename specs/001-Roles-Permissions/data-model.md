# Data Model: Roles and Permissions

**Feature**: `001-roles-permissions` | **Date**: 2026-12-03 | **Spec**: [spec.md](./spec.md) | **Plan**: [plan.md](./plan.md)

This model implements only literal ROL-01/02/03 behavior. Permission definitions and audit retention/access remain owned by existing platform boundaries.

## Entity Relationship

```text
roles 1 --- * role_permission_assignments * --- 1 permissions
users 1 --- * audit_events (actor_user_id, nullable)
roles 1 --- * audit_events (target, when target_type = role)
users 1 --- * audit_events (target, when target_type = user)
```

## Entities

### User

Table: `users`

| Field | Type | Constraints | Notes |
|---|---|---|---|
| `id` | `uuid` | PK, default `gen_random_uuid()` | Stable internal identifier |
| `username` | `varchar(100)` | NOT NULL | Display/login identifier as entered |
| `normalized_username` | `varchar(100)` | NOT NULL, UNIQUE | NFKC + trim + collapse whitespace + case-fold |
| `display_name` | `varchar(200)` | NOT NULL | Human-readable name |
| `email` | `varchar(254)` | NULL | Optional; validated format; no uniqueness requirement here |
| `created_at` | `timestamptz` | NOT NULL, default `now()` | |
| `created_by` | `uuid` | NULL, FK `users(id)` | Null for bootstrap/existing boundary |

Validation: username is required and 1–100 characters after trim; normalized username is unique; display name is required and 1–200 characters; email is optional, at most 254 characters, and valid when present. No credentials, roles, status transitions, or post-creation edits are defined here.

### Role

Table: `roles`

| Field | Type | Constraints | Notes |
|---|---|---|---|
| `id` | `uuid` | PK, default `gen_random_uuid()` | |
| `name` | `varchar(100)` | NOT NULL | Display name |
| `normalized_name` | `varchar(100)` | NOT NULL, UNIQUE | NFKC + trim + collapse whitespace + case-fold |
| `description` | `varchar(500)` | NULL | Optional |
| `created_at` | `timestamptz` | NOT NULL, default `now()` | |
| `created_by` | `uuid` | NULL, FK `users(id)` | |

Validation: name is required and 1–100 characters after trim; normalized name is unique; duplicate active or inactive records are rejected; a new role has no permissions.

### Permission (existing catalog)

Table: `permissions`

| Field | Type | Constraints | Notes |
|---|---|---|---|
| `id` | `uuid` | PK | Owned by the existing permission-catalog provider |
| `code` | `varchar(150)` | NOT NULL, UNIQUE | Stable identifier |
| `name` | `varchar(150)` | NOT NULL | Display name |
| `description` | `varchar(500)` | NULL | |
| `is_active` | `boolean` | NOT NULL | Only active entries are assignable |

Rules: read-only in this feature; no create/update/delete endpoints or feature-owned seed of product permissions.

### RolePermissionAssignment

Table: `role_permission_assignments`

| Field | Type | Constraints | Notes |
|---|---|---|---|
| `id` | `uuid` | PK, default `gen_random_uuid()` | |
| `role_id` | `uuid` | NOT NULL, FK `roles(id)` | |
| `permission_id` | `uuid` | NOT NULL, FK `permissions(id)` | |
| `assigned_at` | `timestamptz` | NOT NULL, default `now()` | |
| `assigned_by` | `uuid` | NULL, FK `users(id)` | Existing boundary may provide system actor |

Constraints and indexes:

- Unique index on `(role_id, permission_id)`.
- Index on `role_id` and `permission_id` for assignment/detail reads.
- Assignment requires an existing role and active catalog permission.
- Repeated assignment is a duplicate/no-change outcome; no second association is created.
- Revocation, replacement, history rows, and direct user permissions are out of scope.

### AuditEvent

Table: `audit_events`

| Field | Type | Constraints | Notes |
|---|---|---|---|
| `id` | `uuid` | PK, default `gen_random_uuid()` | |
| `occurred_at` | `timestamptz` | NOT NULL, default `now()` | Immutable event time |
| `actor_user_id` | `uuid` | NULL, FK `users(id)` | Null when caller context is unavailable |
| `actor_identifier` | `varchar(200)` | NULL | Safe identifier snapshot |
| `action` | `varchar(100)` | NOT NULL | `role.created`, `role.permission.assigned`, `user.created`, `access.denied` |
| `target_type` | `varchar(50)` | NOT NULL | `role`, `user`, `role_permission`, `access` |
| `target_id` | `uuid` | NULL | Null when safe target disclosure is unavailable |
| `outcome` | `varchar(50)` | NOT NULL | `success`, `validation_failed`, `duplicate`, `denied` |
| `correlation_id` | `uuid` | NOT NULL | Request/operation correlation |
| `before_state` | `jsonb` | NULL | Safe snapshot; no secrets |
| `after_state` | `jsonb` | NULL | Safe snapshot; no secrets |
| `context` | `jsonb` | NULL | Safe error code and metadata |

Immutability: application access may insert and read through the existing audit boundary but may not update or delete rows. The platform-owned audit policy controls authorized auditor access, retention, backup, and maintenance.

## Derived Read Model

Role detail reads return the role's active catalog assignments. User detail reads return only the created user's identity fields defined by the existing account policy; this feature does not derive permissions through user-role assignments.

## Invariants and Transaction Boundaries

| Invariant | Enforcement | Traceability |
|---|---|---|
| Normalized username unique | Unique index + application normalization | ROL-03, FR-011 |
| Normalized role name unique | Unique index + application normalization | ROL-01, FR-004 |
| One role-permission association | Unique index + transaction | ROL-02, FR-007–FR-009 |
| New role has no assignments | Create transaction | ROL-01, FR-005 |
| Existing active catalog permission required | Referential integrity + application validation | ROL-02, FR-006, FR-008, FR-020 |
| Authorization rechecked at submission | Existing identity/policy boundary inside transaction | FR-001–FR-003, FR-013, FR-017 |
| Audit event for every attempt | Audit write in same transaction; failure rolls back mutation | FR-014–FR-016 |
| No partial state | Single database transaction per command | FR-008, FR-012–FR-014 |

## Migration Implications

- Greenfield initial migration creates the five tables, foreign keys, unique indexes, assignment indexes, check constraints, and audit immutability trigger.
- The migration does not create permission definitions or default users/passwords.
- Existing permission catalog rows are supplied by the owning platform or test fixture.
- Before production data exists, non-production rollback may drop the schema; after production, use forward-only migration plus tested encrypted backup/restore.
- No destructive change or legacy-data import is in scope.
