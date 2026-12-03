# Research: School Profile and Language

**Feature**: `002-school-profile-language` | **Date**: 2026-12-03 | **Plan**: [plan.md](./plan.md)

This research resolves the technical and integration decisions needed for SET-02 and SET-03 only. It does not authorize additional profile fields, language definitions, branding, translation workflows, locale rules, backup UI, or audit UI.

## R1. Runtime and architecture

- **Decision**: Reuse the existing Node.js 24/TypeScript modular monolith: NestJS API, React/Vite SPA, PostgreSQL/Prisma, and the established validation, audit, observability, testing, and OpenAPI conventions.
- **Rationale**: Settings mutations and audit writes require one local transaction; a new service would add distributed consistency without a current requirement.
- **Alternatives considered**: A settings microservice was rejected as unnecessary; adding settings to access administration was rejected because it mixes module ownership.

## R2. Settings module boundaries

- **Decision**: One `settings` module owns `school-profile`, `language-configuration`, and `language-preference`. It consumes narrow read-only adapters for Profile Definition and Language Catalog and existing adapters for identity, active school context, authorization, audit, persistence, and observability.
- **Rationale**: The boundary owns the SET-02/SET-03 invariants while leaving identity, policy, audit retention, field definitions, language resources, and telemetry with their proper owners.
- **Alternatives considered**: Duplicating catalog/definition data into settings was rejected because it transfers ownership; direct cross-module state access was rejected by Constitution II.

## R3. School Profile representation and validation

- **Decision**: Persist School Name as a required column and approved optional values as a JSON object tied to a `profile_definition_version`. The read-only Profile Definition provider supplies allowed keys and rules. Normalize School Name with Unicode NFKC, trim surrounding whitespace, collapse internal whitespace, and reject blank; reject unknown keys and any invalid optional value atomically.
- **Rationale**: School Name is the only approved concrete field. A constrained JSON object supports externally governed optional fields without inventing columns or adding custom-field administration.
- **Alternatives considered**: Fixed optional columns were rejected as invented scope; EAV was rejected as needless complexity; an all-JSON profile was rejected because it weakens the School Name invariant; client-only validation was rejected as non-authoritative.

## R4. Release-approved Language Catalog

- **Decision**: Use a versioned, read-only release manifest behind a `LanguageCatalog` provider. Each entry contains a canonical BCP 47-compatible tag, display label key, resource version/hash, release-approval state, translation-completeness state, and English-base marker. English is always present; arbitrary runtime language CRUD is prohibited.
- **Rationale**: The spec authorizes selection from a governed catalog, not language creation. A release manifest couples approval, resources, and objective readiness evidence.
- **Alternatives considered**: A mutable database catalog and free-form labels were rejected as unsupported language administration; assuming Urdu or any other language was rejected because Requirements.md authorizes no specific additional language.

## R5. Translation completeness, externalization, and release validation

- **Decision**: Treat the English key set across required namespaces as the baseline. A build/CI validator proves that every release-approved additional language has a non-empty value for every required key before its manifest entry is marked complete. A source-level localization test rejects introduced user-facing literals and direct date/number formatting outside the approved resource and locale-formatting boundaries. Configuration saves re-read the current manifest and accept only complete entries.
- **Rationale**: Completeness must be deterministic before enablement and testable against the clarified “all required user-facing text” rule.
- **Alternatives considered**: Runtime-only discovery was rejected because incomplete languages could be enabled; percentage thresholds and manual readiness checkboxes were rejected because they cannot prove complete coverage.

## R6. English fallback and locale boundary

- **Decision**: Configure i18next with explicit English fallback, treat empty values as missing, disable production `saveMissing`, and never show raw keys when the English baseline is valid. This feature selects text resources only; direction, date/time/number/currency/plural/collation behavior remains governed metadata consumed from the language dependency.
- **Rationale**: English fallback preserves task completion while the explicit boundary prevents unapproved localization rules from entering settings logic.
- **Alternatives considered**: No fallback, raw keys, and blocked screens were rejected by the specification; an ordered multi-language fallback chain and hard-coded RTL/PKR/locale rules were rejected as unapproved scope.

Official implementation references: [i18next fallback](https://www.i18next.com/principles/fallback), [configuration options](https://www.i18next.com/overview/configuration-options), and [namespaces](https://www.i18next.com/principles/namespaces).

## R7. Effective-language resolution

- **Decision**: Resolve the effective language in this order: a saved preference that is currently enabled/approved/complete; otherwise the current valid school default; otherwise an explicit unavailable state with no effective language. Retain a disabled preference as unavailable context but do not let it remain effective. It becomes effective again only after a new valid self-service selection. English remains the fallback for a missing text resource only and is not silently designated as the user's effective language when configuration is invalid.
- **Rationale**: This matches the clarified two-level model and the explicit invalid-preference-plus-invalid-default edge case, prevents stale browser state from overriding policy, preserves useful user context, and avoids bulk preference rewrites.
- **Alternatives considered**: Deleting disabled preferences loses required feedback; browser detection or local storage as authority breaks cross-device consistency; automatic reactivation can surprise a user after a school policy change.

## R8. Persistence model

- **Decision**: Store one `school_profiles` row per school, one `language_configurations` row plus unique `school_enabled_languages` associations per school, and one `user_language_preferences` row per school/user. Store only stable language tags, never copies of catalog resources. Initialize language configuration idempotently to enabled/default English; do not seed a School Profile.
- **Rationale**: Relational uniqueness protects school/user scope and enabled membership while profile absence remains the required empty state. English bootstrap creates valid language behavior from first use.
- **Alternatives considered**: Language arrays/JSON were rejected because relational membership invariants and impact queries are clearer in associations; lazy write-on-read was rejected as hidden mutation; seeding profile values was rejected as fabrication.

## R9. Concurrency, caching, and repeat safety

- **Decision**: Give profile, configuration, and preference a monotonically increasing revision and strong ETag. Every PUT requires `If-Match`; missing returns 428, stale returns 412, and the successful transaction increments revision. Database-backed state is authoritative; complete relevant server/UI settings-query invalidation after commit and before emitting the successful mutation response, and do not let browser language detection caches override it. A repeated already-applied representation is idempotent and logical audit operations deduplicate by correlation/action.
- **Rationale**: Conditional replacement prevents lost updates across editors and devices, and explicit invalidation makes saved state immediately observable.
- **Alternatives considered**: Last-write-wins and timestamp comparison were rejected as unsafe/ambiguous; TTL-only or local-storage authority was rejected as stale; global locks were rejected as unnecessary.

## R10. Authorization decisions

- **Decision**: Ask the existing policy for four separate administrative decisions: profile view, profile maintenance, language-settings view, and school-wide language maintenance. Exact permission codes remain catalog-owned. Personal preference requires authentication, active-school membership, and server-enforced self identity only; authenticated but context-forbidden `/me` requests return the same safe `403 FORBIDDEN` contract used for other context denial.
- **Rationale**: This is the clarified least-privilege split and prevents horizontal or cross-school access without inventing a role or permission-definition feature.
- **Alternatives considered**: One combined settings grant is overbroad; a named administrator role is not authorized by SET-02/SET-03; client-provided school/user targets enable escalation.

## R11. Transaction and audit handling

- **Decision**: Successful settings mutation and its audit insert share one PostgreSQL transaction. Audit-writer failure rolls back the mutation and emits correlated privacy-safe actionable alert evidence through the existing observability boundary; it is never represented as a persisted audit event. Validation, stale conflict, denial, and other operational failures write one safe audit-only event while the writer is available. Audit context contains actor/school/action/outcome/correlation, revisions, definition/catalog versions, safe reason codes, changed profile keys with before/after presence classifications, or language tags—not complete optional profile values. Uniqueness on logical correlation/action prevents retry duplication. Profile and preference reads consult existing audit policy and append one safe read event only when required.
- **Rationale**: This satisfies atomicity, immutable evidence, privacy minimization, and the “no false success” rule using the established audit boundary.
- **Alternatives considered**: After-commit audit risks unaudited success; an outbox or distributed audit service adds unjustified architecture; full before/after snapshots over-collect data.

## R12. Missing-translation observability

- **Decision**: On an unexpected runtime gap, render English and emit a deduplicated/rate-limited structured operational event containing time, correlation ID, requested language, namespace/resource key, resource version, safe route/surface, and fallback `en`. Exclude rendered user data, interpolation values, tokens, and unnecessary identity. Keep these events separate from business audit events.
- **Rationale**: Operators receive actionable evidence without interrupting users or polluting immutable settings history.
- **Alternatives considered**: Silent fallback hides defects; audit reuse conflates operational defects with user actions; logging interpolation payloads violates data minimization.

## R13. REST and UI contracts

- **Decision**: Reuse REST under `/api/v1`, OpenAPI 3.1, RFC 7807 Problem Details, stable error codes, correlation IDs, and whole-resource PUT. Expose profile read/replace, language configuration read/replace, and `/me` preference read/replace. UI routes are `/settings/school-profile`, `/settings/languages`, and a self-service authenticated-shell selector.
- **Rationale**: Separate resources align with separate permissions and revision boundaries; `/me` prevents arbitrary user targeting.
- **Alternatives considered**: One combined settings endpoint couples permissions/concurrency; PATCH complicates atomic whole-resource validation; `/users/{id}` preference writes create avoidable horizontal-access risk.

## R14. Testing, bootstrap, and recovery

- **Decision**: Use the established Vitest/Supertest/Testcontainers/Playwright/OpenAPI stack plus localization-manifest and source-externalization tests, concurrency/audit rollback and alert tests, manual accessibility review, usability evidence, and encrypted restore verification. A forward-only migration initializes existing and future schools to English through the platform-owned school-provisioning hook. Before release, approved operational policy evidence supplies measurable RPO/RTO, backup frequency, retention, access control, monitoring, and a restore-exercise schedule; the exercise checks tables, revisions, invariants, audit correlation, and availability of referenced provider versions. A qualified reviewer other than the author records the final compliance decision.
- **Rationale**: The constitution requires test-first, recovery, accessibility, and reproducible evidence without adding backup-and-restore product behavior.
- **Alternatives considered**: Feature-specific backup/restore UI was rejected as separate settings scope; rebuilding settings from audit was rejected as unreliable; destructive rollback after production was rejected in favor of forward remediation.

## Blocking Integration Gates

- The authorization catalog/policy owner, production adapter/configuration, and four administrative operation mappings must be recorded and verified before story implementation; tests may use fixtures only.
- The school-context owner and concrete production provisioning/migration source for idempotent English initialization must be recorded and verified before US3 implementation.
- The production Profile Definition and Language Catalog source owners, configuration, availability, safe failure behavior, and stable version retention must be recorded and verified before dependent stories.
- The deployment must retain provider artifacts referenced by stored versions for restore verification.
- The approved operational-policy owner must supply measurable recovery and backup controls before release.
- A qualified reviewer other than the author must record the final traceability, evidence, protection, documentation, compatibility, and constitution decision.

The contracts and required evidence for these integrations are resolved. Absence of any named production integration or policy evidence is a blocking failed gate rather than an assumption that implementation may bypass.

