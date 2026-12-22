# CGG Internship Connect — Operations & Systems

> **End-to-end digital intake architecture, algorithmic mentor-mentee matching engine, relational contact hub, and event-driven onboarding pipeline engineered for the Career Girl Global (CGG) Internship Connect Mentorship Program.**

* **Role:** Form & Application Management Head / Head of Program Operations (Sep 2026 – Present)
* **Privacy & Attribution Note:** Architected and built for the *Career Girl Global Internship Connect Mentorship Program*. All personal applicant, mentee, and mentor records have been stripped from this repository; the files included here are sanitized technical blueprints documenting the relational schema, rubric formulas, and automation logic.

---

## Overview & Program Impact

Running a virtual mentorship cohort with **250+ mentee applications** and **100+ mentor profiles** requires airtight data validation, objective candidate screening, and conflict-free pairing. As **Form & Application Management Head** and **Head of Program Operations**, I designed and deployed the complete application infrastructure, relational database, and standard operating procedures (SOPs) governing the cohort lifecycle from intake to weekly deliverable tracking.

| Operational Metric | Scale / System Outcome |
| :--- | :--- |
| **Applicant Database Audited** | **250+** Mentee Profiles & **100+** Mentor Profiles |
| **Mentee Screening Rubric** | Standardized **40-point** deterministic rubric (`>=28` threshold) |
| **Mentor Screening Rubric** | Standardized **20-point** deterministic rubric (`>=14` threshold) |
| **Dynamic Matchmaking** | Automated **Top 3** best-fit mentor rankings per mentee |
| **Outreach Automation** | Event-driven **Google Apps Script** (`onEdit` + `MailApp`) |

---

## System Architecture (Sanitized Blueprints)

### 1. Selection & Dynamic Matchmaking Engine
* **Blueprint File:** `01_selection_matching_blueprint.txt`
* **Digital Intake & Data Auditing:** Validates raw mentor and mentee submissions, flagging incomplete profiles and filtering out invalid entries before grading.
* **Automated Rubric Scoring:** Evaluates candidate responses against weighted criteria using `COUNTIF`, `COUNTA`, and `SUM` with conditional formatting guardrails to eliminate team data-entry errors.
* **Multi-Constraint Pairing (`Top 3` Ranking):** Uses `FILTER`, `SORT`, and `LAMBDA` to cross-check industry alignment, skill-to-need gaps, and scheduling/timezone availability while enforcing real-time mentor capacity limits (`Match_Status` locking).

### 2. Master Contact Tracker (Relational Hub)
* **Blueprint File:** `02_master_contact_tracker_blueprint.txt`
* **6-Tab Normalized Schema:** Consolidates recruitment, pairing, and lifecycle tracking across `Master_Registry`, `Mentors_Directory`, `Mentees_Directory`, `Cohort_Pairs`, `Comms_Log`, and `Analytics_Dashboard` using primary keys (`CGG-M-XXX` / `CGG-S-XXX`).
* **Zero-Duplication Sync:** Connects cross-sheet records via `XLOOKUP` and `INDEX/MATCH` so status updates, call attendance logs, and weekly mentee deliverable metrics propagate automatically.

### 3. Mentors Onboarding & Automated Comms Pipeline
* **Blueprint File:** `03_mentors_onboarding_emails_blueprint.txt`
* **Event-Driven Outreach:** Custom **Google Apps Script** triggered on coordinator approval (`onEdit`) to dispatch personalized HTML onboarding emails via `MailApp`.
* **Idempotency & SLA Guardrails:** Logs exact execution timestamps and `SENT` flags in `Email_Status` to prevent duplicate emails while monitoring onboarding milestones and mismatch escalation windows.

---

## Core Competencies & Tools

* **Data & Formula Engineering:** Google Sheets (`XLOOKUP`, `FILTER`, `SORT`, `LAMBDA`, `INDEX/MATCH`, `COUNTIF`)
* **Workflow Automation:** Google Apps Script (JavaScript, `onEdit` triggers, `MailApp`)
* **Program Operations & Governance:** Relational Data Modeling, Systems Design, SOP Authoring, Interview & Scoring Protocols, Cohort Lifecycle Management
