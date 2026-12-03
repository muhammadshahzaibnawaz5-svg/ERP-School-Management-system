# Quickstart: Validate Backup and Restore

**Feature**: `003-Settings-backup-restore` | **Date**: 2026-12-03

This guide proves the feature end to end on a developer machine: capture a complete recovery point, verify its integrity evidence, restore it, and confirm that every failure path yields a truthful state rather than a partial one. It also provides the runnable restoration exercise required by Constitution IX.

Contract and model references: [contracts/backup-restore.openapi.yaml](./contracts/backup-restore.openapi.yaml), [contracts/backup-manifest.schema.json](./contracts/backup-manifest.schema.json), [contracts/audit-event.schema.json](./contracts/audit-event.schema.json), [contracts/scope-policy.schema.json](./contracts/scope-policy.schema.json), [data-model.md](./data-model.md).

## Prerequisites

| Requirement | Check |
|---|---|
| Node.js 24 LTS and npm 10+ | `node -v` |
| Docker with Compose | `docker compose version` |
| PostgreSQL 16 client binaries (`pg_dump`, `pg_restore`) on `PATH` | `pg_dump --version` |
| Free local ports `5432` (PostgreSQL) and `3000` (API) | `docker compose ps` |
| Repository installed | `npm ci` |

The local stack uses two databases in one PostgreSQL instance: `lms_app` (school records) and `lms_control` (operations, audit, pointer, recovery lock). The artifact store is a local directory behind the same adapter contract as production.

## Setup

```bash
# 1. Start PostgreSQL 16 and create both databases
docker compose up -d postgres

# 2. Apply control-plane and application migrations
npm run db:migrate:control --workspace backend
npm run db:migrate --workspace backend

# 3. Load deterministic fixtures: 3 record groups, 12 private files, known digests
npm run seed:backup-fixtures --workspace backend

# 4. Generate local signing key pair and development KEK (development only)
npm run keys:dev --workspace backend

# 5. Start the API and worker
npm run start:dev --workspace backend
```

Expected after setup:

- `GET /api/v1/health` returns `200`.
- `lms_control` contains the tables from `data-model.md` §2 and zero operations.
- The seeder prints the approved scope-policy version and fixture row/file counts. Record them; scenarios compare against them.

Seed principals and capabilities (development only):

| Token variable | Capabilities |
|---|---|
| `$TOKEN_VIEW` | `backup.view` |
| `$TOKEN_CREATE` | `backup.create` |
| `$TOKEN_RESTORE` | `restore.execute` |
| `$TOKEN_AUDIT` | `audit.view` |
| `$TOKEN_NONE` | none of the above |

Obtain tokens with `npm run token --workspace backend -- --principal <name>`; the command prints a short-lived development token.

## Fast verification (automated)

```bash
# Domain state machines, confirmation binding, eligibility derivation
npx vitest run test/unit --workspace backend

# Capture consistency, integrity, staged restore, cutover, recovery lock
npx vitest run test/integration test/recovery --workspace backend

# Authorization allow/deny matrix and concurrency (real advisory locks)
npx vitest run test/authorization test/concurrency --workspace backend

# OpenAPI and JSON-schema contract validation
npx vitest run test/contract --workspace backend

# Keyboard, focus, non-color state recognition
npm run e2e --workspace frontend -- --project=chromium
```

All four suites must pass before running the manual scenarios. Targeted runs for individual scenarios are listed below.

## Scenario 1 — Create and verify a trusted recovery point (SC-001, SC-002)

```bash
# Prepare the confirmation (scope summary + fact digest), then execute it
CONF=$(curl -s -X POST localhost:3000/api/v1/settings/backup-confirmations \
  -H "Authorization: Bearer $TOKEN_CREATE" -H 'Content-Type: application/json' \
  -d '{"contextId":"'$CONTEXT_ID'"}' | jq -r .confirmationId)

curl -s -X POST localhost:3000/api/v1/settings/backup-operations \
  -H "Authorization: Bearer $TOKEN_CREATE" -H 'Content-Type: application/json' \
  -H "Idempotency-Key: $(uuidgen)" -d '{"confirmationId":"'$CONF'"}' | jq

# Poll status until terminal
curl -s localhost:3000/api/v1/settings/backup-operations/$OP_ID \
  -H "Authorization: Bearer $TOKEN_VIEW" | jq '{state, progress, recoveryPointId}'
```

**Expected**: `state` moves `Validating` → `In Progress` → `Verifying` → `Succeeded`; `recoveryPointId` is set; the recovery point shows `Succeeded`, retention `eligible`, eligibility `eligible`, and all integrity checks `passed`. The scope summary matches the seeder's recorded groups and item counts. No record values, file names, or storage keys appear in any response.

```bash
# Confirm the manifest matches its contract and its digests recompute
npm run verify:recovery-point --workspace backend -- --recovery-point $RP_ID
```

**Expected**: manifest validates against `backup-manifest.schema.json`; signature verifies; every dump/manifest artifact's SHA-256 and length match; the dump TOC digest matches; table row counts and content digests equal the fixture snapshot; each file group's count, byte total, and plaintext digest equal the fixture snapshot, and every listed private file blob decrypts and authenticates.

**Failure variants** (all must record no restorable recovery point):

| Injection | Command | Expected |
|---|---|---|
| Unauthorized creation | repeat Scenario 1 with `$TOKEN_VIEW` | `403 PERMISSION_DENIED`; no operation; no scope detail; `backup.denied` event |
| Decline | `POST /backup-confirmations/{id}/decline` | `Declined`; no operation; no recovery point |
| Corrupt artifact | `npm run test:recovery --workspace backend -- --case tampered-artifact` | `Failed` with `integrity_failed`; eligibility `integrity_failed` |
| Truncated artifact | `... --case truncated-artifact` | `Failed`; eligibility blocked |
| Capture killed | `... --case kill-during-capture` | `Interrupted`; staged artifacts unsealed and discarded; nothing selectable |
| Approved file changes during capture | `npm run test:recovery -- --case file-mutated-during-capture` | Recovery point contains exactly the snapshot file set; group count/byte/digest evidence matches; no half-written or post-snapshot file |
| Approved file unreadable at enumeration | `... --case file-unreadable` | `Failed` with `integrity_failed`; no eligible recovery point |

## Scenario 2 — Duplicate and concurrent submissions (SC-004, SC-005)

```bash
# 100 submissions of the same confirmed intent with one idempotency key
npm run test:concurrency --workspace backend -- --case duplicate-intent-100

# Two different authorized users, same context, overlapping requests
npm run test:concurrency --workspace backend -- --case competing-captures

# Restore requested while a capture is active
npm run test:concurrency --workspace backend -- --case capture-vs-restore
```

**Expected**: exactly one operation and one terminal outcome for the repeated intent; competing requests yield one active operation and one `409 CONFLICT_ACTIVE_OPERATION` with no partial state; a restore overlapping an active capture does not execute and does not change target state. The exclusion is visible directly: `SELECT count(*) FROM operation_slot WHERE context_id = $CONTEXT_ID` is never greater than 1, and both operation tables together never contain two non-terminal rows in `validating`, `in_progress`, or `verifying`.

## Scenario 3 — Restore a valid recovery point (SC-003)

```bash
# 1. Record the current generation, then mutate fixture data so restoration is observable
npm run fixtures:snapshot-hash --workspace backend > /tmp/pre-restore.hash
npm run fixtures:mutate --workspace backend

# 2. Prepare the confirmation: eligibility, retention, impact, target, reason
curl -s -X POST localhost:3000/api/v1/settings/restore-confirmations \
  -H "Authorization: Bearer $TOKEN_RESTORE" -H 'Content-Type: application/json' \
  -d '{"recoveryPointId":"'$RP_ID'","reason":"Restore after fixture corruption drill"}' | jq

# 3. Execute the confirmed restoration
curl -s -X POST localhost:3000/api/v1/settings/restore-operations \
  -H "Authorization: Bearer $TOKEN_RESTORE" -H 'Content-Type: application/json' \
  -H "Idempotency-Key: $(uuidgen)" -d '{"confirmationId":"'$RESTORE_CONF'"}' | jq

# 4. Poll to a terminal state, then prove the live generation matches the point
curl -s localhost:3000/api/v1/settings/restore-operations/$ROP_ID \
  -H "Authorization: Bearer $TOKEN_RESTORE" | jq '{state, verification, activatedAt}'
npm run fixtures:snapshot-hash --workspace backend > /tmp/post-restore.hash
diff /tmp/pre-restore.hash /tmp/post-restore.hash

# 5. Prove the live generation serves restored records and files, not only the staged copy
npm run fixtures:read-through --workspace backend -- --live
```

**Expected**: terminal `Succeeded` with `verification.result = selected_point_verified`; the pre-restore hash equals the post-restore hash across records and files (complete scope, not a subset); `active_generation` points at the staged database and file prefix; post-restore equality evidence rows are `passed`; the live read-through returns records and private files from the activated generation after the pool recycled; `restore.succeeded` audit event exists with the reason.

## Scenario 4 — Restoration is refused when it must be (SC-001, SC-002)

| Case | How to produce it | Expected |
|---|---|---|
| No restore capability | Use `$TOKEN_VIEW` | `403 PERMISSION_DENIED`; no confirmation facts; no state change |
| Confirmation not provided | Skip the confirmation call | No operation; no target change |
| Permission revoked after confirmation | `npm run auth:revoke -- --token $TOKEN_RESTORE` between steps 2 and 3 | Execution denied; no target change; `restore.denied` |
| Expired retention | `npm run policy:set-retention -- --expired-before=<capturedAt>` then re-read the point | Retention `expired`, eligibility `expired`, restore blocked at confirmation with `422 RECOVERY_POINT_INELIGIBLE`; capture outcome still `Succeeded` |
| Tampered point | `npm run test:recovery -- --case restore-tampered-point` | Blocked before target change with `integrity_failed` |
| Incompatible version | `npm run test:recovery -- --case migration-mismatch` | Blocked with `INCOMPATIBLE_VERSION`; nothing staged as active |
| Stale confirmation | Wait for or force expiry, then execute | `410 CONFIRMATION_EXPIRED`; no operation |
| Changed facts | `npm run policy:bump-scope-version` after confirmation, then execute | `410 CONFIRMATION_INVALIDATED`; no operation |

## Scenario 5 — Interruption and `Recovery Required` (SC-004)

```bash
# Kill the restore worker mid-staging and again between activation and post-verification
npm run test:recovery --workspace backend -- --case kill-during-staging
npm run test:recovery --workspace backend -- --case kill-between-activation-and-verification
```

**Expected**:
- `kill-during-staging`: terminal `Interrupted` with `verification.result = pre_restore_verified`; writes are accepted again; active generation unchanged.
- `kill-between-activation-and-verification`: the operation does **not** report success. If the selected point verifies, `Succeeded`; if the pre-restoration generation verifies, `Failed` with rollback; if neither verifies, state is `Recovery Required`, `recovery_lock.locked = true`, and all writes plus new backup/restore requests return `423 RECOVERY_REQUIRED`.

```bash
# Confirm the lock blocks everything it must
curl -s -o /dev/null -w '%{http_code}\n' -X POST localhost:3000/api/v1/fixtures/writes -H "Authorization: Bearer $TOKEN_CREATE"
# Expected: 423 while locked

# Authorized recovery: verifies one complete state, then releases the lock
npm run restore:recover --workspace backend -- --operation $ROP_ID --choose pre-restore
```

**Expected for recovery**: the script verifies the chosen generation with the full suite before releasing the lock; appends `restore.recovered`, `recovery.lock_released`, and a terminal outcome event; the operation leaves `Recovery Required` for `Failed` or `Interrupted` (never `Succeeded`); the lock row records `released_at`; write access returns.

## Scenario 6 — Audit behavior (SC-006)

```bash
# Walk a full create + restore, then read protected history
curl -s "localhost:3000/api/v1/settings/backup-audit-events?operationId=$OP_ID" \
  -H "Authorization: Bearer $TOKEN_AUDIT" | jq '.items[] | {action, outcome, reasonCode, correlationId}'

# Denied audit read must itself be audited and disclose nothing
curl -s localhost:3000/api/v1/settings/backup-audit-events -H "Authorization: Bearer $TOKEN_VIEW"

# Audit-writer failure must prevent a recorded success and raise one alert
npm run test:audit --workspace backend -- --case audit-writer-unavailable
```

**Expected**: every request, confirmation, decline, start, material transition, denial, conflict, integrity failure, interruption, recovery-required outcome, and terminal outcome has an event; payloads validate against `audit-event.schema.json` and contain no record data, file names, paths, keys, or tokens; the unauthorized read returns `403` with no existence signal and produces `audit.access_denied`; with the writer failing, the operation does not commit as started or succeeded, the caller receives `HISTORY_UNAVAILABLE`, and exactly one correlated alert appears in the API log (`jq` the structured log by `correlationId`).

**History survival**: after running Scenario 3 (restoring an older point), re-read the same event set. Every event that existed before the restore, the restore's own events, and any later events must still be present and unchanged; operation records must still reference the activated generation. A missing or rewritten event is a release blocker (FR-019, FR-022).

Verify immutability directly:

```bash
docker compose exec postgres psql -U lms -d lms_control -c "UPDATE audit_event SET outcome='succeeded' WHERE id='$EVENT_ID';"
# Expected: ERROR raised by the append-only trigger
docker compose exec postgres psql -U lms -d lms_control -c "DELETE FROM audit_event WHERE id='$EVENT_ID';"
# Expected: ERROR raised by the append-only trigger
```

## Scenario 7 — Empty, unavailable, and accessible states (SC-008, SC-009)

```bash
npm run fixtures:clear-recovery-points --workspace backend   # true empty state, no placeholders
npm run e2e --workspace frontend -- --project=chromium --grep "backup restore states"
npm run e2e --workspace frontend -- --project=chromium --grep "backup restore keyboard"
```

**Expected**: an empty list is shown as a true empty state with a permitted path to create a backup and no fabricated rows; with the control database stopped, the UI shows an explicit unavailable state with a safe retry and never presents stale data as current; every create, confirm, restore, status, failure, and history journey completes by keyboard with visible focus, programmatic names, associated errors, and state labels that do not rely on color alone (each state also renders its text label).

## Scenario 8 — Scheduled restoration exercise (Constitution IX)

Run at the cadence defined by approved operational policy and after any material storage change:

```bash
# Full exercise against a production-like copy; writes result to the release evidence file
npm run exercise:restore --workspace backend -- --record-to ../docs/verification/backup-restore-release.md
```

**Expected record**: recovery-point identity and capture time, scope-policy version, environment, capture duration, restore duration, every integrity check result, post-restore equality result, and the operator. A failed exercise blocks release of changes to the backup or storage path.

## Cleanup

```bash
npm run fixtures:reset --workspace backend
docker compose down -v          # destroys local app, control, and artifact data
```

## Troubleshooting

| Symptom | Likely cause | Action |
|---|---|---|
| `SCOPE_UNAVAILABLE` on confirmation | Approved scope policy missing, unreadable, or version unknown | Restore the approved policy artifact; the feature will not guess inventory |
| `POLICY_UNAVAILABLE` on list | Retention adapter unreachable | Items show eligibility-unknown and cannot be restored; fix the adapter, do not bypass |
| Restore blocked with `INCOMPATIBLE_VERSION` | Captured migration version differs from the target | Use a recovery point captured at the expected version; never patch the manifest |
| `423 RECOVERY_REQUIRED` after an interrupted restore | Neither candidate state was verifiable | Follow `docs/runbooks/backup-restore-recovery.md`; do not delete the lock row manually |
| Staged database left behind after a failed test | Test crashed before cleanup | `npm run test:recovery:cleanup`; staged databases are never active generations |
| `pg_dump` not found in container | Runtime image missing PostgreSQL client binaries | Rebuild the backend image; the deployment prerequisite is recorded in `plan.md` |
