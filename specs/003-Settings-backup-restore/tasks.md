---
description: "Dependency-ordered TDD task list for Backup and Restore (SET-01)"
---

# Tasks: Backup and Restore

**Input**: Design documents from `/specs/003-Settings-backup-restore/`

**Prerequisites**: [plan.md](./plan.md), [spec.md](./spec.md), [research.md](./research.md), [data-model.md](./data-model.md), [quickstart.md](./quickstart.md), [contracts/](./contracts/)

**Tests**: Required. The user requested TDD tasks with explicit coverage for authorization, backup creation, integrity verification, restoration, interruption, invalid backup handling, audit history, and recovery validation; Constitution VIII also mandates test-first verification. Every test task must be written and observed failing for the intended reason before its implementation tasks begin.

**Organization**: Tasks are grouped by user story so each story is independently implementable and testable.

## Scope Correction — SET-02 Is Not This Feature

The original task request asked to map all work to **SET-02**. In `Requirements.md`, **SET-02 is "School Profile"** and belongs to feature `002-Settings-school-profile-language`; the Backup and Restore feature is **SET-01 "Backups & restore"**, reinforced by `modules.md` §9.5.C FR-56 ("Create backups and restore them through controlled procedures"). Tracing these tasks to SET-02 would claim School Profile scope and directly violate Constitution I (requirements authority), the spec's "Scope Authority" section, and SC-010. All tasks therefore trace to **SET-01 / FR-56**, and no SET-02 behavior is introduced. If the intent was to change feature scope, that requires a `Requirements.md` amendment before planning, not a task-generation change.

## Format: `[ID] [P?] [Story] Description`

- **[P]**: Can run in parallel (different files, no dependency on an incomplete task)
- **[Story]**: `[US1]`, `[US2]`, `[US3]` for user-story phases only
- Every task names an exact repository path

## Path Conventions

Web application per `plan.md`: `backend/` (NestJS API + worker), `frontend/` (React SPA), `backend/test/` (Vitest/Supertest/Testcontainers), `frontend/e2e/` (Playwright), `docs/` (procedure, runbook, release evidence).

---

## Phase 1: Setup (Shared Infrastructure)

**Purpose**: Create the workspace, local dependencies, runtime image, and test harness the feature needs.

- [ ] T001 Create npm-workspaces root manifest with scripts for `db:migrate`, `db:migrate:control`, `test`, `e2e`, `start:dev`, `seed:backup-fixtures`, `keys:dev`, `token`, `test:recovery`, `test:concurrency`, `test:audit`, `test:recovery:cleanup`, `restore:recover`, and `exercise:restore` in `package.json`
- [ ] T002 Create local stack with PostgreSQL 16 exposing `lms_app` and `lms_control`, plus a non-public artifact volume, in `docker-compose.yml`
- [ ] T003 [P] Scaffold NestJS 11 + TypeScript 5 backend (entrypoint, module bootstrap, health route) in `backend/package.json`, `backend/tsconfig.json`, `backend/src/main.ts`, `backend/src/app.module.ts`
- [ ] T004 [P] Scaffold React 19 + Vite 7 + i18next frontend shell in `frontend/package.json`, `frontend/vite.config.ts`, `frontend/src/app/App.tsx`, `frontend/src/i18n/index.ts`
- [ ] T005 [P] Create application-data Prisma schema and empty migrations directory in `backend/prisma/schema.prisma`
- [ ] T006 [P] Create control-plane Prisma schema (second client) and migrations directory in `backend/prisma-control/schema.prisma`
- [ ] T007 [P] Configure ESLint, Prettier, Vitest (unit/integration/contract/performance projects), and Playwright in `backend/eslint.config.js`, `backend/vitest.config.ts`, `frontend/playwright.config.ts`
- [ ] T008 [P] Add development-only Ed25519 signing key pair and KEK generation command writing outside source control in `backend/scripts/dev-keys.ts`
- [ ] T009 [P] Add Testcontainers PostgreSQL 16 helper that provisions isolated `lms_app` and `lms_control` databases and a temp artifact directory in `backend/test/helpers/db.ts`
- [ ] T010 [P] Add externalized backup/restore message catalog with all ten state labels, retention statuses, and failure codes in `frontend/src/i18n/backup-restore.en.json`
- [ ] T011 [P] Build the backend runtime image with PostgreSQL 16 client binaries and document the worker role's `CREATEDB` requirement for staged restores in `backend/Dockerfile`
- [ ] T012 [P] Implement the development harness commands `fixtures:mutate`, `fixtures:reset`, `fixtures:snapshot-hash` (records and files), `fixtures:read-through`, `fixtures:clear-recovery-points`, `policy:set-retention`, `policy:bump-scope-version`, and `auth:revoke`, excluded from production builds, in `backend/scripts/dev-harness.ts`

---

## Phase 2: Foundational (Blocking Prerequisites)

**Purpose**: Schema, security boundary, crypto, key management, policy adapters, and test seams that every story depends on.

**CRITICAL**: No user-story work begins until this phase passes its checkpoint.

- [ ] T013 Implement control-plane models for `backup_operation`, `recovery_point`, `artifact_record`, `integrity_evidence`, `restore_operation`, `confirmation_record`, `operation_slot`, `active_generation`, `recovery_lock`, and `audit_event` per `data-model.md` §2 in `backend/prisma-control/schema.prisma`
- [ ] T014 Create control migration with state/role/reason enums, `CHECK (length(btrim(reason)) BETWEEN 10 AND 500)`, `CHECK (state <> 'succeeded' OR recovery_point_id IS NOT NULL)`, unique `(backup_operation_id)`, unique `(idempotency_key_hash)` per operation table, unique `(recovery_point_id, store_key)`, and `operation_slot` primary key on `(context_id)` in `backend/prisma-control/migrations/0001_backup_restore/migration.sql`
- [ ] T015 Add triggers: `UPDATE`/`DELETE` on `audit_event` raises an error for the application role; `recovery_point` capture columns reject updates except `sealed`/`sealed_at`; in `backend/prisma-control/migrations/0002_immutability/migration.sql`
- [ ] T016 [P] Implement control-plane repositories for operations, confirmations, slot acquire/release, generation pointer, and recovery lock with `UPDATE ... WHERE state = <expected>` row-count assertions in `backend/src/settings/backup-restore/control/*.repository.ts`
- [ ] T017 [P] Map the four separately assignable capability slots (`backup.view`, `backup.create`, `restore.execute`, `audit.view`) onto the existing authorization policy as wiring aliases (not new permission definitions) with deny-by-default and current-context evaluation in `backend/src/settings/backup-restore/api/capability.decorator.ts`
- [ ] T018 [P] Implement RFC 7807 Problem Details mapping with the safe codes and `nextAction` values from the OpenAPI contract, redacting internals, in `backend/src/settings/backup-restore/api/problem-details.filter.ts`
- [ ] T019 [P] Define `AuditWriter` and implement the append-only adapter that inserts in the caller's transaction and fails the transaction when the insert fails in `backend/src/audit/append-only-audit.writer.ts`
- [ ] T020 [P] Define `ArtifactStore` with `write-staged`, `seal`, and `read-verified` only (no delete/overwrite/rename) plus the local implementation and read-only sealed prefixes in `backend/src/settings/backup-restore/artifacts/artifact-store.ts`
- [ ] T021 [P] Implement AES-256-GCM envelope encryption/decryption with a fresh 12-byte nonce per artifact and associated data `{recoveryPointId}:{artifactRole}:{formatVersion}` in `backend/src/settings/backup-restore/artifacts/envelope-encryption.service.ts`
- [ ] T022 [P] Implement the `KeyProvider` boundary with a secret-manager-backed KEK adapter, key-id resolution, rotation, and retirement, failing closed on unknown or retired keys, in `backend/src/settings/backup-restore/artifacts/key-provider.ts`
- [ ] T023 [P] Implement canonical-JSON manifest signing and verification with Ed25519, including key-id validation and signature-over-manifest-minus-signature in `backend/src/settings/backup-restore/integrity/manifest-signer.ts`
- [ ] T024 [P] Implement deterministic table row counts and content digests using `json-sorted-keys-utf8-null-token-v1` and primary-key ordering from the scope policy in `backend/src/settings/backup-restore/integrity/table-digest.ts`
- [ ] T025 [P] Implement the read-only scope-policy adapter (version, record groups, file groups, exclusions) with `scope_unavailable` on missing/unreadable/unknown version in `backend/src/settings/backup-restore/policy/scope-policy.adapter.ts`
- [ ] T026 [P] Implement the retention adapter returning `{status, expiresAt, policyVersion}` and `policy_unavailable` on failure, with no local period configuration, in `backend/src/settings/backup-restore/policy/retention-policy.adapter.ts`
- [ ] T027 [P] Add clock, UUID v7, and correlation-id providers behind interfaces for deterministic tests in `backend/src/settings/backup-restore/application/providers.ts`
- [ ] T028 [P] Implement generation-aware pool recycling that re-reads `active_generation` on acquisition and refuses to serve when pointer and connection disagree in `backend/src/persistence/generation-aware-pool.ts`
- [ ] T029 [P] Implement the write guard that returns `423 RECOVERY_REQUIRED` for all affected writes, backup creation, and restore creation while `recovery_lock.locked = true` in `backend/src/settings/backup-restore/api/recovery-lock.guard.ts`
- [ ] T030 [P] Build deterministic fixture seeding (three record groups, twelve private files, known counts/digests, approved scope-policy fixture) in `backend/test/helpers/seed-scope.ts`
- [ ] T031 [P] Build fault-injection adapters for artifact write failure, digest mismatch, audit-writer failure, encryption failure, and phased worker kill in `backend/test/helpers/faults.ts`
- [ ] T032 [P] Add development principal/token command for the five test capability profiles in `backend/scripts/dev-token.ts`
- [ ] T033 Write the control-schema contract test asserting every enum, check constraint, unique index, and immutability trigger exists and behaves in `backend/test/integration/control-schema.test.ts`
- [ ] T034 Write the key-provider test proving rotation works, retired keys fail closed, and no key material appears in errors or logs in `backend/test/integration/key-provider.test.ts`

**Checkpoint**: `npx vitest run test/integration/control-schema.test.ts test/integration/key-provider.test.ts --workspace backend` passes; the audit trigger rejects `UPDATE`/`DELETE`; every protected endpoint denies by default.

---

## Phase 3: User Story 1 — Create a Trusted Backup (Priority: P1) — MVP

**Requirements traceability**: SET-01; FR-001–FR-009, FR-017–FR-023; SC-001, SC-002, SC-004–SC-006, SC-010.

**Goal**: An authorized user reviews the complete approved inventory, deliberately confirms, and reaches a verified recovery point; every unauthorized, invalid, duplicate, concurrent, interrupted, or integrity-failing attempt ends non-successfully with no eligible recovery point.

**Independent Test**: With the approved fixture policy, run `backend/test/authorization/backup-create.test.ts`, `backend/test/integration/capture-consistency.test.ts`, `backend/test/integration/file-capture-consistency.test.ts`, `backend/test/integration/invalid-backup.test.ts`, `backend/test/recovery/capture-interruption.test.ts`, `backend/test/concurrency/duplicate-intent.test.ts`, and `backend/test/audit/backup-events.test.ts`; each must pass without any restore code being present.

### Tests for User Story 1 (write first; must fail for the intended reason)

- [ ] T035 [P] [US1] Unit-test the backup state machine: only `awaiting_confirmation → validating → in_progress → verifying → succeeded` plus the defined failure, interruption, decline, and rejection edges commit; assert `in_progress → succeeded` is rejected and `recovery_required` is impossible for backups in `backend/test/unit/backup-state-machine.test.ts`
- [ ] T036 [P] [US1] Unit-test confirmation binding: server-built scope facts, `fact_digest` equality, single use via `consumed_at`, expiry at the configured default of 15 minutes, and invalidation on permission or scope-policy version change in `backend/test/unit/backup-confirmation.test.ts`
- [ ] T037 [P] [US1] Unit-test scope-summary assembly from the policy adapter only, asserting caller-supplied inventory is ignored and no row content or file name appears in `backend/test/unit/scope-summary.test.ts`
- [ ] T038 [P] [US1] Contract-test backup endpoints, problem codes, and schemas against `contracts/backup-restore.openapi.yaml` in `backend/test/contract/backup-api.test.ts`
- [ ] T039 [P] [US1] Authorization-test backup creation and own-operation status for allowed, missing-capability, view-only, cross-context, and unauthenticated callers; assert zero state change and no scope detail on denial in `backend/test/authorization/backup-create.test.ts`
- [ ] T040 [US1] Integration-test capture consistency: commit writes during capture, then assert per-table counts and digests equal one exported snapshot and no partial group is present in `backend/test/integration/capture-consistency.test.ts`
- [ ] T041 [US1] Integration-test private-file capture consistency: add, replace, and delete approved files during capture; assert the recovery point contains exactly the snapshot file set, the group count/byte/digest evidence matches, and a file present at enumeration but unreadable fails completeness in `backend/test/integration/file-capture-consistency.test.ts`
- [ ] T042 [US1] Integration-test integrity evidence: manifest signature, artifact presence/length/digest, AEAD authenticity, dump readability, table completeness/digest, file-group count/byte/plaintext-digest equality, and migration compatibility all record `passed` before `succeeded` in `backend/test/integration/integrity-evidence.test.ts`
- [ ] T043 [US1] Integration-test invalid backup handling: tampered artifact, truncated artifact, wrong signing key, missing artifact, digest mismatch, unreadable dump, file-group count or digest mismatch, and migration mismatch each yield non-success, an ineligible point, and a safe failure code in `backend/test/integration/invalid-backup.test.ts`
- [ ] T044 [US1] Recovery-test interruption: kill the capture worker after the first artifact and during the dump, asserting `Interrupted`, unsealed discarded staging, no selectable recovery point, and a recorded event in `backend/test/recovery/capture-interruption.test.ts`
- [ ] T045 [US1] Concurrency-test duplicate intent: 100 submissions of one confirmed intent with the same `Idempotency-Key` produce exactly one operation and one terminal outcome in `backend/test/concurrency/duplicate-intent.test.ts`
- [ ] T046 [US1] Concurrency-test the operation slot: two simultaneous captures yield one operation and one `409 CONFLICT_ACTIVE_OPERATION`; a stale slot lease reconciles its operation instead of blocking forever; a restore request during an active capture does not execute, in `backend/test/concurrency/operation-slot.test.ts`
- [ ] T047 [US1] Audit-test every backup request, confirmation, decline, start, transition, rejection, denial, interruption, and terminal outcome, validating payloads against `contracts/audit-event.schema.json` and asserting no secrets, paths, or contents in `backend/test/audit/backup-events.test.ts`
- [ ] T048 [US1] Audit-failure-test that an unavailable audit writer prevents the transition from committing, returns `HISTORY_UNAVAILABLE`, and emits exactly one correlated alert in `backend/test/audit/audit-writer-failure.test.ts`
- [ ] T049 [US1] Integration-test encryption: round-trip decryption succeeds; a blob moved to another recovery point, a wrong KEK, a retired key, and a modified ciphertext each fail authentication in `backend/test/integration/encryption.test.ts`

### Implementation for User Story 1

- [ ] T050 [P] [US1] Implement backup/restore state enums, legal-transition table, and forward-only guard in `backend/src/settings/backup-restore/domain/operation-state.ts`
- [ ] T051 [P] [US1] Implement backup confirmation creation, fact-digest computation, expiry from the configured default, decline, and invalidation checks in `backend/src/settings/backup-restore/application/backup-confirmation.service.ts`
- [ ] T052 [P] [US1] Implement exported-snapshot acquisition (`REPEATABLE READ`, read-only, `pg_export_snapshot`) with guaranteed transaction close in `backend/src/settings/backup-restore/capture/snapshot.ts`
- [ ] T053 [P] [US1] Implement the `pg_dump --snapshot --format=custom --compress=zstd` runner with redacted arguments, timeout, and captured exit status in `backend/src/settings/backup-restore/capture/pg-dump.runner.ts`
- [ ] T054 [P] [US1] Implement approved-private-file enumeration and streaming with per-file plaintext SHA-256, byte counts, and group-level digest/count assembly while the snapshot transaction stays open in `backend/src/settings/backup-restore/capture/file-capture.ts`
- [ ] T055 [US1] Implement the create-backup use case: validate permission, context, scope availability, preconditions, duplicate intent, and slot acquisition; drive `validating → in_progress → verifying`; publish safe progress in `backend/src/settings/backup-restore/application/create-backup.usecase.ts`
- [ ] T056 [US1] Implement manifest assembly and sealing (format version, scope version, migration version, table evidence, file-group evidence, wrapped-key references, signature) in `backend/src/settings/backup-restore/integrity/manifest-builder.ts`
- [ ] T057 [US1] Implement the full recovery-point verifier reused by capture, restore, and the recovery script in `backend/src/settings/backup-restore/integrity/verify-recovery-point.ts`
- [ ] T058 [US1] Implement backup controllers and DTOs for confirmations, decline, operation creation, list, and status with metadata-only responses in `backend/src/settings/backup-restore/api/backup.controller.ts`
- [ ] T059 [US1] Wire the backup-restore module, repositories, adapters, guards, and worker registration in `backend/src/settings/backup-restore/backup-restore.module.ts`
- [ ] T060 [US1] Build the backup confirmation and status UI with complete-inventory summary, deliberate confirm/decline, state label, and progress that never claims completion in `frontend/src/features/settings/backup-restore/pages/BackupCreatePage.tsx`
- [ ] T061 [US1] Build the typed API client and query hooks for backup confirmations, operations, and status in `frontend/src/features/settings/backup-restore/api/client.ts`

**Checkpoint**: `npm run test --workspace backend -- --project=unit --project=integration --project=authorization --project=concurrency --project=audit --project=recovery` passes for the US1 suites; `quickstart.md` Scenario 1 succeeds and every failure variant ends non-successfully.

---

## Phase 4: User Story 2 — Restore a Valid Recovery Point Safely (Priority: P1)

**Requirements traceability**: SET-01; FR-001–FR-003, FR-008, FR-010–FR-023; SC-001–SC-006.

**Goal**: A restore-authorized user selects an eligible point, sees identity/capture time/scope/retention/eligibility/target/impact, supplies a reason, confirms, and reaches either the complete selected point, the complete pre-restoration state, or `Recovery Required`.

**Independent Test**: From a known fixture state and one verified point, run `backend/test/integration/restore-success.test.ts`, `backend/test/integration/restore-ineligible.test.ts`, `backend/test/recovery/restore-interruption.test.ts`, `backend/test/recovery/restore-cutover-failure.test.ts`, `backend/test/recovery/recovery-required.test.ts`, and `backend/test/audit/audit-survival.test.ts`; success, refusal, interruption, recovery, and history survival must be provable without US3 UI.

### Tests for User Story 2 (write first; must fail for the intended reason)

- [ ] T062 [P] [US2] Unit-test eligibility derivation as the AND of sealed, succeeded, retention eligible, all required integrity checks passed (including file groups), migration equality, scope available, and lock clear; assert each failing input maps to its documented reason in `backend/test/unit/eligibility.test.ts`
- [ ] T063 [P] [US2] Unit-test the restore state machine, including `recovery_required` requiring `verification_result = none_verified`, `succeeded` requiring `selected_point_verified`, and `recovery_required` never transitioning to `succeeded` in `backend/test/unit/restore-state-machine.test.ts`
- [ ] T064 [P] [US2] Unit-test restore confirmation: `CHECK (length(btrim(reason)) BETWEEN 10 AND 500)`, expiry from the configured default, single use, and invalidation when permission, scope version, eligibility, target, or impact changes in `backend/test/unit/restore-confirmation.test.ts`
- [ ] T065 [P] [US2] Contract-test restore confirmations, restore operations, and recovery-point detail against the OpenAPI schemas and problem codes in `backend/test/contract/restore-api.test.ts`
- [ ] T066 [P] [US2] Authorization-test restore: allowed, missing capability, view-only, revoked between confirmation and execution, and cross-context; assert no disclosure of point existence on denial in `backend/test/authorization/restore.test.ts`
- [ ] T067 [US2] Integration-test successful restoration: staged load, full verification, pointer flip, pool recycle, post-restore equality, and a **live read-through after cutover** proving records and private files are served from the activated generation with `selected_point_verified` and `restore.succeeded` evidence in `backend/test/integration/restore-success.test.ts`
- [ ] T068 [US2] Integration-test invalid-backup handling at restore: incomplete, unreadable, altered, integrity-failing, file-group-mismatched, incompatible, out-of-context, expired, and non-`succeeded` points are blocked before target state changes in `backend/test/integration/restore-ineligible.test.ts`
- [ ] T069 [US2] Integration-test immediate pre-execution revalidation: permission loss, changed scope version, changed eligibility, expired confirmation, and active conflicting operation each prevent any target change in `backend/test/integration/pre-execution-revalidation.test.ts`
- [ ] T070 [US2] Recovery-test interruption during staging: `SIGKILL` the restore worker mid-load, assert `Interrupted`, `pre_restore_verified`, unchanged active generation, no lock, and writes accepted again in `backend/test/recovery/restore-interruption.test.ts`
- [ ] T071 [US2] Recovery-test cutover failure: kill between activation and post-verification; assert rollback with `Failed` when the pre-restoration generation verifies, `Recovery Required` when neither verifies, and never a success claim in `backend/test/recovery/restore-cutover-failure.test.ts`
- [ ] T072 [US2] Recovery-test the lock: while `Recovery Required`, writes, backup creation, and restore creation return `423`; the recovery script refuses to release without complete verification and records `restore.recovered` plus `recovery.lock_released` in `backend/test/recovery/recovery-required.test.ts`
- [ ] T073 [US2] Audit-test restoration request, reason, confirmation, start, transitions, failure stage, recovery-required outcome, and terminal outcome, with no reason text in operational logs in `backend/test/audit/restore-events.test.ts`
- [ ] T074 [US2] Integration-test audit and operation survival across cutover: restore an older point, then assert every pre-existing event, the restoration's own events, and post-restore events remain present and unaltered; assert operation records still reference the activated generation and that no pre-restore history is rewritten in `backend/test/audit/audit-survival.test.ts`
- [ ] T075 [US2] Audit-failure-test on the restore path: an unavailable writer during staging and during cutover prevents the transition or cutover from committing, yields no success representation, and emits exactly one correlated alert in `backend/test/audit/restore-audit-writer-failure.test.ts`
- [ ] T076 [US2] Integration-test retention: after policy expiry the point still shows `Succeeded` with retention `expired`, eligibility `expired`, confirmation returns `422 RECOVERY_POINT_INELIGIBLE`, and no capture fact is rewritten in `backend/test/integration/retention-eligibility.test.ts`

### Implementation for User Story 2

- [ ] T077 [P] [US2] Implement restore confirmation service with eligibility, retention, target, impact, reason, fact digest, expiry, and invalidation in `backend/src/settings/backup-restore/application/restore-confirmation.service.ts`
- [ ] T078 [P] [US2] Implement staged database lifecycle (`lms_restore_<id>` create, restore target, cleanup, never activate before verification) in `backend/src/settings/backup-restore/restore/staged-database.ts`
- [ ] T079 [P] [US2] Implement the `pg_restore` runner plus TOC digest comparison that aborts before any activation on mismatch in `backend/src/settings/backup-restore/restore/pg-restore.runner.ts`
- [ ] T080 [P] [US2] Implement staged private-file materialization with AEAD verification and group digest recomputation in `backend/src/settings/backup-restore/restore/file-materializer.ts`
- [ ] T081 [US2] Implement staged and post-activation verification orchestration reusing T057 and recording evidence rows, including live reads through the recycled pool in `backend/src/settings/backup-restore/restore/verify-restore.ts`
- [ ] T082 [US2] Implement cutover: single control-database transaction that records evidence, appends the terminal audit event, updates `activated_generation_id`, and flips `active_generation`, leaving all audit and operation history untouched in `backend/src/settings/backup-restore/restore/cutover.service.ts`
- [ ] T083 [US2] Integrate pool recycling and the generation guard with cutover so no connection serves a mixed generation in `backend/src/persistence/generation-aware-pool.ts`
- [ ] T084 [US2] Implement lock acquisition, write blocking, and post-failure classification (`selected_point_verified`, `pre_restore_verified`, `none_verified`) in `backend/src/settings/backup-restore/application/recovery-state.service.ts`
- [ ] T085 [US2] Implement restore controllers and DTOs for confirmation, decline, execution, and status with metadata-only responses in `backend/src/settings/backup-restore/api/restore.controller.ts`
- [ ] T086 [US2] Register restore services, staged adapters, cutover, and lock behavior in `backend/src/settings/backup-restore/backup-restore.module.ts`
- [ ] T087 [US2] Implement the authorized recovery command that verifies one complete state before releasing the lock and appends recovery audit events in `backend/scripts/restore-recovery.ts`
- [ ] T088 [US2] Build the restore confirmation UI with point identity, capture time, scope, retention, eligibility, target, replacement warning, and required reason in `frontend/src/features/settings/backup-restore/pages/RestoreConfirmPage.tsx`
- [ ] T089 [US2] Build the restoration status and failure UI, including `Recovery Required` with escalation action and no false success in `frontend/src/features/settings/backup-restore/pages/RestoreStatusPage.tsx`

**Checkpoint**: `quickstart.md` Scenarios 3–6 pass; after any interrupted restoration, `SELECT count(*) FROM operation_slot` is 0 or the operation is terminal, and normal writes are blocked exactly when the lock is set; audit history is unchanged by a successful cutover.

---

## Phase 5: User Story 3 — Review Backup, Restore, and Audit History (Priority: P2)

**Requirements traceability**: SET-01; FR-001–FR-003, FR-010, FR-018–FR-025; SC-006, SC-008, SC-009.

**Goal**: Authorized viewers distinguish restorable points from unusable ones, see current status, and read protected append-only history; unauthorized viewers learn nothing.

**Independent Test**: Seed operations in all ten states plus allow/deny audit attempts, then run the US3 suites and the Playwright history journey.

### Tests for User Story 3 (write first; must fail for the intended reason)

- [ ] T090 [P] [US3] Contract-test list, detail, and audit-history endpoints, cursor pagination, and schema conformance in `backend/test/contract/history-api.test.ts`
- [ ] T091 [P] [US3] Authorization-test separation of `backup.view` and `audit.view`, including denial that discloses no existence of a backup, actor, or point, in `backend/test/authorization/history-access.test.ts`
- [ ] T092 [US3] Integration-test history content: every state is distinguishable, expired/ineligible points are labelled non-restorable, empty list is a true empty state, and a stopped control database yields an explicit unavailable state with no stale data in `backend/test/integration/history-states.test.ts`
- [ ] T093 [US3] Audit-test that reading history emits `audit.history_viewed` and that a denied read emits `audit.access_denied` without disclosing protected detail in `backend/test/audit/audit-read.test.ts`
- [ ] T094 [US3] Authorization-test the recovery-point surface: enumerate routes and assert no `PUT`, `PATCH`, or `DELETE` path can edit, replace, seal-over, or delete a recovery point, and that attempted state-changing methods on sealed points are denied in `backend/test/authorization/recovery-point-immutability.test.ts`
- [ ] T095 [P] [US3] Presentation-test dates, times, numbers, state labels, and failure messages through the existing approved formatting and language rules, including no new localization behavior in `backend/test/integration/presentation-rules.test.ts`
- [ ] T096 [P] [US3] E2E-test state recognition (`Awaiting Confirmation` … `Recovery Required`) and identification of the offered next action from the rendered status in `frontend/e2e/backup-restore-states.spec.ts`

### Implementation for User Story 3

- [ ] T097 [US3] Implement the recovery-point and operation list queries with eligibility and retention computed on read and state-label precedence per `data-model.md` §4 in `backend/src/settings/backup-restore/application/list-operations.usecase.ts`
- [ ] T098 [US3] Implement the protected audit-history query with cursor pagination, filters, and metadata-only projection in `backend/src/settings/backup-restore/application/audit-history.usecase.ts`
- [ ] T099 [US3] Implement list/detail/audit controllers enforcing separate capabilities and denial without disclosure in `backend/src/settings/backup-restore/api/history.controller.ts`
- [ ] T100 [US3] Build the recovery-point list with state badges that include text labels (not color alone), retention status, eligibility, and capture time in `frontend/src/features/settings/backup-restore/components/RecoveryPointList.tsx`
- [ ] T101 [US3] Build the protected audit-history view with actor, action, time, context, operation, outcome, reason, and correlation id in `frontend/src/features/settings/backup-restore/pages/AuditHistoryPage.tsx`
- [ ] T102 [US3] Build explicit empty, permission-denied, and unavailable states with safe retry paths in `frontend/src/features/settings/backup-restore/components/HistoryStates.tsx`

**Checkpoint**: All three stories work independently; `quickstart.md` Scenario 7 passes for empty/unavailable behavior.

---

## Phase 6: Polish & Cross-Cutting Concerns

- [ ] T103 Run and fix accessibility verification for create, restore, status, confirmation, failure, and history journeys (keyboard, focus, programmatic names, associated errors, text labels) in `frontend/e2e/backup-restore-keyboard.spec.ts`
- [ ] T104 Document the user-facing procedure, state meanings, eligibility rules, and failure actions in `docs/backup-restore.md`
- [ ] T105 Write the `Recovery Required` verification-and-release runbook referenced by the plan in `docs/runbooks/backup-restore-recovery.md`
- [ ] T106 Add the restoration exercise command and evidence template recording point, scope version, durations, check results, and operator in `backend/scripts/restore-exercise.ts` and `docs/verification/backup-restore-release.md`
- [ ] T107 Define and run the SC-007/SC-008 measurement protocol (12 representative authorized users, scripted backup and restore preparation, instrumented interaction timing excluding processing, first-response state recognition) and record results in `docs/verification/backup-restore-usability.md`
- [ ] T108 Record the approved operational policy gate — inventory version, retention policy, RPO/RTO, execution windows, monitoring, and restoration exercise cadence with owner and review date — in `docs/verification/backup-restore-policy-gate.md`
- [ ] T109 Run the SC-010 scope audit over spec, plan, contracts, UI copy, and configuration, recording zero assumed providers, schedules, retention periods, deployment platforms, inventories, or recovery objectives in `docs/verification/backup-restore-scope-audit.md`
- [ ] T110 [P] Add structured logs, metrics, and one privacy-safe alert per audit-evidence failure with correlation ids in `backend/src/observability/backup-restore.metrics.ts`
- [ ] T111 [P] Perform security review of redaction, runner argument logging, key handling, sealed-prefix access, and denial payloads in `docs/security/backup-restore-review.md`
- [ ] T112 Add the performance validation harness for status p95 ≤ 300 ms, confirmation p95 ≤ 500 ms, and capture throughput ≥ 25 MB/s in `backend/test/performance/backup-restore.perf.test.ts`
- [ ] T113 Run contract validation of OpenAPI and all three JSON schemas in CI via `backend/test/contract/validate-contracts.test.ts`
- [ ] T114 Add the migration-compatibility test proving a captured point from the previous supported version is either restorable or explicitly rejected as `INCOMPATIBLE_VERSION`, including a created previous-version fixture, in `backend/test/integration/version-compatibility.test.ts`
- [ ] T115 Add the `verify:recovery-point` CLI wrapper around the verifier for operators and the restoration exercise in `backend/scripts/verify-recovery-point.ts`
- [ ] T116 Execute every `quickstart.md` scenario against the local stack and record outcomes in `docs/verification/backup-restore-release.md`
- [ ] T117 Produce the acceptance traceability matrix mapping every FR-001…FR-025 and SC-001…SC-010 to test files and evidence in `docs/verification/backup-restore-traceability.md`
- [ ] T118 Run the full regression suite over `backend/test/` and `frontend/e2e/` (`npm run test --workspace backend`, `npm run e2e --workspace frontend`) and fix failures without weakening assertions

---

## Dependencies & Execution Order

### Phase Dependencies

- **Setup (Phase 1)**: No dependencies.
- **Foundational (Phase 2)**: Depends on Setup; blocks all user stories.
- **US1 (Phase 3)**: Depends on Foundational only.
- **US2 (Phase 4)**: Depends on Foundational; requires a recovery point to exercise, so it integrates with US1 but its tests own their fixtures and can run once T055–T057 exist.
- **US3 (Phase 5)**: Depends on Foundational; seeds operations directly, so it is independently testable without US1/US2 UI.
- **Polish (Phase 6)**: Depends on the stories being completed.

### User Story Dependencies

- **US1 (P1)**: independent; produces recovery points.
- **US2 (P1)**: independent verification, but its end-to-end path consumes US1 output; do not make US2 code call US1 internals — read control-plane records only.
- **US3 (P2)**: independent; reads control-plane records and audit events.

### Within Each Story

Tests (T035–T049, T062–T076, T090–T096) MUST be written and failing before implementation. Models/domain before services; adapters before use cases; services before controllers; backend before UI.

### Parallel Opportunities

- Phase 1: T003–T012.
- Phase 2: T016–T032, T034; T013–T015 are sequential migration work.
- US1 tests: T035–T039, T049; then T040–T048.
- US1 implementation: T050–T054; then T055–T057; then T058–T061.
- US2 tests: T062–T066; then T067–T076.
- US2 implementation: T077–T080; then T081–T084; then T085–T089.
- US3: T090–T096 tests; T097–T098 parallel; then T099–T102.
- Polish: T110–T111 parallel.

---

## Parallel Example: User Story 1

```bash
# Tests first — all independent files, expected to fail:
Task: "Unit-test the backup state machine in backend/test/unit/backup-state-machine.test.ts"
Task: "Unit-test confirmation binding in backend/test/unit/backup-confirmation.test.ts"
Task: "Contract-test backup endpoints in backend/test/contract/backup-api.test.ts"
Task: "Authorization-test backup creation in backend/test/authorization/backup-create.test.ts"

# Adapters in parallel:
Task: "Implement exported-snapshot acquisition in backend/src/settings/backup-restore/capture/snapshot.ts"
Task: "Implement the pg_dump runner in backend/src/settings/backup-restore/capture/pg-dump.runner.ts"
Task: "Implement file enumeration and streaming in backend/src/settings/backup-restore/capture/file-capture.ts"
```

## Parallel Example: User Story 2

```bash
Task: "Unit-test eligibility derivation in backend/test/unit/eligibility.test.ts"
Task: "Unit-test the restore state machine in backend/test/unit/restore-state-machine.test.ts"
Task: "Authorization-test restore in backend/test/authorization/restore.test.ts"

Task: "Implement the staged database lifecycle in backend/src/settings/backup-restore/restore/staged-database.ts"
Task: "Implement the pg_restore runner in backend/src/settings/backup-restore/restore/pg-restore.runner.ts"
Task: "Implement staged file materialization in backend/src/settings/backup-restore/restore/file-materializer.ts"
```

---

## Implementation Strategy

### MVP First (User Story 1 Only)

1. Complete Phase 1 and Phase 2.
2. Complete Phase 3 (T035–T061), keeping T035–T049 red until each is satisfied.
3. **STOP and VALIDATE**: run the seven US1 suites and `quickstart.md` Scenario 1.
4. Demo a verified recovery point with complete audit evidence.

### Incremental Delivery

1. Foundation ready → US1 → validate → demo.
2. US2 → validate success, refusal, interruption, `Recovery Required`, and audit survival → demo controlled restoration.
3. US3 → validate state recognition, empty/unavailable, immutability surface, and audit history.
4. Polish → accessibility, policy gate, scope audit, usability evidence, runbook, exercise evidence, traceability matrix.

### Parallel Team Strategy

After Phase 2: Developer A owns US1 capture; Developer B owns US2 restore; Developer C owns US3 queries and UI. All three share the control-plane schema and audit writer, so land T013–T019 first.

---

## Notes

- [P] tasks touch different files and have no incomplete-task dependency.
- The `[Story]` label is the traceability key; each story phase declares its FR and SC coverage, and T117 produces the full matrix.
- Do not generate restore fixtures by calling US2 code from US3 tests; seed control-plane rows directly.
- Every failure path must be proven to produce zero state change or an explicit locked state; a passing test must assert the audit evidence, not only the HTTP status.
- Never weaken assertions, delete failure-path tests, or add suppressions to make the suite pass.
