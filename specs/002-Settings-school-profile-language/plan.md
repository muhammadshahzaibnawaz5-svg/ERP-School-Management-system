# Implementation Plan: School Profile and Language

**Branch**: `002-school-profile-language` | **Date**: 2026-12-03 | **Spec**: [spec.md](./spec.md)

**Input**: Feature specification from `/specs/002-school-profile-language/spec.md`

**Scope gate**: This plan implements only SET-02 (School Profile) and SET-03 (language) from `Requirements.md`, as clarified in the approved specification. It does not plan branding, logos, concrete optional profile fields, arbitrary languages, translation production or editing, locale rules, public profiles, imports/exports, backup UI, audit UI, or settings outside these two requirements. Broader content in `modules.md` is not product authority.

## Summary

Extend the existing TypeScript modular-monolith architecture with a settings module that owns one current School Profile and one school-wide Language Configuration per active school context, plus a self-service User Language Preference. School Name is the only fixed required profile field; optional values are accepted only from a versioned read-only Profile Definition. English is always enabled. Additional languages come only from a versioned read-only release catalog and can be enabled only when release-approved and complete for all required text. Every administrative read and mutation is server-authorized, every mutation is revision-protected, validated, atomic with its append-only audit event, accessible in the UI, and safe on failure. Runtime translation gaps fall back to English and emit privacy-safe operational evidence.

## Technical Context

**Language/Version**: TypeScript 5.x on Node.js 24 LTS; React 19 with TypeScript 5.x for the web UI.

**Primary Dependencies**: Existing project conventions: NestJS 11, Prisma 6, PostgreSQL 16, Zod, `jose`, Pino, React 19, Vite 7, TanStack Query, React Hook Form, Radix UI primitives, i18next, Vitest, Supertest, Testcontainers, Playwright, and OpenAPI 3.1 validation.

**Storage**: PostgreSQL 16. Owned tables store one school profile, one school language configuration with enabled-language associations, and one preference per school/user. The existing append-only audit table is reused. Profile definitions and the supported-language catalog are versioned read-only providers, not feature-owned tables.

**Identity and authorization**: Consume the existing authenticated principal, active school context, and authorization policy. The policy must independently decide profile view, profile maintenance, language-settings view, and school-wide language maintenance. Any authenticated user may read/change only their own language preference. Exact roles and permission records remain owned by the existing access-control boundary.

**Localization**: i18next uses English as explicit missing-text fallback. A generated, versioned release manifest exposes canonical language tags, approval, resource version, and completeness. CI compares each approved language with the required English key set and a source-level localization test rejects introduced user-facing literals or direct locale formatting outside the approved boundaries. Runtime missing keys never display raw keys when English exists; they render English and emit a deduplicated, rate-limited structured event. Missing text does not change the configured effective language.

**Validation**: Zod and domain validators enforce School Name normalization/non-blank rules, optional profile fields from the current Profile Definition, language approval/completeness, English membership, exactly one enabled default, and self-only preference selection. PostgreSQL constraints enforce row uniqueness, revision bounds, enabled-language uniqueness, and current configuration membership invariants.

**Concurrency and atomicity**: Profile, language configuration, and preference resources expose strong ETags derived from monotonically increasing revisions. PUT requires `If-Match`; missing preconditions return 428 and stale revisions return 412. Successful mutations and their audit event commit in one transaction. Validation, conflict, denial, and operational failures create one safe audit-only event where required. An audit-writer failure rolls back the mutation and emits correlated privacy-safe alert evidence through the existing observability boundary rather than claiming that an audit event was persisted.

**Testing**: Vitest for unit/domain validation; Supertest and Testcontainers PostgreSQL for integration, authorization, concurrency, rollback, audit, read-audit policy, and recovery tests; OpenAPI contract validation; Playwright plus manual keyboard/screen-reader review for end-to-end flows; build-time localization completeness and source-externalization checks; representative-user usability evidence for SC-008/SC-010.

**Target Platform**: Linux-hosted REST API and browser SPA, developed locally with Docker-backed PostgreSQL.

**Project Type**: Web application (REST API + SPA) in the existing npm-workspaces modular monolith.

**Performance Goals**: Reuse project delivery targets: p95 at or below 300 ms for a single settings mutation including audit and p95 at or below 500 ms for settings reads. A successful mutation response is emitted only after post-commit settings-query invalidation has completed, making the saved state observable on the next read. These are operational quality targets, not new product scope.

**Constraints**: Deny by default; derive school/user identity server-side; never fabricate profile data; never enable English removal or an incomplete/unapproved language; no partial or unaudited save; no silent stale overwrite; no user-entered values in translation-gap telemetry; no browser/local-storage language state as the authority.

**Scale/Scope**: One profile and one language configuration per active school context, one preference per user per school, a small release-governed language catalog, and the existing target of 50 concurrent authorized administrators. No bulk settings operations are planned.

## Constitution Check

*GATE: All principles pass before research and remain passing after Phase 1 design.*

| Principle | Pre-design result | Evidence / gate |
|---|---|---|
| I. Requirements authority and traceability | PASS | Product behavior maps only to SET-02/SET-03 and clarified spec requirements; `modules.md` cannot broaden scope. |
| II. Module ownership and separation | PASS | `settings` owns profile/configuration/preference invariants; identity, authorization, audit, profile definition, catalog, and observability remain adapters with explicit boundaries. |
| III. Least-privilege access control | PASS | Four administrative operations are independently authorized; personal preference is authenticated self-service only. |
| IV. Authentication and authorization enforcement | PASS | Principal, school context, authorization, target state, definition/catalog version, and revision are re-evaluated at execution time. |
| V. Privacy and secure data handling | PASS | Responses, logs, audits, and translation-gap records minimize data; client-supplied school/user identity is ignored. |
| VI. Immutable auditability | PASS | Each mutation and required audit evidence share one transaction; failed/denied attempts receive safe append-only evidence while audit-writer failure rolls back and alerts; conditional read auditing consumes existing policy; audit management is out of scope. |
| VII. Validation and duplicate prevention | PASS | Server validation, relational uniqueness, conditional updates, version checks, and concurrency tests prevent invalid or duplicate state. |
| VIII. Test-first verification | PASS | Unit, integration, authorization, concurrency, contract, E2E, localization, usability, accessibility, and recovery evidence are defined before implementation. |
| IX. Reliability, recovery, and observability | PASS | Atomic saves, safe failures, structured correlation and alerts, approved measurable backup/recovery policy evidence, encrypted backups, and scheduled restore verification are release gates. |
| X. Accessible, localizable interfaces | PASS | Keyboard/focus/screen-reader/responsive criteria, governed locale formatting, resource completeness, and source-externalization checks cover every affected interface. |

### Planning Gates

- Before any story implementation, the authorization-policy owner and production adapter/configuration must be recorded and must provide the four administrative decisions; fixtures are test-only and startup verification fails closed when the production boundary is absent.
- Before US3 implementation, the school-context owner and concrete production provisioning hook/source must be recorded and verified for idempotent English language-configuration initialization.
- Before US1/US2/US3 implementation, the production Profile Definition and Language Catalog source owners, configuration, version retention, availability, and safe failure behavior must be recorded and verified; fixture loaders are forbidden outside tests.
- The English resource baseline must pass completeness validation before any additional language can be marked complete.
- Before release, an approved operational policy must supply measurable recovery objectives, backup frequency, retention, access control, monitoring, and restore schedule, and a qualified reviewer other than the author must record a pass/fail constitution review.
- No unresolved planning unknown remains after [research.md](./research.md); any missing production integration or operational-policy evidence is a blocking failed gate, not an implementation assumption.

## Project Structure

### Documentation (this feature)

```text
specs/002-school-profile-language/
├── plan.md
├── research.md
├── data-model.md
├── quickstart.md
├── contracts/
│   ├── README.md
│   ├── openapi.yaml
│   ├── authorization-contracts.md
│   └── ui-contracts.md
└── tasks.md                         # generated later by speckit-tasks
```

### Source Code (repository root)

```text
package.json
docker-compose.yml
backend/
├── package.json
├── prisma/
│   ├── schema.prisma
│   ├── migrations/0002_school_profile_language/migration.sql
│   └── fixtures/
│       ├── profile-definition.json       # governed test/development provider fixture
│       └── language-manifest.json        # generated test/development release fixture
├── src/
│   ├── common/
│   ├── identity/                         # existing principal and active-school adapter
│   ├── settings/
│   │   ├── school-profile/
│   │   ├── language-configuration/
│   │   ├── language-preference/
│   │   ├── localization-catalog/
│   │   ├── localization-runtime/
│   │   └── settings.module.ts
│   ├── audit/                            # existing append-only writer adapter
│   ├── observability/                    # structured translation-gap boundary
│   └── persistence/
└── test/
    ├── unit/
    ├── integration/
    ├── authorization/
    ├── concurrency/
    ├── audit/
    ├── localization/
    ├── recovery/
    └── contract/
frontend/
├── package.json
├── src/
│   ├── app/
│   ├── features/settings/
│   │   ├── school-profile/
│   │   └── languages/
│   ├── features/preferences/language/
│   ├── components/
│   ├── lib/
│   └── i18n/
│       ├── resources/
│       ├── generated-language-manifest.ts
│       └── runtime.ts
└── e2e/
docs/
├── school-profile-language.md
├── runbooks/settings-configuration.md
├── runbooks/missing-translations.md
└── verification/school-profile-language-release.md
```

**Structure Decision**: Continue the existing web modular monolith. The `settings` module owns only SET-02/SET-03 state and invariants. The read-only Profile Definition and Language Catalog providers supply governed metadata; identity supplies principal and school context; authorization supplies decisions; audit supplies immutable evidence; observability receives non-business translation-gap records. This keeps mutation/audit transactions local and avoids a new service or unsupported administration surface.

## Module and Interface Ownership

| Boundary | Owns | Does not own |
|---|---|---|
| School Profile | Current profile state, required School Name, definition-version validation, revision conflicts | Optional-field definitions, branding, public profile, history UI |
| Language Configuration | Enabled set, default, English invariant, catalog/readiness validation, revision conflicts | Language creation, translations, locale rules |
| Language Preference | Authenticated user's saved choice and revision | Other users' preferences, enabled catalog, school default |
| Localization Catalog/Runtime | Read-only manifest, effective-language resolution, explicit unavailable state, missing-text English fallback | Translation authoring/approval workflow, arbitrary runtime catalog CRUD |
| Identity/Authorization adapters | Principal, school context, four administrative decisions | Settings data and validation |
| Audit adapter | Append-only business mutation evidence and policy-required profile/preference read evidence | Audit UI, retention configuration, translation-gap telemetry |
| Observability adapter | Privacy-safe missing-translation events, audit-writer-failure alerts, and correlation | Business settings history |

## Validation and Test Strategy

| Area | What is proved | Level |
|---|---|---|
| Profile definition and validation | School Name normalization/non-blank; unknown keys and invalid optional values rejected; current definition version required | Unit, contract, integration |
| Language readiness | English cannot be disabled; default belongs to enabled set; only approved/complete catalog entries enabled; catalog changes revalidated | Unit, build/CI, integration |
| Preference resolution | Valid preference → valid school default → explicit unavailable state; disabled preference retained but ineffective; no language is silently made effective; self-only updates | Unit, authorization, contract, E2E |
| Authorization | Four independent administrative decisions, self-only preference, cross-school denial, no protected-detail leakage | Authorization matrix and integration |
| Concurrency | Required ETag, 428 missing precondition, 412 stale revision, parallel update winner, no silent overwrite | Contract, integration, concurrency |
| Atomicity and audit | Mutation plus audit commits once or rolls back; rejected/denied attempts have one safe event; audit-writer failure rolls back and alerts; read events follow existing policy exactly; logical retries deduplicate | Integration, audit, authorization, observability, rollback |
| Missing translation | English text shown, task remains usable, one safe rate-limited operational record, no private interpolation data | Localization unit/integration and E2E |
| UI states | Loading, empty, validation, forbidden, dependency failure, conflict, failed save, success, unavailable preference | Component and Playwright |
| Accessibility/usability | Keyboard, focus, names, error association, live regions, 320px/200% text, screen reader, outcome recognition | Automated checks, Playwright, manual review, usability evidence |
| Recovery | Approved policy identifies measurable RPO/RTO, frequency, retention, access control, monitoring, and restore schedule; encrypted scheduled restore preserves owned tables, revisions, invariants, audit correlation, and deployed provider versions | Policy verification, operational integration, recorded restore exercise |

## Post-Design Constitution Re-check

All ten principles remain **PASS** after data modeling and contract design:

- Contracts expose no unsupported field, language, role, branding, translation, locale, backup, or audit-management operation.
- Owned tables have one accountable module and no direct dependency on mutable catalog/profile-definition state.
- Conditional updates, server-derived context, transactional audit, safe errors, and restore checks preserve security and historical integrity.
- The quickstart and contracts provide reproducible acceptance evidence for each clarified behavior and applicable constitutional safeguard.

## Complexity Tracking

No constitution violation requires justification. A modular settings feature, three owned settings tables plus one enabled-language association, two read-only providers, and existing shared adapters are the smallest design that satisfies SET-02/SET-03 and the approved safeguards.

