# Tasks: Notices and Messages

**Input**: Design documents in `specs/018-notices-messages-MSG01-MSG02/`

**Traceability**: All product behavior maps to MSG-01 or MSG-02 in `Requirements.md`; task descriptions cite the relevant specification requirements and acceptance criteria.

**TDD rule**: For every story, write the listed tests first and verify they fail for the intended reason before implementing the behavior.

## Phase 1: Setup (Shared Infrastructure)

**Purpose**: Establish the target modular application layout and deterministic test harness. The repository currently contains specification artifacts only.

- [ ] T001 Create the target backend/frontend/test directory structure from `plan.md` in `backend/messaging/`, `frontend/messaging/`, and `tests/`
- [ ] T002 [P] Configure the repository test runner, coverage reporting, and test markers in `tests/config/runner-config`
- [ ] T003 [P] Add messaging environment/configuration schema with school time zone, enabled channels, channel limits, retention policy, and provider references in `backend/messaging/infrastructure/config/messaging-config`
- [ ] T004 [P] Add non-production fake provider fixtures for accepted, transient, permanent, timeout, and callback responses in `tests/fixtures/providers/`
- [ ] T005 [P] Add traceability map for MSG-01/MSG-02, FR-001–FR-077, and SC-001–SC-022 in `tests/traceability/notices-messages-matrix`

## Phase 2: Foundational (Blocking Prerequisites)

**Purpose**: Build shared primitives required by every user story.

- [ ] T006 Create relational migrations for school-scoped messaging tables, foreign-key references, unique constraints, and append-only protections in `backend/messaging/infrastructure/persistence/migrations/`
- [ ] T007 [P] Implement shared domain enums, lifecycle transitions, delivery statuses, normalized failure classes, and validation errors in `backend/messaging/domain/types`
- [ ] T008 [P] Implement server-side permission/school-campus-class scope guard used by every messaging command and query in `backend/messaging/application/authorization/scope-guard`
- [ ] T009 [P] Implement append-only audit writer with correlation IDs, permission context, outcome/reason fields, and body/contact redaction in `backend/messaging/infrastructure/audit/audit-writer`
- [ ] T010 [P] Implement structured logging/redaction policy that rejects message bodies, full contacts, consent details, and provider secrets in `backend/messaging/infrastructure/observability/redaction-policy`
- [ ] T011 Implement transactional outbox persistence and worker claim/lease primitives in `backend/messaging/infrastructure/outbox/`
- [ ] T012 Implement durable idempotency-key storage and uniqueness enforcement for message submit, scheduler fire, worker claim, retry, and resend in `backend/messaging/infrastructure/idempotency/`
- [ ] T013 [P] Define source-module ports for verified guardian links, enrolments, staff, teacher assignment, school settings, channel enablement, and permissions in `backend/messaging/application/ports/source-records`
- [ ] T014 [P] Implement provider-neutral adapter result types and port from `contracts/provider-adapter.md` in `backend/messaging/application/ports/provider-adapter`
- [ ] T015 [P] Write failing foundational tests for authorization denial, audit redaction, idempotency uniqueness, outbox atomicity, and lifecycle transition rejection in `tests/unit/foundation/`
- [ ] T016 Implement foundational unit/integration behavior until the tests in `tests/unit/foundation/` pass, preserving FR-001, FR-002, FR-067, FR-069, FR-070, FR-072, FR-073, and FR-074

**Checkpoint**: Foundation is ready; user-story work may proceed in parallel where dependencies permit.

## Phase 3: User Story 1 — Create and send a notice (Priority: P1, MVP)

**Goal**: Author, preview, approve when required, send, and track a notice for a permitted audience.

**Independent test**: Using a seeded active template and fake providers, create a class notice, preview audience/channel counts, send it once, and verify authorization, snapshot, lifecycle, delivery summary, idempotency, and audit evidence for MSG-01/MSG-02 (US1 scenarios 1–7; FR-003–FR-009, FR-018–FR-027, FR-041–FR-050, FR-057–FR-061).

### Tests for User Story 1 (write first)

- [ ] T017 [P] [US1] Write failing messaging-service contract tests for draft, preview, submit, schedule, cancel, and idempotent repeated submit in `tests/contract/messaging-service/notice-commands`
- [ ] T018 [P] [US1] Write failing authorization tests for author/sender/approver scope, self-approval, whole-school/all-staff approval, and denied record disclosure in `tests/integration/authorization/notice-send`
- [ ] T019 [P] [US1] Write failing end-to-end test for class notice creation, preview counts, send lifecycle, and accurate delivery summary in `tests/e2e/notices/create-send-notice`

### Implementation for User Story 1

- [ ] T020 [US1] Implement Message aggregate, immutable content/version reference, lifecycle transition guard, and approval context in `backend/messaging/domain/message`
- [ ] T021 [US1] Implement notice draft/preview/submit/schedule/cancel application commands using `contracts/messaging-service.md` in `backend/messaging/application/notice/notice-commands`
- [ ] T022 [US1] Implement message persistence and transactional message/snapshot/delivery/outbox commit in `backend/messaging/infrastructure/persistence/message-repository`
- [ ] T023 [US1] Implement approval gate requiring an independent approver only for whole-school/all-staff audiences, with rejection reason and audit event, in `backend/messaging/application/approval/approval-service`
- [ ] T024 [US1] Implement authenticated notice authoring and preview screens with per-channel audience counts and non-sensitive validation errors in `frontend/messaging/authoring/notice-editor`
- [ ] T025 [US1] Implement authenticated message command/query endpoints with scope enforcement and stable error categories in `backend/messaging/api/messages`
- [ ] T026 [US1] Make the tests in `tests/contract/messaging-service/notice-commands`, `tests/integration/authorization/notice-send`, and `tests/e2e/notices/create-send-notice` pass and record MSG-01/MSG-02 evidence in `tests/traceability/notices-messages-matrix`

## Phase 4: User Story 2 — Author and maintain templates (Priority: P1)

**Goal**: Create, validate, preview, activate, version, deactivate, and audit reusable message templates.

**Independent test**: A template manager creates an inactive version, rejects invalid placeholders/limits, activates it, edits it into a new immutable version, handles concurrent edit conflict, and verifies sent messages retain the old version (US2 scenarios 1–6; FR-010–FR-017, SC-003, SC-012).

### Tests for User Story 2 (write first)

- [ ] T027 [P] [US2] Write failing template contract tests for create, preview, activate, edit/version, deactivate, immutable history, and refusal to delete in `tests/contract/templates/template-commands`
- [ ] T028 [P] [US2] Write failing unit tests for placeholder allow-list, audience resolvability, email subject, channel limits, and optimistic version conflict in `tests/unit/templates/template-validation`
- [ ] T029 [P] [US2] Write failing integration test proving a sent message remains bound to the exact template version after later edits in `tests/integration/templates/version-immutability`

### Implementation for User Story 2

- [ ] T030 [P] [US2] Implement MessageTemplate and immutable TemplateVersion entities with activation/deactivation rules in `backend/messaging/domain/template`
- [ ] T031 [US2] Implement placeholder parser/resolver and per-channel length/subject validator in `backend/messaging/application/template/template-validator`
- [ ] T032 [US2] Implement template manager commands, optimistic conflict handling, and audit events in `backend/messaging/application/template/template-commands`
- [ ] T033 [US2] Implement template persistence, version uniqueness, and no-delete constraint in `backend/messaging/infrastructure/persistence/template-repository`
- [ ] T034 [US2] Implement template management UI with representative-data preview and activation/deactivation feedback in `frontend/messaging/templates/template-manager`
- [ ] T035 [US2] Implement template command/query endpoints and make tests in `tests/contract/templates/`, `tests/unit/templates/`, and `tests/integration/templates/` pass

## Phase 5: User Story 3 — Deliver through email, SMS, or WhatsApp (Priority: P1)

**Goal**: Deliver each recipient/channel independently, normalize provider outcomes, retry bounded transient failures, and show truthful status.

**Independent test**: Send one message over one, two, and three configured channels using fake adapters that return accepted, transient, permanent, timeout, and callback outcomes; verify per-channel records, `Sent` semantics, retry limits, partial failure, and no read/handset claims (US3 scenarios 1–7; FR-041–FR-056, SC-005, SC-007–SC-010, SC-020).

### Tests for User Story 3 (write first)

- [ ] T036 [P] [US3] Write failing provider-adapter contract tests for accepted, transient, permanent, timeout/unknown result, duplicate callback, malformed callback, and signature failure in `tests/contract/providers/provider-adapter`
- [ ] T037 [P] [US3] Write failing worker tests for three attempts/15 minutes, stop-on-acceptance, permanent no-retry, cancellation race, and partial success in `tests/integration/delivery/worker-retry`
- [ ] T038 [P] [US3] Write failing end-to-end delivery-status test covering email, SMS, WhatsApp, independent channel results, progress, and message summaries in `tests/e2e/delivery/channel-status`

### Implementation for User Story 3

- [ ] T039 [P] [US3] Implement DeliveryRecord and append-only DeliveryAttempt entities with exact status and retry fields from `data-model.md` in `backend/messaging/domain/delivery`
- [ ] T040 [P] [US3] Implement email adapter with provider correlation, acceptance mapping, signed callback normalization, and no-PII metadata in `backend/messaging/infrastructure/providers/email-adapter`
- [ ] T041 [P] [US3] Implement SMS adapter with acceptance mapping, normalized transient/permanent failures, and callback normalization in `backend/messaging/infrastructure/providers/sms-adapter`
- [ ] T042 [P] [US3] Implement WhatsApp adapter with configured template reference, opt-in precondition, acceptance mapping, and signed callback normalization in `backend/messaging/infrastructure/providers/whatsapp-adapter`
- [ ] T043 [US3] Implement delivery worker using outbox claims, stable idempotency keys, bounded retry policy, independent channel processing, and append-only attempts in `backend/messaging/infrastructure/outbox/delivery-worker`
- [ ] T044 [US3] Implement provider webhook ingestion, callback deduplication, and diagnostic reconciliation without downgrading accepted `Sent` or adding read/handset status in `backend/messaging/infrastructure/providers/webhook-ingestion`
- [ ] T045 [US3] Implement delivery-status queries/UI with text labels, accurate Pending counts, masked contacts, and message-level derived summaries in `backend/messaging/api/delivery-status` and `frontend/messaging/delivery-status/`
- [ ] T046 [US3] Make tests in `tests/contract/providers/`, `tests/integration/delivery/`, and `tests/e2e/delivery/` pass and verify MSG-02 traceability

## Phase 6: User Story 4 — Validate audiences and recipients (Priority: P1)

**Goal**: Resolve only in-scope verified recipients, apply contact/consent rules, deduplicate safely, and freeze a reproducible send snapshot.

**Independent test**: Resolve verified/unverified links, inactive staff, duplicate/shared contacts, missing/malformed contacts, withdrawn consent, and student-specific placeholders; verify preview counts, zero unauthorized sends, and immutable snapshot behavior (US4 scenarios 1–6; FR-033–FR-040, SC-002, SC-003, SC-021).

### Tests for User Story 4 (write first)

- [ ] T047 [P] [US4] Write failing audience resolver tests for whole-school guardians, class, selected individuals, all staff, scope denial, and zero eligible recipients in `tests/unit/audience/audience-resolver`
- [ ] T048 [P] [US4] Write failing recipient validation tests for verification, contact format, WhatsApp opt-in, any-channel withdrawal, shared contacts, student placeholders, and per-channel counts in `tests/integration/audience/recipient-validation`
- [ ] T049 [P] [US4] Write failing snapshot consistency test proving roster/contact changes after send start do not alter deliveries in `tests/integration/audience/snapshot-freeze`

### Implementation for User Story 4

- [ ] T050 [US4] Implement AudienceSnapshot and RecipientSnapshot entities with exclusion reasons and per-channel counts in `backend/messaging/domain/audience`
- [ ] T051 [US4] Implement authoritative audience resolver using source-module ports, actor scope, verified relationships, active enrolment/staff, and deterministic deduplication in `backend/messaging/application/audience/audience-resolver`
- [ ] T052 [US4] Implement contact normalization/format validation, WhatsApp opt-in check, any-channel withdrawal handling, and student-specific rendering rules in `backend/messaging/application/audience/recipient-validator`
- [ ] T053 [US4] Implement atomic snapshot persistence with contact freezing and preview-vs-send count delta reporting in `backend/messaging/infrastructure/persistence/audience-repository`
- [ ] T054 [US4] Integrate audience preview and send-time resolution into notice/message commands and make tests in `tests/unit/audience/` and `tests/integration/audience/` pass

## Phase 7: User Story 5 — Schedule and send PTM messages (Priority: P2)

**Goal**: Create class-scoped PTM messages with required meeting information and immutable correction history.

**Independent test**: Reject missing/invalid PTM date, start time, location, class, teacher, assignment, and audience; send a valid class PTM message and verify meeting detail with per-recipient statuses (US5 scenarios 1–5; FR-028–FR-032, SC-011, SC-021).

### Tests for User Story 5 (write first)

- [ ] T055 [P] [US5] Write failing PTM validation tests for required fields, current-session class, assigned teacher, valid time, and class-only audience in `tests/unit/ptm/ptm-validation`
- [ ] T056 [P] [US5] Write failing PTM integration test for schedule/send, delivery detail, and correction-as-new-message behavior in `tests/integration/ptm/ptm-message-lifecycle`

### Implementation for User Story 5

- [ ] T057 [US5] Implement PTMDetail entity and validation rules for meeting date, start time, location, class, teacher, assignment, and correction link in `backend/messaging/domain/ptm`
- [ ] T058 [US5] Implement PTM message commands restricting the audience to verified guardians plus student accounts in the selected class in `backend/messaging/application/ptm/ptm-commands`
- [ ] T059 [US5] Implement PTM authoring UI with required meeting fields, class/teacher consistency feedback, and configured time zone display in `frontend/messaging/authoring/ptm-editor`
- [ ] T060 [US5] Add PTM detail and correction references to message APIs, persistence, delivery views, and audit events in `backend/messaging/api/ptm` and `backend/messaging/infrastructure/persistence/ptm-repository`
- [ ] T061 [US5] Make tests in `tests/unit/ptm/` and `tests/integration/ptm/` pass and verify FR-028–FR-032 traceability

## Phase 8: User Story 6 — Read notices on the notice board (Priority: P2)

**Goal**: Show authenticated readers only active notices whose snapshotted audience includes them.

**Independent test**: Open the board as guardian, staff, student, and out-of-audience users; verify newest-first active notices, no cross-audience disclosure, withdrawal behavior, time zone, keyboard operation, and text statuses (US6 scenarios 1–5; FR-062–FR-066, SC-014, SC-018, SC-019, SC-022).

### Tests for User Story 6 (write first)

- [ ] T062 [P] [US6] Write failing board authorization/query tests for guardian, student, staff, unauthenticated, and out-of-audience visibility in `tests/integration/notice-board/board-visibility`
- [ ] T063 [P] [US6] Write failing accessibility and withdrawal tests for keyboard flow, labels, non-color statuses, newest-first ordering, and hidden withdrawn notices in `tests/e2e/notice-board/board-accessibility`

### Implementation for User Story 6

- [ ] T064 [US6] Implement authenticated notice-board query filtered by snapshotted audience and reader scope in `backend/messaging/application/notice-board/board-query`
- [ ] T065 [US6] Implement notice withdrawal command with authorization, required reason, audit, and no-recall semantics in `backend/messaging/application/notice-board/withdrawal`
- [ ] T066 [US6] Implement notice-board API and frontend with configured time zone, newest-first cards, keyboard operation, meaningful labels, and text-based statuses in `backend/messaging/api/notice-board` and `frontend/messaging/notice-board/`
- [ ] T067 [US6] Make tests in `tests/integration/notice-board/` and `tests/e2e/notice-board/` pass and verify MSG-01 board traceability

## Phase 9: User Story 7 — Review messaging history (Priority: P3)

**Goal**: Let authorized reviewers reconstruct message authoring through delivery without exposing unnecessary private data.

**Independent test**: Review a message with authoring, approval, scheduling, send, retry, cancel, resend, withdrawal, and denial events; verify chronological reconstruction, masked contacts, scoped access, and audit of the review itself (US7 scenarios 1–3; FR-067–FR-071, SC-015).

### Tests for User Story 7 (write first)

- [ ] T068 [P] [US7] Write failing history authorization/redaction tests for reviewer scope, message-read grant, masked contacts, and denied existence disclosure in `tests/integration/history/history-access`
- [ ] T069 [P] [US7] Write failing audit reconstruction test covering every required action and correlation reference in `tests/integration/history/audit-reconstruction`

### Implementation for User Story 7

- [ ] T070 [US7] Implement scoped history query joining immutable message, template, approval, snapshot, delivery, attempt, withdrawal, and audit records in `backend/messaging/application/history/history-query`
- [ ] T071 [US7] Implement history reviewer UI with masked contact defaults, permission-gated message content, chronological events, and non-sensitive failure reasons in `frontend/messaging/history/history-reviewer`
- [ ] T072 [US7] Make tests in `tests/integration/history/` pass and verify FR-067–FR-071 and SC-015 traceability

## Phase 10: Polish and Cross-Cutting Validation

- [ ] T073 [P] Add database/concurrency tests for duplicate submits, concurrent schedules, duplicate workers, retry/resend races, and cancellation during sending in `tests/integration/concurrency/notices-messages`
- [ ] T074 [P] Add privacy regression tests proving bodies, contacts, consent, provider secrets, and raw provider payloads are absent from ordinary logs/errors/files in `tests/integration/privacy/notices-messages`
- [ ] T075 [P] Add accessibility/localization/time-zone tests for authoring, delivery status, PTM, board, and history interfaces in `tests/e2e/accessibility/notices-messages`
- [ ] T076 [P] Add performance tests for 1,000/2,000-recipient sends, 12-month retained notices, delivery status, message list, and board views in `tests/performance/notices-messages`
- [ ] T077 Run every scenario in `specs/018-notices-messages-MSG01-MSG02/quickstart.md`, attach evidence to `tests/evidence/notices-messages/`, and update the traceability matrix in `tests/traceability/notices-messages-matrix`
- [ ] T078 Review provider adapter configuration, secret handling, webhook signature verification, retention, backup/recovery, and operational alerts in `backend/messaging/infrastructure/operations/notices-messages`
- [ ] T079 [P] [US1] Write failing duplicate-warning test for the same author, title, audience, channels, and send time, including explicit confirmation and separate message creation in `tests/integration/notices/duplicate-warning`
- [ ] T080 [P] [US3] Write failing authorization/integration tests for manual retry and resend requiring corrected eligibility, actor permission, recorded reason, new attempt lineage, and no implicit duplicate in `tests/integration/delivery/manual-retry-resend`
- [ ] T081 [P] Write failing rejection-atomicity tests proving unresolved placeholders, empty audiences, invalid PTM data, invalid schedules, and disabled channels create no snapshot or delivery in `tests/integration/messaging/rejection-atomicity`
- [ ] T082 [P] Add role-by-role privacy matrix tests for author, sender, board reader, and history reviewer across preview, delivery list, board, and history in `tests/integration/privacy/recipient-visibility`
- [ ] T083 [P] Add encrypted messaging-record backup and restore implementation in `backend/messaging/infrastructure/operations/backup-restore`
- [ ] T084 [P] Add scheduled restore verification and measurable recovery-objective checks for messaging records in `tests/integration/operations/messaging-recovery`

## Dependencies and Execution Order

### Phase dependencies

1. Phase 1 setup precedes Phase 2.
2. Phase 2 is blocking for every user story.
3. US1, US2, US3, and US4 can begin in parallel after Phase 2, but a complete US1 send requires the US3 delivery worker and US4 audience resolver integration.
4. US5 depends on US1 and US4 message/audience primitives.
5. US6 depends on US1 snapshot/message persistence.
6. US7 depends on audit and immutable records from Phases 2–9.
7. Phase 10 follows the desired story set and is required before release.

### User story order

`Foundation → (US1 || US2 || US3 || US4) → (US5 || US6) → US7 → Polish`

## Parallel execution examples

```text
After Phase 2:
- T027–T035: template tests and implementation
- T036–T046: provider contracts, adapters, worker, and status UI
- T047–T054: audience and recipient resolution
- T017–T026: notice authoring and send orchestration

After US1/US4 primitives:
- T055–T061: PTM flow
- T062–T067: notice board

After all story work:
- T073–T084: concurrency, privacy, accessibility, performance, quickstart, operations, recovery, and remediation tests
```

## Implementation Strategy

### MVP first

1. Complete Phases 1–2.
2. Complete US1 with seeded active templates, US4 audience resolution, and the fake provider path from US3.
3. Validate class notices end-to-end, including authorization, snapshotting, idempotency, delivery status, and audit evidence.
4. Then add production adapters, template management, PTM, notice board, and history incrementally.

### Traceability rule

Every implementation task must add or update a test mapped to the relevant MSG-01/MSG-02 requirement and acceptance criterion. No provider-specific behavior may become a new product status or audience rule.
