# Phase 0 Research: Salary and Payslips

**Feature**: `017-salary-payslips`
**Date**: 2026-12-07
**Sources**: [spec.md](./spec.md), [constitution](../../.specify/memory/constitution.md), established plans and contracts for Roles & Permissions, Settings, Academic Structure (ACD-04), Staff Records/Attendance/Leave (STF-01, STF-03), Finance (FIN-01..FIN-04), and the shared document-rendering and audit boundaries.

## 1. Application architecture and stack

**Decision**: Implement the feature in the existing npm-workspaces modular monolith using TypeScript 5.x on Node.js 24 LTS, NestJS 11, Prisma 6, PostgreSQL 16, Zod, Pino, React 19, Vite 7, TanStack Query, React Hook Form, Radix UI, i18next, Vitest, Supertest, Testcontainers, Playwright, OpenAPI 3.0.3, and JSON Schema 2020-12. Add `decimal.js` for exact monetary arithmetic and reuse the existing shared document-rendering service for PDF output.

**Rationale**: Salary configuration, run calculation, approval, release, payslip generation, and delivery are one confidentiality boundary around the same staff identity and pay period. Keeping them in one module allows a single transactional boundary for calculation, versioning, approval, and correction. The repository already standardizes on this stack, and Finance already plans to consume `staff.salary.view` from this module.

**Alternatives considered**:

- A separate payroll microservice: rejected because it adds distributed transactions for approval, correction, and delivery state with no current requirement.
- A new queue/broker (RabbitMQ, Redis, SQS): rejected because PostgreSQL row leasing satisfies the bounded 15-minute retry window and batch generation without new infrastructure.
- Floating-point money arithmetic: rejected because `Number` cannot preserve 2-decimal PKR outcomes; `decimal.js` plus `numeric(18,2)` is the smallest correct design.

## 2. Module ownership and the STF-02/STF-04 boundary

**Decision**: Use one `staff-salary` module to own salary configurations, salary runs and run versions, run lines and their input evidence, salary-list export records, payslips and payslip versions, delivery attempts and delivery state, correction cases, and salary audit references. Consume staff identity, attendance, leave, leave-category classification, working calendar, school settings, permissions, audit persistence, and email transport through narrow ports. Do not implement payroll posting, tax, loans, bonuses, overtime, bank transfers, attendance recording, leave approval, or role administration.

**Rationale**: STF-02 and STF-04 are one product area and one confidentiality domain. STF-01/STF-03 and ACD-04 already own the upstream facts, and Finance expects a posted payroll event later. Duplicating any upstream state would create two sources of truth for a financial record.

**Alternatives considered**:

- Split configuration and payslips into two modules: rejected because release, delivery, and correction cross both and would require distributed consistency.
- Put salary data in the Staff module: rejected because STF-01/STF-03 explicitly exclude payroll and their contracts must not carry salary fields.
- Post to Finance directly: rejected; Finance owns its own ingestion and this feature only exposes an approved total later.

## 3. Salary configuration model

**Decision**: Store one effective-dated `SalaryConfiguration` row per basic-salary change, with `effective_from`, a nullable `effective_to`, currency `PKR`, and a `numeric(18,2)` monthly basic amount. A new configuration closes the currently open row by setting its `effective_to` to the day before the new `effective_from`, in the same transaction. All other columns are immutable after insert, enforced by a database trigger. Overlap is prevented by a PostgreSQL exclusion constraint on `(school_id, staff_id, daterange(effective_from, effective_to, '[]'))`.

**Rationale**: FR-002, FR-003, FR-004, FR-005, and FR-007 require effective-dated configuration with preserved prior values, no overlap, and no overwrite. A single "close-once" column change is the minimum mutation needed to represent a bounded effective range; value history stays append-only. Deriving ranges from ordered start dates would leave an open-ended row covering all future dates, so no later change could be inserted without an overlap rejection.

**Alternatives considered**:

- Full configuration version rows plus a separate current pointer: rejected as duplicate state; the effective range already expresses the current value for any date.
- Allowing effective ranges to be edited freely: rejected because it would rewrite the salary basis of an approved period.
- Storing daily rates as configuration: rejected by FR-012; the rate is derived from the approved calendar.

## 4. Calculation engine and monetary precision

**Decision**: Calculate with `decimal.js` at 20 significant digits and round `HALF_UP` to 2 decimals only at the points the specification defines: each segment's contribution is kept exact and the summed prorated basic is rounded once (FR-013); the daily rate is rounded per affected date (FR-012); each chargeable day amount is recorded at 2 decimals and the per-kind deduction is their 2-decimal sum (FR-010); total deductions is the 2-decimal sum of the kinds; net pay is `total earnings − total deductions` rounded `HALF_UP` to 2 decimals. All persisted amounts use `numeric(18,2)`; no binary float touches a salary value.

**Rationale**: FR-010, FR-011, FR-013, and SC-005/SC-020 require reproducible, reconcilable outcomes within PKR 0.01. Fixing rounding stages and the rounding mode removes the ambiguity that otherwise produces different net pay for the same inputs.

**Alternatives considered**:

- Rounding each segment before summing: rejected because FR-013 rounds the prorated basic once, and per-segment rounding drifts across a mid-month change.
- Rounding net pay from unrounded deductions: rejected because FR-010 defines deductions at 2 decimals before summing.
- Banker's rounding: rejected as a silent behavioral choice that would not match the ordinary school expectation of half-up currency rounding.

## 5. Chargeable-day precedence and daily-rate basis

**Decision**: Build one chargeable-day map per staff member per run version, keyed by school-local date. An approved unpaid-leave day always takes precedence over an Absent record for the same date; a date contributes at most one daily rate. The rate for a date is the basic salary in force on that date divided by the **full-period** scheduled working days, rounded to 2 decimals, and only scheduled working days inside covered employment can be chargeable.

**Rationale**: The clarified answer to the overlap question and FR-012 both require one deduction per day. Using the full-period denominator matches FR-012 literally and keeps a mid-month joiner's rate consistent with a full-month colleague, while proration already handles the partial month.

**Alternatives considered**:

- Charging both records: rejected; it would double-deduct a single day.
- Using covered scheduled days as the denominator: rejected because FR-012 names the scheduled working days in the pay period and the school confirmed calendar-day proration, not working-day proration.
- Prorating the daily rate too: rejected; the rate is a derived per-day amount, proration applies to the monthly basic.

## 6. Pay periods and one run per period

**Decision**: Derive a pay period from the school-local calendar month as `(school_id, year, month)` with stored `starts_on`/`ends_on`, upserted when a run is first created. Do not build a pay-period administration screen, manual open/close action, or period deletion. One `SalaryRun` root exists per `(school_id, pay_period_id)`; run versions hang from that root, so a correction adds a version rather than a second run. "Locked" is derived from the root's latest version state, not stored as an editable flag.

**Rationale**: FR-009 requires exactly one run per pay period including concurrent creation, and the clarification work left period administration undefined. Deriving the period avoids inventing a workflow or an actor that `Requirements.md` does not authorize, while a unique constraint makes a duplicate run physically impossible.

**Alternatives considered**:

- A pay-period admin CRUD: rejected as unauthorized scope.
- A per-run pay-period row without a root: rejected because it permits a second run for a period through a different version chain.
- Storing an editable `locked` flag: rejected because a flag can drift from the actual approved/issued version.

## 7. Run lifecycle, approval separation, release, and corrections

**Decision**: `SalaryRunVersion` states are `DRAFT → CALCULATED → SUBMITTED → APPROVED → ISSUED`, with `REJECTED` returning to `DRAFT` for correction and recalculation. Approval requires a valid version, an approver different from the preparer, and a per-version conditional update so exactly one decision wins. Approval freezes amounts and the input snapshot. `ISSUED` is reached only by an explicit, separately permitted release action. Post-approval changes happen only through a `CorrectionCase` that requires a reason and creates a new linked run version; payslips and delivery records are version-linked and superseded, never overwritten.

**Rationale**: FR-018, FR-019, FR-020, FR-043 through FR-048 and the clarified release answer require a distinct send gate and defensible history. Making the decision a conditional state transition rather than a read-then-write removes the concurrent double-approval race.

**Alternatives considered**:

- Approval authorizes sending: rejected by the clarification and unsafe for a batch of confidential emails.
- Automatic approval after validation: rejected by FR-019.
- Editing an approved run in place and re-freezing: rejected because prior approved evidence must remain retrievable.
- A second `SalaryRun` per correction: rejected; FR-009 and the spec require one run per period with versions.

## 8. Payslip document contract and PDF rendering

**Decision**: Build one immutable `PayslipContentSnapshot` JSON document per payslip version from the approved run line, validate it against `contracts/payslip-document.schema.json`, and render it through the existing shared document-rendering service (HTML template to PDF). Store the PDF in private non-public storage as an opaque object key with a SHA-256 digest and byte size; never expose a public URL. The render model is the single source for both the PDF and the in-app payslip view, so amounts cannot drift between document and record. The template is fixed (no designer), uses text for every amount, and prints on A4.

**Rationale**: FR-026, FR-027, FR-028, FR-030, and SC-009 require an exact, private, printable, text-based document. Reusing the shared renderer matches Finance's export approach and avoids a second rendering stack. A content snapshot makes regeneration reproducible after later configuration or calendar changes.

**Alternatives considered**:

- A new headless-Chromium runtime: rejected; the shared renderer already owns HTML-to-PDF, and a browser in production adds memory and attack surface.
- Building the PDF in the browser: rejected; delivery is server-side and the document must be generated and stored before any email leaves the school.
- Storing only a rendered file with no snapshot: rejected because a reissue or investigation could not reproduce the exact approved content.

## 9. Salary-list export parity

**Decision**: Generate the salary-list PDF from the same server-side query and projection as the on-screen list for the same run version, and record an `ExportRecord` with run version, actor, filter context, file reference, digest, and outcome. Export is allowed only for `APPROVED` or `ISSUED` versions. No Excel or CSV path exists.

**Rationale**: The clarified answer requires a PDF list, and SC-021 requires the export to match the run version's lines and totals. A shared query path removes the drift risk that a separate export query would introduce. Explicitly omitting Excel/CSV keeps the scope gate intact.

**Alternatives considered**:

- A separate export query: rejected; it duplicates calculation projections and risks totals that disagree with the screen.
- Excel/CSV output: rejected by the clarification and unsupported by STF-04.
- Synchronous download generated per request: rejected for a 500-line list; the record-and-download pattern matches Finance and keeps large output out of the request path.

## 10. Email delivery: boundary, outbox, retries, and truthfulness

**Decision**: Define a `PayslipEmailTransport` port whose production adapter sends a message with the payslip PDF attached through the school's email mechanism (the MSG-02 delivery boundary when available, otherwise the configured school SMTP relay). Persist one `PayslipDeliveryJob` per payslip version and a `DeliveryAttempt` per try. A PostgreSQL-leased worker claims jobs with `FOR UPDATE SKIP LOCKED`, sends attempt 1 immediately on release/send, and schedules attempts 2 and 3 with increasing delay inside a 15-minute window measured from the first attempt. Each attempt records `ACCEPTED`, `FAILED`, or `NOT_DELIVERABLE`; only transport acceptance sets the delivery state to `SENT`. After the third failure or the window expiry the payslip is `FAILED` and only an authorized resend with a reason can enqueue more work. Idempotency is enforced by a unique key per `(payslip_version, trigger, idempotency_key)` and by the delivery state, so a duplicate trigger cannot send twice.

**Rationale**: FR-031, FR-034 through FR-042, SC-011, SC-012, SC-013, and the clarified retry ceiling require durable, bounded, truthful delivery. Retries minutes apart and a 500-recipient batch cannot live inside an HTTP request, and an in-process timer would be lost on restart. PostgreSQL leasing meets the requirement without new infrastructure.

**Alternatives considered**:

- Delegating retries to MSG-02: rejected for this feature because no MSG-02 implementation or retry policy exists yet, and the spec explicitly assigns payslip retry/status behavior here.
- Fire-and-forget send inside the request: rejected; a crash would lose the attempt record and could hide a failure.
- An in-process `setTimeout` retry: rejected as non-durable and non-observable.
- Treating "provider accepted" as "delivered": rejected; the spec and SC-013 forbid overstating delivery.
- A signed download link instead of an attachment: rejected by the clarification.

## 11. Authorization, confidentiality, and field projection

**Decision**: Enforce deny-by-default server-side capabilities with object scope, re-checked immediately before commit: `staff.salary.configure`, `staff.salary.view` (already referenced by Finance), `staff.salary.config_history.view`, `staff.salary.list.export`, `staff.payroll.prepare`, `staff.payroll.approve`, `staff.payroll.release`, `staff.payslip.generate`, `staff.payslip.deliver`, `staff.payslip.delivery.view`, `staff.payslip.view_own`, `staff.payroll.history.view`, and `staff.salary.audit.view`. Use per-operation field allowlists: delivery endpoints never return amounts; history and audit projections exclude recipient addresses and amounts unless salary-read is granted; recipient endpoints resolve the staff link from the session, never from the request. All private responses send `Cache-Control: no-store`, and denials do not disclose record existence.

**Rationale**: Constitution III, IV, V and FR-022, FR-029, FR-050 through FR-053 require least privilege, object scope, and no salary leakage across capabilities. The delivery operator's role would otherwise be a standing salary-reading role, which the spec explicitly forbids.

**Alternatives considered**:

- One `staff.payroll.admin` capability: rejected; it collapses separation of duties and self-approval protection.
- UI-level hiding only: rejected by Constitution IV.
- Returning full lines to the delivery screen: rejected; the screen needs recipient identity, period, and status, not amounts.

## 12. Audit and domain history

**Decision**: Keep domain history in the feature's own immutable rows (configuration rows, run versions, lines, payslip versions, attempts, correction cases) and write privacy-minimized events to the shared append-only audit store through the existing writer inside the same transaction. Domain history answers "what was the salary outcome"; audit answers "who did what, when, from which permission context". Audit payloads carry identifiers, versions, safe reason codes, and outcome — never amounts, basic salary values, net pay, or recipient addresses.

**Rationale**: Constitution VI and FR-058 through FR-060 require append-only evidence and preservation of prior financial values, while Constitution V forbids duplicating private content into logs and audit. Separating the two avoids both duplication and a security log becoming the payroll system of record.

**Alternatives considered**:

- Audit-only history: rejected; salary reconstruction would depend on a security log with different retention and access.
- Feature-local audit table duplicating the shared store: rejected; splits accountability.
- Storing amounts in audit for "context": rejected by FR-053.

## 13. Upstream read contracts and fail-closed behavior

**Decision**: Consume four narrow read contracts: staff identity and employment (STF-01), attendance and approved leave days (STF-03), the published staff work calendar revision (ACD-04), and leave-category paid/unpaid classification from the approved leave policy. Reads are bulk per period and staff set, never per-row calls. Missing calendar, time zone, identity, attendance, or classification never defaults to Present, Absent, paid, or unpaid: the affected line is flagged and submission/approval is blocked. The staff read must expose a verified work email; if verification cannot be attested, delivery is `NOT_DELIVERABLE` rather than sent to an unverified address.

**Rationale**: FR-014 and FR-032 require blocking rather than guessing, and Constitution VII forbids inventing state. Bulk reads are needed for SC-004 (500 staff under 60 seconds).

**Alternatives considered**:

- Reading STF-03 tables directly: rejected by Constitution II; STF-03 owns that state.
- Treating a missing attendance row as Present: rejected explicitly by the spec and FR-014.
- Assuming every leave category is paid: rejected; it would overpay and bypass the classification flag.
- Falling back to the staff record's contact email without verification: rejected by FR-031/FR-032.

## 14. Leave-category classification dependency

**Decision**: Model `LeavePolicyPort.resolveClassifications(categoryCodes)` returning `PAID | UNPAID | UNCLASSIFIED` per category from the approved school leave policy. Treat `UNCLASSIFIED` as the blocking flag in FR-014. Do not create, edit, or persist leave categories in this module; the classification provider is an approved leave-policy source outside STF-02/STF-04 (an additive read on STF-03 or Settings configuration), tracked as a release dependency.

**Rationale**: The spec's assumptions and dependency section place classification ownership outside this feature, yet STF-03's current model stores only `category_code`. Naming the port and the fail-closed outcome keeps the feature implementable and testable without silently inventing leave policy.

**Alternatives considered**:

- A salary-module paid/unpaid mapping table: rejected; it would create a second leave-policy owner and allow payroll to redefine leave.
- Skipping classification and deducting every leave: rejected; it contradicts FR-012.
- Blocking the whole feature on a new STF-03 spec: rejected; the port plus blocking flag isolates the dependency to one adapter.

## 15. Testing strategy and scale evidence

**Decision**: Prove behavior with unit/property tests for the calculation and rounding rules, Testcontainers integration tests for exclusion constraints, immutability triggers, run versioning, leasing, and atomic correction, contract tests for OpenAPI/JSON Schema and the payslip snapshot, authorization and IDOR tests for every capability, concurrency tests for duplicate runs/approvals/release/sends, Playwright end-to-end and accessibility tests, performance tests at 500 staff per run and 1,000 staff across 24 periods, and operations tests for backup/restore and private-file retention. PDF tests assert the snapshot-to-render mapping and extract text from a sample payslip to prove amounts are text, not an image.

**Rationale**: Constitution VIII requires traceable tests before implementation and both permitted and forbidden authorization cases. SC-004, SC-005, SC-009, SC-011, SC-019, and SC-020 define the measurable evidence the suites must produce.

**Alternatives considered**:

- Snapshot-testing rendered PDFs: rejected as brittle; assert the content model and required extracted text instead.
- Asserting money with floats: rejected; tests use decimal strings.
- A single E2E suite covering everything: rejected; calculation precision and concurrency need faster deterministic levels.

## 16. Rejected scope expansions

**Decision**: Do not add tax, statutory deductions, loans, advances, bonuses, overtime, arrears, benefits, bank transfers, payment files, salary posting to Finance, Excel/CSV salary export, a recipient payslip portal beyond the minimal authenticated own-payslip read required by FR-029, message templates for other channels, or pay-period administration.

**Rationale**: STF-02 and STF-04 plus the spec's exclusions bound the feature; Constitution I rejects untraceable expansion, and the clarification answers explicitly closed export formats, delivery form, and the send gate.

**Alternatives considered**: Each rejected expansion was considered and refused as untraceable to `Requirements.md`; recording them here prevents them reappearing during task generation.
