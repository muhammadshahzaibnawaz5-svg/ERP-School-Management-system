# Feature Specification: Backup and Restore

**Feature Branch**: Not created (no `before_specify` hook configured)

**Created**: 2026-12-03

**Status**: Draft — literal SET-01 scope

**Input**: User description: "Create the Backup and Restore feature using only SET-01 from Requirements.md. Define authorized backup creation and controlled restoration as user-facing capabilities. Include prioritized scenarios, permissions, confirmations, backup and restoration states, validation, failure handling, integrity expectations, audit history, concurrency and interruption edge cases, assumptions, dependencies, explicit exclusions, traceability to SET-01, and measurable technology-agnostic success criteria. Do not assume a storage provider, schedule, retention period, deployment platform, or backup technology."

## Scope Authority

`Requirements.md` is unchanged and supplies only SET-01 (Backups & restore) for this feature. This specification defines manually requested backup creation, controlled restoration, operation status, and protected history for the current authorized system context. Each standard backup covers all persistent records and private files required to restore the selected school context consistently; an approved inventory defines exact membership, and users cannot omit items from that inventory. An external policy determines retention without exposing period configuration here; the feature displays policy-derived retention or expiry status and prevents restoration after a recovery point becomes ineligible. This specification does not define what provider or technology stores a backup, where the system is deployed, when backups run automatically, the retention period, or which recovery objectives apply.

## Clarifications

### Session 2026-12-03

- Q: How should existing roles receive authority to view backups, create backups, restore data, and review backup audit history? → A: Four separately assignable capabilities: view, create, restore, and audit-history access.
- Q: What must each standard backup cover for the selected school context? → A: All persistent records and private files required for consistent restoration, according to an approved inventory.
- Q: Who must provide the final confirmation before a restoration may change the selected school context? → A: The initiating restore-authorized user.
- Q: After a restoration fails or is interrupted, what condition must be met before the affected school context returns to normal use? → A: One complete authoritative state must be verified; otherwise the context remains locked in Recovery Required.
- Q: How should an externally approved retention policy affect backup visibility and restoration eligibility without defining a retention period in this feature? → A: Display policy-derived retention status and block expired recovery points from restoration.

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Create a Trusted Backup (Priority: P1)

An authenticated user with explicit backup-creation permission can request a complete backup of the selected school context, review the approved inventory summary, deliberately confirm the request, and follow it to a verified outcome.

**Why this priority**: A usable, integrity-checked recovery point is the prerequisite for restoration and the primary value implied by the backup portion of SET-01.

**Independent Test**: With a known approved scope, attempt creation as an authorized and unauthorized user; confirm and decline requests; simulate valid, invalid, duplicate, concurrent, interrupted, and integrity-failing runs; then verify state, recoverability, feedback, and audit evidence.

**Acceptance Scenarios**:

1. **Given** an authenticated user has backup-creation permission and the approved scope is available, **When** the user reviews the scope and confirms creation, **Then** one backup operation is created, its status is visible, and it can become restorable only after completeness, readability, consistency, and integrity checks pass.
2. **Given** the confirmation identifies a different context or scope than the user intended, **When** the user declines or leaves confirmation, **Then** no backup operation is started and no success is recorded.
3. **Given** a user lacks backup-creation permission, **When** creation is attempted through any entry point, **Then** the attempt is denied without creating a backup or disclosing protected scope details.
4. **Given** required scope information is unavailable, an operation conflicts, or a precondition is invalid, **When** creation is requested, **Then** it does not start, the user receives safe corrective feedback, and no restorable backup is recorded.
5. **Given** creation is interrupted or any integrity expectation fails, **When** processing ends, **Then** the operation is visibly non-successful, its output cannot be selected for restoration, and the user receives a safe next action.

---

### User Story 2 - Restore a Valid Recovery Point Safely (Priority: P1)

An authenticated user with explicit restore permission can select an eligible backup, see its identity, capture time, scope, integrity status, target context, and expected impact, provide a reason, and personally provide the final confirmation before restoration begins.

**Why this priority**: SET-01 is not fulfilled unless a trusted backup can be restored without ambiguous intent, unauthorized use, silent partial results, or false success.

**Independent Test**: Start from a known current state and a verified backup, then exercise successful restoration plus unauthorized, unconfirmed, invalid, corrupted, incompatible, stale-permission, conflicting, interrupted, and post-verification-failing attempts; compare the final state and audit history with expected outcomes.

**Acceptance Scenarios**:

1. **Given** an eligible backup and a user with restore permission, **When** current validation passes and the user supplies a non-blank reason and confirms the displayed impact, **Then** exactly one restoration starts for the displayed target and its progress and final verified outcome are visible.
2. **Given** the selected backup is incomplete, unreadable, altered, integrity-failing, incompatible with the target, outside the permitted context, or not in a successful state, **When** restoration is attempted, **Then** restoration is blocked before target state changes and the user receives safe actionable feedback.
3. **Given** the user does not confirm, the confirmation expires because relevant facts changed, or restore permission is absent at execution time, **When** execution is requested, **Then** no restoration starts and current target state remains authoritative.
4. **Given** restoration completes and post-restore verification passes, **When** the target becomes available for normal use, **Then** the restored scope exactly matches the selected recovery point and the outcome is marked successful.
5. **Given** restoration is interrupted or cannot be verified, **When** processing stops, **Then** no success is shown and normal use resumes only if either the complete selected recovery point or the complete pre-restoration state is verified as authoritative; otherwise the affected school context enters `Recovery Required` and remains locked until authorized recovery verifies one complete authoritative state.

---

### User Story 3 - Review Backup, Restore, and Audit History (Priority: P2)

An authenticated user with the applicable viewing permission can distinguish available recovery points from failed or unusable attempts, inspect current operation status, and review protected backup and restoration history sufficient for accountability.

**Why this priority**: Status and history let authorized users choose a valid recovery point, recognize failures, and investigate sensitive recovery actions without expanding the feature into general audit administration.

**Independent Test**: Seed operations in every defined state and audit events for allowed and denied attempts; verify that each permitted viewer sees accurate, privacy-minimized information while users without the relevant permission receive no protected history.

**Acceptance Scenarios**:

1. **Given** an authorized backup viewer, **When** recovery points and operations are opened, **Then** each item shows its identity, approved scope summary, capture time where applicable, state, policy-derived retention or expiry status, integrity eligibility, initiator identity as permitted, and safe failure summary without implying that an unusable item is restorable.
2. **Given** an authorized audit-history viewer, **When** backup and restoration history is opened, **Then** append-only events show actor, action, time, target context, affected operation or recovery point, outcome, reason where applicable, and safe failure or change context.
3. **Given** a user lacks operation-view or audit-history permission, **When** the corresponding history is requested, **Then** access is denied without disclosing whether a particular backup, restoration, actor, or target exists.
4. **Given** status or history cannot be loaded, **When** the view is opened, **Then** an explicit unavailable state and safe retry path are shown; stale or partial information is not presented as current.

### Edge Cases

- Two creation requests are submitted for the same confirmed intent because of a double action, refresh, retry, or delayed response; only one operation is created and represented in history.
- Two authorized users request backup creation for the same scope at nearly the same time; only one may actively execute, while the other receives a clear conflict outcome and may retry later.
- A restore request arrives while backup creation or another restore is active for overlapping scope; it does not execute concurrently and does not change target state.
- Backup creation is requested while a restoration affects overlapping scope; it is blocked so it cannot capture a mixed or recovery-required state.
- In-scope records change while backup creation is underway; a successful backup still represents one internally consistent recovery point rather than a mixture of incompatible moments.
- Normal writes are attempted while restoration affects the same scope; they cannot create a mixed current/restored state and receive an explicit temporary-unavailable outcome.
- Authorization is revoked after a user opens confirmation but before execution; execution is denied. If revocation occurs after an irreversible phase begins, safe completion or recovery follows the governed interruption path, but the user receives no continuing control not otherwise authorized.
- The approved backup scope or target context changes after confirmation; the confirmation becomes invalid and the user must review and confirm the current facts again.
- An interruption occurs before a backup passes integrity checks; the output remains ineligible for restoration.
- An interruption occurs during restoration; normal use resumes only after either the complete selected recovery point or the complete pre-restoration state is verified, and the context is otherwise locked in `Recovery Required`.
- A recovery point passes initial validation but fails immediately before restoration or during post-restore verification; the operation fails safely, records the stage, and locks the context in `Recovery Required` if neither complete candidate state can be proven authoritative.
- History recording is unavailable; a sensitive operation cannot be treated as successfully started or completed without its required protected evidence.
- The same recovery point is selected more than once; each restoration is a distinct, deliberately confirmed operation with its own reason and audit evidence, and overlapping executions are prohibited.
- The recovery-point list is empty; authorized users see a true empty state and, if permitted, a path to create a backup rather than fabricated examples.

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: Every backup, restoration, status, and history operation MUST authenticate the caller and use the current authoritative system context; access MUST be denied by default when explicit permission is absent.
- **FR-002**: Viewing backup operations and recovery points, creating backups, restoring data, and viewing protected audit history MUST be four separately assignable capabilities on existing roles. Creation and restoration each include only the scope, confirmation details, and own-operation status needed to complete that action; neither grants general recovery-point viewing or audit-history access. A user confirming restoration MUST hold restoration capability at execution time.
- **FR-003**: A denied request MUST make no state change and MUST disclose no protected scope, recovery-point, target, actor, or authorization detail beyond what the caller may already know.
- **FR-004**: Before backup creation, an authorized user MUST see the selected school context and a human-readable summary of the approved inventory and MUST deliberately confirm that complete-context request. The user MUST NOT be able to omit an inventory item or select a partial scope.
- **FR-005**: Backup creation MUST validate current permission, target context, scope availability, required operational preconditions, duplicate intent, and absence of an active conflicting operation before execution begins.
- **FR-006**: A successful backup MUST represent one consistent recovery point containing all and only the persistent records and private files required by the approved inventory for the selected school context, with evidence sufficient to verify completeness, readability, internal consistency, and detection of unintended alteration.
- **FR-007**: A backup request MUST progress only through valid states: `Awaiting Confirmation`, `Validating`, `In Progress`, `Verifying`, and exactly one terminal state of `Succeeded`, `Failed`, `Interrupted`, `Declined`, or `Rejected`. `Declined` means execution was not confirmed; `Rejected` means execution was blocked before capture began. Neither state creates a recovery point.
- **FR-008**: A backup MUST be eligible for restoration only when its terminal state is `Succeeded`, the external retention policy currently permits restoration, and its integrity, completeness, readability, consistency, and target-compatibility checks pass. Expiry or any later failed check MUST immediately remove eligibility without hiding or rewriting prior history.
- **FR-009**: Repeated submission of the same confirmed creation intent MUST create at most one backup operation. Backup and restoration operations affecting overlapping scope MUST NOT actively execute at the same time.
- **FR-010**: Authorized viewers MUST be able to distinguish restorable recovery points from expired, failed, interrupted, declined, rejected, integrity-failing, incompatible, or otherwise unusable items and MUST see the policy-derived retention or expiry status without being able to configure its period. FR-010 governs presentation of that distinction; the eligibility rule itself is FR-008.
- **FR-011**: Before restoration confirmation, the system MUST display the selected recovery point's identity, capture time, approved scope summary, current policy-derived retention or expiry status, integrity and eligibility result, target context, and a clear warning that current in-scope state may be replaced.
- **FR-012**: Restoration MUST require the initiating restore-authorized user to provide a non-blank reason and deliberate final confirmation of the currently displayed recovery point, target, scope, and impact. No second approver is required. Confirmation MUST authorize only that exact operation and MUST expire when any displayed fact or relevant permission changes.
- **FR-013**: Immediately before target state changes, restoration MUST revalidate current permission, confirmation, recovery-point success and integrity, completeness, readability, internal consistency, target compatibility, approved scope, target context, and absence of an active conflicting operation.
- **FR-014**: Restoration MUST progress only through valid states: `Awaiting Confirmation`, `Validating`, `In Progress`, `Verifying`, and exactly one terminal state of `Succeeded`, `Failed`, `Interrupted`, `Declined`, `Rejected`, or `Recovery Required`. `Declined` means execution was not confirmed; `Rejected` means execution was blocked before target state changed. `Failed` or `Interrupted` may be terminal only when one complete authoritative state has been verified; otherwise the terminal state MUST be `Recovery Required`.
- **FR-015**: Restoration MUST be considered successful only after the complete approved scope matches the selected recovery point and all post-restore integrity and consistency checks pass.
- **FR-016**: A restoration failure or interruption MUST NOT produce a false success or an undisclosed mixture of prior and restored state. Normal use MUST NOT resume until either the complete selected recovery point or the complete pre-restoration state is verified as the single authoritative state. If neither can be verified, the affected school context MUST enter `Recovery Required` and block all affected normal use and further user-requested backup or restoration until an authorized recovery path verifies one complete authoritative state. FR-014 defines the state set; FR-016 defines the return-to-service and locking behavior of that state.
- **FR-017**: While an operation is active, an authorized viewer MUST see its current state and safe progress information. Progress MUST NOT claim completion, expose secrets or unnecessary private data, or promise an exact completion time when none is known.
- **FR-018**: Safe user feedback MUST distinguish permission denial, declined confirmation, invalid or expired confirmation, validation rejection, conflict, execution failure, interruption, integrity failure, post-restore verification failure, recovery-required state, and history-unavailable state, with an appropriate retry, review, or escalation action.
- **FR-019**: Each creation and restoration attempt MUST create append-only protected audit events for request, confirmation or decline, execution start, material state transitions, and terminal outcome; validation rejections, conflicts, authorization denials, interruptions, integrity failures, and recovery-required outcomes MUST also be recorded when the protected audit writer is available.
- **FR-020**: Audit evidence MUST contain available actor identity, action, timestamp, target context, affected operation and recovery-point identity, approved scope reference, outcome, restoration reason where applicable, and privacy-minimized failure or impact context. It MUST exclude secrets and unnecessary copies of backed-up private content.
- **FR-021**: Required audit evidence MUST be recorded consistently with the sensitive state transition it proves. If required evidence cannot be recorded, the related operation MUST NOT be represented as successfully started or completed, and a correlated privacy-safe operational alert MUST identify the evidence failure.
- **FR-022**: Audit events MUST NOT be alterable or deletable through this feature. Audit-history access MUST require its own permission and MUST itself be auditable under the existing audit policy.
- **FR-023**: Successful recovery points and their integrity evidence MUST remain unchanged by ordinary users and by later backup or restoration activity. This feature MUST NOT offer recovery-point editing, replacement, or deletion.
- **FR-024**: All user-facing views, confirmations, states, validation messages, failure messages, and history MUST be keyboard operable, expose meaningful assistive-technology context, preserve visible focus, and not rely on color alone.
- **FR-025**: All user-facing text, dates, times, and state labels introduced by this feature MUST follow the existing approved language and presentation rules without defining new language or localization behavior.

### Key Entities

- **Backup Operation**: One user-confirmed attempt to create a recovery point. It has an identity, target context, scope reference and summary, initiator, timestamps, current and terminal state, safe progress or failure context, and links to audit evidence.
- **Recovery Point**: The immutable, integrity-verifiable result of a successful backup operation. It identifies its capture time, approved scope, policy-derived retention or expiry status, target compatibility, integrity and restoration-eligibility status, and source operation without assuming a storage form or provider.
- **Restoration Operation**: One deliberately confirmed attempt to apply an eligible recovery point to a target context. It includes the initiator, exact selected recovery point, scope and impact presented at confirmation, reason, timestamps, states, verification result, and audit evidence.
- **Backup Scope Policy**: The externally approved inventory of every persistent record group and private-file group required for consistent restoration of a selected school context. This feature displays and enforces the complete inventory but does not define its individual entries.
- **Integrity Evidence**: Technology-agnostic proof used to determine whether a recovery point and restored scope are complete, readable, internally consistent, compatible, and unaltered from the successful capture.
- **Audit Event**: Protected append-only evidence of an in-scope request, decision, transition, denial, failure, or outcome, containing privacy-minimized context sufficient for accountability.

### Permissions and Security Boundaries

- Backup-operation viewing, backup creation, restoration, and audit-history viewing are four separately assignable grants on existing roles, evaluated against the current target context at every protected step.
- Backup creation and restoration expose only the scope, confirmation details, and own-operation status intrinsic to the permitted action; neither implies general recovery-point catalog access or audit-history access.
- The initiating restore-authorized user provides final confirmation; no second approver, new role, dual-control step, or external approval workflow is required.
- Visible controls, a previously opened page, a prior authorization result, or possession of a recovery-point identity never grants access.
- The system must not trust caller-supplied identity, permission, context, scope, state, integrity, compatibility, or confirmation claims.
- Only privacy-minimized operation metadata is shown. Backed-up private content is not exposed through status, confirmation, failure, or audit views.
- This feature does not define authentication methods, role names, permission identifiers, role administration, or cross-context access.

### Confirmation and State Rules

- Backup confirmation binds the user to the displayed target and approved scope; restoration confirmation additionally binds the recovery point, impact, and reason.
- Declining or abandoning confirmation has no operational effect and is distinguishable from failure.
- Confirmation is invalidated when authorization, target, approved scope, recovery-point eligibility, integrity result, or displayed impact changes.
- State transitions are forward-only in history. A current eligibility result may change without rewriting the original successful capture outcome.
- `Succeeded` means all required verification passed. `Failed` and `Interrupted` are never successful outcomes. `Recovery Required` applies only when a restoration began changing target state and neither the complete selected recovery point nor the complete pre-restoration state can be verified as authoritative; all affected normal use remains locked until one complete state is verified.

### Validation, Failure, and Integrity Expectations

- Validation occurs both before confirmation facts are presented and immediately before execution, including the current policy-derived retention status; restoration also verifies the resulting state before success.
- No rejected, declined, denied, failed, interrupted, or unaudited operation may create a false success indication or eligible recovery point.
- Backup consistency is outcome-based: the recovery point must represent one coherent recoverable state even if source data changes while capture occurs. No capture mechanism is prescribed.
- Restoration correctness is outcome-based: every item in the approved scope must match the selected recovery point and relationships within that scope must remain valid. After failure or interruption, normal use requires equivalent verification of either that complete recovery point or the complete pre-restoration state. No apply, resume, or rollback mechanism is prescribed.
- Failures preserve safe diagnostic context and a correlation reference without exposing backed-up content, credentials, infrastructure details, or private data.
- Retry always re-reads current authorization, context, scope, operation state, and integrity facts; it never bypasses confirmation or creates a duplicate from the same confirmed intent.

### Scope

**In scope**:

- Manually requested backup creation by explicitly authorized users.
- Selection and controlled restoration of an eligible recovery point by explicitly authorized users.
- Scope and impact review, explicit confirmations, restoration reasons, current validation, state visibility, safe progress and failure feedback, integrity eligibility, protected audit history, duplicate prevention, concurrency control, and interruption handling.
- Complete-context recovery points covering every persistent record and private file required by the approved inventory for the selected school context.
- Display of externally determined retention or expiry status and prevention of restoration after policy-derived eligibility ends.

**Out of scope**:

- Any named storage provider, storage location, file format, transfer method, backup mechanism, encryption product, database feature, hosting model, operating system, deployment platform, or infrastructure topology.
- Automated or scheduled backups, schedule configuration, recurrence, reminders, or calendar behavior.
- Choosing or configuring retention duration, rotation, archival tiers, capacity quotas, deletion, purge, legal hold, or disposal workflows; only policy-derived retention or expiry status and its effect on restoration eligibility are in scope.
- Recovery-point download, upload, import, export, copying, editing, renaming, sharing, or migration between environments or contexts.
- Defining the backed-up data inventory, recovery-point objective, recovery-time objective, backup frequency, maintenance window, or service-availability commitment.
- Disaster-recovery failover, environment provisioning, replication, high availability, business-continuity orchestration, or infrastructure rebuilding.
- Individual-record undo, version browsing within backed-up content, selective item restoration, merge restoration, or previewing private backup contents.
- Mandatory two-person approval, external approval workflow, emergency-access policy, notifications, or automatic restoration.
- Role creation, permission assignment, authentication changes, general audit administration, audit retention configuration, or audit-event deletion.

### Source-Requirement Traceability

| Source | Source requirement | Covered by | Scope interpretation |
|--------|--------------------|------------|----------------------|
| SET-01 | Backups & restore | User Stories 1–3; FR-004–FR-023; Backup Operation, Recovery Point, and Restoration Operation entities | Authorized users can manually create complete-context recovery points covering all persistent records and private files required by an approved inventory and deliberately restore eligible ones, with policy-derived retention status, operation status, and protected history. Provider, technology, deployment, automation, retention period or configuration, other policy values, and adjacent recovery workflows are not inferred. |
| Constitution III–V | Least privilege, authorization, and privacy | FR-001–FR-003; Permissions and Security Boundaries | Product behavior derived from SET-01 is protected by separate operation grants, execution-time authorization, default denial, and privacy-minimized views without inventing roles. |
| Constitution VI–IX | Auditability, validation, reliability, and recovery | FR-005–FR-023; Edge Cases; Validation, Failure, and Integrity Expectations | Delivery safeguards require append-only evidence, consistent recovery points, current validation, no partial or false success, and an explicit recovery-required outcome while policy values remain external. |
| Constitution X | Accessible and localizable interfaces | FR-024–FR-025; SC-009 | Every user-facing backup and restoration journey follows existing accessibility, language, and presentation rules without expanding language scope. |

## Success Criteria *(mandatory)*

### Measurable Outcomes

SC-007 and SC-008 are measured with a written protocol (participants, task script, timing method, recognition instrument, and pass threshold) recorded as acceptance evidence; functional tests alone cannot satisfy them.

- **SC-001**: In acceptance testing, 100% of permitted backup and restoration operations can be initiated only by users holding the exact required capability for the current target context, and 100% of forbidden attempts cause zero state change and zero protected-detail disclosure.
- **SC-002**: Across valid test data sets, 100% of backups marked `Succeeded` pass policy-derived retention eligibility, completeness, readability, internal-consistency, alteration-detection, and compatibility checks before becoming eligible for restoration; 0% of expired, non-successful, or failing items are eligible.
- **SC-003**: Across valid restoration tests, 100% of operations marked `Succeeded` reproduce the complete approved scope of the selected recovery point and pass post-restore integrity and consistency verification before normal use resumes.
- **SC-004**: Across denial, validation, confirmation-expiry, duplicate, concurrency, execution-failure, interruption, audit-writer-failure, and post-verification-failure tests, 100% produce no false success, no undisclosed mixed state, and no more than one active operation for overlapping scope; after any started restoration fails or is interrupted, normal use resumes in 0% of cases until one complete authoritative state is verified.
- **SC-005**: In duplicate-submission testing, 100 repeated submissions of the same confirmed intent produce exactly one operation and one authoritative terminal outcome.
- **SC-006**: In audit verification, 100% of tested requests, confirmations or declines, starts, material transitions, denials, rejections, conflicts, integrity failures, interruptions, recovery-required outcomes, and terminal outcomes create the required privacy-minimized append-only evidence when the writer is available; 100% of evidence-writer failures prevent a false recorded success and raise one correlated safe alert.
- **SC-007**: At least 90% of representative authorized users correctly create a backup or prepare and confirm a restoration on their first attempt using valid prepared data, with a median interaction time of no more than two minutes excluding operation processing time.
- **SC-008**: At least 90% of representative authorized users correctly distinguish `Awaiting Confirmation`, `Validating`, `In Progress`, `Verifying`, `Succeeded`, `Failed`, `Interrupted`, `Declined`, `Rejected`, and `Recovery Required` from the presented status and identify the offered next action.
- **SC-009**: In accessibility acceptance testing, 100% of primary creation, restoration, status, confirmation, failure, and history journeys can be completed by keyboard with visible focus, meaningful assistive-technology context, associated error feedback, and no meaning conveyed by color alone.
- **SC-010**: Scope review finds zero assumed storage providers, technologies, schedules, retention periods, deployment platforms, backup inventories, recovery objectives, or excluded adjacent workflows in the specified product behavior.

## Assumptions

- Existing authentication and authorization can independently decide backup viewing, backup creation, restoration, and audit-history access for the current target context.
- An approved backup-scope policy exists before release and supplies the authoritative complete inventory and a safe summary for confirmation. The inventory includes every persistent record and private file required to restore the selected school context consistently; this specification does not define individual entries.
- Approved operational policy supplies any required recovery objectives, storage controls, retention and disposal rules, execution windows, monitoring expectations, and restoration exercise cadence. The feature consumes the resulting retention or expiry status but defines none of those values or user-facing policy-configuration workflows.
- A successful recovery point is immutable to ordinary users and remains distinguishable from later eligibility changes.
- Restoration may replace current in-scope state, so the initiating restore-authorized user must provide deliberate final confirmation and a reason; no second-person approval is required.
- The governed recovery path can verify or re-establish either the complete selected recovery point or the complete pre-restoration state after a failed or interrupted restoration. Until then, the affected context remains locked in `Recovery Required`; the means of recovery is not prescribed.
- The deployment serves one school branch, so "the selected school context" is the current branch context; cross-branch access and multi-branch restore orchestration are outside SET-01.
- The approved inventory excludes control-plane and audit storage, which must survive any restoration rather than be replaced by it. This exclusion is an inventory decision by the policy owner, not a user-facing option; audit history and operation records therefore remain intact across a restore.
- Users may leave a page while work continues; returning authorized users can retrieve current status from operation history.

## Dependencies

- Existing authentication, current target-context resolution, and authorization decisions for each protected operation.
- Approved backup-scope policy defining the authoritative complete-context inventory and safe scope summary without exposing private records or file contents.
- Approved operational policies defining storage protection, retention and disposal and exposing current retention eligibility, plus recovery objectives, allowed execution conditions, interruption recovery, monitoring, and restoration exercises outside this feature.
- A system capability able to capture and restore the approved scope while producing technology-agnostic completeness, readability, consistency, compatibility, and alteration-detection results.
- Existing protected append-only audit writer and restricted audit reader capable of recording and retrieving the required evidence.
- Existing privacy-safe observability and alerting path for operation and audit-evidence failures.
- Existing language, date/time presentation, accessibility, and active-context conventions.

## Constitution Compliance

- **Requirements authority and traceability**: PASS. Product behavior is bounded to SET-01; all unspecified policy values and technologies are dependencies or explicit exclusions.
- **Module ownership and separation**: PASS. Authorization, backup-scope policy, operational policy, execution capability, audit, and observability remain explicit boundaries; `plan.md` assigns an accountable owner to each component.
- **Least privilege, authorization, and privacy**: PASS. Each operation uses a separate current-context grant, denies by default, minimizes metadata, and never exposes backup contents through this feature.
- **Immutable auditability and historical integrity**: PASS. Sensitive requests, decisions, transitions, and outcomes require append-only evidence; recovery points cannot be edited or deleted through the feature.
- **Validation, duplicate prevention, and reliability**: PASS. Current revalidation, idempotent intent, non-overlap, integrity gates, post-restore verification, and recovery-required behavior cover invalid, concurrent, failed, and interrupted paths.
- **Test-first verification and interface quality**: PASS for specification readiness. Primary, negative, authorization, confirmation, concurrency, interruption, integrity, audit, accessibility, empty-state, and failure journeys have measurable acceptance coverage.
