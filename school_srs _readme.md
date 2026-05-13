# 🏫 Integrated School Management System (ISMS)
### Future Vision International School (FVIS)

> A comprehensive, web-based school management platform designed to digitize and unify all academic, administrative, and financial operations for K–12 institutions.

---

## 📋 Table of Contents

- [Project Overview](#project-overview)
- [Problem Statement](#problem-statement)
- [System Modules](#system-modules)
- [Stakeholders](#stakeholders)
- [Functional Requirements](#functional-requirements)
- [Non-Functional Requirements](#non-functional-requirements)
- [System Architecture](#system-architecture)
- [Use Cases](#use-cases)
- [Assumptions & Constraints](#assumptions--constraints)
- [Risk Register](#risk-register)
- [Scope](#scope)
- [Team & Contributions](#team--contributions)

---

## 📌 Project Overview

The **Integrated School Management System (ISMS)** is a requirements engineering and business analysis project developed for **Future Vision International School (FVIS)** — a privately owned K–12 institution in Egypt experiencing rapid growth in student enrolment, academic programs, and staff headcount.

This repository contains all requirements artifacts produced as part of a Software Requirements course project, including:

- Business analysis & problem understanding (As-Is → To-Be)
- Stakeholder identification & analysis
- Functional & non-functional requirements
- UML Use Case and Class Diagrams
- UML Behavioral models (Sequence Diagrams)
- Assumptions, constraints & risk register
- System scope definition

---

## ❗ Problem Statement

FVIS currently operates on **manual and semi-automated processes** — paper records, disconnected spreadsheets, and standalone applications with no data integration. Key pain points include:

| ID | Problem | Impact |
|----|---------|--------|
| BP-01 | Data Fragmentation | No single source of truth across departments |
| BP-02 | Error-Prone Manual Processes | Transcription errors at every stage |
| BP-03 | Communication Gaps | No structured school-to-parent channel |
| BP-04 | Limited Managerial Visibility | Reports delivered with 1–2 week lag |
| BP-05 | Scalability Limitations | Manual processes cannot scale beyond ~500 students |
| BP-06 | Compliance & Audit Risk | No immutable digital records |
| BP-07 | Low Parent Satisfaction | No self-service access to academic or fee data |

---

## 🧩 System Modules

The ISMS is composed of **8 core modules**:

| Module | Description |
|--------|-------------|
| **Student Information Management** | Registration, enrollment, profiles, document storage, status lifecycle |
| **Teacher & Staff Management** | Staff profiles, subject assignments, attendance tracking, performance records |
| **Academic Management** | Timetabling, attendance recording, assessments, grade calculation, report cards |
| **Parent Engagement Portal** | Child progress viewing, SMS/email notifications, messaging, meeting booking |
| **Finance & Fee Management** | Fee structures, invoice generation, payments, receipts, outstanding balance tracking |
| **Reporting & Dashboards** | Live KPI dashboards, custom reports, PDF/Excel exports, trend analytics |
| **System Administration** | User accounts, role/permission configuration, audit logs, system settings |
| **Notification Engine** | Automated alerts for attendance, grades, fees, and events via SMS and email |

---

## 👥 Stakeholders

### Internal Stakeholders

| ID | Stakeholder | Power | Interest |
|----|-------------|-------|----------|
| SH-01 | School Board / Owners | High | High |
| SH-02 | School Principal | High | High |
| SH-03 | Vice-Principal / Academic Director | High | High |
| SH-04 | IT Administrator | Low | High |
| SH-05 | Finance Administrator | Low | High |
| SH-06 | HR Administrator | Low | High |
| SH-07 | Class Teachers | Low | High |
| SH-08 | Students | Low | Low |

### External Stakeholders

| ID | Stakeholder | Power | Interest |
|----|-------------|-------|----------|
| SH-09 | Parents / Guardians | Low | High |
| SH-10 | Ministry of Education (Egypt) | High | Low |
| SH-11 | Software Development Vendor | High | High |
| SH-12 | Third-party Payment Gateway | Low | Low |

---

## ✅ Functional Requirements

Requirements are organized by module. Each requirement is uniquely identified, prioritized, and traceable.

### Sample Requirements by Module

#### Student Information Management (`FR-SIM`)
- `FR-SIM-01` — Register new students with full personal details *(High)*
- `FR-SIM-02` — Auto-generate unique Student ID on registration *(High)*
- `FR-SIM-07` — Manage student status: Active, Suspended, Transferred, Graduated, Withdrawn *(High)*

#### Academic Management (`FR-AM`)
- `FR-AM-04` — Record daily attendance per class session (Present / Absent / Late / Excused) *(High)*
- `FR-AM-05` — Auto-notify parents when a student is marked absent *(High)*
- `FR-AM-09` — Auto-calculate weighted grades based on configured grading schemes *(High)*
- `FR-AM-10` — Generate and publish digital report cards per term *(High)*

#### Finance & Fee Management (`FR-FM`)
- `FR-FM-02` — Auto-generate term fee invoices for all enrolled students *(High)*
- `FR-FM-05` — Track outstanding balances and overdue amounts per student *(High)*
- `FR-FM-07` — Send automated payment reminders 7 and 3 days before due date *(Medium)*

#### Parent Engagement (`FR-PE`)
- `FR-PE-01` — Parent portal: view child's profile, attendance, grades, and fee balance *(High)*
- `FR-PE-02` — Automated SMS/email notifications for absences, low grades, and fee deadlines *(High)*
- `FR-PE-06` — Support multi-child enrollment under a single parent account *(High)*

> Full requirements lists are documented in the project requirements document.

---

## ⚙️ Non-Functional Requirements

### Performance
| ID | Requirement | Metric |
|----|-------------|--------|
| NFR-P-01 | Page load time | ≤ 3 seconds under 200 concurrent users |
| NFR-P-02 | Report generation | ≤ 10 seconds for up to 2,000 student records |
| NFR-P-04 | Notification delivery | Within 2 minutes of triggering event |

### Security
| ID | Requirement | Detail |
|----|-------------|--------|
| NFR-S-01 | MFA | Enforced for all administrator accounts |
| NFR-S-02 | Encryption | TLS 1.2+ in transit; AES-256 at rest |
| NFR-S-05 | Audit Logging | Immutable logs for all create/update/delete operations |

### Availability & Reliability
| ID | Requirement | Metric |
|----|-------------|--------|
| NFR-AR-01 | Uptime SLA | 99.5% during the academic year |
| NFR-AR-03 | Data Backup | Nightly full backups; retained for 12 months |
| NFR-AR-04 | Disaster Recovery | RTO: 4 hours / RPO: 24 hours |

### Scalability
- Supports up to **5,000 concurrent users** and **50,000 student records**
- Modular architecture allows future modules (library, transport, canteen) without core redesign

### Legal & Regulatory
- Compliant with **Egyptian Personal Data Protection Law No. 151 of 2020**
- Data residency: all PII stored on servers **within Egypt**
- Financial records retained for a minimum of **7 years**

---

## 🏗️ System Architecture

### Domain Model — 20 Classes across 5 Domains

| Domain | Classes |
|--------|---------|
| **User Management** | User *(abstract)*, Admin, Staff *(abstract)*, AdminStaff, Teacher, Parent, Student |
| **Academic** | Subject, Section, Timetable, Assessment, Grade, ReportCard |
| **Financial** | FeeStructure, Invoice, Payment |
| **Docs & Communications** | StudentDocument, Attendance, Notification |
| **Audit** | Auditing |

### Key Relationships
- **Inheritance:** `User → Admin / Staff / Parent / Student`; `Staff → AdminStaff / Teacher`
- **Composition:** Student owns Attendance, Grade, Invoice, StudentDocument; Assessment owns Grade; Invoice owns Payment
- **Aggregation:** Section ◇ Student; Subject ◇ Assessment; FeeStructure ◇ Invoice
- **Dependency:** Teacher, AdminStaff, Admin → AuditLog *(transient log writes)*

---

## 🔄 Use Cases

### Primary Actors

| Actor | Key Actions |
|-------|-------------|
| Administrator | Register students, manage calendar & timetable, configure user roles, generate reports |
| Teacher | Record attendance, create assessments, enter grades, add behavioral notes |
| Parent | View child profile, pay fees, download report cards, send messages, book meetings |
| Finance Admin | Define fee structures, generate invoices, record payments, process refunds |
| HR Administrator | Create staff profiles, assign teachers, manage contracts, deactivate accounts |
| School Management | View analytics dashboard, generate custom reports |

### Key Use Case Relationships

| Type | Relationship |
|------|-------------|
| `<<include>>` | Register Student → Generate Student ID |
| `<<include>>` | Record Attendance → Notify Parent About Absence |
| `<<include>>` | Enter Grades → Calculate Weighted Grade |
| `<<include>>` | Record Payment → Generate Receipt |
| `<<extend>>` | Record Attendance → Low Attendance Warning *(if below threshold)* |
| `<<extend>>` | Generate Reports → Export PDF / Excel *(if user requests export)* |

---

## 📐 Assumptions & Constraints

### Key Business Assumptions
- **BA-01** — Key stakeholders are available for workshops, reviews, and UAT
- **BA-02** — Phase 1 scoped to FVIS only (single campus)
- **BA-03** — School has stable internet connectivity
- **BA-05** — Egyptian legal framework applies only (no international regulations)
- **BA-09** — No native mobile app required; responsive web portal suffices for Phase 1
- **BA-10** — Cloud hosting with Egyptian regional data centers agreed upon

### Technical Constraints
- **TC-01** — Browser-based only (Chrome, Firefox, Safari, Edge); no plug-ins required
- **TC-02** — All PII stored on servers physically located in Egypt
- **TC-04** — All integrations via REST APIs with JSON payloads
- **TC-06** — No integration with existing payroll system (out of scope)
- **TC-09** — WCAG 2.1 Level AA accessibility compliance required

---

## ⚠️ Risk Register

| ID | Risk | Likelihood | Impact | Priority |
|----|------|-----------|--------|----------|
| PR-01 | Scope Creep | High | High | **HIGH** |
| PR-02 | Stakeholder Unavailability | Medium | High | **HIGH** |
| PR-03 | Poor Data Quality for Migration | High | Medium | **HIGH** |
| PR-04 | Low User Adoption | Medium | High | **HIGH** |
| PR-09 | Development Vendor Delays | Medium | High | **HIGH** |
| PR-05 | Payment Gateway Integration Failure | Low | High | Medium |
| PR-06 | Security Breach / Data Leak | Low | High | Medium |
| PR-07 | Regulatory Non-Compliance | Low | High | Medium |
| PR-08 | Third-party Service Outage | Medium | Medium | Medium |
| PR-10 | Infrastructure Performance Under Load | Medium | Medium | Medium |

---

## 🗺️ Scope

### ✅ In Scope (Phase 1)
- Student Information Management
- Teacher & Staff Management
- Academic Management (timetabling, attendance, grades, report cards)
- Parent Engagement Portal
- Finance & Fee Management
- Reporting & Dashboards
- System Administration & Audit Logs
- Notification Engine (SMS & Email)

### ❌ Out of Scope (Future Phases)
- Library Management System
- Transport Management & GPS tracking
- Canteen / Cafeteria POS
- Full Payroll & HR financials
- Native iOS / Android applications
- Deep LMS integration (Google Classroom, Moodle, Teams)
- Alumni Management
- Third-party Exam Board integration (Cambridge, IB)

---

## 📁 Repository Structure

```
ISMS-Requirements/
│
├── docs/
│   ├── ISMS_Requirements_Document.docx     # Full requirements document
│   └── Software_Requirements_Course_Project.pdf
│
├── diagrams/
│   ├── use-case-diagram/                   # UML Use Case Diagram
│   ├── class-diagram/                      # UML Class Diagram
│   └── sequence-diagrams/                  # SD-01, SD-02, SD-03
│
└── README.md
```

---

## 👨‍💻 Team & Contributions

This project was developed as part of a **Software Requirements Engineering** course.

| Artifact | Description |
|---------|-------------|
| Task 1 | Business Analysis & Problem Understanding |
| Task 2 | Stakeholder Identification & Analysis |
| Task 3 | Functional Requirements Elicitation |
| Task 4 | Non-Functional Requirements Analysis |
| Task 5 | Use Case Diagram |
| Task 6 | UML Class Diagram |
| Task 7 | UML Behavioral Models (Sequence Diagrams) |
| Task 8 | Assumptions, Constraints & Risks |
| Task 9 | System Scope Definition |

---

## 📄 License

This project is submitted for academic purposes. All rights reserved © Future Vision International School Requirements Team.
