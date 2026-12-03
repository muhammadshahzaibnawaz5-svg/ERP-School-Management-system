# Quickstart: School Profile and Language

**Feature**: `002-school-profile-language` | **Date**: 2026-12-03 | **Plan**: [plan.md](./plan.md)

This guide validates SET-02/SET-03 end to end after implementation. It assumes the existing identity, active-school, authorization, audit, observability, backup, and restore boundaries are configured.

## Prerequisites

- Node.js 24 LTS and npm 11+
- Docker Desktop / Docker Engine 29+
- A modern desktop browser and screen reader
- Existing test principals and active school context
- Production authorization adapter/configuration plus a test policy for profile view/maintenance and language-settings view/maintenance
- Production Profile Definition and Language Catalog source configuration plus test-only versioned fixtures
- Approved operational recovery policy with named owner, measurable RPO/RTO, backup frequency, retention, encryption, access control, monitoring, and restore schedule
- Encrypted backup/restore target for scheduled recovery validation
- Qualified release reviewer other than the implementation author

Do not place credentials, tokens, private profile values, translation interpolation data, or production data in source control, fixtures, ordinary logs, audit payloads, or test evidence.

## Local Setup

```powershell
npm install
docker compose up -d db
npm run i18n:validate
npm run db:migrate --workspace backend
npm run db:fixtures --workspace backend
npm run dev --workspace backend
npm run dev --workspace frontend
```

Expected local endpoints:

| Service | URL |
|---|---|
| API | `http://localhost:3000/api/v1` |
| UI | `http://localhost:5173` |
| PostgreSQL | `localhost:5432` |

Verify the fixture school begins with no School Profile and an English-only Language Configuration with revision 1.

## End-to-End Validation Scenarios

### Scenario 1: Empty and saved School Profile (SET-02)

1. Authenticate as a profile viewer and open `/settings/school-profile`.
2. Confirm the explicit empty state contains no fabricated values.
3. Authenticate as a profile maintainer, capture the revision-zero ETag, and save a valid School Name plus only optional fields permitted by the fixture definition.
4. Reopen as the viewer.

Expected: empty is distinct from failure; one profile exists; normalized School Name and approved optional values match the save; revision/ETag increases; one safe audit event exists.

### Scenario 2: Profile validation and stale conflict

1. Submit blank/normalized-blank School Name, an unknown optional key, an invalid optional value, and a stale definition version.
2. Open the same profile in two sessions and save different valid changes with the same ETag.

Expected: invalid requests return safe field errors and preserve the prior profile; one concurrent save succeeds and the other returns `412 STALE_REVISION`; no silent overwrite or partial state occurs.

### Scenario 3: Administrative authorization separation

1. Exercise each profile/configuration GET and PUT unauthenticated.
2. Exercise them using profile-view only, profile-maintenance, language-view only, and language-maintenance principals.
3. Attempt the same operations in a different school context.

Expected: the four administrative decisions remain independent; forbidden and cross-school attempts disclose no protected values/policy detail and change no state; UI visibility does not bypass API enforcement.

### Scenario 4: Language configuration invariants (SET-03)

1. Open `/settings/languages` as a language maintainer.
2. Try to disable English, set a disabled default, submit duplicate tags, enable the incomplete/unapproved fixture language, and save with stale catalog/version/ETag.
3. Enable the complete approved test language and choose one enabled default.

Expected: every invalid configuration is rejected atomically; valid configuration saves once with English still enabled, one default, a new revision/ETag, and one safe audit event.

### Scenario 5: Personal preference and effective-language resolution

1. As an ordinary authenticated user, read `/me/language-preference` and select the complete school-enabled test language using its ETag.
2. Revisit in another authenticated session/device.
3. As a language maintainer, disable that language while keeping English and a valid default.
4. Reopen the selector, then re-enable the language and observe behavior before and after a new user selection.
5. In a governed dependency test, invalidate both the saved preference and configured default without rewriting stored settings.

Expected: the valid preference persists across sessions; when disabled it remains stored but is marked unavailable and the valid school default becomes effective; re-enable does not silently reactivate it until the user selects it again; when both preference and default are invalid, the response has a null effective tag/source `none` and the UI shows configuration unavailable rather than silently selecting English; no user can target another user's preference.

### Scenario 6: Translation completeness and runtime fallback

1. Run the manifest validator with a required key missing from the additional-language fixture.
2. Confirm the language cannot be marked complete or enabled.
3. With a complete manifest, simulate an unexpected missing runtime key in an enabled language.

Expected: build/readiness validation fails for incomplete resources; runtime shows the corresponding English text, keeps the task usable, displays no raw key, and emits one deduplicated/rate-limited operational record without interpolation or profile data.

### Scenario 7: Audit atomicity and failure states

1. Simulate audit-writer failure for profile, configuration, and preference PUT.
2. Simulate Profile Definition and Language Catalog unavailability.
3. Exercise profile and personal-preference GET with existing read-audit policy set once to required and once to not required.
4. Retry after recovery using newly read state/ETags.

Expected: audit failure rolls back each mutation, returns `503 SAVE_UNAVAILABLE`, creates no false persisted audit event, and emits one correlated privacy-safe actionable alert; dependency failure is distinct from empty state and returns safe retry behavior; each audited read creates exactly one safe event and each non-audited read creates none; successful retry creates exactly one state change and audit event.

### Scenario 8: Accessibility, usability, and recovery

1. Complete profile view/edit, language configuration, and personal preference using keyboard only, screen reader, 200% text, and 320px width.
2. Verify focus, labels, required/locked/selected state, field-error association, conflict handling, confirmation, live regions, and non-color cues.
3. Run the SC-008/SC-010 representative-user timing/outcome study.
4. Verify the approved recovery policy records measurable RPO/RTO, backup frequency, retention, encryption, access control, monitoring, restore schedule, and the trigger after material storage changes.
5. Create an encrypted backup, restore in a non-production environment on the defined schedule, and run invariant checks from [data-model.md](./data-model.md).
6. Record exercise time, achieved recovery measurements, completeness/readability/consistency results, alerts, and policy-owner approval.

Expected: all journeys remain operable and understandable; at least 90% meet the spec's completion and outcome-recognition criteria; restored profile/configuration/preferences/revisions/audit evidence are complete and provider versions are available.

## Test Commands

```powershell
npm run i18n:validate
npm run test --workspace backend
npm run test:integration --workspace backend
npm run test:authorization --workspace backend
npm run test:concurrency --workspace backend
npm run test:audit --workspace backend
npm run test:localization --workspace backend
npm run test:contract --workspace backend
npm run test:recovery --workspace backend
npm run test --workspace frontend
npm run e2e --workspace frontend
npm run test:accessibility --workspace frontend
npm run test:usability --workspace frontend
```

## Required Evidence

- OpenAPI validation and request/response samples with secrets removed
- Authorization matrix across all four administrative decisions, self preference, safe 403 context denial, and cross-school denial
- Database constraint, concurrency, transaction rollback, and audit immutability results
- Conditional read-audit policy evidence and audit-writer-failure alert sample
- Localization manifest completeness, feature-source externalization report, and safe missing-key event sample
- Playwright plus manual keyboard/screen-reader evidence
- SC-008/SC-010 usability results
- Approved recovery-policy evidence, achieved RPO/RTO measurements, and encrypted scheduled restore verification with invariant results
- Named qualified reviewer-other-than-author pass/fail record covering every constitutional review area
- Traceability from each scenario to SET-02/SET-03, spec FRs/SCs, and applicable constitutional safeguards

## Related Artifacts

- [spec.md](./spec.md)
- [plan.md](./plan.md)
- [research.md](./research.md)
- [data-model.md](./data-model.md)
- [contracts/openapi.yaml](./contracts/openapi.yaml)
- [contracts/authorization-contracts.md](./contracts/authorization-contracts.md)
- [contracts/ui-contracts.md](./contracts/ui-contracts.md)

