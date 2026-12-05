# Quickstart / Validation Guide: Fee Configuration and Billing

**Feature**: `specs/012-fee-configuration-billing`  
**Date**: 2026-12-05  
**Scope**: FEE-01–FEE-04 only. Excludes collection, discounts, receipts, reminders, gateways, and accounting posting.

## Prerequisites

- Node.js 24 LTS, npm workspaces, Docker (PostgreSQL 16 via Testcontainers/Compose).
- Existing seeded/fixture data: academic session `2026-2027`, classes, students with enrollments, roles/permissions (Fee Administrator, Accountant/Billing Clerk, view-only user), school profile.
- Test users:
  - `fee.admin` (fee.types.manage, fee.assignments.manage, fee.records.view, fee.challans.view)
  - `billing.clerk` (fee.billing.generate, fee.challan.void_reissue, fee.records.view, fee.challans.view)
  - `viewer` (fee.records.view/fee.challans.view as permitted)
  - `no-access` (no fee/billing permissions)

## Setup

1. Install dependencies: `npm install`
2. Start local services: `docker compose up -d postgres`
3. Apply migrations: `npx prisma migrate deploy` (includes `0012_fee_configuration_billing`)
4. Seed fixtures: `npm run seed:fee-billing` (or project equivalent)
5. Start API and web: `npm run dev`

## Automated Validation

Run smallest relevant suites first (red-green-refactor):

```bash
npm run test:unit -- fee-billing
npm run test:integration -- fee-billing
npm run test:contract -- fee-billing
npm run test:e2e -- fee-billing
```

Expected: all pass; no skipped tests without approved exception.

## Manual / End-to-End Scenarios

### S1. Fee Type Configuration (FEE-01)

1. Sign in as `fee.admin`.
2. Create fee type `Tuition Fee`, session `2026-2027`, frequency `MONTHLY`, amount `5000.00`, effective `2026-04-01`.
3. Create another `Tuition Fee` for same session.
4. Add amount version `5500.00` effective `2026-07-01`.

**Expected**:
- Step 2 succeeds and shows ACTIVE fee type.
- Step 3 fails with duplicate/conflict (no partial record).
- Step 4 preserves old version; current amount becomes 5500.00 from effective date.

### S2. Class Fee Assignment (FEE-02)

1. As `fee.admin`, assign `Tuition Fee` to `Class 10` for `2026-2027` with amount `6000.00`.
2. Repeat same assignment.
3. Deactivate fee type; attempt new assignment to another class.

**Expected**:
- Step 1 succeeds.
- Step 2 fails as duplicate.
- Step 3 blocks new assignment; existing assignment remains visible/readable.

### S3. Student Fee Record Generation (FEE-03)

1. Enroll a student in `Class 10` (session `2026-2027`) with 3 assigned fee types.
2. Open generated student fee record.
3. Attempt direct edit of an issued line amount via API as `fee.admin`.
4. Transfer student to `Class 9` mid-session.
5. Withdraw a student.

**Expected**:
- Step 1 creates ACTIVE fee record with 3 snapped lines (amount/frequency/billing schedule).
- Step 3 is rejected (immutability); audit shows rejected/attempt as applicable.
- Step 4 creates new ACTIVE record for Class 9 with pro-rated amounts; original becomes SUPERSEDED and unchanged.
- Step 5 marks record WITHDRAWN with date; no new billing generated.

### S4. Billing Run and Challan Generation (FEE-04)

1. Sign in as `billing.clerk`.
2. Generate Monthly billing run for `Class 10`, period `2026-07`, due date `2026-07-10`.
3. View a generated challan.
4. Run the same billing run again.
5. Run a Quarterly billing run including a monthly-configured fee.

**Expected**:
- Step 2 generates one challan per eligible student; challan numbers format `CHL-2026-000001` style, unique, never reused.
- Step 3 shows challan number, issue date, student/class/session, billing period, line items, total, due date `2026-07-10`, school profile.
- Step 4 creates no duplicate active challans; duplicates reported as skipped.
- Step 5 calculates monthly-configured fee as 3 × monthly amount for the quarter.

### S5. Void and Reissue Correction (FEE-04)

1. As `billing.clerk`, void an ISSUED challan with reason "Wrong period selected" and reissue with corrected due date/lines.
2. Attempt to PATCH the original challan amount.
3. Attempt to void without reason.

**Expected**:
- Step 1 is atomic: original becomes VOID (immutable), replacement is new ISSUED challan with new number linked to original; both visible.
- Step 2 rejected.
- Step 3 rejected with validation error.

### S6. Permissions / Authorization (ROL / FR-019)

1. As `billing.clerk`, attempt to create a fee type.
2. As `fee.admin`, attempt to generate a billing run.
3. As `no-access`, attempt to list challans.
4. As `viewer`, list challans/records.

**Expected**:
- Steps 1-3 denied (403/401 as appropriate), server-side.
- Step 4 succeeds read-only; no mutation controls/actions permitted.

### S7. Concurrency / Integrity

1. Run two billing runs concurrently for same class/period/frequency.
2. Concurrently create same fee type name in same session.

**Expected**:
- Only one active challan per student/period/frequency/fee-line signature; no duplicates (SC-005).
- Only one fee type created; other request fails with conflict.

## Accessibility and Usability Checks

- Keyboard-only: configure fee type, assign class fee, run billing, open challan, perform void/reissue.
- Focus visible; errors associated to fields; no color-only status.
- Responsive at 320/768/1024/1280 widths; no horizontal page scroll except labeled table region.
- 200% text zoom / 400% reflow preserves actions.
- Contrast meets WCAG 2.2 AA.
- Strings externalized (English base); dates/currency formatted consistently (PKR presentation).

## Evidence to Capture

- API/contract test reports for all endpoints.
- DB constraint proof for uniqueness/immutability.
- Audit log entries for create/update/deactivate/assign/generate/void/reissue with actor, timestamp, reason, before/after or linkage.
- Screenshot/Playwright evidence for key workflows and accessibility checks.
- Performance sample for billing run (500 students) and bulk assignment.