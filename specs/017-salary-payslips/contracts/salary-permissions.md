# Salary and Payslips Permission Contract

**Feature**: `017-salary-payslips`
**Requirements**: STF-02, STF-04
**Authority**: ROL owns roles, grants, and assignment. These capability keys do not create fixed product roles.

## Enforcement Rules

- Deny by default. A visible control, an earlier successful read, a client-supplied role, staff id, version, scope, approver, or amount never grants authority.
- Resolve the authenticated principal, current capabilities, school/organizational scope, staff link, and target object server-side for every request, and re-evaluate immediately before commit.
- A capability is necessary but not sufficient: the target must also fall inside the caller's granted scope.
- Protected denials return the same shape whether or not the record exists.
- Every private response uses a field allowlist and `Cache-Control: no-store`; private files are served only through an authorized download action.
- Denied sensitive actions and all history/audit reads create privacy-minimized audit events.
- No capability here grants attendance recording, leave approval, role administration, finance posting, or payslip delivery to an unauthorized channel.

## Capability Catalog

| Capability | Operations | Scope and field boundary |
|---|---|---|
| `staff.salary.configure` | Create a salary configuration; close a configuration with a new effective date | Granted staff scope; configuration fields only; cannot calculate, approve, generate, or send |
| `staff.salary.view` | Read salary lists, run line detail, payslips, and salary amounts | Granted staff/department scope; shared with Finance for staff money reporting; never implied by staff-record access |
| `staff.salary.config_history.view` | Read configuration history including prior amounts and effective ranges | Must be combined with `staff.salary.view`; matching object scope |
| `staff.salary.list.export` | Export an `APPROVED` or `ISSUED` salary list as PDF | Must be combined with `staff.salary.view`; export is audited; no Excel/CSV |
| `staff.payroll.prepare` | Create a run, calculate, resolve flags, view unapproved lines, submit | Granted scope; cannot approve or release; amounts require `staff.salary.view` |
| `staff.payroll.approve` | Approve or reject a submitted run version | Granted scope; target preparer must differ from the caller; approval never releases or sends |
| `staff.payroll.release` | Release an approved run version to `ISSUED` | Separately granted; scope-checked; audited |
| `staff.payroll.correct` | Open a reasoned correction case on an `APPROVED` or `ISSUED` version | Separately granted; matching scope; the replacement version still needs a separate approver and release |
| `staff.payslip.generate` | Generate payslips for an `APPROVED` or `ISSUED` version | Granted scope; no amount visibility implied; no send right |
| `staff.payslip.deliver` | Send, resend (with reason), and enqueue delivery | Enqueues only for an `ISSUED` version; sees recipient identity, period, and status, never amounts |
| `staff.payslip.delivery.view` | Read delivery status and safe failure reasons | Granted scope; no amounts, no payslip content, no recipient address in bulk export |
| `staff.payslip.view_own` | Read and download only the caller's own issued payslips and own delivery status | Self scope from the trusted staff link; no other staff reference accepted |
| `staff.payroll.history.view` | Read run, payslip, delivery, and correction history | Matching object scope; amounts only with `staff.salary.view`; recipient addresses excluded |
| `staff.salary.audit.view` | Read privacy-minimized salary audit events | Explicit review scope, optionally time-bounded; the read is itself audited; payload contains no amounts |

## Separation-of-Duty Rules

| Rule | Enforcement |
|---|---|
| Approver differs from preparer | Server compares the trusted actor with `prepared_by`; self-approval is denied even when one actor holds both capabilities (`409 self_approval_denied`). |
| Approval does not release | `staff.payroll.approve` cannot set `ISSUED`; `POST /release` requires `staff.payroll.release`. |
| Generation does not deliver | `staff.payslip.generate` cannot enqueue email; delivery requires `staff.payslip.deliver` and an `ISSUED` version. |
| Delivery does not read salary | Delivery projections omit `netPay`, `monthlyBasic`, deductions, and totals. |
| Recipient cannot reach peers | Own-payslip routes resolve the staff link server-side and ignore client-supplied staff ids. |
| Correction is deliberate | Opening a case requires `staff.payroll.correct` and a reason; the replacement version still needs a different approver and a separate release. |

## Clarified Actor Mapping

| Spec actor | Required capabilities |
|---|---|
| Salary configurator | `staff.salary.configure`, optionally `staff.salary.config_history.view` (+ `staff.salary.view`) |
| Payroll preparer | `staff.payroll.prepare`, optionally `staff.salary.view` for amounts |
| Payroll approver | `staff.payroll.approve`, optionally `staff.payroll.release`, `staff.payroll.correct`, `staff.salary.view` |
| Payslip delivery operator | `staff.payslip.generate`, `staff.payslip.deliver`, `staff.payslip.delivery.view` (no salary view required) |
| Salary viewer | `staff.salary.view`, optionally `staff.salary.list.export` |
| Payslip recipient | `staff.payslip.view_own` only |
| Auditor / history reviewer | `staff.payroll.history.view`, `staff.salary.audit.view`; amounts only with `staff.salary.view` |

## Field Projection Rules

| Projection | Includes | Excludes |
|---|---|---|
| Salary list / run lines | Staff reference, name/number, basic, covered days, day counts, deductions, net pay, totals, flags | Recipient addresses, leave reasons, attendance notes |
| Delivery status | Payslip id, staff reference, period, state, attempt count, timestamps, safe failure code | Amounts, file content, address in aggregate views |
| Own payslip | Caller's own payslip and delivery status | Any other staff, any run administration |
| History | Versions, actors, safe reasons, state changes | Amounts without `staff.salary.view`; addresses unless delivery history is in scope |
| Audit | Action, actor, references, outcome, reason code | Amounts, basic salary, net pay, recipient address, payslip bytes |

## Explicitly Rejected Capabilities

- `staff.payroll.admin` (collapses separation of duties)
- Any `staff.salary.export_excel` or CSV capability
- Any capability that reads another staff member's payslip through the recipient role
- Any finance-posting or bank-transfer capability
