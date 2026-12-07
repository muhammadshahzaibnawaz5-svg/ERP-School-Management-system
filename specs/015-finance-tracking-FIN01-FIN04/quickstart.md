# Quickstart & Validation Guide: Finance Tracking

**Feature**: `specs/015-finance-tracking`  
**Date**: 2026-12-07  
**Scope**: FIN-01..FIN-04 validation. Direct end-to-end verification scenarios for money recording, general expenses, approval thresholds, source ingestion, correction links, report parity, export permissions, audit evidence, and reconciliation.

---

## Prerequisites & Environment Setup

- Node.js 24 LTS, npm workspaces, Docker (PostgreSQL 16).
- Database migrated: `npx prisma migrate dev --name 0015_finance_tracking`.
- Seed data available:
  - Active academic session `2026-2027` ID: `session-2026-uuid`.
  - Admin/Accountant/Approver/Auditor user credentials with JWT tokens.
  - Active categories seeded: `Rent` (OUT), `Air Conditioning` (OUT), `Donations` (IN), `Student Fee Collection` (IN, source-owned).

---

## Runnable Validation Scenarios

### Scenario 1: Record Manual Expense Below Threshold (Auto-Posting)

**Goal**: Verify a manual expense below the approval threshold posts immediately.

1. Submit API request:
   ```bash
   curl -X POST http://localhost:3000/api/v1/finance/transactions \
     -H "Authorization: Bearer $ACCOUNTANT_TOKEN" \
     -H "Idempotency-Key: manual-exp-001" \
     -H "Content-Type: application/json" \
     -d '{
       "direction": "OUT",
       "categoryId": "$RENT_CATEGORY_ID",
       "amount": "15000.00",
       "transactionDate": "2026-12-07",
       "academicSessionId": "$SESSION_2026_ID",
       "paymentMethod": "BANK_TRANSFER",
       "payeeVendor": "Lahore Property Management",
       "description": "Monthly Campus Building Rent",
       "externalReference": "PK-BANK-882910"
     }'
   ```
2. **Expected Result**:
   - HTTP Status `201 Created`.
   - Response contains `status: "POSTED"`, `approvalState: "NOT_REQUIRED"`.
   - `MoneyTransaction` created with `created_by_system: false`.
   - Audit event `TRANSACTION_RECORDED` appended with outcome `SUCCESS`.

---

### Scenario 2: High-Value Expense & Approval Workflow (Self-Approval Prevented)

**Goal**: Verify expenses at or above threshold enter `PENDING` and prevent self-approval.

1. Configure approval rule: threshold = PKR 50,000.00 for `OUT`.
2. Accountant records expense of PKR 75,000.00 (Generator AC Maintenance).
3. **Expected Result**: Response contains `status: "PENDING"`, `approvalState: "PENDING"`.
4. Accountant attempts self-approval:
   ```bash
   curl -X POST http://localhost:3000/api/v1/finance/transactions/$TX_ID/approve \
     -H "Authorization: Bearer $ACCOUNTANT_TOKEN" \
     -H "Idempotency-Key: approve-self-001"
   ```
5. **Expected Result**: HTTP Status `403 Forbidden` (Error: Creator cannot approve own transaction).
6. Finance Approver approves transaction:
   ```bash
   curl -X POST http://localhost:3000/api/v1/finance/transactions/$TX_ID/approve \
     -H "Authorization: Bearer $APPROVER_TOKEN" \
     -H "Idempotency-Key: approve-valid-001"
   ```
7. **Expected Result**: HTTP Status `200 OK`, `status: "POSTED"`, `approvalState: "APPROVED"`, `approved_by` populated.

---

### Scenario 3: Source Event Exactly-Once Ingestion & Reversal

**Goal**: Verify Fee Collection receipt event ingestion and source reversal handling.

1. Publish `fees.receipt.posted` event to inbox adapter:
   ```json
   {
     "eventId": "evt-fee-receipt-9901",
     "eventType": "fees.receipt.posted",
     "eventVersion": 1,
     "sourceModule": "FEES",
     "sourceRecordType": "PAYMENT_RECEIPT",
     "sourceRecordReference": "REC-2026-0042",
     "sourceStatus": "POSTED",
     "sourceTimestamp": "2026-12-07T10:00:00Z",
     "amount": "25000.00",
     "currency": "PKR",
     "transactionDate": "2026-12-07",
     "paymentMethod": "CASH",
     "academicSessionId": "$SESSION_2026_ID",
     "studentId": "$STUDENT_UUID",
     "correlationId": "corr-fees-9901"
   }
   ```
2. **Expected Result**: `SourceEventReceipt` created (`status: PROCESSED`). `MoneyTransaction` created (`POSTED`, `origin_type: FEES`).
3. Re-publish identical event `evt-fee-receipt-9901`.
4. **Expected Result**: Inbox returns `PROCESSED` without creating duplicate transaction (`SourceEventReceipt.status = DUPLICATE`). Total transaction count remains 1.
5. Publish `fees.reversal.posted` for `REC-2026-0042`.
6. **Expected Result**: Original transaction updated to `status: REVERSED`. New reversal transaction created (`transaction_kind: REVERSAL`, `amount: 25000.00`, `direction: OUT`).

---

### Scenario 4: Manual Correction with Linked Replacement

**Goal**: Verify full reversal and atomic replacement of a posted manual expense.

1. Execute correction on posted Rent expense `$TX_RENT_ID`:
   ```bash
   curl -X POST http://localhost:3000/api/v1/finance/transactions/$TX_RENT_ID/reverse \
     -H "Authorization: Bearer $ACCOUNTANT_TOKEN" \
     -H "Idempotency-Key: reverse-rent-001" \
     -H "Content-Type: application/json" \
     -d '{
       "reason": "Incorrect building rent amount recorded (50000 instead of 45000)",
       "replacement": {
         "direction": "OUT",
         "categoryId": "$RENT_CATEGORY_ID",
         "amount": "45000.00",
         "transactionDate": "2026-12-07",
         "academicSessionId": "$SESSION_2026_ID",
         "paymentMethod": "BANK_TRANSFER",
         "payeeVendor": "Lahore Property Management",
         "description": "Corrected Monthly Campus Building Rent",
         "externalReference": "PK-BANK-882910"
       }
     }'
   ```
2. **Expected Result**:
   - HTTP Status `200 OK`.
   - Original transaction `$TX_RENT_ID` status changed to `REVERSED`.
   - Reversal transaction created (`amount: 50000.00`, `direction: IN`, `transaction_kind: REVERSAL`).
   - Replacement transaction created (`amount: 45000.00`, `direction: OUT`).
   - `CorrectionLink` created linking original, reversal, and replacement IDs.

---

### Scenario 5: Report Generation and On-Screen / Export Parity

**Goal**: Verify report totals match between UI JSON response and exported PDF/Excel files.

1. Fetch Consolidated Report API:
   ```bash
   curl "http://localhost:3000/api/v1/finance/reports/CONSOLIDATED?academicSessionId=$SESSION_2026_ID&dateFrom=2026-12-01&dateTo=2026-12-31" \
     -H "Authorization: Bearer $ACCOUNTANT_TOKEN"
   ```
2. Note totals: `totalGrossIn`, `totalGrossOut`, `totalNetOut`, `netCashFlow`.
3. Request PDF Export:
   ```bash
   curl -X POST "http://localhost:3000/api/v1/finance/reports/CONSOLIDATED/exports" \
     -H "Authorization: Bearer $ACCOUNTANT_TOKEN" \
     -H "Idempotency-Key: export-pdf-001" \
     -H "Content-Type: application/json" \
     -d '{
       "format": "PDF",
       "academicSessionId": "$SESSION_2026_ID",
       "dateFrom": "2026-12-01",
       "dateTo": "2026-12-31"
     }'
   ```
4. Poll job status until `COMPLETED`, then download PDF via `/finance/exports/{id}/download`.
5. **Expected Result**: PDF header contains exact date filter summary, total row count, and identical gross/net financial totals.

---

### Scenario 6: Export Permission & Privacy Gating Verification

**Goal**: Verify report-specific export permissions and salary redaction.

1. User with `finance.view` and `finance.export.money_in` attempts to export Staff Money report:
   ```bash
   curl -X POST "http://localhost:3000/api/v1/finance/reports/STAFF_MONEY/exports" \
     -H "Authorization: Bearer $USER_LIMITED_TOKEN" \
     -H "Idempotency-Key: export-staff-denied" \
     -d '{ "format": "EXCEL", "academicSessionId": "$SESSION_2026_ID", "dateFrom": "2026-12-01", "dateTo": "2026-12-31" }'
   ```
2. **Expected Result**: HTTP Status `403 Forbidden` (Missing `finance.export.staff_money`).
3. User with `finance.staff_money.view` BUT WITHOUT `staff.salary.view` views Staff Money report:
4. **Expected Result**: Response returns aggregate payroll totals; individual staff names, employee codes, and salary breakdowns are omitted/redacted.

---

## Automated Verification Commands

Run full automated test verification suite:

```bash
# 1. Run unit tests for categories, approval rules, and snapshot logic
npm test -- tests/finance/unit

# 2. Run integration tests (Prisma, PostgreSQL Testcontainers, constraints)
npm test -- tests/finance/integration

# 3. Run contract validation tests (OpenAPI & JSON Schema validation)
npm test -- tests/finance/contract

# 4. Run concurrency tests (Duplicate event inbox delivery & concurrent approvals)
npm test -- tests/finance/concurrency

# 5. Run end-to-end Playwright tests (Recording -> Approval -> Report -> PDF Export)
npx playwright test tests/finance/e2e

# 6. Run accessibility checks (WCAG 2.1 AA)
npx playwright test tests/finance/a11y
```
