# Quickstart: Results and Report Cards Validation Guide

This guide describes how to validate the end-to-end functionality of the Results and Report Cards module.

## Prerequisites
- A functional school ERP system (e.g., PHP-based backend, web portal).
- User roles defined: **Administrator** (e.g., Examination Officer), **Teacher/Coordinator**, **Guardian**, **Student**.
- Pre-populated test data (per SC-010): 200 classes, 5,000 students, 50,000 term mark records.
- Examination setup (`ACD-06`) and marks (`ACD-08`) approved and available.

## Validation Scenarios

### 1. Happy Path: Calculation, Approval, and Publication
1. **Initiate Calculation**: Administrator initiates result calculation for a term batch (Grade X, Section Y).
2. **Review/Approval**: Teacher/Coordinator reviews generated results. Ensure aggregate percentages, grades, and class ranks are accurate.
3. **Approval**: Administrator approves the result batch (`ACD-08` status: `Approved`).
4. **Publication**: Administrator executes `Publish Results` action.
5. **Verification**:
    - **Portal**: Student/Guardian log in; confirm `Published` report card is visible.
    - **Notifications**: Check communication logs (Email/SMS/WhatsApp/Portal Alert) to verify notifications were sent to authorized guardians/students.
    - **Data**: Verify `ReportCardVersion` record exists with status `current`.

### 2. Edge Case: Mid-term Enrollment (Exemption)
1. **Prepare Data**: Enroll a student mid-term; mark a missed paper as `Exempt` with administrative sign-off (`PaperMark.exempt = true`).
2. **Calculate**: Re-calculate results for the batch.
3. **Verify**:
    - Ensure the exempt paper is excluded from the numerator and denominator of the aggregate percentage.
    - Verify report card shows paper result as "Exempt" or "N/A" and does not skew the percentage calculation.
    - Verify student is excluded from class ranking.

### 3. Workflow: Mark Correction and Re-publication
1. **Correct Mark**: Administrator updates a mark for a published batch (`PaperMark` change).
2. **Review/Re-approve**: Administrator re-approves the updated marks.
3. **Re-publish**: Administrator triggers `Publish Results` action again.
4. **Verify**:
    - **Version History**: Confirm old report card version is `Superseded`.
    - **New Version**: Confirm new `ReportCardVersion` record exists with status `current` and version incremented.
    - **Portal**: Student/Guardian portal now shows the corrected (new) report card.
    - **Audit**: Verify `ResultAuditEvent` has new entry for `correct` action with prior and new state snapshot.

## Verification Commands (Examples)
*Note: These commands depend on the project's CLI or administrative tools.*

```bash
# Calculate results for a batch
./bin/erp results calculate --batch-id <BATCH_UUID>

# Publish a result batch
./bin/erp results publish --batch-id <BATCH_UUID>

# Audit query to verify publication
./bin/erp audit query --action publish --batch-id <BATCH_UUID>
```

---
*For more details, see `data-model.md` for entity structures and `contracts/` for API schema details.*