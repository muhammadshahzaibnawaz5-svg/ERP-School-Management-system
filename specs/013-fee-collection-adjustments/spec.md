# Feature Specification: Fee Collection and Adjustments

**Feature Branch**: `013-fee-collection-adjustments`

**Created**: 2026-12-05

**Status**: Draft

**Input**: User description: "Create the Fee Collection and Adjustments feature using only FEE-05 through FEE-08 from Requirements.md. Cover student fee dues, discounts, adjustments such as scholarships, complete fee history, and payable receipts. Define authorized collection and adjustment workflows, approval requirements needing clarification, payment and balance behavior only as necessary, receipt outcomes, audit history, correction or reversal behavior, duplicate prevention, edge cases, assumptions, dependencies on billing, exclusions, traceability, and measurable success criteria. Do not add unsupported payment methods or gateways."

## Clarifications

### Session 2026-12-05

- Q: Which manual payment methods should the system support for fee collection? (FR-021, FR-030) → A: Cash, manually recorded bank transfer, and manually recorded cheque. A reference is required for bank transfer and cheque. No online gateway, card processing, mobile-wallet processing, or gateway callback is added.
- Q: What approval rule should apply to discounts, concessions, scholarships, waivers, and adjustments? (FR-009) → A: Every adjustment requires approval by an authorized Finance Approver, Principal, or School Owner other than the requester. No adjustment amount may be applied without approval, and the approver's configured financial approval limit still applies.
- Q: What should happen when a recorded payment exceeds the outstanding balance? (FR-025) → A: Reject the excess. No student credit balance and no refund are created; the cashier must enter an amount within the outstanding balance.
- Q: What should a "payable receipt" represent in this feature? (FEE-08) → A: A proof of payment received, issued only after a payment is posted. Payable bills and challans remain owned by FEE-04 and are not duplicated as receipts.
- Q: When more than one approved adjustment applies to the same outstanding dues, in what order should they be applied? (FEE-06) → A: Apply all approved percentage adjustments first, then subtract fixed adjustments. The combined total must never exceed the outstanding amount.
- Q: What level of fee-history detail should students and parents see for their own records? (FR-018, FEE-07) → A: A parent-friendly statement showing charges, approved adjustments, payments, receipts, running balance, and statuses. Internal approval notes, approver identities, rejected or cancelled requests, and audit-only detail remain staff-only. Authorized staff see the full history.
- Q: Should a posted payment or approved adjustment be reversible at any time, or only within a defined period? (FR-028, FR-013) → A: Reversal is allowed at any time, including after the academic session ends, with a mandatory reason and the required approval. No financial period lock or reversal time limit is introduced.
- Q: For manually recorded bank transfers and cheques, when should the payment reduce the outstanding balance and produce a receipt? (FR-021, FR-022) → A: Immediately when recorded with the required reference. A bounced cheque or failed transfer is corrected by reversing the payment and voiding the receipt; no pending-clearance state is introduced.

## User Scenarios & Testing

### User Story 1 - Record a fee payment and issue a payable receipt (Priority: P1)

An Accountant/Cashier opens a student's outstanding fee dues, selects the charges being settled, records the amount received using a supported payment method, and the system updates the balance and issues exactly one payable receipt. The receipt is the parent's or student's proof of payment.

**Why this priority**: Collection and receipting turn billed dues into settled obligations. Without this, the fee process stops at the challan and the school has no trusted record of money received.

**Independent Test**: Create issued challans with known dues for a student, record full and partial payments, and verify that the outstanding balance changes correctly, exactly one receipt is issued per payment, each receipt number is unique and never reused, and reprinting a receipt does not create another receipt or change the balance.

**Acceptance Scenarios**:

1. **Given** a student has an issued, non-voided challan with an outstanding balance of 10,000 and no payments, **When** the cashier records a full cash payment of 10,000 allocated to that challan, **Then** the outstanding balance becomes 0, the dues item is marked settled, and one receipt is issued showing the student, amount, payment method, date/time, collector, allocation, remaining balance, and school details.
2. **Given** the same student has an outstanding balance of 10,000, **When** the cashier records a partial payment of 4,000, **Then** the outstanding balance becomes 6,000, the dues item is marked partially settled, and the receipt shows the amount paid and the remaining balance.
3. **Given** a payment has already been recorded and a receipt issued, **When** the cashier reprints the receipt, **Then** the same receipt number and content are shown, no additional receipt is created, and no balance changes.
4. **Given** a challan has been voided, **When** the cashier attempts to record a payment against it, **Then** the system rejects the collection with a clear non-sensitive error and no receipt is issued.
5. **Given** two cashiers submit the same payment for the same student at the same time, **When** both submissions are processed, **Then** only one payment is posted, only one receipt is issued, and the second attempt receives a clear duplicate or conflict result.
6. **Given** a student has an outstanding balance of 10,000, **When** the cashier attempts to record a payment of 10,500, **Then** the system rejects the excess, posts nothing, issues no receipt, and explains that the amount cannot exceed the outstanding balance.
7. **Given** a bank transfer or cheque payment is recorded with its required reference, **When** the payment is submitted, **Then** the balance is reduced and one receipt is issued immediately, with no pending-clearance state; if the cheque later bounces, the payment is reversed, the receipt is marked void, and the balance is restored.

---

### User Story 2 - Request, approve, and apply a discount or adjustment (Priority: P1)

A Finance Admin or Fee Administrator requests a discount, concession, scholarship, waiver, or correction against a student's outstanding dues. The request includes a reason and supporting reference. An authorized approver reviews the request and approves or rejects it. Only approved adjustments reduce the amount payable; pending or rejected requests never change the balance.

**Why this priority**: Discounts and scholarships directly change what a family owes and are a material financial control. They must be authorized, reasoned, and traceable.

**Independent Test**: Request an adjustment, verify that the balance is unchanged while it is pending, approve it and verify the balance reduction, reject another request and verify no change, and verify that the requester cannot approve their own request.

**Acceptance Scenarios**:

1. **Given** a student owes 10,000 and a 2,000 scholarship request is pending, **When** the dues and history are viewed, **Then** the outstanding balance remains 10,000 and the history shows the pending request without applying it.
2. **Given** the same pending request, **When** an authorized approver approves it with a decision note, **Then** the outstanding balance becomes 8,000 and the history shows the request, approval, actor, time, and resulting balance.
3. **Given** a fixed adjustment equal to the full outstanding balance, **When** it is approved, **Then** the outstanding balance becomes 0, the dues item is marked settled by adjustment, and no payment receipt is created.
4. **Given** an adjustment request that is greater than the outstanding balance, **When** it is submitted or approved, **Then** the system blocks it and explains that the adjustment cannot exceed the amount still owed.
5. **Given** a user requested an adjustment, **When** the same user attempts to approve it, **Then** self-approval is blocked.
6. **Given** an approved adjustment, **When** a user attempts to edit or delete it, **Then** the system blocks the change; a correction must use a reversal and a new adjustment, with both entries preserved.

---

### User Story 3 - View a student's complete fee history (Priority: P2)

An authorized staff member views a student's full chronological fee history: charges from issued challans, adjustment requests and decisions, payments, receipts, reversals, and the running balance. A student or parent views a parent-friendly fee statement for their own verified record showing charges, approved adjustments, payments, receipts, running balance, and statuses without internal notes or approver identities.

**Why this priority**: Complete history is required for parent trust, dispute resolution, audit, and reconciliation. It depends on collection and adjustment events already being recorded.

**Independent Test**: Perform charges, an approved adjustment, a partial payment, and a reversal; verify that every event appears once in chronological order with actor, time, reason, outcome, linked documents, and a running balance that reconciles to the current balance.

**Acceptance Scenarios**:

1. **Given** a student has charges, an approved adjustment, a partial payment, and a reversed payment, **When** the fee history is viewed, **Then** every event appears in chronological order with its actor, timestamp, reason or decision note, outcome, and linked document references.
2. **Given** a receipt was voided through a reversal, **When** the history is viewed, **Then** both the original receipt and the reversal are visible, the original is clearly marked void, and neither is deleted.
3. **Given** an opening balance and a set of history events, **When** the statement is reconciled, **Then** the closing balance equals the opening balance plus charges minus approved adjustments minus successful payments plus reversals, with no unexplained difference.
4. **Given** a student or parent views their own fee statement, **When** the statement is shown, **Then** they see charges, approved adjustments, payments, receipts, running balance, and statuses, but no internal approval notes, approver identities, rejected or cancelled requests, or audit-only detail.
5. **Given** a student or parent is authorized to view only their own records, **When** they request another student's fee history, **Then** access is denied.
6. **Given** an authorized staff user filters history by date range, event type, or academic session, **When** the filter is applied, **Then** only matching events are shown and the closing balance remains consistent with the unfiltered ledger.

---

### User Story 4 - Reverse an incorrect payment or adjustment (Priority: P2)

When a payment or adjustment was recorded incorrectly, an authorized user reverses it at any time with a mandatory reason and any required approval. The system restores the affected balance, marks the linked receipt or adjustment as reversed/void, keeps the original and the reversal visible forever, and allows a corrected entry to be recorded as a new transaction.

**Why this priority**: Financial records must be correctable without rewriting history. Silent edits or deletions would remove the evidence needed for reconciliation and dispute resolution.

**Independent Test**: Reverse a posted payment and an approved adjustment, verify that balances are restored, linked receipts/adjustments are marked void or reversed, both entries remain visible, and a corrected entry creates a new record with a new receipt number.

**Acceptance Scenarios**:

1. **Given** a payment is posted and its receipt is issued, **When** an authorized user reverses the payment with a reason, **Then** the receipt is marked void, the outstanding balance is restored, and the history shows the original payment, the receipt, the voided receipt state, and the reversal link.
2. **Given** a payment has been reversed, **When** the cashier records the corrected payment, **Then** a new receipt is issued with a new unique number, and the old receipt remains visible and marked void.
3. **Given** an approved adjustment has affected dues, **When** it is reversed with a reason, **Then** the outstanding balance is restored, the adjustment is marked reversed, and a new correction can be requested separately.
4. **Given** a reversal request has no reason or lacks the required approval, **When** it is submitted, **Then** the system rejects it and changes nothing.
5. **Given** a voided receipt is reprinted, **When** it is shown, **Then** it is clearly marked void and cannot be presented as proof of a successful current payment.
6. **Given** a payment or adjustment from a previous academic session, **When** an authorized user reverses it with a mandatory reason and the required approval, **Then** the balance is restored, the original and reversal remain visible, and no session or period lock blocks the correction.

---

### User Story 5 - Review and filter student dues across classes (Priority: P3)

An Accountant, Finance Admin, or authorized school leader views and filters student dues by class, academic session, due date range, and settlement status to understand who owes money and how much. This supports follow-up that is owned by the fee reminder feature, not by this feature.

**Why this priority**: Operational visibility is valuable but secondary to recording collections and adjustments correctly.

**Independent Test**: Create dues for several students and classes, apply payments and adjustments, and verify that filters return the correct students, balances, and totals, including overdue and partially settled items.

**Acceptance Scenarios**:

1. **Given** dues exist across several classes and sessions, **When** an authorized user filters by class, session, and overdue status, **Then** only matching dues are shown with correct outstanding totals.
2. **Given** a challan is voided, **When** dues are listed, **Then** the voided challan is excluded from outstanding totals.
3. **Given** an adjustment or payment was just posted, **When** the dues list is refreshed, **Then** the affected balance and totals reflect the new state.
4. **Given** a user lacks permission to view school-wide dues, **When** they request the list, **Then** access is denied.

---

### Edge Cases

- **Payment on a voided challan**: The system rejects the collection, explains that the document is void, and issues no receipt.
- **Challan voided after a payment was recorded**: The billing module must not void a challan that has posted payments. This feature exposes the payment state needed to block that action; if a void is attempted, no payment or balance data may be lost.
- **Duplicate payment submission**: A repeated submission for the same student, amount, method, and request reference is treated as the same payment. The system returns the existing receipt or a duplicate conflict and does not post twice.
- **Concurrent payments by two cashiers**: Balance locks or equivalent controls prevent both payments from consuming the same outstanding amount; the second request either succeeds against the remaining balance or is rejected with a clear conflict.
- **Adjustment greater than the outstanding balance**: The adjustment is rejected. An adjustment may never create a negative balance.
- **Percentage adjustment rounding**: Percentage adjustments are calculated with two-decimal currency rounding by the system; the requester cannot supply a rounded override that exceeds the calculated amount.
- **Multiple adjustments on the same dues**: Approved adjustments are applied percentage first, then fixed, and the combined total cannot exceed the outstanding amount. Reversing one adjustment does not silently alter another.
- **Fully adjusted dues**: When approved adjustments settle a dues item completely, the item is shown as settled by adjustment, no payment receipt is created, and history explains the settlement.
- **Partial payment followed by adjustment**: The adjustment applies only to the remaining outstanding amount, never to the already paid portion.
- **Payment exceeding the outstanding balance**: The payment is rejected in full; the system creates no credit balance and no negative balance.
- **Backdated or late-entered payment**: The payment and receipt record the actual receipt date/time and the collector; the system does not rewrite earlier challans or history.
- **Receipt reprint after reversal**: The reprint is visibly marked void and cannot be confused with a valid receipt.
- **Bounced cheque or failed transfer**: The original payment and receipt are reversed and marked void, the balance is restored, and a new payment may be recorded. No pending-clearance state is introduced.
- **Reversal of a reversal**: A reversal is terminal. A further correction requires a new transaction, not a reversal of the reversal.
- **Reversal after session end or long delay**: Reversal remains available with a mandatory reason and the required approval; the original entry is never deleted, and no financial period lock is introduced by this feature.
- **Adjustment requested on a voided challan**: The request is rejected because there is no collectible obligation.
- **Student transfers class or withdraws**: Existing dues, adjustments, payments, receipts, and history remain attached to the original student and session. No new dues are created by this feature, and the outstanding balance is not erased.
- **Pending adjustment when a payment is recorded**: The pending adjustment does not reduce the amount due, so the payment is validated against the current approved balance.
- **Approval and payment at the same time**: The system processes them as one all-or-nothing action and never allows both to consume the same outstanding amount.
- **Unsupported payment method**: The method is rejected with a clear error; no payment or receipt is recorded.
- **Zero or negative amount**: The system rejects zero, negative, malformed, or over-precision amounts.
- **Printer or network failure after posting**: The payment and receipt record exist; staff can reprint the same receipt without creating a new one.
- **Duplicate adjustment request**: An identical pending or approved adjustment for the same student, obligation, type, period, and value is not duplicated; the system returns the existing request or a clear conflict.
- **Currency mismatch**: Only the school's configured currency is accepted; multi-currency collection is rejected.

## Requirements

### Authorized Actors & Permissions

- **Accountant / Cashier**: May view student dues and fee history, record payments, issue receipts, reprint receipts, and request payment reversals. May not approve adjustments, approve reversals, or change billing records unless separately granted the approver authority.
- **Finance Admin / Fee Administrator**: May view dues and history, request discounts, concessions, scholarships, waivers, and adjustments, and view adjustment decisions. May record payments only if also assigned the Accountant/Cashier role. May not approve their own adjustment or reversal requests.
- **Finance Approver / Principal / School Owner**: May approve or reject adjustment requests and reversal requests within their authorized approval limit; may view dues, history, receipts, and audit evidence. Must not approve a request they created.
- **School Administrator / Authorized Viewer**: May view dues, history, and receipts only where the role explicitly permits; no collection, adjustment, approval, reversal, or correction actions.
- **Student / Parent / Guardian**: May view only their own or their verified child's parent-friendly fee statement and receipts where explicitly permitted. They must not see internal approval notes, approver identities, rejected or cancelled requests, or audit-only detail. No collection, adjustment, approval, reversal, or correction actions.
- **Read-only reviewer (for example, an auditor)**: May view fee history and audit evidence only where a role configured in Roles & Permissions explicitly grants read-only access; no operational actions.
- All access and actions MUST be enforced at the authoritative server boundary using the roles and permissions defined through the Roles & Permissions module. Hiding a control in the interface is not an authorization control.

### Approval Requirements

- An adjustment request MUST remain pending until an authorized approver records an approval or rejection decision.
- Pending, rejected, cancelled, and reversed adjustments MUST NOT reduce the amount payable.
- The requester MUST NOT approve their own adjustment or reversal request, regardless of role.
- Every approval or rejection MUST record the approver, decision, timestamp, decision note or reason, and the resulting balance effect.
- Every discount or adjustment requires approval by an authorized Finance Approver, Principal, or School Owner other than the requester. No adjustment amount may be applied without approval; the approval threshold is zero.
- Approval authority is limited by the approver's configured financial approval limit. An approver must not approve an amount above their limit; an amount above the limit must be decided by a higher-limit approver or the School Owner.
- Payment reversal requests MUST require a reason and approval by an authorized Finance Approver or another role with explicit reversal authority. A cashier may request a reversal but may not approve their own request.
- A repeated approval decision for the same request MUST be safe to retry and MUST NOT apply the adjustment twice.

### Collection and Balance Rules

- Student fee dues MUST be derived from issued, non-voided challans, less approved adjustments and successful payments, plus successful reversals. Dues are not a separately editable balance.
- A dues item MUST show the student, class, academic session, challan reference, fee type or charge description, original amount, approved adjustment amount, paid amount, outstanding amount, due date, and settlement status.
- Settlement status MUST distinguish at least unpaid, partially settled, settled by payment, settled by adjustment, overdue, and voided. A voided challan MUST NOT appear as collectible.
- Partial payments MUST be supported. A student may have multiple payments and receipts against the same dues item.
- A payment MUST be allocated to one or more explicitly selected outstanding dues items. If no allocation is selected, the system MUST apply the payment to the oldest due item first.
- A payment MUST NOT be allocated to a voided challan, to an amount already settled, or beyond the outstanding amount of the selected dues. A payment that exceeds the outstanding balance MUST be rejected in full; no student credit balance and no refund are created.
- All balances and allocations MUST be calculated by the system from recorded transactions. Client-supplied balances, paid amounts, or adjustment effects MUST NOT be trusted.
- When multiple approved adjustments target the same outstanding dues, the system MUST apply percentage adjustments first and fixed adjustments second. The combined adjustment total MUST NOT exceed the outstanding amount at the time of application.
- Monetary amounts MUST use the school's configured currency, currently Pakistani Rupees (PKR), with two-decimal precision. Rounding MUST be performed consistently by the system.
- The supported payment methods are cash, manually recorded bank transfer, and manually recorded cheque. Bank transfer and cheque require a payment reference. No online gateway, card processing, mobile-wallet processing, or gateway callback is included.
- Bank transfer and cheque payments MUST be posted immediately when recorded with the required reference and MUST NOT wait for a separate clearance state. If a cheque bounces or a transfer fails later, the payment MUST be reversed and the receipt voided; no pending-clearance status is introduced.
- This feature MUST NOT process online card payments, mobile-wallet payments, or payment-gateway callbacks. Any such method requires a separate approved requirement and is out of scope here.
- A payment MUST result in exactly one receipt. A receipt MUST NOT exist without a posted payment, and a posted payment MUST NOT exist without a receipt.

### Receipt and Receipt-Outcome Rules

- Every successful payment MUST produce one printable payable receipt with a unique, never-reused receipt number. A payable receipt is proof that a payment was received; it is not a bill, invoice, or challan, and it does not replace the billing document owned by FEE-04. The default identity format is `RCP-<AcademicYear>-<Sequential>` (for example, `RCP-2026-000123`), consistent with the school's challan numbering pattern and configurable through the approved numbering settings.
- A receipt MUST show at least: receipt number, issue date/time, student name and identifier, class, academic session, amount received, payment method, payment reference where applicable, collector, the dues or challans settled, total paid, remaining outstanding balance, and school details.
- A receipt MUST be immutable once issued. Reprinting MUST return the same receipt and MUST NOT create a new receipt or change any balance.
- A receipt whose payment has been reversed MUST remain visible and MUST be clearly marked void, with the reversal reason and link to the reversing entry.
- A receipt MUST be printable and reprintable. Download, message-sharing, and reminder delivery are separate concerns and are not added by this feature.
- A receipt for a bank transfer or cheque MUST be issued when the payment is posted. If the instrument later fails or is returned, the receipt MUST be voided through the reversal process; no pending-clearance receipt state is introduced.
- A failed payment posting MUST NOT issue a receipt. A failed receipt issue MUST NOT leave a posted payment without traceable resolution; the operation MUST be all-or-nothing or recoverable.

### Correction and Reversal Rules

- Posted payments, issued receipts, approved adjustments, and their linked history MUST NOT be edited or deleted by ordinary users.
- Corrections MUST be performed through an authorized reversal with a mandatory reason, followed by a new corrected entry where needed.
- Reversing a payment MUST restore the outstanding balance to what it would have been without that payment, void the linked receipt, and preserve the original payment, receipt, reversal, reason, actor, and timestamp.
- Reversing an approved adjustment MUST restore the outstanding balance to what it would have been without that adjustment and preserve the original request, decision, reversal, reason, actor, and timestamp.
- A reversal MUST be terminal. A subsequent correction is a new payment or new adjustment request, not an edit or a reversal of the reversal.
- Reversals MUST be allowed at any time, including after the original academic session has ended, when the mandatory reason and required approval are present. This feature MUST NOT introduce a financial period lock or a reversal time limit.
- A bounced cheque or failed bank transfer MUST be corrected by reversing the original payment and voiding its receipt. The feature MUST NOT introduce a pending-clearance or bank-reconciliation workflow.
- A challan that has posted payments MUST NOT be voided by the billing module. This feature MUST expose the payment state needed to enforce that rule and MUST reject any collection action that would conflict with a voided challan.
- Refund execution, student credit balances, and credit-note accounting are out of scope; overpayments are rejected rather than refunded or held as credit.

### Duplicate Prevention

- The system MUST prevent duplicate payment posting for the same student, amount, payment method, payment reference where present, and request identity. A repeated submission MUST return the existing result or a clear duplicate conflict and MUST NOT create a second payment or receipt.
- The system MUST enforce one receipt per posted payment and a unique, never-reused receipt number across issued and voided receipts.
- The system MUST prevent duplicate adjustment application for the same student, obligation, adjustment type, period, and value while a request is pending or approved. A repeated identical request MUST return the existing request or a clear conflict.
- Repeated approval or rejection of the same decision MUST be safe to retry and MUST NOT apply the financial effect twice.
- Duplicate prevention MUST hold under concurrent submissions and concurrent cashiers. The system MUST use all-or-nothing posting, locking, uniqueness rules, or equivalent controls so that no two transactions can consume the same outstanding amount.
- A duplicate or rejected request MUST leave no partial payment, partial allocation, partial receipt, or partial adjustment behind.

### Functional Requirements

- **FR-001**: System MUST derive and display each student's outstanding fee dues from issued, non-voided challans, approved adjustments, successful payments, and successful reversals; dues MUST NOT be directly editable.
- **FR-002**: System MUST show for each dues item the student, class, academic session, challan reference, fee type or charge description, original amount, approved adjustment, paid amount, outstanding amount, due date, and settlement status.
- **FR-003**: System MUST support searching and filtering dues by student, class, academic session, due date range, settlement status, and overdue status, and MUST provide a per-student dues statement.
- **FR-004**: System MUST update dues immediately and consistently after an approved adjustment, posted payment, or reversal, and MUST prevent stale or negative balances under concurrent actions.
- **FR-005**: System MUST exclude voided challans from dues and MUST reject payments and adjustments against voided or otherwise non-collectible obligations.
- **FR-006**: System MUST preserve existing dues and history for transferred, withdrawn, or archived students; this feature MUST NOT create new charges or erase outstanding obligations.
- **FR-007**: System MUST allow authorized Finance Admin or Fee Administrator users to request a discount, concession, scholarship, waiver, or correction against a specific student's outstanding dues, with the student, target dues or charge items, adjustment type, fixed or percentage value, reason, effective period, and optional supporting reference.
- **FR-008**: System MUST keep adjustment requests pending until decided and MUST NOT allow pending, rejected, cancelled, or reversed adjustments to reduce the amount payable.
- **FR-009**: System MUST require approval by an authorized Finance Approver, Principal, or School Owner other than the requester before any adjustment affects dues. No adjustment amount may be applied without approval, and the approver's configured financial approval limit MUST be respected; an amount above an approver's limit MUST go to a higher-limit approver or the School Owner.
- **FR-010**: System MUST prevent an adjustment from exceeding the outstanding amount of its target dues and MUST never allow an adjustment to create a negative balance.
- **FR-011**: System MUST apply percentage adjustments using system-calculated two-decimal rounding and MUST apply fixed adjustments only up to the target outstanding amount. When multiple approved adjustments target the same dues, the system MUST apply percentage adjustments first, then fixed adjustments, with the combined total never exceeding the outstanding amount.
- **FR-012**: System MUST record the scope and effective period of a scholarship, concession, or waiver so that its application to a billing period is explicit; recurring application to later periods MUST require a separate authorized request and MUST NOT happen silently.
- **FR-013**: System MUST make approved adjustments immutable and correctable only by an authorized reversal with a mandatory reason and a new adjustment where needed; reversal MUST be allowed at any time, including after the academic session ends, subject to the required approval, and the original request, decision, reversal, and replacement MUST remain visible.
- **FR-014**: System MUST keep adjustments separate from fee configuration and challan issuance; an adjustment reduces the amount payable for the targeted dues and MUST NOT rewrite the original challan, fee type, class assignment, or student fee record.
- **FR-015**: System MUST provide a complete chronological fee history for each student covering charges, adjustment requests and decisions, payments, receipts, reversals, corrections, and running balance.
- **FR-016**: System MUST make fee history append-only; voided, rejected, cancelled, and reversed entries MUST remain visible with their status, reason, actor, timestamp, and links to the original and replacement entries.
- **FR-017**: System MUST ensure that fee history reconciles to the current dues: opening balance plus charges minus approved adjustments minus successful payments plus successful reversals equals the closing balance, with no unexplained difference.
- **FR-018**: System MUST restrict fee history to authorized staff and to a student or parent's own verified records. Authorized staff see the full history; students and parents see a parent-friendly statement that excludes internal approval notes, approver identities, rejected or cancelled requests, and audit-only detail. Access to other students' records MUST be denied.
- **FR-019**: System MUST support filtering fee history by date range, academic session, event type, and status, and MUST preserve balance consistency when a filter is applied.
- **FR-020**: System MUST retain fee history and linked receipts for the approved retention period, which is assumed to be at least ten years unless school policy requires longer.
- **FR-021**: System MUST allow only authorized Accountant/Cashier users to record and immediately post a payment against selected outstanding dues, capturing the student, amount, supported payment method (cash, manually recorded bank transfer, or manually recorded cheque), payment reference where applicable (required for bank transfer and cheque), payment date/time, collector, allocation, and a request identity for duplicate prevention. Bank transfer and cheque MUST post immediately with their reference and MUST NOT require a separate clearance state.
- **FR-022**: System MUST issue exactly one payable receipt for each successfully posted payment, with a unique, never-reused receipt number in the configured format.
- **FR-023**: System MUST include on each receipt the receipt number, issue date/time, student details, class, academic session, amount, payment method and reference, collector, allocations, total paid, remaining balance, and school details.
- **FR-024**: System MUST make issued receipts immutable, MUST return the same receipt on reprint, and MUST NOT create a new receipt or change a balance on reprint.
- **FR-025**: System MUST support full and partial payments, MUST allocate payments to selected outstanding dues or oldest due first when no allocation is chosen, and MUST reject any payment that exceeds the outstanding balance; no student credit balance and no refund are created.
- **FR-026**: System MUST post a payment and issue its receipt as one all-or-nothing action; a failure MUST leave neither a receipt without a payment nor a posted payment without a traceable resolution.
- **FR-027**: System MUST prevent duplicate payment posting under repeated submissions and concurrent cashiers and MUST return the existing receipt or a clear conflict without posting twice.
- **FR-028**: System MUST allow only an authorized user with reversal authority, after any required approval, to reverse a posted payment at any time, including after the academic session ends, with a mandatory reason, void the linked receipt, restore the affected outstanding balance, and preserve the original and reversal entries with full linkage.
- **FR-029**: System MUST mark a voided receipt clearly on screen and on reprint and MUST NOT allow it to be presented as a current valid receipt.
- **FR-030**: System MUST restrict collection to cash, manually recorded bank transfer, and manually recorded cheque, and MUST reject unsupported methods, online card processing, mobile-wallet processing, and gateway callbacks.
- **FR-031**: System MUST create an append-only audit event for every sensitive action, including adjustment request, approval, rejection, cancellation, reversal, payment posting, receipt issue, receipt void, and correction, recording the actor, role context, timestamp, action, affected student and documents, amount, before/after balance, reason or decision note, approval reference, outcome, and correlation reference.
- **FR-032**: System MUST enforce all Authorized Actors & Permissions rules server-side for every view, create, approve, reject, post, reprint, reverse, and correct action; client-supplied roles, amounts, balances, and approval claims MUST NOT be trusted.
- **FR-033**: System MUST validate all input at the authoritative server boundary for required fields, amount range and precision, currency, date validity, referential integrity, allowed state transitions, approval authority, and duplicate rules, and MUST leave no partial state on rejection.
- **FR-034**: System MUST restrict access to audit and history evidence to authorized users and MUST audit access to sensitive audit records where supported.
- **FR-035**: System MUST make every state-changing request safe to repeat using the same request identity so that repeated submission, retry, or network recovery cannot duplicate a payment, receipt, adjustment, approval, or reversal.
- **FR-036**: System MUST record and expose the reason for every cancellation, rejection, void, or reversal of a receipt, payment, or adjustment, including the actor, date, amount, and linked original entry.

### Cross-Cutting Acceptance Scenarios

1. **Audit completeness**: **Given** any adjustment request, approval, rejection, payment, receipt issue, receipt void, reversal, or correction, **When** the sensitive action completes, **Then** an append-only audit event exists with actor, role context, action, timestamp, affected student and documents, amount, before/after balance, reason or decision note, approval reference, outcome, and correlation reference, and the event cannot be edited or deleted by ordinary users.
2. **Deny-by-default authorization**: **Given** a user lacks the required role, scope, or approval limit, **When** they attempt to view or change dues, history, adjustments, payments, receipts, approvals, or reversals, **Then** the action is denied server-side, no protected data is revealed, and any client-supplied role, amount, balance, or approval claim is ignored.
3. **Validation with no partial state**: **Given** an invalid amount, unsupported method, missing reference, invalid date, wrong currency, voided obligation, unauthorized approval, or disallowed state transition, **When** the request is submitted, **Then** the system rejects it with a clear non-sensitive error and leaves no partial payment, allocation, receipt, adjustment, or balance change.
4. **Duplicate safety**: **Given** the same request identity is submitted again or two cashiers post the same payment concurrently, **When** the requests are processed, **Then** the financial effect is applied at most once, the same receipt or a clear conflict is returned, and no second payment or receipt is created.
5. **History access and retention**: **Given** an authorized staff member, student, or parent requests fee history or receipts, **When** the request is within their permitted scope and retention period, **Then** the record is shown at the permitted detail level (full for staff, parent-friendly summary for students and parents); **When** the request is outside their scope or beyond retention, **Then** access is denied or unavailable without exposing another student's data.

### Key Entities

- **Student Fee Due**: The derived collectible obligation for a student and academic session, built from issued challans, approved adjustments, posted payments, and reversals. Key attributes: student, class, session, source challan and charge, original amount, approved adjustment, paid amount, outstanding amount, due date, settlement status, overdue state.
- **Fee Adjustment Request**: A request to reduce an amount payable through a discount, concession, scholarship, waiver, or correction. Key attributes: student, target dues or charge items, adjustment type, fixed or percentage value, reason, effective period, supporting reference, status (pending, approved, rejected, cancelled, reversed), requester, approver, decision note, timestamps, reversal and replacement links.
- **Approval Decision**: The recorded approval or rejection of an adjustment or reversal. Key attributes: request reference, decision, approver, decision note, timestamp, approval limit context, resulting balance effect.
- **Payment**: A posted amount received from or on behalf of a student. Key attributes: student, amount, supported payment method, payment reference, received date/time, collector, allocation to dues, status (posted, reversed), request identity, reversal link.
- **Payable Receipt**: The immutable proof issued for a posted payment, not a bill or challan. Key attributes: unique receipt number, payment reference, student, amount, method, issue date/time, collector, allocation summary, remaining balance, status (issued, void), void reason, reversal link, reprint reference.
- **Fee History Event**: A chronological, append-only event in a student's fee statement. Key attributes: event type, student, session, source document, amount, before/after balance, actor, timestamp, reason or decision note, outcome, visibility level (staff-only or parent-visible), linked original or replacement entry.
- **Fee Collection Audit Event**: The append-only security and accountability record for sensitive fee actions. Key attributes: actor, role context, action, affected entities, amount, before/after balance, reason, approval reference, outcome, correlation reference, timestamp.

## Success Criteria

### Measurable Outcomes

- **SC-001**: An authorized cashier can locate a student's dues, record a full or partial payment, and issue the receipt in under 60 seconds for a routine case.
- **SC-002**: 100% of successfully posted payments produce exactly one receipt with a unique number; zero duplicate receipts are created for the same payment.
- **SC-003**: For every audited student statement, the closing balance reconciles exactly to opening balance plus charges minus approved adjustments minus successful payments plus reversals, with zero unexplained differences.
- **SC-004**: 100% of pending or rejected adjustment requests have zero effect on dues, and 100% of approved adjustments are reflected in dues and history immediately after approval.
- **SC-005**: 100% of adjustment decisions, payments, receipt issues, voids, reversals, and corrections have a complete audit event with actor, timestamp, amount, reason or decision note, and outcome.
- **SC-006**: A past receipt can be found and reprinted in under 15 seconds, and reprinting creates zero additional receipts and zero balance changes.
- **SC-007**: Zero payments are accepted against voided challans, zero payments exceed the outstanding balance, and zero adjustments create a negative balance.
- **SC-008**: A student's complete fee history containing at least 500 events across multiple sessions loads in under 5 seconds for an authorized user.
- **SC-009**: At least 95% of routine collection and adjustment tasks are completed by authorized staff without support escalation.
- **SC-010**: Monthly reconciliation shows zero unresolved payment, adjustment, or receipt differences after the correction and reversal process is followed.
- **SC-011**: The feature supports at least 5,000 students, 100 classes, 10 academic sessions, and 50,000 receipts without degradation of dues lookup or receipt retrieval.
- **SC-012**: All critical collection, adjustment, history, and receipt screens are keyboard operable, expose programmatic labels and errors, preserve visible focus, and avoid requiring horizontal page scrolling at the supported viewport sizes.
- **SC-013**: For every dues item with multiple approved adjustments, the applied total matches the percentage-first-then-fixed rule with zero unexplained rounding differences and never exceeds the outstanding amount.
- **SC-014**: 100% of student and parent fee statements exclude internal approval notes, approver identities, rejected or cancelled requests, and audit-only detail while showing charges, approved adjustments, payments, receipts, running balance, and statuses.
- **SC-015**: 100% of reversals, including reversals of entries from prior sessions, require a mandatory reason and the required approval, restore the correct balance, and leave the original entry and reversal visible with zero deletions or silent edits.
- **SC-016**: 100% of bank transfer and cheque payments post immediately with a reference, and 100% of bounced cheques or failed transfers are corrected only by reversal and receipt void, with zero pending-clearance states.

## Assumptions

- **Billing dependency**: The Fee Configuration and Billing feature (FEE-01 through FEE-04) is available and provides issued, non-voided challans with unique numbers, student and class identity, academic session, fee lines, totals, due dates, and status. This feature consumes that billing data and does not issue or edit challans.
- **Billing void protection**: The billing module must not void a challan that has posted payments. This feature exposes the payment state needed to enforce that protection.
- **Student and academic data**: Student identity, enrollment, class, transfer, and withdrawal data come from the Admission and Student modules; academic sessions and classes come from the Academics module.
- **Roles and permissions**: Authorized actors and approval limits come from the Roles & Permissions module. This feature does not invent new product roles or privileges.
- **School details**: School name, address, and logo for receipts come from Settings.
- **Scope boundary**: "Collection" here means recording payments against billed student dues and issuing receipts. It does not include general finance money recording, expense tracking, accounting entries, or financial reporting, which belong to the Finance module.
- **Receipt meaning**: A payable receipt is proof of payment received. It is not a payable bill or challan; billing documents remain owned by FEE-04.
- **History visibility**: Authorized staff see the full fee history. Students and parents see a parent-friendly statement limited to charges, approved adjustments, payments, receipts, running balance, and statuses; internal notes, approver identities, rejected or cancelled requests, and audit-only detail remain staff-only.
- **Payment methods**: Cash, manually recorded bank transfer, and manually recorded cheque are supported. Bank transfer and cheque require a reference. No online gateway, card processing, mobile-wallet processing, or gateway callback is included.
- **Cheque and transfer posting**: Bank transfer and cheque payments are posted immediately with their reference and cannot be held in a pending-clearance state. A bounced cheque or failed transfer is handled by reversal and receipt void.
- **Overpayment default**: Payments that exceed the outstanding balance are rejected; no student credit balance and no refund are created.
- **Reversal timing**: Posted payments and approved adjustments may be reversed at any time, including after the academic session ends, with a mandatory reason and required approval. No financial period lock or reversal time limit is added by this feature.
- **Adjustment scope**: Discounts, concessions, scholarships, waivers, and corrections apply only to already-issued dues in this feature. Changing fee configuration, class fee assignments, or re-billing is out of scope.
- **Approval default**: Every discount or adjustment requires approval by a Finance Approver, Principal, or School Owner other than the requester. The approval threshold is zero; no adjustment is auto-approved.
- **Receipt numbering**: The default receipt number is `RCP-<AcademicYear>-<Sequential>`, unique and never reused across issued and voided receipts. The school may configure a different approved numbering style through Settings.
- **Retention**: Fee history, receipts, and audit evidence are retained for at least ten years or the approved school retention policy, whichever is longer.
- **Currency**: The school uses a single currency, Pakistani Rupees (PKR), with two-decimal precision. Multi-currency, tax calculation, late fees, penalties, and interest are not part of this feature.
- **No unsupported collection features**: Installment plans, automatic recurring payments, payment reminders, message sharing, downloadable receipt archives, and finance exports are not added unless they trace to FEE-05 through FEE-08 or a separate approved requirement.

## Dependencies

- **Fee Configuration and Billing (FEE-01 through FEE-04)**: Provides issued challans, student and class billing context, line items, totals, due dates, and challan status; must expose whether a challan has posted payments so it cannot be voided incorrectly.
- **Admission and Student modules (ADM, STU)**: Provide student identity, enrollment, class placement, transfer, and withdrawal information.
- **Academics module (ACD-02)**: Provides academic sessions and classes.
- **Roles & Permissions module (ROL-01, ROL-02)**: Provides roles, permissions, approval limits, and server-side authorization decisions.
- **Settings module (SET-02)**: Provides school profile and receipt/sequence numbering settings.
- **Shared audit capability**: Provides append-only audit storage and access controls for sensitive actions.
- **Documents capability**: Provides printable receipt rendering and reprint support where available; this feature owns the receipt content and receipt status.

## Exclusions

The following are explicitly **out of scope** for this feature (FEE-05 through FEE-08 only):

- **Fee configuration, class fee assignment, student fee record generation, billing runs, and challan issuance** (FEE-01 through FEE-04) — these are dependencies owned by the billing feature.
- **Fee reminders and overdue notifications** (FEE-09, STU-03) — this feature shows overdue status but does not send reminders.
- **Online payment gateways, card processing, mobile-wallet processing, gateway callbacks, and automatic settlement** — no such method is added without a separate approved requirement.
- **Cheque clearance, pending-clearance workflows, and bank reconciliation** — bank transfer and cheque are posted immediately; a failed instrument is corrected by reversal and receipt void.
- **General finance money recording, expense tracking, accounting entries, journals, ledgers, bank reconciliation, and formal financial statements** (FIN-01 through FIN-04).
- **Finance exports and report packs** (FIN-02) — receipt printing and fee history viewing are included; finance reporting is not.
- **Staff salary, payroll, and payslips** (STF-02).
- **Event fees and parent contributions for events** (EVT-02).
- **Fee configuration changes, re-billing, and pre-billing concessions** — adjustments here apply only to issued dues.
- **Installment plans, automatic recurring payments, tax, late fees, penalties, interest, and multi-currency** — not authorized by FEE-05 through FEE-08.
- **Refund execution, student credit balances, and credit-note accounting** — overpayments are rejected rather than refunded or held as credit.
- **Financial period locking and reversal time limits** — not introduced; reversals remain available at any time with a mandatory reason and required approval.
- **Student or parent portal user-interface work** beyond authorized read access to the student's own dues, history, and receipts; the portal feature owns its own presentation.
- **Message-sharing, downloadable receipt archives, and delivery tracking**.

## Traceability

| Requirement ID | Source | Description |
|----------------|--------|-------------|
| FR-001, FR-002, FR-003, FR-004, FR-005, FR-006 | FEE-05 | Student fee dues |
| FR-007, FR-008, FR-009, FR-010, FR-011, FR-012, FR-013, FR-014 | FEE-06 | Discounts and adjustments such as scholarships |
| FR-015, FR-016, FR-017, FR-018, FR-019, FR-020 | FEE-07 | Fee full history |
| FR-021, FR-022, FR-023, FR-024, FR-025, FR-026, FR-027, FR-028, FR-029, FR-030 | FEE-08 | Payable receipts |
| FR-031, FR-032, FR-033, FR-034, FR-035, FR-036 | All | Audit, authorization, validation, duplicate prevention, and correction |
