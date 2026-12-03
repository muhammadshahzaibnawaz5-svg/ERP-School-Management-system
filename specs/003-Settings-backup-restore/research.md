# Phase 0 Research: Backup and Restore

**Feature**: `003-Settings-backup-restore` | **Date**: 2026-12-03 | **Source scope**: SET-01 / FR-56

This record resolves every technical unknown in `plan.md`. Product behavior still traces only to SET-01; the decisions below are delivery mechanisms, not product scope. No provider, storage location, retention period, schedule, deployment platform, or inventory entry is chosen as product behavior.

## Inputs and unknowns carried into research

| Unknown | Resolution |
|---|---|
| How a "complete recovery point" becomes internally consistent while the system is in use | R1 |
| Backup artifact format and portability/version compatibility | R2 |
| What evidence proves completeness, readability, consistency, compatibility, and freedom from alteration | R3 |
| Encryption and key handling for records and private files | R4 |
| How artifacts stay immutable and undeletable through the feature | R5 |
| How restoration avoids a mixed prior/restored state | R6 |
| Where operation records, eligibility facts, and audit evidence live so a restore cannot destroy them | R7 |
| Duplicate prevention, non-overlap, and idempotency across API replicas | R8 |
| Confirmation binding, single use, and invalidation semantics | R9 |
| Retention eligibility without defining a retention period | R10 |
| Return-to-service gate and the `Recovery Required` lock | R11 |
| Audit consistency with the transition it proves | R12 |
| Contract shapes for lists, status, and audit history | R13 |
| Failure injection and deterministic test strategy | R14 |

## R1. Recovery-point consistency: one exported snapshot for records and files

**Decision**: Execute capture inside a single `REPEATABLE READ`, read-only transaction that calls `pg_export_snapshot()`; pass that snapshot identifier to `pg_dump --snapshot=<id>`, and enumerate/stream approved private files while the exporting transaction remains open. Commit/close the exporting transaction only after the file enumeration has captured the final file's identity and digest.

**Rationale**: PostgreSQL documents that `pg_dump` "makes consistent exports even if the database is being used concurrently" and that a `REPEATABLE READ` transaction exports a snapshot other sessions can import with `SET TRANSACTION SNAPSHOT`. The dump therefore reflects one instant, and keeping the exporting transaction open while files are read means a file deleted or replaced after capture began cannot silently disappear from a recovery point that claims completeness. FR-006 requires one coherent recoverable state even when sources change; this achieves it without stopping writes.

**Alternatives considered**:
- *Stop writes / maintenance mode during capture* — trivially consistent but violates the expectation that authorized work continues and creates an avoidable outage for a manual backup.
- *Capture tables one by one and files afterward* — can mix moments; foreign keys may not line up and a recovery point can be incomplete.
- *Physical base backup + WAL archiving* — consistent at cluster level but scope-unaddressable for a single school recovery point, requires archive infrastructure, and cannot be verified per-inventory.
- *Replica/snapshot volume backup* — depends on deployment topology, which the spec excludes.

## R2. Artifact format: `pg_dump` custom format plus content-addressed file blobs

**Decision**: One artifact set per recovery point, all encrypted and sealed:
1. `database.dump` — `pg_dump --format=custom --compress=zstd`, schema + data for the approved record inventory, produced from the exported snapshot.
2. `files/<sha256>` — one blob per approved private file, named by its digest so duplicate content is stored once and addressable by digest.
3. `manifest.json` — format version, scope-policy version, migration version, capture timestamps, dump/manifest artifact digests and lengths, per-table row counts and content digests, per-file-group counts and plaintext digests, encryption metadata (key-wrap algorithm, wrapped-key references), signer key id, and signature.

The artifact set is written under an operation-scoped staging prefix and sealed to a recovery-point-scoped prefix. Lists are served from control-plane metadata, never by enumerating storage.

**Rationale**: Custom format is a single portable file with a table-of-contents that `pg_restore --list` can inspect before any target state changes, which supports FR-008's readability/compatibility gate. Digest-named blobs make file verification and de-duplication simple and avoid exposing original filenames or paths in the artifact store. Manifest-first design keeps the feature's own metadata independent of any storage API.

**Alternatives considered**:
- *Application-level NDJSON row export* — requires a hand-written loader for constraints, sequences, identity columns, and ordering; the riskiest possible code path for the feature that must not produce partial state.
- *Plain SQL dumps* — larger, slower to verify, and schema-qualification rewriting is required if restored elsewhere; error-prone.
- *Directory format with `--jobs`* — faster for large databases but multiplies artifact count and complicates sealing; current scope assumption (≤ 40 GB) does not justify it.
- *Storing artifacts as database rows* — bloats the application database, mixes recovery data with the data under recovery, and offers no immutability.

## R3. Integrity evidence: layered, recomputable, and outcome-based

**Decision**: Treat eligibility as the AND of these checks, stored individually so a failure names its stage:
1. **Manifest authenticity** — Ed25519 signature over the canonical manifest verifies with the deployment signing public key.
2. **Artifact presence and readability** — the dump and manifest entries exist, byte lengths match, and SHA-256 recomputed from read ciphertext matches. Private file blobs are not listed individually; their presence and count are proven by the group checks below.
3. **Ciphertext authenticity** — the AES-256-GCM tag of every dump, manifest, and private file blob verifies with its authenticated associated data (recovery point, artifact role, format version), so a blob cannot be substituted between recovery points or roles.
4. **Dump readability** — `pg_restore --list` on the decrypted dump succeeds and its frozen TOC digest matches the manifest.
5. **Completeness** — per-table row counts and per-table content digests recomputed at capture and again at restore equal the manifest values, every scope-policy group is represented, and each file group's recomputed count, byte total, and plaintext digest match. File names are never needed for this comparison.
6. **Consistency** — foreign-key validation across the restored scope succeeds (`VALIDATE CONSTRAINT`-equivalent query set) and no NOT NULL/default expectations are violated.
7. **Compatibility** — manifest migration version equals the target application's expected version; a mismatch blocks restore before any change.
8. **Post-restore equality** — checks 5–6 run against the live generation after cutover and must pass before `Succeeded`.

**Rationale**: FR-006 and FR-008 require evidence "sufficient to verify completeness, readability, internal consistency, and detection of unintended alteration". Per-table content digests (ordered hash of row representations) detect alterations that row counts cannot. Signature protects the digests themselves, so tampering with both an artifact and its manifest entry is detected. Compatibility is a version equality rather than a heuristic, keeping it objective (Constitution I).

**Alternatives considered**:
- *`pg_verifybackup`* — designed for base backups with its own manifest; not applicable to a logical dump.
- *`pg_dump` exit code only* — proves the tool ran, not that the result is complete or unaltered.
- *Trusting store ETags* — storage-specific and not cryptographic; violates provider neutrality.
- *Row counts alone* — cannot detect modified values.

## R4. Encryption: envelope AES-256-GCM, keys from the approved secret manager

**Decision**: Per recovery point, generate a random 256-bit data key; encrypt each artifact as a GCM stream with a fresh 96-bit nonce, associated data binding operation/recovery-point identity, artifact role, and format version. Wrap the data key with the approved KEK (KMS or secret-manager-held key; environment-provided only for local development) and store only wrapped-key references and nonces in the manifest. Zeroize key material and plaintext staging files after sealing; delete staging plaintext on both success and failure paths.

**Rationale**: The constitution requires encrypted backups and approved key management, and the feature must protect artifacts even from someone with store-level read access. AEAD gives confidentiality and tamper detection in one primitive already available in Node's `crypto`, avoiding a new crypto dependency. Binding associated data prevents artifact substitution between recovery points. Storing only wrapped keys keeps the manifest safe to audit.

**Key lifecycle**: the KEK adapter supports rotation and retirement; artifacts record only a key id and wrapped key, so a retired key makes affected recovery points ineligible rather than unreadable by accident. Unknown, retired, or unavailable keys fail closed before capture sealing or restore activation.

**Alternatives considered**:
- *Store-side encryption only* — the store operator and its key policy become the sole control; insufficient for school data.
- *Single long-lived key for all artifacts* — blast radius grows without bound and rotation requires re-encryption of everything.
- *Third-party encryption tool or library* — extra supply-chain dependency for a primitive Node provides; no current need.
- *Plaintext artifacts plus separate checksum* — no confidentiality, and tampering is detectable only if the checksum file is also protected.

## R5. Artifact immutability: write-once prefix, sealed state, and no mutation surface

**Decision**: Artifacts are written once under a new prefix and then sealed by persisting a `sealed` state in the control plane with the final manifest digest. The artifact adapter exposes only `write-staged`, `seal`, and `read-verified`; there is no delete, overwrite, or rename operation reachable from any feature endpoint. Production storage is required to support object immutability/retention (WORM) at the bucket or prefix level; local development enforces sealing by making sealed prefixes read-only and by the same adapter contract.

**Rationale**: FR-023 requires recovery points to remain unchanged and offers no editing, replacement, or deletion. Immutability must not rest on UI absence; removing the capability from the adapter makes accidental deletion impossible to code without a contract change. Store-level WORM is defence in depth and satisfies the constitution's requirement that backups be access-controlled and retained per policy.

**Alternatives considered**:
- *Hide delete buttons only* — insufficient; any internal caller could still delete.
- *Soft-delete flag over mutable artifacts* — artifacts remain alterable, so evidence is not trustworthy.
- *Immutable database rows pointing at mutable storage* — metadata integrity without artifact integrity.

## R6. Restoration: staged generation plus verified pointer flip

**Decision**: Restore into a staged generation — a newly created database `lms_restore_<operation>` on the same PostgreSQL 16 cluster, loaded with `pg_restore`, plus a new artifact prefix for file blobs. Verify the staged generation completely, then activate it with one control-database transaction that sets the `active_generation` pointer, records verification evidence, and appends the terminal audit event. The API process re-reads the pointer when acquiring a pooled connection and recycles pools on pointer change; a connection whose database does not match the pointer is never used to serve requests.

**Rationale**: FR-014/FR-016 require that normal use resumes only when either the complete selected recovery point or the complete pre-restoration state is proven authoritative. A full database load plus a single-row pointer flip gives a mechanically all-or-nothing cutover with no rewriting of dumps. PostgreSQL cannot restore a dump into an arbitrary schema, so the in-place schema-rename approach would require either rewriting a custom dump or constructing tables by hand — both are exactly the silent-partial-data risks the spec forbids. The pre-restoration generation is retained untouched until verification completes, making rollback a second pointer flip.

**Alternatives considered**:
- *In-place overwrite of the live database* — interruption leaves a mixture; recovery would be guesswork.
- *Schema rename inside the live database* — requires dump rewriting or `CREATE TABLE ... LIKE` reconstruction (no foreign keys, sequences, or triggers), which is custom high-risk code.
- *Rename databases* — `ALTER DATABASE ... RENAME` cannot run in a transaction block and cannot rename the connected database, so cutover is not atomic.
- *Blue/green cluster* — disproportionate infrastructure for a manual single-context operation.
- *Restore into the same database under a different schema and switch `search_path`* — plausible, but still needs schema-retargeting and does not isolate WAL/sequence state.

## R7. Control plane separation: operations, audit, pointer, and lock live outside the restored scope

**Decision**: The control database (`lms_control`) owns backup operations, recovery points, restore operations, confirmation records, integrity evidence, audit events, `active_generation`, and `recovery_lock`. It is excluded from the approved backup inventory and is never a restore target. The application database contains only the school's business records and private-file metadata.

**Rationale**: If operations and audit lived in the application database, restoring an older recovery point would erase the record of the restoration itself, the audit trail of everything since capture, the eligibility facts, and the pointer needed to complete or reverse the cutover. That would violate FR-019 (append-only protected history for every attempt), FR-021 (evidence consistent with the transition), and FR-023 (history not rewritten). Separating the control plane also lets the pointer and lock be read by a process that is not connected to the generation being replaced.

**Verification consequence**: because the control plane is never a restore target, an integration test must restore an older point and assert that all prior, current, and subsequent audit events and operation records remain present and unaltered. Without that test the design's central safety claim is unproven.

**Alternatives considered**:
- *Same database, separate tables* — simplest schema-wise but fails the history and cutover requirements.
- *External audit service* — would require a new integration and still needs a local pointer/lock store.
- *Files on disk for pointer and lock* — not transactionally consistent with audit writes and unsafe across replicas.

## R8. Duplicate prevention, idempotency, and non-overlap

**Decision**: Three layers:
1. **Intent idempotency** — the client sends an `Idempotency-Key`; the server stores `sha256(capability + target context + scope-policy version + normalized confirmation facts + operation kind + idempotency key)` in a unique index. Repeated submissions return the existing operation, never a second one.
2. **Single active operation per context** — one `operation_slot` row per `context_id`, inserted with `ON CONFLICT DO NOTHING` under a PostgreSQL advisory lock and held from `validating` to terminal, so a capture and a restore cannot both execute. A partial index inside one table could not enforce this across the two operation tables; a lease expiry plus reconciliation prevents a dead worker from blocking the context permanently.
3. **Forward-only transitions** — `UPDATE ... WHERE state = <expected>` with row-count assertion, so a stale worker cannot advance a terminal operation.

**Rationale**: FR-009 and SC-005 require at most one operation per confirmed intent and no overlapping execution. Advisory locks work across API replicas without new infrastructure; the partial index is the durable backstop if a process dies holding the lock (session-scoped locks release on disconnect). Failing fast with a conflict outcome matches the spec's "clear conflict outcome and may retry later" rather than silent queuing.

**Alternatives considered**:
- *In-process mutex* — wrong with multiple replicas or a worker split.
- *Redis/queue-based locking* — new operational dependency for a single-context operation.
- *Optimistic version column only* — permits two workers to both begin expensive capture before one loses.
- *Queueing overlapping requests* — spec requires non-execution, and queued confirmation would be stale by definition.

## R9. Confirmation binding, single use, and invalidation

**Decision**: Persist a `confirmation_record` containing the operation kind, target context, scope-policy version, capability grants version, displayed impact facts, selected recovery point (restore), reason (restore), a `fact_digest = sha256(canonical(facts))`, an expiry (operational default 15 minutes, deployment-configured), and `consumed_at`. Execution requires the confirmation to be unconsumed, unexpired, and its recomputed fact digest to equal the stored one; consumption and operation creation are in one transaction. Any change to permission grants version, scope-policy version, recovery-point eligibility, integrity result, or displayed impact invalidates the record.

**Rationale**: FR-012 requires the initiating user's deliberate confirmation to bind exactly the displayed facts and to expire when any fact or permission changes; FR-004 requires the same for scope. A server-computed digest over canonical facts means the client can neither narrow nor broaden the confirmed intent, satisfying FR-005's trust boundary. Consumption inside the creation transaction makes the confirmation strictly single-use.

**Alternatives considered**:
- *Client-supplied fact token* — trusts client claims, explicitly forbidden.
- *No expiry* — a page left open for hours could authorize stale facts.
- *Re-prompt on every execution attempt* — duplicates the confirmation UI and still needs server-side binding.

## R10. Retention eligibility: policy adapter, computed status, no configuration

**Decision**: A read-only adapter evaluates `(capturedAt, policyVersion, context)` into `{status, expiresAt, policyVersion}`. Status is recomputed on list, detail, and immediately before execution; expired points are excluded from eligibility and cannot be confirmed. The feature stores the policy version observed at capture for traceability but stores no period, no schedule, and no rotation state, and offers no UI to change any of it. If the policy adapter is unavailable, the item is displayed as eligibility-unknown and is not restorable.

**Rationale**: FR-008/FR-010 require policy-derived retention status displayed and enforced while the spec explicitly excludes defining or configuring the period. Computing on read means a policy change takes effect immediately without mutating the capture outcome, preserving historical truth (FR-014 "forward-only in history"). Treating unknown policy as non-restorable is the safe default consistent with deny-by-default.

**Alternatives considered**:
- *Store expiry at capture* — silently wrong after a policy change and rewrites history.
- *Cache with long TTL* — could allow restoration after eligibility ended.
- *Admin-configurable period in this feature* — directly contradicts the scope exclusions.

## R11. Return-to-service gate and the `Recovery Required` lock

**Decision**: A control-plane `recovery_lock` row plus an application-wide write guard. The lock is acquired when a restore begins changing state and is released only by `scripts/restore-recovery.ts`, which must prove one complete authoritative state (selected recovery point or pre-restoration generation) through the same verification suite before flipping the pointer and appending a `restore.recovered` event. While locked, the API returns an explicit temporary-unavailable outcome for all writes in the affected scope and rejects new capture and restore requests.

**Rationale**: FR-016 and FR-014 make `Recovery Required` a terminal state that must block affected use, so the block must be enforced server-side and survive restarts. Keeping it in the control DB means it is readable regardless of which generation is active. Verification-before-release prevents an operator from clearing the lock by assertion.

**Alternatives considered**:
- *Read-only mode banner* — advisory only; writes would still reach a mixture.
- *Lock inside the restored database* — restored away by precisely the operation that set it.
- *Manual DBA intervention without a coded check* — no reproducible evidence and contradicts the required audit event.

## R12. Audit consistency: transactional writes, append-only trigger, correlated alert

**Decision**: Each material transition writes its audit row(s) in the same control-database transaction. If the insert fails, the transition does not commit and the caller receives `history-unavailable`; one structured alert is emitted with a correlation id shared by the API response and logs. `audit_event` rows are protected by a trigger that raises on `UPDATE`/`DELETE` for the application role, with the table owned by a separate migration role. Audit-history reads require `audit.view` and are themselves audited.

**Rationale**: FR-019–FR-022 require append-only evidence recorded consistently with the transition it proves, and FR-021 explicitly forbids representing an operation as started or completed when required evidence cannot be recorded. Same-transaction writes make "no unaudited sensitive transition" structural rather than procedural. A database trigger protects history even from application bugs, satisfying the constitution's immutability requirement.

**Alternatives considered**:
- *Asynchronous/outbox audit* — allows a window where a completed operation has no evidence; acceptable for non-sensitive telemetry, not for this feature.
- *Application-level "never delete" convention* — insufficient against bugs or privileged misuse.
- *Log-only audit* — mutable, not queryable as protected history, and mixes with operational noise.

## R13. API contract shape: confirmations, operations, recovery points, history

**Decision**: Two-step, server-bound confirmation for both actions, then idempotent execution:
- `POST /backup-confirmations` → `{confirmationId, factDigest, expiresAt, scopeSummary, context}`; declares the user's intent to review.
- `POST /backup-operations {confirmationId, idempotencyKey}`; `POST /backup-confirmations/{id}/decline`.
- `POST /restore-confirmations {recoveryPointId, reason}` → eligibility, impact, scope, retention status, fact digest; `POST /restore-operations {confirmationId, idempotencyKey}`; decline endpoint.
- Reads: `GET /backup-operations`, `/backup-operations/{id}`, `/recovery-points`, `/recovery-points/{id}`, `/restore-operations/{id}`, `/audit-events`.

All responses use metadata only, `Problem Details` for failures with stable codes (`PERMISSION_DENIED`, `CONFIRMATION_EXPIRED`, `CONFIRMATION_INVALIDATED`, `SCOPE_UNAVAILABLE`, `POLICY_UNAVAILABLE`, `INTEGRITY_FAILED`, `INCOMPATIBLE_VERSION`, `CONFLICT_ACTIVE_OPERATION`, `RECOVERY_REQUIRED`, `HISTORY_UNAVAILABLE`, `ACCESS_DENIED`), and cursor pagination for lists. See `contracts/`.

**Rationale**: The spec distinguishes declined from rejected and requires confirmation facts to be displayed before execution; a two-step resource makes that state explicit and auditable, and keeps the execution call idempotent and free of trust in client facts. Metadata-only payloads keep private content out of every view.

**Alternatives considered**:
- *Single `POST /backups` with `confirm: true`* — cannot represent expiry or invalidation cleanly and invites client-supplied facts.
- *RPC-style action endpoints returning raw dump metadata* — leaks storage detail and couples clients to internals.
- *Including file listings or row previews* — privacy violation; spec forbids exposing backup contents.

## R14. Test strategy for interruption, integrity, and audit failure

**Decision**: Deterministic fault injection through small adapter interfaces (`ArtifactWriter`, `DigestVerifier`, `AuditWriter`, `CaptureRunner`, `Cutover`), plus real process control for interruption:
- Testcontainers starts PostgreSQL 16 with two databases; the restore test creates and drops the staged database like production.
- Interruption tests spawn the capture/restore worker as a child process and send `SIGKILL` at instrumented phases (after first artifact, during dump, after staging load, mid-verification, between activation and post-verification).
- Tampering tests flip a byte in a sealed artifact, truncate an artifact, and re-sign with a wrong key.
- Concurrency tests fire parallel HTTP requests against the real advisory lock and unique indexes.
- Audit failure tests swap `AuditWriter` for a failing adapter and assert no state transition, no success representation, and exactly one alert.

**Rationale**: SC-004 and SC-006 require proof across interruption, failure, and audit-writer scenarios, and those paths are unreachable through happy-path APIs. Real process kills catch state that in-process mocks cannot. Adapter seams keep injection from leaking into domain logic, supporting Constitution II.

**Alternatives considered**:
- *Mocks only* — cannot prove a durable operation survives an actual kill.
- *Manual chaos testing* — not deterministic, not repeatable, not CI evidence.
- *Sleep-based timing hacks* — flaky; instrumented phase hooks are deterministic.

## Unresolved items

None. Provider, storage location, retention period, schedule, recovery objectives, inventory entries, deployment topology, and authentication mechanism remain external dependencies by specification and are consumed through the adapters in R3, R5, and R10.
