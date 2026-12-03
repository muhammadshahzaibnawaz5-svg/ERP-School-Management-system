# Contracts: School Profile and Language

**Feature**: `002-school-profile-language` | **Date**: 2026-12-03

These contracts expose only SET-02/SET-03 behavior from the approved specification.

## Contract Set

| Artifact | Purpose |
|---|---|
| [openapi.yaml](./openapi.yaml) | REST request/response, ETag, validation, and error contract |
| [authorization-contracts.md](./authorization-contracts.md) | Server-side operation, school-context, self-service, audit, and concurrency rules |
| [ui-contracts.md](./ui-contracts.md) | Routes, screens, states, accessibility, localization, and unsaved/conflict behavior |

## API Surface

All routes are under `/api/v1`. Principal, active school context, and user identity are server-derived.

| Method | Path | Purpose |
|---|---|---|
| `GET` | `/settings/school-profile` | Read current or explicit empty profile representation |
| `PUT` | `/settings/school-profile` | Atomically replace the current profile |
| `GET` | `/settings/language-configuration` | Read school configuration and governed catalog readiness |
| `PUT` | `/settings/language-configuration` | Atomically replace enabled/default configuration |
| `GET` | `/me/language-preference` | Read own stored/effective language and enabled choices |
| `PUT` | `/me/language-preference` | Atomically replace only the caller's preference |

Every GET returns a strong `ETag`. Every PUT requires `If-Match`; the virtual empty/no-preference representation uses revision zero. Whole-resource replacement is intentional so validation and audit apply atomically.

## Excluded Contract Surface

No endpoint exists for profile-definition CRUD, custom fields, branding, file/logo upload, language-catalog CRUD, translation authoring/approval, locale-rule administration, another user's preference, profile deletion/history/restore, audit browsing, or backup/restore.

