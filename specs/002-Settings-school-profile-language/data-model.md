# Data Model: School Profile and Language

**Feature**: `002-school-profile-language` | **Date**: 2026-12-03 | **Spec**: [spec.md](./spec.md) | **Plan**: [plan.md](./plan.md)

The settings module owns only current SET-02/SET-03 state. Profile Definition, Language Catalog, authenticated User, active School Context, Audit Event storage, and operational telemetry are governed dependencies.

## Entity Relationship

```text
SchoolContext (external)
  1 ── 0..1 SchoolProfile
  1 ── 1 LanguageConfiguration
             1 ── 1..* SchoolEnabledLanguage

SchoolContext (external) 1 ── 0..* UserLanguagePreference * ── 1 User (external)

ProfileDefinition (read-only provider) ──validates──> SchoolProfile
LanguageCatalogEntry (read-only manifest) ──validates──> LanguageConfiguration / UserLanguagePreference
Settings mutations ──write atomically──> AuditEvent (existing append-only boundary)
Localization runtime ──emits──> TranslationGapRecord (operational boundary)
```

## Owned Persistent Entities

### SchoolProfile

One current profile for an active school context. Absence is the explicit “not yet configured” state.

| Field | Type | Rules |
|---|---|---|
| `id` | UUID | Primary key; server generated |
| `school_context_id` | UUID | Required; unique; server-derived external reference |
| `school_name` | text | Required; NFKC-normalized, trimmed, internal whitespace collapsed; non-blank; other limits come from current Profile Definition |
| `additional_values` | JSON object | Required object, default `{}`; keys must be approved optional fields; values must satisfy current definition; unknown keys rejected |
| `profile_definition_version` | text | Required; exact version used for validation |
| `revision` | bigint | Required, starts at 1, increases by one per successful replacement |
| `created_at` / `updated_at` | timestamp with zone | Server generated |
| `created_by` / `updated_by` | UUID | Authenticated actor reference; never client authoritative |

**Constraints and indexes**:

- `UNIQUE (school_context_id)`
- `CHECK (revision > 0)`
- Server/domain constraint: normalized `school_name` is non-blank.
- No optional key is stored unless present in the current Profile Definition.

### LanguageConfiguration

One current school-wide enabled set and default for an active school context.

| Field | Type | Rules |
|---|---|---|
| `id` | UUID | Primary key; server generated |
| `school_context_id` | UUID | Required; unique; server-derived external reference |
| `default_language_tag` | text | Required canonical tag; must reference an enabled language |
| `catalog_version` | text | Required; manifest version used for validation |
| `revision` | bigint | Required, starts at 1, increases by one per successful replacement |
| `created_at` / `updated_at` | timestamp with zone | Server generated |
| `created_by` / `updated_by` | UUID | Authenticated actor; bootstrap uses governed system actor |

**Constraints and indexes**:

- `UNIQUE (school_context_id)`
- `CHECK (revision > 0)`
- Deferred membership constraint: `default_language_tag` must exist in `SchoolEnabledLanguage` for this configuration.
- Deferred English invariant: canonical `en` must remain enabled.

### SchoolEnabledLanguage

Relational membership for the current school-wide enabled set.

| Field | Type | Rules |
|---|---|---|
| `language_configuration_id` | UUID | Required; references LanguageConfiguration; cascade only within configuration replacement transaction |
| `language_tag` | text | Required canonical tag validated against current release manifest |
| `enabled_at` | timestamp with zone | Server generated |
| `enabled_by` | UUID | Authenticated actor or governed system actor |

**Constraints and indexes**:

- `PRIMARY KEY (language_configuration_id, language_tag)` prevents duplicates.
- Index `language_tag` supports impact/validation queries.
- Every row must be release-approved and translation-complete at submission; because the catalog is external, this invariant is enforced by authoritative server validation, not a copied catalog foreign key.

### UserLanguagePreference

The last successfully saved personal choice for one user in one school. A currently disabled choice remains stored so the selector can identify it as unavailable, but it is not effective.

| Field | Type | Rules |
|---|---|---|
| `id` | UUID | Primary key; server generated |
| `school_context_id` | UUID | Required; server-derived external reference |
| `user_id` | UUID | Required; must equal authenticated principal on self-service writes |
| `language_tag` | text | Required canonical tag; must be currently enabled/approved/complete when saved |
| `revision` | bigint | Required, starts at 1, increases by one per successful replacement |
| `created_at` / `updated_at` | timestamp with zone | Server generated |

**Constraints and indexes**:

- `UNIQUE (school_context_id, user_id)`
- `CHECK (revision > 0)`
- Index `language_tag` supports impact analysis and tests.
- No foreign key to the enabled set: a disabled preference is retained but ignored by effective-language resolution.

## Governed Read-only Models

### ProfileDefinition

Provided outside this feature and cached only as replaceable read-only metadata.

| Field | Meaning |
|---|---|
| `version` | Stable definition version returned in reads and required on updates |
| `fields` | Approved field keys, types, optionality, format/length/allowed-value/normalization rules, and cross-field rules |
| `schoolName` | Mandatory definition member; required by this specification |

No create/edit/delete API or database ownership is introduced.

### LanguageCatalogEntry

Generated in the versioned release manifest; never created by settings users.

| Field | Meaning |
|---|---|
| `language_tag` | Canonical stable BCP 47-compatible identifier |
| `display_label_key` | Localizable label resource key, not a free-form setting |
| `resource_version` / `resource_hash` | Identifies the delivered translation artifact |
| `release_approved` | True only when approved for the current release |
| `translation_complete` | True only when every required English baseline key has a non-empty translation |
| `is_english_base` | True only for canonical English entry |

English must be present. No other language is assumed by the model.

## Existing / Operational Models

### AuditEvent (existing append-only boundary)

Settings writes use the existing audit schema. Required safe content:

- actor or available caller identity, school context, action, occurred time, outcome, correlation/logical operation ID;
- target type/ID only when disclosure is permitted;
- old/new revision and safe reason/error code;
- profile changed-field keys without complete optional values;
- language enabled/default tags or personal before/after tag;
- no secrets, tokens, rendered private values, or unnecessary profile content.

Successful mutation and audit insert are one transaction. Validation/conflict/denial/failure uses a short audit-only transaction. Logical `(correlation_id, action)` uniqueness prevents retry duplication.

### TranslationGapRecord (operational, not business audit)

Structured observability event with:

- occurrence time and correlation ID;
- requested language tag and English fallback tag;
- namespace/resource key, resource version/build identifier, and safe route/surface;
- deduplication/rate-limit counters where supported;
- no interpolation values, user-entered content, tokens, or unnecessary identity.

## Derived Read Models

### SchoolProfileView

```text
state: empty | configured
definitionVersion
revision (0 for virtual empty representation)
profile: null | { schoolName, optionalValues }
```

### LanguageSettingsView

```text
catalogVersion
revision
defaultLanguageTag
enabledLanguageTags[]
catalog[]: { languageTag, displayLabel, releaseApproved, translationComplete, isEnglishBase }
```

### UserLanguageView

```text
revision (0 when no preference row)
savedPreference: null | languageTag
preferenceAvailable: boolean
effectiveLanguageTag: null | languageTag
effectiveSource: preference | schoolDefault | none
enabledOptions[]
```

## Effective-language Resolution

1. Load authenticated user, active school context, Language Configuration, and current manifest.
2. If the saved preference is currently enabled, release-approved, and complete, return it with source `preference`.
3. Otherwise, if the school default is enabled, release-approved, and complete, return it with source `schoolDefault` and retain any unavailable preference for UI feedback.
4. Otherwise return `effectiveLanguageTag: null` with source `none`, expose the explicit configuration-unavailable state, and do not rewrite stored configuration or preference.
5. A missing text resource falls back to corresponding English text through the localization runtime without changing `effectiveLanguageTag` or `effectiveSource`.
6. Never use browser detection/local storage as authority and never infer locale-specific formatting rules in this resolver.

## State Transitions

### School Profile

```text
ABSENT (revision 0)
  └─ valid authorized PUT + matching ETag + audit success → CONFIGURED (revision 1)

CONFIGURED (revision N)
  └─ valid authorized PUT + matching ETag + audit success → CONFIGURED (revision N+1)

Any invalid, denied, stale, dependency-failed, persistence-failed, or audit-failed attempt
  └─ no profile state change
```

Profile deletion and history browsing/restoration are not states in this feature.

### Language Configuration

```text
BOOTSTRAPPED { enabled: [en], default: en, revision: 1 }
  └─ valid authorized replacement + matching ETag + audit success
       → VALID CONFIGURATION (revision N+1)

Catalog/readiness change
  └─ affects next validation/effective resolution; stored configuration is not silently rewritten

Any invalid, denied, stale, dependency-failed, persistence-failed, or audit-failed attempt
  └─ prior configuration remains authoritative
```

### User Language Preference

```text
ABSENT (revision 0) → VALID CHOICE (revision 1) → CHANGED CHOICE (revision N+1)
VALID CHOICE → UNAVAILABLE BUT RETAINED when school disables/removes choice
UNAVAILABLE BUT RETAINED → VALID CHOICE only after a new valid user selection
```

No operation changes another user's preference.

## Transaction and Validation Order

For every mutation:

1. Authenticate and derive user/school context.
2. Authorize the administrative operation or enforce self-only preference ownership.
3. Load current owned row and verify `If-Match` revision.
4. Re-read current Profile Definition or Language Catalog/version as applicable.
5. Normalize and validate the entire replacement; reject unknown fields and duplicate languages.
6. Apply a conditional update/create and increment revision.
7. Insert exactly one safe append-only AuditEvent in the same transaction.
8. Commit and invalidate relevant queries/caches; on any failure, roll back the owned mutation.

Denied or rejected attempts skip the owned mutation and write one safe audit-only event.

## Migration and Recovery Implications

- Forward-only migration creates owned tables, indexes, revision checks, deferred default/English invariants, and audit logical-operation uniqueness if not already present.
- Do not seed School Profile rows; absence is the intended empty state.
- Idempotently create English-only Language Configuration for every existing school from the platform-owned school source and invoke the same initializer during future school provisioning.
- Restore verification checks one profile/config per school, non-blank School Name, English enabled, default membership, preference uniqueness, revisions/timestamps, audit immutability/correlation, and availability of referenced definition/catalog versions.
- Feature-specific backup/restore UI is not introduced; production corrections use forward remediation rather than destructive rollback.

