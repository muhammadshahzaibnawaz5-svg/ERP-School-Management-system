# Fee Reminder Permissions Contract

**Feature**: `specs/014-fee-reminders`  
**Date**: 2026-12-07  
**Scope**: FEE-09 only. Permission keys are proposed stable names and MUST be mapped to the existing ROL permission catalog. This feature does not invent new product roles or privileges.

## Enforcement Rules

- Deny by default. Every staff endpoint checks permission and object scope server-side.
- Scope dimensions: school/campus, academic session, class, student, and verified guardian/student link.
- School-wide access requires `fee.reminder.view_all`. Without it, the caller sees only the students/classes/sessions in the assigned scope.
- The actor, student, amounts, due state, recipients, and channel are server-derived. Client-supplied role, student identity, recipient identity, amount, due state, date, or channel MUST NOT be trusted.
- Manual send and resend require `fee.reminder.send`. Suppression/lift requires `fee.reminder.suppress`. Audit evidence requires `fee.reminder.audit.view`.
- A successful audit-evidence read appends `REMINDER_AUDIT_VIEWED`. A staff history read appends `REMINDER_HISTORY_VIEWED` where supported.
- Student portal access uses the existing `student.fee_reminders.view`; the portal resolves the student server-side and returns only that student's own reminders.
- No guardian portal is introduced. Guardians receive external messages only.
- No independent approval workflow is introduced. Manual send, resend, and suppression are single authorized actions with a recorded reason.
- Missing ROL mapping denies access. A visible UI control never substitutes for a server-side grant.

## Permission Matrix

| Permission | Purpose | Fee Administrator | Accountant / Billing Clerk | Finance Admin / Principal / School Owner | School Administrator / Authorized Viewer | Read-only Reviewer | Student |
|---|---|---|---|---|---|---|---|
| `fee.reminder.view` | View worklist and history within scope | Allow | Allow | Allow | Allow where explicitly granted | Allow where explicitly granted | Deny |
| `fee.reminder.view_all` | View school-wide worklist/history | Allow where granted | Deny by default | Allow where granted | Deny by default | Deny by default | Deny |
| `fee.reminder.send` | Manual send and resend | Allow | Allow | Allow where explicitly granted | Deny | Deny | Deny |
| `fee.reminder.suppress` | Suppress and lift suppression | Deny by default | Deny by default | Allow where explicitly granted | Deny | Deny | Deny |
| `fee.reminder.audit.view` | Read audit evidence | Deny by default | Deny by default | Allow where explicitly granted | Deny | Allow where explicitly granted | Deny |
| `student.fee_reminders.view` | View own portal reminders | Deny | Deny | Deny | Deny | Deny | Allow own only |

**Notes**:
- Role labels are operational descriptions, not new roles. Actual grants come from ROL.
- A user with `fee.reminder.view_all` still needs `fee.reminder.view` (or the catalog may treat view_all as implying view; the mapping must be explicit).
- A user with `fee.reminder.send` does not automatically get suppression or audit access.
- A read-only reviewer never gets send, resend, or suppress.

## Object-Scope Rules

| Action | Required scope check |
|---|---|
| Worklist list/detail | Student belongs to an authorized session/class/student scope, or caller has `fee.reminder.view_all`. |
| History list/detail | Same scope as the worklist; filters cannot widen scope. |
| Manual send | Student is currently eligible, not suppressed, and the selected overdue sequence is under its cap; caller has `fee.reminder.send` and student scope. |
| Resend | Reminder belongs to the caller's scope; only failed recipients; caller has `fee.reminder.send`. |
| Suppress/lift | Student/obligation belongs to the caller's scope; caller has `fee.reminder.suppress`; reason required. |
| Audit evidence | Caller has `fee.reminder.audit.view`; returned rows are filtered to authorized scope; successful read is audited. |
| Student portal | Server resolves exactly one student from the authenticated principal; only that student's reminders are returned; existing `student.fee_reminders.view` required. |

## System Actor

The automated reminder process is a system actor, not a user role. It may generate, queue, dispatch, retry, fall back, cancel, and suppress-by-policy only according to the approved policy. Every system action records `actor_system = true`, a correlation reference, and a history/audit event where applicable. The system actor has no interactive login and no permission bypass beyond the policy.

## Denial and Audit Behavior

- Denials return `403` without disclosing student, amount, contact, or existence.
- Cross-student and cross-scope attempts are denied server-side and recorded as a safe denial event where supported.
- Manual send, resend, suppression, lift, delivery failure, history access, and audit-evidence access append audit events.
- Audit events contain actor/system, role context, action, affected entity, student ID, outcome, reason code, correlation, and timestamp. They do not contain amounts, contact details, or message bodies.
- If audit persistence is required for a successful sensitive action and the audit writer is unavailable, the action fails closed with `503 AUDIT_UNAVAILABLE`; no false success is reported.
