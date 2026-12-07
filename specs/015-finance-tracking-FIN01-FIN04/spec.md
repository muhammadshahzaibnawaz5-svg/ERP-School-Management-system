# Feature Specification: Finance Tracking and Money Recording

**Feature Branch**: `015-finance-tracking`

**Created**: 2026-12-07

**Status**: Draft

**Input**: User description: "Create the Finance Tracking feature using only FIN-01 through FIN-04 from Requirements.md. Cover money recording, PDF and Excel finance-report exports, tracking student fees and staff-related money, and expenses such as air conditioning and rent. Define authorized actors, money-record categories, source-module relationships, report filters only where necessary, transaction integrity, correction or reversal expectations, export permissions, audit history, edge cases, assumptions, explicit exclusions, traceability, and measurable success criteria. Do not describe this as a complete accounting system unless Requirements.md is updated."

**Scope Statement**: This feature provides practical Version 1 money tracking for FIN-01 through FIN-04. It is **not** a complete accounting system and does not provide formal accounting ledgers, profit or loss, balance sheets, bank reconciliation, or financial statements. Fees and Staff & Salary remain the owners of their posted transactions; Finance provides consolidated money-in, money-out, expense, and export views.

## Clarifications

### Session 2026-12-07

- Q: Which money records should Finance itself own, and what should “track fees of students and staff” cover? (FIN-01, FIN-03) → A: Finance owns only manual non-fee income and general expenses; student fee and staff payroll/staff-related money stay owned by Fees and Staff & Salary and appear in Finance as read-only posted movements.
- Q: What must every expense record capture before it can be posted? (FIN-01, FIN-04) → A: Date, category, amount, payment method, payee or vendor, and description; an external reference is required only for cheque or bank transfer.
- Q: When a posted transaction is wrong, should Finance allow reversal only, or require a linked replacement transaction? (FIN-01) → A: Allow reversal-only when the entry was entirely erroneous, and require a linked replacement when the underlying money movement still occurred.
- Q: Which finance reports and time scope should FIN-02 cover? (FIN-02) → A: Export all five defined reports, each scoped to one academic session and a date range; cross-session requests require separate reports.
- Q: How granular should Finance export permissions be? (FIN-02) → A: Require a separate export permission for each of the five report types; staff salary detail still requires salary permission.

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Record and post a manual money transaction (Priority: P1)

An authorized Accountant or Cashier records a manual money-in entry, such as a donation, or a money-out expense, such as rent, electricity, air-conditioning servicing, or repairs. The entry is validated, categorized, and either posted immediately or held for approval when the school's configured approval threshold applies. Once posted, the transaction cannot be edited or deleted.

**Why this priority**: FIN-01 is the foundation of money tracking. Without reliable recording, there is nothing to report, reconcile, or export.

**Independent Test**: Record manual income and expense entries with valid and invalid data, with and without approval thresholds, and verify posting, pending status, totals, duplicate warnings, and immutability.

**Acceptance Scenarios**:

1. **Given** an authorized Accountant is signed in, **When** they record a cash rent expense of PKR 50,000 for a valid date in the current academic session with category "Rent", **Then** the record is validated and posted, appears in money-out totals, and an audit event is created.
2. **Given** a configured approval threshold of PKR 75,000, **When** the Accountant records an air-conditioning repair expense of PKR 80,000, **Then** the record is held as pending approval, is excluded from financial totals, and is visible to an authorized Finance Approver.
3. **Given** a pending expense was recorded by the Accountant, **When** a different authorized Finance Approver approves it, **Then** the expense becomes posted, is included in totals, and both submission and approval are audited.
4. **Given** the Accountant also has approval permission, **When** they attempt to approve their own pending transaction, **Then** the system denies the approval and preserves the pending state.
5. **Given** an amount is zero, negative, has more than two decimal places, uses a mismatched category direction, or has a future transaction date, **When** the entry is submitted, **Then** the system rejects it with a clear error and creates no partial record.
6. **Given** an existing manual transaction with the same direction, amount, date, category, payment method, and external reference, **When** another matching entry is submitted, **Then** the system warns about a possible duplicate and requires an audited confirmation before posting.

---

### User Story 2 - Track student fee money and staff-related money from source modules (Priority: P1)

Finance receives posted student fee receipts and refunds from Fees, and posted payroll or other approved staff-related money from Staff & Salary. These source-linked transactions appear in Finance as read-only money movements with their source references, allowing authorized users to track fee income and staff-related payments without re-entering, editing, or reversing source records in Finance.

**Why this priority**: FIN-03 requires tracking student fees and staff-related money. The value depends on trusting the owning modules and preventing duplicate or conflicting financial records.

**Independent Test**: Post, reverse, and redeliver fee and payroll transactions from their source modules; verify exactly-once representation, read-only behavior, per-student and per-staff reporting, privacy limits, and source reconciliation.

**Acceptance Scenarios**:

1. **Given** Fees posts a student fee receipt, **When** Finance receives it, **Then** it appears once as money-in with the source module, source record reference, student reference, receipt reference, amount, date, payment method, and source status.
2. **Given** a source-linked fee receipt is visible in Finance, **When** an authorized Finance user attempts to edit, delete, or manually reverse it, **Then** the system denies the action and explains that the owning module must correct it.
3. **Given** Fees reverses a receipt, **When** Finance receives the reversal, **Then** the original remains visible as reversed, a linked reversal transaction with the opposite effect is recorded, the net effect is zero, and both records retain their source references.
4. **Given** Staff & Salary posts a monthly payroll amount, **When** Finance receives it, **Then** it appears once as money-out and is included in staff-related money tracking; per-staff salary detail is shown only to users with salary permission.
5. **Given** the same source posting is delivered more than once or two deliveries arrive concurrently, **When** Finance processes them, **Then** exactly one Finance transaction exists and the duplicate delivery is ignored or returns the existing result.
6. **Given** an authorized Finance user attempts to record a student fee receipt or payroll payment manually, **When** they submit it, **Then** the system rejects it and directs the user to the owning module.
7. **Given** a selected period and source module, **When** Finance totals are compared with the source module's posted totals, **Then** the totals reconcile, or an explicit mismatch warning is shown with the period, source, amount difference, and data-as-of time.
8. **Given** source data is unavailable or incomplete, **When** a Finance report is viewed, **Then** the report shows the last successful data time and an incomplete-data warning and does not present stale or partial data as complete.

---

### User Story 3 - Produce and export finance reports in PDF and Excel (Priority: P1)

An authorized finance user selects a finance report, applies only the necessary filters, reviews the results, and exports the same filtered view to PDF or Excel. The export preserves the report title, filter summary, totals, data-as-of time, and the permission boundaries of the user who generated it.

**Why this priority**: FIN-02 is the reporting and export obligation. Reports are only useful if they are accurate, filterable, and shareable in the required formats.

**Independent Test**: Generate money-in, money-out, consolidated, student-fee, and staff-money reports with filters; export each to PDF and Excel; verify row counts, totals, metadata, privacy, and audit records.

**Acceptance Scenarios**:

1. **Given** posted income and expenses exist for the current month, **When** an authorized user opens the money-in versus money-out report, **Then** the report shows daily and monthly totals, gross amounts, and net amounts after reversals, without labeling the result as profit or loss.
2. **Given** a filtered report is on screen, **When** the user exports it to PDF, **Then** the PDF includes the school name, report title, date range, applied filters, generated-by and generated-at details, data-as-of time, currency-formatted totals, detail rows, and page numbers, and it matches the on-screen result.
3. **Given** the same filtered report, **When** the user exports it to Excel, **Then** the workbook contains the same matching rows and totals as the on-screen and PDF results, with clear column headers and a summary.
4. **Given** a user has view permission but not export permission, **When** they request a PDF or Excel export, **Then** the system denies the export and creates no downloadable file.
5. **Given** a user lacks salary permission, **When** they export a staff-related money report, **Then** per-staff salary detail is redacted or aggregated and no salary amount beyond their permission is exposed.
6. **Given** a large report is exported, **When** generation takes longer than an immediate response, **Then** the user sees a clear in-progress state and a completion or failure result; a failed export is never presented as complete or downloadable.
7. **Given** a filter returns no records, **When** the report is exported, **Then** the export shows zero totals and an explicit no-records note rather than an empty or misleading file.
8. **Given** any successful or failed export, **When** the action completes, **Then** an audit record captures the user, time, report, filters, format, row count, total amount, data-as-of time, and outcome.

---

### User Story 4 - Correct a posted transaction by reversal (Priority: P2)

When a posted manual transaction is wrong, an authorized user reverses the whole transaction with a mandatory reason. If the underlying money movement still occurred but was recorded incorrectly, the user records a linked replacement transaction. If the entry was entirely erroneous and no money moved, reversal-only is sufficient. The original remains visible with its original values, the reversal is linked to it, and neither can be edited or deleted.

**Why this priority**: Transaction integrity and defensible correction are essential for financial trust, but they depend on the recording and reporting flows above.

**Independent Test**: Post, approve, reverse, and re-enter transactions; attempt edit, delete, double reversal, reversal of a reversal, and reversal of pending or rejected records; verify net totals and audit history.

**Acceptance Scenarios**:

1. **Given** a posted manual expense is wrong, **When** an authorized user reverses it with a reason, **Then** the original remains unchanged and marked reversed, a linked reversal transaction is posted with the opposite effect, totals update, and the reason is audited.
2. **Given** a real expense was posted with the wrong category or payee, **When** an authorized user reverses it and records a replacement, **Then** the replacement is linked to both the reversal and the original, the net total reflects the corrected amount, and both links are audited.
3. **Given** a posted transaction exists, **When** any user attempts to edit or delete it, **Then** the system denies the action and preserves the original.
4. **Given** a transaction is already reversed, **When** another reversal is attempted, **Then** the system denies it; a reversal transaction cannot itself be reversed.
5. **Given** a transaction is pending approval or was rejected, **When** a reversal is attempted, **Then** the system denies it and offers the applicable correction path.
6. **Given** two authorized users attempt to reverse or approve the same transaction concurrently, **When** both requests complete, **Then** only one succeeds and the other receives a clear conflict result with no double posting.
7. **Given** a source-linked transaction, **When** a Finance user attempts a reversal, **Then** the system denies it and requires the owning module to post the correction.

---

### User Story 5 - Audit, permissions, and privacy review (Priority: P2)

A time-limited read-only Auditor or authorized finance viewer reviews transactions, reversals, source relationships, and export history. All sensitive actions are recorded in an append-only audit history, and access to financial, student, and salary information is limited by role and scope.

**Why this priority**: Financial records must be defensible and private. Audit and permission evidence turns money tracking into a trustworthy school record.

**Independent Test**: Perform allowed and denied actions as each actor; verify server-side enforcement, salary and student privacy, append-only audit entries, export logging, and Auditor time limits.

**Acceptance Scenarios**:

1. **Given** an Auditor has time-limited read-only access, **When** they view transactions, reversals, source links, and export history, **Then** they can review the records but cannot create, approve, reject, reverse, configure categories, or alter source data.
2. **Given** the Auditor has an explicit export grant, **When** they export a report, **Then** the export is permitted and audited; without the grant, the export is denied.
3. **Given** a Teacher, Student, or Parent attempts to open Finance, **When** the request is processed, **Then** access is denied server-side and no financial, salary, or other student's data is disclosed.
4. **Given** a user lacks salary permission, **When** they view or export staff-related money, **Then** they see only permitted aggregate information and no individual salary detail.
5. **Given** any sensitive Finance action occurs, **When** it completes, **Then** an append-only audit event records the actor or system, role context, timestamp, action, affected record, before/after or change context, reason where required, source reference where applicable, outcome, and correlation reference.
6. **Given** an authorized user accesses the audit history, **When** the access occurs, **Then** the access is itself authorized and audited where supported, and ordinary users cannot edit or delete audit events.

### Edge Cases

- **Duplicate source delivery**: The same fee or payroll posting arrives twice or concurrently; exactly one Finance transaction exists and the duplicate is ignored or returns the existing result.
- **Source reversal after reporting**: A source receipt or payroll posting is reversed after Finance reported it; the original remains in its original period, the reversal appears in the period it is received, and net totals reflect both without rewriting history.
- **Source module unavailable**: Finance shows the last successful data time and an incomplete-data warning; no stale source totals are presented as current.
- **Unknown or invalid source reference**: The posting is rejected or quarantined with a clear reason and is not counted; authorized staff can investigate without exposing sensitive data.
- **Manual duplicate entry**: Same direction, amount, date, category, payment method, and external or party reference triggers a warning and requires audited confirmation.
- **Zero, negative, over-precise, or oversized amount**: The record is rejected with a clear error and no partial state.
- **Future transaction date**: Rejected. Backdated entries are allowed only when the date falls within the selected academic session and are recorded with both transaction date and entry time.
- **Date outside selected session**: Rejected; the user must select the correct session, and cross-session records are not silently merged.
- **Category deactivated after use**: Existing and pending records retain their category; the category cannot be used for new records.
- **Category direction mismatch**: An expense cannot use a money-in category, and a money-in entry cannot use an expense category.
- **Category referenced by transactions**: The category cannot be deleted; it can be deactivated.
- **Approval threshold changed after submission**: The threshold in force at submission is snapshotted; a later change does not retroactively bypass or impose approval on that record.
- **Pending record entered incorrectly**: The pending record cannot be edited; an authorized approver rejects it with a reason, and a new corrected record may be created and linked to the rejected record.
- **No available approver**: The record remains pending; the system does not auto-approve or allow the recorder to bypass the two-person rule.
- **Self-approval**: Denied even if the user holds both recorder and approver permissions.
- **Rejected record**: Remains visible in audit and is excluded from totals; a new corrected record may be created and linked to the rejected one.
- **Reversal of a reversal**: Denied; a correction to an erroneous reversal requires a new audited correcting entry or source-module correction, not a reversal chain.
- **Partial correction**: Not supported as a partial reversal; reverse the whole transaction and, when the money movement still occurred, record a linked replacement for the corrected amount.
- **Reversal of pending or rejected record**: Denied; use approval, rejection, or a new record as applicable.
- **Concurrent approval and reversal**: Only one state transition succeeds; the other receives a conflict and no double posting occurs.
- **Cheque returned or payment failed after posting**: Record a full reversal with the returned-cheque or failure reason, then record a linked replacement if the payment is retried or corrected.
- **Fee refund**: Appears as money-out from Fees and does not reduce a Finance-computed fee balance because Finance does not compute fee balances.
- **Payroll reversal**: Appears as a linked reversal from Staff & Salary and does not change payroll calculation or payslip data.
- **Staff member leaves**: Historical staff-related money remains visible to authorized users; no future payroll postings are invented by Finance.
- **Student withdraws or transfers**: Historical student fee money remains; Finance does not infer new fee obligations.
- **Salary detail in a report**: Redacted or aggregated for users without salary permission; the export must obey the same restriction.
- **Export permission revoked during a long export**: The export is denied or cancelled at completion and is not delivered.
- **Auditor access expires during a session**: Further actions are denied and the session is ended or downgraded according to the configured time limit.
- **Empty report**: Zero totals and an explicit no-records note; the user is not shown a blank or misleading file.
- **Large export failure**: No partial or corrupt file is presented as complete; the user can retry and the failure is audited.
- **Report date range spans sessions**: The report is scoped to one selected academic session; a cross-session request is rejected or requires separate session reports.
- **Currency mismatch from a source**: The posting is rejected or quarantined for investigation; Finance does not convert currencies.
- **School time zone boundary**: Transaction dates and report periods use the school's configured time zone, not the user's device time.

## Requirements *(mandatory)*

### Authorized Actors & Permissions

| Actor | May | Must not |
|-------|-----|----------|
| Principal / School Owner | View all Finance records within scope; approve, reject, reverse, configure categories and thresholds, and export where explicitly granted. | Bypass the two-person rule, approve their own entry, edit or delete posted records, or alter source-module transactions. |
| Finance Admin | Create, rename, deactivate, and view money categories; configure approval thresholds; view transactions and reports; export where granted. | Record, approve, or reverse transactions unless also granted the applicable finance role. |
| Accountant / Cashier | Record manual money-in and money-out transactions; view source-linked transactions and reports; export where granted. | Approve their own entries, approve above their authority, configure categories, or edit, delete, or manually reverse source-owned transactions. |
| Finance Approver | Approve or reject pending manual transactions within authority; reverse posted manual transactions within authority; view reports and export where granted. | Approve their own entries, bypass the two-person rule, or alter source-module transactions. |
| School Admin | View and export Finance information only where explicitly granted. | Record, approve, reverse, or configure Finance unless also assigned a Finance role. |
| Auditor | View transactions, reversals, source links, audit history, and export history on a time-limited, read-only basis; export only with an explicit per-report grant. | Create, edit, delete, approve, reject, reverse, configure, or alter any financial record or source data. |
| Source module system actor (Fees, Staff & Salary) | Post source-linked transactions and reversals through the approved interface. | Impersonate a human user or post through a manual-entry path. |
| Teacher / Student / Parent | No Finance module access. Own salary or fee information remains in the owning module or portal. | View school-wide, other-student, other-staff, or salary data through Finance. |

- Role names refer to roles configured through Roles & Permissions (ROL-01, ROL-02). This feature MUST NOT create new product roles or privileges beyond the permissions needed for FIN-01 through FIN-04.
- All access and actions MUST be enforced at the authoritative server boundary. Hiding a control in the interface is not an authorization control.
- Permissions MUST be checked for both the action and the specific record and scope, including academic session, student, staff, and source module.
- Export permission MUST be granted separately for each of the five report types; permission for one report type MUST NOT grant export access to another.

### Money-Record Categories

Categories are controlled labels for reporting and do not replace a chart of accounts. Categories MUST be configurable, but the following initial set MUST be available.

| Direction | Origin | Initial categories |
|-----------|--------|--------------------|
| Money in | Manual | Donation, Grant, Rent Income, Sale of Asset or Scrap, Other Income |
| Money out | Manual | Rent, Utilities (including electricity and air-conditioning), Repairs and Maintenance (including air-conditioning servicing), Supplies, Transport, Event Costs, Other Expense |
| Money in | Source-owned (Fees) | Student Fee Receipts |
| Money out | Source-owned (Fees) | Student Fee Refunds |
| Money out | Source-owned (Staff & Salary) | Staff Payroll, Staff-Related Payments |

- A category MUST have a name, direction, active status, and origin type (manual or source-owned).
- Category names MUST be unique per direction, ignoring case and surrounding spaces.
- Source-owned categories MUST NOT be edited, deleted, or selected for manual entry.
- An in-use category MUST NOT be deleted. It MAY be deactivated so it cannot be used for new records.
- Existing and pending records MUST retain their category when it is deactivated.
- Manual categories MUST NOT be used to record student fee receipts, fee refunds, payroll, staff advances, or other staff-related payments; those records are source-owned.
- A reversal transaction MUST retain the original transaction's category and MUST be identified as a reversal, so reversal reporting remains traceable without creating a separate accounting category. A system-generated reversal is exempt from the category-direction check because it deliberately has the opposite effect.

### Source-Module Relationships

| Source module | Source event | Finance direction | Finance behavior | Finance may change? |
|---------------|--------------|-------------------|------------------|---------------------|
| Fees | Student fee receipt posted | Money in | Display and report with source and student references | No |
| Fees | Fee refund issued | Money out | Display and report with source and student references | No |
| Fees | Receipt or refund reversed | Linked reversal | Preserve original as reversed; show linked opposite effect | No |
| Staff & Salary | Payroll or approved staff-related payment posted | Money out | Display and report; per-staff detail only with salary permission | No |
| Staff & Salary | Payroll or staff-related payment reversed | Linked reversal | Preserve original as reversed; show linked opposite effect | No |
| Finance | Manual non-fee income | Money in | Create, approve, reject, reverse | Yes, by authorized Finance roles |
| Finance | Manual expense | Money out | Create, approve, reject, reverse | Yes, by authorized Finance roles |

- Finance's owned records are limited to manual non-fee income and manual general expenses. Finance does not own student fee records, fee refunds, payroll, staff advances, or any other staff-related payment.
- Fees and Staff & Salary retain ownership of their transactions, calculations, and source status.
- Finance MUST NOT recalculate source amounts or derive fee balances or payroll amounts.
- A source posting MUST carry an immutable source reference that is unique within its source module and record type.
- Source postings are treated as already approved in their owning module; Finance does not re-approve them.
- Reversals of source-owned transactions MUST originate in the owning module. Finance reflects them and does not offer a manual reversal.

### Functional Requirements

#### Money Recording and Categories

- **FR-001**: System MUST allow an authorized Accountant or Cashier to record a manual money-in or money-out transaction containing direction, category, amount, currency, transaction date, academic session, payment method, optional payer reference for money-in, optional external reference, and note. Every money-out expense MUST also include a payee or vendor and a description, and a cheque or bank transfer MUST include an external reference.
- **FR-002**: System MUST allow an authorized Finance Admin or Principal/School Owner with an explicit grant to create, rename, deactivate, and view money categories with a name, direction, active status, and origin type, and MUST enforce unique category names per direction.
- **FR-003**: System MUST provide the initial manual categories listed in Money-Record Categories and MUST allow additional manual categories to be configured without creating a chart of accounts.
- **FR-004**: System MUST reject a manual record with a zero or negative amount, more than two decimal places, a currency other than the school's configured currency, a future transaction date, a date outside the selected academic session, an inactive or direction-mismatched category, an invalid payment method, a missing cheque or bank-transfer reference, or a missing payee or vendor or description on an expense, and MUST create no partial record.
- **FR-005**: System MUST allow an authorized Finance Admin or Principal/School Owner with an explicit grant to configure approval thresholds by direction or category with an effective period, and MUST apply the threshold in force at submission time: a manual record at or above the threshold MUST become pending approval, and a record below the threshold MUST post immediately. The applicable threshold MUST be snapshotted on the record.
- **FR-006**: System MUST require a different authorized Finance Approver to approve a pending record; the recorder MUST NOT approve their own record, and the system MUST NOT auto-approve when no approver is available.
- **FR-007**: System MUST record a rejection with a mandatory reason, exclude pending and rejected records from financial totals, show pending records only in a clearly labeled pending view for authorized users, and keep rejected records visible for audit. A corrected record MAY be linked to the rejected record.
- **FR-008**: System MUST make a submitted or posted transaction immutable. No user may edit or delete it. A correction MUST be a full reversal linked to the original with a mandatory reason. When the underlying money movement still occurred, a replacement transaction MUST be recorded and linked to both the reversal and the original. When the original was entirely erroneous and no money moved, reversal-only is sufficient. A rejected record MAY be linked to a new corrected record.
- **FR-009**: System MUST enforce at most one active reversal per original transaction; a reversal transaction MUST NOT be reversible, and pending or rejected transactions MUST NOT be reversible.
- **FR-010**: System MUST detect a possible duplicate manual entry using direction, amount, transaction date, category, payment method, and external reference or party reference, and MUST require an audited confirmation before accepting a confirmed duplicate.
- **FR-011**: System MUST make manual recording, approval, rejection, reversal, and source ingestion all-or-nothing and safe to retry. Concurrent or repeated requests MUST NOT create duplicate transactions, double postings, or partial state.
- **FR-012**: System MUST store the currency with each transaction and MUST use Pakistani Rupees (PKR) as the school's configured currency for Version 1. The system MUST NOT perform currency conversion.
- **FR-013**: System MUST support manual payment methods of cash, bank transfer, cheque, and other approved manual methods. A cheque or bank transfer MUST require an external reference. Online payment gateways are out of scope.
- **FR-014**: System MUST distinguish transaction date from recorded timestamp, use the transaction date for period reporting, use the school's configured time zone for date boundaries, and reject future transaction dates.
- **FR-015**: System MUST allow backdated manual entries only when the transaction date falls within the selected academic session, and MUST retain both the transaction date and the entry timestamp for audit.

#### Student Fee and Staff-Related Money Tracking

- **FR-016**: System MUST ingest posted student fee receipts from Fees as money-in transactions containing the source module, source record type, source record reference, source status, source timestamp, student reference, receipt reference, amount, currency, transaction date, and payment method.
- **FR-017**: System MUST ingest fee refunds from Fees as money-out transactions and receipt or refund reversals as linked reversal transactions, and MUST treat the source module's status as authoritative.
- **FR-018**: System MUST ingest posted staff payroll and other approved staff-related money from Staff & Salary as money-out transactions containing the source module, source record type, source record reference, source status, source timestamp, staff reference, payroll or payment reference, amount, currency, transaction date, and payment method.
- **FR-019**: System MUST ingest staff payroll or staff-related reversals from Staff & Salary as linked reversal transactions and MUST NOT recalculate, edit, or replace the source amount.
- **FR-020**: System MUST record each source posting exactly once using a unique source reference and MUST ignore or return the existing result for a duplicate delivery; a conflicting or invalid source reference MUST be rejected or quarantined and flagged without counting toward totals.
- **FR-021**: System MUST NOT allow any user to create, edit, delete, recalculate, or manually reverse a source-owned transaction. A manual entry MUST NOT be used as a substitute for a student fee receipt, fee refund, payroll posting, payroll reversal, or any other staff-related payment, even when the owning module is unavailable.
- **FR-022**: System MUST provide a student fee money-tracking view and report showing, per student, the money received, receipt count, first and last payment date, source references, and source status within the authorized class and session scope. Outstanding fee balances MUST be read-only values supplied by Fees if displayed, MUST NOT be calculated by Finance, and MUST NOT be treated as Finance-owned dues or arrears.
- **FR-023**: System MUST provide a staff-related money-tracking view and report showing payroll and approved staff-related payments by staff member or in aggregate, with payroll period, source references, and source status. Per-staff salary detail MUST require explicit salary permission; otherwise only permitted aggregate information may be shown.
- **FR-024**: System MUST reconcile Finance totals by source module and period against the source module's posted totals. A mismatch MUST be flagged with the source module, period, amount difference, and data-as-of time, and MUST NOT be silently ignored.
- **FR-025**: System MUST show the last successful source data time and an incomplete-data warning when source data is unavailable, delayed, or incomplete, and MUST NOT present stale or partial source data as complete.
- **FR-026**: System MUST show money in versus money out by day, month, and academic session, including gross amounts and net amounts after reversals. The system MUST NOT calculate, label, or present profit, loss, balance sheet, cash-flow statement, or other formal accounting results.

#### Reports and Exports

- **FR-027**: System MUST provide finance reports for money in, money out and expenses, consolidated money in versus money out, student fee money tracking, and staff-related money tracking. All five reports MUST be exportable to PDF and Excel. Every report MUST display a data-as-of time and an incomplete-data flag where applicable, and the money-out and expense report MUST group expenses by category and show payee or vendor and description.
- **FR-028**: System MUST support only the filters necessary for each report: a required date range and academic session, plus, where meaningful for the report, optional direction, category, source module, payment method, and status. Student fee tracking MAY additionally filter by class and student. Staff-related tracking MAY additionally filter by staff member only for users with salary permission.
- **FR-029**: System MUST scope every report to one selected academic session and MUST reject or require separate reports for a cross-session request. The default date range MUST be the current month and the default session MUST be the current academic session.
- **FR-030**: System MUST apply report filters, record scope, and permission rules server-side and MUST NOT trust client-supplied session, student, staff, amount, status, or scope values.
- **FR-031**: System MUST export the currently filtered report to PDF with the school name, report title, date range, applied filters, generated-by and generated-at details, data-as-of time, currency-formatted totals, detail rows, and page numbers.
- **FR-032**: System MUST export the currently filtered report to Excel with the same matching rows and totals as the on-screen and PDF results, clear column headers, and a summary.
- **FR-033**: System MUST require a separate export permission for each of the five report types in addition to view permission. A user without export permission for a report type MUST NOT receive a PDF or Excel file for that report, and permission for one report type MUST NOT grant export access to another.
- **FR-034**: System MUST treat exports as private, access-controlled files and MUST NOT create a public link. A large export MUST show a clear in-progress state and a completion or failure result.
- **FR-035**: System MUST redact or aggregate student fee, staff salary, and other sensitive detail in exports when the exporting user lacks the corresponding permission, using the same rules as the on-screen report.
- **FR-036**: System MUST NOT present a partial, corrupt, failed, or stale export as complete or downloadable. A failed export MUST be retryable and MUST be recorded as failed.
- **FR-037**: System MUST allow an export of a report with no matching records, showing zero totals and an explicit no-records note rather than a blank or misleading result.
- **FR-038**: System MUST record every export attempt with the user, timestamp, report, filters, format, row count, total amount, data-as-of time, and outcome, including denied and failed attempts where applicable.

#### Integrity, Audit, and Access

- **FR-039**: System MUST create an append-only audit event for every manual record creation, approval, rejection, posting, reversal, category creation or change, source ingestion, export, audit-access event, and denied sensitive action.
- **FR-040**: Each audit event MUST include the actor or system, role context, timestamp, action, affected record, before/after or sufficient change context, mandatory reason where applicable, source reference where applicable, outcome, and correlation reference.
- **FR-041**: System MUST protect audit events from alteration or deletion by ordinary users, administrators, and the audited action, and MUST restrict access to audit data to authorized roles.
- **FR-042**: System MUST enforce the Authorized Actors & Permissions rules server-side for every create, view, approve, reject, reverse, configure, export, and audit action, and MUST deny access by default.
- **FR-043**: System MUST enforce time limits on Auditor access and MUST deny further operational or export actions after the limit is reached unless a new authorized grant is issued.
- **FR-044**: System MUST deny Teachers, Students, and Parents access to the Finance module. Their own fee or salary visibility remains owned by Fees, the Student portal, or the Teacher/Staff module as applicable.
- **FR-045**: System MUST classify finance, student fee, staff, and salary information as private; MUST minimize its display, export, and logging; and MUST NOT write full financial details, salary values, or other sensitive identifiers to ordinary logs or error messages.
- **FR-046**: System MUST retain financial records, source links, reversal links, export records, and audit events for the approved financial retention period, assumed to be at least ten years unless school policy requires longer. Ordinary users MUST NOT delete them.
- **FR-047**: System MUST format monetary values in PKR with two decimal places, dates according to the approved Pakistani school context, and user-facing text through externalized labels so the base English interface can be localized without changing financial logic.
- **FR-048**: System MUST make Finance screens and controls keyboard operable, expose programmatic labels and error associations, preserve visible focus, avoid color-only status, and remain usable at the supported viewport sizes.

### Key Entities

- **Money Transaction**: A posted, pending, rejected, or reversed manual or source-linked money movement. Key attributes: transaction reference, direction (money in or money out), origin type (manual, Fees, Staff & Salary), category, amount, currency, transaction date, entry timestamp, academic session, payment method, payer reference or payee/vendor reference, description, external reference, note, approval rule snapshot, approval state, source module, source record type, source record reference, source status, source timestamp, reversal link, status, created by, approved by, approved at.
- **Money Category**: A controlled reporting label. Key attributes: name, direction, origin type (manual or source-owned), active status, created by, created at, deactivated by, deactivated at.
- **Approval Rule**: A configured threshold and required approver permission for manual transactions. Key attributes: threshold amount, direction or category scope, required approver permission, effective period, active status, configured by, configured at.
- **Source Posting Link**: The immutable relationship between a Finance transaction and its owning source record. Key attributes: source module, source record type, source record reference, source status, source amount, source timestamp, received timestamp, data-as-of reference.
- **Reversal Link**: The relationship between an original transaction and its linked reversal, plus any linked replacement. Key attributes: original transaction, reversal transaction, replacement transaction where required, reason, actor, timestamp, approval reference where required.
- **Audit Event**: An append-only record of a sensitive Finance action. Key attributes: event reference, actor or system, role context, action, affected record, before/after or change context, reason, source reference, outcome, timestamp, correlation reference.
- **Export Record**: Evidence of a finance report export. Key attributes: export reference, report, format, filters, row count, reported totals, data-as-of time, requested by, requested at, completed at, outcome, failure reason.
- **Finance Report View**: A derived, permission-scoped view of money transactions and source links. Key attributes: report type, date range, academic session, filters, gross totals, reversal totals, net totals, row detail, data-as-of time, incomplete-data flag.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: An authorized Accountant can record a valid manual money transaction in under 60 seconds, and an authorized Finance Approver can approve or reject a pending transaction in under 30 seconds.
- **SC-002**: 100% of posted transactions are immutable; zero successful edits or deletions occur in acceptance testing.
- **SC-003**: 100% of corrections use a linked reversal with a recorded reason; 100% of replacements are linked to their reversal and original; zero unlinked corrections or reversal chains occur.
- **SC-004**: 100% of source postings appear in Finance exactly once under repeated, concurrent, and retried delivery; zero duplicate source-linked transactions are created.
- **SC-005**: 100% of Finance source totals reconcile with the owning module's posted totals for the tested periods, or every mismatch is surfaced with a clear investigation warning; zero mismatches are silently ignored.
- **SC-006**: Zero manual student fee receipts or staff-related payments are accepted by Finance; 100% of such attempts are denied and audited.
- **SC-007**: A 10,000-row finance report loads on screen within 30 seconds, and PDF and Excel exports of the same report complete within 2 minutes under normal operating conditions.
- **SC-008**: 100% of PDF and Excel exports match the on-screen filtered row count, totals, and filter summary; zero exports silently include records outside the selected filters or scope.
- **SC-009**: 100% of export attempts, including denied and failed attempts, are audited; zero unauthorized exports, including cross-report-type exports, produce a downloadable file.
- **SC-010**: 100% of sensitive Finance actions create an append-only audit event with actor, timestamp, action, affected record, change context, reason where required, and outcome.
- **SC-011**: 100% of authorization tests prove both allowed and denied cases for recording, approval, reversal, category configuration, export, source access, and audit access; zero cross-user or cross-student data exposures occur.
- **SC-012**: 100% of staff-related money views and exports hide individual salary detail from users without salary permission, and 100% of permitted salary views show the correct source-backed amount.
- **SC-013**: An authorized finance user can produce a monthly money-in versus money-out report for a selected session and export it in under 5 minutes.
- **SC-014**: 100% of posted expense transactions have a valid category, payment method, payee or vendor, and description; zero posted expenses are uncategorized or missing required expense information.
- **SC-015**: At least 95% of authorized finance staff can complete the routine record, review, and export tasks without support escalation in acceptance testing.
- **SC-016**: 100% of finance reports display a data-as-of time, and 100% of reports built from unavailable or incomplete source data show a warning rather than presenting stale data as complete.
- **SC-017**: 100% of financial records, source links, reversal links, export records, and audit events remain retrievable for the approved retention period; zero are deleted by ordinary users.
- **SC-018**: 100% of critical Finance screens are keyboard operable, expose programmatic labels and errors, preserve visible focus, avoid color-only status, and remain usable at the supported viewport sizes.
- **SC-019**: 100% of finance reports and exports display amounts in PKR with two decimal places and use the school's configured time zone for date boundaries.
- **SC-020**: 100% of source reversal and correction events remain linked to their originals with both records visible; zero source histories are rewritten or replaced in Finance.

## Assumptions

- **Scope**: FIN-01 through FIN-04 provide practical money tracking, not a complete accounting system. No formal accounting features are implied beyond the explicit requirements in this specification.
- **Source ownership**: Fees owns fee configuration, billing, collection, receipts, refunds, dues, and fee history. Staff & Salary owns payroll calculation, salary configuration, payslips, and staff payment records. Finance consumes their posted results and does not own or manually recreate student fee or staff-related money records when a source module is unavailable.
- **Source interfaces**: Fees and Staff & Salary can provide posted transactions and reversals with a stable source reference, status, timestamp, amount, currency, date, payment method, and permitted student or staff reference.
- **Fee money**: Student fee income and refunds reach Finance only through Fees. Finance does not record student fee payments manually.
- **Staff-related money**: Staff-related money means payroll and other approved staff payment postings supplied by Staff & Salary. It does not include salary calculation, payslip generation, or manual payroll entry in Finance.
- **Approval thresholds**: The school configures approval thresholds for manual transactions through authorized Finance roles. Source postings are already approved by their owning module and are not re-approved in Finance. These thresholds and the two-person check are integrity controls for FIN-01, not a new accounting or approval module.
- **Two-person rule**: When a manual transaction meets the configured threshold, a different authorized Finance Approver must approve it. There is no emergency bypass in this feature.
- **Correction rule**: Reversal-only is allowed when the original entry was entirely erroneous and no money moved. A linked replacement is required when the underlying money movement still occurred but was recorded incorrectly. Partial reversal and direct amount adjustment are not supported.
- **Currency**: The school uses one configured currency, Pakistani Rupees (PKR), for Version 1. Multi-currency and currency conversion are out of scope.
- **Academic session**: Each money transaction belongs to exactly one academic session derived from the selected session and validated against the transaction date. Cross-session consolidation is out of scope.
- **Categories**: Categories are reporting labels, not accounting accounts. The initial category list may be extended by an authorized Finance Admin, but no chart of accounts is created.
- **Reports**: The default report period is the current month and the default session is the current academic session. All five defined reports are exportable. Cross-session reports are not supported; each session must be reported separately.
- **Money in versus money out**: The consolidated report shows gross and net money movement after reversals. It is not profit, loss, income statement, cash-flow statement, or any other formal accounting result.
- **Source reconciliation**: Reconciliation under FIN-03 is a tracking check that Finance and its source modules report the same posted totals for the same scope. It is not bank reconciliation or a formal accounting reconciliation.
- **Retention**: Financial records, source links, reversal links, export records, and audit events are retained for at least ten years unless school policy requires longer. This is an assumption pending an approved retention policy.
- **Exports**: FIN-02 requires PDF and Excel export files. Export permission is granted separately for each of the five report types, and salary detail still requires salary permission. This feature does not automatically email reports or publish them to a public location.
- **No attachments**: Receipt images, invoice scans, and document OCR are not part of FIN-01 through FIN-04. Expense payee or vendor and description are captured as text; a receipt or invoice reference is required only for cheque or bank transfer.
- **No period locking**: FIN-01 through FIN-04 do not define financial period locking. This feature does not introduce it; a future period-lock requirement needs a requirements amendment.
- **No offline mode**: Finance actions require the authoritative system to be available. Offline recording and later synchronization are out of scope.
- **Auditor access**: Auditor access is time-limited and read-only. Export by an Auditor requires an explicit per-report grant.
- **School context**: The school uses the approved Pakistani school context, PKR currency, and configured time zone. User-facing text is externalized for localization.

## Dependencies

- **Fees Module (FEE-04, FEE-05, FEE-07, FEE-08)**: Provides student fee receipts, refunds, reversals, source references, and optionally read-only outstanding fee balances for the student fee tracking report.
- **Staff & Salary Module (STF-02, STF-04)**: Provides posted payroll, other approved staff-related payments, and their reversals with source references and payroll period context.
- **Roles & Permissions (ROL-01, ROL-02)**: Provides roles, permissions including per-report export permissions, scope boundaries, and time-limited Auditor access.
- **Settings (SET-02)**: Provides school name, currency, time zone, locale, and output branding for reports.
- **Academics (ACD-02)**: Provides academic sessions and their date ranges.
- **Student and Staff records (STU, ADM, STF)**: Provide the student and staff identities referenced by source postings without transferring ownership of those records to Finance.
- **Documents, Files, Imports and Exports (Module 11)**: Provides shared private-file handling, secure download, background export processing, and export logging where used. FIN-02 owns the finance report content and permissions.

## Exclusions

The following are explicitly **out of scope** for this feature (FIN-01 through FIN-04 only):

- **Complete accounting system**: No chart of accounts, journal entries, general ledger, subsidiary ledgers, trial balance, balance sheet, income statement, cash-flow statement, bank reconciliation, accrual accounting, depreciation, budgets, cost centers, or formal profit and loss.
- **Fee configuration, billing, and challans**: FEE-01 through FEE-04 remain owned by Fees.
- **Fee collection, discounts, adjustments, receipts, and reminders**: FEE-05 through FEE-09 remain owned by Fees. Finance does not collect fees, issue receipts, calculate dues, or send reminders.
- **Student or parent fee portal**: STU-03 and the Fees portal own student and parent fee visibility. Finance provides no student or parent access.
- **Payroll calculation, salary configuration, payslips, and payslip delivery**: STF-02 and STF-04 remain owned by Staff & Salary. Finance does not calculate salaries, generate payslips, or email them.
- **Payment gateways and online collection**: No JazzCash, Easypaisa, card, bank feed, or other online payment integration.
- **Bank reconciliation and cheque printing**: No automatic bank matching, bank statement import, or cheque printing.
- **Multi-currency and multi-branch consolidation**: No currency conversion, exchange rates, branch consolidation, or inter-branch transfers.
- **Inventory, purchase orders, vendor management, and fixed-asset registers**: Expenses are tracked as money out, not as inventory or asset accounting.
- **Attachments and OCR**: No receipt image upload, invoice attachment, or document scanning.
- **Notifications and reminders**: No automatic report delivery, expense reminders, or approval notifications beyond the in-system pending view.
- **Financial period locking**: Not defined by FIN-01 through FIN-04 and not introduced here.
- **Partial reversals**: Partial reversal and direct amount adjustment are not supported. Corrections reverse the whole transaction and, when the money movement still occurred, record a linked replacement.
- **Report email delivery**: Exports are downloaded by authorized users; they are not automatically emailed or shared externally by this feature.
- **Event cost management**: EVT-02 remains owned by School Events. Event spending may be recorded as an expense category, but event budgets and parent contributions are out of scope.
- **Data migration and historical import**: Importing legacy finance data is not part of this feature.

## Traceability

| Requirement ID | Source | Coverage |
|----------------|--------|----------|
| FIN-01 | Money recording | FR-001 through FR-015; manual money-in and money-out recording, categories, approval, immutability, reversal, duplicate prevention, currency, dates, and payment methods. |
| FIN-02 | Export finance reports in PDF and Excel | FR-027 through FR-038; report set, filters, PDF and Excel exports, export permissions, privacy, failure handling, and export audit. |
| FIN-03 | Track fees of students and staff | FR-016 through FR-026; source-linked fee and payroll ingestion, exactly-once tracking, read-only ownership, student and staff reports, reconciliation, and money-in versus money-out summaries. |
| FIN-04 | All expenses like AC and rent | FR-002, FR-003, FR-004, FR-008, FR-027, FR-031, FR-032; expense categories, expense recording, expense correction, and expense reporting and export. |
| Cross-cutting | FIN-01 through FIN-04 integrity and governance | FR-039 through FR-048; audit, server-side authorization, Auditor limits, privacy, retention, localization, and accessibility. |

### Requirement-to-Actor Mapping

| Actor | Primary FIN requirements |
|-------|--------------------------|
| Principal / School Owner | FIN-01, FIN-02, FIN-03, FIN-04, with explicit grants and two-person limits |
| Finance Admin | FIN-01, FIN-02, FIN-04 for categories and thresholds |
| Accountant / Cashier | FIN-01, FIN-02, FIN-03, FIN-04 for recording, viewing, and exporting where granted |
| Finance Approver | FIN-01, FIN-02 for approval, rejection, reversal, and export where granted |
| Auditor | FIN-01 through FIN-04 read-only review and audit history |
| Source module system actor | FIN-03 source-linked fee and staff-related money |
| Teacher / Student / Parent | No Finance access; own fee or salary visibility remains in the owning module |
