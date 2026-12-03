# Data Model: Backup and Restore

**Feature**: `003-Settings-backup-restore` | **Date**: 2026-12-03

Two persistence planes:

- **Control plane** (`lms_control`) — operations, confirmations, recovery points, evidence, audit, active generation, recovery lock. Excluded from backup scope; never a restore target.
- **Application plane** (`lms_app`) — school records and private-file metadata. Its *content* is the backup scope; these tables are not owned or altered by this feature's schema.

All timestamps are `timestamptz` stored in UTC and presented per existing presentation rules. All identifiers are UUID v7 (time-ordered). All enum values are lower_snake in storage and mapped to the external state labels defined below.

---

## 1. Enumerations

### 1.1 Operation state (both operation kinds)

| Stored value | User-facing label | Terminal | Notes |
|---|---|---|---|
| `awaiting_confirmation` | `Awaiting Confirmation` | No | Confirmation fact digest recorded; nothing captured or changed |
| `validating` | `Validating` | No | Preconditions and current facts re-checked |
| `in_progress` | `In Progress` | No | Capture or staged restore executing |
| `verifying` | `Verifying` | No | Integrity or post-restore verification running |
| `succeeded` | `Succeeded` | Yes | All required verification passed |
| `failed` | `Failed` | Yes | Execution or verification failed; one complete state verified |
| `interrupted` | `Interrupted` | Yes | Processing stopped; one complete state verified |
| `declined` | `Declined` | Yes | User did not confirm; no state change |
| `rejected` | `Rejected` | Yes | Blocked before capture or before target change |
| `recovery_required` | `Recovery Required` | Yes (restore only) | Neither candidate state verifiable; context locked |

Backup operations may not enter `recovery_required`. Restore operations are the only kind that may.

### 1.2 Failure stage (safe code, never a stack trace)

`permission_denied`, `confirmation_expired`, `confirmation_invalidated`, `confirmation_consumed`, `scope_unavailable`, `scope_changed`, `policy_unavailable`, `recovery_point_ineligible`, `integrity_failed`, `incompatible_version`, `conflict_active_operation`, `capture_failed`, `encryption_failed`, `staging_failed`, `verification_failed`, `cutover_failed`, `history_unavailable`, `recovery_required`.

### 1.3 Integrity check

`manifest_signature`, `artifact_present`, `artifact_length`, `artifact_digest`, `ciphertext_authenticity`, `dump_readable`, `table_completeness`, `table_digest`, `referential_integrity`, `migration_compatibility`, `post_restore_equality`.

Each row stores `result ∈ {passed, failed, skipped}`, `observed_value`, `expected_value` (both safe scalars or hashes), `duration_ms`, and `detail_code`.

### 1.4 Eligibility reason (derived, not stored as truth)

`eligible`, `not_succeeded`, `expired`, `policy_unavailable`, `integrity_failed`, `incompatible_version`, `scope_unavailable`, `locked_recovery_required`.

---

## 2. Control-plane entities

### 2.1 `backup_operation`

One user-confirmed attempt to create a recovery point.

| Column | Type | Rules |
|---|---|---|
| `id` | uuid PK | Server-generated |
| `context_id` | uuid | Current school context; server-resolved, never client-supplied |
| `initiator_user_id` | uuid | From authenticated principal |
| `confirmation_id` | uuid FK → `confirmation_record.id` | Required; unique |
| `idempotency_key_hash` | bytea | Unique within this operation table |
| `scope_policy_version` | text | Observed at confirmation; mismatch later invalidates |
| `scope_summary` | jsonb | Approved human-readable group labels + counts; no row data |
| `facts_digest` | bytea | Copy of the confirmed fact digest (immutability of intent) |
| `state` | enum | Section 1.1; backup subset |
| `failure_stage` | enum null | Section 1.2 |
| `failure_code` | text null | Safe code; no internal detail |
| `correlation_id` | uuid | Shared by API response, logs, audit |
| `requested_at` / `started_at` / `verified_at` / `ended_at` | timestamptz | Monotonic: requested ≤ started ≤ verified ≤ ended |
| `progress` | jsonb | `{phase, completedGroups, totalGroups}` only; no completion claim |
| `recovery_point_id` | uuid null FK | Set only on `succeeded` |
| `created_at` / `updated_at` | timestamptz | `updated_at` set by repository |

Constraints and indexes:
- `UNIQUE (confirmation_id)` — one confirmation authorizes one operation.
- `UNIQUE (idempotency_key_hash)` on this table, and independently on `restore_operation` — repeat submissions collapse to one operation of that kind. (A combined key is unnecessary because each table holds one kind; an earlier draft referenced a non-existent `operation_kind` column here.)
- `CHECK (state <> 'succeeded' OR recovery_point_id IS NOT NULL)`.
- `CHECK (state <> 'recovery_required')`.
- `CHECK (failure_stage IS NULL OR state IN ('failed','interrupted','rejected','recovery_required'))`.
- Execution requires holding the context's row in `operation_slot` (§2.7); the slot is acquired when the operation enters `validating`. No partial unique index is needed here because one slot row exists per context.

**Transitions** (all forward-only; each row is an audit event):

```text
awaiting_confirmation ──confirm──▶ validating
validating ──preconditions pass──▶ in_progress
validating ──preconditions fail──▶ rejected
in_progress ──capture complete──▶ verifying
in_progress ──worker stop/failure──▶ interrupted | failed
verifying ──all checks pass──▶ succeeded
verifying ──any check fail──▶ failed
awaiting_confirmation ──decline/abandon──▶ declined
any non-terminal ──authorization lost before capture──▶ rejected
```

`in_progress → succeeded` is forbidden; verification is mandatory.

### 2.2 `recovery_point`

Immutable result of a successful backup operation.

| Column | Type | Rules |
|---|---|---|
| `id` | uuid PK | |
| `backup_operation_id` | uuid unique FK | One recovery point per successful operation |
| `context_id` | uuid | |
| `captured_at` | timestamptz | Snapshot instant, not artifact write time |
| `scope_policy_version` | text | Must match captured inventory |
| `scope_summary` | jsonb | Same summary shown at confirmation |
| `migration_version` | text | Application schema version at capture |
| `byte_size` | bigint | Sum of sealed artifact bytes |
| `artifact_prefix` | text | Store-relative, sealed; not a public URL |
| `manifest_digest` | bytea | SHA-256 of canonical manifest |
| `manifest_signature` | bytea | Ed25519 over canonical manifest |
| `signer_key_id` | text | |
| `wrapped_key_ref` | text | Reference only; never key material |
| `sealed` | boolean | Must be true to be eligible |
| `sealed_at` | timestamptz | |
| `created_at` | timestamptz | |

Rules:
- `UPDATE` allowed only for `sealed` and `sealed_at`; capture facts are immutable via a trigger. No `DELETE` path. Eligibility is never stored, so revocation never rewrites a row.
- `CHECK (byte_size >= 0)`.
- No retention period, expiry timestamp, or eligibility boolean stored as truth — see §4.

### 2.3 `artifact_record`

| Column | Type | Rules |
|---|---|---|
| `id` | uuid PK | |
| `recovery_point_id` | uuid FK | |
| `role` | enum `database_dump` \| `manifest` | Private file blobs are not modelled as rows; see §2.3.1 |
| `store_key` | text | Sealed, store-relative; not a public URL |
| `content_sha256` | bytea | Digest of the ciphertext as stored |
| `byte_length` | bigint | |
| `nonce` | bytea | 12-byte GCM nonce, unique per artifact |
| `wrapped_key_ref` | text | Per-artifact or shared data key reference |
| `toc_digest` | bytea null | `pg_restore --list` digest for the dump only |

`UNIQUE (recovery_point_id, store_key)`; `UNIQUE (recovery_point_id, role)`.

### 2.3.1 Private file blobs

Private files are stored as one AEAD-encrypted blob per file, addressed by plaintext SHA-256 under the sealed prefix, and summarized in the manifest's `fileGroups` (count, plaintext bytes, digest over sorted plaintext digest/length pairs). No per-file control-plane row is kept, so a 150,000-file recovery point does not create 150,000 metadata rows.

Verification of a file blob is: decrypt with the recovery point's wrapped data key and the associated data binding `recoveryPointId`, `artifact_role=private_file`, and `formatVersion`; a blob substituted from another recovery point fails authentication. Then hash the plaintext and match the group digest. File names and paths are never stored in manifest, audit, or API responses.

### 2.4 `integrity_evidence`

| Column | Type | Rules |
|---|---|---|
| `id` | uuid PK | |
| `recovery_point_id` | uuid null FK | Null while a backup operation is still unverified |
| `backup_operation_id` | uuid null FK | |
| `restore_operation_id` | uuid null FK | Post-restore evidence attaches here |
| `check` | enum | Section 1.3 |
| `result` | enum | `passed` \| `failed` \| `skipped` |
| `observed_value` / `expected_value` | text null | Hashes, counts, or version strings only |
| `detail_code` | text null | Safe |
| `duration_ms` | integer | |
| `created_at` | timestamptz | |

Rule: exactly one of the three owner columns is non-null. Evidence is append-only; a later failing check is a new row, never a rewrite.

### 2.5 `restore_operation`

| Column | Type | Rules |
|---|---|---|
| `id` | uuid PK | |
| `context_id` | uuid | |
| `initiator_user_id` | uuid | Must hold `restore.execute` at every recheck |
| `recovery_point_id` | uuid FK | Displayed and confirmed value |
| `confirmation_id` | uuid unique FK | |
| `idempotency_key_hash` | bytea | Unique with kind |
| `reason` | text | Trimmed, non-blank, 10–500 chars |
| `facts_digest` | bytea | Binds point, scope, impact, eligibility result |
| `impact_summary` | jsonb | What the user confirmed will be replaced |
| `state` | enum | Includes `recovery_required` |
| `failure_stage` / `failure_code` | as backup | |
| `staged_database` | text null | `lms_restore_<id>`; never exposed to clients |
| `staged_prefix` | text null | Store-relative |
| `pre_restore_generation_id` | uuid null | Generation replaced at cutover |
| `activated_generation_id` | uuid null | Set only when the pointer flip commits |
| `verification_result` | enum null | `selected_point_verified` \| `pre_restore_verified` \| `none_verified` |
| `correlation_id` | uuid | |
| `requested_at` / `started_at` / `activated_at` / `verified_at` / `ended_at` | timestamptz | Monotonic |
| `created_at` / `updated_at` | timestamptz | |

Constraints:
- `CHECK (length(btrim(reason)) BETWEEN 10 AND 500)`.
- `CHECK (state <> 'succeeded' OR (verification_result = 'selected_point_verified' AND ended_at IS NOT NULL))`.
- `CHECK (state <> 'recovery_required' OR verification_result = 'none_verified')`.
- Execution requires holding the context's row in `operation_slot` (§2.7); the slot is acquired when the operation enters `validating`.
- No operation may be created while `recovery_lock.locked = true`.

**Transitions**:

```text
awaiting_confirmation ──confirm──▶ validating
validating ──permission/facts/eligibility/conflict pass──▶ in_progress
validating ──any precondition fails──▶ rejected
in_progress ──staged load complete──▶ verifying
in_progress ──stop/failure, pre-restore state verified──▶ interrupted | failed
verifying ──staged verification pass──▶ (cutover) ──post-verification pass──▶ succeeded
verifying ──staged verification fail──▶ failed            (no target state change)
verifying ──cutover done, post-verification fail, pre-restore verified──▶ failed
in_progress|verifying ──neither candidate state verifiable──▶ recovery_required
awaiting_confirmation ──decline/abandon──▶ declined
recovery_required ──authorized recovery verifies one complete state──▶ failed | interrupted
```

`recovery_required` is the only terminal state that a recovery procedure may leave, and leaving it records `verification_result` and `restore.recovered` audit evidence. It never becomes `succeeded`.

### 2.6 `confirmation_record`

| Column | Type | Rules |
|---|---|---|
| `id` | uuid PK | |
| `operation_kind` | enum `backup` \| `restore` | |
| `context_id` | uuid | |
| `initiator_user_id` | uuid | |
| `facts` | jsonb | Canonical displayed facts (scope summary, target, retention status, impact, reason, point id) |
| `facts_digest` | bytea | SHA-256 of canonical serialization |
| `permission_grants_version` | text | Invalidates on authorization change |
| `scope_policy_version` | text | |
| `recovery_point_id` | uuid null | Restore only |
| `expires_at` | timestamptz | `created_at + configured confirmation lifetime` (operational default 15 minutes) |
| `consumed_at` | timestamptz null | Single use |
| `invalidated_at` | timestamptz null | Fact or permission change |
| `invalidation_reason` | enum null | Section 1.2 subset |
| `created_at` | timestamptz | |

Rules: no reuse after `consumed_at`; expired or invalidated confirmations are rejected with `confirmation_expired` / `confirmation_invalidated`; the reason text is stored only on the restore operation and in audit, never duplicated into general logs.

### 2.7 `operation_slot`

Guarantees that at most one backup or restoration executes per context, across both operation tables. One row exists per context while execution is active.

| Column | Type | Rules |
|---|---|---|
| `context_id` | uuid PK | One row per context; insertion is the mutual-exclusion primitive |
| `operation_kind` | enum `backup` \| `restore` | |
| `operation_id` | uuid | References the owning operation; integrity check in the repository |
| `state` | enum | Must be `validating`, `in_progress`, or `verifying` while the row exists |
| `acquired_at` | timestamptz | |
| `expires_at` | timestamptz | Lease bound (operational default 30 minutes) so a dead worker cannot block the context forever |

Rules:
- Insertion uses `INSERT ... ON CONFLICT DO NOTHING` plus a PostgreSQL advisory lock; zero rows inserted means a conflict, and the request is rejected with `CONFLICT_ACTIVE_OPERATION` without executing.
- A stale row past `expires_at` whose owning operation is non-terminal is reconciled to `Interrupted` (or `Recovery Required` for a restore that had begun changing target state) before the slot is released.
- The row is deleted only when the owning operation reaches a terminal state.
- Confirmation records do not hold the slot, so an open confirmation never blocks execution by itself; execution revalidates and acquires the slot atomically.

### 2.8 `active_generation`

Single row per context (`CHECK (singleton)` unique on `context_id`).

| Column | Type | Rules |
|---|---|---|
| `context_id` | uuid PK | |
| `database_name` | text | Active application database |
| `artifact_prefix` | text | Active private-file prefix |
| `generation_id` | uuid | Monotonic identifier |
| `activated_at` | timestamptz | |
| `activated_by_operation_id` | uuid null FK | Null for the initial generation |
| `updated_at` | timestamptz | |

Rule: changing this row, the terminal audit event, and the operation's `activated_generation_id` occur in one transaction.

### 2.9 `recovery_lock`

| Column | Type | Rules |
|---|---|---|
| `context_id` | uuid PK | |
| `locked` | boolean | |
| `restore_operation_id` | uuid null FK | The operation that locked it |
| `locked_at` | timestamptz null | |
| `reason_code` | enum null | `none_verified` |
| `released_at` | timestamptz null | |
| `released_by_operation_id` | uuid null | Recovery procedure audit link |

Rule: `locked = true` blocks all affected writes, backup creation, and restore creation. Release requires recorded verification evidence and an audit event.

### 2.10 `audit_event`

| Column | Type | Rules |
|---|---|---|
| `id` | uuid PK | |
| `sequence` | bigint identity | Monotonic per database |
| `occurred_at` | timestamptz | Server clock |
| `actor_user_id` | uuid null | Null only for system/recovery events |
| `actor_kind` | enum `user` \| `system` \| `recovery` | |
| `action` | enum | Section 3 list |
| `context_id` | uuid null | |
| `operation_kind` | enum null | |
| `operation_id` / `recovery_point_id` | uuid null | |
| `scope_policy_version` | text null | |
| `outcome` | enum `allowed` \| `denied` \| `started` \| `succeeded` \| `failed` \| `interrupted` \| `declined` \| `rejected` \| `recovery_required` | |
| `reason_code` | enum null | Section 1.2 |
| `reason_text` | text null | Restore reason only, max 500 |
| `correlation_id` | uuid | |
| `privacy_context` | jsonb | Non-identifying detail: stage, check name, counts |

Rules: append-only trigger blocks `UPDATE`/`DELETE`; no secrets, no file names, no row data; audit read events are themselves recorded.

---

## 3. Audit actions

`backup.requested`, `backup.confirmed`, `backup.declined`, `backup.started`, `backup.transitioned`, `backup.succeeded`, `backup.failed`, `backup.interrupted`, `backup.rejected`, `backup.denied`, `restore.requested`, `restore.confirmed`, `restore.declined`, `restore.started`, `restore.transitioned`, `restore.succeeded`, `restore.failed`, `restore.interrupted`, `restore.rejected`, `restore.denied`, `restore.recovery_required`, `restore.recovered`, `recovery.lock_released`, `audit.history_viewed`, `audit.access_denied`.

Every action records `actor`, `occurred_at`, `context`, `operation`/`recovery_point`, `scope_policy_version` where applicable, `outcome`, and `reason_code` where applicable (FR-019, FR-020).

---

## 4. Derived eligibility (computed, never stored as truth)

```text
eligible(point) =
      point.sealed
  AND point.backup_operation.state = succeeded
  AND retention(point.captured_at).status = eligible
  AND all integrity checks for point are passed
  AND point.migration_version = current expected version
  AND scope_policy(version).available = true
  AND recovery_lock.locked = false
```

`retention()` and `scope_policy()` are external adapters (R10). A `skipped` required check counts as not passed. Any failure yields the corresponding eligibility reason from §1.4 and blocks `POST /restore-confirmations` as well as execution.

State label precedence for lists: terminal state first, then eligibility reason, then retention status. A `Succeeded` recovery point that later expires is still displayed as `Succeeded` with retention `Expired` and eligibility `expired`; its capture outcome is never rewritten (FR-008, FR-014).

---

## 5. Invariants (tested)

1. A recovery point exists if and only if its backup operation is `succeeded` and sealed.
2. `declined` and `rejected` never produce a recovery point or change application state.
3. No two operations for one context execute simultaneously: the `operation_slot` row is the only permit, and it is held from `validating` to terminal.
4. A confirmation authorizes exactly one operation and is consumed in the creating transaction.
5. `succeeded` for restore implies `activated_generation_id` is set, pointer equals that generation, and post-verification passed.
6. `recovery_required` implies the lock is set and `verification_result = none_verified`.
7. Every state row has at least one corresponding audit event with the same `correlation_id`.
8. Sealed artifact rows and their digests never change; revocation adds evidence instead.
9. Cross-context references are rejected by composite FK checks (`context_id` included in every relationship used by authorization).
10. A restore never targets the control database.
11. Changing the active generation never alters, removes, or rewinds `audit_event`, `backup_operation`, `restore_operation`, `recovery_point`, `integrity_evidence`, or `confirmation_record`; restoring an older point leaves newer history intact.
12. Unknown, retired, or unavailable encryption keys fail closed: no capture is sealed and no restore is activated with a key that cannot be authenticated.
