# Research: Notices and Messages

## Scope and unresolved context

The repository contains requirements and specification artifacts but no implementation stack. The plan therefore resolves design unknowns at the domain and integration-boundary level and leaves language, framework, database vendor, queue vendor, and provider selection to implementation bootstrap. No provider research changes MSG-01/MSG-02 product scope.

## Decisions

### Transactional outbox and independent workers

**Decision**: Commit the immutable message, audience snapshot, per-recipient/channel delivery rows, and outbox dispatch records in one transaction. A worker claims outbox work and advances each delivery independently.

**Rationale**: Prevents a saved message with missing delivery work, supports recovery after worker failure, and preserves partial success. Synchronous request-only sending risks timeouts and lost work.

**Alternatives considered**: Direct synchronous provider calls; creating delivery rows after provider calls. Both create unrecoverable gaps or partial initialization.

### Idempotency and duplicate prevention

**Decision**: Enforce a durable uniqueness key derived from message version, audience snapshot, recipient, and channel. Repeated submits, duplicate scheduler firings, and duplicate worker claims return the existing delivery. Manual resend is a separate, reasoned operation.

**Rationale**: UI double-click protection cannot handle retries, concurrent workers, or lost responses. Database uniqueness and transactional claims can.

**Alternatives considered**: Client-only debouncing and time-window duplicate detection.

### Delivery and attempt model

**Decision**: Keep one delivery record per recipient/channel and append-only attempt records. Derive message summaries from delivery states. Store provider IDs/correlation references and normalized non-sensitive error classes.

**Rationale**: Preserves partial success, retry history, cancellation races, and audit reconstruction without overwriting evidence.

**Alternatives considered**: One aggregate message status; mutable “last attempt” only.

### Retry and status normalization

**Decision**: Retry transient failures at most three total attempts within 15 minutes of the first attempt; stop on provider acceptance. Permanent failures become `Not Deliverable` and are not auto-retried. Map provider acceptance to product `Sent`; retain later provider diagnostics separately.

**Rationale**: Matches FR-045 and FR-051–FR-056 while preventing provider-specific delivery semantics from leaking into product states.

**Alternatives considered**: Unbounded retries, provider-specific retry rules, or treating downstream handset/read events as product delivery.

### Provider adapter boundary

**Decision**: Application code calls a narrow provider-neutral port: submit a prepared text payload with channel, recipient contact, opaque idempotency key, and correlation metadata; receive accepted, transient-failure, or permanent-failure with normalized diagnostics. Separate email, SMS, and WhatsApp adapters implement the port. Signed webhooks are optional reconciliation inputs.

**Rationale**: Keeps credentials, SDKs, provider status codes, rate limits, WhatsApp template identifiers, and webhook payload formats out of domain logic.

**Alternatives considered**: Calling provider SDKs from domain services; exposing provider statuses as product enums.

### Provider implementation dependencies

**Decision**: Treat provider capabilities as deployment dependencies, not product features. Twilio Messaging exposes initial acceptance/queue states and status callbacks; map only the configured acceptance event to `Sent`. SendGrid provides Event Webhooks and correlation arguments, but those arguments must remain opaque and contain no PII. WhatsApp integrations require configured business/template identifiers and webhook verification; approval/onboarding remains external.

**Rationale**: These capabilities support adapter implementation and reconciliation while preserving the spec’s no-read-receipt and no-provider-selection boundaries.

**Sources**: [Twilio Message resource](https://www.twilio.com/docs/messaging/api/message-resource), [Twilio status callbacks](https://static0.twilio.com/docs/messaging/guides/outbound-message-status-in-status-callbacks), [SendGrid Event Webhook](https://www.twilio.com/docs/sendgrid/api-reference/webhooks/create-an-event-webhook), [SendGrid Event Webhook reference](https://www.twilio.com/docs/sendgrid/for-developers/tracking-events/event), [Twilio WhatsApp content types](https://www.twilio.com/docs/content/content-types-overview).

### Privacy, authorization, and audit

**Decision**: Resolve permissions, scope, relationship verification, contact format, channel eligibility, WhatsApp opt-in, placeholders, PTM fields, lifecycle, and idempotency at the authoritative boundary. Store minimum contact data, mask it in views, redact content and contacts from ordinary logs, and append audit events with correlation IDs but no message body or contact values.

**Rationale**: Supports least privilege, privacy, immutable history, and safe recovery under the constitution and FR-067–FR-074.

**Alternatives considered**: Client-only validation, raw provider payload logging, or inferring history from mutable rows.

## Research conclusion

All technical-context unknowns that affect architecture, validation, reliability, privacy, or provider integration are resolved at the boundary level. Concrete language/framework/provider choices remain implementation bootstrap decisions and must not alter the contracts or expand product scope.
