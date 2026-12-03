---

description: "TDD implementation tasks for School Profile and Language"
---

# Tasks: School Profile and Language

**Input**: Design documents from `/specs/002-school-profile-language/`

**Prerequisites**: [plan.md](./plan.md), [spec.md](./spec.md), [research.md](./research.md), [data-model.md](./data-model.md), [contracts/](./contracts/), [quickstart.md](./quickstart.md)

**Tests**: Required. Every behavior task follows red-green-refactor: add the named test, confirm it fails for the intended reason, implement the smallest passing behavior, then refactor while the relevant suite stays green.

**Organization**: Tasks are grouped by the four approved user stories. Setup and foundational phases contain only shared prerequisites; story phases contain all story-specific tests and implementation.

## Format: `[ID] [P?] [Story] Description`

- **[P]**: Can run in parallel because it targets different files and has no dependency on another incomplete task in the same group.
- **[Story]**: Maps the task to US1, US2, US3, or US4 from [spec.md](./spec.md).
- Every task names an exact repository path and identifies SET-02, SET-03, or a named constitutional safeguard.

## Phase 1: Setup (Shared Infrastructure)

**Purpose**: Establish the planned npm-workspaces web application and deterministic test toolchain without implementing feature behavior.

- [ ] T001 Create the npm-workspaces root scripts and workspace declarations for the planned modular monolith in `package.json` and PostgreSQL service in `docker-compose.yml` for SET-02/SET-03.
- [ ] T002 Configure the NestJS 11, Prisma 6, Zod, Pino, Vitest, Supertest, Testcontainers, and OpenAPI dependencies and scripts in `backend/package.json` and `backend/tsconfig.json`.
- [ ] T003 [P] Configure the React 19, Vite 7, TanStack Query, React Hook Form, Radix UI, i18next, Vitest, and Playwright dependencies and scripts in `frontend/package.json`, `frontend/vite.config.ts`, and `frontend/tsconfig.json`.
- [ ] T004 [P] Create deterministic backend and frontend test configuration in `backend/vitest.config.ts`, `frontend/vitest.config.ts`, and `frontend/playwright.config.ts`, including separate unit, integration, authorization, concurrency, audit, localization, contract, and E2E commands.
- [ ] T005 [P] Add non-production governed fixtures with required School Name, complete English, one complete approved test language, and one incomplete/unapproved test language in `backend/prisma/fixtures/profile-definition.json`, `backend/prisma/fixtures/language-manifest.json`, and `frontend/src/i18n/resources/en/settings.json`.

**Checkpoint**: Workspace installation, test discovery, Docker PostgreSQL startup, and empty test commands succeed before foundational tests are written.

---

## Phase 2: Foundational (Blocking Prerequisites)

**Purpose**: Build shared persistence, conditional-request, identity/context, authorization, audit, definition/catalog, and module boundaries that block every user story.

**⚠️ CRITICAL**: Complete this phase before starting any user-story implementation.

### Tests First

- [ ] T006 [P] Add failing unit tests for RFC 7807 codes, correlation IDs, strong revision ETags, `If-Match` parsing, 428 missing precondition, and 412 stale revision in `backend/test/unit/common/conditional-request.spec.ts` for SET-02/SET-03 concurrency safeguards.
- [ ] T007 [P] Add failing Testcontainers migration tests for one profile/configuration per school, unique enabled tags, unique school/user preference, positive revisions, deferred English/default membership, and audit logical-operation uniqueness in `backend/test/integration/settings/settings-migration.spec.ts`.
- [ ] T008 [P] Add failing authorization-policy adapter tests for independent profile-view, profile-maintenance, language-settings-view, language-maintenance, authenticated self-preference, active-school membership, safe 403 context denial, and cross-school denial decisions in `backend/test/authorization/settings-policy-adapter.spec.ts`.
- [ ] T009 [P] Add failing audit-unit-of-work tests proving one safe event per logical attempt, conditional profile/preference read events for both existing-policy outcomes, mutation rollback plus correlated privacy-safe actionable alert evidence on audit-writer failure, append-only writes, revisions/definition-or-catalog versions/changed-key presence classifications/language-tag context, and exclusion of secrets/full optional values in `backend/test/audit/settings-audit-unit-of-work.spec.ts` and `backend/test/observability/settings-audit-failure-alert.spec.ts`.
- [ ] T010 [P] Add failing provider/startup-gate tests for immutable Profile Definition versions and read-only Language Catalog entries with canonical tag, label key, resource version/hash, release approval, completeness, English-base marker, retained referenced versions, production source configuration, safe unavailability, and rejection of fixture loaders outside tests in `backend/test/unit/settings/governed-providers.spec.ts` and `backend/test/integration/settings/settings-production-gates.spec.ts`.

### Shared Implementation

- [ ] T011 Implement the Prisma models and forward-only SQL migration in `backend/prisma/schema.prisma` and `backend/prisma/migrations/0002_school_profile_language/migration.sql`, preserving these exact constraints: SchoolProfile `school_context_id` is “Required; unique; server-derived external reference”, `school_name` is “Required; NFKC-normalized, trimmed, internal whitespace collapsed; non-blank; other limits come from current Profile Definition”, `additional_values` is “Required object, default {}; keys must be approved optional fields; values must satisfy current definition; unknown keys rejected”, definition version is exact, revision starts at 1 and increments; LanguageConfiguration has one unique school, canonical enabled default, catalog version, positive revision; SchoolEnabledLanguage has unique `(language_configuration_id, language_tag)` and server-generated actor/time; UserLanguagePreference has unique `(school_context_id, user_id)`, self-owned canonical tag, positive revision, and no foreign key to the enabled set.
- [ ] T012 Implement shared Problem Details, correlation middleware, strong ETag generation, and `If-Match` precondition handling in `backend/src/common/http/problem-details.ts`, `backend/src/common/http/conditional-request.ts`, and `backend/src/common/http/correlation.middleware.ts` until T006 passes.
- [ ] T013 Implement server-derived principal/active-school context and the production-configured four-operation authorization adapter/ports in `backend/src/identity/settings-context.port.ts` and `backend/src/settings/authorization/settings-policy.port.ts`, failing closed when mappings or production policy are absent and ensuring client school/user/role claims are never authoritative until T008 passes.
- [ ] T014 Implement the transactional append-only settings audit adapter, existing-policy read-audit decision, logical `(correlation_id, action)` deduplication, and privacy-safe audit-writer-failure alert adapter in `backend/src/audit/settings-audit-unit-of-work.ts`, `backend/src/audit/settings-audit.mapper.ts`, and `backend/src/observability/settings-audit-failure-reporter.ts` until T009 passes.
- [ ] T015 [P] Implement the production-configured versioned read-only Profile Definition provider, test-only fixture loader, retained-version lookup, unknown-key/rule boundary, and safe unavailable result in `backend/src/settings/school-profile/profile-definition.provider.ts` without adding profile-definition CRUD until T010 passes.
- [ ] T016 [P] Implement the production-configured versioned read-only Language Catalog provider, test-only fixture loader, retained-version lookup, canonical-tag handling, English-base assertion, release metadata loader, and safe unavailable result in `backend/src/settings/localization-catalog/language-catalog.provider.ts` without adding language-catalog CRUD until T010 passes.
- [ ] T017 Register the settings domain ports, production-configured providers, startup-gate verification, controllers, persistence transaction boundary, audit/read-policy/alert adapters, and identity/authorization adapters in `backend/src/settings/settings.module.ts` and `backend/src/app.module.ts`, then make T007–T010 pass without adding story behavior prematurely.

**Checkpoint**: Shared tests pass; the schema migrates; English/default constraints exist; authorization and audit boundaries are server-authoritative; governed providers are read-only.

---

## Phase 3: User Story 1 — View the Current School Profile (Priority: P1) 🎯 MVP

**Goal**: An authorized viewer sees either the complete current SET-02 School Profile or an explicit empty state, while unauthorized and dependency-failure cases disclose no protected values.

**Independent Test**: With a saved fixture and a profile-view principal, `GET /api/v1/settings/school-profile` and `/settings/school-profile` show exactly the current saved values and ETag; with no row they show an empty state; denied and unavailable-definition cases show safe, distinct outcomes.

### Tests First

- [ ] T018 [P] [US1] Add failing unit tests for SET-02 `SchoolProfileView` mapping of absent revision 0, configured revision N, approved optional values, current definition version, and dependency failure in `backend/test/unit/settings/school-profile/get-school-profile.spec.ts`.
- [ ] T019 [P] [US1] Add failing OpenAPI contract tests for `GET /settings/school-profile` 200 empty/configured representations, strong ETag, 401, 403, and 503 responses in `backend/test/contract/settings/get-school-profile.contract.spec.ts`.
- [ ] T020 [P] [US1] Add failing integration/authorization tests for profile-view allow, missing authentication, missing view grant, active-school isolation, safe denial, no profile existence/value leakage, and exactly-one-or-zero read audit event under both existing-policy outcomes in `backend/test/authorization/settings/view-school-profile.spec.ts`.
- [ ] T021 [P] [US1] Add failing React tests for loading, configured, empty-without-fabrication, forbidden, dependency/load failure, retry, focus preservation, view-only keyboard/screen-reader semantics, governed translation keys, and approved date/number formatting in `frontend/src/features/settings/school-profile/SchoolProfilePage.test.tsx`.

### Implementation

- [ ] T022 [US1] Implement the school-scoped current/empty profile read repository in `backend/src/settings/school-profile/school-profile.repository.ts`, returning no fabricated row and exposing revision 0 only as the virtual empty representation for SET-02 after T018–T021 have failed for the intended missing behavior.
- [ ] T023 [US1] Implement authorized profile read orchestration, policy-required read auditing, current Profile Definition lookup, safe dependency failure, and `SchoolProfileView` mapping in `backend/src/settings/school-profile/get-school-profile.service.ts` until T018 and T020 pass.
- [ ] T024 [US1] Implement `GET /api/v1/settings/school-profile` with profile-view authorization, RFC 7807 errors, and strong ETag in `backend/src/settings/school-profile/school-profile.controller.ts` until T019 passes.
- [ ] T025 [US1] Implement the typed profile query client and accessible view/empty/failure UI using only governed translation keys and approved locale-formatting helpers in `frontend/src/features/settings/school-profile/school-profile.api.ts`, `frontend/src/features/settings/school-profile/useSchoolProfile.ts`, and `frontend/src/features/settings/school-profile/SchoolProfilePage.tsx` until T021 passes.
- [ ] T026 [US1] Add and pass the independent SET-02 Playwright journey for configured, empty, denied, and load-failure profile views in `frontend/e2e/school-profile-view.spec.ts`.

**Checkpoint**: US1 is independently deployable as a read-only SET-02 MVP and passes unit, contract, authorization, component, and E2E tests.

---

## Phase 4: User Story 2 — Maintain the School Profile (Priority: P1)

**Goal**: A separately authorized maintainer atomically creates or replaces the SET-02 profile using required School Name and only current approved optional fields, with stale-write protection, unsaved-change safety, and transactional audit evidence.

**Independent Test**: Starting from revision 0 or N, valid whole-resource PUT saves once and reads back exactly; blank/unknown/invalid/stale/unauthorized/audit-failed attempts preserve the prior state and show corrective, accessible feedback.

### Tests First

- [ ] T027 [P] [US2] Add failing unit tests for SET-02 School Name Unicode NFKC normalization, surrounding trim, internal whitespace collapse, normalized-blank rejection, current-definition version, unknown optional-key rejection, optional value rules, cross-field rules, and atomic error aggregation in `backend/test/unit/settings/school-profile/school-profile-validator.spec.ts`.
- [ ] T028 [P] [US2] Add failing OpenAPI tests for `PUT /settings/school-profile`, required `If-Match`, revision-zero create, revision-N replace, 400 validation, 401/403, 412 stale revision, 428 precondition, 503 dependency/save failure, and returned ETag in `backend/test/contract/settings/replace-school-profile.contract.spec.ts`.
- [ ] T029 [P] [US2] Add failing PostgreSQL integration/concurrency tests for unique school row, conditional revision increment, parallel same-ETag winner, stale definition, repeated logical request idempotence, and no partial `additional_values` in `backend/test/integration/settings/replace-school-profile.spec.ts`.
- [ ] T030 [P] [US2] Add failing authorization tests proving profile maintenance is distinct from view/language grants, re-evaluated before commit, school-scoped, and safe on policy changes in `backend/test/authorization/settings/maintain-school-profile.spec.ts`.
- [ ] T031 [P] [US2] Add failing audit tests for success, validation rejection, stale conflict, denial, persistence failure, audit-writer rollback/alert, and sufficient minimized context containing old/new revisions, definition versions, changed keys, and before/after presence classifications but no full optional values in `backend/test/audit/school-profile-audit.spec.ts`.
- [ ] T032 [P] [US2] Add failing React form tests for required School Name, definition-driven optional controls, retained invalid input, first-error focus, unsaved-discard confirmation, 412 reload/reconcile, forbidden/dependency/save failure, success live region, 320px/200% text, no color-only meaning, governed translation keys, and approved date/number formatting in `frontend/src/features/settings/school-profile/SchoolProfileForm.test.tsx`.

### Implementation

- [ ] T033 [P] [US2] Implement the authoritative profile normalizer and definition-driven Zod/domain validation in `backend/src/settings/school-profile/school-profile.validator.ts` until T027 passes without defining any optional field in feature code.
- [ ] T034 [US2] Implement conditional create/replace with `WHERE revision = expected`, one school row, revision increment, atomic audit insert, rollback, and post-commit invalidation in `backend/src/settings/school-profile/replace-school-profile.repository.ts` until T029 and T031 pass.
- [ ] T035 [US2] Implement authorization/definition/revision re-evaluation and whole-resource command orchestration in `backend/src/settings/school-profile/replace-school-profile.service.ts`, then add PUT handling to `backend/src/settings/school-profile/school-profile.controller.ts` until T028 and T030 pass.
- [ ] T036 [US2] Implement the ETag-aware mutation client, definition-driven form, unsaved-change guard, field error mapping, conflict reconciliation, and accessible status feedback using only governed translation keys and approved locale-formatting helpers in `frontend/src/features/settings/school-profile/replace-school-profile.api.ts`, `frontend/src/features/settings/school-profile/SchoolProfileForm.tsx`, and `frontend/src/features/settings/school-profile/SchoolProfilePage.tsx` until T032 passes.
- [ ] T037 [US2] Add and pass the independent SET-02 Playwright journey for create/update, invalid input, unsaved discard, stale conflict, denied change, and audit/save rollback in `frontend/e2e/school-profile-maintenance.spec.ts`.

**Checkpoint**: US2 independently proves full SET-02 view-and-maintain behavior with no unsupported fields, lost updates, partial saves, or unaudited success.

---

## Phase 5: User Story 3 — Configure Language Availability and Default (Priority: P1)

**Goal**: A separately authorized language maintainer keeps English enabled and atomically selects only release-approved, translation-complete SET-03 languages with exactly one enabled school default.

**Independent Test**: From the English-only bootstrap, valid configuration saves and reads back; English removal, duplicate/unapproved/incomplete entries, invalid default, stale catalog/revision, denial, and audit failure leave the prior configuration active.

### Tests First

- [ ] T038 [P] [US3] Add failing localization-build tests that compare every required English namespace/key with each release-approved language, reject missing/empty values, generate deterministic approval/completeness/resource hashes, and reject introduced user-facing literals or direct date/number formatting in all feature UI paths outside governed translation/locale helpers in `backend/test/localization/language-manifest-completeness.spec.ts` and `frontend/test/localization/settings-feature-externalization.spec.ts` for SET-03 and Constitution X.
- [ ] T039 [P] [US3] Add failing unit tests for canonical distinct tags, mandatory enabled `en`, exactly one default, default-in-enabled, current catalog version, release approval, completeness, and whole-request rejection in `backend/test/unit/settings/language-configuration/language-configuration-validator.spec.ts`.
- [ ] T040 [P] [US3] Add failing OpenAPI tests for language-configuration GET/PUT, catalog readiness representation, ETag/If-Match, 400 invalid configuration, 401/403, 412, 428, and 503 outcomes in `backend/test/contract/settings/language-configuration.contract.spec.ts`.
- [ ] T041 [P] [US3] Add failing Testcontainers tests for idempotent English-only provisioning, unique enabled associations, deferred English/default membership, conditional replacement, parallel same-ETag conflict, catalog-version change, and retained prior state in `backend/test/integration/settings/language-configuration-persistence.spec.ts`.
- [ ] T042 [P] [US3] Add failing authorization tests proving language-settings view and maintenance are separate from each other and from profile permissions, re-evaluated at commit, and active-school scoped in `backend/test/authorization/settings/language-configuration-authorization.spec.ts`.
- [ ] T043 [P] [US3] Add failing audit tests for configuration success, invalid readiness/default/English attempts, stale conflict, denial, persistence failure, logical retry deduplication, and audit-writer rollback/alert using catalog versions and language tags rather than resource content in `backend/test/audit/language-configuration-audit.spec.ts`.
- [ ] T044 [P] [US3] Add failing React tests for locked English, approval/completeness text, enabled choices, one enabled default, no add/translation/locale controls, loading/forbidden/dependency/conflict/save states, keyboard/screen-reader semantics, 320px/200% text, governed translation keys, and approved date/number formatting in `frontend/src/features/settings/languages/LanguageSettingsPage.test.tsx`.

### Implementation

- [ ] T045 [P] [US3] Implement the English-baseline manifest validator, deterministic generated manifest output, and feature-source externalization rule in `backend/src/settings/localization-catalog/validate-language-manifest.ts`, `frontend/src/i18n/generated-language-manifest.ts`, and `frontend/eslint.config.js` until T038 passes.
- [ ] T046 [P] [US3] Implement SET-03 configuration validation against the current catalog in `backend/src/settings/language-configuration/language-configuration.validator.ts` until T039 passes, without inferring any additional language or locale rule.
- [ ] T047 [US3] Implement English-only school initialization and conditional configuration/enabled-association replacement with deferred invariants, revision increment, transactional audit, rollback, and cache invalidation in `backend/src/settings/language-configuration/language-configuration.repository.ts` and `backend/src/settings/language-configuration/initialize-language-configuration.ts` until T041 and T043 pass.
- [ ] T048 [US3] Implement school-wide language read/replace orchestration with view/maintenance authorization, catalog-version/readiness revalidation, RFC 7807 mapping, and ETags in `backend/src/settings/language-configuration/language-configuration.service.ts` and `backend/src/settings/language-configuration/language-configuration.controller.ts` until T040 and T042 pass.
- [ ] T049 [US3] Implement the typed language-configuration client and accessible settings screen using only governed translation keys and approved locale-formatting helpers in `frontend/src/features/settings/languages/language-configuration.api.ts`, `frontend/src/features/settings/languages/useLanguageConfiguration.ts`, and `frontend/src/features/settings/languages/LanguageSettingsPage.tsx` until T044 passes.
- [ ] T050 [US3] Wire idempotent English initialization into the concrete production platform-owned existing/future school provisioning boundary in `backend/src/settings/language-configuration/school-language-provisioning.adapter.ts`; fail the gate when its owner/source/configuration is absent, cover existing-school migration and future-school provisioning, and record ownership/configuration/evidence in `docs/runbooks/settings-configuration.md`.
- [ ] T051 [US3] Add and pass the independent SET-03 Playwright journey for valid configuration, locked English, incomplete/unapproved rejection, invalid default, stale conflict, denied change, dependency failure, and audit rollback in `frontend/e2e/language-configuration.spec.ts`.

**Checkpoint**: US3 independently delivers safe school-wide SET-03 configuration while English remains enabled and incomplete/unapproved languages never become effective.

---

## Phase 6: User Story 4 — Select and Reuse a Language (Priority: P2)

**Goal**: Every authenticated user can revision-safely save only their own enabled SET-03 language preference; effective resolution uses a valid preference, then a valid school default, then an explicit unavailable state without silently designating another language.

**Independent Test**: A user selects an enabled language and receives it across sessions; disabling it retains but marks it unavailable and uses the school default; re-enabling does not reactivate without a new selection; cross-user/cross-school writes fail; unexpected missing text renders English and records no private data.

### Tests First

- [ ] T052 [P] [US4] Add failing unit tests for effective-language order `preference → schoolDefault → none`, nullable effective tag and explicit configuration-unavailable state when both are invalid, enabled/approved/complete checks, retained unavailable preference, no automatic reactivation, separation from missing-text English fallback, and no browser/local-storage authority in `backend/test/unit/settings/language-preference/effective-language-resolver.spec.ts`.
- [ ] T053 [P] [US4] Add failing persistence/concurrency tests for unique `(school_context_id, user_id)`, revision-zero create, revision increment, strong ETag, parallel same-ETag winner, retained disabled tag without enabled-set foreign key, and audit rollback in `backend/test/integration/settings/user-language-preference.spec.ts`.
- [ ] T054 [P] [US4] Add failing OpenAPI tests for `/me/language-preference` GET/PUT representations, enabled options, unavailable saved preference, nullable effective tag with source `none`, effective source, 400/401/403/409/412/428/503 responses, and absence of arbitrary user/school targets in `backend/test/contract/settings/user-language-preference.contract.spec.ts`.
- [ ] T055 [P] [US4] Add failing authorization tests for authenticated self-service, another-user denial, active-school membership, safe 403 context denial, cross-school denial, ignored client identity claims, no implied administrative settings permission, and exactly-one-or-zero GET read audit event under both existing-policy outcomes in `backend/test/authorization/settings/user-language-preference-authorization.spec.ts`.
- [ ] T056 [P] [US4] Add failing localization tests proving an unexpected missing enabled-language key returns corresponding English text, never raw keys, keeps the task usable, and emits a deduplicated/rate-limited record containing only time, correlation, language, namespace/key, resource/build, safe surface, and fallback `en` in `backend/test/localization/english-fallback-observability.spec.ts`.
- [ ] T057 [P] [US4] Add failing audit tests for preference success, unavailable choice, stale conflict, denial, persistence failure, logical retry deduplication, audit-writer rollback/alert, and sufficient minimized before/after tags with catalog versions but no private payload in `backend/test/audit/user-language-preference-audit.spec.ts`.
- [ ] T058 [P] [US4] Add failing React tests for enabled-only options, effective/saved/default distinction, explicit no-effective-language state, unavailable preference feedback, self-only ETag save, stale/dependency/save states, English missing-text fallback without effective-language mutation, focus/live-region behavior, keyboard/screen-reader semantics, governed translation keys, and approved date/number formatting in `frontend/src/features/preferences/language/LanguageSelector.test.tsx`.

### Implementation

- [ ] T059 [P] [US4] Implement revisioned self-preference read/conditional replace persistence while retaining disabled values and enforcing `user_id == principal` in `backend/src/settings/language-preference/user-language-preference.repository.ts` until T053 passes.
- [ ] T060 [US4] Implement `preference → schoolDefault → none` effective-language resolution with nullable effective tag, self-service authorization, current catalog/enabled validation, policy-required read auditing, transactional mutation audit, post-commit invalidation, and safe Problem Details in `backend/src/settings/language-preference/effective-language-resolver.ts` and `backend/src/settings/language-preference/language-preference.service.ts` until T052, T055, and T057 pass.
- [ ] T061 [US4] Implement `/api/v1/me/language-preference` GET/PUT with strong ETags and no client target identifiers in `backend/src/settings/language-preference/language-preference.controller.ts` until T054 passes.
- [ ] T062 [P] [US4] Implement explicit i18next English fallback, disabled production `saveMissing`, server-resolved language application, and privacy-safe deduplicated/rate-limited gap reporting in `frontend/src/i18n/runtime.ts` and `backend/src/observability/translation-gap-reporter.ts` until T056 passes.
- [ ] T063 [US4] Implement the typed `/me` client, successful-response query invalidation, authenticated-shell selector, unavailable-preference and no-effective-language states, and accessible status feedback using only governed translation keys and approved locale-formatting helpers in `frontend/src/features/preferences/language/language-preference.api.ts`, `frontend/src/features/preferences/language/useLanguagePreference.ts`, and `frontend/src/features/preferences/language/LanguageSelector.tsx` until T058 passes.
- [ ] T064 [US4] Add and pass the independent SET-03 Playwright journey for persistence across sessions, disabled/default fallback, explicit no-effective-language state when preference and default are invalid, no silent reactivation, stale self-save, safe 403 cross-context denial, conditional read auditing, and runtime missing-text English fallback with one safe operational record and no effective-language mutation in `frontend/e2e/personal-language-preference.spec.ts`.

**Checkpoint**: US4 independently completes user-specific SET-03 behavior and missing-translation fallback without granting administrative rights or leaking private data.

---

## Phase 7: Polish, Recovery, Documentation, and Release Gates

**Purpose**: Prove cross-story compatibility, constitutional quality gates, measurable outcomes, and reproducible release evidence without adding product scope.

- [ ] T065 [P] Add a contract-to-requirement traceability test that maps every OpenAPI operation and stable error to SET-02/SET-03, spec FRs, story scenarios, and tests in `backend/test/contract/settings/settings-traceability.spec.ts`.
- [ ] T066 [P] Record the approved operational-policy owner and measurable RPO/RTO, backup frequency, retention, encryption, access control, monitoring/alerting, restore schedule, and after-material-storage-change trigger in `docs/verification/school-profile-language-recovery.md`; add policy validation plus scheduled encrypted backup/restore verification for one profile/configuration per school, non-blank School Name, English/default membership, enabled uniqueness, preference uniqueness/retention, revisions/timestamps, audit correlation/immutability, and referenced definition/catalog versions in `backend/test/recovery/school-profile-language-restore.spec.ts`.
- [ ] T067 [P] Add performance tests for p95 ≤300 ms settings mutations including audit, p95 ≤500 ms reads, 50 concurrent authorized administrators, and proof that post-commit settings-query invalidation completes before a successful mutation response in `backend/test/performance/settings-performance.spec.ts`, documenting that these are delivery-quality targets rather than new SET-02/SET-03 scope.
- [ ] T068 [P] Add security/privacy regression tests for client-supplied school/user/role claims, protected-detail leakage, secret/private audit content, translation interpolation leakage, dependency failures, and direct unsupported route attempts in `backend/test/authorization/settings-security-regression.spec.ts`.
- [ ] T069 Write module ownership, inputs/outputs, permission model, read-audit policy integration, audit-writer failure alerting, production authorization/Profile Definition/Language Catalog/provisioning owners and configuration, startup failure behavior, version retention, migration/provisioning, and operational assumptions in `docs/school-profile-language.md` and `docs/runbooks/settings-configuration.md`; no unresolved production integration may remain marked as an assumption.
- [ ] T070 [P] Write missing-translation triage, deduplication/rate limiting, safe event fields, resource-version diagnosis, and remediation steps in `docs/runbooks/missing-translations.md`.
- [ ] T071 Execute keyboard, screen-reader, 320px/200%-text, reduced-motion, SC-008 timing, and SC-010 outcome-recognition studies for all four journeys and record reproducible evidence in `docs/verification/school-profile-language-accessibility-usability.md`.
- [ ] T072 Run every command and scenario in `specs/002-school-profile-language/quickstart.md`, record red-green-refactor history, contract/localization/authorization/audit/concurrency/recovery/performance results and zero unresolved high-severity findings in `docs/verification/school-profile-language-release.md`, then obtain a recorded pass/fail review from a named qualified reviewer other than the author covering traceability, acceptance evidence, code quality, documentation, compatibility, data protection, and constitution compliance; any failed gate blocks completion unless a governance-approved exception is linked.

**Checkpoint**: The complete feature has reproducible SET-02/SET-03 evidence, all required tests pass, documentation is current, recovery is proven, and no unsupported behavior is present.

---

## Dependencies & Execution Order

### Phase Dependencies

```text
Phase 1 Setup
  └─> Phase 2 Foundation (blocks all stories)
        ├─> Phase 3 US1 View Profile (SET-02 MVP)
        │     └─> Phase 4 US2 Maintain Profile
        └─> Phase 5 US3 Configure Languages
              └─> Phase 6 US4 Personal Language

Phase 7 Polish requires every story selected for release.
```

- **US1** has no story dependency after Foundation and can use a saved test fixture for its configured-state test.
- **US2** depends on the US1 read contract/controller/UI because maintenance must read and refresh the current profile.
- **US3** has no dependency on US1/US2 after Foundation and may proceed in parallel with the profile stream.
- **US4** depends on US3's Language Configuration, enabled set, catalog readiness, and English initialization.
- Profile and language streams can run concurrently after Foundation; shared-file edits named in tasks must still be serialized.

### Within Each Story

1. Write all story tests and observe each fail for the intended missing behavior.
2. Implement models/validators/repositories before services and controllers.
3. Implement API contracts before UI integration.
4. Make unit/contract/integration/authorization/audit/component tests pass.
5. Run the independent E2E test and refactor only while all story tests stay green.

### Parallel Opportunities

- T003–T005 target separate frontend/config/fixture files and can run in parallel after T001/T002 decisions are stable.
- T006–T010 are independent failing-test files and can be written in parallel.
- T015 and T016 implement separate read-only providers in parallel after their tests exist.
- US1 test tasks T018–T021 can be written in parallel after Foundation; begin T022 only after those tests have failed for the intended missing behavior.
- US2 test tasks T027–T032 can proceed in parallel; T033 is independent of the repository task until service integration.
- US3 test tasks T038–T044 and implementation tasks T045/T046 target separate files and can proceed in parallel.
- US4 test tasks T052–T058 and implementation tasks T059/T062 target separate persistence/runtime boundaries and can proceed in parallel.
- T065–T068 and T070 are independent release-gate files and can run in parallel after story completion.

## Parallel Execution Examples

### User Story 1

```text
In parallel: T018 unit read tests; T019 GET contract tests; T020 authorization tests; T021 UI state tests.
Then: T022 read repository → T023 service → T024 controller → T025 UI integration → T026 E2E.
```

### User Story 2

```text
In parallel: T027 validator tests; T028 PUT contract tests; T029 persistence/concurrency tests; T030 authorization tests; T031 audit tests; T032 form tests.
Then: T033 validator + T034 repository → T035 service/controller → T036 form integration → T037 E2E.
```

### User Story 3

```text
In parallel: T038 manifest tests; T039 invariant tests; T040 contract tests; T041 persistence tests; T042 authorization tests; T043 audit tests; T044 UI tests.
Then: T045 manifest + T046 validator → T047 persistence/provisioning → T048 service/controller → T049 UI → T050 platform hook → T051 E2E.
```

### User Story 4

```text
In parallel: T052 resolver tests; T053 persistence tests; T054 contract tests; T055 authorization tests; T056 fallback tests; T057 audit tests; T058 UI tests.
Then: T059 repository + T062 runtime boundary → T060 resolver/service → T061 controller → T063 UI → T064 E2E.
```

## Implementation Strategy

### MVP First: US1 Read-only School Profile

1. Complete Setup and Foundation.
2. Complete US1 with empty/configured/denied/failure states.
3. Stop and validate T018–T026 independently.
4. Demonstrate a safe read-only SET-02 slice before mutation work.

### Incremental Delivery

1. **US1**: View current/empty profile.
2. **US2**: Add validated, authorized, revision-safe profile maintenance.
3. **US3**: Add English-safe school-wide language configuration in parallel with the profile stream when capacity permits.
4. **US4**: Add self-service preference and runtime fallback after US3.
5. Complete Phase 7 only after every story selected for release passes independently.

### Traceability Summary

| Source | Stories | Primary task ranges |
|---|---|---|
| SET-02 School Profile | US1, US2 | T018–T037 |
| SET-03 language | US3, US4 | T038–T064 |
| Constitution III–V authorization/privacy | All | T008, T012–T014, T020, T030, T042, T055, T068 |
| Constitution VI–IX audit/validation/recovery | All | T007, T009–T017, T020, T029, T031, T039–T043, T053, T055–T057, T066–T069, T072 |
| Constitution X accessibility/localization | All | T021, T025, T032, T036, T038, T044–T045, T049, T056, T058, T062–T064, T071 |

## Notes

- `[P]` means different files and no dependency on another incomplete task in that group; it does not waive review or shared-schema coordination.
- Every story-phase task has a `[USn]` label and every checklist item includes an exact path.
- Tests must be committed or otherwise evidenced failing for the intended reason before implementation begins.
- Use only de-identified fixtures and never log secrets, interpolation values, or unnecessary profile data.
- Stop at any checkpoint to validate that story independently.
- Do not add profile fields, languages, branding, translation authoring, locale controls, audit UI, backup UI, or adjacent settings not authorized by SET-02/SET-03.

