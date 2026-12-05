# Research: Timetable Management (ACD-07)

## Decisions
- **Decision**: Conflict resolution policy is "Reject on conflict". 
- **Rationale**: Keeps implementation simple and aligned with the "no automatic scheduling" constraint while ensuring data integrity.
- **Alternatives considered**: Warn on conflict, auto-resolve. Rejected for complexity and potential for ambiguous schedules.

- **Decision**: Timetable scope is "Per Class/Section".
- **Rationale**: Aligns with common school timetable patterns, simplifies data modeling, and makes views/updates intuitive for users.
- **Alternatives considered**: Master school schedule, teacher-centric schedule. Rejected for higher complexity or misalignment with stakeholder needs.

- **Decision**: Timetable Status must be "Published" to be visible to non-editing roles.
- **Rationale**: Provides clear state management, prevents exposure of work-in-progress schedules, and defines clear "ready for use" signal.
- **Alternatives considered**: Immediately visible on save. Rejected for risk of showing incomplete data.

- **Decision**: Conflicts are restricted to class and teacher time overlaps only.
- **Rationale**: Keeps scope minimal per ACD-07. Avoids premature integration with payroll/staffing rules.
- **Alternatives considered**: Teacher daily hour limits, subject frequency constraints. Rejected as out-of-scope for the minimum feature.
