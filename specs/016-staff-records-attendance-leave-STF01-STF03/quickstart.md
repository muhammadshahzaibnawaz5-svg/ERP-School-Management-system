# Quickstart Validation Guide: Staff Records, Attendance and Leave

**Feature**: `016-staff-records-attendance-leave`  
**Requirements**: STF-01, STF-03  
**Purpose**: Reproducible validation of the planned feature after implementation. This guide does not contain implementation code or complete test suites.

## Reference Artifacts

- [Feature specification](./spec.md)
- [Implementation plan](./plan.md)
- [Data model](./data-model.md)
- [OpenAPI contract](./contracts/staff-records.openapi.yaml)
- [Permission contract](./contracts/staff-permissions.md)
- [Staff work-calendar contract](./contracts/staff-work-calendar-read.schema.json)
- [Audit-event contract](./contracts/staff-audit-event.schema.json)

## Prerequisites

- Node.js 24 LTS and the repository package manager.
- Docker or an equivalent local PostgreSQL 16 environment.
- Implemented migration `0016_staff_records_attendance_leave`.
- A configured school with an authoritative IANA time zone.
- A published ACD-04 staff work calendar fixture with working days and holidays.
- ROL permission mappings for all capabilities in `contracts/staff-permissions.md`.
- Test identities representing:
  - staff record manager;
  - attendance administrator;
  - assigned supervisor with two direct reports;
  - unassigned supervisor;
  - staff administrator with leave-decision permission;
  - staff member/requester;
  - ordinary history reviewer;
  - sensitive-history reviewer;
  - audit reviewer;
  - unauthorized cross-school user.
- Shared audit writer configured to participate in the command transaction or an equivalent atomic durability boundary.

## Target Commands

Run the repository-equivalent commands after implementation. The exact script names are established during task generation, but the release workflow must expose equivalent repeatable commands.

```powershell
npm install
docker compose up -d postgres
npm run prisma:migrate
npm run seed -- staff-management-validation

npm run test:unit -- staff-management
npm run test:integration -- staff-management
npm run test:contract -- staff-management
npm run test:authorization -- staff-management
npm run test:concurrency -- staff-management
npm run test:e2e -- staff-management
npm run test:a11y -- staff-management
npm run test:performance -- staff-management
npm run test:operations -- staff-management
```

Every suite must run against isolated, deterministic fixtures and report the spec FR/SC identifiers it proves.

## Fixture Baseline

Prepare these dates in the school time zone:

- `D1`: published scheduled workday in the past.
- `D2`: another scheduled workday in the past.
- `D3`: published holiday/non-working day.
- `D4`: scheduled workday in the future.
- `D5–D7`: three consecutive dates containing two scheduled workdays and one holiday.

Prepare these staff identities:

- `S-MANAGER`: Active record manager.
- `S-SUPERVISOR`: Active assigned supervisor.
- `S-REQUESTER`: Active direct report of `S-SUPERVISOR`.
- `S-OTHER`: Active staff outside the supervisor's scope.
- `S-ENDED`: Ended staff with a historical employment period.

No fixture contains salary, payroll, payslip, leave-balance, device, or notification data.

## Scenario 1: Staff creation and complete field history

**Traceability**: FR-001, FR-004, FR-005, FR-022–FR-030; SC-001–SC-003, SC-010–SC-012.

1. As the record manager, create a Draft staff record with staff number, name, designation, department, supervisor, and contact values.
2. Update name, staff number, phone, email, address, designation, department, and supervisor in separate accepted changes.
3. Read current detail with `staff.record.view`.
4. Read history with ordinary `staff.history.view` only.
5. Read the same history with both ordinary and sensitive-history capabilities.

**Expected**:

- One stable StaffRecord exists; `recordVersion` increments for every accepted change.
- Every before-and-after value is present in immutable StaffRecordVersion history.
- The old staff number remains reserved to the same identity and cannot be assigned elsewhere.
- Ordinary history identifies that contact fields changed but omits their prior values.
- Sensitive history returns prior contact values only to the explicitly authorized, in-scope reviewer.
- Current and history responses are `Cache-Control: no-store`; every protected history read is audited.

## Scenario 2: Duplicate and concurrent staff-number protection

**Traceability**: FR-005, FR-025; SC-003.

1. Submit two concurrent creates with staff numbers that normalize to the same value.
2. Change one staff member's number, then try to assign the old number to another StaffRecord.
3. Repeat an identical create with the same idempotency key and payload; then reuse the key with a different payload.

**Expected**:

- Exactly one concurrent create succeeds; the other returns `409 duplicate_staff_number`.
- A historical number cannot be reassigned to another identity.
- Same idempotency key/payload returns the original result; changed payload returns `409 idempotency_conflict`.
- No partial reservation, version, or audit record remains after a rejected transaction.

## Scenario 3: Lifecycle, temporary inactivity, ending, and re-employment

**Traceability**: FR-002, FR-003, FR-006, FR-007; SC-002, SC-012.

Execute:

```text
DRAFT -> ACTIVE -> INACTIVE -> ACTIVE -> ENDED -> ACTIVE (re-employment)
```

**Expected**:

- First activation creates EmploymentPeriod 1.
- Inactivity/reactivation stays in Period 1 and requires the configured reason rules.
- Ending closes Period 1 with effective date and reason.
- Re-employment creates non-overlapping Period 2; Period 1 is unchanged.
- Invalid transitions, end-before-start, overlapping periods, self-supervisor, and stale versions return safe validation/conflict results.
- Backdated transition across contradictory attendance/leave returns `409 historical_conflict` and commits nothing.

## Scenario 4: Attendance authorization and complete status set

**Traceability**: FR-008–FR-010, FR-012, FR-022–FR-025; SC-004, SC-005, SC-010.

1. As the attendance administrator, record Present for `S-REQUESTER` on `D1`.
2. As `S-SUPERVISOR`, record Absent for the direct report on `D2`.
3. As the same supervisor, attempt to record `S-OTHER`.
4. Attempt manual `APPROVED_LEAVE` through the API.
5. Attempt attendance on `D3`, `D4`, a date outside active employment, and for `S-ENDED` after employment ended.

**Expected**:

- Authorized in-scope Present and Absent succeed.
- Unassigned/out-of-scope record attempts return 403 without revealing private details.
- Manual Approved Leave returns 422; only accepted leave may derive it.
- Holiday, future, and out-of-employment attempts fail with no current attendance or partial history.
- Attendance responses contain minimal identity/status/provenance and no contact or leave-reason fields.

## Scenario 5: Attendance correction and concurrency

**Traceability**: FR-010, FR-011, FR-013, FR-026–FR-028; SC-004, SC-005, SC-011.

1. Correct the `D1` Present result to Absent with a reason and expected version.
2. Attempt a correction with no reason.
3. Send two different corrections concurrently with the same expected version.
4. Inject audit-writer failure during a valid correction.

**Expected**:

- A new immutable attendance version supersedes the original; the original remains readable.
- Missing reason returns 422.
- One concurrent correction succeeds; the other returns `409 stale_version`.
- Audit failure returns `503 audit_unavailable`; current attendance and version chain remain unchanged.

## Scenario 6: Own leave submission, privacy, and withdrawal

**Traceability**: FR-014, FR-015, FR-022–FR-025, FR-029; SC-006, SC-010.

1. As `S-REQUESTER`, submit a request spanning `D5–D7` with category and private reason.
2. Read the request through the own-request route.
3. As `S-OTHER`, try to retrieve or infer the request.
4. Withdraw the Pending request as its requester.
5. Attempt withdrawal by another user and after a terminal decision.

**Expected**:

- A valid request enters Pending and snapshots the published calendar revision.
- The requester sees their own request; another staff user cannot discover it.
- Pending self-withdrawal produces Withdrawn and retains history.
- Another user or terminal-state withdrawal is denied/conflicted with no state change.
- Request reason never appears in attendance output, ordinary logs, or privacy-minimized audit payloads.

## Scenario 7: Leave acceptance and rejection rules

**Traceability**: FR-016, FR-017, FR-019–FR-021; SC-006–SC-009.

1. Submit a new Pending request for `D5–D7`.
2. Accept it as the assigned supervisor with no approval note.
3. Submit another request and reject it as an authorized staff administrator with a reason.
4. Attempt self-decision, out-of-scope decision, rejection without reason, and a second decision on a closed request.

**Expected**:

- One-stage acceptance by the assigned supervisor succeeds without a note.
- Only the two scheduled workdays become Approved Leave; the holiday remains in the requested range but creates no attendance result.
- Rejection requires and exposes the reason to the requester; no Approved Leave is created.
- Self/out-of-scope/missing-reason/repeated decisions fail safely and are audited where required.

## Scenario 8: Atomic multi-day acceptance and conflict handling

**Traceability**: FR-019, FR-020; SC-008, SC-009.

1. Put Present attendance on one requested workday and attempt acceptance.
2. Create an overlapping Accepted leave request and attempt another acceptance.
3. Resolve conflicts through authorized correction and retry.
4. Race leave acceptance against attendance correction for the same staff/date.

**Expected**:

- Present and overlapping Accepted leave block acceptance with conflicting dates identified.
- No decision or partial Approved Leave day is committed on failure.
- After authorized resolution, decision plus every scheduled day commits atomically.
- The race produces one consistent committed order and one retryable conflict; no mixed state.

## Scenario 9: Terminal leave-decision correction

**Traceability**: FR-018, FR-020, FR-026–FR-028; SC-007, SC-008, SC-011.

1. As an actor with `staff.leave.correct`, correct an Accepted decision to Rejected with a mandatory correction reason and rejection reason.
2. Verify each derived Approved Leave day restores its prior manual value or becomes not recorded through a CLEAR history event.
3. Correct a Rejected decision to Accepted after normal conflict/calendar checks.
4. Correct only the note/reason while retaining the same outcome.
5. Attempt correction without permission, by the requester, without reason, and with stale version.

**Expected**:

- Original decisions and accepted-day snapshots remain immutable and linked to the superseding decision.
- Attendance effects change atomically and preserve every prior version.
- Same-outcome correction changes decision text evidence only.
- Forbidden, missing-reason, and stale corrections leave all domain/audit state unchanged except required denied-action audit.

## Scenario 10: Calendar revision and dependency failure

**Traceability**: FR-009, FR-014, FR-019, FR-020, FR-025; SC-008, SC-009.

1. Accept leave using calendar revision `R1`.
2. Publish `R2` that changes one historical day between working/non-working.
3. Re-read the accepted request and attendance.
4. Simulate missing calendar and missing Settings time zone during new attendance/leave commands.

**Expected**:

- The R1 accepted-day snapshot and history remain unchanged after R2.
- New commands use R2.
- Missing calendar/time zone returns `503 calendar_unavailable` or `503 settings_unavailable`; no browser/host fallback and no state change.

## Scenario 11: Confidentiality and identifier probing

**Traceability**: FR-022–FR-024, FR-028–FR-031; SC-010–SC-012.

Run allow/deny cases for every capability in `contracts/staff-permissions.md`:

- current staff vs ordinary history vs sensitive contact history;
- attendance administration vs assigned-supervisor scope;
- own request vs another person's request;
- leave decision vs leave correction;
- audit review.

**Expected**:

- Cross-school, cross-department, non-direct-report, and ungranted requests are denied server-side.
- Protected 403/404 responses do not disclose record existence.
- Attendance projections contain no contact history or leave text.
- Audit projections contain changed field names/references, not raw contacts or leave text.
- Authorization revocation after screen load prevents the command at commit time.

## Scenario 12: Audit completeness and append-only enforcement

**Traceability**: FR-026–FR-030; SC-011, SC-012.

Validate one correlated event for:

- staff creation/update and lifecycle transition;
- staff history read;
- attendance create/correction;
- leave submission/withdrawal/acceptance/rejection/correction;
- audit read;
- denied sensitive operation.

**Expected**:

- Every event validates against `staff-audit-event.schema.json`.
- Ordinary update/delete attempts against domain history or audit evidence are blocked.
- Domain history holds full protected values; audit holds safe references and field names only.
- Audit-read access creates its own event without recursive sensitive payloads.

## Scenario 13: Scale and performance

**Traceability**: SC-001, SC-004, SC-006, SC-012, SC-013.

Seed:

- 10,000 StaffRecords across departments and supervisors;
- one 260-working-day attendance year (approximately 2.6 million current staff-day results);
- representative attendance correction and leave-decision history;
- paginated audit/history fixtures.

Measure:

- create/update/transition/attendance/decision command p95;
- staff search;
- one-month staff attendance view;
- one-month leave-history/decision queue view;
- history reconstruction for a disputed case.

**Expected**:

- Command p95 is at or below 800 ms with healthy dependencies.
- At least 95% of staff searches and month-level attendance/leave views become usable within 3 seconds.
- An authorized reviewer reconstructs a prepared case within 5 minutes.
- Query evidence shows pagination and bounded reads with no per-row calendar/identity calls.

## Scenario 14: Accessibility and responsive behavior

**Traceability**: FR-031, FR-032; SC-014.

Validate staff create/edit, lifecycle transition, attendance list/record/correction, own leave, decision queue, rejection validation, history, denial, empty, loading, conflict, and dependency-unavailable states.

**Expected**:

- Every critical task is keyboard operable with visible focus.
- Controls and status are programmatically named; errors are associated with fields and summarized.
- Status is not communicated by color alone.
- Required content/actions remain available at supported viewports, 200% text enlargement, and 400% reflow.
- Dates use the authoritative school context and user-facing labels are externalized.

## Scenario 15: Backup, restore, and retention controls

**Traceability**: FR-028–FR-030; Constitution IX.

1. Back up a fixture containing multiple staff versions, re-employment, attendance corrections, accepted/rejected/corrected leave, accepted-day snapshots, receipts, and audit references.
2. Restore into an isolated environment.
3. Run consistency checks from `data-model.md`.

**Expected**:

- Current projections equal the highest committed versions.
- Staff-number reservations remain unique; employment periods do not overlap.
- Attendance and decision chains remain complete; current pointers and day links resolve.
- Audit references remain reachable and private values remain protected.
- Approved RPO/RTO, backup frequency, retention, and restore cadence are attached to release evidence.

## Scenario 16: Payroll and adjacent-scope exclusion

**Traceability**: Scope Statement and Exclusions.

Run a contract/schema/UI/module review and the dedicated exclusion test.

```powershell
npm run test:contract -- staff-management-payroll-exclusion
npm run test:scope -- staff-management
```

**Expected**:

- No route, request field, response field, table, permission, UI control, job, or event calculates or exposes salary, payroll, allowances, deductions, payslips, leave balances/accrual, overtime, hours, device events, or notifications.
- Teacher-specific UIs and device integrations remain outside the module; future adapters use versioned contracts only.

## Release Evidence Checklist

- [ ] All FR-linked unit/integration/contract tests pass.
- [ ] Authorization matrix proves allowed and forbidden cases for every capability and scope.
- [ ] Concurrency suite proves one current attendance result and one effective leave decision.
- [ ] Confidentiality suite proves old contacts and leave text stay within approved projections.
- [ ] OpenAPI and both JSON Schemas validate.
- [ ] E2E scenarios prove complete history, lifecycle, attendance, leave, correction, and audit journeys.
- [ ] Accessibility/responsive manual and automated evidence is attached.
- [ ] Scale fixture meets SC-013 and command budgets.
- [ ] Backup/restore consistency evidence is attached.
- [ ] Operations approval records RPO/RTO, backup frequency, retention, and restore cadence.
- [ ] Payroll/adjacent-scope exclusion test passes.
