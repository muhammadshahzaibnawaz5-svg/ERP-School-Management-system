# Quickstart Validation Guide: Examination Setup, Test Sessions, and Marks Approval

**Feature**: Examination Setup, Test Sessions, and Marks Approval (`specs/008-exams-marks-test-sessions`)

## Prerequisites
- Node.js 24 LTS & npm workspace initialized
- PostgreSQL 16 running via Docker Compose (`lms_app` database)
- Completed migrations up to `0007_student_attendance`

## Setup & Migration
1. Apply the new migration:
   ```bash
   npm run prisma:migrate -- --name 0008_exams_marks_test_sessions
   ```
2. Run backend API tests:
   ```bash
   npm test -- exams-marks
   ```

## End-to-End Validation Scenarios

### 1. Examination Setup & Schedule Conflict Validation (ACD-06)
- **Action**: Administrator creates an Examination Event and schedules an Exam Paper on a date designated as a holiday in the active academic calendar.
- **Expected Result**: Validation blocks setup with calendar holiday error message.
- **Action**: Administrator schedules two exam papers for the same room at overlapping times.
- **Expected Result**: Validation blocks scheduling with room time overlap error.

### 2. Test Session Lifecycle & Completion (ACD-10)
- **Action**: Teacher creates a Test Session in `Draft`, activates it, and transitions it to `Completed`.
- **Expected Result**: Marks entry window closes preventing edits, and draft marks are NOT auto-submitted. Teacher must explicitly submit.

### 3. Marks Validation & Roster Completeness (ACD-08)
- **Action**: Teacher enters marks for a class roster but leaves one student blank. Teacher attempts to submit batch.
- **Expected Result**: Submission rejected due to missing/unflagged roster entries.
- **Action**: Teacher flags the student as `Absent` or `Exempt` (with note) and submits.
- **Expected Result**: Batch successfully transitions to `Submitted`.

### 4. Approval, Rejection & Publication Workflow (ACD-08)
- **Action**: Approver reviews submitted marks batch and approves it as a single unit.
- **Expected Result**: Records transition to `Approved`, student entries lock against editing, but marks remain **hidden from students**.
- **Action**: Authorized publisher executes `Publish Results` action.
- **Expected Result**: Marks become visible in student portal. Audit logs record publisher ID and timestamp.
