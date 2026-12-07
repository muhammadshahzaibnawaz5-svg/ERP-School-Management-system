# Staff Management Permission Contract

**Feature**: `016-staff-records-attendance-leave`  
**Requirements**: STF-01, STF-03  
**Authority**: ROL owns role creation and permission assignment. These capability keys do not create fixed product roles.

## Enforcement Rules

- Deny by default. A visible control, earlier successful read, client-supplied role, actor ID, supervisor ID, department, or staff ID never grants authority.
- Resolve the authenticated principal, staff-account link, current capabilities, school context, department/direct-supervisor relationship, and object scope server-side for every request.
- Re-evaluate authorization immediately before commit. Revocation after a screen loads must prevent the command.
- A permission is necessary but not sufficient: the target must also fall within the caller's granted scope.
- Protected denial responses must not reveal whether another person's staff, attendance, leave, history, or audit record exists.
- Every private response uses field allowlists and `Cache-Control: no-store`.
- Denied sensitive operations and history/audit reads create privacy-minimized audit events.
- No capability in this contract grants salary, payroll, allowance, deduction, leave-balance, payslip, device, or notification access.

## Capability Catalog

| Capability | Operations | Scope and field boundary |
|---|---|---|
| `staff.record.view` | List and read current staff records | Granted school/department/staff scope; current permitted fields only |
| `staff.record.manage` | Create Draft records; update profile/employment fields; lifecycle transitions; re-employment | Granted scope; does not imply history, attendance correction, leave decision, or audit access |
| `staff.history.view` | Read ordinary staff/employment history | Granted object scope; prior contact values remain redacted |
| `staff.history.sensitive.view` | Read prior contact values in staff history | Must be combined with `staff.history.view`; narrow explicit object scope; access audited |
| `staff.attendance.view` | Read attendance lists/details | Minimal identity, eligibility, date, status, and safe provenance only |
| `staff.attendance.record` | Create manual Present/Absent attendance | Attendance administrator or assigned supervisor; target within organizational/direct-report scope |
| `staff.attendance.correct` | Append a reasoned attendance correction | Separate from record permission; current version and scope required |
| `staff.attendance.history.view` | Read immutable attendance creation/correction versions | Matching object scope; no contact or leave-reason fields |
| `staff.leave.submit_own` | Submit and withdraw own Pending request | Self scope only; trusted staff-account link required |
| `staff.leave.view_own` | Read own requests and decision outcomes | Self scope only |
| `staff.leave.queue.view` | Read scoped decision queue/history | Assigned supervisor or staff administrator scope; includes request reason only when required for decision/review |
| `staff.leave.decide` | Accept or reject one Pending request | Assigned supervisor or staff administrator with matching scope; requester cannot decide own request |
| `staff.leave.correct` | Append a superseding terminal decision with mandatory correction reason | Separately granted staff-administrator capability; matching scope; requester cannot correct own decision |
| `staff.leave.history.view` | Read request/decision correction chain | Matching scope; correction reason protected |
| `staff.audit.view` | Read privacy-minimized Staff audit events | Explicit review scope; read is itself audited; raw contacts/leave text excluded |

## Actor Mapping

| Clarified actor | Required capability and relationship |
|---|---|
| Staff record manager | `staff.record.manage` plus granted staff scope |
| Attendance administrator | `staff.attendance.record`; `staff.attendance.correct` additionally for correction |
| Assigned supervisor recording attendance | Same attendance capability plus active direct-supervisor relationship to target on the attendance date |
| Staff leave requester | `staff.leave.submit_own` and a unique active account-to-staff link |
| Assigned supervisor deciding leave | `staff.leave.decide` plus active direct-supervisor relationship covering the request dates |
| Staff administrator deciding leave | `staff.leave.decide` plus matching organizational scope |
| Terminal-decision corrector | `staff.leave.correct` plus matching scope; cannot be requester |
| History reviewer | `staff.history.view`; add `staff.history.sensitive.view` only when old contact values are required |
| Audit reviewer | `staff.audit.view` with an explicitly granted review scope |

## Operation Matrix

| Operation | Capability | Additional conditions |
|---|---|---|
| List/get current staff | `staff.record.view` | Object within scope; response projected |
| Create/update staff | `staff.record.manage` | Expected version for update; unique/reserved staff number; history and audit atomic |
| Lifecycle transition/re-employment | `staff.record.manage` | Allowed state; effective date; reason when required; no contradictory history |
| Read ordinary history | `staff.history.view` | Contact history redacted; access audited |
| Read historical contacts | `staff.history.view` + `staff.history.sensitive.view` | Explicit object scope; access audited |
| List attendance | `staff.attendance.view` | Only scoped staff; no leave reason/contact fields |
| Record attendance | `staff.attendance.record` | Administrator scope or direct report; Present/Absent only; valid workday/employment |
| Correct attendance | `staff.attendance.correct` | Expected version and reason; scoped target |
| Read attendance history | `staff.attendance.history.view` | Matching object scope; history access audited |
| Submit/withdraw own leave | `staff.leave.submit_own` | Self only; Active employment; Pending required for withdrawal |
| View own leave | `staff.leave.view_own` | Self only |
| View decision queue | `staff.leave.queue.view` | Supervisor/admin scope |
| Accept/reject leave | `staff.leave.decide` | Pending, expected version, non-self, matching scope; rejection reason mandatory |
| Correct terminal decision | `staff.leave.correct` | Existing current decision, expected version, non-self, matching scope, correction reason mandatory |
| Read leave correction chain | `staff.leave.history.view` | Matching scope |
| Read audit | `staff.audit.view` | Privacy-minimized projection; access audited |

## Field Projection Rules

| Data | Staff manager | Attendance recorder | Leave decision-maker | Requester | History reviewer | Audit reviewer |
|---|---:|---:|---:|---:|---:|---:|
| Current staff number/name/designation/department | Scoped | Minimal scoped | Minimal scoped | Own only when otherwise granted | Scoped | Reference only |
| Current contact details | Scoped if needed | No | No | Own only when otherwise granted | Scoped if needed | No |
| Prior contact values | No by default | No | No | No | Only with sensitive-history permission | No |
| Attendance status/date | If separately granted | Scoped | Conflict summary only | No by this feature | If separately granted | Safe reference only |
| Attendance correction history | If separately granted | No by record permission alone | Conflict summary only | No by this feature | With attendance-history permission | Safe reference only |
| Leave request reason | No by record permission alone | No | Scoped request only | Own request | Only with leave-history permission | No |
| Rejection reason / approval note | No by record permission alone | No | Scoped request | Own outcome | With leave-history permission | Safe reason code only |
| Correction reason | No by record permission alone | Own correction where needed | With leave-history permission | Outcome only | With leave-history permission | Safe reason code/reference |
| Salary/payroll/payslip/leave balance | Never | Never | Never | Never | Never | Never |

## Concurrency and Revocation

- Permission and direct-supervisor scope are re-read inside the command transaction.
- If two actors decide the same Pending request, the first valid commit succeeds; the other receives `409 stale_version` or `409 invalid_transition`.
- If authorization is revoked after the UI loads, the command is denied and no partial domain record is created.
- Audit failure prevents sensitive mutations. A denied read or write never falls back to broader data.
