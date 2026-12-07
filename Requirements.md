# School ERP System — Requirements

> Requirements are listed as provided, with owner-approved amendments noted inline. Only structure and reference IDs have been added for clarity and traceability.

---

## Module Overview

| # | Module | ID Prefix |
|---|--------|-----------|
| 1 | [Dashboard](#1-dashboard) | DSH |
| 2 | [New Admission](#2-new-admission) | ADM |
| 3 | [Teachers](#3-teachers) | TCH |
| 4 | [Fees](#4-fees) | FEE |
| 5 | [Academics](#5-academics) | ACD |
| 6 | [Student](#6-student) | STU |
| 7 | [Finance](#7-finance) | FIN |
| 8 | [Staff & Salary](#8-staff--salary) | STF |
| 9 | [Notice & Messages](#9-notice--messages) | MSG |
| 10 | [School Events](#10-school-events) | EVT |
| 11 | [Settings](#11-settings) | SET |
| 12 | [Roles & Permissions](#12-roles--permissions) | ROL |
| 13 | [Device Based Attendance](#13-device-based-attendance) | DEV |

---

## 1. Dashboard

| ID | Requirement |
|----|-------------|
| DSH-01 | Display data and dashbord based on roles & Responsibilities |
| DSH-02 | Pending work Alerts & Notifications |

---

## 2. New Admission

| ID | Requirement |
|----|-------------|
| ADM-01 | Applications submission |
| ADM-02 | Admission Test (Optional) |
| ADM-03 | Interviews if applicable (Optional) |
| ADM-04 | Print Application |
| ADM-05 | Record user & time of application |
| ADM-06 | Class & department selection (e.g. Science, Arts) on the admission form, with the class fee shown and printed on the application |

> ADM-06 was added on 2026-12-03 as an owner-approved amendment. ADM-01 to ADM-05 are unchanged.

---

## 3. Teachers

| ID | Requirement |
|----|-------------|
| TCH-01 | Class Performance |
| TCH-02 | Show its own info like Salary, leaves, Arrival & departure Time |
| TCH-03 | Mark attendance classwise |
| TCH-04 | Mark results / exams / test sessions |
| TCH-05 | Submit leaves |
| TCH-06 | View all academic updates |
| TCH-07 | Events Information |
| TCH-08 | Teacher Mark its own attendance |

---

## 4. Fees

| ID | Requirement |
|----|-------------|
| FEE-01 | Fee configuration |
| FEE-02 | Fees per class |
| FEE-03 | Fee records |
| FEE-04 | Billing & Challans |
| FEE-05 | Student Fee dues |
| FEE-06 | Discounts, Adjustments like Scolarships |
| FEE-07 | Fee full history |
| FEE-08 | Payable receipts |
| FEE-09 | Reminders about which student fees are remaining and going ou of pay date |

---

## 5. Academics

| ID | Requirement |
|----|-------------|
| ACD-01 | Structure & Planning |
| ACD-02 | Sessions, classes, academic calendars |
| ACD-03 | Assign teacher to classes |
| ACD-04 | Working days, holidays |
| ACD-05 | Student attendance view and approve and calculate percentage and send low attendence alerts to students |
| ACD-06 | Examination Setup & Scheduling |
| ACD-07 | Timetable managing |
| ACD-08 | Marks approval |
| ACD-09 | Results & Report cards |
| ACD-10 | Test Sessions |

---

## 6. Student

| ID | Requirement |
|----|-------------|
| STU-01 | Login |
| STU-02 | View attendance, marks, results |
| STU-03 | Fee reminders |
| STU-04 | Events reminders |

---

## 7. Finance

| ID | Requirement |
|----|-------------|
| FIN-01 | Money recording |
| FIN-02 | Export finance reports in \| PDF \| Excel |
| FIN-03 | Track Fees of students and staff |
| FIN-04 | All expenses like AC, Rent, etc |

---

## 8. Staff & Salary

| ID | Requirement |
|----|-------------|
| STF-01 | Staff records & history |
| STF-02 | Salary Configuration & Calculation |
| STF-03 | Attendance & leave accept or reject |
| STF-04 | Salary lists & Payslips via PDF and send via emails |

---

## 9. Notice & Messages

| ID | Requirement |
|----|-------------|
| MSG-01 | Notices & PTM messages / message templates |
| MSG-02 | Message delivery via whatsapp, email or SMS |

> **Owner-approved amendments (2026-12-07):** MSG-01 includes an authenticated in-system notice board scoped to each reader's authorized audience and permits immediate or scheduled notices and PTM messages evaluated in the school's configured time zone. MSG-02 delivery outcomes include provider-acceptance status, bounded retries, per-recipient/channel results, and delivery history.

---

## 10. School Events

| ID | Requirement |
|----|-------------|
| EVT-01 | Event setup & audience |
| EVT-02 | Every event costs (optional) not for all |
| EVT-03 | Event lifecycle like published, cancel, postponed, or completed |

---

## 11. Settings

| ID | Requirement |
|----|-------------|
| SET-01 | Backups & restore |
| SET-02 | School Profile |
| SET-03 | language |

---

## 12. Roles & Permissions

| ID | Requirement |
|----|-------------|
| ROL-01 | Create roles |
| ROL-02 | Assign Permissions |
| ROL-03 | Create users |

---

## 13. Device Based Attendance

| ID | Requirement |
|----|-------------|
| DEV-01 | Connect machine to System |
| DEV-02 | Student & Teacher both mark attendance |
