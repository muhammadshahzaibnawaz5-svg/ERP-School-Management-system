# Implementation Plan: [FEATURE]

**Branch**: `[###-feature-name]` | **Date**: [DATE] | **Spec**: [link]

**Input**: Feature specification from `/specs/[###-feature-name]/spec.md`

**Note**: This template is filled in by the `/speckit.plan` command; its definition describes the execution workflow.

## Summary

[Extract from feature spec: primary requirement + technical approach from research]

## Technical Context

**Language/Version**: PHP 8.2 (project convention per modules.md and .specify templates)

**Primary Dependencies**: 
- ACD-06: Examination Setup & Scheduling (grading scales, paper weightages, passing rules)
- ACD-08: Marks approval (draft/submitted/approved/rejected workflow, versioning)
- ACD-10: Test Sessions (quiz/unit test management)
- ACD-05: Student attendance (attendance summaries for report cards)
- SET-02: School Profile (branding, logo, print templates, page-break rules)
- STU-02: Student portal visibility (published report card access control)
- Append-only audit logging service (constitution VI)

**Storage**: Relational database (project convention). Tables: `result_batches`, `report_cards`, `report_card_versions`, `result_audit_events`, `student_guardian_links`. Audit events append-only with immutability constraints per constitution VI.

**Testing**: Unit tests for calculation logic (percentage aggregation, rounding, grade assignment, ranking), integration tests for full workflow (calculation → review → publish → correction → audit), authorization tests for capability granularity, end-to-end tests for user journeys (Examination Officer initiates calculation, Principal approves, Student views portal). SC-001 through SC-013 define measurable test outcomes.

**Target Platform**: Web-based school portal with three roles: Administrator (publish, correct), Teacher/Coordinator (calculate, review), Student/Parent (view published report cards). Responsive web interface.

**Project Type**: Web application (school ERP module). Feature operates within existing school management system architecture.

**Performance Goals**: 95% of result calculation/aggregation/report card retrieval queries complete in under 2 seconds under test payload of 200 classes, 5,000 students, 50,000 term mark records (SC-010). Draft report card generation for 50-student class within 30 seconds (SC-001).

**Constraints**: 
- Must NOT expand scope into exam setup (ACD-06), marks approval (ACD-08), timetable management (ACD-07), attendance approval (ACD-05), fee management (FEE-*), staff payroll (STF-*)
- Grading scales, weightages, and passing thresholds derived from ACD-06 configuration only
- All behavior traces to Requirements.md — no arbitrary grading formulas or ranking methodologies
- Audit events append-only; prior values preserved on corrections (FR-018, FR-019)
- Least-privilege access control per constitution III
- English primary system language; locale formatting per school profile settings

**Scale/Scope**: 200 classes, 5,000 students, 50,000 term mark records test payload (SC-010). Class/section ranking with administrative toggle to enable/disable display (FR-009). Up to 3 result lifecycle statuses: Draft → Approved → Published, with correction generating superseded versions.

## Constitution Check

*GATE: Must pass before Phase 0 research. Re-check after Phase 1 design.*

### Gate Evaluation Results

| Principle | Status | Evidence/Compliance |
|-----------|--------|---------------------|
| I. Requirements Authority and Traceability | Pass | All requirements traceable to ACD-09 in Requirements.md. No invented features, actors, or business rules. Scope limited to ACD-09 with necessary upstream inputs explicitly cited. |
| II. Module Ownership and Separation | Pass | Results module owns only result calculation, review, publication, viewing, and correction. Does not read/modify another module's private state except through approved interfaces (ACD-06/08/10 marks, ACD-05 attendance, SET-02 branding). |
| III. Least-Privilege Access Control | Pass | Capabilities granular and separable (results:calculate, :review, :approve, :publish, :correct, :view). Access denied by default when no explicit permission. Authorization denials log actor, action, target, timestamp, reason. |
| IV. Authentication and Authorization Enforcement | Pass | All views/actions require authenticated user with explicit capability grants. Unauthenticated access denied by default. Server-side enforcement at every protected operation. |
| V. Privacy and Secure Data Handling | Pass | Student marks, attendance, fee, and financial information classified as private. Data collection minimized to fields required for authorized operations. Credentials and secrets not committed to source control. |
| VI. Immutable Auditability and Historical Integrity | Pass | All calculation, review, approval, publication, and correction actions produce append-only audit events (actor, action, target resource, timestamp, prior state, new state, reason). Version history preserved on corrections (FR-018). Financial/academic history not silently deleted. |
| VII. Validation and Duplicate Prevention | Pass | All untrusted input validated at server boundary for type, format, range, required fields, referential integrity, allowed state transitions, and business rules per ACD-09. Duplicate prevention with uniqueness rules. |
| VIII. Test-First Verification | Pass | Every behavior change begins with traceable automated tests derived from measurable acceptance criteria. Unit tests cover domain rules and boundary conditions. Integration tests cover module, persistence, and interface contracts. |
| IX. Reliability, Recovery, and Observability | Pass | Operations that change financial, academic, attendance, payroll, or permission state must be atomic or have tested recovery path. Errors handled at defined boundaries with safe actionable messages. Preserve original diagnostic context. Avoid exposing stack traces, credentials, or private data. Logs and metrics structured enough to correlate a request or job, identify failures and abnormal behavior, and support investigation. Security-relevant and sensitive failures produce actionable alerts. Backups for in-scope persistent records and private files must be encrypted, access-controlled, retained according to approved policy, and monitored. Restoration exercised on a defined schedule and after material storage changes, with recorded evidence that data is complete, readable, and consistent. Recovery objectives and backup frequency measurable and derived from Requirements.md or an approved operational policy; assumptions documented before release. |
| X. Accessible, Localizable, and Context-Correct Interfaces | Pass | User interfaces MUST be keyboard operable, expose programmatic names and relationships, preserve visible focus, provide adequate contrast, associate errors with fields, and avoid relying only on color. Automated checks and manual keyboard and screen-reader review verify critical journeys. Interfaces MUST remain usable without horizontal page scrolling or hidden required actions at the supported viewport sizes defined by the plan. Responsive behavior tested at documented breakpoints and with text enlargement. English MUST be supported as the base interface language. User-facing text, dates, numbers, and messages externalized so additional languages can be configured without changing domain logic; only languages authorized by Requirements.md MUST be shipped. Where Requirements.md supports Pakistani context, interfaces and outputs MUST use the specified Pakistani school terminology, calendar conventions, date presentation, and PKR currency format. Stored dates and monetary values MUST remain unambiguous and locale-independent. Accessibility, responsive behavior, and localization MUST be included in acceptance criteria for every affected interface. |

**Constitution Check: PASSED** — All applicable principles comply. No violations requiring justification.

## Project Structure

### Documentation (this feature)

```text
specs/010-results-report-cards/
├── plan.md              # This file (/speckit.plan command output)
├── research.md          # Phase 0 output (/speckit.plan command)
├── data-model.md        # Phase 1 output (/speckit.plan command)
├── quickstart.md        # Phase 1 output (/speckit.plan command)
├── contracts/           # Phase 1 output (/speckit.plan command)
└── tasks.md             # Phase 2 output (/speckit.tasks command - NOT created by /speckit.plan)
```

### Source Code (repository root)

```text
# Single project structure (DEFAULT)
src/
├── models/
├── services/
├── results/             # Results feature module
│   ├── calculation.php  # Aggregate percentage, grade, ranking logic
│   ├── review.php      # Result review and approval workflow
│   ├── publish.php     # Publish Results action + notifications
│   ├── correction.php  # Audited correction with version history
│   └── report.php      # Report card generation & PDF export
├── attendance/          # ACD-05 attendance summaries (read-only input)
├── branding/            # SET-02 school profile (templates)
└── students/            # STU-02 portal views (read-only output)

tests/
├── unit/
│   └── results/         # Calculation, grading, ranking tests
├── integration/
│   └── results/         # End-to-end workflow tests
└── authorization/
    └── results/         # Capability-based permission tests
```

**Structure Decision**: Single project structure. Results feature module under `src/results/` with separate calculation, review, publish, correction, and report sub-components. Source code organized by feature function, not technical layer (all calculation logic in one place per domain, not separated by persistence vs presentation). This aligns with project convention and keeps ACD-09 scope contained.

## Complexity Tracking

> Fill ONLY if Constitution Check has violations that must be justified

| Violation | Why Needed | Simpler Alternative Rejected Because |