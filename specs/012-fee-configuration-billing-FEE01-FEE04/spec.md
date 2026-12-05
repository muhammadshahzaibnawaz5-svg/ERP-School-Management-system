# Feature Specification: Fee Configuration and Billing

**Feature Branch**: `012-fee-configuration-billing`

**Created**: 2026-12-05

**Status**: Draft

**Input**: User description: "Create the Fee Configuration and Billing feature using only FEE-01 through FEE-04 from Requirements.md. Cover fee configuration, fees per class, fee records, billing, and challans. Define authorized actors, configuration and billing workflows, effective dates or periods only where required, validation, duplicate prevention, challan identity, immutable issued-record expectations, edge cases, assumptions, dependencies, exclusions, traceability, and measurable success criteria. Do not include collection, discounts, receipts, reminders, payment gateways, or unsupported accounting functions."

## Clarifications

### Session 2026-12-05

- Q: When a billed challan has a mistake (for example wrong amount or billing period), how should the system correct it while still keeping issued challans unchangeable? (FR-014, FR-015) → A: Void the original challan and issue a new replacement challan with a new number linked to the original; reason required; original remains on record as void.
- Q: When a billing run creates challans, how should the payment due date be decided? (FR-013) → A: Billing staff selects the due date at billing-run time; the same due date applies to all challans in that run.
- Q: Who should be allowed to do each fee/billing action (set up fees, assign to classes, generate challans, void and reissue)? (FR-001, FR-004, FR-011, FR-014) → A: Split duties by role: Fee Administrator configures fee types and class assignments; Accountant/Billing Clerk generates challans and voids/reissues challans; others are view-only as permitted.
- Q: What challan number format should the system use so every challan can be uniquely identified and never confused with another? (FR-012) → A: `CHL-<AcademicYear>-<Sequential>` (e.g., `CHL-2026-000123`), globally unique and never reused (including voided/replacement challans).
- Q: How should billing periods work for different fee frequencies (monthly, quarterly, annually, one-time)? (FR-011, FR-016) → A: One billing run covers one frequency and one period at a time (Monthly = specific month, Quarterly = specific quarter, Annually = session/year, One-time = once for the session); mixed-frequency runs are not supported; one-time fees billed only once per student per session.

## User Scenarios & Testing

### User Story 1 - Fee Configuration Management (Priority: P1)

A School Administrator or Fee Administrator defines the fee types (tuition, transport, lab, activity, etc.), their default amounts, frequency (monthly, quarterly, annually, one-time), and applicable academic sessions. This establishes the master fee catalog used across the school.

**Why this priority**: Fee configuration is the foundation—without it, no class-level fees, student records, or billing can exist.

**Independent Test**: Can be fully tested by creating, reading, updating, and deactivating fee types in the configuration UI, verifying all attributes persist correctly.

**Acceptance Scenarios**:

1. **Given** no fee types exist, **When** an admin creates a new fee type with name "Tuition Fee", amount 5000, frequency "Monthly", applicable session "2026-2027", **Then** the fee type is saved and appears in the fee configuration list.
2. **Given** a fee type exists, **When** an admin updates its amount from 5000 to 5500 with effective date 2026-07-01, **Then** the new amount applies only from the effective date forward; historical records retain the original amount.
3. **Given** a fee type is marked inactive, **When** an admin attempts to assign it to a class, **Then** the system prevents assignment and shows an error.
4. **Given** two fee types with the same name exist for the same session, **When** an admin attempts to save the second, **Then** the system rejects it as a duplicate.

---

### User Story 2 - Class Fee Assignment (Priority: P1)

A School Administrator or Fee Administrator assigns fee types to specific classes with class-specific amounts, overriding the default amounts from the fee configuration. This defines what each class owes per fee type for a given academic session.

**Why this priority**: Class-level fee assignment bridges the generic fee catalog to actual student billing. Without it, billing cannot be generated per student.

**Independent Test**: Can be fully tested by assigning fee types to classes, verifying class-specific amounts override defaults, and confirming assignments are session-bound.

**Acceptance Scenarios**:

1. **Given** fee type "Tuition Fee" exists with default 5000/month, **When** an admin assigns it to "Class 10" with amount 6000 for session "2026-2027", **Then** Class 10 students are billed 6000/month for tuition in that session.
2. **Given** "Transport Fee" is assigned to "Class 5" at 1500/month, **When** an admin attempts to assign "Transport Fee" to "Class 5" again for the same session, **Then** the system rejects the duplicate assignment.
3. **Given** a fee type is assigned to a class, **When** the fee type is later deactivated in configuration, **Then** the class assignment remains visible but cannot be modified; new assignments are blocked.
4. **Given** class fee assignments exist for session "2025-2026", **When** a new session "2026-2027" begins, **Then** assignments do not auto-copy; admin must explicitly assign for the new session.

---

### User Story 3 - Student Fee Record Management (Priority: P1)

The system maintains a fee record for each enrolled student per academic session, reflecting the fee types assigned to their class, with amounts locked at the time of record creation (or session start). This record is the immutable ledger of what the student owes.

**Why this priority**: Student fee records are the source of truth for billing. They must be immutable once issued to ensure auditability and prevent disputes.

**Independent Test**: Can be fully tested by enrolling a student in a class, verifying their fee record auto-populates from class assignments, and confirming amounts cannot be altered after issuance.

**Acceptance Scenarios**:

1. **Given** a student is enrolled in "Class 10" for session "2026-2027" which has 3 fee types assigned, **When** the fee record is generated, **Then** the record contains all 3 fee types with class-specific amounts, frequency, and billing schedule derived from frequency; the payment due date is set later when a billing run generates the challan.
2. **Given** a student's fee record exists for a session, **When** an admin attempts to modify an amount on an issued record, **Then** the system rejects the change and logs an audit entry.
3. **Given** a student transfers from "Class 9" to "Class 10" mid-session, **When** the transfer is recorded, **Then** the system creates a new fee record for Class 10 with pro-rated amounts based on the transfer effective date; the original Class 9 record remains immutable and marked superseded.
4. **Given** a fee record exists, **When** the student withdraws, **Then** the record is marked "withdrawn" with withdrawal date; no further billing is generated.

---

### User Story 4 - Billing and Challan Generation (Priority: P1)

An Accountant or Billing Clerk generates billing runs (challans) for selected students, classes, or fee types for a specific billing period. Each challan has a unique identity, is immutable once issued, and serves as the formal demand notice.

**Why this priority**: Challan generation is the actionable output of the fee system—it produces the documents sent to parents/students for payment.

**Independent Test**: Can be fully tested by running a billing cycle for a class, verifying each challan has a unique number, correct line items matching the student's fee record, and immutability after issuance.

**Acceptance Scenarios**:

1. **Given** 50 students in "Class 10" have fee records for session "2026-2027", **When** an accountant runs billing for "July 2026" (monthly) and selects due date 2026-07-10, **Then** 50 challans are generated, each with unique challan number, student details, line items for each fee type due in July, total amount, and due date 2026-07-10.
2. **Given** a challan is issued for a student, **When** the accountant attempts to modify any field on that challan, **Then** the system rejects the change. To correct a mistake, the accountant must void the original challan (with reason) and issue a new replacement challan with a new unique number linked to the original; the original remains on record as void.
3. **Given** a billing run is executed for a period where some students already have active (non-void) challans, **When** the accountant runs billing again for the same period and students, **Then** the system detects duplicates and offers to skip those students; it MUST NOT create a duplicate active challan. If correction is needed, the existing challan must be voided with reason before a replacement is issued.
4. **Given** a challan is generated, **When** viewed or printed, **Then** it displays: challan number, issue date, student name/ID/class, academic session, billing period, line items (fee type, amount, frequency), total amount, due date, and school details.

---

### Edge Cases

- **Mid-session fee configuration change**: Fee type amount changes with future effective date—existing student fee records and challans remain at old amounts; new records/challans use new amounts from effective date.
- **Student class transfer mid-session**: Original fee record stays immutable; new pro-rated fee record created for new class from transfer date.
- **Duplicate challan prevention**: System detects same student + same billing period + same fee types and blocks creation of another active challan. Existing active challans are skipped; voided challans do not count as blocking duplicates but remain on record.
- **Challan correction**: A wrong issued challan is corrected only by voiding the original (reason required, recorded in audit trail) and issuing a new replacement challan with a new unique number linked to the original. The voided challan remains immutable and viewable. Corrections cannot add new fee types or change student/session/period/frequency; totals are recalculated server-side.
- **Inactive fee type with existing assignments**: Assignments remain readable but not editable; no new challans generated for inactive types.
- **Session rollover**: Class fee assignments do not auto-copy; admin must reconfigure for new session.
- **Withdrawn student**: Fee record marked withdrawn; no further challans generated; billing runs skip withdrawn or superseded records with an auditable reason; existing challans remain valid for collection (out of scope).
- **Fee frequency mismatch**: A monthly-configured fee included in a Quarterly billing run is calculated as 3 × monthly amount for that quarter; similar frequency-to-period conversions follow the same rule for Annual runs.
- **One-time fee billed twice**: System blocks a second active challan for the same one-time fee, same student, same session.
- **Concurrent billing runs**: Two accountants run billing for overlapping student sets—system uses optimistic locking or queue to prevent duplicate active challans.

## Requirements

### Authorized Actors & Permissions

- **Fee Administrator**: May create, view, update, and deactivate fee types; assign/update class fee assignments; view student fee records and challans. May not generate, void, or reissue challans unless also assigned the Accountant/Billing Clerk role.
- **Accountant / Billing Clerk**: May generate billing runs/challans, void issued challans (with reason), and issue replacement challans; may view fee configurations, class assignments, student fee records, and challans. May not create or modify fee types or class fee assignments unless also assigned the Fee Administrator role.
- **School Administrator / Authorized Viewer**: May view fee configurations, class assignments, student fee records, and challans as permitted by role.
- **Teacher / Student / Parent**: View-only access only where explicitly permitted by existing role/permission rules; no create, update, deactivate, generate, void, or reissue actions.
- All actions MUST be enforced server-side per role and scope; client-side hiding is not sufficient.

### Functional Requirements

- **FR-001**: System MUST allow only the Fee Administrator role to create, read, update, and deactivate fee types with attributes: name (unique per session), description, default amount, frequency (monthly, quarterly, annually, one-time), applicable academic session(s), and active/inactive status.
- **FR-002**: System MUST enforce uniqueness of fee type name within an academic session.
- **FR-003**: System MUST support effective dating for fee type amount changes—changes apply only from the specified effective date forward; historical records retain original amounts.
- **FR-004**: System MUST allow only the Fee Administrator role to assign fee types to specific classes for a given academic session with class-specific amounts that override the fee type default amount.
- **FR-005**: System MUST prevent duplicate fee type assignments to the same class within the same academic session.
- **FR-006**: System MUST NOT auto-copy class fee assignments across academic sessions; each session requires explicit assignment.
- **FR-007**: System MUST automatically generate a student fee record upon student enrollment in a class for an academic session, populating all fee types assigned to that class with class-specific amounts, frequencies, and calculated due dates.
- **FR-008**: System MUST lock student fee record amounts at the time of record creation (or session start)—amounts on issued fee records are immutable and cannot be modified.
- **FR-009**: System MUST create a new fee record (not modify existing) when a student transfers classes mid-session, with pro-rated amounts based on transfer effective date; the original fee record remains immutable and marked as superseded.
- **FR-010**: System MUST mark student fee records as "withdrawn" with withdrawal date when a student withdraws; no further billing is generated for withdrawn students. Billing candidate selection MUST include only students with an ACTIVE student fee record for the selected session/class; WITHDRAWN or SUPERSEDED records MUST be skipped with an auditable skip reason.
- **FR-011**: System MUST allow only the Accountant/Billing Clerk role to generate challans for a selected billing period for one or more students, classes, or fee types. Each billing run MUST target one fee frequency and one billing period at a time: Monthly = a specific month, Quarterly = a specific quarter, Annually = the academic session/year, One-time = once for the session. Mixed-frequency billing runs MUST NOT be supported. The billing staff MUST select a due date for the billing run; the selected due date applies to all challans generated in that run. A challan line MAY be generated only when the referenced StudentFeeRecord, ClassFeeAssignment, and FeeType are ACTIVE at billing-run time; inactive/deactivated items MUST be skipped and reported.
- **FR-012**: System MUST assign a unique, never-reused challan number to each generated challan using the format `CHL-<AcademicYear>-<Sequential>` (example: `CHL-2026-000123`), sequential within the academic year/school numbering scope and unique across all challans including voided and replacement challans.
- **FR-013**: System MUST populate each challan with: challan number, issue date, student details (name, ID, class), academic session, billing period, line items (fee type, frequency, amount due for period), total amount due, due date (as selected for the billing run), and school details.
- **FR-014**: System MUST make challans immutable once issued—no field on an issued challan can be modified. Corrections MUST be performed only by an Accountant/Billing Clerk voiding the original challan (reason required) and issuing a new replacement challan with a new unique challan number linked to the original; the original remains stored as void and immutable. Void-and-reissue MAY change only the due date and/or line amounts for fee types already present on the original challan within the same student/session/billing-period/frequency context. It MUST NOT add new fee types, change student/session/period/frequency, or reuse the original challan number; totals MUST be recalculated server-side.
- **FR-015**: System MUST prevent duplicate active challan generation for the same student, same billing period, same frequency, and same fee types; if attempted, system MUST detect and skip those students. A one-time fee MUST NOT be billed more than once per student per academic session unless the prior challan for that one-time fee was voided. A voided challan MUST NOT block issuance of a replacement challan, but the void action and replacement linkage MUST be recorded in the audit trail. Repeating the same billing request for the same session, frequency, period, scope, and due date MUST NOT create additional active challans; the system MUST return the existing run result or a clear conflict.
- **FR-016**: System MUST calculate line item amounts correctly for the selected billing period and frequency. For a Monthly run the line item is the monthly amount for the selected month; for a Quarterly run the line item is the quarterly amount for the selected quarter (or 3 × monthly amount when the fee is configured as monthly); for an Annually run the line item is the annual amount for the session (or the equivalent of the configured frequency across the session); for a One-time run the line item is the one-time amount billed once for the session.
- **FR-017**: System MUST maintain an audit trail for all fee configuration changes, class assignments, fee record generations, challan issuances, challan void actions, and replacement-challan linkages including: actor, timestamp, action, reason (for void), and before/after or linked-record values.
- **FR-018**: System MUST support querying and filtering fee configurations, class assignments, student fee records, and challans by session, class, student, date range, and status.
- **FR-019**: System MUST enforce the Authorized Actors & Permissions rules server-side for every create, update, deactivate, assign, generate, void, reissue, and view action in this feature.

### Key Entities

- **Fee Type**: Master definition of a fee category. Attributes: ID, name, description, default amount, frequency, applicable sessions, effective date, status (active/inactive), created/updated timestamps, created/updated by.
- **Class Fee Assignment**: Links a fee type to a class for a session with a class-specific amount. Attributes: ID, fee type ID, class ID, academic session, class-specific amount, assigned date, assigned by.
- **Student Fee Record**: Immutable ledger of what a student owes for a session. Attributes: ID, student ID, class ID, academic session, line items (fee type ID, amount, frequency, billing schedule), status (active/withdrawn/superseded), generated date, generated by.
- **Challan**: Formal billing document issued to a student for a period. Attributes: ID, challan number (unique), student ID, academic session, billing period start/end, issue date, due date, line items (fee type, amount), total amount, status (issued/void), issued by, issued timestamp, void reason (required when void), voided by, voided timestamp, replacement challan reference (if voided), original challan reference (if replacement).

## Success Criteria

### Measurable Outcomes

- **SC-001**: Fee configuration (create/update/deactivate fee type) completes in under 30 seconds per operation for an administrator.
- **SC-002**: Class fee assignment for a full school (50 classes × 10 fee types) completes in under 5 minutes.
- **SC-003**: Student fee record auto-generation for a new enrollment completes in under 10 seconds.
- **SC-004**: Challan generation for 500 students across 10 classes completes in under 2 minutes.
- **SC-005**: Zero duplicate challans generated for the same student/period/fee types in a billing run (100% duplicate prevention).
- **SC-006**: 100% of issued challans and student fee records are immutable—no modifications possible after issuance without audit trail.
- **SC-007**: Audit trail captures 100% of configuration changes, assignments, record generations, and challan issuances with actor, timestamp, and before/after values.
- **SC-008**: Administrators can configure a new academic session's fee structure (fee types + class assignments) in under 30 minutes.
- **SC-009**: Billing staff can generate and verify a full month's challans for the entire school in under 15 minutes.
- **SC-010**: System supports at least 5,000 students, 100 classes, 20 fee types, and 10 academic sessions concurrently without performance degradation.

## Assumptions

- **Academic sessions** are pre-defined in the Academics module (ACD-02) and available for selection.
- **Classes** and **student enrollments** are managed in the Student/Academics modules (STU, ACD).
- **User roles and permissions** (ROL-01, ROL-02) provide the role identities used by this feature; the Authorized Actors & Permissions section defines the required permission split for FEE-01–FEE-04 actions.
- **School profile details** (name, address, logo) for challan printing come from Settings (SET-02).
- **Effective dating** applies only to fee type amount changes, not to fee type creation/deactivation or class assignments.
- **Pro-ration** on mid-session transfer uses calendar days: (days remaining in period / total days in period) × period amount.
- **Challan numbering** follows `CHL-<AcademicYear>-<Sequential>` (e.g., `CHL-2026-000123`), is sequential, and is never reused across issued, voided, or replacement challans.
- **Billing periods** align with fee frequencies and are selected one frequency at a time: Monthly = specific month, Quarterly = specific quarter, Annually = academic session/year, One-time = once for the session. Mixed-frequency billing runs are not supported.
- **Currency** is single (school's local currency); multi-currency is out of scope.
- **Fee record generation** is triggered automatically on enrollment; manual generation is allowed only to correct an unissued/missing record and MUST create an auditable record-generation event (it MUST NOT modify an existing immutable issued fee record).

## Dependencies

- **Academics Module (ACD-02)**: Provides academic sessions, classes, and class-teacher mappings.
- **Student Module (STU/ADM)**: Provides student enrollment, class assignment, transfer, and withdrawal events.
- **Roles & Permissions (ROL-01, ROL-02)**: Provides authorization for fee admin, accountant, teacher, student/parent roles.
- **Settings (SET-02)**: Provides school profile for challan header/footer.

## Exclusions

The following are explicitly **out of scope** for this feature (FEE-01 through FEE-04 only):

- **Fee collection / payment recording** (FEE-05, FIN-01)
- **Discounts, scholarships, adjustments** (FEE-06)
- **Fee history / full audit trail beyond specified audit points** (FEE-07)
- **Receipt generation** (FEE-08)
- **Payment reminders / notifications** (FEE-09, STU-03)
- **Payment gateway integration**
- **General ledger / accounting entries** (FIN-01, FIN-03, FIN-04)
- **Staff salary** (STF-02)
- **Event-based fees** (EVT-02) — handled separately
- **Admission fee on application** (ADM-06) — admission fee is a one-time fee type configurable here but application-time printing is in Admission module

## Traceability

| Requirement ID | Source | Description |
|----------------|--------|-------------|
| FR-001, FR-002, FR-003 | FEE-01 | Fee configuration |
| FR-004, FR-005, FR-006 | FEE-02 | Fees per class |
| FR-007, FR-008, FR-009, FR-010 | FEE-03 | Fee records |
| FR-011, FR-012, FR-013, FR-014, FR-015, FR-016 | FEE-04 | Billing & Challans |
| FR-017 | All | Audit trail |
| FR-018 | All | Query/filter |
| FR-019 | All | Permission enforcement |