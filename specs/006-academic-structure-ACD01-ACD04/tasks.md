# Tasks: Academic Structure and Calendar Planning

**Input**: Design documents from `/specs/006-academic-structure/`

**Prerequisites**: `plan.md`, `spec.md`, `research.md`, `data-model.md`, `contracts/`, `quickstart.md`

**Tests**: REQUIRED. This is a TDD task list: write each test first, run it and confirm it fails for the intended reason (missing route, missing constraint, wrong code, wrong derivation), then implement the smallest change that passes. Test tasks open every phase.

**Organization**: Tasks are grouped by user story. Story labels map to `spec.md` priorities P1–P4 and to ACD-01–ACD-04. The feature is one `academic-structure` module in the existing npm-workspaces modular monolith with one forward-only migration; it adds no second store, no cache, no queue, and no new role or permission definition.

**Scope gate**: Only ACD-01 (Structure & Planning), ACD-02 (Sessions, classes, academic calendars), ACD-03 (Assign teacher to classes), and ACD-04 (Working days, holidays) are in scope. No timetable, period, subject, section, room, attendance, examination, mark, result, report card, test session, enrollment, promotion, or teacher-profile surface may be created.

## Format: `[ID] [P?] [Story] Description`

- **[P]**: Can run in parallel at that point because it uses a different file and has no incomplete dependency.
- **[Story]**: `[US1]`, `[US2]`, `[US3]`, or `[US4]`; Setup, Foundational, and Polish tasks carry no story label.
- Every task names an exact repository path. Requirement citations use `spec.md` FR/SC ids; `(ACD-0x)` marks the source requirement group.

## Path Conventions

- Backend: `backend/src/academic-structure/` (api, application, domain, adapters, persistence), `backend/prisma/`, `backend/test/`
- Frontend: `frontend/src/features/academic-structure/`, `frontend/src/app/`, `frontend/src/i18n/`, `frontend/e2e/`
- Contracts stay authoritative in `specs/006-academic-structure/contracts/`; no generated copy is committed as truth
- Documentation and release evidence: `docs/` and `docs/verification/`

---

## Phase 1: Setup (Shared Infrastructure)

**Purpose**: Create the feature module shell, schema source of truth, test runners, harnesses, fixture scaffolding, and externalized strings.

- [ ] T001 Create the `academic-structure` module skeleton, public export boundary, and empty provider array in `backend/src/academic-structure/academic-structure.module.ts` (FR-001–FR-045 enabling; Constitution II)
- [ ] T002 [P] Add the eight owned Prisma models, three enums, relation fields, and `@@map`/`@@index` declarations matching `data-model.md` in `backend/prisma/schema.prisma` (FR-006, FR-011, FR-016, FR-019, FR-027)
- [ ] T003 [P] Configure Vitest projects, path aliases, 30 s integration timeout, and serialized concurrency suite execution in `backend/vitest.config.ts` (FR-036; SC-002; Constitution VIII)
- [ ] T004 [P] Configure Playwright Chromium projects for 320×568, 360×640, 768×1024, 1024×800, 1280×900 and 1440×900 viewports, breakpoint checks at 480/768/1024 px, 200% text enlargement and 400% reflow runs, trace capture, and axe integration in `frontend/playwright.config.ts` (FR-042, FR-043; SC-012)
- [ ] T005 [P] Create the externalized Academic Structure English resource skeleton for states, lifecycle labels, calendar, assignment, conflict, and accessibility text in `frontend/src/i18n/academic-structure.en.json` (FR-044; Constitution X)
- [ ] T006 [P] Create JSON Schema 2020-12 and OpenAPI 3.1 validation helpers plus shared validators for inclusive ranges, ISO weekdays, reason lengths, and closed-object rejection in `backend/test/contract/contract-test-utils.ts` (FR-040; plan "Contracts")
- [ ] T007 [P] Create the deterministic fixture manifest covering all quickstart principals, one primary context plus one other context, eligible/ineligible/unlinked/ambiguous teachers, and fault modes in `backend/test/fixtures/academic-structure/manifest.json` (FR-002, FR-033, FR-036; SC-008, SC-014)
- [ ] T008 [P] Create the fixture seeder for 10 sessions, 200 classes, 2,000 assignments, 500 holidays, revision histories, and settings `Asia/Karachi` with fixed school-local dates in `backend/test/fixtures/academic-structure/seed.ts` (SC-014; plan "Scale/Scope")
- [ ] T009 [P] Create the development token issuance helper that prints a bearer token for `$TOKEN_VIEWER`, `$TOKEN_STRUCTURE`, `$TOKEN_CALENDAR`, `$TOKEN_PUBLISHER`, `$TOKEN_ASSIGN`, `$TOKEN_LIFECYCLE`, `$TOKEN_TEACHER`, `$TOKEN_NONE`, and `$TOKEN_OTHER_CONTEXT` in `backend/test/fixtures/academic-structure/issue-token.ts` (FR-002, FR-003; SC-008)
- [ ] T010 [P] Create the Testcontainers PostgreSQL 16 harness that applies `btree_gist` and every migration before each suite in `backend/test/support/postgres-container.ts` (FR-036; SC-002, SC-005, SC-006)
- [ ] T011 [P] Create the capability and principal harness that issues authenticated requests with any subset of the seven academic capabilities and asserts deny-by-default in `backend/test/support/authorization-harness.ts` (FR-002–FR-004; SC-008)
- [ ] T012 Add backend scripts `db:migrate`, `seed:academic-structure-fixtures`, `token`, `test:academic-structure`, `test:scale`, and `academics:reconcile-eligibility` in `backend/package.json` (FR-032, FR-036; plan "API surface")
- [ ] T013 Add frontend scripts for dev, Academic Structure E2E, and focused Playwright runs in `frontend/package.json` (FR-042; SC-012)
- [ ] T014 [P] Implement dependency-mode selection with a production refusal of fixture adapters and no fallback path in `backend/src/academic-structure/adapters/dependency-fixture-mode.ts` (FR-027, FR-032, FR-033; plan "Known dependency gaps"; Constitution IX)

**Checkpoint**: Module shell, schema source, harnesses, fixtures, and scripts exist; no product behavior yet.

---

## Phase 2: Foundational (Blocking Prerequisites)

**Purpose**: Prove and implement the shared database truths, domain primitives, dependency adapters, capability guard, error contract, transaction/audit boundary, and fixtures every story depends on.

**⚠️ CRITICAL**: No user-story phase may start until this phase is complete.

### Foundational Tests

> **NOTE: Write these tests FIRST, ensure they FAIL for the intended reason.**

- [ ] T015 [P] Write failing contract tests proving `academic-structure.openapi.yaml` declares every path and operation (26 paths, 36 operations) with `additionalProperties: false` on every request and response object, the `Cache-Control: no-store` response header, Problem Details `required: [type, title, status, code, correlationId]`, and error codes limited to the safe set, and that the audit-event, settings-read, and teacher-directory schemas validate closed objects with `contractVersion` `"1.0"` in `backend/test/contract/contract-artifacts.spec.ts` (FR-006, FR-019, FR-027, FR-038; plan "Contracts")
- [ ] T016 [P] Write failing unit tests for NFKC normalization, trimming, internal-whitespace collapse, case folding, whitespace-only rejection, and code length bounds of 40 characters in `backend/test/unit/code-normalization.spec.ts` (FR-007, FR-012, FR-035; SC-003)
- [ ] T017 [P] Write failing unit tests for inclusive `daterange` overlap: identical ranges, shared start or end boundary, containing ranges, adjacent non-overlapping ranges, zero-length one-day ranges, and reversed input rejection in `backend/test/unit/date-range.spec.ts` (FR-008, FR-020, FR-028; SC-002)
- [ ] T018 [P] Write failing unit tests for working-date derivation across session start/end boundaries, each selected ISO weekday, unselected weekend days, one-day holiday, multi-day holiday, holiday spanning a weekend, holiday on a non-working weekday, and `affectsWorkingCount` in `backend/test/unit/working-date-derivation.spec.ts` (FR-018, FR-022; SC-004)
- [ ] T019 [P] Write failing unit tests for derived assignment lifecycle at `local_date` equal to `effective_from - 1`, `effective_from`, `effective_to`, `effective_to + 1`, after an early `ended_on`, and for any `cancelled_at` in `backend/test/unit/assignment-lifecycle.spec.ts` (FR-031, FR-034; SC-007)
- [ ] T020 [P] Write failing unit tests proving the school-local date comes only from the settings `timeZone`, that UTC, server-local, and browser dates are never substituted, and that resolution failure raises `settings_unavailable` in `backend/test/unit/school-local-date.spec.ts` (FR-010, FR-031; R16)
- [ ] T021 [P] Write failing unit tests for safe reason codes, blank rejection, trimming, and the 1–500 character bound on `endReason` and `cancelReason` in `backend/test/unit/reason-codes.spec.ts` (FR-031, FR-035, FR-040)

### Database Truth: Migration, Constraints, and Triggers

- [ ] T022 Create `0006_academic_structure` with `CREATE EXTENSION IF NOT EXISTS btree_gist`, the `academic_session_status`, `academic_class_status`, and `calendar_revision_status` enums, and all eight tables with every named CHECK, UNIQUE, composite foreign key, partial unique index, exclusion constraint, and index from `data-model.md` §3 and §8 in `backend/prisma/migrations/0006_academic_structure/migration.sql` (FR-006–FR-016, FR-027–FR-029; SC-002, SC-003, SC-005, SC-006)
- [ ] T023 Add the guard and validation trigger functions `academic_session_guard`, `academic_class_guard`, `session_class_offering_guard`, `academic_calendar_guard`, `academic_calendar_revision_guard`, `academic_calendar_revision_validate_publish`, `academic_working_weekday_guard`, `academic_holiday_guard`, and `teacher_assignment_guard` with their `BEFORE INSERT/UPDATE/DELETE` attachments in `backend/prisma/migrations/0006_academic_structure/migration.sql` (FR-007, FR-010, FR-011, FR-017, FR-020, FR-024, FR-031, FR-037)
- [ ] T024 Write and run failing-then-passing constraint tests at raw SQL level for inclusive session overlap including a shared boundary date and an overlap against a Closed or Archived session, one Active session per context, one Draft and one current Published revision per calendar with `UNIQUE (calendar_id, version_no)`, normalized-code uniqueness across archived and inactive rows, holiday exact and partial overlap rejection with adjacent ranges allowed, `CHECK` rejection of reversed dates and blank code/name, live assignment overlap with the early-end range shrink and `cancelled_at` exclusion, trigger rejection of published-revision mutation and assignment recorded-column edits, and rejection of hard deletion of used records in `backend/test/integration/schema-constraints.integration.spec.ts` (FR-008, FR-009, FR-011, FR-012, FR-021, FR-024, FR-029, FR-031, FR-037; SC-002, SC-005, SC-006, SC-007)

### Foundational Domain, Persistence, and Adapters

- [ ] T025 [P] Implement the shared code normalizer and duplicate-detection helper in `backend/src/academic-structure/domain/code-normalization.ts` (FR-007, FR-012)
- [ ] T026 [P] Implement inclusive date-range parsing, ordering checks, overlap detection, and in-range containment with named conflict output in `backend/src/academic-structure/domain/date-range.ts` (FR-008, FR-020, FR-028)
- [ ] T027 [P] Implement the pure working-date function, per-range counting, `affectsWorkingCount`, and ISO weekday mapping in `backend/src/academic-structure/domain/working-dates.ts` (FR-018, FR-022, FR-023)
- [ ] T028 [P] Implement assignment lifecycle derivation, `isCurrent`, and the current/future filter from the school-local date in `backend/src/academic-structure/domain/assignment-lifecycle.ts` (FR-031, FR-033, FR-034)
- [ ] T029 [P] Implement allowed session, class, offering, and revision transitions plus activation/close prerequisite predicates in `backend/src/academic-structure/domain/lifecycle-rules.ts` (FR-010, FR-011, FR-014, FR-017, FR-024)
- [ ] T030 [P] Implement the safe reason-code catalog, mapping of PostgreSQL constraint and trigger names to those codes, and reason validation in `backend/src/academic-structure/domain/reason-codes.ts` (FR-005, FR-035, FR-040)
- [ ] T031 [P] Implement Prisma error translation for `23P01` overlap, `23505` uniqueness, `23514` check, and trigger-raised codes into `session_overlap`, `duplicate_code`, `active_session_exists`, `holiday_overlap`, `assignment_overlap`, `draft_revision_exists`, and `invalid_state_transition` in `backend/src/academic-structure/persistence/prisma-error-map.ts` (FR-036, FR-040)
- [ ] T032 [P] Implement the unit-of-work helper that runs a state change and its audit event in one transaction, rolls back on audit failure, and returns `audit_unavailable` in `backend/src/academic-structure/persistence/unit-of-work.ts` (FR-038, FR-039; SC-009, SC-010)
- [ ] T033 [P] Implement the settings-read adapter returning `timeZone`, `locale`, `dateFormat`, and `asOf`, failing closed with `settings_unavailable`, and never caching a time zone in `backend/src/academic-structure/adapters/settings-read.adapter.ts` (FR-010; R16)
- [ ] T034 [P] Implement the teacher-directory adapter for `getTeacherEligibility`, `resolveTeacherAccount` (`linked`, `not_linked`, `ambiguous`), and the eligibility change subscription, failing closed with `teacher_eligibility_unavailable` and `teacher_link_unavailable` in `backend/src/academic-structure/adapters/teacher-directory.adapter.ts` (FR-027, FR-032, FR-033; R11)
- [ ] T035 [P] Implement the append-only audit writer adapter that emits one event per action with actor, action, server time, context, target, outcome, safe reason code, correlation id, and privacy-minimized before/after snapshots in `backend/src/academic-structure/adapters/audit-writer.adapter.ts` (FR-005, FR-038; SC-009)
- [ ] T036 [P] Implement the deny-by-default capability guard that resolves the authenticated principal, active school context, and exactly one required capability slot per route in `backend/src/academic-structure/api/academic-capability.guard.ts` (FR-002, FR-004)
- [ ] T037 [P] Implement the optimistic-concurrency guard that requires and compares `version` on session, class, and revision mutations and returns `409 stale_version` in `backend/src/academic-structure/api/version.guard.ts` (FR-036; plan "API surface")
- [ ] T038 [P] Implement the `Cache-Control: no-store` interceptor for every `/academic` response in `backend/src/academic-structure/api/no-store.interceptor.ts` (FR-045; plan Constraints "private and uncached"; Constitution V)
- [ ] T039 [P] Implement shared pagination parameters `page` and `pageSize` (1–100, default 25) with stable ordering in `backend/src/academic-structure/api/dto/pagination.dto.ts` (FR-036; plan "API surface")
- [ ] T040 [P] Implement Problem Details mapping with the safe code, `correlationId`, `errors[]` field list, and `conflicts[]` record list, and no record details on denial in `backend/src/academic-structure/api/academic-problem-details.ts` (FR-005, FR-040)
- [ ] T041 [P] Implement the command context that carries actor, context, correlation id, resolved school-local date, and resolved capabilities into one use-case call in `backend/src/academic-structure/application/command-context.ts` (FR-004, FR-039)

### Foundational Verification and Wiring

- [ ] T042 [P] Write failing authorization tests proving unauthenticated `401`, missing-capability `403`, other-context denial, denial leaves no state, denial reveals no record, and a mid-session revocation is re-checked on the next request in `backend/test/authorization/guard-default-deny.spec.ts` (FR-002, FR-004, FR-005; SC-008)
- [ ] T043 [P] Write failing audit tests injecting a writer failure during create and lifecycle commands, proving `503 audit_unavailable`, full rollback, one denial event per denial, and exactly one event per accepted change in `backend/test/audit/audit-atomicity.audit.spec.ts` (FR-038, FR-039; SC-009, SC-010)
- [ ] T044 [P] Write failing dependency-failure tests proving `settings_unavailable` for date-sensitive routes, `teacher_eligibility_unavailable` for assignment creation, and full recovery on retry with no partial state in `backend/test/integration/dependency-failure.integration.spec.ts` (FR-039; SC-010)
- [ ] T045 Register adapters, interaction guards, the no-store interceptor, and the problem-details filter in `backend/src/academic-structure/academic-structure.module.ts` (FR-002–FR-004, FR-038)

**Checkpoint**: Database truths, domain primitives, adapters, guard, error contract, and transaction boundary pass; user stories may begin in parallel.

---

## Phase 3: User Story 1 - Plan Sessions and Classes (Priority: P1) 🎯 MVP

**Source**: ACD-01, ACD-02 (structure). **Goal**: An authorized structure planner creates a dated, uniquely coded Draft session, maintains reusable classes, and offers classes in that session, with duplicate codes, overlapping sessions, and duplicate offerings rejected without partial state.

**Independent Test**: Create a Draft session, create three classes, offer them in the session, and read the structure back — with duplicate code, case/whitespace variant, shared-boundary overlap, reversed dates, and duplicate offering attempts each rejected and naming the conflicting record.

### Tests for User Story 1 ⚠️

> **NOTE: Write these tests FIRST, ensure they FAIL before implementation.**

- [ ] T046 [P] [US1] Write failing integration tests for `POST/GET/PATCH /academic/sessions` and `GET /academic/sessions/{sessionId}` covering default `draft` status, stable id, inclusive dates, one-day sessions, reversed-date `400`, blank code/name `400`, duplicate normalized code `409 duplicate_code` naming the existing session, shared-boundary, contained, and Closed-or-Archived overlap `409 session_overlap` naming the conflicting session, adjacent next-day acceptance, codeLocked/name edit windows, and no partial row after every rejection in `backend/test/integration/session-structure.integration.spec.ts` (FR-006–FR-008, FR-035, FR-040; SC-002, SC-003)
- [ ] T047 [P] [US1] Write failing concurrency tests for two identical normalized session codes, two overlapping sessions inserted simultaneously, two identical class codes, and two identical `(sessionId, classId)` offerings, asserting at most one accepted row and a `409` with no partial state in `backend/test/concurrency/structure-concurrency.integration.spec.ts` (FR-036; SC-003)
- [ ] T048 [P] [US1] Write failing integration tests for `POST/GET/PATCH /academic/classes`, `POST /classes/{classId}/inactivate`, `/reactivate`, `/archive`, class-code uniqueness across Active/Inactive/Archived, `codeLocked` false before the first offering, code edit `409 code_locked` after it, name edit permitted until Archived, and every pre-offering lifecycle transition in `backend/test/integration/class-structure.integration.spec.ts` (FR-011, FR-012, FR-035; SC-003)
- [ ] T049 [P] [US1] Write failing integration tests for `GET/POST /academic/sessions/{sessionId}/offerings` and `DELETE .../offerings/{offeringId}` covering reusable-class identity (no class duplication), one offering per `(session, class)`, `409 offering_exists`, Inactive and Archived class rejection with `class_not_active`, Closed and Archived session rejection, soft removal with `removedAt`/`available: false`, removal keeping the row readable, and historical reference survival in `backend/test/integration/offerings.integration.spec.ts` (FR-013–FR-015; SC-003)
- [ ] T050 [P] [US1] Write failing authorization tests for session, class, and offering routes proving `academic.structure.view` reads, `academic.structure.manage` mutations, denial when only `academic.calendar.manage`, `academic.calendar.publish`, `academic.assignment.manage`, `academic.lifecycle.manage`, or `academic.assignment.own.view` is held, other-context denial, and no record disclosure in any denial body in `backend/test/authorization/structure-authorization.spec.ts` (FR-002–FR-005; SC-008)
- [ ] T051 [P] [US1] Write failing audit tests for `academic.session.created/updated`, `academic.class.created/updated/inactivated/reactivated/archived`, `academic.offering.added/removed`, plus rejected duplicate and overlapping attempts, asserting one correlated event each, snapshot keys limited to ids/codes/names/dates/statuses, and no teacher or personal data in `backend/test/audit/structure.audit.spec.ts` (FR-038; SC-009)
- [ ] T052 [P] [US1] Write failing route-level contract tests for session, class, and offering requests and responses against `SessionSummary`, `SessionDetail`, `SessionPage`, `ClassSummary`, `ClassDetail`, `ClassPage`, `Offering`, `OfferingCreateRequest`, unknown-field rejection, `Cache-Control: no-store`, `pageSize` bounds, and `Location` on create in `backend/test/contract/structure-routes.contract.spec.ts` (FR-006, FR-011, FR-013; plan "Contracts"; Constitution V)
- [ ] T053 [P] [US1] Write failing Playwright tests for creating a Draft session, editing it, attempting duplicate code and shared-boundary overlap, reading the named conflict, keyboard-only operation with visible focus, text-distinguished status labels, and the unique code visible wherever a repeated session name could be ambiguous in `frontend/e2e/academic-structure-sessions.spec.ts` (FR-040, FR-041, FR-042; SC-012)
- [ ] T054 [P] [US1] Write failing Playwright tests for creating classes, inactivating and reactivating, offering a class in a session, offering the same pair twice, attempting to offer an Inactive class, and checking that the unique code stays visible wherever a repeated class name could be ambiguous in `frontend/e2e/academic-structure-classes.spec.ts` (FR-011, FR-013, FR-014; SC-012)

### Implementation for User Story 1

- [ ] T055 [P] [US1] Implement the session repository with normalized-code lookup, inclusive overlap diagnostics, paginated stable-ordered listing, and version-checked updates in `backend/src/academic-structure/persistence/session.repository.ts` (FR-006–FR-008)
- [ ] T056 [P] [US1] Implement the class repository with normalized-code lookup, `codeLocked` derivation from any offering row, and paginated listing in `backend/src/academic-structure/persistence/class.repository.ts` (FR-011, FR-012)
- [ ] T057 [P] [US1] Implement the offering repository with pair lookup, availability derivation, soft removal, and offering counts in `backend/src/academic-structure/persistence/offering.repository.ts` (FR-013–FR-015)
- [ ] T058 [US1] Implement session use cases (create, list, detail, update) with normalization, overlap naming, draft-only edit windows, and transactional audit in `backend/src/academic-structure/application/session.service.ts` (FR-006–FR-008, FR-038)
- [ ] T059 [US1] Implement class use cases (create, list, detail, update, inactivate, reactivate, archive) with code lock at the first offering and blocked archival on a current or future offering in `backend/src/academic-structure/application/class.service.ts` (FR-011, FR-012, FR-038)
- [ ] T060 [US1] Implement offering use cases (add, list, remove) with Active class and Draft/Active session requirements, pair uniqueness, soft removal, and refusal to remove while a Planned or Active assignment references the offering (checked under `SELECT ... FOR UPDATE` on the offering row) in `backend/src/academic-structure/application/offering.service.ts` (FR-013–FR-015, FR-038)
- [ ] T061 [P] [US1] Implement session request and response DTOs with strict field allowlists, `version`, `offeringCount`, `activeOfferingCount`, and `currentRevisionId` in `backend/src/academic-structure/api/dto/session.dto.ts` (FR-006–FR-008, FR-010; plan "API surface")
- [ ] T062 [P] [US1] Implement class request and response DTOs with `codeLocked` and `offeringCount` in `backend/src/academic-structure/api/dto/class.dto.ts` (FR-011)
- [ ] T063 [P] [US1] Implement offering request and response DTOs with embedded class summary and `available` in `backend/src/academic-structure/api/dto/offering.dto.ts` (FR-013)
- [ ] T064 [US1] Implement `GET/POST /academic/sessions` and `GET/PATCH /sessions/{sessionId}` in `backend/src/academic-structure/api/sessions.controller.ts` (FR-006–FR-008)
- [ ] T065 [US1] Implement `/academic/classes` and the class lifecycle routes in `backend/src/academic-structure/api/classes.controller.ts` (FR-011, FR-012)
- [ ] T066 [US1] Implement `/academic/sessions/{sessionId}/offerings` reading and writing in `backend/src/academic-structure/api/session-offerings.controller.ts` (FR-013, FR-014)
- [ ] T067 [P] [US1] Implement the typed academic API client with Problem Details parsing, correlation id surfacing, and no private-response persistence in `frontend/src/features/academic-structure/hooks/academic-api-client.ts` (FR-040, FR-045)
- [ ] T068 [P] [US1] Implement the TanStack Query session hooks with version carry-through and `409 stale_version` handling in `frontend/src/features/academic-structure/hooks/use-sessions.ts` (FR-036, FR-040)
- [ ] T069 [P] [US1] Implement the class and offering query and mutation hooks in `frontend/src/features/academic-structure/hooks/use-classes.ts` and `frontend/src/features/academic-structure/hooks/use-offerings.ts` (FR-011–FR-014)
- [ ] T070 [P] [US1] Implement the conflict panel that lists each named conflicting record and preserves non-conflicting input, plus the explicit empty/unavailable/conflict/success state panel, in `frontend/src/features/academic-structure/components/conflict-panel.tsx` and `frontend/src/features/academic-structure/components/state-panel.tsx` (FR-040, FR-041, FR-045)
- [ ] T071 [P] [US1] Implement the session list and create/edit form with associated field errors, visible status text, and the unique code kept visible wherever a repeated display name could be ambiguous in `frontend/src/features/academic-structure/pages/sessions-page.tsx` (FR-041, FR-042)
- [ ] T072 [P] [US1] Implement the class list and create/edit form with `codeLocked` explanation, lifecycle actions, and the unique code kept visible wherever a repeated display name could be ambiguous in `frontend/src/features/academic-structure/pages/classes-page.tsx` (FR-011, FR-041)
- [ ] T073 [US1] Implement the session detail page with the offering picker, removal confirmation, and removed-offering history in `frontend/src/features/academic-structure/pages/session-detail-page.tsx` (FR-013–FR-015)
- [ ] T074 [US1] Register the structure routes `/academic/sessions`, `/academic/sessions/:sessionId`, and `/academic/classes` behind the capability boundary in `frontend/src/app/academic-routes.tsx` (FR-002, FR-004)
- [ ] T075 [US1] Add US1 externalized strings for session, class, and offering forms, conflicts, and status labels in `frontend/src/i18n/academic-structure.en.json` (FR-041, FR-044)
- [ ] T076 [US1] Register structure controllers, services, and repositories in `backend/src/academic-structure/academic-structure.module.ts` (FR-002–FR-014)

**Checkpoint**: User Story 1 is independently functional and testable. Validate the MVP before continuing.

---

## Phase 4: User Story 2 - Publish Working Days and Holidays (Priority: P2)

**Source**: ACD-02, ACD-04. **Goal**: An authorized calendar planner defines recurring working weekdays and dated holidays in a Draft revision, previews the derived working dates, and an authorized publisher publishes the revision while every earlier revision remains immutable history.

**Independent Test**: For one Draft session, create a revision, select Monday–Friday, add a weekday holiday, a multi-day holiday, and a weekend-only holiday, publish, and verify working dates and counts at every boundary case — then create a new Draft and confirm the prior Published revision is unchanged.

**Depends on**: US1 offering and session data existing for the fixture path; the calendar module itself adds no structure rule.

### Tests for User Story 2 ⚠️

- [ ] T077 [P] [US2] Write failing integration tests for `GET /sessions/{sessionId}/calendar`, `POST/GET/DELETE .../calendar/revisions` including exactly-one-calendar creation with the session, copy-forward of the current Published weekdays and holidays, `basedOnRevisionId`, empty snapshot when nothing is published, `409 draft_revision_exists`, Draft discard cascading its weekday and holiday rows, and `409` on discarding a Published revision in `backend/test/integration/calendar-revisions.integration.spec.ts` (FR-016, FR-024, FR-025; SC-004)
- [ ] T078 [P] [US2] Write failing integration tests for `PUT .../working-weekdays` replacing the set atomically with `version` increment, duplicate weekday rejection, an empty set accepted for a Draft followed by a `409 missing_working_weekday` publish attempt, weekday changes in a Published revision returning `409 published_revision_immutable`, and closed-calendar rejection in `backend/test/integration/working-weekdays.integration.spec.ts` (FR-017, FR-025, FR-026)
- [ ] T079 [P] [US2] Write failing integration tests for holiday create/update/delete covering one-day holidays, reversed dates `400`, range starting before or ending after the session `409 holiday_outside_session`, exact duplicate `409 holiday_overlap` naming the existing holiday, partial overlap `409 holiday_overlap`, adjacent non-sharing ranges accepted, weekend-only holiday retained with `affectsWorkingCount: false`, updates comparing `version`, Draft-only mutation, and a revision or holiday id owned by another session or context rejected without disclosure in `backend/test/integration/holidays.integration.spec.ts` (FR-019–FR-022; SC-005)
- [ ] T080 [P] [US2] Write failing integration tests for `POST .../publish` covering at least one working weekday (`409 missing_working_weekday`), publication making the revision sole current Published, prior Published becoming `superseded` with `supersededByRevisionId`, `409` publish of an already Published revision, publication in a closed calendar, and `GET .../working-dates` returning `409 no_published_calendar` instead of exposing a Draft in `backend/test/integration/calendar-publish.integration.spec.ts` (FR-017, FR-024, FR-026; SC-004)
- [ ] T081 [P] [US2] Write failing integration and property-style tests for `GET .../calendar/preview` and `GET /sessions/{sessionId}/working-dates` proving a date is working only when inside the session, on a selected weekday, and not covered by a holiday, with correct `workingDateCount`, `nonWorkingDateCount`, sorted `workingDates`, `from`/`to` clipping, and holiday reasons in `backend/test/integration/working-dates.integration.spec.ts` (FR-018, FR-023; SC-004)
- [ ] T082 [P] [US2] Write failing concurrency tests for two simultaneous revision creates, two simultaneous publishes, two overlapping holiday inserts, and a weekday replacement racing publish, asserting one accepted outcome and `409` for the rest in `backend/test/concurrency/calendar-concurrency.integration.spec.ts` (FR-036; SC-005)
- [ ] T083 [P] [US2] Write failing authorization tests proving `academic.calendar.manage` covers Draft revisions, weekdays, holidays, and preview but never publish, `academic.calendar.publish` publishes without calendar-manage, structure-manage and assignment-manage cannot edit calendars, `academic.structure.view` reads the calendar and Published working dates, and a revision or holiday addressed under a session it does not belong to is denied without disclosure in `backend/test/authorization/calendar-authorization.spec.ts` (FR-003, FR-004; SC-008)
- [ ] T084 [P] [US2] Write failing audit tests for `academic.calendar.revision.created/discarded`, `academic.calendar.weekdays.changed`, `academic.calendar.holiday.added/updated/removed`, and `academic.calendar.published`, plus rejected overlap and publish attempts, asserting weekday and holiday data appear only as safe snapshot keys in `backend/test/audit/calendar.audit.spec.ts` (FR-038; SC-009)
- [ ] T085 [P] [US2] Write failing route-level contract tests for `CalendarView`, `CalendarRevisionSummary`, `CalendarRevisionDetail`, `WorkingWeekdaysRequest`, `HolidayCreateRequest`, `HolidayUpdateRequest`, `CalendarPreview`, and `WorkingDates`, including `uniqueItems` weekdays and the `workingDates` ordering in `backend/test/contract/calendar-routes.contract.spec.ts` (FR-023; plan "Contracts")
- [ ] T086 [P] [US2] Write failing Playwright tests for weekday selection, holiday add/edit/remove with conflict messages, preview rendering of working and non-working dates with reasons, publish confirmation, and keyboard-only completion in `frontend/e2e/academic-structure-calendar.spec.ts` (FR-023, FR-042; SC-004, SC-012)

### Implementation for User Story 2

- [ ] T087 [P] [US2] Implement the calendar repository that creates the single calendar with its session and derives `closedAt` from the session lifecycle in `backend/src/academic-structure/persistence/calendar.repository.ts` (FR-016, FR-026)
- [ ] T088 [P] [US2] Implement the revision repository with `version_no` allocation, Draft/Published/Totals lookup, copy-forward snapshot writes, and `SELECT ... FOR UPDATE` on the calendar row in `backend/src/academic-structure/persistence/calendar-revision.repository.ts` (FR-024, FR-025)
- [ ] T089 [P] [US2] Implement the holiday repository with revision-scoped lookup, conflict identity, and weekday-row replacement in `backend/src/academic-structure/persistence/holiday.repository.ts` (FR-019–FR-021)
- [ ] T090 [US2] Implement calendar revision use cases (create with copy-forward, list, detail, discard) with Draft-only mutation and transactional audit in `backend/src/academic-structure/application/calendar.service.ts` (FR-016, FR-025, FR-038)
- [ ] T091 [US2] Implement weekday replacement and holiday create/update/delete use cases with in-session bounds, overlap naming, and `version` increments in `backend/src/academic-structure/application/holiday.service.ts` (FR-017–FR-022, FR-038)
- [ ] T092 [US2] Implement the publish use case validating at least one working weekday, open calendar, and non-closed session, then superseding the prior current revision in one transaction with audit in `backend/src/academic-structure/application/calendar-publish.service.ts` (FR-017, FR-024, FR-026, FR-038)
- [ ] T093 [US2] Implement the working-dates and preview use cases returning sorted dates, counts, `affectsWorkingCount`, and the Published-only operational boundary in `backend/src/academic-structure/application/working-dates.service.ts` (FR-018, FR-023; SC-004)
- [ ] T094 [P] [US2] Implement calendar and revision DTOs with weekday enum names, holiday summaries, and counts in `backend/src/academic-structure/api/dto/calendar.dto.ts` (FR-023)
- [ ] T095 [P] [US2] Implement holiday request and response DTOs with `version`, `name`, `startsOn`, and `endsOn` in `backend/src/academic-structure/api/dto/holiday.dto.ts` (FR-019)
- [ ] T096 [US2] Implement `/academic/sessions/{sessionId}/calendar` plus revision, weekday, holiday, publish, and preview routes in `backend/src/academic-structure/api/calendar.controller.ts` (FR-016–FR-025)
- [ ] T097 [US2] Implement `/academic/sessions/{sessionId}/working-dates` as the stable read contract for later features in `backend/src/academic-structure/api/working-dates.controller.ts` (FR-018, FR-023)
- [ ] T098 [P] [US2] Implement calendar, revision, weekday, and holiday query and mutation hooks with per-revision version tracking in `frontend/src/features/academic-structure/hooks/use-calendar.ts` (FR-040, FR-045)
- [ ] T099 [P] [US2] Implement the weekday selector with checkbox group semantics, programmatic labels, and error association in `frontend/src/features/academic-structure/components/weekday-selector.tsx` (FR-042)
- [ ] T100 [P] [US2] Implement the holiday editor with add/edit/remove, named conflicts, and non-working-weekday explanation in `frontend/src/features/academic-structure/components/holiday-editor.tsx` (FR-021, FR-022, FR-040)
- [ ] T101 [P] [US2] Implement the calendar preview that shows session bounds, selected weekdays, each holiday with its reason, and working/non-working counts in `frontend/src/features/academic-structure/components/calendar-preview.tsx` (FR-023, FR-045)
- [ ] T102 [US2] Implement the calendar editor page combining Draft state, preview, publish action, and superseded history in `frontend/src/features/academic-structure/pages/calendar-editor-page.tsx` (FR-024, FR-025)
- [ ] T103 [US2] Add US2 externalized strings for weekdays, holidays, preview, publish, and calendar history in `frontend/src/i18n/academic-structure.en.json` (FR-044)
- [ ] T104 [US2] Register calendar controllers, services, and repositories in `backend/src/academic-structure/academic-structure.module.ts` (FR-016–FR-025)

**Checkpoint**: User Stories 1 and 2 work independently; working dates come only from the Published revision.

---

## Phase 5: User Story 3 - Assign Teachers to Session Classes (Priority: P3)

**Source**: ACD-03. **Goal**: An authorized assignment manager assigns one existing eligible teacher to an offered class for in-session dates, sees overlapping assignments for the same teacher and offering rejected, ends or cancels with a reason, and an assigned teacher sees only their own current and future assignments.

**Independent Test**: Assign an eligible teacher, attempt exact and partial overlaps, assign a second teacher to the same class and the first teacher to another class, end then re-assign after the early end, cancel a future assignment, and verify the teacher's own view plus preserved history.

**Depends on**: US1 for offerings and sessions. US2 is not required for assignment creation.

### Tests for User Story 3 ⚠️

- [ ] T105 [P] [US3] Write failing integration tests for `POST/GET /academic/assignments` and `GET /academic/assignments/{assignmentId}` covering in-session bounds, creation-time offering availability (class Active, offering not removed, session Draft or Active), reversed dates `400`, `409` for a Closed or Archived session and an Inactive class, offering removal returning `409` with the blocking assignment named while a Planned or Active assignment exists and succeeding only after cancel or end, class-summary context, derived `lifecycle` and `isCurrent`, and `localDate` echoing in `AssignmentPage` in `backend/test/integration/assignments.integration.spec.ts` (FR-027, FR-028, FR-030, FR-032; SC-006)
- [ ] T106 [P] [US3] Write failing integration tests for assignment overlap: exact duplicate `409 assignment_overlap` naming the conflicting assignment, partial overlap, containment, shared single boundary date, non-overlapping later range accepted after an early end, different teachers on one offering accepted, same teacher on different offered classes accepted, and a naturally ended record still occupying its recorded range in `backend/test/integration/assignment-overlap.integration.spec.ts` (FR-029, FR-030; SC-006)
- [ ] T107 [P] [US3] Write failing concurrency tests for two identical assignment creates, overlapping assignment creates, assignment creation racing offering removal, and creation racing an eligibility-loss batch, asserting the advisory lock serializes them and no live overlap exists afterward in `backend/test/concurrency/assignment-concurrency.integration.spec.ts` (FR-029, FR-032, FR-036; SC-006)
- [ ] T108 [P] [US3] Write failing integration tests for `POST .../end` and `.../cancel` covering end allowed only when Active, `effectiveEndDate` before the school-local date rejected, `effectiveEndDate` beyond `effectiveTo` rejected, blank or overlength reason `409 reason_required`/`400`, cancel allowed only when Planned, cancel of an Ended assignment `409 invalid_state_transition`, recorded period and identity unchanged, and both records distinguishable after recreate in `backend/test/integration/assignment-transitions.integration.spec.ts` (FR-031, FR-035; SC-007)
- [ ] T109 [P] [US3] Write failing integration tests for eligibility loss: `effectiveOn <= effectiveFrom` cancels with `teacher_ineligible`, a loss inside an Active range ends with `endedOn = effectiveOn`, an assignment ended earlier is unchanged, terminal records are unchanged, replay produces zero additional state and zero additional audit events, new assignments are blocked with `409 teacher_ineligible`, and an eligible-again change reopens creation without editing history in `backend/test/integration/eligibility-reconciliation.integration.spec.ts` (FR-032; R11)
- [ ] T110 [P] [US3] Write failing integration tests for `GET /academic/me/assignments` proving own current and future assignments only, ended and cancelled history absent, `not_linked` and `ambiguous` links denied with `403 teacher_link_unavailable` and no record detail, an unreachable directory returning `503 teacher_directory_unavailable`, no other teacher identifier or class appears, `teacherId` query or body tampering has no effect, and the administrative list still shows full history in `backend/test/integration/teacher-self-service.integration.spec.ts` (FR-033; SC-008)
- [ ] T111 [P] [US3] Write failing authorization tests proving assignment mutations require `academic.assignment.manage`, reads accept `academic.structure.view` or `academic.assignment.manage`, `academic.assignment.own.view` alone is denied on every administrative assignment route, structure-manage and calendar capabilities cannot assign, and cross-context assignment ids are denied without disclosure in `backend/test/authorization/assignment-authorization.spec.ts` (FR-002–FR-005, FR-033; SC-008)
- [ ] T112 [P] [US3] Write failing audit tests for `academic.assignment.created/ended/cancelled/eligibility_ended/eligibility_cancelled`, rejected overlaps and transitions, advisor-system actor kind on reconciliation, and the trigger blocking recorded-column updates and deletes in `backend/test/audit/assignment.audit.spec.ts` (FR-031, FR-038; SC-009)
- [ ] T113 [P] [US3] Write failing contract tests for `AssignmentCreateRequest`, `EndAssignmentRequest`, `CancelAssignmentRequest`, `AssignmentSummary`, `AssignmentDetail`, `AssignmentPage`, and the teacher-directory and eligibility-change schemas consumed by the adapter in `backend/test/contract/assignment-routes.contract.spec.ts` (FR-027, FR-031, FR-032; plan "Contracts")
- [ ] T114 [P] [US3] Write failing Playwright tests for assigning a teacher, reading an overlap conflict, ending with an effective date and reason, cancelling a future assignment, and the teacher self-service page showing only own assignments in `frontend/e2e/academic-structure-assignments.spec.ts` (FR-033, FR-040, FR-042; SC-008, SC-012)

### Implementation for User Story 3

- [ ] T115 [P] [US3] Implement the assignment repository with combined filters (session, class, offering, teacher, lifecycle, `effectiveOn`), teacher-own filter, overlap conflict identity, and terminal-field updates in `backend/src/academic-structure/persistence/assignment.repository.ts` (FR-027–FR-031, FR-033)
- [ ] T116 [US3] Implement assignment creation with offering and session checks, `pg_advisory_xact_lock` on `(contextId, teacherId)`, eligibility read, overlap naming, and transactional audit in `backend/src/academic-structure/application/assignment.service.ts` (FR-027–FR-029, FR-032, FR-038)
- [ ] T117 [US3] Implement assignment `end` and `cancel` with derived-state preconditions, reason validation, recorded-period preservation, and transactional audit in `backend/src/academic-structure/application/assignment-transition.service.ts` (FR-031, FR-038)
- [ ] T118 [US3] Implement the idempotent `ApplyTeacherEligibilityChanges` command with cancel/end/no-op branches, `teacher_ineligible` reason codes, per-assignment audit events, and a `TeacherEligibilityChangeResult` summary in `backend/src/academic-structure/application/apply-teacher-eligibility-changes.service.ts` (FR-032; R11)
- [ ] T119 [US3] Implement the operational reconciliation command that reads eligibility for teachers holding live assignments and reuses the same command in `backend/src/academic-structure/cli/reconcile-eligibility.ts` (FR-032)
- [ ] T120 [US3] Implement the teacher own-view use case resolving the account link, filtering to current and future, and projecting only session and class context in `backend/src/academic-structure/application/my-assignments.service.ts` (FR-033)
- [ ] T121 [P] [US3] Implement assignment request and response DTOs with allowlisted teacher, session, and class summaries in `backend/src/academic-structure/api/dto/assignment.dto.ts` (FR-033)
- [ ] T122 [US3] Implement `/academic/assignments`, `/assignments/{assignmentId}`, `/end`, and `/cancel` in `backend/src/academic-structure/api/assignments.controller.ts` (FR-027–FR-031)
- [ ] T123 [US3] Implement `/academic/me/assignments` with the own-view capability and link resolution in `backend/src/academic-structure/api/my-assignments.controller.ts` (FR-033)
- [ ] T124 [P] [US3] Implement assignment list, detail, create, end, and cancel hooks with lifecycle-aware cache invalidation in `frontend/src/features/academic-structure/hooks/use-assignments.ts` (FR-040, FR-045)
- [ ] T125 [P] [US3] Implement the teacher self-service query hook with no stale fallback and denial handling in `frontend/src/features/academic-structure/hooks/use-my-assignments.ts` (FR-033, FR-045)
- [ ] T126 [P] [US3] Implement the assignment form with in-session date bounds, offering and teacher selection, and named conflicts in `frontend/src/features/academic-structure/components/assignment-form.tsx` (FR-027, FR-040)
- [ ] T127 [P] [US3] Implement the assignment lifecycle actions with reason capture, confirmation, and immutable recorded-period display in `frontend/src/features/academic-structure/components/assignment-lifecycle-actions.tsx` (FR-031, FR-041)
- [ ] T128 [US3] Implement the administrative assignment list and detail pages in `frontend/src/features/academic-structure/pages/assignments-page.tsx` and the teacher read-only page in `frontend/src/features/academic-structure/pages/my-assignments-page.tsx` (FR-033, FR-041)
- [ ] T129 [US3] Add US3 externalized strings for assignment forms, lifecycle labels, reasons, and self-service in `frontend/src/i18n/academic-structure.en.json` (FR-041, FR-044)
- [ ] T130 [US3] Register assignment controllers, services, eligibility command, and CLI provider in `backend/src/academic-structure/academic-structure.module.ts` (FR-027–FR-033)

**Checkpoint**: User Stories 1–3 work independently; no live overlap is possible and history is preserved.

---

## Phase 6: User Story 4 - Control Academic Lifecycle and Corrections (Priority: P4)

**Source**: ACD-01, ACD-02, ACD-04 (lifecycle and history). **Goal**: An authorized lifecycle manager activates a complete session, closes it after its range, archives it read-only, and drafts corrected calendar revisions; a planner can change Draft dates only when every dependent record still fits, and used records can never be deleted.

**Independent Test**: Activate a complete session, reject a second activation, publish a revised calendar, close after the end date, archive, and verify read-only behavior, zero current assignments beyond the end date, and unchanged history.

**Depends on**: US1, US2, and US3 for the prerequisites and dependent records it validates.

### Tests for User Story 4 ⚠️

- [ ] T131 [P] [US4] Write failing integration tests for `POST .../activate` covering `localDate` outside the range, no offering (`no_available_offering`), only an Inactive-class offering, no Published revision (`no_published_calendar`), a Published revision with no working weekday (`missing_working_weekday`), a second Active session (`active_session_exists`), successful activation locking code and dates, and `409 code_locked` on a later code change in `backend/test/integration/session-lifecycle.integration.spec.ts` (FR-009, FR-010, FR-017; SC-007)
- [ ] T132 [P] [US4] Write failing integration tests for `POST .../close` and `.../archive` covering rejection before `endsOn`, acceptance on and after `endsOn`, calendar closure blocking revision and holiday writes, rejection of every non-archival change in Closed and Archived states, zero assignments derived as current on the day after `endsOn`, and preservation of every offering, revision, holiday, and assignment in `backend/test/integration/session-close-archive.integration.spec.ts` (FR-010, FR-026, FR-034; SC-007)
- [ ] T133 [P] [US4] Write failing integration tests for a Draft date change proving `409 dependent_records_outside_session` with every conflicting holiday and assignment listed in `conflicts[]`, dependents unchanged, an accepting expansion succeeding with a version increment, holiday-drop and assignment-drop rejection, and `409 stale_version` on a stale version in `backend/test/integration/session-date-change.integration.spec.ts` (FR-008; R4)
- [ ] T134 [P] [US4] Write failing integration tests for deletion rules: unused Draft session deleted with its empty calendar cascade and one `academic.session.deleted` event, a Draft with an offering, revision, holiday, or assignment denied with `409 dependent_records_exist`, never-published Draft revision discarded, Published and Superseded revisions denied, holiday deletion limited to a Draft revision, and class, offering, and assignment hard deletion always denied in `backend/test/integration/deletion-rules.integration.spec.ts` (FR-037; SC-009)
- [ ] T135 [P] [US4] Write failing integration tests for class archival blocked by a current or future offering or a live assignment with blocking records named, reactivation itself never changing the code while a never-offered Inactive class still accepts a code correction before reactivation, a removed offering blocking new assignment creation, an Inactive or Archived class's history remaining readable, and assignment creation blocked for a Closed or Archived session in `backend/test/integration/class-offering-history.integration.spec.ts` (FR-014, FR-015, FR-032; SC-007)
- [ ] T136 [P] [US4] Write failing integration tests for post-publication correction: creating a new Draft copies the current Published snapshot, editing it changes neither the Published revision nor operational working dates, publishing supersedes the prior revision, every superseded revision stays readable with its own weekdays and holidays, and a closed calendar rejects a new revision in `backend/test/integration/calendar-revision-history.integration.spec.ts` (FR-025, FR-026; SC-004)
- [ ] T137 [P] [US4] Write failing authorization tests proving `academic.lifecycle.manage` activates, closes, and archives without granting structure or calendar management, cannot bypass a prerequisite, cannot activate another context's session, and that structure-manage alone cannot activate in `backend/test/authorization/lifecycle-authorization.spec.ts` (FR-003, FR-004, FR-010; SC-008)
- [ ] T138 [P] [US4] Write failing audit tests for `academic.session.activated/closed/archived/deleted`, rejected transitions and prerequisite failures, and trigger-level rejection of `UPDATE`/`DELETE` on Published revision rows in `backend/test/audit/lifecycle.audit.spec.ts` (FR-038; SC-009)
- [ ] T139 [P] [US4] Write failing Playwright tests for activation with each unmet prerequisite message, a second-Active rejection, close and archive with confirmation, read-only history presentation, and the superseded-revision history view in `frontend/e2e/academic-structure-lifecycle.spec.ts` (FR-010, FR-041, FR-045; SC-007, SC-012)

### Implementation for User Story 4

- [ ] T140 [US4] Implement the lifecycle use cases for activate, close, and archive with row locks, prerequisite re-checks, school-local date rules, calendar closure, and transactional audit in `backend/src/academic-structure/application/session-lifecycle.service.ts` (FR-009, FR-010, FR-026, FR-038)
- [ ] T141 [US4] Implement the Draft date-change use case that loads holiday and assignment dependents, names each conflict, and leaves all records unchanged on rejection in `backend/src/academic-structure/application/session-date-change.service.ts` (FR-008)
- [ ] T142 [US4] Implement the narrow deletion use case for an unused Draft session and a never-published Draft revision with dependent checks and audit in `backend/src/academic-structure/application/deletion.service.ts` (FR-037)
- [ ] T143 [US4] Implement class lifecycle use cases with current or future offering and live assignment blocking, naming `dependent_records_exist` conflicts in `backend/src/academic-structure/application/class-lifecycle.service.ts` (FR-011, FR-014)
- [ ] T144 [P] [US4] Implement lifecycle request and response DTOs with `version`, lifecycle timestamps, and `Conflict` entries in `backend/src/academic-structure/api/dto/lifecycle.dto.ts` (FR-010, FR-040)
- [ ] T145 [US4] Implement the activate, close, archive, and delete routes in `backend/src/academic-structure/api/lifecycle.controller.ts` (FR-009–FR-011, FR-037)
- [ ] T146 [P] [US4] Implement the lifecycle mutation hook with confirmation state, prerequisite error rendering, and read-only refetch in `frontend/src/features/academic-structure/hooks/use-lifecycle-actions.ts` (FR-040, FR-045)
- [ ] T147 [P] [US4] Implement the lifecycle action bar with prerequisite explanations and destructive-action confirmation text in `frontend/src/features/academic-structure/components/lifecycle-actions.tsx` (FR-010, FR-042)
- [ ] T148 [P] [US4] Implement the read-only banner and historical-state panels distinguishing Draft, Active, Closed, Archived, Inactive, and Superseded in text in `frontend/src/features/academic-structure/components/read-only-banner.tsx` (FR-041)
- [ ] T149 [US4] Wire lifecycle actions, read-only state, and dependent-record conflicts into `frontend/src/features/academic-structure/pages/session-detail-page.tsx` (FR-008, FR-010)
- [ ] T150 [US4] Add US4 externalized strings for lifecycle actions, prerequisite messages, read-only states, and deletion refusals in `frontend/src/i18n/academic-structure.en.json` (FR-044)
- [ ] T151 [US4] Register lifecycle services and controllers in `backend/src/academic-structure/academic-structure.module.ts` (FR-009–FR-011, FR-037)

**Checkpoint**: All four stories work independently and together; history is never destructively rewritten.

---

## Phase 7: Polish & Cross-Cutting Concerns

**Purpose**: Prove accessibility, localization, atomic failure behavior, scale, performance, privacy, documentation, and final ACD-01–ACD-04 traceability across all stories.

- [ ] T152 [P] Write and run Playwright plus axe journeys for keyboard-only session, class, offering, calendar, publish, assignment, end/cancel, lifecycle, denial, and validation flows with visible focus, programmatic names, associated feedback, no color-only meaning, WCAG 2.2 AA contrast, documented viewports, 200% text enlargement, and 400% reflow; record the manual keyboard and screen-reader review in `frontend/e2e/academic-structure-accessibility.spec.ts` and `docs/verification/academic-structure-accessibility.md` (FR-042, FR-043; SC-012)
- [ ] T153 [P] Write and run Playwright presentation checks for externalized English strings, school time zone, approved local date format and weekday names, and unambiguous stored ISO dates in `frontend/e2e/academic-structure-localization.spec.ts` (FR-044; SC-012)
- [ ] T154 [P] Write failing fault-injection tests for audit-writer, settings time zone, and teacher-directory failures during create, publish, activate, close, end, and cancel, asserting `503` safe codes, full rollback, one denial event, and correct recovery on retry in `backend/test/integration/failure-recovery.integration.spec.ts` (FR-039; SC-010)
- [ ] T155 [P] Write failing privacy and log-capture tests proving no teacher profile, contact, credential, token, or unrelated personal data appears in responses, audit events, Problem Details, or structured logs, that denial bodies disclose no record details, and that no academic route lets an ordinary feature user read or export audit evidence in `backend/test/integration/academic-privacy-logs.integration.spec.ts` (FR-005, FR-038; SC-008, SC-009)
- [ ] T156 [P] Write and run the seeded scale test for 10 sessions, 200 classes, 2,000 assignments, and 500 holidays proving normalized-code search, combinable assignment filters, and pagination over all results with no missing, duplicated, or misattributed record in `backend/test/scale/academic-structure-scale.integration.spec.ts` (SC-014)
- [ ] T157 [P] Write and run performance delivery checks for command p95 ≤ 500 ms, publish p95 ≤ 800 ms, paginated list p95 ≤ 400 ms, preview p95 ≤ 500 ms, and 2,000-assignment reconciliation p95 ≤ 5 s, recording failures against the responsible index or query in `backend/test/integration/academic-performance.integration.spec.ts` (FR-036, FR-038 at planning scale; plan "Performance Goals"; delivery check, not a product success criterion)
- [ ] T158 [P] Write failing scope tests proving no timetable, period, subject, section, room, attendance, examination, mark, result, report-card, test-session, enrollment, promotion, or teacher-profile table, route, or field exists in the module, and that only stable identifiers plus published read contracts are exposed in `backend/test/integration/scope-boundary.integration.spec.ts` (FR-001; SC-013)
- [ ] T159 [P] Write the planner procedure, lifecycle rules, calendar revision and working-date semantics, assignment correction procedure, permission matrix, failure codes, and support boundaries in `docs/academic-structure.md` (FR-001–FR-045)
- [ ] T160 [P] Write the ACD-01–ACD-04 → FR → SC → task → test traceability matrix, recording every SC with the test that proves it, marking T157 as a delivery check rather than a product SC, and noting the SC-001/SC-011 usability evidence, in `docs/verification/academic-structure-traceability.md` (ACD-01–ACD-04; Constitution I)
- [ ] T161 [P] Write and execute the SC-001 and SC-011 scripted study with 12 representative authorized planners from at least two roles, recording the protocol, prepared identities, timings, per-participant results, first-attempt completion, comprehension answers, and exclusions in `docs/verification/academic-structure-usability.md` (SC-001, SC-011)
- [ ] T162 [P] Record the scope audit against every explicit exclusion and confirm no new product role, permission definition, or administration screen was added in `docs/verification/academic-structure-scope-audit.md` (FR-001, FR-003; SC-013)
- [ ] T163 Run every automated command in `quickstart.md` and Scenarios 1–13, verify the existing encrypted backup and restore covers the eight new tables and their audit evidence, and capture scenario results, response headers, audit samples, and performance evidence in `docs/verification/academic-structure-release.md` (FR-038, FR-039; SC-009, SC-010, SC-014)
- [ ] T164 Update `docs/verification/academic-structure-traceability.md` with final task and test evidence for all four stories, confirm FR-001–FR-045 and SC-001–SC-014 coverage with no orphan requirement, and record the residual dependency gaps: no approved teacher-account link, no Staff and Salary eligibility source, and no settings time zone supplied yet, so own-assignment read and assignment creation fail closed in production with fixtures never used as a fallback (FR-027, FR-032, FR-033; plan "Known dependency gaps")

**Checkpoint**: All stories pass independently and together; evidence is recorded; the feature stays inside ACD-01–ACD-04.

---

## Traceability: ACD-01–ACD-04 to User Stories, Requirements, and Tasks

| Story | Source requirement | Primary FRs | Primary SCs | Task range |
|---|---|---|---|---|
| US1 Plan sessions and classes | ACD-01, ACD-02 | FR-006–FR-015, FR-035–FR-045 | SC-001–SC-003, SC-011, SC-013 | T046–T076 |
| US2 Publish working days and holidays | ACD-02, ACD-04 | FR-016–FR-026, FR-035–FR-045 | SC-001, SC-004, SC-005, SC-011 | T077–T104 |
| US3 Assign teachers to session classes | ACD-03 | FR-027–FR-033, FR-035–FR-040, FR-045 | SC-001, SC-006, SC-008–SC-011 | T105–T130 |
| US4 Control lifecycle and corrections | ACD-01, ACD-02, ACD-04 | FR-008–FR-011, FR-014, FR-025, FR-026, FR-034, FR-037–FR-039 | SC-007–SC-010 | T131–T151 |
| Cross-cutting quality and evidence | ACD-01–ACD-04 | FR-001–FR-005, FR-038–FR-045 | SC-009, SC-012–SC-014 | T152–T164 |

**Requirement-group coverage**: ACD-01 → US1 + US4 (structure, uniqueness, lifecycle, history). ACD-02 → US1 + US2 + US4 (sessions, classes, offerings, one revision-controlled calendar). ACD-03 → US3 (dated assignment, overlap, history, own view). ACD-04 → US2 + US4 (working weekdays, holidays, derived working dates, published history). No FR or SC is owned by a story outside its source requirement group.

**Dependency note**: The teacher-account link, teacher eligibility source, settings time zone, and audit writer are consumed boundaries owned elsewhere. Fixtures are development and test only; production fails closed with `teacher_link_unavailable`, `teacher_eligibility_unavailable`, and `settings_unavailable` rather than fabricating a link, eligibility, or time zone.

---

## Dependencies & Execution Order

### Phase Dependencies

- **Setup (Phase 1)**: No dependencies; can start immediately.
- **Foundational (Phase 2)**: Depends on Setup; blocks every user story. The migration (T022–T023) must land before any story-level integration test can assert a constraint.
- **US1 (Phase 3)**: Depends only on Foundational.
- **US2 (Phase 4)**: Depends on Foundational; uses US1 session data in the fixture path but asserts calendar rules independently.
- **US3 (Phase 5)**: Depends on Foundational and on US1 offerings; does not need US2.
- **US4 (Phase 6)**: Depends on US1, US2, and US3 because activation prerequisites, calendar closure, and close-time assignment behavior reference their records.
- **Polish (Phase 7)**: Depends on all four stories.

### Within Each Story

- Tests first and failing for the intended reason: route contract or domain rule, not a compile error.
- Domain and persistence before services; services before controllers; controllers before frontend hooks.
- Constraint tests prove database truth; integration tests prove service behavior; contract tests prove the wire shape; Playwright proves the accessible journey.
- Every mutation task also writes its audit event in the same transaction; no separate "add audit later" task exists.

### Parallel Opportunities

- All Setup tasks marked `[P]` run in parallel; T001 and T002 are the only shared files.
- Foundational `[P]` tasks run in parallel within their group (tests, domain, adapters, api plumbing).
- T022 and T023 touch the same migration file and must run in order; T024 depends on both.
- Once Foundational completes, US1, US2, and US3 can proceed in parallel **within their own files**. They are not merge-independent: each phase appends registrations to `backend/src/academic-structure/academic-structure.module.ts` (T045, T076, T104, T130, T151) and strings to `frontend/src/i18n/academic-structure.en.json` (T075, T103, T129, T150), so those two files merge serially by phase order. US4 waits for all three.
- Every test task marked `[P]` uses a distinct spec file and can run in parallel.

---

## Parallel Example: User Story 1

```bash
# Launch all US1 tests together (distinct files):
Task: "Session structure integration tests in backend/test/integration/session-structure.integration.spec.ts"
Task: "Structure concurrency tests in backend/test/concurrency/structure-concurrency.integration.spec.ts"
Task: "Class structure integration tests in backend/test/integration/class-structure.integration.spec.ts"
Task: "Offering integration tests in backend/test/integration/offerings.integration.spec.ts"
Task: "Structure authorization tests in backend/test/authorization/structure-authorization.spec.ts"
Task: "Structure audit tests in backend/test/audit/structure.audit.spec.ts"
Task: "Structure route contract tests in backend/test/contract/structure-routes.contract.spec.ts"

# Launch the three repositories together once tests fail for the right reason:
Task: "Session repository in backend/src/academic-structure/persistence/session.repository.ts"
Task: "Class repository in backend/src/academic-structure/persistence/class.repository.ts"
Task: "Offering repository in backend/src/academic-structure/persistence/offering.repository.ts"
```

## Parallel Example: User Stories 2 and 3

```bash
# After US1, calendar and assignment work can proceed side by side:
Task: "Calendar revision tests in backend/test/integration/calendar-revisions.integration.spec.ts"
Task: "Assignment overlap tests in backend/test/integration/assignment-overlap.integration.spec.ts"
Task: "Holiday tests in backend/test/integration/holidays.integration.spec.ts"
Task: "Eligibility reconciliation tests in backend/test/integration/eligibility-reconciliation.integration.spec.ts"
```

---

## Implementation Strategy

### MVP First (User Story 1 Only)

1. Complete Phase 1: Setup.
2. Complete Phase 2: Foundational, especially the migration, constraints, guard, and audit transaction boundary.
3. Complete Phase 3: User Story 1.
4. **STOP and VALIDATE**: sessions, classes, offerings, duplicates, and inclusive overlap behave as specified.
5. Demo the unambiguous planning structure before calendars or assignments.

### Incremental Delivery

1. Setup + Foundational → database truths and boundaries ready.
2. US1 → structure planning delivered (MVP).
3. US2 → published calendars and derived working dates delivered.
4. US3 → dated teacher assignments with eligibility handling delivered.
5. US4 → lifecycle control and correction delivered.
6. Polish → accessibility, scale, privacy, documentation, and traceability evidence recorded.

### Parallel Team Strategy

With several developers: one owns Setup + the migration and domain primitives; once Foundational is green, one takes sessions/classes/offerings, one takes calendar and holidays, one takes assignments and eligibility. The lifecycle story starts only after all three land, because its tests reference their records.

---

## Notes

- `[P]` marks different files with no incomplete dependency; never mark two tasks that edit `specs/006-academic-structure/tasks.md` output files or the same migration file as parallel.
- Checklist format is mandatory: `- [ ] Tnnn [P?] [USn?] description in exact/path` with FR/SC citations.
- Tests must fail before implementation; a test that passes before its implementation is a broken test.
- Constraint tests (T024, T106) must query the database directly, not the service layer, so a service-only guard cannot mask a missing constraint.
- FR-009 (one Active session) is deliberately proved twice: T024 proves the partial unique index and T131 proves the service returns `409 active_session_exists`. This duplication is intentional, not redundant coverage.
- Traceability: every setup task cites the FR/SC it enables or the constitution principle it serves; infrastructure work does not float outside the requirement chain.
- Permission tests must assert denial without record disclosure and without state change, and must cover the independent-capability rule (no capability implies another).
- Responses set `Cache-Control: no-store`; no academic structure response is cached or served stale.
- Nothing in this list creates a timetable, attendance, examination, mark, result, report card, test session, subject, section, room, enrollment, or promotion concept.
