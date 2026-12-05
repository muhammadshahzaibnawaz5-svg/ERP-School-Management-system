# Data Model: Teacher Workspace

**Generated**: 2026-12-05  
**Source**: specs/011-teacher-workspace-TCH01-TCH08/spec.md

## Core Entities (read-models only; no owned tables)

### Teacher Identity Link
- **Fields**: `teacherId` (UUID, immutable), `userId` (FK → identity.users), `linked` (boolean), `contextId` (UUID → active academic session), `linkStatus` (`linked`/`not_linked`/`ambiguous`), `lastResolvedAt` (timestamp)
- **Relationships**: 
  - 1:1 with authenticated session
  - 1:N with class assignments (via AcademicsRead)
  - Inverse: identity boundary owns the link; workspace consumes read-only
- **Constraints**: exactly one active link per session; `not_linked`/`ambiguous` denies whole workspace
- **Source**: consumed from existing identity boundary; workspace adds no columns or migrations

### Class Assignment (read-only view)
- **Fields**: `classOfferingId` (UUID), `className` (string), `subject` (string), `gradeLevel` (string), `term` (string), `sessionId` (UUID → active session), `academicYear` (string)
- **Relationships**:
  - N:1 with active academic session
  - 1:N with class attendance records (submitted by teacher → ACD-05)
  - 1:N with exam/test mark entries (submitted by teacher → ACD-06, ACD-08, ACD-10)
- **Constraints**: sourced from Academics ACD-03 only; workspace never materializes or stores class assignments
- **Source**: read-only via AcademicsRead.getTeacherClassAssignment; workspace adds no owned data

### Teacher Personal Profile (read-only view)
- **Fields**: `teacherId`, `salaryDetails` (object: base, gross, deductions, net — PKR format), `leaveBalance` (object: accrued, used, remaining), `leaveHistory` (array: ` { leaveId, startDate, endDate, type, status, approvedAt }`), `arrivalDepatureLogs` (array: ` { logId, date, arrivalTime, departureTime, status }`, limited to current-day entries only)
- **Relationships**:
  - 1:1 with authenticated teacher session
  - 1:N with leave requests submitted by teacher (STF-03)
  - 1:N with own attendance markings (DEV-02, STF-03)
- **Constraints**: salary fields strictly isolated to signed-in teacher; no peer salary data; leave balances and history sourced from Staff & Salary STF-01, STF-02, STF-03 only
- **Source**: read-only via StaffSalaryRead.getTeacherPersonalProfile; workspace adds no owned tables

### Leave Request (submission; owned by STF-03)
- **Fields**: `leaveId` (UUID, STF-03 owned), `teacherId`, `startDate`, `endDate`, `leaveType` (enum: `sick`, `personal`, `vacation`, `other`), `reason` (text), `status` (enum: `pending`/`accepted`/`rejected`), `submittedAt`, `approvedAt` (nullable), `approvedBy` (nullable, FK → staff), `auditId` (FK → audit_event)
- **Relationships**:
  - 1:1 with submitting teacher (workspace only records submission; approval owned by Staff & Salary)
  - 1:N with audit events (one per status change)
- **Constraints**: workspace never modifies status; workspace only displays current status; submission routes to Staff & Salary adapter
- **Source**: workspace performs write delegation → Staff & Salary adapter; workspace owns no leave records

### Marks Entry (submission; owned by ACD-08)
- **Fields**: `markId` (UUID, ACD-08 owned), `teacherId`, `classOfferingId`, `subject`, `assessmentName`, `score` (numeric 0–max), `maxScore` (numeric > 0), `status` (enum: `draft`/`submitted`/`approved`/`rejected`), `submittedAt`, `approvedAt` (nullable), `publishedAt` (nullable), `auditId` (FK → audit_event)
- **Relationships**:
  - 1:N with `markRecordVersion` entries (versioned history per ACD-08)
  - 1:1 with class offering (assigned by Academics ACD-03)
- **Constraints**: workspace never approves or publishes; workspace only records submission; approval/publishing owned by ACD-08 workflow
- **Source**: workspace performs write delegation → Academics adapter; workspace owns no mark records

### Event Reminder (read-only view)
- **Fields**: `eventId` (UUID), `title`, `description`, `startDateTime`, `endDateTime`, `location` (nullable), `audience` (enum: `students`/`teachers`/`parents`/`all`), `lifecycleState` (enum: `published`/`postponed`/`cancelled`/`completed`), `reminderWindowDays` (integer, default 7)
- **Relationships**:
  - 1:N with school events (EVT-01, EVT-03 owned)
- **Constraints**: only events where teacher is in audience shown; seven-day window computed from server-derived context; no registration/cost/messaging surfaces
- **Source**: read-only via SchoolEventsRead.getTeacherEvents; workspace adds no owned event data

### Workspace Audit Event (append-only; owned by existing audit)
- **Fields**: `auditId` (UUID, PK), `actorType` (`teacher`/`system`), `actorId` (UUID), `action` (`workspace_read`, `attendance_mark`, `marks_submit`, `leave_submit`, `self_attendance_mark`, `home_view`), `timestamp`, `outcome` (`success`/`denied`/`unavailable`), `affectedEntity` (`teacherId`/`classOfferingId/eventId`/`leaveId/markId`), `beforeState` (JSON, nullable), `afterState` (JSON, nullable), `privacyMinimized` (boolean)
- **Relationships**: 1:1 with source audit_event table; no inverse
- **Constraints**: append-only; never altered or deleted; access to audit data itself restricted and audited
- **Source**: existing audit writer; workspace delegates all write operations through this boundary

## State Transition Summary

| Entity | Initial State | Terminal States | Transitions Owned By |
|---|---|---|---|
| Teacher Identity Link | `not_linked` | `linked` / `not_linked` / `ambiguous` | Identity boundary |
| Class Assignment | `no_active_session` | `active` / `no_active_session` / `unresolved` | Academics (ACD-03) |
| Leave Request | `pending` (submission) | `accepted` / `rejected` | Staff & Salary (STF-03) |
| Marks Entry | `draft` (teacher entry) | `approved` / `rejected` | Academics (ACD-08) |
| Self-Attendance | `pending` (mark) | `present` / `absent` | Staff & Salary (STF-03) |
| Event Reminder | `unavailable` / `not_granted` | `available` (within window) | School Events (EVT-01, EVT-03) |

## Validation Rules (closed JSON schemas per source adapter)

- **Teacher Identity**: exactly one active link; `userId` must resolve to teacher role via existing ROL-01/ROL-03 catalog
- **Class Assignment**: `contextId` and `teacherId` must match active session; returned classOfferingIds must subset of Academics ACD-03 assignments
- **Personal Profile**: `teacherId` must match authenticated session; salary fields encrypted at rest; PKR format validated
- **Leave Request**: `startDate` <= `endDate`; `leaveType` from allowed enum; `reason` non-empty when `leaveType` = `other`; status transition denied by workspace
- **Marks Entry**: `score` >= 0 and `score` <= `maxScore`; `classOfferingId` must be in teacher's assigned classes (ACD-03); blank or unflagged roster entries rejected at submission
- **Event Reminder**: `startDateTime` >= current server time (within seven-day window); `audience` must include `teachers` for teacher view; `lifecycleState` = `published` for availability
- **Audit Event**: `actorId` + `action` + `timestamp` mandatory; `beforeState`/`afterState` must not contain secrets or raw salary amounts

## Entity Diagram (text representation)

```
[Teacher Identity Link] --resolves--> [Authenticated Session]
     |                                       |
     |                                       v
     |                             [Class Assignment] --assigns--> [Attendance/Marks Submissions]
     |
     v
[Teacher Personal Profile] <--- Staff & Salary (salary, leave, attendance logs)
     |
     v
[Leave Request] -----------> [Staff & Salary: approval]
     |
     v
[Marks Entry] ------------> [Academics: approval/publish (ACD-08)]
     |
     v
[Event Reminder] ---------> [School Events: audience & lifecycle (EVT-01, EVT-03)]

All read models compose from source modules; workspace owns NO tables, NO migrations, NO denormalized copies.
```

## Key Principles (from data-model design)

- **Read-only composure**: every field traces to a source module; workspace adds zero stored data
- **Assignment boundary**: classOfferingId scoped to Academics ACD-03; enforced at API layer and via schema validation
- **Privacy isolation**: salary fields never cross teacher boundary; profile view returns own-record only
- **Write delegation**: all writes (attendance, marks, leave) route through source-adapter commands; workspace records only submission receipt and audit reference
- **Distinct states**: `available`/`empty`/`not_yet_available`/`unavailable` preserved per-section; never conflated or substituted
- **Audit attachment**: every delegated write includes auditId linking to existing append-only audit writer