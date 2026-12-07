# Provider Adapter Contract

The core messaging workflow depends on this narrow port. Email, SMS, and WhatsApp adapters implement it. Provider SDKs, credentials, rate limits, template approval, webhook payloads, and provider-specific error codes remain inside the adapter/infrastructure layer.

## Submit

```text
submit(
  channel: email | sms | whatsapp,
  recipient_contact: opaque provider-ready value,
  text: rendered plain text,
  subject: optional email subject,
  provider_template_ref: optional configured WhatsApp/template reference,
  idempotency_key: opaque stable key,
  correlation_ref: opaque non-PII reference
) ->
  accepted(provider_message_ref, accepted_at)
  | transient_failure(normalized_code, retry_after?, provider_ref?)
  | permanent_failure(normalized_code, corrective_action, provider_ref?)
```

The adapter must not return read or handset-delivery claims as the application’s `Sent` result. A provider’s queued/accepted response is normalized to `accepted` only when it meets the deployment’s configured acceptance contract.

## Callback ingestion

Adapters may receive signed provider callbacks. Verify signatures, validate schema, tolerate unknown fields, deduplicate by provider event ID or payload hash, and map callbacks to normalized diagnostics. A later callback may record a permanent-address or provider failure diagnostic but must not downgrade an already accepted product `Sent` status or introduce read receipts.

## Adapter invariants

- Never log raw message text, full contacts, credentials, or PII-bearing provider metadata.
- Use opaque correlation values; do not place PII in SendGrid-style custom arguments or equivalent provider fields.
- Provider error codes are infrastructure data, not stable product enums.
- The core worker owns the three-attempt/15-minute retry policy; adapters report classification only.
- Provider calls must be safe to repeat with the application idempotency key where supported; database uniqueness remains authoritative where a provider lacks idempotency.
- Contract tests must cover accepted, transient, permanent, timeout/unknown-result, malformed callback, duplicate callback, and signature failure cases.
