# Data Model: Examination Setup, Test Sessions, and Marks Approval

**Feature**: Examination Setup, Test Sessions, and Marks Approval (`specs/008-exams-marks-test-sessions`)

## Entities & Relationships

```
[AcademicSession] (ACD-01)
       │
       ├─<> [ExaminationEvent] (ACD-06)
       │          │
       │          └─<> [ExamPaper] (ACD-06)
       │                     │
       │                     ├─<> [MarksBatch] (ACD-08)
       │                     │         │
       │                     │         └─<> [StudentMarkRecord] (ACD-08)
       │                     │                    │
       │                     │                    └─<> [MarkRecordVersion] (ACD-08)
       │                     │
       │                     └─(SessionClassOffering links via offering_id)
       │
       └─<> [TestSession] (ACD-10)
                  │
                  └─<> [MarksBatch] (ACD-08)
                            │
                            └─<> [StudentMarkRecord] (ACD-08)
```

---

## Entity Definitions

### 1. ExaminationEvent (ACD-06)
Represents a formal multi-paper examination period (e.g., "Mid-Term Examination 2026-2027").

| Field | Type | Constraints | Description |
|---|---|---|---|
| `id` | UUID / ULID | PK | Unique identifier |
| `school_id` | UUID | FK, Not Null | School branch tenant ID |
| `academic_session_id` | UUID | FK, Not Null | Bound academic session (ACD-01) |
| `title` | VARCHAR(150) | Not Null | Examination event title |
| `exam_category` | VARCHAR(50) | Not Null | e.g., `Mid-Term`, `Final`, `Diagnostic` |
| `start_date` | DATE | Not Null | Inclusive start date |
| `end_date` | DATE | Not Null | Inclusive end date |
| `status` | ENUM | Not Null (`Draft`, `Scheduled`, `Published`, `Completed`, `Cancelled`, `Archived`) | Lifecycle state |
| `created_by` | UUID | FK, Not Null | Creator user ID |
| `created_at` | TIMESTAMPTZ | Not Null | Creation timestamp |
| `updated_at` | TIMESTAMPTZ | Not Null | Last update timestamp |

### 2. ExamPaper (ACD-06)
Represents an individual subject paper within an examination event.

| Field | Type | Constraints | Description |
|---|---|---|---|
| `id` | UUID / ULID | PK | Unique identifier |
| `examination_event_id` | UUID | FK, Not Null | Parent examination event ID |
| `subject_id` | UUID | FK, Not Null | Subject ID from academic structure |
| `offering_ids` | JSONB / Array | Not Null | Target session-class offering IDs |
| `title` | VARCHAR(150) | Not Null | Paper title (e.g., "Mathematics Paper 1") |
| `exam_date` | DATE | Not Null | Scheduled date within session calendar |
| `start_time` | TIME | Not Null | Exam start time |
| `end_time` | TIME | Not Null | Exam end time |
| `venue_room` | VARCHAR(100) | Nullable | Room or hall allocation |
| `maximum_marks` | NUMERIC(6,2) | Not Null, > 0 | Maximum possible score |
| `passing_threshold` | NUMERIC(6,2) | Not Null, > 0, <= max_marks | Passing threshold score |
| `weightage_percentage` | NUMERIC(5,2) | Not Null, 0 to 100 | Weightage of this paper in the overall examination event |
| `created_at` | TIMESTAMPTZ | Not Null | Creation timestamp |
| `updated_at` | TIMESTAMPTZ | Not Null | Last update timestamp |

### 3. TestSession (ACD-10)
Represents a routine or continuous assessment (e.g., weekly quiz, unit test).

| Field | Type | Constraints | Description |
|---|---|---|---|
| `id` | UUID / ULID | PK | Unique identifier |
| `school_id` | UUID | FK, Not Null | School branch tenant ID |
| `academic_session_id` | UUID | FK, Not Null | Bound academic session |
| `offering_id` | UUID | FK, Not Null | Target session-class offering ID |
| `subject_id` | UUID | FK, Not Null | Subject ID |
| `title` | VARCHAR(150) | Not Null | Test title |
| `test_category` | VARCHAR(50) | Not Null | e.g., `Weekly Quiz`, `Unit Test`, `Monthly Assessment` |
| `test_date` | DATE | Not Null | Scheduled test date |
| `maximum_marks` | NUMERIC(6,2) | Not Null, > 0 | Maximum possible score |
| `passing_threshold` | NUMERIC(6,2) | Not Null, > 0, <= max_marks | Passing threshold score |
| `description` | TEXT | Nullable | Topic / description |
| `status` | ENUM | Not Null (`Draft`, `Active`, `Completed`, `Cancelled`, `Archived`) | Lifecycle state |
| `created_by` | UUID | FK, Not Null | Creator user ID |
| `created_at` | TIMESTAMPTZ | Not Null | Creation timestamp |
| `updated_at` | TIMESTAMPTZ | Not Null | Last update timestamp |

### 4. MarksBatch (ACD-08)
Represents a submitted batch of marks for an exam paper or test session by a teacher.

| Field | Type | Constraints | Description |
|---|---|---|---|
| `id` | UUID / ULID | PK | Unique identifier |
| `assessment_type` | ENUM | Not Null (`ExamPaper`, `TestSession`) | Assessment entity type |
| `assessment_id` | UUID | Not Null | FK to ExamPaper or TestSession |
| `offering_id` | UUID | FK, Not Null | Target class offering ID |
| `teacher_id` | UUID | FK, Not Null | Entering/submitting teacher user ID |
| `status` | ENUM | Not Null (`Draft`, `Submitted`, `Approved`, `Rejected`) | Batch workflow state |
| `submitted_at` | TIMESTAMPTZ | Nullable | Submission timestamp |
| `approved_by` | UUID | FK, Nullable | Approver user ID |
| `approved_at` | TIMESTAMPTZ | Nullable | Approval timestamp |
| `rejection_reason` | TEXT | Nullable | Mandatory reason if rejected |
| `published_at` | TIMESTAMPTZ | Nullable | Separate publication timestamp for student portal visibility |
| `published_by` | UUID | FK, Nullable | Publisher user ID |
| `created_at` | TIMESTAMPTZ | Not Null | Creation timestamp |
| `updated_at` | TIMESTAMPTZ | Not Null | Last update timestamp |

### 5. StudentMarkRecord (ACD-08)
Represents an individual student's mark entry within a marks batch.

| Field | Type | Constraints | Description |
|---|---|---|---|
| `id` | UUID / ULID | PK | Unique identifier |
| `marks_batch_id` | UUID | FK, Not Null | Parent marks batch ID |
| `assessment_type` | ENUM | Not Null (`ExamPaper`, `TestSession`) | Assessment type |
| `assessment_id` | UUID | Not Null | Assessment ID |
| `student_id` | UUID | FK, Not Null | Student ID |
| `session_class_subject_id` | UUID | FK, Not Null | Session-class-subject (offering) ID for roster membership validation |
| `score` | NUMERIC(6,2) | Nullable | Numeric score (0 to maximum_marks); null if Absent or Exempt |
| `participation_status` | ENUM | Not Null (`Present`, `Absent`, `Exempt`) | Student participation status |
| `exemption_note` | TEXT | Nullable | Mandatory justification note if Exempt |
| `is_passing` | BOOLEAN | Computed / Stored | True if score >= passing_threshold (false if Absent, null if Exempt) |
| `version` | INT | Not Null, Default 1 | Record version number |
| `superseded_at` | TIMESTAMPTZ | Nullable | Timestamp when superseded by a correction |
| `superseded_by_id` | UUID | FK, Nullable | ID of superseding record version |
| `created_at` | TIMESTAMPTZ | Not Null | Creation timestamp |
| `updated_at` | TIMESTAMPTZ | Not Null | Last update timestamp |

**Partial Unique Index**:
`CREATE UNIQUE INDEX idx_current_student_mark ON student_mark_record (assessment_type, assessment_id, student_id) WHERE superseded_at IS NULL;`

### 6. MarkRecordVersion (ACD-08)
Immutable audit trail of record corrections.

| Field | Type | Constraints | Description |
|---|---|---|---|
| `id` | UUID / ULID | PK | Unique identifier |
| `student_mark_record_id` | UUID | FK, Not Null | Original mark record ID |
| `corrected_by` | UUID | FK, Not Null | Corrector user ID |
| `previous_score` | NUMERIC(6,2) | Nullable | Score before correction |
| `new_score` | NUMERIC(6,2) | Nullable | Score after correction |
| `previous_status` | VARCHAR(20) | Not Null | Status before correction |
| `new_status` | VARCHAR(20) | Not Null | Status after correction |
| `correction_reason` | TEXT | Not Null | Mandatory justification reason |
| `created_at` | TIMESTAMPTZ | Not Null | Correction timestamp |

---

## State Transitions

### Examination Event
- `Draft` ──(Publish/Schedule)──> `Scheduled` / `Published`
- `Published` ──(Date Reached / Completed)──> `Completed`
- Any state except `Completed` ──(Cancel/Archive)──> `Cancelled` / `Archived`

### Test Session
- `Draft` ──(Activate)──> `Active`
- `Active` ──(Complete)──> `Completed`
- `Draft` or `Active` ──(Cancel/Archive)──> `Cancelled` / `Archived`

### Marks Batch Workflow
- `Draft` ──(Teacher Submit)──> `Submitted`
- `Submitted` ──(Approver Approve)──> `Approved` (locks entries)
- `Submitted` ──(Approver Reject)──> `Rejected` (reverts to `Draft` for teacher edit)
- `Approved` ──(Publisher Publish)──> Visible to Students in Portal (`published_at` set)
- `Approved` ──(Authorized Correction)──> New version created via `MarkRecordVersion` with mandatory audit reason.
