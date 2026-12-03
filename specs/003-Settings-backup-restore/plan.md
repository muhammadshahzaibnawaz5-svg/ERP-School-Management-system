# Implementation Plan: Backup and Restore

**Branch**: `003-Settings-backup-restore` | **Date**: 2026-12-03 | **Spec**: [spec.md](./spec.md)

**Input**: Feature specification from `/specs/003-Settings-backup-restore/spec.md`

**Scope gate**: This plan implements only `SET-01` (Backups & restore) via `modules.md` FR-56 ("Create backups and restore them through controlled procedures"). No `Requirements.md` amendment is assumed or required. Automated schedules, retention configuration, storage-provider choice, download/upload, selective or per-record restore, deletion, disaster-recovery failover, and second-approver workflows remain out of scope and are not planned.

## Summary

Deliver a server-authoritative, manually operated backup and restoration capability for the single school context of a deployment. Authorized users request a complete recovery point, deliberately confirm the displayed inventory, and follow the operation to a verified outcome. Restore-authorized users select an eligible recovery point, state a reason, personally confirm the exact impact, and restore it so that the context is either wholly at the selected recovery point, wholly at the pre-restoration state, or locked in `Recovery Required`.

The technical approach: capture PostgreSQL records and private files under **one exported database snapshot**, write **AES-256-GCM envelope-encrypted artifacts** with a **signed manifest of SHA-256 digests and per-table row counts**, and restore into a **staged database and file generation** that is verified and then activated by a single pointer flip in a **control database that is never itself backed up or restored**. All operations, confirmations, eligibility facts, the active-generation pointer, the recovery lock, and the append-only audit trail live in the control plane, so a restoration cannot erase its own evidence or the history of later operations.

## Technical Context

**Language/Version**: TypeScript 5.x on Node.js 24 LTS (API and worker); React 19 + TypeScript 5.x (Settings UI).

**Primary Dependencies**: NestJS 11, Prisma 6 (two clients: application data and control plane), PostgreSQL 16, Zod, Pino, `pg_dump`/`pg_restore`/`pg_restore --list` (client version 16, shipped in the runtime image), Node `crypto` (AES-256-GCM, SHA-256, Ed25519), an approved secret-manager/KMS adapter for KEK custody and rotation, React 19, Vite 7, TanStack Query, React Hook Form, Radix UI primitives, i18next, Vitest, Supertest, Testcontainers, Playwright, OpenAPI validation. Row-level database access stays inside Prisma; the dump/restore path uses the PostgreSQL client binaries through one audited adapter.

**Storage**:
- **Application database** (`lms_app`): the school's persistent records that are inside the approved backup inventory.
- **Control database** (`lms_control`): backup operations, recovery points, restore operations, confirmation records, integrity evidence, audit events, the active-generation pointer, and the recovery lock. **Excluded from every backup and never replaced by a restore.**
- **Artifact store**: immutable, non-public storage addressed by recovery-point identity. Encryption is applied by the feature before the artifact leaves the process, so store-level encryption is defence in depth rather than the control.

**Testing**: Vitest unit and domain tests; Testcontainers for two PostgreSQL 16 instances/databases (app + control) plus a temporary artifact-store directory; Supertest for API, authorization, concurrency, and audit contracts; injected fault adapters for encryption, digest, audit-writer, and process-kill interruption; Playwright for keyboard, focus, non-color, and state-recognition journeys. Provider selection is an approved-operations dependency, not a test-only variable.

**Target Platform**: Linux container runtime (API + worker) with managed PostgreSQL 16 and managed immutable object storage in deployment; Windows/macOS developer machines via Docker Compose.

**Project Type**: Web application (REST API + SPA) delivered as the npm-workspaces modular monolith established by `specs/001-roles-permissions/plan.md`.

**Performance Goals** (delivery checks, not new product requirements): status and eligibility reads p95 ≤ 300 ms; confirmation-fact assembly p95 ≤ 500 ms; capture throughput ≥ 25 MB/s of compressed artifact bytes on the reference host; post-restore verification within 1.5× the capture duration for equal data volume. Recovery objectives and backup frequency remain policy-owned and are not defined here.

**Constraints**:
- Exactly one active operation per school context; overlapping operations are rejected, never queued silently.
- Restore cutover must be all-or-nothing inside the control plane, and no application connection may serve a mixed generation.
- No secrets, keys, connection strings, private file contents, or row data in logs, audit events, API responses, or error messages.
- Artifacts are append-only: no feature endpoint deletes, edits, or replaces a sealed recovery point.
- Backed-up inventory membership is read from the approved scope policy, never from the request body.
- Works with zero external network access during capture and restore.

**Scale/Scope**: Planning assumption for one school branch: ≤ 6,000 students, ≤ 400 staff, ≤ 5 academic sessions, ≤ 150,000 document files, ≤ 40 GB total in scope. These figures bound verification fixtures and are recorded as an assumption to confirm against approved operational policy before release; they do not create product scope.

## Constitution Check

*GATE: evaluated before Phase 0 research and re-evaluated after Phase 1 design.*

| Principle | Pre-research gate | Evidence / planned enforcement |
|---|---|---|
| I. Requirements authority and traceability | PASS | Behavior maps only to SET-01 and FR-56; every task will cite an FR or a named constitutional safeguard. Inventory, retention, objectives, and provider stay dependencies. |
| II. Module ownership and separation | PASS | `backup-restore` owns operations, confirmations, eligibility and verification; `artifacts` owns encrypted storage; `policy` adapters own scope and retention reads; `control-plane` owns pointer/lock; existing `audit`, `authorization`, `identity` remain their owners. No cycle: API → application → domain/adapters; adapters never call the API. |
| III. Least-privilege access control | PASS | Four separate capability slots, deny-by-default, current-context evaluation at every protected step; no role or permission definition is added. |
| IV. Authentication and authorization enforcement | PASS | Existing authenticated principal; server-side guard on every endpoint; execution-time re-check from persisted state, not request claims. |
| V. Privacy and secure data handling | PASS | Metadata-only responses, encrypted artifacts, envelope keys in the approved secret manager, safe Problem Details, no row or file content in audit/logs, redacted command output. |
| VI. Immutable auditability | PASS | Append-only `audit_event` in the control DB with owner-only trigger blocking `UPDATE`/`DELETE`; audit writes are transactional with the transition they prove; recovery points are sealed and undeletable through the feature. |
| VII. Validation and duplicate prevention | PASS | Zod boundary schemas plus database constraints; unique idempotency keys and one `operation_slot` row per context for execution exclusion; advisory lock for cross-instance serialization; negative and race tests. |
| VIII. Test-first verification | PASS | Domain state-machine and eligibility units first, then integration/authorization/concurrency/interruption/audit suites, then Playwright journeys; each acceptance scenario maps to a level. |
| IX. Reliability, recovery, observability | PASS | Staged restore + verified pointer flip eliminates mixed state; `Recovery Required` write block; structured correlated logs; one privacy-safe alert per evidence failure; restore exercises are specified and evidenced. |
| X. Accessible, localizable interfaces | PASS | Keyboard, focus, programmatic names, associated errors, non-color state cues, externalized strings, existing date/time and language rules; no new localization behavior. |

No gate fails, so no exception is required. `Requirements.md` is not modified.

## Design Overview

### Planes and ownership

| Component | Accountable owner | Owns | Explicitly does not own |
|---|---|---|---|
| `backup-restore` domain | Settings module lead (Backend) | Operation state machines, confirmation binding, eligibility derivation, scope summary, failure classification | Storage mechanics, retention periods, inventory entries |
| `backup-restore` application | Settings module lead (Backend) | Use cases: request/confirm/decline/execute capture and restore, list, status | Authorization decisions, audit storage |
| `artifacts` adapter | Platform storage owner | Encrypted write/read, sealing, digest computation, manifest signing, key retrieval | Arbitrary deletion, browsing of contents, key custody policy |
| `capture` adapter | Settings module lead (Backend) | `pg_dump` under an imported snapshot, file enumeration and streaming | Inventory definition |
| `restore` adapter | Settings module lead (Backend) | Staged database restore, staged file materialization, verification queries | Activating generations, policy decisions |
| `policy` adapters | Operations policy owner | Read-only approved scope policy and retention/eligibility evaluation | Configuration UI or period editing |
| `control-plane` repository | Platform data owner | Operations, confirmations, pointer, recovery lock, evidence rows | Application data |
| existing `audit` | Security and audit owner | Append-only event persistence and restricted read | Retention configuration, event deletion |
| existing `authorization` | Identity and access owner | Capability grants for the current school context | Capability definitions added by this feature |
| existing `observability` | Platform operations owner | Logs, metrics, privacy-safe alerts | Product-facing notifications |

### Capture path

1. Open a `REPEATABLE READ` read-only transaction, detect the current migration version, and export a snapshot (`pg_export_snapshot()`).
2. Run `pg_dump --snapshot=<id> --format=custom --compress=zstd` for the approved record inventory into a staged artifact; enumerate approved private-file groups and stream each file while the exporting transaction stays open so records and files share one recovery point.
3. Encrypt each staged artifact with a fresh AES-256-GCM data key, wrapped by the approved KEK, with associated data binding operation identity, artifact role, and format version.
4. Compute SHA-256 and byte length per artifact; compute per-table row counts and content digests and per-file-group count, bytes, and plaintext digest from the same snapshot; assemble the manifest and sign it with the deployment signing key.
5. Seal the recovery-point prefix as write-once, verify the sealed artifacts by re-reading and re-hashing them, persist `IntegrityEvidence`, and only then mark the operation `Succeeded`.

The exporting transaction and any in-flight normal writes do not block each other; a successful recovery point is one coherent snapshot, not a mixture of moments (FR-006).

### Restore path and truthful outcomes

1. Revalidate permission, confirmation binding, eligibility, integrity, compatibility, scope, target and conflicts immediately before work.
2. Create a **staged generation**: a new database `lms_restore_<op>` on the same PostgreSQL cluster restored with `pg_restore`, and a new artifact-store prefix for files.
3. Verify the staged generation: manifest signature, per-artifact digests, row counts and content digests, referential-integrity check, migration-version equality, and full file digest re-computation.
4. In one control-database transaction: record verification evidence, write the terminal audit event, and flip `active_generation` from `(app_generation_n, files_generation_n)` to `(restore_op_db, restore_op_prefix)`.
5. Recycle the application connection pool so every subsequent connection resolves the active generation; the process re-reads the pointer at pool acquisition and refuses to serve traffic when the pointer and the connected database disagree.
6. Re-verify from the live, post-flip generation. Only then is the operation `Succeeded` and normal use released. If step 3 or step 6 fails and the pre-restoration generation is proven intact, activation is rolled back and the operation is `Failed` (or `Interrupted`); otherwise the context enters `Recovery Required`.

**Why not restore in place or rename schemas:** PostgreSQL cannot retarget a `pg_dump` restore into a different schema, so a schema-rename cutover would require rewriting dumps or hand-built tables, both of which risk silent partial data. Staging a complete database and flipping a pointer is the smallest design that makes "one complete authoritative state" mechanically true.

### Failure and recovery matrix

| Failure point | Required outcome | Evidence |
|---|---|---|
| Validation, permission, conflict before capture | `Rejected`; no recovery point | Audit event with safe reason code |
| Capture process killed or host lost | `Interrupted`; partial staged artifacts discarded and unsealed | Audit event `capture.interrupted` |
| Digest, row-count, or readability check fails | `Failed`; artifacts sealed as non-restorable or discarded | `IntegrityEvidence` with failing check code |
| Encryption or key-wrap failure | `Failed`; no plaintext persisted beyond the staging temp directory, which is wiped | Audit event; no key material logged |
| Key provider unavailable, key unknown, or key retired | `Failed` before capture or before target change; restore of affected points blocked as ineligible | Safe failure code; key id only, never key material |
| Audit writer unavailable at a transition | Transition does not commit; operation surfaces `history-unavailable` | One correlated operational alert |
| Confirmation facts change (permission, policy version, scope, eligibility) | `Declined`/`Rejected` with `confirmation.invalidated`; no state change | Audit event records fact-key change, not values |
| Restore staging or staging verification fails | `Rejected`/`Failed`; active generation unchanged; normal use continues on the intact pre-restoration generation | Audit event; staged generation cleaned up |
| Failure after activation begins but pre-restoration generation verifies intact | Roll pointer back; `Failed`; normal use resumes on the verified pre-restoration state | Audit event `restore.rolled_back` |
| Failure with neither candidate state verifiable | `Recovery Required`; all affected writes and new backup/restore requests blocked | Audit event + alert; lock row in control DB |
| Recovery verification later proves one complete state | Lock released only by the authorized recovery procedure, with its own audit event | Runbook `docs/runbooks/backup-restore-recovery.md` |

### Audit behavior

- One control-database transaction covers each material transition plus its audit row(s); a failed audit insert rolls the transition back (FR-021).
- Event types: `backup.requested`, `backup.confirmed`, `backup.declined`, `backup.started`, `backup.transitioned`, `backup.succeeded`, `backup.failed`, `backup.interrupted`, `backup.rejected`, `backup.denied`, `restore.requested`, `restore.confirmed`, `restore.declined`, `restore.started`, `restore.transitioned`, `restore.succeeded`, `restore.failed`, `restore.interrupted`, `restore.rejected`, `restore.denied`, `restore.recovery_required`, `restore.recovered`, `recovery.lock_released`, `audit.access_denied`, `audit.history_viewed`.
- Payload is restricted to actor, action, timestamp, context, operation/recovery-point identity, scope-policy version reference, reason, outcome, and a safe failure code; never secrets, keys, paths, SQL, row counts of private content beyond the approved summary, or file contents.
- `UPDATE`/`DELETE` on audit rows is blocked by trigger for the application role; the feature exposes no mutation path; audit-history reads require their own capability and are themselves audited.
- Control-plane audit and operation records are outside every backup and restore target, so a cutover cannot rewrite, remove, or roll back the history that proves it. An integration test restores an older point and asserts that all prior, current, and subsequent events remain present and unaltered (FR-019, FR-022, Constitution VI).
- Retention of audit evidence follows the platform policy, not this feature.

### Operational contracts consumed, not defined

- **Scope policy**: versioned inventory of record groups and private-file groups, with human-readable labels, produced by an approved external process. Missing, unreadable, or version-unknown policy blocks capture and restore (`scope.unavailable`) rather than falling back to a guess.
- **Retention policy**: read-only evaluation of a capture timestamp into `{status: eligible | expiring | expired, expiresAt}` plus a policy version. Expiry is re-evaluated on every read and immediately before execution; it never rewrites the capture outcome.
- **Storage controls**: immutability, encryption-at-rest, access control, monitoring, and disposal are approved operational policy. This feature only requires an append-only, non-public, integrity-verifiable store and enforces sealing at the application layer.
- **Recovery objectives and exercise cadence**: policy-owned; `quickstart.md` provides the runnable exercise used to produce the required evidence. A release gate task records the approved policy reference, owner, and review date rather than assuming one exists.
- **Inventory exclusions**: the approved scope policy must explicitly list control-plane and audit storage as exclusions, because those records are not needed to restore school-context consistency and must survive restoration. The exclusion is an inventory decision recorded by the policy owner and referenced by this plan; it is not an implementation choice.

### Operational defaults (not product settings)

- Confirmation lifetime defaults to **15 minutes** and the operation-slot lease to **30 minutes**. Both are deployment-configured operational defaults with an approval note, not user-facing policy configuration, and neither is exposed in the UI.
- A stale slot lease is reconciled to `Interrupted` for capture, or to the truthful restore outcome for restore, before the slot is released.

### Success-criterion measurement (SC-007, SC-008)

Neither criterion is satisfiable by functional tests alone, so the plan defines the pass/fail method required by Constitution I:

- **Participants**: 12 representative authorized users per run, drawn from at least two roles holding the tested capability, none involved in building the feature.
- **SC-007**: each participant, using valid prepared data, creates a backup and separately prepares and confirms a restoration on the first attempt. Interaction time is measured from the confirmation screen becoming interactive to the execution request, excluding processing time; the median across participants MUST be ≤ 2 minutes, and at least 11 of 12 (90%) MUST complete without facilitator correction.
- **SC-008**: each participant is shown each of the ten state labels in a fixed, randomized order and must name the meaning and the offered next action from the rendered status; at least 11 of 12 MUST answer correctly on first response, with no color-only cues available.
- **Evidence**: results, timings, script version, and instrument are recorded in `docs/verification/backup-restore-usability.md` (T107).

## Project Structure

### Documentation (this feature)

```text
specs/003-Settings-backup-restore/
├── plan.md              # This file
├── research.md          # Phase 0 output
├── data-model.md        # Phase 1 output
├── quickstart.md        # Phase 1 output
├── contracts/           # Phase 1 output
│   ├── backup-restore.openapi.yaml
│   ├── backup-manifest.schema.json
│   ├── audit-event.schema.json
│   └── scope-policy.schema.json
├── checklists/requirements.md
└── tasks.md             # Task list (/speckit.tasks output)
```

### Source Code (repository root)

```text
docker-compose.yml                              # PostgreSQL 16 (app + control DBs), local artifact volume
backend/
├── package.json
├── tsconfig.json
├── prisma/
│   ├── schema.prisma                            # application data model (existing + future modules)
│   └── migrations/
├── prisma-control/
│   ├── schema.prisma                            # control-plane model, never in backup scope
│   └── migrations/0001_backup_restore/migration.sql
├── src/
│   ├── main.ts
│   ├── app.module.ts
│   ├── settings/
│   │   └── backup-restore/
│   │       ├── api/                             # controllers, DTOs, Problem Details mapping
│   │       ├── application/                     # use cases, confirmation service, progress reporter
│   │       ├── domain/                          # state machines, eligibility, scope summary, failure codes
│   │       ├── capture/                         # snapshot export, pg_dump runner, file enumerator
│   │       ├── restore/                         # staged restore, verification runner, cutover
│   │       ├── integrity/                       # digests, manifest build/verify, signature
│   │       ├── artifacts/                       # encrypted writer/reader, sealing, store adapter
│   │       ├── policy/                          # scope-policy and retention adapters
│   │       ├── control/                         # pointer, recovery lock, operation repositories
│   │       └── backup-restore.module.ts
│   ├── audit/                                   # existing append-only writer (reused)
│   ├── authorization/                           # existing policy guard (reused)
│   ├── identity/                                # existing principal adapter (reused)
│   ├── observability/                           # structured logs, metrics, alerts
│   └── persistence/                             # Prisma clients, pool recycling hook
├── Dockerfile                                   # runtime with PostgreSQL 16 client binaries
├── scripts/
│   ├── dev-harness.ts                           # fixtures, policy, and auth commands for validation
│   ├── dev-keys.ts                              # development signing key and KEK generation
│   ├── restore-exercise.ts                      # recorded restoration exercise
│   ├── restore-recovery.ts                      # authorized recovery verification and lock release
│   └── verify-recovery-point.ts                 # operator verification CLI
└── test/
    ├── unit/
    ├── integration/
    ├── authorization/
    ├── concurrency/
    ├── recovery/
    ├── audit/
    ├── contract/
    └── performance/
frontend/
├── src/
│   ├── features/settings/backup-restore/
│   │   ├── components/                          # status badge (non-color), confirmation dialog, scope summary
│   │   ├── pages/                               # recovery-point list, operation detail, audit history
│   │   └── hooks/
│   ├── components/
│   ├── lib/
│   └── i18n/
└── e2e/
docs/
├── backup-restore.md                            # user-facing procedure and state/eligibility reference
├── runbooks/backup-restore-recovery.md          # Recovery Required verification and release
├── security/backup-restore-review.md            # redaction, keys, sealing, denial payload review
└── verification/
    ├── backup-restore-release.md                # exercise evidence, digests, scenario results
    ├── backup-restore-usability.md              # SC-007/SC-008 protocol and results
    ├── backup-restore-policy-gate.md            # approved operational policy references
    ├── backup-restore-scope-audit.md            # SC-010 review evidence
    └── backup-restore-traceability.md           # FR/SC to test evidence
```

**Structure Decision**: Follow the modular monolith from `001-roles-permissions/plan.md`. The backup-restore feature is one NestJS module under `settings/`, with adapters for capture, restore, artifacts, integrity, policy, and control separated so each can be fault-injected and tested independently. The control plane uses a second Prisma schema and database because audit evidence, operation records, the active-generation pointer, and the recovery lock must survive the data being replaced; keeping them in the restored database would delete the history a restore is required to preserve.

### Capability wiring (dependency, not product scope)

| Protected action | Capability slot consumed | Notes |
|---|---|---|
| Read recovery points, operations, own-progress | `backup.view` | No audit history |
| Create a backup | `backup.create` | Includes own-operation status only |
| Execute a restoration | `restore.execute` | Re-checked at execution and at cutover |
| Read protected audit history | `audit.view` | Denial itself audited |

Slots are wiring aliases used by this module; they map to existing authorization-catalog grants owned by the Roles & Permissions feature. They are not new permission definitions, identifiers exposed to administrators, or role changes, and this plan adds no role, permission-definition CRUD, or administration UI. Absent catalog mapping, every call is denied (FR-001, FR-003).

**Canonical terminology** (to avoid drift across artifacts): *recovery point* for the immutable captured result, *backup operation* and *restoration operation* in prose with `backup_operation` and `restore_operation` in storage, *approved inventory* for the set of in-scope groups, and *scope policy* for the artifact that publishes it. "Restore operation" is a synonym for restoration operation only in UI copy.

## Validation and Test Strategy

| Area | What is proved | Level |
|---|---|---|
| State machines | Only valid transitions commit; terminal states are exclusive; `Declined`/`Rejected` create no recovery point | Unit + database constraint tests |
| Confirmation binding | Fact-key change (permission, policy version, scope, eligibility) invalidates confirmation; single use; expiry | Unit + integration |
| Duplicate prevention | Same confirmed intent 100× yields one operation; concurrent duplicate requests lose safely | Concurrency (real advisory lock) |
| Non-overlap | Overlapping capture/restore pairs never execute concurrently; the slot lease reconciles a dead worker without leaving a mixed state | Concurrency |
| Authorization | Allow and deny for all four capabilities, including revocation between confirmation and execution | Authorization matrix |
| Privacy | Responses, logs, audit, and errors contain no row data, paths, keys, or secrets | Contract + negative tests |
| Capture consistency | Rows change during capture; resulting counts/digests match one snapshot | Integration with concurrent writer |
| Integrity | Tampered artifact, truncated artifact, mismatched row count, file-group count/digest mismatch, wrong signing key, and retired key each block eligibility | Integration with fault injection |
| File consistency | Files added, replaced, or deleted during capture yield exactly one snapshot file set; an unreadable approved file fails completeness | Integration with concurrent file writer |
| Interruption | Worker kill during capture and during staged restore yields non-success and correct terminal state | Recovery tests with process control |
| Cutover | Pointer flip activates exactly one generation; pool recycles; mixed generation is impossible; records and private files are read back through the live pool from the activated generation | Integration + Playwright |
| History survival | Restoring an older point leaves every prior, current, and subsequent audit event and operation record intact and unaltered | Integration with audit assertions |
| Immutability surface | No route can edit, replace, or delete a sealed recovery point; adapter exposes no delete/overwrite/rename | Authorization + contract tests |
| Recovery Required | Lock blocks writes, backup, and restore; authorized recovery releases only after verification | Recovery + authorization |
| Audit atomicity | Audit-writer failure prevents false success and raises one alert, on both capture and restore/cutover paths | Fault-injected audit tests |
| Key management | Rotation works; unknown, retired, or unavailable keys fail closed; no key material in errors or logs | Integration |
| Presentation | Dates, times, numbers, labels, and failure text follow existing approved formatting and language rules | Integration + manual review |
| Contracts | OpenAPI and JSON schemas validate all payloads; unknown fields rejected | Contract tests |
| Accessibility | Keyboard-only create/restore/status/history, visible focus, associated errors, non-color state cues | Playwright + manual screen-reader review |
| Retention | Expired and expiring recovery points are labelled and blocked from restore; capture outcome unchanged | Unit + integration |
| Restore exercise | Documented cadence run produces recorded completeness/readability/consistency evidence | Operational exercise in `quickstart.md` |
| Usability | SC-007 first-attempt completion and median interaction time; SC-008 state recognition rate | Scripted study with 12 representative users |
| Policy gate | Approved inventory, retention, RPO/RTO, execution windows, and exercise cadence exist, with owner and review date | Release gate evidence |
| Scope audit | Zero assumed providers, schedules, retention periods, deployment platforms, inventories, or recovery objectives | SC-010 review against artifacts, UI copy, and config |

## Complexity and Trade-offs

No constitution violation requires justification; the design deliberately avoids extra infrastructure (no queue, no cache, no external workflow engine) and uses the existing PostgreSQL instance and audit boundary.

| Decision | Why it is the simplest sufficient option | Rejected alternative |
|---|---|---|
| Second (control) database | Preserves audit trail, operation history, lock, and pointer across data replacement | Same database: a restore would erase its own evidence and the pointer it depends on |
| Staged database + pointer flip | Makes "one complete authoritative state" enforceable and verifiable | In-place restore: cannot rule out mixed state; schema rename: `pg_restore` cannot retarget a schema without rewriting dumps |
| `pg_dump` custom format under an exported snapshot | Built-in, consistent, version-checkable, no extra service | Physical backup + WAL: cluster-wide, not scope-addressable for a single recovery point; app-level NDJSON loader: custom restore logic is the highest-risk code here |
| AES-256-GCM envelope encryption in the feature | Protects artifacts from the store and from store-level reads; authenticates ciphertext | Store-side SSE only: trusts the store operator and its key handling for a control the constitution requires |
| PostgreSQL advisory lock + single `operation_slot` row | Serializes across instances and across both operation tables with no new dependency; a partial index in one table cannot exclude a concurrent restore | In-process mutex: unsafe with more than one API replica; Redis lock: new operational dependency |

**Operational impact**: the runtime image must contain PostgreSQL 16 client binaries and the deployment signing key/KEK access; captures consume database I/O and temporary disk sized for the staged artifact; restore requires temporary database-create privilege for the worker role. These are deployment prerequisites recorded in `quickstart.md`.

## Post-Design Constitution Re-check

| Principle | Post-design result | Design evidence |
|---|---|---|
| I. Traceability | PASS | Each component and contract maps to FR-001–FR-025 or SET-01; no provider, schedule, period, or inventory value is defined |
| II. Module ownership | PASS | Ownership table above; adapters are one-directional and individually replaceable |
| III. Least privilege | PASS | Capability slots, deny-by-default, no new roles; audit history separately gated |
| IV. AuthN/AuthZ | PASS | Execution-time revalidation and cutover-time revalidation; no trust in client claims |
| V. Privacy | PASS | Metadata-only contracts, encrypted artifacts, redacted runner output, no contents in audit |
| VI. Immutable auditability | PASS | Control-DB append-only events, transactional with transitions, undeletable through the feature, with an integration test proving history survives a restore of an older point |
| VII. Validation/duplicates | PASS | Two-layer validation, unique idempotency keys, single `operation_slot` per context, advisory lock |
| VIII. Test-first | PASS | Every acceptance scenario has an assigned test level above, including interruption and audit failure |
| IX. Reliability/recovery | PASS | Failure matrix defines a truthful outcome and evidence for every stage; recovery lock and runbook; policy gate records approved objectives and exercise cadence |
| X. Accessibility/localization | PASS | Dedicated UI tests and reuse of existing language/date conventions |

**Result**: all gates pass; planning may proceed to task generation.
