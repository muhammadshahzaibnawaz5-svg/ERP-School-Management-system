# Fee Collection Permissions Contract

**Feature**: `specs/013-fee-collection-adjustments`  
**Date**: 2026-12-05  
**Scope**: FEE-05–FEE-08 only. Permission keys are proposed stable names and MUST be mapped to the existing ROL permission catalog; this feature does not invent new product roles.

## Enforcement Rules

- Deny by default; every endpoint checks permission and object scope server-side.
- Scope dimensions: school/campus, academic session, class, student, and verified guardian/student link.
- Students and guardians have read-only own-record access and never receive staff-only fields.
- Approval requires an independent approver: requester ≠ approver, regardless of role.
- Approval limits apply to the financial effect (`appliedAmount` or reversal amount), not the requested nominal value.
- Student/parent projections are separate server-side DTOs, not client-side field filtering.
- Every sensitive read or write appends an audit event where supported.
- Audit-evidence reads require `fee.audit.view`, are read-only, and append `AUDIT_VIEWED`; staff history reads append `HISTORY_VIEWED` where supported.

## Permission Matrix

| Permission | Purpose | Accountant / Cashier | Finance Admin / Fee Admin | Finance Approver / Principal / School Owner | School Admin / Authorized Viewer | Student / Parent / Guardian | Read-only Reviewer / Auditor |
|---|---|---:|---:|---:|---:|---:|---:|
| `fee.dues.view` | View dues/statements within scope | Yes | Yes | Yes | Scoped | No | Yes |
| `fee.dues.view_all` | View school-wide dues list | No | Yes | Yes | No | No | No |
| `fee.history.view` | View full staff history | Yes | Yes | Yes | Scoped | No | Yes |
| `fee.history.view_own` | View parent-friendly own statement | No | No | No | No | Yes | No |
| `fee.payment.view` | View payment and allocation detail | Yes | Yes | Yes | Scoped | No | Yes |
| `fee.payment.record` | Post cash/bank/cheque payment | Yes | If also cashier | No | No | No | No |
| `fee.payment.reverse.request` | Request payment reversal | Yes | Yes | Yes | No | No | No |
| `fee.payment.reverse.approve` | Approve/reject payment reversal within limit | No | No | Yes | No | No | No |
| `fee.adjustment.view` | View adjustment requests and decisions | Yes | Yes | Yes | Scoped | No | Yes |
| `fee.adjustment.request` | Request discount/concession/scholarship/waiver/correction | No | Yes | Yes | No | No | No |
| `fee.adjustment.approve` | Approve/reject adjustment within limit | No | No | Yes | No | No | No |
| `fee.adjustment.reverse.request` | Request adjustment reversal | No | Yes | Yes | No | No | No |
| `fee.adjustment.reverse.approve` | Approve/reject adjustment reversal within limit | No | No | Yes | No | No | No |
| `fee.reversal.view` | View reversal requests | Yes | Yes | Yes | Scoped | No | Yes |
| `fee.receipt.view` | View staff receipt | Yes | Yes | Yes | Scoped | No | Yes |
| `fee.receipt.view_own` | View own receipt | No | No | No | No | Yes | No |
| `fee.receipt.reprint` | Reprint receipt without changing financial state | Yes | Yes | Yes | Scoped | No | No |
| `fee.audit.view` | View collection audit events | No | No | Yes | No | No | Yes |

## Approval Notes

- A Finance Approver, Principal, or School Owner may approve only up to the configured limit attached to their role/assignment.
- Above-limit requests remain pending for a higher-limit approver; the system does not partially approve a request.
- Reversal authority is explicit; being a cashier or requester does not grant approval.
- Rejected and cancelled requests are excluded from parent/student statements but remain visible to authorized staff and auditors.
- Approver identities and internal decision notes are staff/auditor-only fields.
