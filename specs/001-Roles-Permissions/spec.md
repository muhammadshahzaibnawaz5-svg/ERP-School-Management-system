# Feature Specification: Roles and Permissions

**Feature Branch**: `001-roles-permissions`

**Created**: 2026-12-03

**Status**: Draft — literal ROL-01/ROL-02/ROL-03 scope

**Input**: User description: "Create the Roles and Permissions feature using only ROL-01, ROL-02, ROL-03 from Requirements.md. Authorized administrators can create users and roles and assign permissions. Define prioritized user scenarios, role and user lifecycle behavior, permission assignment, permission-denied behavior, validation, duplicate prevention, security boundaries, audit history, edge cases, assumptions, dependencies, source-requirement traceability, and measurable technology-agnostic success criteria. Clearly identify in-scope and out-of-scope behavior. Do not introduce requirements unsupported by Requirements.md."

## Scope Authority

`Requirements.md` is unchanged and contains only ROL-01 (Create roles), ROL-02 (Assign Permissions), and ROL-03 (Create users). This specification intentionally implements only those literal requirements. Authentication, authorization policy, permission catalog ownership, and audit storage are existing or platform-provided dependencies; this feature does not define new administrator types, permission definitions, credentials, revocation, status changes, or user-role assignment.

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Create a Role (Priority: P1)

An authenticated administrator who is authorized by the existing security boundary to create roles submits a uniquely identifiable role so that it is available for permission assignment.

**Why this priority**: A role is the target of permission assignment and is the foundation of the feature.

**Independent Test**: With an existing authorized administrator and permission catalog, submit valid role information and observe exactly one new role with no permissions.

**Acceptance Scenarios**:

1. **Given** an authenticated authorized administrator and no role has the same normalized identifier, **When** valid role information is submitted, **Then** exactly one role is created with its default active state and no permissions.
2. **Given** a role already has the same normalized identifier, **When** that identifier is submitted again, **Then** no second role is created and a clear duplicate message is shown.
3. **Given** required role information is missing or invalid, **When** it is submitted, **Then** no role is created and the invalid input is identified without sensitive disclosure.
4. **Given** the caller is unauthenticated or lacks the existing authorization for role creation, **When** role creation is attempted, **Then** it is denied with no state change or protected-detail disclosure.

---

### User Story 2 - Assign Permissions to a Role (Priority: P1)

An authenticated administrator who is authorized by the existing security boundary selects one or more existing permissions from the permission catalog and assigns them to an existing role.

**Why this priority**: Permission assignment is the access-control value of ROL-02.

**Independent Test**: Starting with an existing role and catalog, assign valid permissions and verify that only those permissions are associated with the role while existing assignments remain unchanged.

**Acceptance Scenarios**:

1. **Given** an existing role, existing catalog permissions, and an authorized administrator, **When** valid permissions not already assigned are submitted, **Then** each is assigned once and existing assignments remain unchanged.
2. **Given** a permission is already assigned to the role, **When** it is submitted again, **Then** no duplicate association is created and a clear outcome is shown.
3. **Given** the role or a selected permission is missing, inactive, or otherwise not valid at submission time, **When** the assignment is submitted, **Then** the whole request is rejected with no partial assignment.
4. **Given** the caller lacks authorization to assign the requested permission, **When** the assignment is submitted, **Then** it is denied with no state change or protected-detail disclosure.

---

### User Story 3 - Create a User (Priority: P2)

An authenticated administrator who is authorized by the existing security boundary creates one user using the identity information required by the existing account policy.

**Why this priority**: User creation is explicitly required by ROL-03 and can be delivered independently of role and permission management.

**Independent Test**: With an authorized administrator and existing account policy, submit valid unique user information and observe exactly one new user record.

**Acceptance Scenarios**:

1. **Given** an authenticated authorized administrator and an unused normalized user identifier, **When** all required account information is submitted, **Then** exactly one user is created.
2. **Given** a user already has the same normalized unique identifier, **When** it is submitted again, **Then** no second user is created and a clear duplicate message is shown.
3. **Given** required user information is missing or invalid, **When** it is submitted, **Then** no user is created and each invalid input is identified without account or security disclosure.
4. **Given** the caller is unauthenticated or lacks the existing authorization for user creation, **When** user creation is attempted, **Then** it is denied with no state change or protected-detail disclosure.

---

### User Story 4 - Protect Administrative Actions (Priority: P1)

The system denies role creation, permission assignment, and user creation whenever the caller is unauthenticated or lacks the specific authorization supplied by the existing security boundary.

**Why this priority**: These operations affect access to the school system and must not be bypassable through the interface.

**Independent Test**: For each of the three operations, attempt the action while unauthenticated and while authenticated without the required authorization; every attempt is denied and leaves feature state unchanged.

**Acceptance Scenarios**:

1. **Given** an unauthenticated caller, **When** any in-scope operation is attempted, **Then** access is denied, no protected details are disclosed, and no feature state changes.
2. **Given** an authenticated caller lacking authorization for the specific operation, **When** it is attempted, **Then** access is denied with a non-sensitive message and no state changes.
3. **Given** authorization, target existence, permission validity, or duplicate state changes after a form is opened, **When** the request is submitted, **Then** current server-side state prevails and the request is accepted or rejected atomically.
4. **Given** an in-scope action succeeds, fails validation, is a duplicate, or is denied, **When** the outcome is finalized, **Then** exactly one protected audit event records the actor or available caller identity, action, time, target where safe, outcome, and sufficient safe context.

### Edge Cases

- Role and user identifiers differing only by surrounding whitespace, internal whitespace, Unicode normalization, or case are compared using one documented normalization rule before duplicate detection.
- Concurrent or repeated role and user submissions create no more than one record.
- Concurrent or repeated assignment of the same permission to the same role creates no more than one active association.
- A mixed assignment containing valid and invalid permissions is rejected as a whole.
- A target or permission that becomes invalid after the task begins is revalidated at submission and produces no partial state.
- An audit-write failure rolls back the associated business change.
- Error messages distinguish invalid input, duplicates, and insufficient authorization without revealing protected existence or policy details.
- Direct permission assignment to users, role assignment to users, permission revocation, and status changes are not inferred from these operations.

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: The system MUST allow only authenticated callers authorized by the existing security boundary to create roles, assign permissions, or create users.
- **FR-002**: The system MUST deny an in-scope operation by default when the caller has no explicit authorization for that operation.
- **FR-003**: The system MUST allow an authorized administrator to create a role with a required, non-blank identifier and the default active state.
- **FR-004**: The system MUST normalize role identifiers consistently and MUST reject creation when the normalized identifier duplicates an existing role identifier.
- **FR-005**: A newly created role MUST have no permissions until an authorized administrator explicitly performs permission assignment.
- **FR-006**: The system MUST allow an authorized administrator to assign one or more existing permissions from the permission catalog to an existing role.
- **FR-007**: Permission assignment MUST add only submitted valid permissions not already assigned and MUST preserve the role's existing assignments.
- **FR-008**: The system MUST reject the whole permission-assignment request if its target role or any submitted permission is not current and valid, or if the caller lacks authorization.
- **FR-009**: The system MUST prevent more than one active association between the same role and permission.
- **FR-010**: The system MUST allow an authorized administrator to create a user using the required fields and validity rules of the existing account policy.
- **FR-011**: The system MUST normalize the existing unique user identifier consistently and MUST reject creation when that normalized identifier duplicates an existing user identifier.
- **FR-012**: The system MUST reject missing or invalid required input before creating a role or user or assigning a permission, and MUST identify the rejected input with a clear, non-sensitive message.
- **FR-013**: The system MUST re-evaluate authentication, operation authorization, target existence, permission validity, and duplicate constraints when a state-changing request is submitted.
- **FR-014**: Each in-scope request MUST be atomic: it applies the complete valid result exactly once, or leaves all affected feature state unchanged.
- **FR-015**: For every successful, failed-validation, duplicate, and denied in-scope request, the system MUST create exactly one append-only audit event containing safe actor, action, timestamp, target, outcome, and change context.
- **FR-016**: Audit events MUST omit credentials, secrets, and unnecessary private information and MUST NOT be alterable or deletable through the operations in this feature.
- **FR-017**: Permission-denied responses MUST disclose no protected role, permission, user, or authorization-policy details beyond what the caller is already allowed to know.
- **FR-018**: The role lifecycle in this feature MUST consist only of creation followed by optional additive permission assignment; editing, renaming, copying, revocation, status changes, and deletion are out of scope.
- **FR-019**: The user lifecycle in this feature MUST consist only of creation; editing, role assignment, direct permission assignment, invitation, credential issuance or reset, status changes, and deletion are out of scope.
- **FR-020**: The system MUST NOT create, edit, group, or delete permission definitions; assignment is limited to permissions supplied by the existing permission catalog.
- **FR-021**: Every in-scope administrator task and its validation, duplicate, success, and denial feedback MUST be keyboard-operable, expose meaningful assistive-technology context, preserve visible focus, associate errors with inputs, and not rely on color alone.
- **FR-022**: User-facing text required by this feature MUST be clear English and externalized so future localization can be added without changing domain logic.

### Key Entities

- **Role**: A uniquely identifiable grouping created by this feature and available to receive permissions. No later lifecycle operation is provided.
- **Permission**: A pre-existing, assignable capability from the existing permission catalog. This feature only reads it.
- **Role-Permission Assignment**: The unique association of one existing permission with one existing role, including safe audit context.
- **User**: A uniquely identifiable account record created using existing account-policy fields and validation rules. No later lifecycle operation is provided.
- **Audit Event**: Protected, append-only evidence of an attempted in-scope action, actor or caller context, target, time, outcome, and safe change context.

### Security Boundaries and Permission-Denied Behavior

- Authentication and authorization decisions are dependencies supplied by the existing security boundary; this feature does not define administrator types, authentication methods, sessions, credentials, or account recovery.
- Authorization is enforced server-side for each operation at execution time; UI visibility is convenience only.
- Client-supplied actor identity, roles, permissions, or authorization claims MUST NOT be trusted.
- A denied action produces no state change, no protected-detail disclosure, and one safe audit event when caller context is available.
- The permission catalog and audit platform remain owned by their existing providers; this feature does not expose permission-definition CRUD or audit-management UI.

### Audit History

- Audit coverage applies to role creation, permission assignment, user creation, validation rejection, duplicate rejection, authentication failure where caller context is available, and authorization denial.
- Successful assignment events identify the role and permissions added and preserve safe before/after assignment context without secrets.
- This feature writes audit events but does not provide audit search, display, export, correction, retention configuration, or deletion capabilities.
- Existing platform policy governs audit retention and authorized auditor access; no new retention period or auditor role is introduced here.

### Scope

**In scope**:

- Creating uniquely identifiable roles.
- Additively assigning existing catalog permissions to existing roles.
- Creating uniquely identifiable users under existing account rules.
- Server-side authorization, validation, normalization, duplicate prevention, atomicity, safe denial behavior, audit events, keyboard accessibility, and externalized English text for those operations.

**Out of scope**:

- Editing, renaming, copying, revoking, activating, deactivating, archiving, or deleting roles.
- Creating, editing, grouping, or deleting permission definitions.
- Assigning roles to users or assigning permissions directly to users.
- Editing, activating, deactivating, inviting, authenticating, recovering, or deleting users; generating or resetting credentials.
- Bulk import, bulk assignment, approval workflows, delegated administration, temporary access, notifications, reports, dashboards, integrations, and audit UI.
- Defining administrator types, authentication mechanisms, authorization-policy rules, school boundaries, or permission semantics.

### Source-Requirement Traceability

| Source | Source requirement | Covered by | Scope interpretation |
|--------|--------------------|------------|----------------------|
| ROL-01 | Create roles | User Story 1; FR-003–FR-005; Role entity | Create only; all later role lifecycle operations are out of scope. |
| ROL-02 | Assign Permissions | User Story 2; FR-006–FR-009, FR-020; Role-Permission Assignment entity | Add existing catalog permissions to roles; permission-definition CRUD, revocation, and direct user permissions are out of scope. |
| ROL-03 | Create users | User Story 3; FR-010–FR-012; User entity | Create only under existing account rules; role assignment, credentials, and post-creation lifecycle are out of scope. |
| Constitution III-IV | Least-privilege and authorization safeguards | User Story 4; FR-001, FR-002, FR-013, FR-017; Security Boundaries | Delivery safeguards only; no new product role or privilege is defined. |
| Constitution VI-IX | Audit, validation, atomicity, and reliability safeguards | FR-012–FR-016; Audit History; Edge Cases | Delivery safeguards for the three source operations; platform-owned retention/access remain dependencies. |
| Constitution X | Accessible/localizable interface safeguards | FR-021–FR-022; SC-009 | Delivery-quality safeguards; no additional language is shipped. |

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: In acceptance testing, 100% of valid role-creation, permission-assignment, and user-creation scenarios produce exactly one complete intended result.
- **SC-002**: In acceptance testing, 100% of unauthenticated and unauthorized attempts across all three operations are denied with zero feature-state change and zero protected-detail disclosure.
- **SC-003**: In duplicate and repeated-submission testing, 100% of tested duplicate role identifiers, duplicate user identifiers, and duplicate role-permission pairs result in no additional record or association.
- **SC-004**: In invalid-input, stale-reference, and audit-failure testing, 100% of rejected requests leave no partial role, user, or permission-assignment state and provide a clear, non-sensitive outcome.
- **SC-005**: In audit verification, 100% of successful, invalid, duplicate, and denied test requests produce exactly one safe audit event with no credentials or secrets present.
- **SC-006**: At least 90% of representative authorized administrators complete each primary task correctly on the first attempt, with a median completion time of no more than two minutes per task using prepared valid data.
- **SC-007**: At least 90% of representative administrators correctly identify whether a tested request succeeded, was invalid, was a duplicate, or was permission-denied from the outcome presented.
- **SC-008**: Scope review finds zero implemented or planned lifecycle, permission-definition, direct-user-permission, role-assignment, audit-management, reporting, notification, or integration behaviors not traceable to ROL-01, ROL-02, ROL-03, or a named constitutional safeguard.
- **SC-009**: In accessibility acceptance testing, 100% of the three primary tasks can be completed by keyboard, with meaningful assistive-technology context, visible focus, associated errors, and no meaning conveyed by color alone.

## Assumptions

- “Authorized administrator” means a caller already recognized by the existing authentication and authorization boundary; this feature does not define that boundary.
- The existing security policy can distinguish authorization for role creation, permission assignment, and user creation at submission time.
- The existing role, user, account-field, normalization, permission-catalog, and audit policies supply rules not defined here.
- The permission catalog already exists or is supplied by its owning platform; this feature never creates permission definitions.
- Existing platform policy governs audit retention and authorized auditor access.

## Dependencies

- Existing authentication and authorization decisions capable of identifying the caller and evaluating the three source operations at submission time.
- Existing role-identifier, user-identifier, account-field, and normalization policies.
- Existing permission catalog containing stable, current assignable permission identifiers.
- Existing protected audit storage and writer capable of append-only events without secrets.
- PostgreSQL, application, and UI foundations described in the plan, used only to deliver ROL-01/02/03 and constitutional safeguards.

## Constitution Compliance

- **Requirements authority and traceability**: PASS. Product scope is limited to literal ROL-01, ROL-02, and ROL-03; no amendment is assumed.
- **Least privilege and authorization enforcement**: PASS. Existing authorization is enforced server-side, deny-by-default, and re-evaluated at submission.
- **Privacy and secure data handling**: PASS. Denials and errors disclose no protected details; audit payloads exclude secrets and unnecessary private data.
- **Immutable auditability and historical integrity**: PASS. Each attempted sensitive baseline action has append-only evidence; retention/access remain platform dependencies.
- **Validation, duplicate prevention, and reliability**: PASS. Inputs, references, uniqueness, atomicity, repeated submissions, and audit rollback are testable.
- **Test-first verification and interface quality**: PASS for specification readiness. Primary journeys have unit, integration, authorization, negative, contract, usability, keyboard, and screen-reader acceptance coverage.
