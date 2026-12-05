# Data Model: Timetable Management

## Entities

### Timetable
Represents the schedule for a specific Class/Section (e.g., Grade 10-A).

| Field | Type | Constraints | Description |
|---|---|---|---|
| id | UUID | Primary Key | Unique identifier |
| classId | UUID | Foreign Key | References Class/Section |
| title | String | Required | Descriptive title |
| effectiveDate | Date | Required | Start date of timetable |
| status | Enum | Required | Draft, Published |
| createdBy | UUID | Foreign Key | User ID |
| createdAt | Timestamp | Required | Creation time |

### TimetableSlot
A single assignment in a Class Timetable.

| Field | Type | Constraints | Description |
|---|---|---|---|
| id | UUID | Primary Key | Unique identifier |
| timetableId | UUID | Foreign Key | References Timetable |
| subjectId | UUID | Foreign Key | References Subject |
| teacherId | UUID | Foreign Key | References Teacher |
| timeSlot | String/ID | Required | Defined time slot identifier |

## Validation Rules
- `TimetableSlot` assignment must not overlap with another `TimetableSlot` for the same `classId` at the same `timeSlot`.
- `TimetableSlot` assignment must not overlap with another `TimetableSlot` for the same `teacherId` at the same `timeSlot`.
- Transitions to `Published` status require a complete and valid `Timetable` structure.
