# Quickstart Validation Guide: Timetable Management

This guide outlines end-to-end scenarios to validate the feature implementation.

## Scenario 1: Create a Valid Timetable
1. Log in as `Admin` or `Timetable Coordinator`.
2. Submit a request to create a timetable for `Class 10-A` with valid, non-overlapping slots.
3. **Expected Outcome**: Timetable created with `Draft` status.

## Scenario 2: Prevent Overlapping Slot Creation
1. Attempt to create a timetable with two slots for the same teacher or class at the same time period.
2. **Expected Outcome**: Operation rejected with a `400 Bad Request` and detailed error message indicating the conflict.

## Scenario 3: Update Timetable
1. Log in as `Timetable Coordinator`.
2. Update an existing `Draft` timetable's slots without conflicts.
3. **Expected Outcome**: Timetable updated successfully.

## Scenario 4: Publish and View Timetable
1. Log in as `Admin` and change status to `Published`.
2. Log in as a non-editing role (e.g., `Teacher` or `Student`).
3. View the timetable for `Class 10-A`.
4. **Expected Outcome**: Timetable visible.
