# Finance Tracking Permissions Contract

**Feature**: `specs/015-finance-tracking`  
**Date**: 2026-12-07  
**Scope**: FIN-01..FIN-04 only. Permission keys are stable identifiers mapped to the existing ROL catalog.

## Principles

- **Deny by Default**: Server-side permission guards check every request.
- **Granular Export Authorization**: Five distinct export permissions exist; grant of view or export for one report type does not grant export for others.
- **Privacy Gating**: Staff salary breakdown requires `staff.salary.view` from Staff & Salary; student fee breakdown requires `finance.student_fee.view`.
- **Self-Approval Guard**: Server checks `actor_user_id != created_by` regardless of roles held.

---

## Permission Catalog

| Permission Key | Description | Target Operations |
|---|---|---|
| `finance.view` | View finance transactions, categories, and report UI summaries | `GET /finance/transactions*`, `GET /finance/categories`, `GET /finance/reports/*`, `GET /finance/exports/{id}` |
| `finance.transaction.record` | Record manual non-fee income or general expense entries | `POST /finance/transactions` |
| `finance.transaction.approve` | Approve or reject pending manual transactions | `POST /finance/transactions/{id}/approve`, `POST /finance/transactions/{id}/reject` |
| `finance.transaction.reverse` | Execute full reversal and optional replacement of posted manual records | `POST /finance/transactions/{id}/reverse` |
| `finance.category.manage` | Create, update, or deactivate manual money categories | `POST /finance/categories`, `PATCH /finance/categories/{id}` |
| `finance.approval_rule.manage` | Configure monetary approval thresholds and rules | `GET /finance/approval-rules`, `POST /finance/approval-rules` |
| `finance.student_fee.view` | View per-student fee transaction details in reports | `GET /finance/reports/STUDENT_FEE` (detailed student rows) |
| `finance.staff_money.view` | View staff-related money aggregate reports | `GET /finance/reports/STAFF_MONEY` (aggregate view) |
| `staff.salary.view` *(consumed)* | View individual staff salary breakdowns in reports | `GET /finance/reports/STAFF_MONEY` (unredacted staff rows) |
| `finance.export.money_in` | Export Money-In report to PDF or Excel | `POST /finance/reports/MONEY_IN/exports`, `GET /finance/exports/{id}/download` |
| `finance.export.money_out` | Export Money-Out/Expenses report to PDF or Excel | `POST /finance/reports/MONEY_OUT_EXPENSES/exports`, `GET /finance/exports/{id}/download` |
| `finance.export.consolidated` | Export Consolidated report to PDF or Excel | `POST /finance/reports/CONSOLIDATED/exports`, `GET /finance/exports/{id}/download` |
| `finance.export.student_fee` | Export Student Fee Tracking report to PDF or Excel | `POST /finance/reports/STUDENT_FEE/exports`, `GET /finance/exports/{id}/download` |
| `finance.export.staff_money` | Export Staff-Related Money report to PDF or Excel | `POST /finance/reports/STAFF_MONEY/exports`, `GET /finance/exports/{id}/download` |
| `finance.audit.view` | Access append-only finance audit logs | `GET /finance/audit-events` |
| `finance.reconciliation.view` | View source health checkpoints and reconciliation status | `GET /finance/source-health` |

---

## Role to Permission Mapping

| Permission Key | Principal / Owner | Accountant | Finance Approver | School Admin | Auditor |
|---|:---:|:---:|:---:|:---:|:---:|
| `finance.view` | Yes | Yes | Yes | Yes | Yes |
| `finance.transaction.record` | Yes | Yes | Yes | Yes | No |
| `finance.transaction.approve` | Yes | No | Yes | Optional | No |
| `finance.transaction.reverse` | Yes | No | Yes | Optional | No |
| `finance.category.manage` | Yes | Yes | Yes | Yes | No |
| `finance.approval_rule.manage` | Yes | No | Yes | No | No |
| `finance.student_fee.view` | Yes | Yes | Yes | Yes | Yes |
| `finance.staff_money.view` | Yes | Yes | Yes | Yes | Yes |
| `staff.salary.view` | Yes | No | Yes | Optional | No |
| `finance.export.money_in` | Yes | Yes | Yes | Yes | Explicit Grant |
| `finance.export.money_out` | Yes | Yes | Yes | Yes | Explicit Grant |
| `finance.export.consolidated` | Yes | Yes | Yes | Yes | Explicit Grant |
| `finance.export.student_fee` | Yes | Yes | Yes | Yes | Explicit Grant |
| `finance.export.staff_money` | Yes | Optional | Yes | Optional | Explicit Grant |
| `finance.audit.view` | Yes | No | Yes | Yes | Yes |
| `finance.reconciliation.view` | Yes | Yes | Yes | Yes | Yes |
