# Tasks: Fee Reminders (FEE-09)

**Input**: Design documents from `/specs/014-fee-reminders/`  
**Prerequisites**: `plan.md`, `spec.md`, `research.md`, `data-model.md`, `contracts/`, `quickstart.md`

**Tests**: Included because the plan and constitution require test-first verification for domain rules, contracts, concurrency, privacy, accessibility, performance, and operations.

**Organization**: Tasks are grouped by user story so each story can be implemented and validated independently after the shared foundation.

## Format: `[ID] [P?] [Story] Description`

- **[P]**: Can run in parallel (different files, no dependency on an incomplete task)
- **[Story]**: `US1`-`US5`, mapped to the user stories in `spec.md`
- Every task includes an exact file path or directory path.

## Path Conventions

- API: `apps/api/src/modules/fee-reminders/`
- Staff web: `apps/web/src/features/fee-reminders/`
- Shared contracts: `packages/contracts/src/fee-reminders/`
- Database: `prisma/schema.prisma`, `prisma/migrations/0014_fee_reminders/`
- Tests: `tests/fee-reminders/`

---

## Phase 1: Setup (Shared Infrastructure)

**Purpose**: Create the feature skeleton and shared test/contract scaffolding.

- [ ] T001 Create the fee-reminder module, staff feature, shared contract, migration, and test directories per `plan.md` under `apps/api/src/modules/fee-reminders/`, `apps/web/src/features/fee-reminders/`, `packages/contracts/src/fee-reminders/`, `prisma/migrations/0014_fee_reminders/`, and `tests/fee-reminders/`
- [ ] T002 [P] Copy/validate the nine contract artifacts from `specs/014-fee-reminders/contracts/` into `packages/contracts/src/fee-reminders/` and generate TypeScript types/validators
- [ ] T003 [P] Add npm scripts for `test:unit`, `test:integration`, `test:contract`, `test:concurrency`, `test:e2e`, `test:a11y`, `test:security`, `test:performance`, and `test:operations` scoped to fee reminders in `package.json`
- [ ] T004 [P] Create fixture seeds for school time zone, policy values, academic sessions/classes, students, dues, guardians, consent/opt-out, and MSG-02 sandbox responses in `tests/fee-reminders/fixtures/`
- [ ] T005 [P] Add the proposed permission keys to the ROL mapping in `apps/api/src/modules/identity-access/permissions.ts`
- [ ] T006 [P] Register the fee-reminder OpenAPI document and contract-test harness in `apps/api/src/modules/fee-reminders/http/openapi.ts`
- [ ] T007 [P] Add observability constants, metric names, and PII-safe correlation logging helpers in `apps/api/src/modules/fee-reminders/infrastructure/observability.ts`
- [ ] T008 [P] Add a feature runbook skeleton covering scheduler, queue leases, provider outage, failed runs, and retention in `docs/runbooks/fee-reminders.md`
- [ ] T008a [P] Author failing foundational schema tests for migration constraints, partial indexes, append-only triggers, policy seed, and sent-snapshot protection in `tests/fee-reminders/integration/foundation-schema.integration.spec.ts`
- [ ] T008b [P] Author failing foundational contract tests for the consumed dues, recipient, messaging capability/dispatch/delivery, and domain-event schemas in `tests/fee-reminders/contract/foundation-contracts.contract.spec.ts`
- [ ] T008c [P] Author failing foundational unit tests for school-date handling, masking/hashing, permission guards, error mapping, and idempotency-key replay in `tests/fee-reminders/unit/foundation.spec.ts`
- [ ] T008d [P] Verify or extend the FEE-05 bulk dues read projection with bounded pagination, due date, outstanding amount, settlement/void state, and stale/malformed data in `tests/fee-reminders/contract/fee05-dues-read.contract.spec.ts`
- [ ] T008e [P] Verify or extend the Admission/Student recipient-directory read with active portal account, verified guardians, consent, opt-out, preferred channel, opaque refs, and normalized hashes in `tests/fee-reminders/contract/recipient-directory.contract.spec.ts`
- [ ] T008f [P] Verify or extend MSG-02 capabilities, dispatch idempotency, and delivery confirmation contracts in `tests/fee-reminders/contract/msg02.contract.spec.ts`
- [ ] T008g [P] Verify or extend the STU-03 reminder read adapter contract in `tests/fee-reminders/contract/stu03-read.contract.spec.ts`
- [ ] T008h [P] Verify ROL permission keys and scope mapping in `tests/fee-reminders/contract/rol-permissions.contract.spec.ts`
- [ ] T008i [P] Verify Settings values for time zone, PKR, locale, school name, send window, backoff, and retention in `tests/fee-reminders/contract/settings.contract.spec.ts`

---

## Phase 2: Foundational (Blocking Prerequisites)

**Purpose**: Shared schema, source ports, authorization, queue, and evidence infrastructure required by every user story.

**Test-first gate**: T008a-T008c MUST be authored and observed failing before T009-T030. T008d-T008i are Phase 0 integration gates; missing source contracts block implementation.

**CRITICAL**: No user-story work should begin until this phase is complete.

- [ ] T009 Create Prisma models for `ReminderPolicy`, `ReminderRun`, `FeeReminder`, `ReminderObligation`, `OverdueSequence`, `OverdueSequenceObligation`, `ReminderRecipient`, `ReminderChannelAttempt`, `ReminderDeliveryAttempt`, `ReminderSuppression`, `ReminderRequest`, `ReminderHistoryEvent`, and `ReminderAuditEvent` in `prisma/schema.prisma`
- [ ] T010 Create migration `0014_fee_reminders` in `prisma/migrations/0014_fee_reminders/migration.sql` with all tables, foreign keys, indexes, and constraints from `data-model.md`, including `UNIQUE(FeeReminder.student_id, cycle_date)`, `UNIQUE(ReminderRecipient.reminder_id, recipient_type, recipient_ref)`, `UNIQUE(ReminderChannelAttempt.recipient_id, channel)`, `UNIQUE(ReminderChannelAttempt.reminder_id, channel, delivery_key)`, `UNIQUE(ReminderDeliveryAttempt.channel_attempt_id, attempt_no)`, `UNIQUE(ReminderRequest.actor_user_id, idempotency_key)`, `automatic_attempt_count BETWEEN 0 AND 4`, and `overdue_count BETWEEN 0 AND 3`
- [ ] T011 [P] Add append-only triggers for `ReminderHistoryEvent` and `ReminderAuditEvent`, plus sent-snapshot protection for `FeeReminder`, in `prisma/migrations/0014_fee_reminders/migration.sql`
- [ ] T012 [P] Seed exactly one active `ReminderPolicy` row with `lead_days = 7`, `due_date_enabled = true`, `overdue_interval_days = 7`, `max_overdue_reminders = 3`, `retry_max_attempts = 3`, exactly three strictly increasing `backoff_seconds`, a valid school-local send window, enabled-channel subset, fallback order, and `retention_years >= 10` in `prisma/migrations/0014_fee_reminders/seed.sql`
- [ ] T013 [P] Implement domain enums, constants, and Zod schemas for due states, reminder types/statuses, recipient statuses, attempt statuses, channels, suppression scopes, and permission keys in `apps/api/src/modules/fee-reminders/domain/enums.ts` and `apps/api/src/modules/fee-reminders/domain/schemas.ts`
- [ ] T014 [P] Implement the school-date/time-zone service using Settings, with no client-supplied date, in `apps/api/src/modules/fee-reminders/application/school-clock.ts`
- [ ] T015 [P] Implement contact normalization, SHA-256 hashing, and masking utilities in `apps/api/src/modules/fee-reminders/domain/contact-privacy.ts`
- [ ] T016 [P] Implement correlation-ID propagation and PII-safe logging in `apps/api/src/modules/fee-reminders/infrastructure/logger.ts`
- [ ] T017 Implement the FEE-05 dues read adapter with bounded pagination, 2-second timeout, malformed/stale-data detection, and no direct billing/collection table access in `apps/api/src/modules/fee-reminders/ports/dues-read.adapter.ts`
- [ ] T018 [P] Implement the FEE-04 challan/void status adapter if the dues read does not already expose void state, in `apps/api/src/modules/fee-reminders/ports/challan-status.adapter.ts`
- [ ] T019 Implement the Admission/Student recipient-directory adapter for active portal accounts, verified guardians, consent, opt-out, preferred channel, opaque contact refs, and normalized hashes in `apps/api/src/modules/fee-reminders/ports/recipient-directory.adapter.ts`
- [ ] T020 [P] Implement the MSG-02 channel-capabilities adapter in `apps/api/src/modules/fee-reminders/ports/messaging-capabilities.adapter.ts`
- [ ] T021 [P] Implement the MSG-02 dispatch adapter with one dispatch per attempt, idempotency key, safe error mapping, and no raw contact logging in `apps/api/src/modules/fee-reminders/ports/messaging-dispatch.adapter.ts`
- [ ] T022 [P] Implement the MSG-02 delivery-confirmation event adapter in `apps/api/src/modules/fee-reminders/ports/messaging-delivery.adapter.ts`
- [ ] T023 [P] Implement the Settings provider for school name, time zone, PKR, locale, send window, backoff, and retention in `apps/api/src/modules/fee-reminders/ports/settings.adapter.ts`
- [ ] T024 [P] Implement the shared audit writer adapter with fail-closed behavior for sensitive actions in `apps/api/src/modules/fee-reminders/ports/audit.adapter.ts`
- [ ] T025 Implement ROL authorization guards, scope resolution, and denial behavior in `apps/api/src/modules/fee-reminders/http/guards/fee-reminder.guard.ts`
- [ ] T026 Implement Prisma repositories for reminders, obligations, sequences, recipients, channel attempts, delivery attempts, suppressions, requests, history, and audit in `apps/api/src/modules/fee-reminders/infrastructure/repositories/`
- [ ] T027 Implement the PostgreSQL lease queue with `FOR UPDATE SKIP LOCKED`, lease owner/expiry, bounded batches, and stale-retry cancellation in `apps/api/src/modules/fee-reminders/infrastructure/lease-queue.ts`
- [ ] T028 Implement append-only history/audit write helpers and transaction boundaries in `apps/api/src/modules/fee-reminders/application/evidence.service.ts`
- [ ] T029 Implement API error mapping to the OpenAPI `Problem` codes and idempotency-key handling in `apps/api/src/modules/fee-reminders/http/problem-mapper.ts` and `apps/api/src/modules/fee-reminders/http/idempotency.ts`
- [ ] T030 Wire the fee-reminder module, scheduler registration, and worker bootstrap in `apps/api/src/modules/fee-reminders/fee-reminders.module.ts` and `apps/api/src/modules/fee-reminders/workers/bootstrap.ts`
- [ ] T031 [P] Run the foundational schema tests authored in T008a against the migration and record passing evidence in `tests/fee-reminders/integration/foundation-schema.integration.spec.ts`
- [ ] T032 [P] Run the foundational contract tests authored in T008b against the copied contracts and record passing evidence in `tests/fee-reminders/contract/foundation-contracts.contract.spec.ts`
- [ ] T033 [P] Run the foundational unit tests authored in T008c against the shared infrastructure and record passing evidence in `tests/fee-reminders/unit/foundation.spec.ts`

**Checkpoint**: Foundation ready. User stories can begin.

---

## Phase 3: User Story 1 - Identify students with unpaid or approaching-due fees (Priority: P1)

**Goal**: A scope-aware worklist derived from FEE-05 dues, with eligibility, due states, totals, most urgent due date, next reminder status, data issues, and filters.

**Independent Test**: Seed unpaid, partially paid, paid, approaching, due-today, overdue, voided, zero-outstanding, and missing-due-date students; verify the worklist includes exactly eligible students, correct amounts/due states, excludes settled/voided, applies class/session scope, and refreshes without stale amounts.

### Tests for User Story 1

- [ ] T034 [P] [US1] Unit-test due-state classification, eligibility, consolidation, and worklist derivation in `tests/fee-reminders/unit/us1-worklist.spec.ts`
- [ ] T035 [P] [US1] Contract-test worklist list/detail endpoints, filters, `Problem` responses, and permissions in `tests/fee-reminders/contract/us1-worklist.contract.spec.ts`
- [ ] T036 [P] [US1] Integration-test dues read, scope filtering, current reminder status, data issues, and no stale amount in `tests/fee-reminders/integration/us1-worklist.integration.spec.ts`
- [ ] T037 [P] [US1] E2E/accessibility-test worklist filters, detail, keyboard operation, labels, focus, and non-color status in `tests/fee-reminders/e2e/us1-worklist.e2e.spec.ts`

### Implementation for User Story 1

- [ ] T038 [P] [US1] Implement the due-state classifier for not-yet-approaching, approaching, due-today, overdue, settled, voided, and missing-due-date in `apps/api/src/modules/fee-reminders/domain/due-state.ts`
- [ ] T039 [P] [US1] Implement the worklist projection from FEE-05 dues plus current reminder state, including total outstanding, most urgent due date/state, next reminder status, last outcome, recipient state, and data issues in `apps/api/src/modules/fee-reminders/application/worklist-query.ts`
- [ ] T040 [P] [US1] Implement scope-aware worklist filters and pagination in `apps/api/src/modules/fee-reminders/infrastructure/repositories/worklist.repository.ts`
- [ ] T041 [US1] Implement `GET /fee-reminders/worklist` and `GET /fee-reminders/students/{studentId}/worklist` in `apps/api/src/modules/fee-reminders/http/worklist.controller.ts`
- [ ] T042 [US1] Implement the staff worklist page, filters, table, and detail view in `apps/web/src/features/fee-reminders/worklist/`
- [ ] T043 [US1] Implement refresh behavior, data-issue badges, no-deliverable-recipient state, suppression state, and no editable balance in `apps/web/src/features/fee-reminders/worklist/`
- [ ] T044 [US1] Enforce `fee.reminder.view`/`fee.reminder.view_all`, class/session/student scope, and non-disclosing denial for worklist requests in `apps/api/src/modules/fee-reminders/http/worklist.controller.ts`

**Checkpoint**: US1 is independently functional and testable.

---

## Phase 4: User Story 2 - Send approaching-due reminders to verified recipients (Priority: P1)

**Goal**: Generate one consolidated approaching-due reminder per student/cycle, resolve the student portal and eligible guardians, deliver through MSG-02 with preferred-channel/fallback/retry rules, and support audited manual send/resend without duplicates.

**Independent Test**: Seed approaching, paid, partially paid, voided, and missing-due-date fees; verify eligible students receive one reminder per cycle/recipient, one successful external message per guardian, correct content, no duplicate on repeated runs, settled students receive nothing, and manual send/resend follows the cap and duplicate rules.

### Tests for User Story 2

- [ ] T045 [P] [US2] Unit-test cycle triggering, consolidation, recipient preference/fallback, retry/backoff, permanent failure, manual send/resend, and no-op resend in `tests/fee-reminders/unit/us2-approaching-reminders.spec.ts`
- [ ] T046 [P] [US2] Contract-test manual send/resend, MSG-02 dispatch/delivery/capabilities, recipient read, and domain events in `tests/fee-reminders/contract/us2-reminder-delivery.contract.spec.ts`
- [ ] T047 [P] [US2] Integration-test generation, in-system availability, queue leasing, dispatch, retries, fallback, delivery confirmation, and no-recipient handling in `tests/fee-reminders/integration/us2-reminder-delivery.integration.spec.ts`
- [ ] T048 [P] [US2] Concurrency-test repeated cycles, concurrent manual sends, shared normalized contacts, duplicate dispatch IDs, and lease expiry in `tests/fee-reminders/concurrency/us2-reminder-concurrency.spec.ts`
- [ ] T049 [P] [US2] E2E/accessibility-test manual send/resend dialogs, reasons, outcomes, and keyboard operation in `tests/fee-reminders/e2e/us2-manual-send.e2e.spec.ts`

### Implementation for User Story 2

- [ ] T050 [P] [US2] Implement the any-obligation cycle trigger with most-urgent classification, cap gating, 7-day approaching, due-date, catch-up, and no-backdate rules in `apps/api/src/modules/fee-reminders/domain/reminder-cycle.ts`; a less-urgent trigger must not advance or consume the most urgent overdue sequence's cap
- [ ] T051 [P] [US2] Implement consolidated reminder creation and immutable snapshots for total outstanding, covered obligations, due date, due state, student/class/school names, and item count in `apps/api/src/modules/fee-reminders/application/generate-reminder.ts`
- [ ] T052 [P] [US2] Implement recipient resolution with active portal account, verified guardians, consent, opt-out, preferred channel, fallback order, and normalized-contact dedupe in `apps/api/src/modules/fee-reminders/application/resolve-recipients.ts`
- [ ] T053 [P] [US2] Implement in-system recipient creation and portal availability without marking it externally delivered in `apps/api/src/modules/fee-reminders/application/in-system-recipient.ts`
- [ ] T054 [P] [US2] Implement channel selection and fallback order, skipping unconfigured, unauthorized, unverified, and opted-out channels in `apps/api/src/modules/fee-reminders/domain/channel-policy.ts`
- [ ] T055 [US2] Implement the generation worker and `ReminderRun` creation for scheduler ticks in `apps/api/src/modules/fee-reminders/workers/generation.worker.ts`
- [ ] T056 [US2] Implement the delivery worker with initial attempt plus 3 retries, strictly increasing backoff, current-channel retry before fallback, and permanent-failure handling in `apps/api/src/modules/fee-reminders/workers/delivery.worker.ts`
- [ ] T057 [US2] Implement delivery-status reconciliation so `ACCEPTED` provisionally stops fallback, only a confirmation event sets `DELIVERED`, and a later delivery-failure event moves the attempt to `FAILED` and resumes fallback only when no other external channel succeeded in `apps/api/src/modules/fee-reminders/application/delivery-status.ts`
- [ ] T058 [US2] Implement send-time eligibility re-check, pending recalculation, sent-snapshot immutability, and cancellation/supersession of queued attempts in `apps/api/src/modules/fee-reminders/application/send-time-recheck.ts`
- [ ] T059 [US2] Implement manual send/resend with mandatory reason, current-cycle recomputation, overdue-cap accounting, failed-recipient-only resend, and audited `NO_FAILED_RECIPIENTS` no-op in `apps/api/src/modules/fee-reminders/application/manual-send.ts`
- [ ] T060 [US2] Implement `POST /fee-reminders/manual-send` and `POST /fee-reminders/{reminderId}/resend` with `Idempotency-Key` handling in `apps/api/src/modules/fee-reminders/http/manual-send.controller.ts`
- [ ] T061 [US2] Implement the staff manual send/resend dialog with required reason, outcome display, and duplicate/no-op messaging in `apps/web/src/features/fee-reminders/manual-send/`
- [ ] T062 [US2] Emit domain events and append history/audit entries for scheduling, queuing, attempts, acceptance, delivery, failure, retry, fallback, manual send, resend, and pre-reminder condition events in `apps/api/src/modules/fee-reminders/application/reminder-events.ts`
- [ ] T063 [US2] Implement no-deliverable-recipient and recipient-resolution-failure conditions in worklist/history without sending externally in `apps/api/src/modules/fee-reminders/application/recipient-failures.ts`
- [ ] T064 [US2] Implement channel-capability unavailability behavior: skip unconfigured channels, keep queued/failed with a reason, and never create a false success in `apps/api/src/modules/fee-reminders/application/channel-availability.ts`

**Checkpoint**: US2 is independently functional and testable; US1 and US2 can be demonstrated together.

---

## Phase 5: User Story 3 - Send overdue reminders and stop when the fee is settled (Priority: P2)

**Goal**: Weekly overdue reminders with a per-sequence 3-reminder cap, partial-payment preservation, new due-date/new-obligation sequence reset, settlement/void stop, suppression/lift, and most-urgent consolidation.

**Independent Test**: Take an unpaid fee past due, run overdue cycles, record partial and full payments, change a due date, add a new obligation, and suppress/lift; verify cadence, amount updates, cap preservation/reset rules, stop reasons, and history.

### Tests for User Story 3

- [ ] T065 [P] [US3] Unit-test overdue sequences, cap, partial payment, new due date/new obligation, settlement/void, suppression pause/resume with preserved count, and most-urgent consolidation in `tests/fee-reminders/unit/us3-overdue.spec.ts`
- [ ] T066 [P] [US3] Contract-test suppression create/lift endpoints, reasons, permissions, and `Problem` responses in `tests/fee-reminders/contract/us3-suppression.contract.spec.ts`
- [ ] T067 [P] [US3] Integration-test overdue cadence, partial payment, full settlement, void, due-date change, new obligation, suppression/lift resuming the same sequence with its existing count, and stale-data cancellation in `tests/fee-reminders/integration/us3-overdue.integration.spec.ts`
- [ ] T068 [P] [US3] E2E/accessibility-test overdue worklist, suppression/lift dialogs, reasons, and history visibility in `tests/fee-reminders/e2e/us3-overdue-suppression.e2e.spec.ts`

### Implementation for User Story 3

- [ ] T069 [P] [US3] Implement `OverdueSequence` and `OverdueSequenceObligation` domain services for opening, linking, deactivating, closing, and preserving counts in `apps/api/src/modules/fee-reminders/domain/overdue-sequence.ts`
- [ ] T070 [P] [US3] Implement overdue trigger/cadence and sequence selection so the most urgent open sequence's cap applies in `apps/api/src/modules/fee-reminders/application/overdue-reminder.ts`
- [ ] T071 [P] [US3] Implement partial-payment preservation, settlement/void stop, due-date-change recalculation, and new-obligation/new-due-date sequence reset in `apps/api/src/modules/fee-reminders/application/overdue-lifecycle.ts`
- [ ] T072 [P] [US3] Implement student- and obligation-scoped suppression/lift with mandatory reason, pending cancellation, future-cycle stop, and sequence pause/resume without closing or resetting the overdue count in `apps/api/src/modules/fee-reminders/application/suppression.ts`
- [ ] T073 [US3] Implement `POST /fee-reminders/suppressions` and `POST /fee-reminders/suppressions/{suppressionId}/lift` in `apps/api/src/modules/fee-reminders/http/suppression.controller.ts`
- [ ] T074 [US3] Implement the staff suppression/lift UI and history display in `apps/web/src/features/fee-reminders/suppressions/`
- [ ] T075 [US3] Implement consolidated reminders for students with both approaching and overdue items, classified by the most urgent due state and listing covered items without double-counting in `apps/api/src/modules/fee-reminders/application/consolidation.ts`
- [ ] T076 [US3] Implement overdue send-time re-checks for settlement, void, amount change, due-date change, and suppression in `apps/api/src/modules/fee-reminders/application/overdue-recheck.ts`
- [ ] T077 [US3] Surface cap/stop state, overdue ordinal, suppression state, and stop reason in worklist/history projections in `apps/api/src/modules/fee-reminders/application/worklist-query.ts`

**Checkpoint**: US3 is independently functional and testable; US1-US3 can be demonstrated together.

---

## Phase 6: User Story 4 - Review reminder history and delivery outcomes (Priority: P2)

**Goal**: Append-only, filterable reminder history and audit evidence with recipient/channel/status, amount/due-date snapshots, failure reasons, actor/system, correlation, masking, and permission enforcement.

**Independent Test**: Generate successful, failed, cancelled, suppressed, and retried reminders; verify each event appears once with recipient, channel, status, timestamps, amount snapshot, due date, and failure reason; verify pre-reminder condition events carry condition/cycle instead of recipient/channel fields; verify no edit/delete and denied access.

### Tests for User Story 4

- [ ] T078 [P] [US4] Unit-test history filters, masking, permission checks, safe failure reasons, and reminder-vs-condition event validation in `tests/fee-reminders/unit/us4-history.spec.ts`
- [ ] T079 [P] [US4] Contract-test history and audit endpoints, reminder/condition `HistoryEvent` variants, filters, pagination, and `Problem` responses in `tests/fee-reminders/contract/us4-history.contract.spec.ts`
- [ ] T080 [P] [US4] Integration-test append-only immutability, audit writes, condition-event persistence, filters, and audit-of-read in `tests/fee-reminders/integration/us4-history.integration.spec.ts`
- [ ] T081 [P] [US4] E2E/accessibility-test history filters, detail, keyboard operation, and denial states in `tests/fee-reminders/e2e/us4-history.e2e.spec.ts`

### Implementation for User Story 4

- [ ] T082 [P] [US4] Implement history query/repository with student, class, session, date range, type, channel, status, and pagination filters in `apps/api/src/modules/fee-reminders/infrastructure/repositories/history.repository.ts`
- [ ] T083 [US4] Implement `GET /fee-reminders/history` and `GET /fee-reminders/{reminderId}` in `apps/api/src/modules/fee-reminders/http/history.controller.ts`
- [ ] T084 [US4] Implement `GET /fee-reminders/audit-events` with `fee.reminder.audit.view`, scope filtering, and `REMINDER_AUDIT_VIEWED` in `apps/api/src/modules/fee-reminders/http/audit.controller.ts`
- [ ] T085 [US4] Implement the staff history page, filters, detail, and audit-evidence view in `apps/web/src/features/fee-reminders/history/`
- [ ] T086 [US4] Implement masking and safe failure reasons in history responses, with no raw contacts or sensitive message bodies in `apps/api/src/modules/fee-reminders/application/history-presenter.ts`
- [ ] T087 [US4] Enforce append-only history/audit and non-disclosing denial behavior in `apps/api/src/modules/fee-reminders/http/history.controller.ts`
- [ ] T088 [US4] Display actor/system, role context, correlation, amount/due-date snapshots, and status truthfulness in `apps/web/src/features/fee-reminders/history/`

**Checkpoint**: US4 is independently functional and testable; history evidence is available for US2/US3.

---

## Phase 7: User Story 5 - Recipient views only their own reminder (Priority: P3)

**Goal**: A read-only student portal projection for STU-03 with only the signed-in student's reminder content, no contact/internal data, no payment action, and truthful availability.

**Independent Test**: Sign in as a student with own reminders; verify only own amount/due date/due state/school/instruction are visible, another student's reminder is denied, failed external delivery is not presented as delivered, and no payment/challan/receipt/adjustment/waiver action exists.

### Tests for User Story 5

- [ ] T089 [P] [US5] Contract-test the student reminder read schema in `tests/fee-reminders/contract/us5-student-read.contract.spec.ts`
- [ ] T090 [P] [US5] Integration-test own-only projection, empty state, failed external delivery, and cross-student denial in `tests/fee-reminders/integration/us5-student-read.integration.spec.ts`
- [ ] T091 [P] [US5] E2E/accessibility-test portal reminder display, keyboard operation, labels, focus, and no payment action in `tests/fee-reminders/e2e/us5-student-portal.e2e.spec.ts`

### Implementation for User Story 5

- [ ] T092 [P] [US5] Implement the student reminder read projection from `FeeReminder`/`ReminderObligation` with no contacts, internal notes, staff fields, or other students in `apps/api/src/modules/fee-reminders/application/student-reminder-read.ts`
- [ ] T093 [US5] Implement the STU-03 read adapter/endpoint consuming `student-fee-reminders-read.schema.json` in `apps/api/src/modules/fee-reminders/http/student-reminder.controller.ts`
- [ ] T094 [US5] Implement the portal reminder card/list using the read projection, showing availability and never claiming external delivery in `apps/web/src/features/fee-reminders/student-portal/`
- [ ] T095 [US5] Implement empty, unavailable, opted-out, and no-reminder states, and verify no payment/challan/receipt/adjustment/waiver action is offered in `apps/web/src/features/fee-reminders/student-portal/`

**Checkpoint**: US5 is independently functional and testable; all five stories are independently demonstrable.

---

## Phase 8: Polish & Cross-Cutting Concerns

**Purpose**: Hardening, performance, accessibility, operations, documentation, and end-to-end validation across all stories.

- [ ] T096 [P] Run security hardening and tests for IDOR, cross-student/cross-scope denial, raw-contact/log leakage, permission matrix, and audit-evidence access in `tests/fee-reminders/security/`
- [ ] T097 [P] Run performance tests for 5,000-student cycle <= 10 minutes, worklist p95 <= 800 ms, 500-event history <= 5 s, and 95% external acceptance in `tests/fee-reminders/performance/`
- [ ] T098 [P] Run accessibility checks for keyboard operation, labels, errors, focus, non-color status, 200% text, 400% reflow, and responsive layouts in `tests/fee-reminders/a11y/`
- [ ] T099 [P] Run operations checks for encrypted backup/restore within the approved RPO/RTO and backup frequency, retention cleanup, append-only preservation, scheduler recovery, queue backlog, and provider-outage runbook in `tests/fee-reminders/operations/`; fail if RPO/RTO or backup frequency is missing or unapproved
- [ ] T100 [P] Update the feature runbook, traceability notes, and operational metrics/alerts in `docs/runbooks/fee-reminders.md` and `specs/014-fee-reminders/quickstart.md`
- [ ] T101 Run the full `quickstart.md` validation matrix and record evidence in `tests/fee-reminders/validation-evidence.md`
- [ ] T102 Refactor duplicated code, remove dead paths, re-run all contract validations, and confirm no unresolved clarification marker or unchecked implementation task remains in `specs/014-fee-reminders/tasks.md`

---

## Dependencies & Execution Order

### Phase Dependencies

- **Setup (Phase 1)**: No dependencies; can start immediately.
- **Foundational (Phase 2)**: Depends on Setup; blocks all user stories.
- **US1 (Phase 3)**: Depends on Foundational; can start first.
- **US2 (Phase 4)**: Depends on Foundational; can run in parallel with US1, but end-to-end delivery benefits from US1's dues/worklist projection.
- **US3 (Phase 5)**: Depends on Foundational and the US2 cycle/recipient/delivery foundations; can be developed in parallel against fixtures but should integrate after US2.
- **US4 (Phase 6)**: Depends on Foundational and the events produced by US2/US3; can be developed with seeded history in parallel.
- **US5 (Phase 7)**: Depends on Foundational and US2 reminder records; can be developed in parallel with US3/US4.
- **Polish (Phase 8)**: Depends on all desired user stories.

### User Story Dependencies

- **US1 (P1)**: Independent after Foundational. Delivers the operational worklist.
- **US2 (P1)**: Independent after Foundational. Delivers approaching-due generation and delivery.
- **US3 (P2)**: Integrates with US2's cycle/delivery pipeline; the overdue domain rules are independently testable.
- **US4 (P2)**: Integrates with events from US2/US3; history queries are independently testable with seeded rows.
- **US5 (P3)**: Integrates with US2's reminder records; the read projection is independently testable.

### Within Each User Story

- Tests are written first and must fail before implementation.
- Domain rules before application services.
- Application services before HTTP/UI.
- Repositories/ports before workers/controllers.
- Core behavior before integration and polish.
- Story complete before moving to the next priority, unless staffed in parallel.

### Parallel Opportunities

- Setup tasks T002-T008 can run in parallel.
- Phase 0 integration gates T008d-T008i can run in parallel once their owning-module contracts are available.
- Foundational tests T008a-T008c MUST be authored before T009-T030 and can run in parallel.
- Foundational adapters T017-T024 can run in parallel once T009-T016 are in place.
- Foundational test verification T031-T033 can run in parallel after T009-T030.
- All tests for a user story marked `[P]` can run in parallel.
- US1 and US2 can be worked on in parallel after Foundational.
- US4 and US5 can start once their source events/records exist.
- Polish tasks T096-T100 can run in parallel after stories are complete.

---

## Parallel Example: User Story 1

```text
Task: "Unit-test due-state classification, eligibility, consolidation, and worklist derivation in tests/fee-reminders/unit/us1-worklist.spec.ts"
Task: "Contract-test worklist list/detail endpoints, filters, Problem responses, and permissions in tests/fee-reminders/contract/us1-worklist.contract.spec.ts"
Task: "Integration-test dues read, scope filtering, current reminder status, data issues, and no stale amount in tests/fee-reminders/integration/us1-worklist.integration.spec.ts"
Task: "Implement due-state classifier in apps/api/src/modules/fee-reminders/domain/due-state.ts"
Task: "Implement worklist projection in apps/api/src/modules/fee-reminders/application/worklist-query.ts"
```

## Parallel Example: User Story 2

```text
Task: "Unit-test cycle triggering, consolidation, recipient preference/fallback, retry/backoff, permanent failure, manual send/resend, and no-op resend in tests/fee-reminders/unit/us2-approaching-reminders.spec.ts"
Task: "Contract-test manual send/resend, MSG-02 dispatch/delivery/capabilities, recipient read, and domain events in tests/fee-reminders/contract/us2-reminder-delivery.contract.spec.ts"
Task: "Implement cycle trigger service in apps/api/src/modules/fee-reminders/domain/reminder-cycle.ts"
Task: "Implement recipient resolution in apps/api/src/modules/fee-reminders/application/resolve-recipients.ts"
Task: "Implement delivery worker in apps/api/src/modules/fee-reminders/workers/delivery.worker.ts"
```

## Parallel Example: User Story 3

```text
Task: "Unit-test overdue sequences, cap, partial payment, new due date/new obligation, settlement/void, suppression pause/resume with preserved count, and most-urgent consolidation in tests/fee-reminders/unit/us3-overdue.spec.ts"
Task: "Implement overdue sequence domain service in apps/api/src/modules/fee-reminders/domain/overdue-sequence.ts"
Task: "Implement suppression application service in apps/api/src/modules/fee-reminders/application/suppression.ts"
Task: "Implement consolidation for approaching+overdue items in apps/api/src/modules/fee-reminders/application/consolidation.ts"
```

## Parallel Example: User Story 4

```text
Task: "Contract-test history and audit endpoints, filters, pagination, and Problem responses in tests/fee-reminders/contract/us4-history.contract.spec.ts"
Task: "Implement history repository in apps/api/src/modules/fee-reminders/infrastructure/repositories/history.repository.ts"
Task: "Implement history API in apps/api/src/modules/fee-reminders/http/history.controller.ts"
Task: "Implement staff history UI in apps/web/src/features/fee-reminders/history/"
```

## Parallel Example: User Story 5

```text
Task: "Contract-test the student reminder read schema in tests/fee-reminders/contract/us5-student-read.contract.spec.ts"
Task: "Implement student reminder read projection in apps/api/src/modules/fee-reminders/application/student-reminder-read.ts"
Task: "Implement portal reminder card/list in apps/web/src/features/fee-reminders/student-portal/"
```

---

## Implementation Strategy

### MVP First (US1 Only)

1. Complete Setup (Phase 1).
2. Complete Foundational (Phase 2).
3. Complete US1 (Phase 3).
4. Stop and validate the worklist independently.
5. Deploy/demo the operational worklist if ready.

### Recommended First Reminder Delivery Increment (US1 + US2)

1. Complete US1 and US2.
2. Validate approaching-due generation, recipient resolution, in-system display, external delivery, retry/fallback, and manual send/resend.
3. Deploy/demo the first end-to-end reminder capability.

### Incremental Delivery

1. Setup + Foundational -> foundation ready.
2. US1 -> worklist MVP; validate independently.
3. US2 -> approaching-due reminders; validate independently.
4. US3 -> overdue cadence, cap, suppression, and stop conditions; validate independently.
5. US4 -> history/audit evidence; validate independently.
6. US5 -> student portal projection; validate independently.
7. Polish -> security, performance, accessibility, operations, and full quickstart evidence.

### Parallel Team Strategy

1. Team completes Setup + Foundational together.
2. Once Foundational is done:
   - Developer A: US1 worklist.
   - Developer B: US2 generation/delivery.
   - Developer C: US4 history/audit with seeded events.
3. After US2 records/events exist:
   - Developer D: US3 overdue/suppression.
   - Developer E: US5 portal projection.
4. Integrate at the documented checkpoints and run the relevant quickstart scenarios.

---

## Notes

- `[P]` tasks use different files and no incomplete dependency.
- `[US#]` labels map tasks to the user stories in `spec.md`.
- Tests must be written and fail before implementation.
- Do not bypass FEE-05 dues, Admission/Student contacts, MSG-02 delivery, STU-03 presentation, ROL permissions, or Settings ownership.
- Do not add a new messaging channel, provider, gateway, payment link, guardian portal, combined sibling reminder, legal dunning, late fee, or penalty.
- Preserve append-only history/audit, masked contacts, server-side authorization, and no-stale-data behavior in every story.
- Commit after each task or logical group; stop at each checkpoint to validate independently.
- Avoid vague tasks, same-file conflicts, and cross-story dependencies that break independent testing.
