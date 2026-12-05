{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "Teacher Workspace Quickstart Guide",
  "description": "Validation scenarios and run instructions for Teacher Workspace feature (TCH-01 through TCH-08)",
  "prerequisites": [
    "Node.js 24 LTS and npm",
    "PostgreSQL 16 running and accessible",
    "Completed migration for Roles & Permissions (0001), Academics (0006), Exams & Marks (0008), and Staff & Salary",
    "Environment variables configured in .env (DATABASE_URL, JWT_SECRET)"
  ],
  "setupCommands": [
    "npm install",
    "npm run prisma:generate",
    "npm run test:setup"
  ],
  "validationScenarios": [
    {
      "id": "QS-01",
      "name": "Teacher Sign-In and Workspace Dashboard",
      "description": "Verify authenticated teacher accesses workspace with assigned classes and personal summary.",
      "steps": [
        "Sign in with valid teacher credentials (role = teacher).",
        "Request GET /workspace/home.",
        "Verify 200 OK with teacher identity, active session context, assigned classes, and fee/event summary."
      ],
      "expectedOutcome": "Teacher dashboard loads successfully; unassigned classes or non-teacher accounts denied with 403 Forbidden."
    },
    {
      "id": "QS-02",
      "name": "Class-Wise Attendance Marking (Current-Day Enforcement)",
      "description": "Verify teacher marks class attendance for assigned class and current day only.",
      "steps": [
        "Select assigned class offering (ACD-03).",
        "Submit attendance for current date (TCH-03, TCH-08).",
        "Attempt submission for a past date or future date."
      ],
      "expectedOutcome": "Current-day attendance submission succeeds and routes to Academics ACD-05. Past or future date submission denied at API layer with restriction message."
    },
    {
      "id": "QS-03",
      "name": "Exam and Test Marks Entry",
      "description": "Verify teacher enters marks for assigned subject/class and submits for academic approval.",
      "steps": [
        "Select assigned exam or test session (ACD-06, ACD-10).",
        "Enter student scores and status flags.",
        "Submit batch."
      ],
      "expectedOutcome": "Marks submission succeeds and routes to Academics ACD-08 approval workflow. Unassigned classes denied."
    },
    {
      "id": "QS-04",
      "name": "Personal Salary Privacy and Leave Submission",
      "description": "Verify teacher views own salary/leave details and submits leave request.",
      "steps": [
        "Request GET /workspace/profile.",
        "Verify signed-in teacher's salary/leave details displayed without peer data (TCH-02).",
        "Submit leave request (TCH-05)."
      ],
      "expectedOutcome": "Profile shows own records only; salary isolated. Leave submission routes to Staff & Salary STF-03 and status updates correctly."
    },
    {
      "id": "QS-05",
      "name": "Per-Section Failure Isolation and Unavailable States",
      "description": "Verify workspace handles source module downtime gracefully.",
      "steps": [
        "Simulate failure of Staff & Salary read adapter.",
        "Request GET /workspace/home and open Academics attendance section."
      ],
      "expectedOutcome": "Attendance section shows distinct unavailable state with safe retry; successfully loaded sections (Academics classes, Events) remain usable."
    }
  ],
  "testExecutionCommand": "npm run test:specs -- 011-teacher-workspace-TCH01-TCH08"
}