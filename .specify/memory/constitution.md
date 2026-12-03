<!--
Sync Impact Report
- Version change: unversioned template -> 1.0.0
- Modified principles:
  - Placeholder Principle 1 -> I. Requirements Authority and Traceability
  - Placeholder Principle 2 -> II. Module Ownership and Separation
  - Placeholder Principle 3 -> III. Least-Privilege Access Control
  - Placeholder Principle 4 -> IV. Authentication and Authorization Enforcement
  - Placeholder Principle 5 -> V. Privacy and Secure Data Handling
- Added principles:
  - VI. Immutable Auditability and Historical Integrity
  - VII. Validation and Duplicate Prevention
  - VIII. Test-First Verification
  - IX. Reliability, Recovery, and Observability
  - X. Accessible, Localizable, and Context-Correct Interfaces
- Added sections:
  - Engineering and Operational Constraints
  - Development Workflow and Quality Gates
- Removed sections: None; placeholder sections were concretized.
- Follow-up TODOs: None.
-->

# School ERP System Constitution

## Core Principles

### I. Requirements Authority and Traceability

- `Requirements.md` MUST be the sole authoritative source of product requirements and product
  scope. This constitution governs delivery quality and process but MUST NOT introduce product
  features, actors, workflows, reports, integrations, or business rules.
- Every specification, plan, task, implementation change, test, and acceptance result MUST trace
  to an identifiable requirement in `Requirements.md`.
- Work that cannot be traced to `Requirements.md` MUST be rejected as out of scope or proposed as
  an explicit requirements amendment before implementation.
- Acceptance criteria MUST be objective and measurable: each criterion MUST identify an observable
  input or precondition, the expected result, and an unambiguous pass/fail method.
- Scope changes MUST update `Requirements.md` through an approved change before dependent artifacts
  or code are changed. Derived artifacts MUST NOT silently broaden or reinterpret scope.

Rationale: one controlled source prevents undocumented product expansion and makes delivery
decisions auditable.

### II. Module Ownership and Separation

- Every module MUST have one documented responsibility, an accountable owner, and explicit public
  boundaries for the data and operations it owns.
- A module MUST NOT read or modify another module's private state except through an approved,
  documented interface. Shared behavior MUST reside in a deliberately owned shared component, not
  be duplicated across modules.
- Presentation, application or workflow logic, domain rules, persistence, and external integration
  concerns MUST remain separated sufficiently to test and change each responsibility independently.
- Dependency direction MUST be explicit and free of cycles. Any exception MUST be documented and
  approved during review.

Rationale: clear ownership limits coupling, conflicting rules, and unauthorized data access.

### III. Least-Privilege Access Control

- Access MUST use role-based permissions derived only from roles and capabilities authorized by
  `Requirements.md`; implementation MUST NOT invent additional product roles or privileges.
- Every role MUST receive the minimum data access and actions required for its documented duties.
  Access MUST be denied by default when no explicit permission grants it.
- Permission checks MUST account for applicable school, campus, class, section, record ownership,
  and other scope boundaries defined by `Requirements.md`.
- Privileged access SHOULD be time-bounded or narrowly scoped where the approved requirements and
  operating environment support it. Any broader privilege MUST be justified and approved.
- Authorization tests MUST prove both permitted and forbidden cases for each protected operation.

Rationale: explicit least privilege limits accidental exposure and abuse of school information.

### IV. Authentication and Authorization Enforcement

- All non-public entry points MUST authenticate the caller before processing protected data or
  actions. Authentication failure MUST reveal no protected information.
- Authorization MUST be enforced server-side at every protected operation and object access, not
  only in navigation or user-interface visibility.
- Sessions, tokens, password flows, and account recovery MUST use current secure practices,
  bounded lifetimes, revocation where applicable, and protection against replay and fixation.
- Sensitive actions MUST re-evaluate authorization at execution time. Client-supplied role,
  ownership, price, balance, mark, attendance, salary, or permission claims MUST NOT be trusted.
- Authentication and authorization failures MUST be recorded securely without logging secrets or
  unnecessarily exposing private information.

Rationale: defense at each trust boundary prevents interface bypass from becoming a data breach.

### V. Privacy and Secure Data Handling

- Student, guardian, teacher, staff, salary, attendance, marks, fee, and financial information MUST
  be classified as private and accessed, displayed, exported, logged, retained, and disposed of
  only for an authorized purpose defined by `Requirements.md` and applicable policy.
- Data collection and disclosure MUST be minimized to the fields required for the current
  authorized operation. Lists, reports, exports, notifications, and diagnostics MUST apply the same
  permission and privacy rules as primary screens and APIs.
- Credentials, secrets, encryption keys, tokens, and private files MUST NOT be committed to source
  control, embedded in client code, placed in public storage, or written to ordinary logs. They
  MUST use approved secret management, access controls, and encryption in transit and at rest where
  supported by the operating environment.
- Private downloads and files MUST use authorization checks and non-public storage. Temporary copies
  MUST have controlled lifetimes and secure cleanup.
- Production data MUST NOT be used in development or tests unless explicitly approved, minimized,
  and irreversibly de-identified.

Rationale: school records can harm individuals if exposed, combined, or retained without need.

### VI. Immutable Auditability and Historical Integrity

- Sensitive actions MUST create an append-only audit event containing the actor, action, timestamp,
  affected entity, outcome, and sufficient before/after or change context to investigate the event
  without recording secrets or excessive private data.
- Audit events MUST be protected from alteration and deletion by ordinary application users,
  administrators, and the action being audited. Access to audit data MUST itself be restricted and
  audited where supported.
- Financial, academic, attendance, payroll, and permission history MUST NOT be silently deleted,
  overwritten, or rewritten. Corrections MUST preserve the prior value and record the reason,
  actor, time, and replacement, reversal, or superseding entry.
- Destructive or bulk operations MUST require explicit intent, applicable authorization, and an
  auditable result. If `Requirements.md` permits deletion, the implementation MUST preserve the
  history needed for accountability and applicable retention rules.
- Tests MUST verify audit creation and historical preservation for every sensitive state change.

Rationale: immutable evidence supports dispute resolution, financial accountability, and safe
correction of school records.

### VII. Validation and Duplicate Prevention

- All untrusted input MUST be validated at the authoritative server boundary for type, format,
  range, required fields, referential integrity, allowed state transitions, and business rules
  defined by `Requirements.md`.
- Client-side validation SHOULD provide immediate accessible feedback, but MUST NOT replace
  server-side validation.
- Duplicate prevention MUST use normalized identifiers and enforceable uniqueness rules for every
  entity or transaction that `Requirements.md` identifies as unique. Race conditions MUST be
  addressed with database constraints, transactions, idempotency, or equivalent controls.
- A rejected duplicate or invalid request MUST produce a clear, non-sensitive error and MUST NOT
  leave partial state.
- Validation and duplicate rules MUST have boundary, negative, concurrency where applicable, and
  regression tests.

Rationale: authoritative validation protects data quality and prevents double posting or ambiguous
records.

### VIII. Test-First Verification

- Every behavior change MUST begin with traceable automated tests derived from measurable acceptance
  criteria. New tests MUST be observed failing for the intended reason before implementation and
  passing afterward, followed by refactoring while the suite remains green.
- Unit tests MUST cover domain rules and boundary conditions. Integration tests MUST cover module,
  persistence, and external-interface contracts. Authorization tests MUST cover allow and deny
  paths. End-to-end tests MUST cover each critical user journey identified by `Requirements.md`.
- Defect fixes MUST include a regression test that fails without the fix.
- Tests MUST be deterministic, isolated, repeatable, and suitable for automated execution. Required
  tests MUST pass before review completion; skipped or quarantined tests MUST have an approved,
  time-bounded exception.
- Test evidence MUST map acceptance criteria to the level of test that proves them. Coverage numbers
  MAY support review but MUST NOT substitute for behavior-focused assertions.

Rationale: test-first evidence exposes misunderstandings before implementation and prevents silent
regression.

### IX. Reliability, Recovery, and Observability

- Operations that change financial, academic, attendance, payroll, or permission state MUST be
  atomic or have a tested recovery path; errors MUST NOT produce silent partial success.
- Errors MUST be handled at defined boundaries, return safe and actionable messages, preserve the
  original diagnostic context, and avoid exposing stack traces, credentials, or private data.
- Logs and metrics MUST be structured enough to correlate a request or job, identify failures and
  abnormal behavior, and support investigation. Security-relevant and sensitive failures MUST
  produce actionable alerts appropriate to the operating environment.
- Backups for in-scope persistent records and private files MUST be encrypted, access-controlled,
  retained according to approved policy, and monitored. Restoration MUST be exercised on a defined
  schedule and after material storage changes, with recorded evidence that data is complete,
  readable, and consistent.
- Recovery objectives and backup frequency MUST be measurable and derived from `Requirements.md` or
  an approved operational policy; assumptions MUST be documented before release.

Rationale: recoverability and observable failures are required to trust records that affect school
operations and people.

### X. Accessible, Localizable, and Context-Correct Interfaces

- User interfaces MUST be keyboard operable, expose programmatic names and relationships, preserve
  visible focus, provide adequate contrast, associate errors with fields, and avoid relying only on
  color. Automated checks and manual keyboard and screen-reader review MUST verify critical journeys.
- Interfaces MUST remain usable without horizontal page scrolling or hidden required actions at the
  supported viewport sizes defined by the plan. Responsive behavior MUST be tested at documented
  breakpoints and with text enlargement.
- English MUST be supported as the base interface language. User-facing text, dates, numbers, and
  messages MUST be externalized so additional languages can be configured without changing domain
  logic; only languages authorized by `Requirements.md` MUST be shipped.
- Where `Requirements.md` supports Pakistani context, interfaces and outputs MUST use the specified
  Pakistani school terminology, calendar conventions, date presentation, and PKR currency format.
  Stored dates and monetary values MUST remain unambiguous and locale-independent.
- Accessibility, responsive behavior, and localization MUST be included in acceptance criteria for
  every affected interface.

Rationale: school users need interfaces that work across abilities, devices, languages, and the
approved local context.

## Engineering and Operational Constraints

- Architecture MUST be the simplest design that satisfies `Requirements.md` and this constitution.
  New layers, services, abstractions, dependencies, and infrastructure MUST have a concrete current
  need and documented trade-off; speculative extensibility MUST NOT be accepted.
- Code SHOULD favor small cohesive units, explicit data flow, conventional patterns, and readable
  names over cleverness. Departures MUST be justified in review with evidence of lower risk or
  complexity.
- Public interfaces, stored data, configuration, and supported workflows SHOULD remain backward
  compatible. A necessary breaking change MUST have explicit approval, migration and rollback
  steps, versioned contracts where applicable, and tests for the transition.
- Each module and public interface MUST document its responsibility, owner, inputs, outputs,
  permission model, failure behavior, and operational assumptions. Material decisions MUST be
  recorded close to the affected design or code.
- Documentation MUST change in the same work item as the behavior it describes. Stale or missing
  documentation is a release blocker for affected behavior.
- Private configuration and files MUST have documented ownership, storage, rotation or retention,
  backup where applicable, and revocation or disposal procedures.

## Development Workflow and Quality Gates

Every feature MUST pass the following gates in order before it is declared complete:

1. **Specification**: state traceable requirements, actors, boundaries, measurable acceptance
   criteria, security and privacy impact, and explicit out-of-scope behavior without expanding
   `Requirements.md`.
2. **Clarification**: resolve material ambiguity, contradictory acceptance criteria, permissions,
   data ownership, failure behavior, and edge cases. Unresolved material questions MUST block
   planning.
3. **Planning**: define module ownership, interfaces, data handling, authorization enforcement,
   audit needs, compatibility, migration and recovery needs, test strategy, and operational impact.
4. **Task generation**: produce dependency-ordered, independently verifiable tasks that retain
   requirement and acceptance-criterion traceability. Tests and safeguards MUST precede or accompany
   implementation tasks.
5. **Read-only analysis**: inspect the specification, plan, and tasks for contradictions, omissions,
   untraceable scope, constitution violations, and inadequate acceptance coverage. Findings MUST be
   resolved in the appropriate artifact before implementation proceeds.
6. **Automated testing**: implement through the red-green-refactor cycle and pass required unit,
   integration, authorization, regression, and end-to-end suites. Security, validation, audit,
   accessibility, localization, backup, and recovery checks MUST be run where affected.
7. **Review**: at least one qualified reviewer other than the author MUST verify traceability,
   acceptance evidence, code quality, documentation, compatibility, data protection, and
   constitution compliance. Material findings MUST be resolved or covered by an approved exception.

Completion MUST include reproducible evidence that every acceptance criterion passed, required tests
passed, documentation is current, and no unresolved high-severity review finding remains. A failed
or skipped gate MUST prevent completion unless Governance authorizes a documented exception.

## Governance

- This constitution is the controlling standard for project delivery and engineering quality.
  `Requirements.md` remains the sole authority for product requirements and scope; where governance
  guidance conflicts with a product artifact, the product artifact MUST be corrected without
  inventing scope.
- An amendment MUST be proposed as a reviewed change to this file with rationale, affected
  principles, migration or remediation impact, and a Sync Impact Report. Approval MUST come from the
  project owner or the owner's explicitly designated governance authority before the amendment takes
  effect.
- Constitution versions MUST follow semantic versioning: MAJOR for removal or incompatible
  redefinition of a principle or governance obligation; MINOR for a new principle, section, or
  materially expanded obligation; PATCH for non-semantic clarification, typo correction, or wording
  improvement. Ratification remains the original adoption date; Last Amended changes on every
  approved amendment.
- Every specification, plan, task set, implementation review, and release decision MUST include an
  explicit constitution compliance check. The reviewer MUST record pass/fail evidence for applicable
  principles and MUST reject unexplained non-compliance.
- `MUST` and `MUST NOT` are mandatory. `SHOULD` and `SHOULD NOT` are mandatory unless a
  documented exception demonstrates why compliance is impractical and how equivalent risk control
  is achieved.
- An exception MUST identify its scope, owner, rationale, risk, compensating controls, approval,
  expiry date, and remediation plan. Exceptions MUST be narrow, time-bounded, discoverable during
  review, and re-approved before expiry; an exception MUST NOT amend product scope.
- Releases MUST NOT proceed with an unapproved constitutional violation. Emergency approval MUST be
  documented by the project owner or designated governance authority and followed by a reviewed
  remediation or amendment within the approved exception period.
- Compliance records, approvals, review evidence, and exceptions MUST be retained with the affected
  work so future reviewers can reproduce the decision.

**Version**: 1.0.0 | **Ratified**: 2026-12-03 | **Last Amended**: 2026-12-03
