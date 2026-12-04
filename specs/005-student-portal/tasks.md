# Tasks: Student Portal

**Input**: Design documents from `/specs/005-student-portal/`

**Prerequisites**: `plan.md`, `spec.md`, `research.md`, `data-model.md`, `contracts/`, `quickstart.md`

**Tests**: REQUIRED. This is a TDD task list: write each test first, run it to see it fail for the intended reason, then implement the smallest change that passes it. Test tasks are grouped at the start of each user-story phase.

**Organization**: Tasks are grouped by user story. Story labels map to `spec.md` priorities P1–P5 and to STU-01–STU-04. The feature is a read-only composition layer; it adds no portal table, no `0005_student_portal` migration, no shared cache, and no new product role.

**Scope gate**: Only STU-01 (Login), STU-02 (attendance, marks, results), STU-03 (fee reminders), and STU-04 (event reminders) are in scope. No profile editing, messaging, enrollment, payments, registration, correction, export, download, or staff surface is permitted.

## Format: `[ID] [P?] [Story] Description`

- **[P]**: Can run in parallel with other `[P]` tasks at the same point because it uses a different file and has no incomplete dependency.
- **[Story]**: `[US1]`, `[US2]`, `[US3]`, `[US4]`, or `[US5]`; Setup, Foundational, and Polish tasks carry no story label.
- Every task names an exact repository path.

## Path Conventions

- Backend: `backend/src/student-portal/` and `backend/test/`
- Frontend: `frontend/src/features/student-portal/`, `frontend/src/i18n/`, and `frontend/e2e/`
- Documentation and release evidence: `docs/`
- Contracts remain authoritative in `specs/005-student-portal/contracts/`

---

## Phase 1: Setup (Shared Infrastructure)

**Purpose**: Create the feature-owned workspace shell, test runners, fixture mode, contract utilities, and externalized resources.

- [ ] T001 Create the Student Portal backend module skeleton and export boundary in `backend/src/student-portal/student-portal.module.ts`
- [ ] T002 [P] Create the protected route skeleton for `/portal`, `/portal/attendance`, `/portal/marks`, `/portal/results`, `/portal/fee-reminders`, and `/portal/event-reminders` in `frontend/src/app/portal-routes.tsx`
- [ ] T003 [P] Configure Vitest, path aliases, setup files, and test timeouts for backend unit, integration, authorization, audit, and contract suites in `backend/vitest.config.ts`
- [ ] T004 [P] Configure Playwright Chromium projects for the documented viewports (320×568, 360×640, 768×1024, 1024×800, 1280×900, 1440×900), breakpoint checks at 480/768/1024 px, 200% text enlargement and 400% reflow runs, fixture web servers, trace capture, and axe integration in `frontend/playwright.config.ts`
- [ ] T005 [P] Create the externalized Student Portal English resource skeleton for states, sections, reminders, and accessibility labels in `frontend/src/i18n/student-portal.en.json`
- [ ] T006 [P] Implement explicit `PORTAL_SOURCE_MODE` parsing and production fixture refusal in `backend/src/student-portal/adapters/portal-source-mode.ts`
- [ ] T007 [P] Create the deterministic fixture manifest covering every quickstart principal, source state, and fault mode in `backend/test/fixtures/student-portal/manifest.json`
- [ ] T008 [P] Create JSON Schema 2020-12 and OpenAPI 3.1 validation helpers, plus shared cross-field validators for score/total, totalScore/totalMax, session dates, event schedule order, and positive fee amounts, in `backend/test/contract/contract-test-utils.ts`
- [ ] T009 Add backend commands for unit, integration, authorization, audit, contract, fixture seed, and token generation to `backend/package.json`
- [ ] T010 Add frontend commands for dev, Student Portal E2E, and focused Playwright runs to `frontend/package.json`

**Checkpoint**: Feature-owned shell and test tooling exist; no product behavior is implemented yet.

---

## Phase 2: Foundational (Blocking Prerequisites)

**Purpose**: Prove and implement the shared access boundary, source contracts, state mapping, privacy filters, audit boundary, adapters, and fixtures required by every story.

**⚠️ CRITICAL**: Do not start any user-story phase until this phase is complete.

### Foundational Tests

- [ ] T011 [P] Write failing contract tests for all six contract JSON Schemas (five source read models plus the portal audit event): closed objects with `additionalProperties: false`, `contractVersion` equal to `"1.0"`, required fields, enum values, array bounds, two-decimal positive `PKR` amounts (reject `0.00`), percentages 0–100 with at most two decimals, `total > 0`, cross-field `score ≤ total`, `totalScore ≤ totalMax`, `endsOn ≥ startsOn`, `endsAt ≥ startsAt`, ISO dates, offset-bearing timestamps, and rejection of `unavailable` from source success models in `backend/test/contract/source-contract.validation.spec.ts` (FR-033, FR-035; SC-012)
- [ ] T012 [P] Write failing unit tests for context and section state mapping, including `active`, `no_active_session`, `enrollment_ended`, `unresolved`, and `available`/`empty`/`not_yet_available`/`unavailable` separation in `backend/test/unit/section-state.spec.ts` (FR-014, FR-020, FR-023, FR-030, FR-034, FR-042)
- [ ] T013 [P] Write failing unit tests for the next-seven-calendar-day school-time window, nearest-first ordering, postponed current schedule, cancelled `originalStartsAt` ordering, and completed-event exclusion in `backend/test/unit/reminder-window.spec.ts` (FR-028, FR-029; SC-006)
- [ ] T014 [P] Write failing unit tests proving response allowlists exclude student, session, and source identifiers, approval flags, audience rules, other-student data, ranks, averages, positions, payment fields, and registration fields in `backend/test/unit/privacy-filter.spec.ts` (FR-005, FR-019, FR-033; SC-002)
- [ ] T015 [P] Write failing unit tests for exactly-one-active-link resolution, non-student denial, base-capability denial, ended-enrollment denial plus revocation request, and no username/name/admission-number fallback in `backend/test/unit/access-policy.spec.ts` (FR-002, FR-003; SC-001)
- [ ] T016 [P] Write failing unit tests for home summary caps at three items, full visible counts only in `available`, section-subset guarantees, `not_granted` suppression, absent counts and items in `empty`/`unavailable`/`not_granted`, and no stale-summary substitution in `backend/test/unit/home-summary.spec.ts` (FR-040; SC-013)
- [ ] T017 [P] Write failing OpenAPI tests for all six operations, absent object identifiers, 401/403/503/500 responses with `Cache-Control: no-store` and `Pragma: no-cache`, bounded safe `ProblemDetails.detail`, HomeView context/grant/summary invariants, hidden summary counts, and context-conditioned state restrictions in `backend/test/contract/portal-openapi.spec.ts` (FR-001, FR-003, FR-008, FR-035, FR-042; SC-002, SC-014, SC-015)

### Foundational Domain and Ports

- [ ] T018 Implement stable non-sensitive reason-code constants in `backend/src/student-portal/domain/reason-codes.ts`
- [ ] T019 Implement context and section state mapping, including the rule that non-active contexts cannot return `available` or `empty` academic or event views, in `backend/src/student-portal/domain/section-state.ts` (FR-014, FR-020, FR-023, FR-030, FR-042)
- [ ] T020 Implement the seven-day school-time reminder window and ordering rules in `backend/src/student-portal/domain/reminder-window.ts` (FR-028, FR-029)
- [ ] T021 Implement response allowlist and privacy filtering for all portal view models in `backend/src/student-portal/domain/privacy-filter.ts` (FR-005, FR-019, FR-033)
- [ ] T022 Implement the deny-by-default access policy for student role, base capability, identity link cardinality, enrollment state, and section capability in `backend/src/student-portal/domain/access-policy.ts` (FR-001–FR-005, FR-009)
- [ ] T023 Implement home summary caps, full visible counts, hidden-count suppression, summary-state composition, and section/summary grant equivalence in `backend/src/student-portal/domain/home-summary.ts` (FR-040)
- [ ] T024 [P] Define the identity, academics, fees, events, settings, audit, and session-revocation port interfaces and injection tokens in `backend/src/student-portal/adapters/portal-source.ports.ts`

### Source Adapters

- [ ] T025 [P] Write failing adapter tests for timeout at 2 s, non-2xx responses, malformed JSON, extra properties, missing fields, wrong `kind`, wrong enum, wrong `sessionId`, and partial payloads mapping to `unavailable` without leaking payload content in `backend/test/integration/source-adapters.integration.spec.ts` (FR-035, FR-042; SC-007)
- [ ] T026 Implement the identity HTTP adapter that validates `identity-read.schema.json` and never falls back to username, e-mail, name, or admission number in `backend/src/student-portal/adapters/identity-directory.http-adapter.ts`
- [ ] T027 Implement the Academics HTTP adapter that validates `academics-read.schema.json`, checks required `kind` discriminators, applies cross-field checks (`score ≤ total`, `totalScore ≤ totalMax`, `endsOn ≥ startsOn`), and rejects any `sessionId` mismatch with the active context as `unavailable` in `backend/src/student-portal/adapters/academics-read.http-adapter.ts` (FR-011, FR-015, FR-017, FR-041, FR-042)
- [ ] T028 Implement the Fees HTTP adapter that validates `fees-read.schema.json`, rejects `remainingAmount` of `0.00`, and maps malformed or failed reads to `unavailable` in `backend/src/student-portal/adapters/fees-read.http-adapter.ts` (FR-022, FR-023)
- [ ] T029 Implement the Events HTTP adapter that validates `events-read.schema.json`, applies `endsAt ≥ startsAt` when present, and maps malformed or failed reads to `unavailable` in `backend/src/student-portal/adapters/events-read.http-adapter.ts` (FR-026–FR-030)
- [ ] T030 Implement the Settings HTTP adapter that validates `settings-read.schema.json` and reports an unresolvable time zone safely in `backend/src/student-portal/adapters/settings-read.http-adapter.ts` (FR-028, FR-037)
- [ ] T031 Implement the append-only audit adapter using the existing audit boundary in `backend/src/student-portal/adapters/audit-writer.prisma-adapter.ts` (FR-038)
- [ ] T032 [P] Implement the session-revocation adapter over the existing authentication boundary in `backend/src/student-portal/adapters/session-revocation.auth-adapter.ts` (FR-002, FR-007)

### Fixtures and Harness

- [ ] T033 [P] Write failing tests proving fixture adapters expose only closed, schema-valid source models and are unreachable unless fixture mode is explicitly enabled in `backend/test/integration/fixture-source-adapters.integration.spec.ts` (FR-033, FR-035; SC-012)
- [ ] T034 Implement the linked/not-linked/ambiguous/disabled identity fixture adapter in `backend/src/student-portal/adapters/fixtures/fixture-identity-directory.adapter.ts`
- [ ] T035 Implement the active/no-session/ended/unresolved Academics fixture adapter with approved/unapproved/published/unpublished, wrong-session, and left/graduated/transferred ended-enrollment cases in `backend/src/student-portal/adapters/fixtures/fixture-academics-read.adapter.ts` (FR-011–FR-020, FR-041, FR-042)
- [ ] T036 Implement the fee fixture adapter for available, empty, overdue, upcoming, and source-failure cases in `backend/src/student-portal/adapters/fixtures/fixture-fees-read.adapter.ts` (FR-021–FR-025)
- [ ] T037 Implement the event fixture adapter for published, postponed, cancelled, completed, audience-mismatched, outside-window, and source-failure cases in `backend/src/student-portal/adapters/fixtures/fixture-events-read.adapter.ts` (FR-026–FR-031)
- [ ] T038 Implement the settings fixture adapter for school time zone, `en-PK` locale, and `PKR` in `backend/src/student-portal/adapters/fixtures/fixture-settings-read.adapter.ts` (FR-037)
- [ ] T039 Implement the in-memory append-only audit fixture adapter in `backend/src/student-portal/adapters/fixtures/fixture-audit-writer.adapter.ts` (FR-038)
- [ ] T040 [P] Implement the fixture session-revocation adapter and revocation recorder in `backend/src/student-portal/adapters/fixtures/fixture-session-revocation.adapter.ts` (FR-002, FR-007)
- [ ] T041 [P] Create typed fixture tokens for `STUDENT_A`, `STUDENT_B`, `STUDENT_PENDING`, `STUDENT_EMPTY`, `STUDENT_NO_SESSION`, `STUDENT_UNRESOLVED`, `STUDENT_LEAVER`, `STUDENT_GRADUATED`, `STUDENT_TRANSFERRED`, `STUDENT_LOCKED`, `STUDENT_UNLINKED`, `STUDENT_AMBIGUOUS`, `STUDENT_PARTIAL`, `STAFF`, and `NONE` in `backend/test/fixtures/student-portal/tokens.ts`
- [ ] T042 [P] Create deterministic source fixtures for approved/unapproved attendance, approved/unapproved marks, published/unpublished results, fees, events, settings, and context states in `backend/test/fixtures/student-portal/portal-fixtures.ts`, consuming the single manifest owned by T007 and not creating a second manifest
- [ ] T043 [P] Implement fixture fault controls for `attendance`, `marks:malformed`, `results:wrong_session`, `fees`, `events`, `identity`, `settings`, and `audit` in `backend/test/fixtures/student-portal/fault-controller.ts`
- [ ] T044 [P] Implement the fixture seeding command that prints the manifest and token names without printing private values in `backend/test/fixtures/student-portal/seed-portal-fixtures.ts`
- [ ] T045 Implement the shared backend integration harness that boots the portal with fixture adapters, injects principals, and captures audit and response headers in `backend/test/integration/portal-test-harness.ts`

### Access Resolution, Audit, and Wiring

- [ ] T046 [P] Write failing integration tests for identity resolution, non-student denial, missing/expired/revoked sessions, ended enrollment with revocation request, and no object identifier acceptance in `backend/test/integration/access-resolution.integration.spec.ts` (FR-001–FR-003, FR-007–FR-009; SC-001)
- [ ] T047 Implement request-scoped access resolution that derives `contextId` and `studentId` only from the authenticated session and one active identity link in `backend/src/student-portal/application/access-resolution.service.ts` (FR-002, FR-003, FR-009)
- [ ] T048 [P] Write failing audit tests proving one correlated event per denial and policy-required read, `studentId` present on every `portal.read`, home overall `sectionState` plus independent `summaryStates.fees`/`summaryStates.events`, no `summaryStates` on section reads or denials, privacy-minimized fields, `503 audit_unavailable` with no data on required-read audit failure, and denial preservation when audit is down in `backend/test/audit/portal-audit.service.integration.spec.ts` (FR-038; SC-012)
- [ ] T049 Implement the portal audit service for `portal.read`, `portal.access.denied`, and `portal.access.revoked` with safe fields, required read `studentId`, home `summaryStates`, and no duplicate authentication events in `backend/src/student-portal/application/portal-audit.service.ts` (FR-038)
- [ ] T050 [P] Write failing module-wiring tests proving fixture mode selects only fixture adapters and production startup fails without real adapters in `backend/test/integration/portal-module.integration.spec.ts` (FR-033, FR-035)
- [ ] T051 Wire ports, guards, services, interceptors, and fixture/real adapter selection in `backend/src/student-portal/student-portal.module.ts`

**Checkpoint**: Shared access, contracts, states, privacy, audit, adapters, fixtures, and harness are ready; user-story work can begin.

---

## Phase 3: User Story 1 - Sign In and Reach Only My Own Portal (Priority: P1) 🎯 MVP

**Source**: STU-01. **Goal**: A student signs in through the existing authentication boundary, resolves to exactly one student identity and active context, reaches only their own home, sees authorized section navigation plus fee/event summaries, and loses all access on sign-out, expiry, or revocation.

**Independent Test**: Sign in as two different students on one device, attempt invalid credentials, a locked account, repeated failures, a disabled account, a non-student, an unlinked account, an ambiguous link, and left/graduated/transferred students; expire and revoke a session; sign out and use Back/bfcache; verify each result, the home content, no-store headers, and the audit trail.

### Tests for User Story 1 ⚠️

> **NOTE: Write these tests FIRST, ensure they FAIL before implementation.**

- [ ] T052 [P] [US1] Write failing integration tests for authenticated home access, non-student and unlinked/ambiguous denial, left/graduated/transferred ended-enrollment denial with session revocation, revocation failure still denying access, missing/expired/revoked-session 401, and no data in any denial body in `backend/test/integration/portal-access.integration.spec.ts` (FR-001–FR-009; SC-001)
- [ ] T053 [P] [US1] Write failing authorization tests for the base `student.portal.access` capability, student-role requirement, and homed `not_granted` section states in `backend/test/authorization/portal-authorization.spec.ts` (FR-004, FR-039; SC-001)
- [ ] T054 [P] [US1] Write failing audit tests for authentication-boundary sign-in success/failure/sign-out/expiry/lockout event reuse without portal duplicates, denial, ended-enrollment revocation, and successful home reads with overall `sectionState`, independent fee/event `summaryStates`, required `studentId`, and no names, amounts, scores, or event titles in `backend/test/audit/portal-access.audit.spec.ts` (FR-006, FR-038; SC-012)
- [ ] T055 [P] [US1] Write failing home integration tests for viewer/context rendering, authorized navigation, fee/event summary caps and counts, hidden counts in non-available summaries, active-context-and-grant-only Events calls, summary subset rules, non-active context restrictions, and per-summary failure isolation in `backend/test/integration/home.integration.spec.ts` (FR-032, FR-040; SC-013)
- [ ] T056 [P] [US1] Write failing integration tests for `Cache-Control: no-store`, `Pragma: no-cache`, absent ETag on private responses, and no internal identifiers in home JSON or URLs in `backend/test/integration/no-store.integration.spec.ts` (FR-008, FR-033; SC-002)
- [ ] T057 [P] [US1] Write failing home context tests for `no_active_session` and `unresolved` returning unavailable academic/event navigation with fees still attempted when granted and no guessed session, class, or audience in `backend/test/integration/home-context-failures.integration.spec.ts` (FR-042; SC-015)
- [ ] T058 [P] [US1] Write failing Playwright tests for sign-in, invalid credentials, locked account and repeated-failure messaging, disabled account, non-student denial, unlinked/ambiguous denial, left/graduated/transferred denial, home visibility, and sign-out in `frontend/e2e/student-portal-auth.spec.ts` (FR-001–FR-008; SC-001)
- [ ] T059 [P] [US1] Write failing Playwright tests for two accounts on one browser profile, inactivity expiry, explicit session expiry, sign-out, Back navigation, bfcache restore, and a second tab revealing no prior content in `frontend/e2e/student-portal-session.spec.ts` (FR-007–FR-009; SC-002)

### Implementation for User Story 1

- [ ] T060 [US1] Implement the portal authentication guard that requires the existing authenticated session, student role, base capability, resolved identity, and allowed context in `backend/src/student-portal/api/portal-auth.guard.ts` (FR-001–FR-004, FR-009)
- [ ] T061 [P] [US1] Implement the section-capability guard with deny-by-default behavior and support for the five section capability slots in `backend/src/student-portal/api/section-capability.guard.ts` (FR-004, FR-039)
- [ ] T062 [P] [US1] Implement viewer and context DTOs with required active-only fields and forbidden internal identifiers in `backend/src/student-portal/api/dto/viewer-context.dto.ts` (FR-032, FR-033)
- [ ] T063 [P] [US1] Implement the home response DTO with section states, fee summary, event summary, caps, reason codes, grant-equivalent summary states, and no hidden `totalCount` or items in `empty`/`unavailable`/`not_granted` in `backend/src/student-portal/api/dto/home-view.dto.ts` (FR-040)
- [ ] T064 [P] [US1] Implement safe Problem Details mapping for 401, 403, 503, and unavailable responses with correlation ids, a static detail capped at 200 characters, and no stack traces or raw source text in `backend/src/student-portal/api/portal-problem-details.ts` (FR-006, FR-034, FR-035)
- [ ] T065 [P] [US1] Implement the no-store response interceptor for every `/portal` response in `backend/src/student-portal/api/no-store.interceptor.ts` (FR-008, FR-033)
- [ ] T066 [US1] Implement home composition that resolves access once, checks all five section grants, calls Fees when its grant exists (including non-active contexts), calls Events only for active context and an event grant, and never calls attendance, marks, or results from home in `backend/src/student-portal/application/home.service.ts` (FR-040, FR-042)
- [ ] T067 [US1] Implement `GET /portal/home` in `backend/src/student-portal/api/home.controller.ts` with controller-level auth, base capability, no-store, and audit-before-data behavior (FR-001–FR-009, FR-038, FR-040)
- [ ] T068 [P] [US1] Implement the typed portal API client that never persists private query data in `frontend/src/features/student-portal/hooks/portal-api-client.ts` (FR-033)
- [ ] T069 [P] [US1] Implement the TanStack Query home hook with explicit 401/403/503 handling and no stale-data fallback in `frontend/src/features/student-portal/hooks/use-portal-home.ts` (FR-034, FR-035)
- [ ] T070 [P] [US1] Implement sign-out and unauthorized-response cache clearing for all portal queries in `frontend/src/features/student-portal/hooks/use-portal-cache-clear.ts` (FR-008, FR-033)
- [ ] T071 [P] [US1] Implement inactivity/session-expiry handling and `pageshow` revalidation for restored pages in `frontend/src/features/student-portal/hooks/use-session-expiry.ts` (FR-007–FR-009)
- [ ] T072 [US1] Implement the accessible portal shell with skip link, landmark structure, and protected-route boundary in `frontend/src/features/student-portal/components/portal-shell.tsx` (FR-036)
- [ ] T073 [P] [US1] Implement the context header that identifies the student's own records, active session, class, and section in `frontend/src/features/student-portal/components/context-header.tsx` (FR-032)
- [ ] T074 [P] [US1] Implement section navigation that shows only granted sections and marks `not_granted` sections without content in `frontend/src/features/student-portal/components/portal-navigation.tsx` (FR-004, FR-040)
- [ ] T075 [P] [US1] Implement home fee/event summary rendering with full visible counts only when available, cap notices, empty states, unavailable/not-granted states without hidden totals, and no stale content in `frontend/src/features/student-portal/components/home-reminder-summary.tsx` (FR-040)
- [ ] T076 [P] [US1] Implement the reusable state panel for signed-out, denied, empty, not-yet-available, unavailable, and not-granted states with accessible next actions in `frontend/src/features/student-portal/components/state-panel.tsx` (FR-034–FR-036)
- [ ] T077 [US1] Implement the login landing page inside the existing sign-in shell with one non-sensitive failure message in `frontend/src/features/student-portal/pages/portal-login-page.tsx` (FR-001, FR-006)
- [ ] T078 [US1] Implement the home page with viewer/context, authorized navigation, fee summary, event summary, and per-summary states in `frontend/src/features/student-portal/pages/portal-home-page.tsx` (FR-032, FR-040)
- [ ] T079 [US1] Register `/portal` plus the protected session boundary in `frontend/src/app/portal-routes.tsx` (FR-001, FR-008)
- [ ] T080 [US1] Add US1 externalized strings for sign-in, denials, home, summaries, and session expiry in `frontend/src/i18n/student-portal.en.json` (FR-034, FR-037)
- [ ] T081 [US1] Register the home controller, guards, audit service, and no-store interceptor in `backend/src/student-portal/student-portal.module.ts` (FR-001–FR-009)

**Checkpoint**: User Story 1 is independently functional and testable. Stop and validate the MVP before starting later stories.

---

## Phase 4: User Story 2 - View My Own Attendance (Priority: P2)

**Source**: STU-02 attendance. **Goal**: A signed-in student sees only their own Academics-approved attendance and supplied percentage for the active academic session, with distinct empty, not-yet-available, and unavailable states.

**Independent Test**: Sign in as a student with approved attendance, a pending student, an empty student, a no-session student, an unresolved student, and a wrong-session fault; verify entries, percentage, state text, absence of other-student data, and retry behavior.

### Tests for User Story 2 ⚠️

- [ ] T082 [P] [US2] Write failing contract tests for the attendance source model consumed by `GET /portal/attendance`: required `kind: "attendance"`, `sessionId` integrity, approved-only entries, supplied percentage, and forbidden prior-session or aggregate fields, plus the portal response shape in `backend/test/contract/academics-attendance.contract.spec.ts` (FR-011–FR-014, FR-041; SC-003)
- [ ] T083 [P] [US2] Write failing integration tests for attendance `available`, `empty`, `not_yet_available`, source timeout, malformed payload, wrong `sessionId`, `no_active_session`, and `unresolved` states in `backend/test/integration/attendance.integration.spec.ts` (FR-011–FR-014, FR-042; SC-003, SC-007, SC-015)
- [ ] T084 [P] [US2] Write failing authorization tests for attendance allow/deny, absent `student.attendance.view`, hidden navigation, direct URL denial, and two-student isolation in `backend/test/authorization/attendance.authorization.spec.ts` (FR-004, FR-005, FR-009; SC-001)
- [ ] T085 [P] [US2] Write failing Playwright tests for attendance approved, pending, empty, no-session, unavailable, retry, and no-edit journeys in `frontend/e2e/student-portal-attendance.spec.ts` (FR-011–FR-014; SC-003, SC-010)

### Implementation for User Story 2

- [ ] T086 [US2] Implement attendance use-case mapping from the Academics read model into the attendance view with no recalculation and no state collapse in `backend/src/student-portal/application/attendance.service.ts` (FR-011–FR-014, FR-042)
- [ ] T087 [US2] Implement `GET /portal/attendance` with section authorization and audit-before-data behavior in `backend/src/student-portal/api/attendance.controller.ts` (FR-004, FR-011, FR-038)
- [ ] T088 [P] [US2] Implement the attendance response DTO with context (including the single `sessionName`), state, entries, supplied percentage, `retryable`, and reason code, without a duplicate section-level session name in `backend/src/student-portal/api/dto/attendance-view.dto.ts` (FR-014, FR-032, FR-034)
- [ ] T089 [P] [US2] Implement the reusable section shell with heading, context, state region, and focus target in `frontend/src/features/student-portal/components/section-shell.tsx` (FR-034–FR-036)
- [ ] T090 [P] [US2] Implement the generic portal-section query hook with safe retry and no stale data in `frontend/src/features/student-portal/hooks/use-portal-section.ts` (FR-008, FR-034)
- [ ] T091 [P] [US2] Implement the read-only attendance table with date, status, supplied percentage, and no edit or appeal control in `frontend/src/features/student-portal/components/attendance-table.tsx` (FR-011–FR-013)
- [ ] T092 [US2] Implement the attendance page with available, empty, not-yet-available, and unavailable states in `frontend/src/features/student-portal/pages/attendance-page.tsx` (FR-014, FR-034–FR-036)
- [ ] T093 [US2] Register `/portal/attendance` behind the portal session boundary in `frontend/src/app/portal-routes.tsx` (FR-001, FR-009)
- [ ] T094 [US2] Add US2 attendance and state strings to `frontend/src/i18n/student-portal.en.json` (FR-034, FR-037)
- [ ] T095 [US2] Register the attendance controller and service in `backend/src/student-portal/student-portal.module.ts` (FR-004, FR-011)

**Checkpoint**: User Story 2 works independently after US1 and does not depend on later stories.

---

## Phase 5: User Story 3 - View My Own Marks and Results (Priority: P3)

**Source**: STU-02 marks/results. **Goal**: A signed-in student sees only approved marks and published results for the active academic session, including supplied scores, totals, grades, and report-card content, with no ranking or comparison.

**Independent Test**: Sign in as a student with approved marks, unapproved marks, a published result, an unpublished result, no marks, no results, a source fault, and a wrong-session fault; verify each section's state and absence of hidden values.

### Tests for User Story 3 ⚠️

- [ ] T096 [P] [US3] Write failing contract tests for the marks source model consumed by `GET /portal/marks`: required `kind: "marks"`, approved-only marks, `score ≤ total`, optional supplied grade, and forbidden rank/average/estimate fields, plus the portal response shape in `backend/test/contract/academics-marks.contract.spec.ts` (FR-015, FR-016, FR-019; SC-004)
- [ ] T097 [P] [US3] Write failing contract tests for the results source model consumed by `GET /portal/results`: required `kind: "results"`, published-only results, report-card content, `sessionId` integrity, and forbidden unpublished or comparative fields, plus the portal response shape in `backend/test/contract/academics-results.contract.spec.ts` (FR-017–FR-019, FR-041; SC-004)
- [ ] T098 [P] [US3] Write failing integration tests for marks `available`, `empty`, `not_yet_available`, malformed payload, wrong session, no session, and unresolved enrollment in `backend/test/integration/marks.integration.spec.ts` (FR-015, FR-016, FR-020, FR-042; SC-004, SC-007, SC-015)
- [ ] T099 [P] [US3] Write failing integration tests for results `published`, `empty`, `not_yet_available`, unavailable source, wrong session, no session, and unresolved enrollment in `backend/test/integration/results.integration.spec.ts` (FR-017–FR-020, FR-042; SC-004, SC-007, SC-015)
- [ ] T100 [P] [US3] Write failing authorization tests for marks and results allow/deny, independent section grants, direct URL denial, and no other-student or comparative data in `backend/test/authorization/marks-results.authorization.spec.ts` (FR-004, FR-005, FR-019; SC-001, SC-002)
- [ ] T101 [P] [US3] Write failing Playwright tests for marks/results available, pending, empty, unavailable, and wrong-session journeys with no rank, download, or print action in `frontend/e2e/student-portal-marks-results.spec.ts` (FR-015–FR-020; SC-004, SC-010)

### Implementation for User Story 3

- [ ] T102 [US3] Implement marks use-case mapping with approved-only values, supplied totals and grades, no estimate or zero-fill, and active-session enforcement in `backend/src/student-portal/application/marks.service.ts` (FR-015, FR-016, FR-019, FR-041)
- [ ] T103 [US3] Implement results use-case mapping with published-only report-card content, supplied totals and grades, no recomputation or ranking, and active-session enforcement in `backend/src/student-portal/application/results.service.ts` (FR-017–FR-019, FR-041)
- [ ] T104 [US3] Implement `GET /portal/marks` with section authorization and audit-before-data behavior in `backend/src/student-portal/api/marks.controller.ts` (FR-004, FR-015, FR-038)
- [ ] T105 [US3] Implement `GET /portal/results` with section authorization and audit-before-data behavior in `backend/src/student-portal/api/results.controller.ts` (FR-004, FR-017, FR-038)
- [ ] T106 [P] [US3] Implement the marks response DTO with context (including the single `sessionName`), state, approved mark fields, `retryable`, and reason code, without a duplicate section-level session name in `backend/src/student-portal/api/dto/marks-view.dto.ts` (FR-020, FR-032, FR-034)
- [ ] T107 [P] [US3] Implement the results response DTO with context (including the single `sessionName`), state, published result content, `retryable`, and reason code, without a duplicate section-level session name in `backend/src/student-portal/api/dto/results-view.dto.ts` (FR-020, FR-032, FR-034)
- [ ] T108 [P] [US3] Implement the read-only marks table with subject, assessment, score, total, and optional grade in `frontend/src/features/student-portal/components/marks-table.tsx` (FR-015, FR-019)
- [ ] T109 [P] [US3] Implement the result card with title, term, published content, subjects, supplied totals, grade, and remarks and no download/print action in `frontend/src/features/student-portal/components/result-card.tsx` (FR-017–FR-019)
- [ ] T110 [US3] Implement the marks page with available, empty, not-yet-available, and unavailable states in `frontend/src/features/student-portal/pages/marks-page.tsx` (FR-020, FR-034–FR-036)
- [ ] T111 [US3] Implement the results page with published, empty, not-yet-available, and unavailable states in `frontend/src/features/student-portal/pages/results-page.tsx` (FR-018, FR-020, FR-034–FR-036)
- [ ] T112 [US3] Register `/portal/marks` and `/portal/results` behind the portal session boundary in `frontend/src/app/portal-routes.tsx` (FR-001, FR-009)
- [ ] T113 [US3] Add US3 marks, results, and state strings to `frontend/src/i18n/student-portal.en.json` (FR-034, FR-037)
- [ ] T114 [US3] Register the marks and results controllers and services in `backend/src/student-portal/student-portal.module.ts` (FR-004, FR-015, FR-017)

**Checkpoint**: User Story 3 works independently after US1 and does not depend on fee or event stories.

---

## Phase 6: User Story 4 - Receive My Own Fee Reminders (Priority: P4)

**Source**: STU-03. **Goal**: A signed-in student sees only their own outstanding fee reminders on home and in the dedicated fee section, with PKR amounts, due dates, text-stated overdue status, and no financial action.

**Independent Test**: Sign in as a student with upcoming and overdue dues, a student with no dues, a student with a failed fee source, and a student with no section grant; verify the reminder content, PKR formatting, text overdue labels, empty/unavailable states, home subset behavior, and absence of payment controls.

### Tests for User Story 4 ⚠️

- [ ] T115 [P] [US4] Write failing contract tests for `GET /portal/fee-reminders`, `PKR` currency, two-decimal positive amounts (reject `0.00`), ISO due dates, owner-supplied `upcoming`/`overdue`, and forbidden payment/receipt/challan/adjustment/waiver fields in `backend/test/contract/fees.contract.spec.ts` (FR-021–FR-025; SC-005)
- [ ] T116 [P] [US4] Write failing integration tests for fees available, empty, overdue, upcoming, source timeout, malformed payload, no section grant, and loading while context is `no_active_session` or `unresolved` in `backend/test/integration/fee-reminders.integration.spec.ts` (FR-021–FR-023, FR-042; SC-005, SC-007, SC-015)
- [ ] T117 [P] [US4] Write failing authorization tests for fee section allow/deny, home `not_granted`, direct URL denial, and other-student fee isolation in `backend/test/authorization/fee-reminders.authorization.spec.ts` (FR-004, FR-005; SC-001)
- [ ] T118 [P] [US4] Write failing home fee-summary tests proving the three-item cap, full visible count only in `available`, section-subset items, Fees-supplied order, and absent items/count in `empty`/`unavailable`/`not_granted` in `backend/test/integration/home-fee-summary.integration.spec.ts` (FR-040; SC-013)
- [ ] T119 [P] [US4] Write failing Playwright tests for fee available, overdue text, empty, unavailable, retry, PKR formatting, home summary, and absence of payment actions in `frontend/e2e/student-portal-fees.spec.ts` (FR-021–FR-025; SC-005, SC-009)
- [ ] T128 [P] [US4] Write failing home fee-summary state tests for empty, unavailable, `not_granted`, and independent failure isolation without stale items in `backend/test/integration/home-fee-summary-states.integration.spec.ts` (FR-040; SC-013)

### Implementation for User Story 4

- [ ] T120 [US4] Implement the fee reminder use case that preserves Fees order and owner `dueStatus`, never computes balance or overdue days, and loads in non-active contexts in `backend/src/student-portal/application/fee-reminders.service.ts` (FR-021–FR-023, FR-042)
- [ ] T121 [US4] Implement `GET /portal/fee-reminders` with section authorization and audit-before-data behavior in `backend/src/student-portal/api/fee-reminders.controller.ts` (FR-004, FR-021, FR-038)
- [ ] T122 [P] [US4] Implement the fee reminder response DTO with context, state, items, `retryable`, and reason code in `backend/src/student-portal/api/dto/fee-reminders-view.dto.ts` (FR-023, FR-032, FR-034)
- [ ] T123 [P] [US4] Implement the informational fee reminder card with PKR amount, due date, text-stated overdue status, and no payment/action affordance in `frontend/src/features/student-portal/components/fee-reminder-card.tsx` (FR-024, FR-025)
- [ ] T124 [US4] Implement the fee reminders page with available, empty "no outstanding fees", and unavailable states in `frontend/src/features/student-portal/pages/fee-reminders-page.tsx` (FR-023, FR-034–FR-036)
- [ ] T125 [US4] Register `/portal/fee-reminders` behind the portal session boundary in `frontend/src/app/portal-routes.tsx` (FR-001, FR-009)
- [ ] T126 [US4] Add US4 fee, overdue, empty, and informational strings to `frontend/src/i18n/student-portal.en.json` (FR-025, FR-034, FR-037)
- [ ] T127 [US4] Register the fee controller and service in `backend/src/student-portal/student-portal.module.ts` (FR-004, FR-021)

**Checkpoint**: User Story 4 works independently after US1 and preserves the informational-only boundary.

---

## Phase 7: User Story 5 - Receive My Own Event Reminders (Priority: P5)

**Source**: STU-04. **Goal**: A signed-in student sees only published, audience-matched events within the next seven school-time days, including current schedules for published/postponed events and cancellation notices for cancelled events, with no registration or messaging.

**Independent Test**: Sign in as a student with published, postponed, cancelled, completed, audience-mismatched, out-of-window, and no events; verify exactly which reminders appear, which schedule is shown, ordering, home subset behavior, and absence of registration actions.

### Tests for User Story 5 ⚠️

- [ ] T129 [P] [US5] Write failing contract tests for the event source model consumed by `GET /portal/event-reminders`: lifecycle enums, null `currentSchedule` for cancelled events, required schedule for published/postponed, `endsAt ≥ startsAt`, and forbidden audience/cost/registration/messaging fields, plus the portal response shape in `backend/test/contract/events.contract.spec.ts` (FR-026–FR-031; SC-006)
- [ ] T130 [P] [US5] Write failing integration tests for events available, empty, published, postponed, cancelled, completed, audience mismatch, out-of-window, source timeout, malformed payload, missing time zone, no active session, and unresolved enrollment in `backend/test/integration/event-reminders.integration.spec.ts` (FR-026–FR-031, FR-042; SC-006, SC-007, SC-015)
- [ ] T131 [P] [US5] Write failing authorization tests for event section allow/deny, home `not_granted`, direct URL denial, and no hint of unpublished or untargeted events in `backend/test/authorization/event-reminders.authorization.spec.ts` (FR-004, FR-005, FR-027; SC-001)
- [ ] T132 [P] [US5] Write failing home event-summary tests proving nearest-first three-item cap, full visible count only in `available`, section-subset items, cancelled-notice handling, empty/unavailable states without hidden counts, and no Events call in non-active context in `backend/test/integration/home-event-summary.integration.spec.ts` (FR-040, FR-042; SC-013)
- [ ] T133 [P] [US5] Write failing Playwright tests for event available, empty, postponed, cancelled, completed exclusion, seven-day window, ordering, home summary, and absence of registration/RSVP/ticket/cost/messaging actions in `frontend/e2e/student-portal-events.spec.ts` (FR-026–FR-031; SC-006, SC-010)

### Implementation for User Story 5

- [ ] T134 [US5] Implement the event reminder use case with school-time-zone windowing, nearest-first ordering, current schedules, cancellation notices, and no completed/unpublished/untargeted data in `backend/src/student-portal/application/event-reminders.service.ts` (FR-026–FR-031, FR-042)
- [ ] T135 [US5] Implement `GET /portal/event-reminders` with section authorization and audit-before-data behavior in `backend/src/student-portal/api/event-reminders.controller.ts` (FR-004, FR-026, FR-038)
- [ ] T136 [P] [US5] Implement the event reminder response DTO with context, state, lifecycle, lifecycle-conditioned current `startsAt`/`endsAt`/`location`, `retryable`, and reason code in `backend/src/student-portal/api/dto/event-reminders-view.dto.ts` (FR-028–FR-030, FR-032, FR-034)
- [ ] T137 [P] [US5] Implement the informational event reminder card with title, current schedule, location, cancellation notice, and no registration/RSVP/ticket/cost/messaging affordance in `frontend/src/features/student-portal/components/event-reminder-card.tsx` (FR-029, FR-031)
- [ ] T138 [US5] Implement the event reminders page with available, empty, and unavailable states in `frontend/src/features/student-portal/pages/event-reminders-page.tsx` (FR-030, FR-034–FR-036)
- [ ] T139 [US5] Register `/portal/event-reminders` behind the portal session boundary in `frontend/src/app/portal-routes.tsx` (FR-001, FR-009)
- [ ] T140 [US5] Add US5 event, cancellation, empty, and informational strings to `frontend/src/i18n/student-portal.en.json` (FR-029, FR-034, FR-037)
- [ ] T141 [US5] Register the event controller and service in `backend/src/student-portal/student-portal.module.ts` (FR-004, FR-026)

**Checkpoint**: All five user stories are independently functional and all STU-01–STU-04 views exist.

---

## Phase 8: Polish & Cross-Cutting Concerns

**Purpose**: Prove accessibility, localization, privacy, persistence absence, failure isolation, performance, production safety, documentation, and final traceability across all stories.

- [ ] T142 [P] Write and run Playwright plus axe accessibility journeys for keyboard-only home and every section/state, visible focus, programmatic names, associated feedback, non-color-only meaning, WCAG 2.2 AA contrast, documented viewports and breakpoints, 200% text enlargement and 400% reflow, and no hidden actions or horizontal page scroll except a labeled data table; complete and record the manual keyboard and screen-reader review in `frontend/e2e/student-portal-accessibility.spec.ts` and `docs/verification/student-portal-accessibility.md` (FR-036; SC-010)
- [ ] T143 [P] Write and run Playwright localization and presentation checks for externalized English strings, school time zone, `en-PK` dates/numbers, and PKR formatting in `frontend/e2e/student-portal-localization.spec.ts` (FR-037)
- [ ] T144 [P] Write failing privacy/log-capture integration tests proving no student names, amounts, scores, attendance statuses, event titles, raw payloads, passwords, or secrets appear in logs, audit, or Problem Details in `backend/test/integration/portal-privacy-logs.integration.spec.ts` (FR-033, FR-038; SC-002, SC-012)
- [ ] T145 [P] Write failing schema-inspection tests proving no `student_portal_*` table, no `0005_student_portal` migration, and no source-data copies or portal cache exist in `backend/test/integration/no-portal-persistence.integration.spec.ts` (FR-010; SC-011)
- [ ] T146 [P] Write and run fixture-backed performance tests for section p95 ≤ 800 ms, home p95 ≤ 1.2 s, 2 s adapter timeout, and one bounded source call per section in `backend/test/integration/portal-performance.integration.spec.ts` (delivery check, not a product success criterion; record in release evidence, not the SC traceability matrix)
- [ ] T147 [P] Write failing cross-section failure-isolation and source-change tests proving one timeout or malformed payload leaves other sections usable and only the affected home summary unavailable, and that approved attendance/marks, fee amounts, event lifecycle, and active session/class changes while signed in are re-read without mixing old and new values in `backend/test/integration/failure-isolation.integration.spec.ts` (FR-035, FR-040; SC-007)
- [ ] T148 [P] Write failing session-integrity tests proving attendance, marks, and results payloads with a mismatched `sessionId` become unavailable and prior-session records never render in `backend/test/integration/session-integrity.integration.spec.ts` (FR-041, FR-042; SC-014)
- [ ] T149 [P] Write failing direct-object tests proving query, body, path, and bookmark identifier attempts are ignored or rejected with no other-student existence disclosure in `backend/test/integration/direct-object.integration.spec.ts` (FR-003, FR-005, FR-009; SC-002)
- [ ] T150 [P] Write failing production-startup tests proving `PORTAL_SOURCE_MODE=fixture` is refused in production and no fixture fallback is reachable in `backend/test/integration/production-adapter-startup.integration.spec.ts` (FR-033, FR-035)
- [ ] T151 [P] Write the student procedure, supported states, privacy notes, and support boundaries in `docs/student-portal.md`
- [ ] T152 [P] Write the STU-01–STU-04 to FR/SC/task/test traceability matrix with no orphan requirements, no product SC claimed for delivery-only checks such as T146, and explicit SC-008/SC-009/SC-010 execution evidence in `docs/verification/student-portal-traceability.md`
- [ ] T153 [P] Record the scope audit against every explicit exclusion and confirm no new role or broadened permission in `docs/verification/student-portal-scope-audit.md` (FR-039; SC-011)
- [ ] T154 [P] Write and execute the SC-008/SC-009 scripted usability and comprehension study with 12 representative students (not proxies), recording the protocol, participants, tasks, first-attempt two-minute completion, median time to first section, first-response comprehension, and result tables in `docs/verification/student-portal-usability.md`
- [ ] T155 Run all quickstart automated commands in fixture mode, execute Scenario 12 including the documented viewports, text enlargement, contrast, and manual keyboard/screen-reader review, verify the existing audit backup/restore preserves append-only events, and capture pass/fail evidence, response headers, audit samples, performance delivery checks, and scenario results in `docs/verification/student-portal-release.md`
- [ ] T156 Update `docs/verification/student-portal-traceability.md` with final task and test evidence, confirm every STU-01–STU-04 requirement is covered, and record the residual dependency gap: `ROL-01`–`ROL-03` do not supply user-role assignment or student-account linkage, so production remains denied until an approved boundary supplies both; the Academics, Fees, Events, Settings, and audit adapters must also be supplied by their owners because fixtures are never a production fallback

**Checkpoint**: All stories pass independently and together; evidence is recorded; the feature remains read-only and within STU-01–STU-04.

---

## Traceability: User Stories to STU Requirements

| Story | Source | Primary FRs | Primary SCs | Task range |
|---|---|---|---|---|
| US1 Sign in and reach only my own portal | STU-01 | FR-001–FR-009, FR-032–FR-040 | SC-001, SC-002, SC-012, SC-013 | T052–T081 |
| US2 View my own attendance | STU-02 (attendance) | FR-010–FR-014, FR-032–FR-037, FR-041–FR-042 | SC-003, SC-007, SC-010, SC-014, SC-015 | T082–T095 |
| US3 View my own marks and results | STU-02 (marks/results) | FR-015–FR-020, FR-032–FR-037, FR-041–FR-042 | SC-004, SC-007, SC-010, SC-014, SC-015 | T096–T114 |
| US4 Receive my own fee reminders | STU-03 | FR-021–FR-025, FR-032–FR-037, FR-040 | SC-005, SC-009, SC-013 | T115–T128 |
| US5 Receive my own event reminders | STU-04 | FR-026–FR-031, FR-032–FR-037, FR-040 | SC-006, SC-010, SC-013 | T129–T141 |
| Cross-cutting quality and evidence | STU-01–STU-04 | FR-032–FR-039, FR-042 | SC-007–SC-015 | T142–T156 |

**Dependency note**: The identity student link, student-role assignment, Academics, Fees, Events, and Settings boundaries are external dependencies. `ROL-01`–`ROL-03` cover role creation, permission assignment, and user creation only; they do not supply user-to-role assignment or a student-to-account link. Fixtures are development/test only. Until an approved production boundary supplies both, the portal must deny access rather than fabricate a link, session, enrollment, or source response.

---

## Dependencies & Execution Order

### Phase Dependencies

- **Setup (Phase 1)**: No dependencies; can start immediately.
- **Foundational (Phase 2)**: Depends on Setup; blocks every user story.
- **User Story 1 (Phase 3)**: Depends on Foundational; establishes the session, identity, and home boundary required by all later portal views.
- **User Stories 2–5 (Phases 4–7)**: Depend on Foundational and US1; after US1 they may run in parallel because they touch separate controllers, services, DTOs, pages, cards, and test files.
- **Polish (Phase 8)**: Depends on every desired user story and the final module/route registrations.

### User Story Dependencies

- **US1 (P1)**: No dependency on other stories; MVP.
- **US2 (P2)**: Requires US1 access guard and shell; independently testable through `/portal/attendance`.
- **US3 (P3)**: Requires US1 access guard and shell; independently testable through `/portal/marks` and `/portal/results`; does not depend on US2, US4, or US5.
- **US4 (P4)**: Requires US1 access guard and home hook; independently testable through `/portal/fee-reminders` and the fee summary.
- **US5 (P5)**: Requires US1 access guard and home hook; independently testable through `/portal/event-reminders` and the event summary.

### Within Each User Story

1. Write all listed tests and prove they fail for the intended reason.
2. Implement DTOs/models, then services, then controllers, then UI components/pages, then route/i18n/module registration.
3. Run that story’s contract, integration, authorization, audit (where applicable), and E2E suites.
4. Do not start the next story until the current checkpoint passes independently.

### Parallel Opportunities

- All Setup tasks marked `[P]` can run in parallel.
- All Foundational test tasks marked `[P]` can run in parallel; domain and adapter implementations can follow their failing tests.
- Adapter implementations for different sources marked `[P]` can run in parallel.
- Fixture files marked `[P]` can run in parallel once port shapes and manifest fields are agreed.
- Within each story, all test files marked `[P]` can be written in parallel; independent DTO/component files can also run in parallel.
- After US1, US2, US3, US4, and US5 can be assigned to different developers, provided each developer owns their story’s module/route/i18n updates sequentially.

---

## Parallel Example: User Story 1

```bash
# Launch US1 failing tests in parallel:
Task: "Write access integration tests in backend/test/integration/portal-access.integration.spec.ts"
Task: "Write authorization tests in backend/test/authorization/portal-authorization.spec.ts"
Task: "Write audit tests in backend/test/audit/portal-access.audit.spec.ts"
Task: "Write home tests in backend/test/integration/home.integration.spec.ts"
Task: "Write no-store tests in backend/test/integration/no-store.integration.spec.ts"
Task: "Write Playwright auth/session tests in frontend/e2e/student-portal-auth.spec.ts and frontend/e2e/student-portal-session.spec.ts"

# After T060 and T066 exist, these independent files can be built in parallel:
Task: "Implement frontend API client in frontend/src/features/student-portal/hooks/portal-api-client.ts"
Task: "Implement context header in frontend/src/features/student-portal/components/context-header.tsx"
Task: "Implement navigation in frontend/src/features/student-portal/components/portal-navigation.tsx"
Task: "Implement home summary in frontend/src/features/student-portal/components/home-reminder-summary.tsx"
```

## Parallel Example: User Stories 2–5

```bash
# After US1 is green, start one independent test suite per story:
Task: "Write attendance tests in backend/test/contract/academics-attendance.contract.spec.ts"
Task: "Write marks/results tests in backend/test/contract/academics-marks.contract.spec.ts and backend/test/contract/academics-results.contract.spec.ts"
Task: "Write fee tests in backend/test/contract/fees.contract.spec.ts"
Task: "Write event tests in backend/test/contract/events.contract.spec.ts"

# Story-specific implementation files do not overlap:
Task: "Implement attendance service/controller/DTO"
Task: "Implement marks/results services/controllers/DTOs"
Task: "Implement fee service/controller/DTO"
Task: "Implement event service/controller/DTO"
```

---

## Implementation Strategy

### MVP First (User Story 1 Only)

1. Complete Phase 1: Setup.
2. Complete Phase 2: Foundational, including source contracts, access resolution, audit, fixtures, and harness.
3. Complete Phase 3: US1.
4. Run `backend/test/integration/portal-access.integration.spec.ts`, `backend/test/authorization/portal-authorization.spec.ts`, `backend/test/integration/home.integration.spec.ts`, `backend/test/integration/no-store.integration.spec.ts`, and `frontend/e2e/student-portal-auth.spec.ts`.
5. Stop, validate the MVP, and deploy or demo only if the access boundary and no-store behavior are proven.

### Incremental Delivery

1. Setup + Foundational → shared boundary ready.
2. US1 → sign-in, own-identity home, summaries, session isolation → demo MVP.
3. US2 → attendance → demo STU-02 attendance.
4. US3 → marks and results → demo complete STU-02.
5. US4 → fee reminders → demo STU-03.
6. US5 → event reminders → demo STU-04.
7. Polish → accessibility, responsive/text-enlargement/manual review, localization, privacy, performance, audit backup/restore, release evidence.

### Parallel Team Strategy

1. One team completes Setup + Foundational.
2. One developer completes US1 because it owns the shared guard, home, shell, and frontend query boundary.
3. After US1, assign US2, US3, US4, and US5 to separate developers. Each developer owns their story’s tests, service, controller, DTO, page, card, i18n keys, and module registration.
4. One reviewer owns cross-cutting failures, audit, no-store, privacy, and the final traceability evidence.

---

## Notes

- `[P]` means different files and no incomplete dependency. Route and i18n registration tasks are intentionally not `[P]` because they update shared files sequentially.
- Tests must be written before implementation and must fail for the intended reason, not because of missing imports or fixture setup.
- Fixture mode is limited to explicit test/development configuration. Production startup must refuse fixture adapters and must never fall back to sample data.
- The portal owns no persistent data and writes only append-only audit events through the existing boundary.
- Every protected read must re-check session, student role, base capability, identity link, context, and section capability at execution time.
- Empty, not-yet-available, unavailable, and denied must remain textually and structurally distinct; no stale or partial data may be presented as current.
- Home summaries carry `totalCount` only when `available`; `empty`, `unavailable`, and `not_granted` summaries carry no items and no hidden count. A `not_granted` section and its summary agree in both directions.
- A home read writes one audit event with overall `sectionState` plus independent `summaryStates.fees` and `summaryStates.events`; every `portal.read` includes `studentId`, and authentication-boundary events are reused rather than duplicated.
- The portal never supplies a student, class, section, session, or record identifier from the client, and no portal view exposes internal identifiers, approval flags, audience rules, ranks, averages, positions, payment actions, or registration actions.
- Accessibility evidence includes the documented viewports and breakpoints, 200% text enlargement, 400% reflow, WCAG 2.2 AA contrast, automated checks, and manual keyboard and screen-reader review. No hidden required action or horizontal page scroll exists except within a labeled data-table region.
- If the workspace is not yet scaffolded from `specs/001-roles-permissions/plan.md`, create only the feature-owned files named here; do not invent a parallel application structure.
- Commit after each task or logical group once the workspace is a Git repository.
