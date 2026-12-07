# Quickstart Validation Guide

This guide defines the runnable scenarios the implementation must support. Commands are placeholders until the repository’s application stack is selected; the expected assertions are stack-independent.

## Prerequisites

1. Seed one school, two classes, assigned teachers, active staff, student accounts, verified and unverified guardian links, shared contacts, malformed contacts, and WhatsApp consent/withdrawal records.
2. Configure one fake adapter for each channel with deterministic accepted, transient, permanent, timeout, and callback responses.
3. Create permissions for author, sender, independent approver, template manager, board reader, and history reviewer, with separate school/class scopes.
4. Enable audit capture, outbox worker execution, and a controllable school time zone.

## Validation scenarios

### 1. Template and preview control

Create an inactive template with email subject, body, and approved placeholders. Verify preview rendering, activation, version creation on edit, conflict handling, and rejection of unknown placeholders, empty body, and channel-limit overflow. Confirm sent messages retain the exact version.

### 2. Audience and PTM validation

Preview whole-school, class, selected-individual, and all-staff audiences. Verify scope enforcement, verified-link filtering, contact/consent counts, shared-contact deduplication, and student-specific rendering. Create PTM messages with missing/invalid date, start time, location, class, teacher, and assignment; verify each blocks send. Verify a valid PTM message targets only the selected class.

### 3. Approval and permissions

Attempt whole-school and all-staff sends without approval, with self-approval, and with an independent approver. Verify Pending Approval, denial, rejection reason, and no delivery before approval. Verify class, selected-individual, multi-class, and PTM sends do not require a recipient-count threshold. Verify every out-of-scope action is denied without record disclosure.

### 4. Idempotent send and outbox recovery

Submit the same send request twice, fire a schedule twice, and run two workers against one outbox item. Verify one audience snapshot and one delivery per recipient/channel. Kill a worker after claim and restart it; verify safe recovery without duplicate provider submission after acceptance.

### 5. Channel and consent behavior

Send over one, two, and three enabled channels. Verify WhatsApp requires recorded opt-in; email/SMS do not require opt-in; any recorded withdrawal skips only that channel. Verify missing/malformed contacts and disabled channels become Not Deliverable with corrective reasons and do not block other recipients/channels.

### 6. Retry, failure, and status semantics

Return transient failures, permanent failures, timeout/unknown responses, and provider acceptance from fake adapters. Verify at most three automatic attempts within 15 minutes, no retry after acceptance, manual retry/resend requires authorization and reason, and attempts remain append-only. Verify `Sent` means provider acceptance only and no read/handset claims appear.

### 7. Partial success, cancellation, and history

Mix accepted, failed, not-deliverable, pending, and cancelled deliveries. Verify message summaries, progress, cancellation races, immutable snapshots, masked contacts, append-only audit events, and history reconstruction. Withdraw a notice and verify board removal without recalling accepted sends.

### 8. Board, accessibility, and performance

Open the board as guardian, staff, student, and out-of-audience users. Verify only matching snapshotted notices appear, with newest-first ordering, configured time zone, keyboard operation, labels, focus, error associations, and non-color statuses. Run 2,000-recipient and 12-month-retention fixtures and measure the SC-005/SC-020 targets.

## Evidence to retain

For each scenario, retain request IDs, correlation IDs, state transitions, delivery/attempt counts, authorization allow/deny results, audit references, redaction checks, and timing measurements. Do not retain production message bodies or contact values in test logs.
