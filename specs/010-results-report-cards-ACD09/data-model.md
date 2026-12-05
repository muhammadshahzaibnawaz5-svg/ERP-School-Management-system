# Data Model: Results and Report Cards

## Entity: ResultBatch

| Field | Type | Description | Constraints |
|-------|------|-------------|-------------|
| `id` | UUID | Primary key | Not null, unique |
| `term` | VARCHAR | Examination term (e.g., "Fall 2026", "Spring 2026") | Not null |
| `grade_level` | VARCHAR | Student grade/year level | Not null |
| `section` | VARCHAR | Class section identifier | Not null |
| `status` | ENUM | `draft`, `approved`, `published`, `superseded` | Default: `draft` |
| `calculated_at` | DATETIME | Timestamp when batch was last calculated | Nullable |
| `published_at` | DATETIME | Timestamp when batch was published | Nullable |
| `admin_notes` | TEXT | Administrative notes (optional) | Nullable |
| `created_by` | UUID | Administrator who created the batch | FK → users |
| `updated_at` | DATETIME | Last update timestamp | |

### Relationships
- **1:N** → `ReportCardVersion` (one batch produces many versions)
- **1:N** → `ResultAuditEvent` (batch changes generate audit events)

---

## Entity: ReportCardVersion

| Field | Type | Description | Constraints |
|-------|------|-------------|-------------|
| `id` | UUID | Primary key | Not null, unique |
| `batch_id` | UUID | FK → ResultBatch | Not null |
| `student_id` | UUID | FK → Student | Not null |
| `version_number` | INTEGER | Sequential version (1, 2, 3...) | Not null |
| `status` | ENUM | `current`, `superseded` | Default: `current` |
| `aggregated_percentage` | DECIMAL(5,2) | Total earned / max × 100, rounded 2dp | Not null |
| `aggregate_grade_letter` | VARCHAR | Grade letter (A, B, C, D, F) | Not null |
| `aggregate_grade_point` | DECIMAL(3,2) | GPA equivalent (optional) | Nullable |
| `published_at` | DATETIME | Timestamp when this version was published | Nullable |
| `superseded_by_version_id` | UUID | FK → ReportCardVersion that superseded this | Nullable |
| `correction_reason` | TEXT | Reason for correction (if any) | Nullable |
| `created_at` | DATETIME | Timestamp when version was generated | Not null |
| `updated_at` | DATETIME | Last update timestamp | |

### Relationships
- **N:1** → `ResultBatch` (belongs to a batch)
- **N:1** → `Student` (student record)
- **1:1** → `ResultAuditEvent` (version generation/create generates audit event)

---

## Entity: StudentGuardianLink

| Field | Type | Description | Constraints |
|-------|------|-------------|-------------|
| `id` | UUID | Primary key | Not null, unique |
| `student_id` | UUID | FK → Student | Not null |
| `guardian_id` | UUID | FK → User (guardian account) | Not null |
| `relationship` | VARCHAR | e.g., "Father", "Mother", "Guardian" | Not null |
| `is_verified` | BOOLEAN | Whether guardian identity verified | Default: false |
| `can_view_published_results` | BOOLEAN | Whether this link can view published report cards | Default: true |
| `created_at` | DATETIME | Timestamp when link was established | Not null |
| `updated_at` | DATETIME | Last update timestamp | |

### Constraints
- **UNIQUE**(student_id, guardian_id) — no duplicate links
- Index on `guardian_id` + `can_view_published_results` for portal access queries
- Verified guardians (`is_verified = true`) automatically granted view permission

---

## Entity: ResultAuditEvent

| Field | Type | Description | Constraints |
|-------|------|-------------|-------------|
| `id` | UUID | Primary key | Not null, unique |
| `batch_id` | UUID | FK → ResultBatch (nullable) | Nullable |
| `version_id` | UUID | FK → ReportCardVersion (nullable) | Nullable |
| `actor_id` | UUID | User who performed the action | Not null |
| `action` | ENUM | `calculate`, `review`, `approve`, `publish`, `correct`, `supersede` | Not null |
| `target_resource` | VARCHAR | e.g., "ResultBatch", "ReportCardVersion" | Not null |
| `target_id` | UUID | ID of the resource affected | Not null |
| `previous_state` | TEXT | JSON or string prior to action | Nullable |
| `new_state` | TEXT | JSON or string after action | Nullable |
| `reason` | TEXT | Business reason for the action | Nullable |
| `timestamp` | DATETIME | When the action occurred | Not null |
| `ip_address` | VARCHAR | Client IP (optional) | Nullable |
| `user_agent` | VARCHAR | Client user agent (optional) | Nullable |

### Constraints
- **Append-only**: Never UPDATE or DELETE; new rows only
- **Index on timestamp** for audit queries
- **FK enforce**: actor_id references authenticated users table

---

## Entity: PaperMark

| Field | Type | Description | Constraints |
|-------|------|-------------|-------------|
| `id` | UUID | Primary key | Not null, unique |
| `student_id` | UUID | FK → Student | Not null |
| `batch_id` | UUID | FK → ResultBatch | Not null |
| `paper_code` | VARCHAR | Examination paper code (e.g., "MATH-101", "ENG-201") | Not null |
| `obtained_marks` | DECIMAL(5,2) | Marks actually earned | Not null |
| `maximum_marks` | DECIMAL(5,2) | Maximum possible marks for this paper | Not null |
| `status` | ENUM | `draft`, `approved`, `rejected` | Default: `draft` |
| `exempt` | BOOLEAN | Whether paper is exempt (missed due to mid-term enrollment) | Default: false |
| `exempt_signoff_by` | UUID | FK → Admin who granted exemption | Nullable |
| `weightage` | DECIMAL(4,2) | Paper weight toward aggregate (from ACD-06 config) | Default: 1.00 |
| `created_at` | DATETIME | Timestamp when mark record was created | Not null |
| `updated_at` | DATETIME | Last update timestamp | |

### Constraints
- **UNIQUE**(student_id, batch_id, paper_code) — one mark per paper per student per batch
- If `exempt = true`: `obtained_marks` and `maximum_marks` are set to `NULL`; paper excluded from percentage denominator per Q1 clarification
- Status flow: `draft` → `approved` → may not be changed to `rejected` without admin override

---

## Summary of Data Model Decisions

| Decision | Rationale |
|----------|-----------|
| **Append-only audit** (ResultAuditEvent) | Constitution VI: immutable auditability; historical integrity preserved on corrections |
| **Versioned ReportCardVersion** | Q5 clarification: manual re-publish required; each publish generates new version, prior version marked `superseded` |
| **StudentGuardianLink.can_view_published_results** | Q2 clarification: all verified guardians linked to student can view published report cards |
| **PaperMark.exempt flag** | Q1 clarification: mid-term enrollment missed papers marked Exempt/Not Applicable, excluded from numerator and denominator |
| **PaperMark.weightage** | ACD-06 configuration: paper weightages configured during examination setup affect aggregate calculation |
| **Status lifecycle: Draft → Approved → Published** | Standard result lifecycle; correction generates new version with `superseded` prior version |
| **Aggregated percentage rounded to 2dp** | Spec requirement: half-up rounding for all percentage calculations |

---