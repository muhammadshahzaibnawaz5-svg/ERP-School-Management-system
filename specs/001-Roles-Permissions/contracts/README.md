# Contracts: Roles and Permissions

**Feature**: `001-roles-permissions` | **Date**: 2026-12-03

These contracts define the external and internal boundaries for the literal ROL-01/02/03 Roles and Permissions feature. They are design artifacts for planning and test generation; they do not include implementation code.

## Files

| File | Purpose |
|---|---|
| [`openapi.yaml`](./openapi.yaml) | REST API contract: endpoints, request/response schemas, security, status codes, and RFC 7807 error shapes. |
| [`authorization-contracts.md`](./authorization-contracts.md) | Internal authorization and administration policy contracts: principal model, decision rules, invariants, transaction boundaries, and error codes. |
| [`ui-contracts.md`](./ui-contracts.md) | Administration UI contract: routes, screens, states, accessibility, localization, and API mapping. |

## Contract Rules

- All endpoints require authenticated server-side authorization; no client-supplied role, permission, or actor claim is trusted.
- Permissions are assigned only to roles from the existing read-only permission catalog.
- Mutations are transactional and emit audit events. A failed audit write rolls back the business change.
- Error responses use RFC 7807 Problem Details with a stable `code` extension. Permission-denied responses disclose no protected details.
- Scope is limited to literal ROL-01/02/03. No permission-definition CRUD, direct user permissions, role assignment to users, revocation, status controls, or audit UI is exposed.
