# Research: Examination Setup, Test Sessions, and Marks Approval

**Feature**: Examination Setup, Test Sessions, and Marks Approval (`specs/008-exams-marks-test-sessions`)

## 1. Unified Schedule Conflict Detection (Exam Papers & Test Sessions)
- **Decision**: Implement a unified SQL conflict query checking overlapping date-time ranges and shared room IDs or class/section IDs across both `exam_paper` and `test_session` tables (or a unified scheduling view/index).
- **Rationale**: Ensures that no room or class/section can be double-booked across formal exam papers and routine test sessions, preventing physical or logistical overlap.
- **Alternatives Considered**: Keeping exam and test conflicts separate. Rejected because students and rooms cannot be in two places at once regardless of assessment type.

## 2. Roster Completeness & Validation
- **Decision**: Enforce a mandatory validation check during batch submission: fetch active class roster membership for the assessment date, and verify that every student ID has either a valid numeric score (0 ≤ score ≤ max_marks) or an explicit status flag (`Absent` or `Exempt` with non-empty note).
- **Rationale**: Prevents incomplete mark submissions from reaching approvers, ensuring total accountability for every enrolled student.
- **Alternatives Considered**: Allowing partial submission and treating missing marks as default zeros. Rejected because unentered marks must be explicitly distinguished (`Absent` vs `Exempt` vs graded).

## 3. Versioned Student Mark Records & Partial Unique Index
- **Decision**: Use a versioned table pattern (`student_mark_record`) with a partial unique index: `UNIQUE (assessment_type, assessment_id, student_id) WHERE superseded_at IS NULL`. Corrections insert a new record, setting `superseded_at` on the prior record.
- **Rationale**: Guarantees exactly one active current mark record per student per assessment while preserving complete immutable history of all corrections for auditability.
- **Alternatives Considered**: In-place updates with an audit log. Rejected because historical reconstruction becomes complex and prone to race conditions.

## 4. Atomic Batch Approval & Separate Publication
- **Decision**: Approval operates on the entire `marks_batch` as a single unit. All associated `student_mark_record` rows transition from `Submitted` to `Approved` in a single transaction. A separate `published_at` timestamp and publisher ID column on the batch controls student portal visibility.
- **Rationale**: Aligns with institutional governance where academic moderation/approval precedes official release of results to students.
- **Alternatives Considered**: Auto-publishing upon approval or selective per-student approval. Rejected based on clarification decisions (batch-level only approval and separate publish step).
