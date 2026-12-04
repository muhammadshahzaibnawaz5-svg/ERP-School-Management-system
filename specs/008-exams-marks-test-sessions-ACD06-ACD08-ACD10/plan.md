# Implementation Plan: Examination Setup, Test Sessions, and Marks Approval

**Branch**: `008-exams-marks-test-sessions` | **Date**: 2026-12-04 | **Spec**: [spec.md](./spec.md)

**Input**: Feature specification from `/specs/008-exams-marks-test-sessions/spec.md`

**Scope gate**: This plan implements formal examination setup and scheduling (`ACD-06`), test sessions (`ACD-10`), marks validation, draft management, batch submission, approval/rejection workflows, versioned post-approval corrections, separate publication step (`ACD-08`), and associated student/staff viewing views. Final result and report-card generation (`ACD-09`), attendance (`ACD-05`), fee management, and finance are not planned. Academic structure (`ACD-01` through `ACD-04`), student/teacher identity and class membership, notification delivery (`MSG-01`, `MSG-02`), settings, authorization, and audit are consumed, not redefined. `Requirements.md` remains unchanged.

## Summary

Deliver the examination, marks approval, and test sessions module of the School ERP: authorized administrators configure and schedule formal examination events and exam papers (ACD-06) with automated calendar and schedule conflict validation (blocking non-working days and overlapping room/class-time slots); teachers configure and manage routine test sessions (ACD-10); teachers enter, save as draft, and submit roster-complete marks batches for active assessments; designated approvers (HOD, Principal, Exam Head) review and approve or reject marks batches as a single atomic unit; approved records lock against direct editing and support audited versioned corrections; approved batches can be explicitly published by authorized publishers to make marks visible to students; and every sensitive action commits atomically with append-only audit evidence.

**Technical approach**: One NestJS module (`exams-marks`) inside the existing npm-workspaces modular monolith (`lms_app`), with PostgreSQL 16 as the store and one forward-only migration (`0008_exams_marks_test_sessions`). Core tables: `examination_event`, `exam_paper`, `test_session`, `marks_batch`, `student_mark_record` (versioned with partial unique index enforcing one current version per student and assessment paper/test session), and `mark_record_version` (audit history). Percentages and pass/fail statuses are derived on request from valid approved numeric scores and status flags (`Present`, `Absent`, `Exempt`), with `Exempt` papers excluded entirely from aggregates. The API is versioned, additive, private (`no-store`), and exposes stable identifiers so later result/report modules (`ACD-09`) can reference them without modifying this module.

## Technical Context

**Language/Version**: TypeScript 5.x on Node.js 24 LTS (API); React 19 + TypeScript 5.x (Exam setup, Test session, Marks entry, Approval, and Student/Staff viewing UI).

**Primary Dependencies**: NestJS 11, Prisma 6, PostgreSQL 16, Zod, Pino, React 19, Vite 7, TanStack Query, React Hook Form, Radix UI primitives, i18next, Vitest, Supertest, Testcontainers, Playwright, OpenAPI/JSON-Schema validation. Consumed-not-added: existing authentication and session policy, existing role/permission catalog and authorization guard (`exams:setup`, `test_session:manage`, `marks:entry`, `marks:submit`, `marks:approve`, `marks:correct`, `marks:publish`, `marks:view`), existing academic-structure session/class/offering/calendar read model, existing student and teacher directory identity and class membership, existing school-settings time zone and locale presentation, existing notification templates and delivery (`MSG-01`/`MSG-02`), existing append-only audit writer.

**Storage**: PostgreSQL 16 (`lms_app`). One migration `backend/prisma/migrations/0008_exams_marks_test_sessions/migration.sql` creates `examination_event`, `exam_paper`, `test_session`, `marks_batch`, `student_mark_record`, and `mark_record_version`, with enums, partial unique indexes, check constraints, version triggers, and references to the existing `audit_event` table through the audit boundary. No second database, cache, search engine, queue, or file store is introduced.

**Testing**: Vitest unit and application tests; Supertest HTTP contract tests; Testcontainers PostgreSQL for current-version uniqueness, schedule conflict detection, roster completeness validation, atomic batch approval, version triggers, and audit atomicity; JSON-Schema tests for audit, academic-structure read, student-directory, and notification models; OpenAPI validation; Playwright for keyboard, focus, state, responsive, and text-enlargement journeys.

**Target Platform**: Linux container runtime for the API; managed PostgreSQL 16 in deployment; developer machines via Docker Compose. Supported browsers are school-approved desktop and tablet browsers adhering to WCAG 2.2 AA accessibility standards.

**Project Type**: Web application (REST API + SPA) delivered as the npm-workspaces modular monolith.

**Performance Goals**: Single-assessment read and summary p95 ≤ 300 ms; class marks entry and draft save p95 ≤ 400 ms; schedule conflict and calendar validation p95 ≤ 400 ms; batch approval/rejection including audit p95 ≤ 500 ms; student marks portal query p95 ≤ 300 ms.

**Constraints**:
- No final result or report-card generation (`ACD-09`), attendance (`ACD-05`), fee management, or finance logic is introduced.
- Examination setup and scheduling require Active academic session and published academic calendar dates. Scheduling on non-working days or holidays is blocked.
- Room and time slot conflicts (and class section time overlaps) are detected across both Exam Papers and Test Sessions (unified conflict detection).
- Marks entry requires an active class roster. Every student registered in the active class roster must have a valid numeric score (0 to Maximum Marks) or an explicit status flag (`Absent` or `Exempt` with optional note). Incomplete batches can be saved as `Draft` but cannot be submitted for approval.
- Approvers must approve or reject marks batches as a single atomic unit. Selective per-record approval is not supported.
- `Absent` counts as 0 score and failing; `Exempt` excludes the paper entirely from pass/fail determination, class averages, pass rates, and score aggregates, requiring a mandatory justification note.
- Approved marks are hidden from students until explicitly published via a separate `Publish Results` action (`marks:publish`).
- All state changes and their audit events commit in one atomic transaction.

**Scale/Scope**: Planning assumption per school branch: ≤ 10 academic sessions of history, ≤ 50 examination events per session, ≤ 300 exam papers, ≤ 500 test sessions, ≤ 2,000 offerings, ≤ 5,000 students.

## Constitution Check

*GATE: evaluated before Phase 0 research and re-evaluated after Phase 1 design.*

| Principle | Pre-research gate | Evidence / planned enforcement |
|---|---|---|
| I. Requirements authority and traceability | PASS | Behavior maps only to ACD-06, ACD-08, ACD-10 and named upstream inputs (`TCH-04`, `STU-02`). Every route, field, transition, and test cites an FR or SC; report-card generation (`ACD-09`) remains excluded. |
| II. Module ownership and separation | PASS | `exams-marks` owns examination events, exam papers, test sessions, marks batches, student mark records, and mark versions. Academic structure owns sessions, offerings, and calendar; student directory owns identity and membership; audit owns persistence. One-way read ports only. |
| III. Least-privilege access control | PASS | Eight independent capability slots (`exam:setup`, `test_session:manage`, `marks:entry`, `marks:submit`, `marks:approve`, `marks:correct`, `marks:publish`, `marks:view`), deny-by-default. |
| IV. Authentication and authorization enforcement | PASS | Authenticated principal on every route; server-side guard re-checks capability, school context, and target. |
| V. Privacy and secure data handling | PASS | Only student identifier, assessment context, approved/published scores, and status flags cross the boundary. Allowlisted responses, `no-store`, no unapproved/unpublished student data exposure. |
| VI. Immutable auditability and historical integrity | PASS | Append-only audit in the same transaction for every setup change, session activation, draft save, submission, approval, rejection, correction, and publication. Rejected and superseded records are preserved; no delete path exists. |
| VII. Validation and duplicate prevention | PASS | Zod boundary validation plus partial unique index for current mark versions, schedule conflict guards, roster completeness checks, and concurrency tests. |
| VIII. Test-first verification | PASS | Unit tests for score validation, aggregation, conflict detection; integration tests with real PostgreSQL for constraints and atomicity; authorization matrix; contract tests; Playwright journeys. |
| IX. Reliability, recovery, observability | PASS | One transaction per command; fail-closed dependency reads with safe codes; structured logs carry correlation ids; encrypted backup/restore covers new tables. |
| X. Accessible, localizable interfaces | PASS | Keyboard-operable setup, entry, approval, publication, and viewing journeys; visible focus; WCAG 2.2 AA contrast; externalized strings. |

No gate fails. No exception is required.

## Design Overview

### Component ownership

| Component | Accountable owner | Owns | Explicitly does not own |
|---|---|---|---|
| `exams-marks` domain | Exams & Marks lead (Backend) | Examination event setup, exam paper scheduling, test sessions, marks validation, draft/submit rules, approval/rejection batch logic, versioned corrections, publish workflow | Final report-card generation, attendance records, academic structure definitions |
| `exams-marks` application | Exams & Marks lead (Backend) | Command and query handlers for setup, scheduling, test sessions, marks entry, batch submission, approval, correction, publication | UI rendering, database migration files execution |
| `exams-marks` API | Exams & Marks lead (Backend) | Versioned REST endpoints, DTOs, Zod validation, Problem Details, `no-store` headers | Business rule logic |
| `exams-marks` UI | Exams & Marks lead (Frontend) | Exam calendar/schedule UI, test session management, marks entry grid, approval dashboard, publish dialog, student viewing portal | Core business calculations |
| existing `academic-structure` read port | Academic Structure owner | Session window/status, offerings, classes, working calendar | Assessment definitions, marks |
| existing `student-directory` read port | Student Records owner | Student identity, active class roster membership | Marks entries, approvals |
| existing `notification` port | Communication owner | Notification delivery for assessment schedules and mark approvals/publications | Assessment business logic |
| existing `authorization` | Identity and access owner | Capability decisions | Capability definitions |
| existing `audit` | Security and audit owner | Append-only audit event persistence | Assessment state transitions |

### Core domain rules

1. **Examination Setup & Scheduling (ACD-06):** Formal examination events group exam papers by session, title, description, and date range. Each exam paper defines subject, target session-class offerings, date, time slot, duration, venue/room, maximum marks (> 0), and passing threshold (> 0 and <= max marks). Automated validation blocks setup on non-working days/holidays and detects room/class-time slot overlaps across both Exam Papers and Test Sessions (unified conflict detection). Publishing locks paper setup parameters.
2. **Test Sessions (ACD-10):** Single-subject or routine continuous assessments defined by title, test category, session-class offering, subject, test date, max marks, passing threshold, topic, and status (`Draft`, `Active`, `Completed`, `Cancelled`, `Archived`). Transitioning to `Completed` closes the marks entry window without auto-submitting.
3. **Marks Validation & Draft Management (ACD-08):** Teachers enter numeric scores (0 to Maximum Marks) or status flags (`Absent`, `Exempt` with mandatory note). Blanks or unflagged roster entries are rejected at submission time. Incomplete batches can be saved as `Draft`.
4. **Approval & Publication Workflow (ACD-08):** Approvers review and approve or reject marks batches as a single atomic unit. Approved records lock against direct editing. Approved marks remain hidden from students until an authorized publisher explicitly executes `Publish Results` (`marks:publish`). Post-approval corrections require audit justification and create versioned records (`mark_record_version`).

## Execution Phases

### Phase 0: Outline & Research
- Create `specs/008-exams-marks-test-sessions/research.md` documenting key technical decisions, validation strategies for unified schedule conflicts, batch locking, and versioning.

### Phase 1: Design & Contracts
- Create `specs/008-exams-marks-test-sessions/data-model.md` specifying entities (`ExaminationEvent`, `ExamPaper`, `TestSession`, `MarksBatch`, `StudentMarkRecord`, `MarkRecordVersion`) and state transitions.
- Create OpenAPI contracts and JSON schemas under `specs/008-exams-marks-test-sessions/contracts/`.
- Create `specs/008-exams-marks-test-sessions/quickstart.md` documenting end-to-end validation flows.
