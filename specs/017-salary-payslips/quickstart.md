# Quickstart Validation Guide: Salary and Payslips

**Feature**: `017-salary-payslips`
**Requirements**: STF-02, STF-04
**Purpose**: Reproducible validation of the planned feature after implementation. This guide contains no implementation code and no complete test suites.

## Reference Artifacts

- [Feature specification](./spec.md)
- [Implementation plan](./plan.md)
- [Data model](./data-model.md)
- [OpenAPI contract](./contracts/salary-payslips.openapi.yaml)
- [Payroll source reads](./contracts/payroll-sources.schema.json)
- [Payslip document model](./contracts/payslip-document.schema.json)
- [Audit-event contract](./contracts/salary-audit-event.schema.json)
- [Permission contract](./contracts/salary-permissions.md)

## Prerequisites

- Node.js 24 LTS, npm workspaces, and the repository test stack.
- Docker or an equivalent local PostgreSQL 16 environment.
- Implemented migration `0017_salary_payslips`.
- A school with an authoritative IANA time zone (`Asia/Karachi` in fixtures), PKR currency, and a configured school profile (name, address).
- A published ACD-04 staff work calendar revision for each fixture month, including holidays.
- STF-01 staff identities with employment periods and a **verified** work email; at least one identity with a missing address and one with an unverifiable address.
- STF-03 attendance and approved leave for the fixture dates, including one date that is both approved unpaid leave and recorded Absent.
- An approved leave policy fixture that classifies one category `PAID`, one `UNPAID`, and one `UNCLASSIFIED`.
- ROL mappings for every capability in `contracts/salary-permissions.md`.
- A test email transport stub that can be told to accept, fail temporarily, fail permanently, or time out.
- Active school SMTP/transport configuration is **not** required for automated tests; the stub adapter is.

## Target Commands

Run the repository-equivalent commands after implementation. Exact script names are fixed during task generation; the release workflow must expose equivalent repeatable commands.

```bash
npm install
docker compose up -d postgres
npm run prisma:migrate
npm run seed -- staff-salary-validation

npm run test:unit -- staff-salary
npm run test:integration -- staff-salary
npm run test:contract -- staff-salary
npm run test:authorization -- staff-salary
npm run test:confidentiality -- staff-salary
npm run test:concurrency -- staff-salary
npm run test:calculation -- staff-salary
npm run test:e2e -- staff-salary
npm run test:a11y -- staff-salary
npm run test:performance -- staff-salary
npm run test:operations -- staff-salary
```

Every suite must run against isolated deterministic fixtures and report the FR/SC identifiers it proves.

## Fixture Baseline

Pay periods in the school time zone:

- `P-FULL`: a fully covered month with no salary change (e.g. 2026-09).
- `P-JOIN`: a month where one staff member joins on day 16.
- `P-CHANGE`: a month with a salary change effective day 11.
- `P-LEAVE`: a month containing an approved unpaid leave day, an approved paid leave day, and a holiday.
- `P-OVERLAP`: a month where one scheduled workday is both approved unpaid leave and recorded Absent.
- `P-MISSING`: a month where one scheduled workday has no attendance result.
- `P-FUTURE`: a month with no run yet.

Staff fixtures:

| Fixture | Condition |
|---|---|
| `S-STD` | Active, fully covered, one unchanged monthly basic |
| `S-ABSENT` | Two scheduled Absent days in `P-LEAVE` |
| `S-UNPAID` | Three approved unpaid-leave days; one overlaps an Absent record in `P-OVERLAP` |
| `S-PAID` | Approved paid leave only; no deduction expected |
| `S-JOINER` | Employment starts day 16 of `P-JOIN` |
| `S-LEAVER` | Employment ends day 15 of `P-JOIN` |
| `S-CHANGE` | Basic changes effective day 11 of `P-CHANGE` |
| `S-NOCONFIG` | Active with no salary configuration |
| `S-NOATT` | Missing attendance for one scheduled workday in `P-MISSING` |
| `S-UNCL` | Approved leave whose category is `UNCLASSIFIED` |
| `S-NOEMAIL` | Valid salary data, no verified work email |
| `S-SHARED` | Shares an email address with `S-SHARED2` |
| `S-NEG` | Deductions exceed earnings (negative net) |

Actors:

| Actor | Grants |
|---|---|
| `A-CONFIG` | `staff.salary.configure`, `staff.salary.view`, `staff.salary.config_history.view` |
| `A-PREP` | `staff.payroll.prepare`, `staff.salary.view` |
| `A-PREP2` | `staff.payroll.prepare` only (no amount visibility) |
| `A-APPROVE` | `staff.payroll.approve`, `staff.salary.view` |
| `A-APPROVE2` | `staff.payroll.approve` |
| `A-RELEASE` | `staff.payroll.release` |
| `A-CORRECT` | `staff.payroll.correct`, `staff.salary.view`, `staff.salary.config_history.view` |
| `A-DELIVER` | `staff.payslip.generate`, `staff.payslip.deliver`, `staff.payslip.delivery.view` (no `staff.salary.view`) |
| `A-EXPORT` | `staff.salary.view`, `staff.salary.list.export` |
| `A-VIEW` | `staff.salary.view` only |
| `A-AUDIT` | `staff.payroll.history.view`, `staff.salary.audit.view` |
| `A-RECIPIENT` | `staff.payslip.view_own` linked to `S-STD` |
| `A-OUTSIDER` | Same grants as `A-VIEW` but a different school/department scope |

## Scenario 1 — Salary configuration and history (FR-001–FR-008; SC-001–SC-003)

1. As `A-CONFIG`, create `S-STD` with basic `125000.00` effective from the first day of `P-FULL`.
   **Expect** `201`, one open configuration, an audit event.
2. Create a second configuration for `S-STD` effective 25 days later with `135000.00`.
   **Expect** the first row's `effective_to` becomes the prior day; both rows remain readable with original amounts.
3. Submit an overlapping start date, `0`, `-100.00`, `125000.001`, and `USD`.
   **Expect** `400` for each; no configuration row is created.
4. Backdate a change into an `APPROVED`/`ISSUED` period.
   **Expect** `409` with a correction-workflow code; history unchanged.
5. Attempt a direct `DELETE`/`PATCH` of a configuration row through the API.
   **Expect** no route; database trigger rejects direct value updates.
6. Read history as `A-PREP2` (no `staff.salary.view`).
   **Expect** `403`, no amounts and no existence disclosure.

## Scenario 2 — Full-month calculation, deductions, and blocking flags (FR-010–FR-016; SC-005, SC-006, SC-020)

1. Create and calculate the `P-LEAVE` run as `A-PREP`.
   **Expect**: `S-STD` net = full basic; `S-ABSENT` net = basic − (2 × daily rate); `S-PAID` net = full basic; `S-UNPAID` net = basic − (3 × daily rate).
2. Verify per-line evidence: basic, covered days, scheduled working days, daily rate, absent days, unpaid-leave days, each deduction, net pay, and the source references in `input_refs`.
3. Calculate `P-OVERLAP`.
   **Expect** exactly one deduction row for the overlapping date, `kind = UNPAID_LEAVE`, day counts `+1` not `+2`, matching SC-020.
4. Calculate `P-MISSING` and submit.
   **Expect** `422` listing `S-NOATT` with `MISSING_ATTENDANCE`; `S-UNCL` flagged `MISSING_LEAVE_CLASSIFICATION`; `S-NOCONFIG` flagged `NO_EFFECTIVE_CONFIGURATION`; `S-NEG` flagged `NEGATIVE_NET_PAY`; no state change.
5. Verify no tax, statutory, loan, bonus, overtime, or bank-transfer field exists in any line, export, or payslip.

## Scenario 3 — Partial periods and proration (FR-013; SC-020)

1. Calculate `P-JOIN` with `S-JOINER` (starts day 16) and `S-LEAVER` (ends day 15).
   **Expect** `proratedBasic = round_half_up(basic × coveredDays ÷ periodDays, 2)`, covered days 16/30 and 15/30 in the fixture, and a visible proration flag.
2. Calculate `P-CHANGE` with `S-CHANGE` (change effective day 11).
   **Expect** two segments, each contribution recorded, one rounded prorated total, and the daily rate for a deduction on either side taken from the basic in force on that date.
3. Assert a fully covered unchanged month equals the monthly basic exactly.

## Scenario 4 — Approval, separation of duties, and release (FR-017–FR-023; SC-007, SC-008, SC-022)

1. Submit a valid calculated version as `A-PREP`.
   **Expect** `SUBMITTED`; further preparer recalculation is rejected.
2. Approve as `A-PREP` (same actor also holding approve permission).
   **Expect** `409 self_approval_denied`; state unchanged; audit records the denial.
3. Approve as `A-APPROVE`.
   **Expect** `APPROVED`; amounts and `input_snapshot` frozen; later configuration/calendar changes do not alter the version.
4. Send a payslip before release.
   **Expect** `422`/`409` (not an `ISSUED` version); no delivery attempt, no email; denial audited.
5. Release as `A-RELEASE`.
   **Expect** `ISSUED` with `released_by`/`released_at` and an audit event.
6. Repeat release and approve concurrently from two clients with stale `expectedVersion`.
   **Expect** one success, one conflict; exactly one decision recorded.

## Scenario 5 — Salary list and PDF export (FR-021–FR-023; SC-021)

1. Open the list for the `APPROVED` version as `A-VIEW`.
   **Expect** one line per staff member, basic, proration context, day counts, deductions, net pay, PKR totals, approval context.
2. Export as `A-VIEW` without `staff.salary.list.export`.
   **Expect** `403`.
3. Export as `A-EXPORT`; download when `READY`.
   **Expect** PDF lines and totals match the on-screen run version within PKR 0.01, with period, approval context, version, and confidentiality notice.
4. Attempt export of a `DRAFT`/`SUBMITTED` version.
   **Expect** `409`; no file produced.
5. Attempt Excel/CSV export.
   **Expect** no route and no capability.

## Scenario 6 — Payslip generation and content (FR-024–FR-030; SC-009, SC-010)

1. Generate payslips for the `ISSUED` version as `A-DELIVER`.
   **Expect** exactly one `CURRENT` payslip per included staff member; the generation is audited.
2. Generate again for the same version.
   **Expect** the same current payslips returned; no duplicate `CURRENT` row.
3. Generate for a `SUBMITTED` version.
   **Expect** `409`; no file.
4. Validate each payslip's content snapshot against `payslip-document.schema.json` and compare every amount and total to its run line.
   **Expect** exact equality; no amount absent from the approved calculation.
5. Extract text from a sample PDF.
   **Expect** school identity, period, staff name/number, designation/department, basic and proration, each deduction with days and amount, totals, net pay in PKR, version, generation time, and the confidentiality notice as text.
6. Request the stored object URL directly.
   **Expect** no public URL exists; download requires the authorized endpoint and is audited.
7. Ask five acceptance participants to locate the pay period and net pay unaided.
   **Expect** every participant within 30 seconds and at least 95% correct on the first attempt (SC-010).

## Scenario 7 — Email delivery, retries, and failures (FR-031–FR-042; SC-011–SC-013)

Run with the transport stub.

1. Send one payslip to `S-STD`.
   **Expect** exactly one email with only `S-STD`'s PDF attached; no salary amount in the subject or body; attempt 1 recorded `ACCEPTED`; delivery `SENT`.
2. Send a batch for the version; make one recipient fail temporarily.
   **Expect** every other recipient attempted; the failing one retried with increasing delay, attempts 2 and 3 inside the 15-minute window.
3. Force three failures.
   **Expect** delivery `FAILED` with a safe code after attempt 3 or window expiry; no fourth automatic attempt; payslip and amounts unchanged and downloadable by salary-authorized users.
4. Send to `S-NOEMAIL` and to an invalid address.
   **Expect** `NOT_DELIVERABLE` with an actionable reason; zero attempts accepted.
5. Trigger send twice concurrently for the same payslip version.
   **Expect** one email; the second returns the current status; unique `(payslip_id, attempt_no)` and the active-job index prevent duplicates.
6. Resend a `SENT` payslip without a reason, then with a reason.
   **Expect** rejection without a reason; with a reason, one new attempt audited as `payslip.delivery.resend`.
7. Deliver to `S-SHARED` and `S-SHARED2`.
   **Expect** two separate messages, each containing only its own PDF, plus a shared-address warning in the operator status.
8. Read the delivery list as `A-DELIVER`.
   **Expect** recipient identity, period, state, attempt count, timestamps, safe failure reason only — no amounts.
9. Access `A-RECIPIENT`'s own payslip as another staff member by changing the id.
   **Expect** `403`/`404` without existence disclosure.

## Scenario 8 — Corrections and history (FR-043–FR-049; SC-016, SC-017)

1. Open a correction on the `ISSUED` version without a reason, then as `A-VIEW`.
   **Expect** both denied; state unchanged; denial audited.
2. Open a correction as `A-CORRECT` with a reason.
   **Expect** a new draft run version linked to the source; prior version, amounts, payslips, and attempts untouched.
3. Recalculate, submit, approve with a different actor, and release the replacement.
   **Expect** a new payslip version supersedes the prior one; the prior document remains retrievable and marked `SUPERSEDED`; the link is recorded.
4. Send the corrected payslip.
   **Expect** a new tracked attempt; the record states the earlier email cannot be recalled.
5. Attempt to edit or delete any `APPROVED`/`ISSUED` version, payslip, or attempt through the API.
   **Expect** no route and a trigger-level rejection.
6. As `A-AUDIT`, reconstruct configuration → run → approval → release → delivery → correction.
   **Expect** a complete chronological chain in under 5 minutes, with every prior version addressable.

## Scenario 9 — Confidentiality, audit, and access control (FR-050–FR-062; SC-014, SC-015, SC-018)

1. As `A-PREP2` (prepare without `staff.salary.view`), create/calculate and read the run summary.
   **Expect** flags and staff references visible, amounts absent.
2. As `A-OUTSIDER`, request the list, a payslip, and history.
   **Expect** `403`/`404` with no existence disclosure.
3. Read the audit store for the full journey.
   **Expect** an event for every required action, including denied sensitive actions; zero amounts, basic salary values, net pay, or recipient addresses; audit reads themselves audited.
4. Inspect ordinary application logs and error responses.
   **Expect** no salary amounts, recipient addresses, or payslip content; correlation ids present.
5. Check response headers on every private endpoint.
   **Expect** `Cache-Control: no-store`.

## Scenario 10 — Accessibility and document presentation (FR-030, FR-061–FR-063; SC-018)

1. Complete configuration, run preparation, approval, release, export, and delivery journeys using keyboard only at 320×568, 768×1024, and 1280×900.
   **Expect** visible focus, programmatic labels, field-error association, no hidden required action, no horizontal scroll.
2. Verify status communication.
   **Expect** text labels for `DRAFT/CALCULATED/SUBMITTED/APPROVED/ISSUED`, delivery statuses, and failure reasons; never color alone.
3. Print a payslip on A4.
   **Expect** readable content without clipping; period and staff identity visible with the summary.

## Scenario 11 — Performance and scale (SC-004, SC-019)

1. Seed 500 staff with attendance and leave for one month; calculate.
   **Expect** calculation completes under 60 seconds; the list is usable within 3 seconds.
2. Seed 1,000 staff across 24 periods.
   **Expect** 95% of list, payslip-history, and delivery-status views usable within 3 seconds with server-side pagination.
3. Queue payslip generation for 500 staff.
   **Expect** the request returns promptly (`202`), the job progresses, and a slow operation shows progress rather than appearing complete.

## Scenario 12 — Recovery, operations, and failure truthfulness (FR-056, FR-057; Constitution IX)

1. Kill the delivery worker mid-job.
   **Expect** the lease expires and the job is reclaimed; no duplicate attempt number, no duplicate email.
2. Make the audit writer fail during approve/correct/send-enqueue.
   **Expect** `503`, no state change, no partial rows.
3. Make the calendar or time zone unavailable during calculation.
   **Expect** `503` with no calculated version overwritten.
4. Restore a backup containing configurations, run versions, payslips, and attempts.
   **Expect** complete, readable, consistent records; prior versions and supersession links intact.
5. Apply the approved retention policy to private files.
   **Expect** metadata and audit retained; no ordinary user deletion path.

## Scenario 13 — Scope exclusion scan (FR-002, FR-016; Exclusions)

Run a repository and API scan for forbidden capabilities and fields.

**Expect** zero matches for income tax, withholding, statutory contributions, loans, advances, bonuses, overtime, arrears, benefits, gratuity, bank transfer, IBAN, cheque printing, Finance posting, Excel/CSV salary export, SMS/WhatsApp payslip delivery, and pay-period administration.

## Exit Criteria

- Every scenario above passes with recorded FR/SC traceability.
- No unresolved clarification marker remains in the plan or contracts.
- No unresolved high-severity authorization, confidentiality, precision, or delivery-truthfulness finding remains.
- Approved operations-policy values (RPO/RTO, backup cadence, private-file retention) are recorded before release.
- The leave-category classification provider and the STF-01 verified-email field are available; otherwise the affected lines/deliveries correctly block rather than guess.
