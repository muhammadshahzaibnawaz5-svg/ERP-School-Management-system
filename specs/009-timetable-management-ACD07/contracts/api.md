# Interface Contracts: Timetable Management

These contracts define the operations for managing timetables.

## Operations

### Create Timetable
- **Action**: `POST /timetables`
- **Payload**: `{ classId: UUID, title: String, effectiveDate: Date, slots: [ { subjectId, teacherId, timeSlot } ] }`
- **Authorization**: Admin, Timetable Coordinator
- **Response**: `201 Created` or `400 Bad Request` (with conflict details)

### View Timetable
- **Action**: `GET /timetables?classId=...` or `GET /timetables?teacherId=...`
- **Authorization**: All authenticated roles (restricted to Published status if non-editor)
- **Response**: `200 OK` (list of timetables)

### Update Timetable
- **Action**: `PUT /timetables/{id}`
- **Payload**: `{ title: String, effectiveDate: Date, slots: [ ... ] }`
- **Authorization**: Admin, Timetable Coordinator
- **Response**: `200 OK` or `400 Bad Request` (with conflict details)
