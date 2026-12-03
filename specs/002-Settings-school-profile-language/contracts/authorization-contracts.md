# Authorization and Application Contracts: School Profile and Language

**Feature**: `002-school-profile-language` | **Date**: 2026-12-03

## Operation Decisions

The settings module asks the existing authorization provider for four distinct administrative decisions. These are operation names, not new role or permission-definition product records.

| Operation | Protected behavior | Does not imply |
|---|---|---|
| Profile view | Read current/empty profile and approved definition | Profile maintenance or language access |
| Profile maintenance | Read and replace profile | School-wide language maintenance |
| Language-settings view | Read full governed catalog readiness and school configuration | Configuration mutation or profile maintenance |
| School-wide language maintenance | Read and replace enabled/default configuration | Profile maintenance or another user's preference |

Every authenticated user with an active school context may read and replace only that user's own language preference. No client-supplied school ID, actor ID, user target, role, permission, definition, catalog approval, or readiness claim is authoritative.

## Request Pipeline

For every settings request:

1. Authenticate the principal and derive the active school context.
2. Authorize the administrative operation or enforce `target user == principal` for `/me`.
3. Load the current resource and verify the strong `If-Match` revision for PUT.
4. Re-read current Profile Definition or Language Catalog/version and current policy state.
5. Normalize and validate the complete replacement.
6. Apply the conditional mutation and increment revision.
7. Write exactly one safe append-only audit event.
8. Commit mutation and audit together; invalidate relevant queries only after commit.

Denial, validation, stale revision, dependency failure, and save failure leave the owned resource unchanged. They create one safe audit-only event when required by the approved audit policy and the protected writer is available. An audit-writer failure rolls back the associated mutation and produces correlated privacy-safe actionable alert evidence through the existing observability boundary; it is not represented as a persisted audit event.

## Error Contract

Errors use RFC 7807 Problem Details with a stable `code`, correlation ID, and safe field errors.

| Code | HTTP | Meaning |
|---|---:|---|
| `AUTH_REQUIRED` | 401 | No valid authenticated principal |
| `FORBIDDEN` | 403 | Administrative operation, active-school membership, or context is not permitted, including authenticated `/me` context denial |
| `VALIDATION_ERROR` | 400 | Blank School Name, unknown/invalid profile field, or malformed request |
| `INVALID_LANGUAGE_CONFIGURATION` | 400 | English disabled, duplicate/unapproved/incomplete language, or invalid default |
| `PRECONDITION_REQUIRED` | 428 | PUT omitted `If-Match` |
| `STALE_REVISION` | 412 | Resource changed since the caller read it |
| `LANGUAGE_UNAVAILABLE` | 409 | Requested preference is not currently school-enabled/valid |
| `DEPENDENCY_UNAVAILABLE` | 503 | Current Profile Definition or Language Catalog/readiness cannot be verified |
| `SAVE_UNAVAILABLE` | 503 | Persistence or required audit write did not complete |

Unauthorized responses reveal no protected profile values, catalog policy detail, resource existence, or authorization rule beyond the caller's permitted knowledge.

## Concurrency and Repeat Contract

| Scenario | Control | Expected result |
|---|---|---|
| Two maintainers replace the same profile/configuration | Strong ETag + conditional revision update | One commits; stale request receives `412 STALE_REVISION` |
| Two sessions replace one preference | Strong ETag + conditional revision update | One commits; stale request reloads current self state |
| Missing precondition | Required `If-Match` | `428 PRECONDITION_REQUIRED`; no mutation |
| Definition/catalog changes after form load | Submitted version plus authoritative re-read | `400` or `412`; prior state remains |
| Network repeats identical already-applied representation | PUT idempotence + logical operation deduplication | No duplicate resource or audit event for the same logical operation |
| Audit insert fails | Shared PostgreSQL transaction | Resource mutation rolls back; `503 SAVE_UNAVAILABLE` |

## Profile Contract

- Empty profile reads return `200` with `state: empty`, `profile: null`, and revision zero; they are not confused with load/dependency failure.
- Replacement includes current `definitionVersion`, required `schoolName`, and `optionalValues` containing only keys from the approved definition.
- School Name is NFKC-normalized, trimmed, internal whitespace collapsed, and rejected when blank.
- Unknown keys, stale definition version, and any invalid optional value reject the entire replacement.
- Successful audit context uses revisions, definition versions, changed-field keys, and before/after presence classifications, not a full optional-value snapshot.

## Language Configuration Contract

- English is always present and enabled.
- Additional enabled tags must be canonical, distinct, current, release-approved, and translation-complete.
- Exactly one default is required and it must be enabled.
- Configuration replacement never changes or deletes User Language Preference rows.
- If a preference becomes unavailable, effective resolution uses the school default and the self-service response marks the saved preference unavailable.

## Personal Preference Contract

- `/me` targets only the authenticated principal in the active school context.
- The selected tag must be in the current school-enabled set and current manifest.
- The stored preference is retained if later disabled, but is ineffective until the user makes a new valid selection.
- Effective resolution order is valid preference, then valid school default, then an explicit unavailable state with `effectiveLanguageTag: null` and `effectiveSource: none`.
- Missing translated text falls back to corresponding English text without changing the saved preference or effective-language result.

## Audit and Operational Evidence

Settings audit events contain safe actor/school/action/time/outcome/correlation, target where permitted, old/new revision, definition/catalog versions, reason codes, changed profile keys with before/after presence classifications, and language tags. They exclude secrets and unnecessary profile values. Profile and personal-preference reads consult the existing read-audit policy and create one safe event exactly when required.

Audit-writer failures produce correlated privacy-safe actionable alerts through the existing observability boundary and never masquerade as successfully persisted audit events.

Unexpected missing translations are not business audit events. They produce deduplicated/rate-limited structured operational records containing language tag, missing namespace/key, resource/build version, safe route/surface, time, correlation ID, and fallback `en`; interpolation and user-entered values are excluded.

