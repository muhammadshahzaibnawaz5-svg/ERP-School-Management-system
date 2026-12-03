# UI Contracts: Roles and Permissions

**Feature**: `001-roles-permissions` | **Date**: 2026-12-03

The UI is server-authoritative and covers only ROL-01/02/03. It never grants authority, trusts client-side role state, or exposes unsupported lifecycle operations.

## Routes

| Route | Purpose | Primary API |
|---|---|---|
| `/access/roles` | List/search roles | `GET /access/roles` |
| `/access/roles/new` | Create role | `POST /access/roles` |
| `/access/roles/:roleId` | Role detail and additive permission assignment | `GET /access/roles/{roleId}`, `POST .../permissions` |
| `/access/users` | List/search users | `GET /access/users` |
| `/access/users/new` | Create user | `POST /access/users` |
| `/access/users/:userId` | User detail | `GET /access/users/{userId}` |
| `/access/permissions` | Read-only permission catalog | `GET /access/permissions` |

No audit UI, permission-definition CRUD, role assignment to users, revocation, or status controls are provided.

## Screen Contracts

### Roles List

- Displays name, assignment count, and updated metadata.
- Supports search, empty/no-results/error/retry/forbidden states, and create-role navigation.
- Table has a caption, semantic headings, text-based status where applicable, and preserved keyboard focus.

### Create Role

- Fields: name required; description optional.
- Inline required/max-length validation; server duplicate shown as a field error.
- Success navigates to role detail and announces success through an accessible live region.
- Failure preserves input and shows no partial role.

### Role Detail and Assignment

- Displays role name, description, and assigned permissions.
- Assignment uses a multi-select from the existing active catalog and submits selected permission IDs.
- Duplicate, invalid, unavailable, and denied outcomes are safe and field-associated.
- No revoke, rename, status, or delete action is rendered.

### Users List and Create User

- Displays username, display name, and available account metadata supplied by existing policy.
- Create form uses the required account-policy fields only.
- Duplicate identifier maps to the identifier field; invalid fields map to their inputs.
- No role picker, credential control, status control, or invitation action is rendered.

### Permission Catalog

- Read-only; no create/edit/delete controls.
- Displays code, name, description, and active state supplied by the existing catalog.

## Shared UI States

| State | Behavior |
|---|---|
| Loading | Accessible skeleton/spinner without focus loss |
| Empty | Plain-language message and next action where applicable |
| Validation error | Inline message, `aria-invalid`, `aria-describedby`, focus first invalid field |
| Permission denied | Safe message; no protected existence details or partial success |
| Conflict/duplicate | Clear retry or field correction path; preserve safe unsaved input |
| Success | Visible confirmation and polite live-region announcement |
| Offline/server error | Retry action; duplicate submissions prevented client-side while server remains authoritative |

## Accessibility and Localization Contract

- All actions are keyboard operable with visible focus.
- Dialogs, forms, tables, and lists expose programmatic names and relationships.
- Errors are associated with inputs and status is not communicated by color alone.
- Responsive behavior remains usable at 320px and 200% text size; reduced motion is respected.
- English is the base language; all strings are externalized through i18next keys.
- Dates, times, and numbers use locale-aware formatting without adding an unapproved language.

## Security and Privacy UI Rules

- Do not render secrets, tokens, or audit payloads.
- Do not infer authorization from hidden controls; handle 401/403/409 as authoritative.
- Do not show protected existence details in denied states.
- Disable submit during an in-flight mutation to reduce duplicate submissions; the server remains authoritative.

## Manual Accessibility Evidence

Each primary journey—create role, assign permission, and create user—requires manual keyboard and screen-reader review in addition to automated checks. Evidence records names, relationships, focus, error association, responsive behavior, and non-color cues.
