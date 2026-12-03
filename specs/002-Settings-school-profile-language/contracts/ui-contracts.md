# UI Contracts: School Profile and Language

**Feature**: `002-school-profile-language` | **Date**: 2026-12-03

The UI is server-authoritative. Hidden controls never grant or prove authorization, browser language state is never authoritative, and no unsupported profile, branding, language, translation, or locale control is rendered.

## Routes and Surfaces

| Route / surface | Purpose | Primary API |
|---|---|---|
| `/settings/school-profile` | View or maintain the current School Profile | `GET/PUT /settings/school-profile` |
| `/settings/languages` | View or maintain school-wide enabled/default language settings | `GET/PUT /settings/language-configuration` |
| Authenticated shell/account selector | View effective language and change own preference | `GET/PUT /me/language-preference` |

Navigation visibility follows existing policy decisions, but every route/API request remains server-authorized.

## School Profile Screen

- Renders only fields from the current approved Profile Definition.
- School Name is always present and required; no other concrete field is assumed.
- Empty state contains no fabricated values and shows an edit action only to an authorized maintainer.
- Edit retains the read ETag and definition version; save uses whole-resource replacement.
- Validation associates every error with its control, focuses the first invalid field, and preserves correctable input.
- Leaving/reloading with unsaved changes requires explicit discard confirmation.
- `412 STALE_REVISION` preserves safe unsaved input, explains that current data changed, and offers reload/reconcile; it never silently overwrites.
- Load failure is distinct from empty state; save/audit failure is distinct from success.

## Language Settings Screen

- Displays the governed release catalog, approval/completeness state, enabled set, default, and revision to authorized viewers.
- English is visibly locked enabled; no control can remove it.
- Only release-approved, translation-complete entries can be enabled or made default.
- Exactly one enabled default is required. Duplicate entries and default-outside-enabled states cannot be submitted.
- No add-language, translation editor, upload, fallback-chain, direction, date/number/currency, or locale-rule control is rendered.
- Dependency-unavailable, validation, forbidden, stale, save/audit failure, and success states are distinct and actionable.

## Personal Language Selector

- Available to every authenticated user in the active school context.
- Lists only current school-enabled language options.
- Shows the effective language, stored preference, and school default without exposing administrative catalog policy.
- If a stored preference is unavailable and the school default is valid, identifies that fact and shows the school default as effective.
- If both the stored preference and school default are invalid, shows an explicit configuration-unavailable state and does not silently present English or another language as effective.
- A save changes only the current user's preference and uses the current ETag.
- A stale self-preference shows a reload/retry path; it never changes another user's state.

## Shared UI States

| State | Required behavior |
|---|---|
| Loading | Accessible progress indication; no stale data labeled current; preserve expected focus |
| Empty | Plain-language “not configured” state; no fabricated profile data |
| Validation error | Inline field association, summary where useful, first-invalid focus, retained correctable input |
| Permission denied | Safe message; no protected values/policy details; no partial success |
| Dependency failure | Identify that current definition/catalog cannot be verified; disable invalid save; safe retry |
| Stale conflict | Explain newer state, preserve safe edits, offer reload/reconcile |
| Save/audit failure | Prior saved state remains authoritative; show safe retry; never announce success |
| Success | Visible confirmation and polite live-region announcement; refetched state/ETag becomes current |
| Unavailable preference | Show saved choice as unavailable and current default as effective |
| No effective configured language | Show a safe configuration-unavailable state; do not rewrite state or claim a fallback language is effective |

## Localization Runtime Contract

- English is the explicit missing-text fallback and is always bundled as the complete baseline; missing-text fallback does not change the effective language.
- The app applies the server-resolved effective language when present and shows the explicit unavailable state when it is null; browser detection/local storage cannot override either result.
- An unexpected missing additional-language key renders corresponding English text and keeps the task usable.
- The missing-key handler emits one privacy-safe, deduplicated/rate-limited operational record and never includes interpolation or profile values.
- Raw keys are not shown when the English baseline is valid.
- Text direction and locale formatting are read from governed dependency metadata; this feature does not infer them from a language tag.
- All introduced text, messages, dates, and numbers use governed resource keys and locale-formatting helpers; feature UI source contains no independently hard-coded translation inventory or locale rule.

## Accessibility and Responsive Contract

- Every view, form, selector, confirmation, error, and retry action is keyboard operable with visible focus.
- Programmatic names, groups, required state, current selection, error relationships, and status announcements are exposed to assistive technology.
- Meaning never depends on color alone; locked/disabled/readiness states include text.
- Primary journeys remain usable at 320px width and 200% text without horizontal page scrolling or hidden required actions.
- Dialog focus is trapped/restored correctly; reduced-motion preference is respected.
- Automated checks are supplemented by manual keyboard and screen-reader evidence for all four user stories.

