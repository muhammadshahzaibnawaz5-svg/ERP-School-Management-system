# Feature Specification: School Profile and Language

**Feature Branch**: `002-school-profile-language`

**Created**: 2026-12-03

**Status**: Draft — literal SET-02/SET-03 scope

**Input**: User description: "Create the School Profile and Language feature using only SET-02 and SET-03 from Requirements.md. Define how authorized users view and maintain the school profile and configure language behavior. Define prioritized user scenarios, required validation, permissions, language-selection behavior, saved-state behavior, failure and empty states, audit expectations, edge cases, assumptions, dependencies, traceability, scope boundaries, and measurable technology-agnostic success criteria. Do not assume specific profile fields, supported languages, translation technology, branding capabilities, or localization rules unless they can be reasonably derived and documented as assumptions or require critical clarification."

## Scope Authority

`Requirements.md` is unchanged and supplies only SET-02 (School Profile) and SET-03 (language) for this feature. This specification defines the minimum behavior needed to view and maintain one school profile in the active school context and to configure and select language behavior. School Name is the only concrete required profile field established by clarification; all other approved profile fields are optional. English is the required base language; additional languages may be enabled only when explicitly approved for release, supplied by the governed language dependency, and complete for all required user-facing text. Language behavior combines a school-wide enabled set and default with an optional persistent choice for each user from that enabled set. The specification does not otherwise define the profile field inventory, supported-language inventory, translated content, translation method, branding, or locale-specific presentation rules. Those details must come from approved dependencies and cannot be inferred from this specification.

## Clarifications

### Session 2026-12-03

- Q: What school-profile information must be present before the profile can be saved? → A: School Name is required; all other approved fields are optional.
- Q: Which languages may the school enable for this feature? → A: English is required; other release-approved languages may be enabled.
- Q: Should language behavior combine school-wide settings with a personal choice for each user? → A: The school sets enabled languages and the default; each user may choose an enabled language.
- Q: How should authorization be divided for changing the school profile and language settings? → A: Profile maintenance and school-wide language maintenance use separate authorization; every authenticated user may change only their own language preference.
- Q: What should happen when a release-approved language lacks a required translation? → A: Block enablement until required translations are complete; unexpected gaps fall back to English and are recorded.

## User Scenarios & Testing *(mandatory)*

### User Story 1 - View the Current School Profile (Priority: P1)

An authenticated user whose existing authorization permits profile viewing can see the most recently saved school profile for the active school context.

**Why this priority**: A school profile provides shared school information and must be reliably readable before maintenance behavior has user value.

**Independent Test**: With a saved profile and a user authorized to view it, open the profile and verify that the displayed values exactly match the last successful save; repeat with an empty profile and with a user lacking view authorization.

**Acceptance Scenarios**:

1. **Given** a school profile has been saved and the user is authorized to view it, **When** the user opens the profile, **Then** the complete current saved state allowed by the approved profile definition is shown.
2. **Given** no profile values have yet been saved and the user is authorized to view the profile, **When** the user opens it, **Then** a clear empty state is shown without invented placeholder data and, if the user can maintain it, a path to begin editing is available.
3. **Given** the user is authenticated but lacks profile-view authorization, **When** the profile is requested, **Then** access is denied without disclosing profile values or whether particular values exist.
4. **Given** the current profile cannot be loaded, **When** the user opens it, **Then** a clear failure state and safe retry path are shown, and unavailable or stale values are not represented as the current saved state.

---

### User Story 2 - Maintain the School Profile (Priority: P1)

An authenticated user whose existing authorization permits profile maintenance can edit the fields supplied by the approved profile definition and save one complete valid update.

**Why this priority**: SET-02 requires a maintainable profile, while strict validation and atomic saving protect the reliability of shared school information.

**Independent Test**: Starting from a known saved profile, submit a valid change, an invalid change, an unauthorized change, a concurrent stale change, and a simulated save failure; verify the stored state, user feedback, and audit result for each.

**Acceptance Scenarios**:

1. **Given** an authorized maintainer has opened the current profile, **When** School Name is non-blank after normalization and all supplied values satisfy the approved field rules, **Then** the entire update is stored once, a success state is shown, and subsequent authorized views show the saved values.
2. **Given** School Name is missing or blank after normalization, or one or more supplied values violate the approved field rules, **When** the maintainer saves, **Then** no profile value is changed, each rejected input is identified with clear corrective feedback, and the entered values remain available for correction.
3. **Given** a user lacks profile-maintenance authorization, **When** the user attempts a profile change through any entry point, **Then** the change is denied, the saved profile is unchanged, and no protected value or policy detail is disclosed.
4. **Given** the profile changed after the maintainer began editing, **When** the stale edit is submitted, **Then** it does not silently overwrite the newer state; the maintainer is told that the profile changed and can reload the current state before trying again.
5. **Given** a valid update cannot be completed or its audit evidence cannot be recorded, **When** the save attempt finishes, **Then** the prior saved profile remains authoritative and the maintainer sees a clear failure outcome with a safe retry path.

---

### User Story 3 - Configure Language Availability and Default (Priority: P1)

An authenticated user whose existing authorization permits language maintenance can configure the school-wide enabled languages and exactly one school-wide default from the supported-language catalog supplied by the approved language dependency.

**Why this priority**: A valid default and enabled set are necessary before language selection can behave consistently.

**Independent Test**: With a known supported-language catalog, save a valid enabled set and default, then try an unsupported option, no enabled options, a default outside the enabled set, an unauthorized update, and a failed save.

**Acceptance Scenarios**:

1. **Given** the supported-language catalog is available and the user is authorized to maintain language settings, **When** the user keeps English enabled, optionally enables only other release-approved languages whose required translations are complete, and selects one enabled language as the default, **Then** the configuration is stored once and becomes the current language configuration.
2. **Given** the proposed configuration disables English, has more or less than one default, places the default outside the enabled set, or includes a language that is unapproved or missing any required translation, **When** it is submitted, **Then** the entire change is rejected with clear corrective feedback and the prior valid configuration remains active.
3. **Given** the user lacks language-maintenance authorization, **When** a configuration change is attempted, **Then** it is denied with no configuration change or protected-policy disclosure.
4. **Given** the supported-language catalog is unavailable or empty, **When** language settings are opened, **Then** a clear unavailable or empty state is shown, no invalid configuration can be saved, and any prior valid configuration remains active.
5. **Given** a valid language update cannot be completed or its audit evidence cannot be recorded, **When** the attempt finishes, **Then** the prior valid configuration remains active and the user sees a clear failure outcome with a safe retry path.

---

### User Story 4 - Select and Reuse a Language (Priority: P2)

Every authenticated user in the active school context can choose one school-enabled language as that user's own preference and have the choice reused on later visits until the user changes it or it is no longer enabled.

**Why this priority**: Persisting a valid personal choice makes the configured language behavior useful while remaining dependent on the P1 configuration.

**Independent Test**: Select each enabled test language, revisit the system, change the selection, disable the selected language, invalidate both the saved preference and configured default through the governed dependency, and attempt to select an unsupported or disabled language; verify the effective language, explicit unavailable state, and stored-state behavior.

**Acceptance Scenarios**:

1. **Given** enabled languages are available and the user is authenticated in the active school context, **When** the user selects one enabled language for themself, **Then** it becomes only that user's effective language, is saved for that user, and is reused on later authenticated visits.
2. **Given** the user has no saved valid preference, **When** the effective language is determined, **Then** the current configured default is used.
3. **Given** the user's saved language is no longer enabled, **When** the effective language is next determined, **Then** the current configured default is used and the user is informed that the prior choice is unavailable when the language selector is viewed.
4. **Given** a language is unsupported or disabled, **When** a user attempts to select it, **Then** the selection is rejected, the prior effective language remains in use, and clear non-sensitive feedback is shown.
5. **Given** a valid preference cannot be saved, **When** the selection attempt finishes, **Then** the last successfully saved preference remains authoritative and the user receives a clear failure outcome rather than a false success.
6. **Given** an enabled language unexpectedly lacks text needed on the current view, **When** that text is presented, **Then** its English text is shown and the translation gap is recorded for correction without interrupting the user's task.
7. **Given** both the saved preference and configured default are invalid under the current governed language dependency, **When** the effective language is determined, **Then** no language is silently designated as effective, the selector shows an explicit configuration-unavailable state, and the stored preference and configuration are not rewritten.

### Edge Cases

- The active school context is missing, invalid, or changes while the profile is being viewed or edited; no profile from another context is displayed or changed.
- The approved profile definition changes while an edit is open; submission is revalidated against the current definition and cannot create a partial or silently malformed profile.
- Profile input contains only whitespace, values at defined boundaries, unsupported characters, or values that become invalid after normalization; the approved field rules determine validity consistently.
- Two authorized maintainers submit changes based on the same earlier state; the first successful save remains intact and the later stale save cannot silently overwrite it.
- A profile or language save is repeated because of refresh, retry, or duplicate submission; one intended change and one authoritative saved state result.
- The supported-language catalog, release approval, or translation-completeness status changes while language configuration is open; English, every additional option, and the default are revalidated at submission.
- A language currently used as the default or by one or more users is proposed for disabling; the update is allowed only when another enabled language is saved as the single default in the same atomic change, after which affected users receive that default as their effective language.
- The user's saved preference and the configured default become invalid at the same time; the feature reports that no effective configured language is available and does not silently claim an unsupported choice.
- An enabled language unexpectedly lacks required text at runtime; the affected text falls back to English, the rest of the task remains available, and a safe operational record identifies the language and missing text resource for correction.
- A load, validation, authorization, save, or audit failure occurs; no partial state or false success is presented.

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: The system MUST use the existing authenticated school context and authorization boundary for every profile-view, profile-maintenance, language-maintenance, and personal-language-selection operation.
- **FR-002**: Profile viewing, profile maintenance, language-settings viewing, and school-wide language maintenance MUST each be denied by default unless the caller has explicit authorization for that operation and school context; every authenticated user in the active school context MAY change only that user's own language preference, and interface visibility alone MUST NOT grant broader access.
- **FR-003**: A denied request MUST make no state change and MUST disclose no profile value, language-policy detail, target existence, or authorization rule beyond what the caller is already permitted to know.
- **FR-004**: An authorized profile viewer MUST be able to see the complete current saved school profile permitted by the approved profile definition for the active school context.
- **FR-005**: When no school profile values have been saved, the system MUST show an explicit empty state, MUST NOT fabricate values, and MUST offer an edit path only to a caller authorized to maintain the profile.
- **FR-006**: An authorized profile maintainer MUST be able to edit only the fields supplied by the current approved profile definition; that definition MUST include School Name as the only field required by this specification, and this feature MUST NOT create an additional field inventory or custom-field capability.
- **FR-007**: School Name MUST be rejected when missing or blank after the approved normalization rule; every other approved profile field is optional and, when supplied, MUST be validated at submission against the current definition's format, length, allowed-value, normalization, and cross-field rules, where those rules exist.
- **FR-008**: An invalid profile submission MUST identify every rejected input with accessible corrective feedback, preserve the entered values for correction, and leave the entire prior saved profile unchanged.
- **FR-009**: A valid profile update MUST be saved atomically and exactly once, after which every subsequent authorized view MUST treat that successfully saved state as current.
- **FR-010**: Unsaved profile edits MUST NOT change the current saved profile, and leaving or reloading an edit with unsaved changes MUST require clear confirmation before those changes are discarded.
- **FR-011**: A profile update based on a superseded state or definition MUST NOT silently overwrite the current state; the maintainer MUST be told to reload or reconcile against the current profile.
- **FR-012**: An authorized language maintainer MUST be able to maintain one school-wide language configuration that keeps English enabled, optionally enables other languages explicitly approved for the release and complete for all required user-facing text, and identifies exactly one enabled language as the school-wide default.
- **FR-013**: A valid language configuration MUST keep English enabled, contain only release-approved supported languages with complete required translations, contain exactly one default, and include that default in the enabled set.
- **FR-014**: A language configuration that disables English or contains an unapproved, unsupported, duplicate, or translation-incomplete language or an invalid default MUST be rejected as a whole and MUST leave the prior valid configuration active.
- **FR-015**: The system MUST show an explicit unavailable or empty state when the supported-language catalog cannot be loaded or contains no options and MUST NOT allow an invalid language configuration to be saved.
- **FR-016**: Every authenticated user in the active school context MUST be able to select exactly one language from the school's currently enabled set as that user's own preference; the user MUST NOT change another user's preference or alter the school-wide enabled set or default through this operation.
- **FR-017**: A successfully saved personal language preference MUST remain associated with that user and MUST be reused on later authenticated visits until changed or no longer enabled.
- **FR-018**: When no valid saved preference exists and the current configured default remains valid, that default MUST be the user's effective language; if no valid configured default is available, the system MUST report an explicit unavailable state and MUST NOT silently designate another language as effective.
- **FR-019**: When a saved preference is no longer enabled, it MUST NOT remain effective; the current configured default MUST take effect when valid, and the selector MUST identify the prior choice as unavailable without silently presenting it as active. If the configured default is also invalid, the selector MUST report that no effective configured language is available.
- **FR-020**: An attempted selection of a disabled or unsupported language MUST be rejected, MUST preserve the last successfully saved preference and effective language, and MUST provide clear corrective feedback.
- **FR-021**: If an enabled language unexpectedly lacks required user-facing text at runtime, the system MUST present the corresponding English text, MUST keep the affected task usable, and MUST create a safe operational record identifying the language and missing text resource; text direction, date, number, currency, pluralization, and other localization behavior remain governed by the approved language dependency.
- **FR-022**: A successful state-changing operation MUST present unambiguous confirmation; a failed operation MUST present a clear, safe, actionable outcome and MUST NOT be represented as saved.
- **FR-023**: Every state-changing request MUST re-evaluate authentication, school context, operation authorization, current profile definition or language catalog, current saved state, and applicable validation when submitted.
- **FR-024**: Every profile, language-configuration, and personal-preference change MUST be atomic: the complete valid result and its required audit evidence are recorded once, or all affected state remains unchanged.
- **FR-025**: Each successful, validation-rejected, conflict-rejected, operationally failed, or denied state-changing attempt for which the protected audit writer is available MUST create one append-only audit event containing the available actor identity, school context, action, timestamp, affected entity, outcome, and safe before/after or rejection context.
- **FR-026**: Audit events MUST exclude secrets and unnecessary private data and MUST NOT be alterable or deletable through this feature. An audit-writer failure MUST prevent the corresponding state change from being treated as successful and MUST produce a correlated, privacy-safe actionable alert through the existing observability boundary; that alert is operational failure evidence and MUST NOT be represented as a successfully persisted audit event.
- **FR-027**: For every profile view and personal-language-selection read, the system MUST consult the existing audit policy and MUST append one safe read event exactly when that policy requires it; when the policy does not require read auditing, no feature-specific read event is created. This feature MUST NOT introduce audit browsing, export, retention configuration, correction, or deletion behavior.
- **FR-028**: All in-scope views, edits, validation messages, confirmations, empty states, failures, and selectors MUST be keyboard operable, expose meaningful assistive-technology context, preserve visible focus, associate errors with affected controls, and not rely on color alone.
- **FR-029**: All user-facing text, messages, dates, and numbers introduced by this feature MUST be externalized through the approved language-resource and locale-formatting boundaries so additional approved languages require no domain-logic change; feature code MUST NOT hard-code a new language inventory, translated content, or locale rule.

### Key Entities

- **School Profile**: The single current collection of approved profile values for the active school context. It has one required field, School Name; every other approved field is optional.
- **Profile Definition**: A governed dependency that must include School Name and supplies all other permitted school-profile fields and their validation rules. This feature reads it but does not otherwise define or modify it.
- **Language Option**: English or another explicitly release-approved selectable entry supplied by the supported-language catalog. An additional option is eligible for enablement only when all required user-facing translations are marked complete by the governed dependency; its identity, display name, resources, and presentation rules remain externally governed.
- **Language Configuration**: The school-wide enabled subset of supported language options and the single enabled school-wide default for the active school context.
- **User Language Preference**: The last successfully saved school-enabled language selected by one authorized user; it overrides the school-wide default only for that user and yields to the current default whenever it is not valid.
- **Audit Event**: Protected, append-only evidence of an attempted in-scope state change, its actor and context, outcome, and safe change or rejection details.

### Permissions and Security Boundaries

- The existing authorization boundary must independently decide profile viewing, profile maintenance, language-settings viewing, and school-wide language maintenance. Profile maintenance and school-wide language maintenance are separate grants; this specification names operations, not roles or permission identifiers.
- Personal language selection is self-service for every authenticated user in the active school context and is limited to that user's own preference from the school-enabled set.
- Authorization is re-evaluated for the active school context at execution time. A user authorized in one context receives no implied access to another.
- A profile maintainer may view the values necessary to edit the profile; other operation permissions do not imply profile maintenance or school-wide language maintenance. Personal language selection does not imply authority to change school-wide language settings or another user's preference.
- Client-supplied actor identity, school context, authorization claims, saved-state version, field definition, language support, or enabled status is not authoritative.
- The feature does not define authentication methods, administrator types, role creation, permission assignment, or authorization-policy management.

### Saved-State, Empty-State, and Failure Behavior

- The last complete successful save is the only authoritative state for a school profile, language configuration, or user preference.
- Unsaved edits and failed, invalid, stale, denied, or unaudited submissions never become authoritative and never produce a success indication.
- On a rejected editable submission, user-entered values remain available for correction except where retaining them would expose protected data to a now-unauthorized caller.
- Empty states distinguish “not yet configured” from “could not be loaded.” A load failure never masquerades as an empty profile or catalog.
- Retry paths re-read current authorization, definitions, catalog entries, configuration, and saved state before resubmission.
- No failure may silently substitute another school profile, language configuration, or user preference.
- An unexpected missing translation substitutes only the corresponding English text, keeps the task usable, and creates a safe operational record; it does not change the user's saved preference or the school-wide language configuration.

### Audit Expectations

- Audit coverage includes profile saves; language-configuration saves; personal-language preference saves; and their validation rejections, stale-state conflicts, authorization denials, and operational failures when the audit writer is available. Audit-writer failure instead creates correlated privacy-safe alert evidence through the existing observability boundary and rolls back any associated state change.
- Successful profile and language-configuration events preserve safe before/after context sufficient to explain what changed without copying unnecessary private values; for profile changes this includes revisions, definition versions, changed keys, and before/after presence classifications rather than complete optional values.
- Audit data is append-only and inaccessible for alteration or deletion through this feature.
- Existing platform policy owns audit access, retention, monitoring, and the decision to audit read-only views; the feature consumes that decision for every in-scope read and tests both policy outcomes.

### Scope

**In scope**:

- Viewing the current school profile in the authorized active school context.
- Editing and saving required School Name and any optional fields supplied by the approved profile definition.
- Keeping English enabled, optionally enabling other release-approved entries from the supported-language catalog, and maintaining one enabled default.
- Allowing every authenticated user to save and apply only that user's selection from enabled languages, with default behavior when no valid preference exists.
- Verifying translation completeness before enabling an additional language and using recorded English fallback for unexpected runtime translation gaps.
- Authorization, validation, atomic saved-state behavior, empty and failure states, conflict prevention, audit evidence, accessibility, and traceability for those operations.

**Out of scope**:

- Defining or assuming concrete school-profile fields beyond required School Name, custom fields, field ordering, or profile templates.
- Branding, themes, logos, media uploads, public profile pages, marketing content, or document branding.
- Defining or procuring additional supported languages beyond required English, producing translated content, choosing machine or human translation, translation editing, or translation approval workflows.
- Inventing fallback order, text direction, date, time, number, currency, pluralization, collation, or other locale-specific rules.
- Creating or editing language catalog entries; bulk profile import/export; profile deletion; profile approval workflows; profile version browsing or restoration.
- Multi-school or cross-school profile management beyond applying existing active-school context boundaries.
- Authentication, role and permission administration, audit-management interfaces, backup and restore, notifications, reports, or integrations.

### Source-Requirement Traceability

| Source | Source requirement | Covered by | Scope interpretation |
|--------|--------------------|------------|----------------------|
| SET-02 | School Profile | User Stories 1–2; FR-004–FR-011; School Profile entity | View and maintain one current profile with required School Name and otherwise optional externally approved fields; no other specific fields, branding, import/export, deletion, or approval workflow is inferred. |
| SET-03 | language | User Stories 3–4; FR-012–FR-021; Language Configuration and User Language Preference entities | Keep English enabled, configure a school-wide enabled set and default from translation-complete release-approved catalog languages, let each user select from that set, and use recorded English fallback for an unexpected missing translation; translation production, technology, and other localization rules remain dependencies. |
| Constitution III–IV | Least privilege and authorization enforcement | FR-001–FR-003, FR-016, FR-023; Permissions and Security Boundaries | Profile and school-wide language maintenance are separate grants; personal preference is authenticated self-service only; no role, permission identifier, or authentication method is introduced. |
| Constitution VI–IX | Audit, validation, historical integrity, and reliability | FR-007–FR-011, FR-013–FR-015, FR-022–FR-027; Audit Expectations; Edge Cases | Delivery safeguards for SET-02/SET-03; platform audit and recovery policy remain external. |
| Constitution X | Accessible and localizable interfaces | FR-021, FR-028–FR-029; SC-009 | English remains the constitutional base language; additional language contents and locale rules require approved catalog dependencies. |

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: In acceptance testing, 100% of authorized profile views show exactly the last complete successful save, and 100% of unconfigured profiles show an empty state without fabricated values.
- **SC-002**: In acceptance testing, 100% of valid profile, language-configuration, and personal-preference saves produce exactly one complete intended state, and the saved result is present on the next authorized visit.
- **SC-003**: Across invalid, stale, duplicate, repeated, unauthorized, failed, and unaudited submission tests, 100% leave the last successful state intact with zero partial changes or false success indications.
- **SC-004**: In authorization testing, 100% of forbidden profile and school-wide language operations and 100% of attempts to change another user's preference are denied with zero protected-value disclosure and zero state change, including attempts made outside the visible interface.
- **SC-005**: In language-behavior testing, 100% of users with a valid saved enabled preference receive that preference, and 100% without one receive the current valid default.
- **SC-006**: In catalog, approval, and translation-readiness testing, 100% of attempts to disable English or enable, default, or select an unapproved, removed, unsupported, translation-incomplete, or otherwise invalid language are rejected or prevented from becoming effective, and the last valid configuration remains authoritative.
- **SC-007**: In audit verification, 100% of tested state-changing successes, validation rejections, conflicts, denials, and operational failures for which the protected writer is available create exactly one safe append-only audit event; 100% of tested audit-writer failures roll back the associated state change, create no false persisted audit event, emit one correlated privacy-safe actionable alert, and produce no false success.
- **SC-008**: At least 90% of representative authorized users complete their permitted primary task correctly on the first attempt, with a median of no more than two minutes to view or update a profile and no more than one minute to configure or select language using prepared valid data.
- **SC-009**: In accessibility acceptance testing, 100% of primary journeys can be completed by keyboard with visible focus, meaningful assistive-technology context, associated error feedback, and no meaning conveyed by color alone.
- **SC-010**: At least 90% of representative users correctly distinguish saved, unsaved, invalid, stale, permission-denied, empty, and load-failure states from the feedback presented.
- **SC-011**: Scope review finds zero profile fields beyond clarified required School Name, languages beyond required English and explicitly release-approved catalog entries, translation mechanisms, branding capabilities, localization rules, or adjacent workflows that cannot be traced to SET-02, SET-03, a named constitutional safeguard, or an explicitly identified dependency.
- **SC-012**: In missing-translation testing, 100% of unexpected runtime gaps present the corresponding English text without blocking the affected task and create one safe operational record identifying the language and missing text resource with no unnecessary private data.

## Assumptions

- The system has one active school context for each in-scope operation; this feature does not create or switch school contexts.
- An approved profile definition exists, includes required School Name, and supplies any other optional fields and their validation rules. This specification makes no other field required, unique, public, or editable.
- An approved language dependency supplies English and any additional explicitly release-approved catalog entries, display labels, language resources, translation-completeness status for all required user-facing text, and locale behavior. This specification assumes no specific additional language.
- Language behavior is confirmed as one school-wide enabled set and default plus an optional persistent per-user choice limited to the enabled set; it does not permit users to enable languages or change the school-wide default.
- Existing authorization can independently decide profile viewing, profile maintenance, language-settings viewing, and school-wide language maintenance for the active school context. Authenticated self-service identity is sufficient only for a user to change that user's own language preference; no role name or permission identifier is assumed.
- Existing audit policy governs audit retention, audit-reader access, and whether read-only views are recorded.
- Users are warned before discarding unsaved profile changes; autosave is not assumed.

## Dependencies

- Existing authentication, active-school context, and authorization decisions capable of evaluating each in-scope operation at submission time.
- Approved school-profile definition containing required School Name, any other optional allowed fields, and all applicable validation rules.
- Approved supported-language catalog containing English and any explicitly release-approved additional languages, with governed resources, display names, authoritative translation-completeness status, and locale-specific presentation rules.
- Existing operational recording and review path for unexpected missing-translation events, without exposing unnecessary private data.
- Existing persistent user identity suitable for associating a personal language preference with the same user across authenticated visits.
- Existing protected audit writer and append-only audit storage capable of recording required evidence atomically with a state change.
- Existing structured observability and alerting path capable of retaining correlated privacy-safe evidence when the protected audit writer itself is unavailable.
- Existing approved operational recovery policy defining measurable recovery objectives, backup frequency, retention, access control, monitoring, and restore-exercise schedule for persistent settings; this feature adds no backup or restore interface.

## Constitution Compliance

- **Requirements authority and traceability**: PASS. Product behavior is bounded to SET-02 and SET-03; School Name is the only clarified concrete profile field, English is the required constitutional base, and every additional language requires explicit release approval without inventing translation, branding, locale rules, or adjacent workflows.
- **Module ownership and separation**: PASS for specification readiness. Profile definitions, language resources, authorization, audit, and persistence policies are explicit external dependencies with no ownership transfer implied.
- **Least privilege and authorization enforcement**: PASS. Each operation and active school context is authorized at execution time and denied by default.
- **Privacy and secure data handling**: PASS. Profile values are shown only as authorized, failures disclose no protected data, and audit events minimize copied values.
- **Immutable auditability and historical integrity**: PASS. State changes require append-only evidence; policy-required reads are recorded exactly once; audit-writer failures roll back and create separate actionable alert evidence; audit access and retention remain platform-owned.
- **Validation, duplicate prevention, and reliability**: PASS. Current definitions, catalogs, translation readiness, saved states, atomicity, conflicts, retries, explicit no-effective-language behavior, missing-text English fallback, and recorded failure outcomes are testable.
- **Test-first verification and interface quality**: PASS for specification readiness. Primary, negative, authorization, concurrency, saved-state, audit, accessibility, empty-state, and failure journeys have measurable acceptance coverage.

