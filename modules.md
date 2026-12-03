# Data Click Education — Module Specifications

**Product:** School Management System for Private Schools in Pakistan  
**Source:** `School-ERP-Requirements-Short.md`  
**Purpose:** Present every project module in a simple and consistent structure for discussion with senior developers and future customers.

Each module contains only its objective, users, preconditions, main workflow, and included features.

**Module ownership rule:** Every requirement is defined under the module that owns the behavior. Other modules may link to or display authorized information from that module, but they do not duplicate or own its functionality.

---

## 1. Dashboard

### 1.1 Objective

Provide each authorized user with a concise, role-based summary of current school activity, important totals, trends, alerts, and work requiring attention.

### 1.2 Users

* School Owner / Principal
* School Admin
* Admission Officer
* Accountant
* Teacher
* HR Manager

### 1.3 Preconditions

* The school profile is configured.
* The user is authenticated and has an assigned role.
* An academic session is selected.
* Dashboard data is restricted by academic session and user role.
* Required source modules contain data.

### 1.4 Main Workflow

```text
User signs in
    ↓
System resolves the user role and academic session
    ↓
System loads authorized KPI cards, charts and alerts
    ↓
User selects a KPI, chart or pending action
    ↓
System opens the related filtered module view
```

### 1.5 Module Features

#### A. Key School Statistics

* **FR-6 (M):** Display total active students.
* **FR-6 (M):** Display today's student attendance.
* **FR-6 (M):** Display today's fee collection.
* **FR-6 (M):** Display total pending fees.
* **FR-6 (M):** Display today's expenses.

#### B. Trends and Summaries

* **FR-7 (M):** Display monthly fee-collection trends.
* **FR-7 (M):** Display money-in versus money-out trends.
* **M:** Provide admission, attendance, fee, and academic-result summaries.

#### C. Pending Work and Navigation

* **M:** Display pending work such as admission applications awaiting review, unpublished results, overdue fees, and pending payroll approval where authorized.
* **M:** Allow users to open the source records behind a KPI.

#### D. Filters and Exports

* **M:** Allow authorized filtering by academic session.
* **M:** Export permitted dashboard information and log sensitive exports.

---

## 2. New Admission

### 2.1 Objective

Process walk-in admission applications entered by authorized school staff and convert accepted applicants into complete, unique student records with class placement and guardian information, then hand off fee setup and document generation to their responsible modules.

### 2.2 Users

* Admission Officer
* School Admin / Registrar
* Principal, for approval or reporting

### 2.3 Preconditions

* The school, academic session, classes, and sections are configured.
* Admission-number rules are configured.
* Required admission fields and document lists are configured.
* Fee plans exist if automatic fee assignment is enabled.
* The user has permission to create an admission.
* The parent or guardian and student visit the school and provide the required personal details and documents.

### 2.4 Main Workflow

```text
Parent or guardian and student visit the school
    ↓
Admission officer creates or opens the internal admission form
    ↓
Admission officer enters and verifies applicant, guardian and academic information
    ↓
Review documents, test and interview if applicable
    ↓
Accept application
    ↓
Validate duplicates and required fields
    ↓
Generate admission number and student record
    ↓
Assign class, section, guardians and fee plan
    ↓
Open the responsible Documents or Fees module when required
```

### 2.5 Module Features

#### A. Application Setup and Review

* **M:** Configure the internal, staff-operated admission form and required documents.
* **FR-52 (M):** Configure compulsory fields for staff-entered walk-in admissions.
* **M:** Allow only authorized school staff to create or submit an admission application; do not provide parent self-service or a public application link.
* **M:** Review, accept, reject with reason, or waitlist applications.
* **S:** Support admission tests, interviews, and merit lists.

#### B. Validation and Registration

* **FR-11 (M):** Validate all fields when Register Student is selected.
* **FR-11 (M):** Save the admission and show a clear success message.
* **FR-13 (M):** Warn the admission officer before cancelling a form containing unsaved information.
* **FR-14 (M):** Warn about duplicate B-Form/CNIC or matching name, date of birth, and mobile.
* **M:** Convert an accepted applicant without creating a duplicate student.

#### C. Post-Admission Actions

* **FR-12 (M):** After saving, allow the user to request an admission slip from Documents, open Fee Collection, or add another student.

#### D. Admission Audit

* **FR-16 (M):** Record the user and time of admission.

#### E. Administrative Data Import

* **FR-18 (M):** Allow authorized staff to import legacy or migration student data from Excel using a template, preview, and invalid-row list; do not treat import as a public admission channel.

---

## 3. Students

### 3.1 Objective

Maintain the authoritative student master record and lifecycle, including identity, guardians, enrollment placement, status changes, transfers, promotions, graduation, and archival.

### 3.2 Users

* Principal / School Owner
* School Admin
* Registrar / Student Records Officer
* Admission Officer
* Teacher, limited to assigned students

### 3.3 Preconditions

* The student has been admitted or imported.
* School, academic session, class, and section exist.
* User permissions and field-level access are configured.

### 3.4 Main Workflow

```text
Search or open student
    ↓
View identity, enrollment, guardians, status and lifecycle history
    ↓
Perform authorized update or lifecycle action
    ↓
Validate permissions and business rules
    ↓
Save new state while preserving history
    ↓
Generate profile, list or lifecycle report
```

### 3.5 Module Features

#### A. Student Search and Lists

* **FR-19 (M):** Search by student name, admission number, or mobile number.
* **FR-19 (M):** Filter by class, section, and status with pagination.
* **FR-20 (M):** Export student lists to Excel and PDF.

#### B. Student Profile and Relationships

* **FR-21 (M):** Show the student's personal, guardian, enrollment, and status details on the student profile.
* **FR-21 (M):** Preserve history of student-profile changes.
* **M:** Maintain one unique admission number per school.
* **M:** Maintain verified guardian links.
* **S:** Group siblings and link a guardian to multiple children.

#### C. Student Status and Archive

* **FR-22 (M):** Provide a read-only archive for passed-out and left students.
* **M:** Support applicant, admitted, active, transferred, withdrawn, suspended, graduated, and alumni statuses.

#### D. Promotion and Academic History

* **FR-23 (M):** Promote selected students to the next class and session.
* **FR-23 (M):** Never overwrite previous class-placement history.

#### E. Reports and Bulk Data

* **FR-24 (M):** Report new admissions, students who left, and totals by class.
* **M:** Support authorized bulk import and export.

---

## 4. Fees

### 4.1 Objective

Configure school fee plans, generate student bills and challans, collect full or partial payments, manage approved discounts and adjustments, issue receipts, track outstanding balances, and produce auditable collection reports.

### 4.2 Users

* Accountant / Cashier
* Finance Admin
* Finance Approver
* Principal / School Owner
* School Admin, if permitted
* Parent / Guardian
* Platform Support, time-limited and audited only

### 4.3 Preconditions

* School, academic session, classes, and students exist.
* Fee types and number sequences are configured.
* User financial permissions and approval limits are configured.
* Payment providers are configured only where verified.

### 4.4 Main Workflow

```text
Configure fee types and plans
    ↓
Assign plan to class or student
    ↓
Generate bill/challan
    ↓
Search student and view dues
    ↓
Record full or partial payment
    ↓
Apply authorized discount/fine/waiver
    ↓
Post payment and generate receipt
    ↓
Update balance, reports and parent view
```

### 4.5 Module Features

#### A. Fee Configuration

* **FR-25 (M):** Configure tuition, admission, exam, transport, and other fee types.
* **FR-25 (M):** Configure amount per class, billing frequency, due date, and effective date.
* **FR-15 (M):** Create the student fee record from the class fee plan after admission.
* **FR-15 (D):** Add the yearly transport fee when applicable, subject to Version 1 scope confirmation.
* **FR-33 (M):** Display amounts in Pakistani Rupees.

#### B. Billing and Challans

* **M:** Generate configurable, sequential challan numbers.
* **M:** Provide family billing view while retaining per-student balances.
* **M:** Preserve unpaid balances against their original bills and periods when a student is promoted.
* **M:** Provide an authorized read-only fee summary when requested by the Student profile or Parent portal.

#### C. Fee Collection and Payment Methods

* **FR-26 (M):** Display student dues and accept full or partial payment.
* **FR-27 (M):** Support cash, bank transfer, cheque, and manually verified payments.
* **FR-27 (D):** Keep JazzCash and Easypaisa adapter-ready until provider access and settlement terms are confirmed.
* **FR-28 (M):** Provide one-screen Quick Fee Collect by admission number or name.
* **M:** Prevent duplicate payment posting.

#### D. Discounts, Adjustments and Reversals

* **FR-26 (M):** Support discounts and late fines.
* **M:** Support scholarships, concessions, waivers, and installments with approval.
* **FR-31 (M):** Record actor, date, amount, and reason for every cancelled or reversed receipt.
* **M:** Track due aging, refunds, reversals, and payment history.

#### E. Receipts, Reminders and Reports

* **FR-29 (M):** Generate a unique, printable, downloadable, and message-shareable receipt.
* **FR-30 (M):** Send fee reminders to selected students or classes with delivery status.
* **FR-32 (M):** Provide daily collection, defaulter, and class-wise dues reports.

#### F. Financial Period Control

* **M:** Lock financial periods.

---

## 5. Academics

### 5.1 Objective

Configure the academic structure, teaching assignments, timetable, calendar, attendance, examinations, marks, grading, results, test sessions, and promotion-related academic information.

### 5.2 Users

* Principal
* School Admin
* Academic Coordinator
* Examination Officer
* Teacher
* Parent / Guardian
* Student, later

### 5.3 Preconditions

* School and academic sessions exist.
* Classes, sections, subjects, rooms, teachers, and working days are configured.
* Students have active enrollment records.
* Teachers have authorized class and subject assignments.

### 5.4 Main Workflow

```text
Configure academic year, terms, classes, sections and subjects
    ↓
Assign teachers and build timetable
    ↓
Publish calendar and timetable
    ↓
Teachers mark attendance and deliver instruction
    ↓
Configure exams and schedules
    ↓
Teachers enter marks
    ↓
Review, approve and publish results
    ↓
Use approved results for promotion decisions
```

### 5.5 Module Features

#### A. Academic Structure and Planning

* **FR-50 (M):** Manage sessions, classes, sections, subjects, terms, calendars, and student reference lists such as category and religion.
* **FR-34 (M):** Configure subjects and class-subject mappings.
* **FR-34 (M):** Assign teachers to classes and subjects.
* **FR-34 (M):** Build weekly timetables with teacher, room, and class clash warnings.
* **FR-34 (M):** Maintain academic calendar, working days, holidays, and events.
* **FR-34 (S):** Maintain curriculum, syllabus, and learning goals.

#### B. Student Attendance

* **FR-35 (M):** Mark attendance by class/section and date using approved statuses.
* **FR-35 (M):** Restrict attendance marking to assigned staff.
* **FR-35 (M):** Require reasons and retain history for attendance corrections.
* **FR-35 (S):** Support period-wise attendance.
* **FR-35 (S):** Send absence and low-attendance alerts.
* **FR-36 (M):** Report attendance by student, class, and month with percentages based on working days.

#### C. Examination Setup and Scheduling

* **FR-37 (M):** Configure exam terms, assessment types, subjects, maximum marks, grading, pass rules, weighting, and rounding.
* **FR-38 (M):** Create exam schedules with class, subject, date, time, clash warnings, and printable date sheet.

#### D. Marks Entry and Approval

* **FR-39 (M):** Enter marks by class, subject, and exam; validate maximum marks and absence.
* **FR-39 (M):** Restrict marks entry to assigned teachers.
* **FR-39 (D):** Lock marks after approval, not after draft save.

#### E. Results and Report Cards

* **FR-40 (M):** Calculate total marks, percentage, grade, and position and generate report cards.
* **FR-40 (M):** Support Draft, Review, Approved, and Published result states.
* **FR-40 (M):** Preserve result versions and audited corrections.
* **FR-40 (S):** Support recheck and supplementary examinations.

#### F. Test Sessions

* **M:** Create and publish test sessions with class, section, subject, date, time, and syllabus.
* **S:** Manage optional test-related items and cost summaries.

#### G. Academic Summary Integration

* **M:** Provide authorized read-only attendance and marks summaries when requested by the Student profile or Parent portal.

---

## 6. Finance — Money Tracking

### 6.1 Objective

Provide practical Version 1 tracking of school income, expenses, refunds, salary postings, and money-in versus money-out without claiming to be a complete accounting system.

### 6.2 Users

* Principal / School Owner
* Accountant
* Finance Approver
* School Admin, limited by permission
* Auditor, read-only and time-limited

### 6.3 Preconditions

* School, academic session, users, and expense types exist.
* Financial permissions and approval limits are configured.
* Fee and payroll modules can provide posted transactions.

### 6.4 Main Workflow

```text
Record fee income, expense, refund or salary posting
    ↓
Validate date, amount, payment method and permission
    ↓
Approve if required
    ↓
Post transaction with audit history
    ↓
Update daily/monthly/session summaries
    ↓
Export authorized reports
```

### 6.5 Module Features

#### A. Expense Recording

* **FR-41 (M):** Record expenses with date, type, amount, payment method, and note.

#### B. Money Tracking and Reports

* **FR-42 (M):** Show money in versus money out by day, month, and academic session.
* **FR-42 (M):** Do not calculate formal profit or loss in Version 1.
* **FR-43 (M):** Export money reports to Excel and PDF.
* **M:** Store currency with each money document.

#### C. Financial Transaction Records

* **M:** Receive audited financial postings from Fees and Staff and Salary for consolidated money reporting; the source modules retain ownership of their transactions.

#### D. Approvals and Transaction Controls

* **M:** Support configured approval limits and two-person checks where required.
* **M:** Prevent editing or deleting posted transactions; use reversals.

#### E. Future Accounting Features

* **L:** Add chart of accounts, journal entries, trial balance, balance sheet, cash flow, bank reconciliation, budgets, cost centers, and detailed financial reports later.

---

## 7. Staff and Salary

### 7.1 Objective

Maintain staff employment records, departments, contracts, attendance, leave, salary configuration, monthly payroll, approvals, postings, and secure payslips.

### 7.2 Users

* HR Manager
* Principal / School Owner
* Payroll Approver
* Accountant, for approved payroll posting
* Employee / Teacher, own information only
* Auditor, read-only where approved

### 7.3 Preconditions

* School departments, job titles, and pay periods are configured.
* HR and payroll permissions are configured.
* Staff identity and employment records exist.
* Attendance and approved leave data are available for payroll calculation.

### 7.4 Main Workflow

```text
Create staff profile and employment terms
    ↓
Record attendance and process leave
    ↓
Configure salary, allowances and deductions
    ↓
Generate monthly payroll
    ↓
Review and approve payroll
    ↓
Post approved payroll to finance
    ↓
Generate secure payslips
```

### 7.5 Module Features

#### A. Staff Records and History

* **FR-44 (M):** Record staff name, CNIC, phone, job title, joining date, salary, bank/mobile-wallet details, department, contract, and employment status.
* **M:** Preserve employment and payroll history.

#### B. Salary Configuration and Calculation

* **FR-45 (M):** Configure basic pay, allowances, deductions, and advances.
* **FR-45 (M):** Calculate monthly salary from approved attendance and salary data.
* **S:** Support staff loans/advances, overtime, bonuses, and configurable tax rules.

#### C. Attendance and Leave

* **FR-45 (M):** Support leave requests and approvals.
* **M:** Record daily attendance for teachers and other staff using Present, Absent, Late, Half-day, and Leave statuses.

#### D. Payroll, Payslips and Access

* **FR-46 (M):** Generate monthly salary list and PDF payslips.
* **FR-46 (M):** Require payroll review and approval before posting.
* **FR-46 (M):** Restrict salary information to authorized roles.

---

## 8. Notices and Portals

### 8.1 Objective

Provide role-specific portal access and a shared communication service for announcements, reminders, PTM messages, delivery tracking, retries, and notification preferences. Business records remain owned by their source modules.

### 8.2 Users

* School Admin
* Teacher
* Parent / Guardian
* Student, later
* HR Manager and Staff
* Authorized Communication Operator

### 8.3 Preconditions

* Users, roles, classes, and guardian links exist.
* Recipient contact information is available and permitted for use.
* Provider configuration is verified for external channels.
* Templates and communication permissions are configured.

### 8.4 Main Workflow

```text
Authorized user creates or selects message template
    ↓
Select audience: whole school, class, staff or individuals
    ↓
Select dashboard/email/SMS/WhatsApp channel and schedule
    ↓
System validates recipients and consent/policy
    ↓
Message is queued and sent
    ↓
Delivery status and failures are recorded
    ↓
Authorized user retries or reviews results
```

### 8.5 Module Features

#### A. Notices and PTM Messages

* **FR-47 (M):** Create and send notices to all parents, one class, selected individuals, or staff.
* **FR-47 (M):** Use message templates.
* **FR-47 (M):** Schedule PTM messages with date, time, location, class, teacher, and delivery status.

#### B. Message Delivery and Preferences

* **FR-48 (M):** Send through configured WhatsApp or SMS providers and show notices on dashboards.
* **FR-48 (M):** Track delivery status and retry failed messages.
* **M:** Allow notification preferences where school policy permits.
* **M:** Support email/SMS provider adapters.
* **D:** Enable WhatsApp Business only after provider approval, opt-in, templates, and cost confirmation.

#### C. User Portals

* **M:** Provide separate admin, teacher, and parent portals.
* **L/S:** Provide student portal later according to release decision.
* **M:** Parent portal displays only verified children.
* **M:** Teacher portal displays assigned classes and provides authorized access to attendance and marks in Academics, announcements in Notices, and leave in Staff and Salary; those modules retain ownership.

---

## 9. Settings

### 9.1 Objective

Provide controlled configuration of school identity, shared numbering, localization, users, permissions, activity logs, backups, and general system settings for one school branch.

### 9.2 Users

* School Owner / Principal
* System Administrator
* School Admin
* Authorized IT/Operations Staff
* Auditor, read-only logs where approved

### 9.3 Preconditions

* The school profile has been created.
* The user has the relevant administrative permission.
* Backup storage and basic system settings are available.

### 9.4 Main Workflow

```text
School administrator opens Settings
    ↓
School administrator configures school identity and localization
    ↓
Admin configures shared numbering and general system settings
    ↓
Admin creates users, roles and permissions
    ↓
System records configuration changes
    ↓
Authorized staff manage backup and restore operations
```

### 9.5 Module Features

#### A. School Profile and General Configuration

* **FR-49 (M):** Configure school name, logo, address, phone, website, social links, school type, language, time zone, currency, and branding.
* **FR-51 (M):** Configure admission, form, challan, and receipt numbering styles.
* **FR-53 (M):** Configure theme color and English/Urdu language.

#### B. Users, Permissions and Audit Logs

* **FR-54 (M):** Create users and assign permissions.
* **FR-55 (M):** Maintain activity logs for login, edits, fee cancellation, and other sensitive actions.

#### C. Backup and Restore

* **FR-56 (M):** Create backups and restore them through controlled procedures.

---

## 10. School Events

### 10.1 Objective

Plan, publish, update, cancel, communicate, and report school activities such as trips, sports days, ceremonies, competitions, and parent meetings.

### 10.2 Users

* Principal
* School Admin
* Event Coordinator
* Teacher
* Accountant, for event money where permitted
* Parent / Guardian
* Student, later

### 10.3 Preconditions

* School, classes, users, and academic calendar exist.
* Event permissions and optional cost-approval rules are configured.
* Messaging channels are available if reminders are required.

### 10.4 Main Workflow

```text
Create event draft
    ↓
Enter type, description, date/time, location and audience
    ↓
Add costs and parent contribution if applicable
    ↓
Review and publish event
    ↓
Notify target audience
    ↓
Update, complete or cancel event with history
```

### 10.5 Module Features

#### A. Event Setup and Audience

* **M:** Create events such as trips, sports days, ceremonies, PTMs, and competitions.
* **M:** Record event name, type, description, date, time, location, audience, and status.
* **M:** Target the whole school, class, section, or selected group.

#### B. Event Costs and Parent Contributions

* **M:** Record event costs and amounts payable by parents where applicable.

#### C. Event Lifecycle and History

* **M:** Publish, update, cancel, and complete events.
* **M:** Preserve event status and change history.

#### D. Portal Display and Reminders

* **M:** Show upcoming and past events in authorized portals.
* **S:** Send reminders through the shared messaging service.

---

## 11. Documents, Files, Imports and Exports

### 11.1 Objective

Generate branded school documents, protect private files, support controlled imports and exports, process large batches in the background, and provide traceable access to sensitive information.

### 11.2 Users

* Principal and School Admin
* School Admin
* Admission Officer
* Accountant
* Teacher / Examination Officer
* HR Manager
* Parent / Student, own authorized documents
* Auditor, approved read-only documents

### 11.3 Preconditions

* Source records and document templates exist.
* User has permission to generate, upload, download, import, or export.
* Private file storage and background jobs are operational.
* School branding and print settings are configured.

### 11.4 Main Workflow

```text
User selects document, file, import or export action
    ↓
System checks user role and record permission
    ↓
Validate template/file/import data
    ↓
Process immediately or queue background job
    ↓
Store private result with audit metadata
    ↓
Provide authorized preview/download or error report
```

### 11.5 Module Features

#### A. Document Generation and Branding

* **M:** Provide the shared rendering and template service used by Admissions, Fees, Academics, and Staff and Salary for their owned documents.
* **FR-17 (M):** Generate the admission form, student ID card, and profile sheet with school branding when requested by New Admission.
* **M:** Apply school branding and predictable print page breaks.
* **S:** Add QR-based document verification.

#### B. Private File Storage and Security

* **M:** Store private files with server-side permission checks.
* **M:** Generate random storage names and short-lived download links.
* **M:** Keep private files outside public CDN locations.
* **M:** Validate extension, MIME type, size, and content signature; scan where possible.

#### C. Imports and Exports

* **M:** Provide CSV/Excel import templates, preview, and invalid-row list.
* **M:** Provide authorized CSV, Excel, and PDF exports.
* **M:** Log sensitive exports.

#### D. Background Processing and Retention

* **M:** Generate large document batches and exports using background jobs.
* **M:** Define retention, export, and deletion rules for each file type.

---

## 12. Device-Based Attendance — Later

### 12.1 Objective

Integrate approved biometric, RFID, and QR devices with student/staff attendance while handling device identity, mapping, offline events, retries, duplicate scans, conflicts, and vendor limitations safely.

### 12.2 Users

* Platform Integration Admin
* School IT / System Admin
* School Admin
* Attendance Officer
* Teacher, review only where permitted
* Student and Staff, as device users

### 12.3 Preconditions

* Manual attendance is operational.
* A named vendor/device is selected and technically validated.
* Device credentials and installation location are configured.
* Student/staff-to-device mapping exists.
* Integration security and offline behavior are approved.

### 12.4 Main Workflow

```text
Register approved device and credentials
    ↓
Map device to the school location and users
    ↓
Device records biometric/RFID/QR event
    ↓
Device or adapter sends event with unique reference
    ↓
System authenticates, validates and deduplicates event
    ↓
Attendance is created or conflict is queued for review
    ↓
Sync and device status are monitored
```

### 12.5 Module Features

#### A. Attendance Capture Methods

* **L:** Connect approved fingerprint/biometric devices.
* **L:** Connect approved RFID-card devices.
* **L:** Record attendance through QR scanning.

#### B. Device Security and User Mapping

* **L:** Authenticate devices using protected credentials such as an API key or signed request.
* **L:** Map device identities to student/staff records.

#### C. Offline Synchronization and Conflict Handling

* **L:** Support offline event collection and later synchronization.
* **L:** Prevent duplicate event processing.
* **L:** Detect and route conflicting attendance records for review.

#### D. Device Monitoring and Compatibility

* **L:** Show device health, last synchronization, failures, and unmapped events.
* **L:** Test and certify named vendors before claiming compatibility.

