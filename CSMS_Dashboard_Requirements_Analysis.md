# CSMS PROJECT MONITORING DASHBOARD
## Comprehensive Requirements Analysis & MVP Design

**Project:** CSMS Project Monitoring Dashboard  
**User:** Gelomoy (CSMS Project Supervisor)  
**Date:** 9 May 2026  
**Status:** MVP Design Phase  

---

## TABLE OF CONTENTS
1. Executive Summary
2. Discovery Findings
3. Pain Points Analysis
4. Data Model & Project Timeline
5. Document Tracking
6. KPI Definitions
7. Notification & Automation Rules
8. MVP Feature List
9. Wireframe Concepts
10. Implementation Notes & Risks

---

## 1. EXECUTIVE SUMMARY

### Purpose
Single-user dashboard untuk monitoring status CSMS projects, work in progress assessments, daily reports, dan contractor evidence KPI submissions. Objective: **eliminate manual Excel tracking, prevent missed deadlines, dan provide real-time visibility**.

### Current State
- ~30 active projects monitored manually via **Excel + WhatsApp/Email**
- Critical pain point: **WIP Assessment forgotten every month**
- **No formal deadlines** established → leads to inconsistent submission timing
- Multiple data sources (Kontraktor, HSSE Lokasi) dengan no centralized tracking

### Target State
- Single dashboard untuk **all project monitoring**
- **Automated deadline reminders** (5 hari, 1 hari, overdue)
- **Auto-calculated KPI & timelines**
- **Persistent notifications** yang dismiss setelah marked done
- **Centralized document & finding tracking**

### MVP Scope
✅ Project overview dengan status workflow  
✅ Document submission tracking  
✅ WIP Assessment scheduling & penilaian form  
✅ Finding/Temuan closure tracking  
✅ CSMS Issues tracker  
✅ Project notes  
✅ Automated email reminders  
✅ Dashboard notifications  

❌ HSSE Lokasi portal (V2)  
❌ Advanced reporting & exports (V2)  
❌ WhatsApp integration (V2)  

---

## 2. DISCOVERY FINDINGS

### User Profile
| Attribute | Value |
|-----------|-------|
| **User** | Gelomoy (CSMS Project Supervisor) |
| **Scope** | Single user (internal supervisor only) |
| **Projects** | ~30 active (will grow) |
| **Stakeholders** | Kontraktor, HSSE Lokasi, Manager, HSSE Region |
| **Action Ownership** | All accountability on Gelomoy |

### Key Workflow Insights

**Current Challenges:**
1. WIP Assessment forgotten **every month** → using manual memory reminders
2. HSSE Lokasi delays frequently → Pre Job Assessment Lokasi, HSSE Work Practice, finding sign-offs
3. Temuan tracking in Excel → manual status updates, no visibility
4. Document control issue → can't track if HSSE Lokasi already submitted
5. No formal deadline structure → leads to uncoordinated submissions

**Enablers:**
- User is ready to establish formal deadlines
- Clear document submission requirements
- Well-defined assessment cycle (quarterly)
- Willingness to automate communications

---

## 3. PAIN POINTS ANALYSIS (Ranked by Impact)

| Priority | Pain Point | Root Cause | Impact | Solution |
|----------|-----------|-----------|--------|----------|
| **P0** | WIP Assessment missed every month | Manual tracking in memory, no reminder system | Inconsistent assessment cycle, delayed reporting | Auto-reminder 2 weeks before + persistent notification |
| **P0** | HSSE Lokasi frequent delays | No formal deadline, no visibility system | Blocking WIP/Final Evaluation, workflow halts | Dashboard visibility + auto-reminder every 2 weeks |
| **P1** | Temuan closure not monitored | Manual Excel tracking, Anda update status | Unknown finding status, no closure rate visibility | Centralized finding tracker with status workflow |
| **P1** | Unknown submission status | Manual follow-up via WhatsApp/Email | Repeated reminders, time wasted | Centralized tracker showing who submitted/pending |
| **P2** | CSMS Issues not documented | Ad-hoc notes in various places | Loss of historical context, no accountability | Dedicated CSMS Issues module with full audit trail |

---

## 4. DATA MODEL & PROJECT TIMELINE

### 4.1 Project Master Data

```
PROJECT ATTRIBUTES:
├─ Identifiers:
│  ├─ Kode Project (auto-generated or manual)
│  ├─ Nama Project
│  └─ Lokasi Project
│
├─ Key Dates:
│  ├─ Tanggal Start MPL (dari kontrak)
│  ├─ Jumlah Durasi MPL (hari kalender, dari kontrak)
│  ├─ Tanggal End MPL (auto-calculated: Start + Durasi - 1)
│  ├─ Tanggal Start Pekerjaan Lokasi (manual input, bisa berbeda dari Start MPL)
│  └─ Tanggal End Pekerjaan Lokasi (manual input, dari BA Commissioning)
│
├─ Stakeholders:
│  ├─ Kontraktor (contractor name)
│  ├─ PIC Construction (construction site supervisor)
│  └─ HSSE Lokasi (site safety officer)
│
└─ Status:
   ├─ Project Status (Pre Project → Pre Job Assessment Region → ... → Completed)
   └─ Active/Completed flag
```

### 4.2 Project Timeline & Penilaian Windows

```
PROJECT LIFECYCLE WITH PENILAIAN WINDOWS:

PRE-PROJECT PHASE:
├─ Status: "Pre Project"
├─ Input: Kode, Nama, Lokasi, Kontraktor, PIC, MPL details
└─ Trigger → Pre Job Assessment Region

PHASE 1: PRE-JOB ASSESSMENT REGION
├─ Status: "Pre Job Assessment Region"
├─ Owner: Anda
├─ Action: Fill Pre Job Assessment Region form
├─ Deadline: TBD (sebelum project start di lokasi)
└─ Trigger → Pre Job Assessment Lokasi

PHASE 2: PRE-JOB ASSESSMENT LOKASI
├─ Status: "Pre Job Assessment Lokasi"
├─ Owner: HSSE Lokasi (manual submit)
├─ Expected: Sebelum pekerjaan lokasi dimulai
├─ Reminder: Automated setelah Pre Job Assessment Region completed
└─ Trigger → Work In Progress Phase

PHASE 3: WORK IN PROGRESS (WIP) - 3-MONTHLY CYCLES
├─ Status: "Work In Progress"
├─ Cycles: 4x per tahun (bulan 3, 6, 9, 12 dari start pekerjaan lokasi)
│
├─ CYCLE 1 (Month 3):
│  ├─ WIP Assessment Date: Akhir bulan ke-3 (e.g., 31 Mar)
│  ├─ Input Data Deadline: tgl 15 bulan ke-3 (e.g., 15 Mar)
│  │  ├─ Laporan Harian (x3 months): kontraktor kirim tgl 15
│  │  ├─ Evidence KPI (x3 months): kontraktor kirim tgl 15
│  │  ├─ HSSE Work Practice: HSSE Lokasi kirim tgl 15
│  │  └─ Laporan Tindak Lanjut Temuan: ongoing, signed by HSSE Lokasi
│  │
│  ├─ Penilaian Input: 
│  │  ├─ Pre Job Assessment Lokasi score (HSSE Lokasi)
│  │  ├─ HSSE Work Practice score (HSSE Lokasi)
│  │  └─ Leading Indicator = Evidence KPI submission rate
│  │
│  ├─ WIP Assessment Form: Filled by Anda
│  ├─ Review deadline: H+30 (e.g., 30 April)
│  └─ Approval flow: Anda → HSSE Region → Manager
│
├─ PROJECT PAUSE/RESUME:
│  ├─ WIP Assessment date tetap (backdate laporan boleh)
│  ├─ Frekuensi dimulai ulang saat resume
│  └─ Contoh: Pause April-May, resume June → WIP 2 di Sept (3 bulan setelah June)
│
└─ REPEAT CYCLES 2, 3, 4 (Month 6, 9, 12)

PHASE 4: FINAL EVALUATION
├─ Status: "Final Evaluation"
├─ Trigger: Setelah End MPL atau setelah WIP cycle 4
├─ Assessment Date: H+1 setelah End MPL (auto-calculated)
├─ Deadline Input: tgl 15 H-1 End MPL
├─ Input Data:
│  ├─ Laporan Harian (full project)
│  ├─ Evidence KPI (full project)
│  ├─ Pre Job Assessment Lokasi score
│  ├─ HSSE Work Practice score
│  └─ Leading Indicator (final)
├─ Final Evaluation Form: Filled by Anda
├─ Review deadline: H+30 setelah assessment date
└─ Approval flow: Anda → HSSE Region → Manager

PHASE 5: COMPLETED
├─ Status: "Completed"
├─ Trigger: Final Evaluation approved
├─ Dashboard: Remove dari active monitoring list
└─ Archival: Historical data tetap accessible
```

### 4.3 Key Date Calculations

```
AUTOMATIC CALCULATIONS (No manual input needed):

1. Tanggal End MPL
   Formula: Tanggal Start MPL + Jumlah Durasi MPL - 1
   Example: 1 Jan + 90 days - 1 = 31 Mar
   Purpose: Baseline untuk Final Evaluation assessment date

2. WIP Assessment Cycles
   Logic:
   - Cycle 1: End of Month 3 (dari Start Pekerjaan Lokasi)
   - Cycle 2: End of Month 6
   - Cycle 3: End of Month 9
   - Cycle 4: End of Month 12
   - If project paused: Recalculate based on resume date
   
3. Leading Indicator (Submission Rate)
   Formula: (Evidence KPI submitted on-time) / (Expected submissions) × 100%
   Calculated: Saat WIP Assessment (setelah all submissions available)
   Example: 3/3 submitted = 100%

4. Final Evaluation Assessment Date
   Formula: Tanggal End MPL + 1 day
   Purpose: Official date untuk penilaian final evaluation
```

---

## 5. DOCUMENT TRACKING

### 5.1 Documents to Track

| # | Document | Submitter | Deadline | Status Tracking | Notes |
|---|----------|-----------|----------|-----------------|-------|
| 1 | Pre Job Assessment Region | Anda | Before project start lokasi | ✓ | Single submission |
| 2 | Pre Job Assessment Lokasi | HSSE Lokasi | Before project start lokasi | ✓ | Single submission, often delayed |
| 3 | Laporan Harian | Kontraktor | tgl 15 bulan berikutnya | ✓ | Monthly, need 3 reports sebelum WIP |
| 4 | Evidence KPI | Kontraktor | tgl 15 bulan berikutnya | ✓ | Monthly, contains findings |
| 5 | HSSE Work Practice | HSSE Lokasi | tgl 15 (saat WIP assessment) | ✓ | Per cycle, often delayed |
| 6 | Laporan Tindak Lanjut Temuan | Kontraktor (signed HSSE Lokasi) | Ongoing, no fixed deadline | ✓ | Tracking: Open → Submitted → Signed → Closed |
| 7 | WIP Assessment | Anda | H+30 setelah assessment date | ✓ | Form + approval workflow |
| 8 | Final Evaluation | Anda | H+30 setelah assessment date | ✓ | Form + approval workflow |

### 5.2 Finding/Temuan Workflow

```
FINDING SOURCES & TRACKING:

Source: Evidence KPI report (dari Kontraktor)
Contains: Temuan dari MWT, PEKA, Audit, HSSE Meeting

FINDING LIFECYCLE:
1. SUBMISSION PHASE:
   └─ Kontraktor membuat Laporan Tindak Lanjut Temuan
   
2. VERIFICATION PHASE:
   └─ HSSE Lokasi harus menandatangani (sign-off)
   
3. TRACKING PHASE:
   └─ Status tracking:
      ├─ Open (temuan masuk dashboard)
      ├─ Tindak Lanjut Submitted (laporan submitted by kontraktor)
      ├─ Pending Signature (waiting HSSE Lokasi sign-off)
      └─ Closed (signed by HSSE Lokasi)

TIMELINE:
- Typical closure: 1 bulan (but no hard deadline, HSSE Lokasi determines)
- No escalation alerts in MVP (per user request)
```

### 5.3 CSMS Issues Tracking

```
CSMS ISSUES (Admin-Level Tracking):

Creator: Anda (discretionary, when problem identified)
NOT automatic from every report

Scope: Administrative/process issues, NOT technical/safety findings
Examples:
- Missing signature on document
- Incomplete submission
- Timing/coordination issues
- Documentation gaps

Status Workflow: Open → In Progress → Closed

Deadline: User-defined per issue
```

---

## 6. KPI DEFINITIONS

### 6.1 Leading Indicator (Primary KPI)

```
NAME: Evidence KPI Submission Rate
DEFINITION: Percentage of Evidence KPI reports submitted on-time

CALCULATION:
- Count: How many Evidence KPI reports submitted by deadline (tgl 15)?
- Total: Expected submissions (3 for WIP cycle, X for Final Eval)
- Formula: (Count / Total) × 100%

TIMING: 
- Calculated saat WIP Assessment (all 3 months data available)
- Example: WIP Cycle 1 (Mar 31): Evidence KPI dari Jan, Feb, Mar harus sudah ada

THRESHOLD:
- No formal target set currently
- Ideally 100%, but not enforced

DISPLAY:
- Per WIP Assessment cycle
- Per Final Evaluation
- Trend view (future enhancement)
```

### 6.2 Secondary Metrics (Future, Post-MVP)

```
FINDING CLOSURE RATE:
- Count temuan yang sudah closed / total temuan
- Track trend over project lifecycle

WIP ASSESSMENT TIMELINESS:
- % assessments completed by review deadline (H+30)

CSMS ISSUES CLOSURE RATE:
- Count issues closed / total issues created
```

---

## 7. NOTIFICATION & AUTOMATION RULES

### 7.1 Dashboard Notifications (Persistent)

```
NOTIFICATION REQUIREMENTS:

PRIORITY 1 - OVERDUE/UPCOMING DEADLINES:
├─ "WIP Assessment Due in 2 weeks"
│  └─ Appears: 14 days before assessment date
│  └─ Disappears: User marks as done / assessment completed
│
├─ "Evidence KPI due in 5 days"
│  └─ Appears: 5 days before deadline
│  └─ Disappears: User marks as done / deadline passed
│
└─ "Laporan Harian due in 5 days"
   └─ Appears: 5 days before deadline
   └─ Disappears: User marks as done / deadline passed

PRIORITY 2 - MISSING SUBMISSIONS:
├─ "Pre Job Assessment Lokasi belum dilaporkan"
│  └─ Appears: After Pre Job Assessment Region completed
│  └─ Disappears: Document received
│
└─ "HSSE Work Practice belum dilaporkan"
   └─ Appears: 14 days before WIP assessment
   └─ Disappears: Document received

NOTIFICATION UI:
- Persistent banner at top of dashboard
- Show project name, document, days remaining
- "Mark as Done" button to dismiss
- Color coding: Green (on-track), Yellow (5 days), Red (overdue)
```

### 7.2 Auto-Email Reminders

```
EMAIL REMINDER RULES:

TO: Kontraktor (for Laporan Harian & Evidence KPI)
TIMING:
├─ Reminder 1: 5 days before deadline
├─ Reminder 2: 1 day before deadline
└─ Reminder 3: Saat deadline terlewat

CONTENT:
- Project name & code
- Document required
- Deadline date
- What to submit
- Where to submit (email/portal link)

CC: Manager + other stakeholders (TBD list)
TEMPLATE: Standard template with project details

---

TO: HSSE Lokasi (for Pre Job Assessment Lokasi & HSSE Work Practice)
TIMING:
├─ Trigger 1: Saat mulai WIP Assessment pertama (bulan ke-3)
└─ Trigger 2: Setiap 2 minggu sampai dokumen diterima

CONTENT:
- Project name & code
- Document required (which assessment/practice)
- Deadline date
- Importance: "Input untuk WIP Assessment Anda"

CC: Manager + relevant stakeholders
TEMPLATE: Formal reminder tone

---

GENERAL RULES:
├─ Auto-send: No manual trigger needed
├─ Deduplication: Don't send duplicate email (if already sent same day)
├─ Time: Send at 8:00 AM (or configurable)
└─ Log: Keep audit trail of all emails sent
```

### 7.3 WhatsApp Notifications

```
TO: Gelomoy (supervisor)
TIMING: Same as dashboard notifications (5 days, 1 day, overdue)
CONTENT: Short summary - "Project X: Laporan Harian due in 5 days"
FREQUENCY: Daily check for any overdue items

NOTE: WhatsApp integration out of scope for MVP
(Can be added in V2 via third-party API)
```

---

## 8. MVP FEATURE LIST

### 8.1 Core Modules

#### **MODULE 1: Project Overview Dashboard**
```
FUNCTIONALITY:
- List all active projects (~30)
- Show project status: Pre Project, Pre Job Assessment Region, Pre Job Assessment Lokasi, 
  Work In Progress, Final Evaluation, Completed
- Quick stats per project:
  ├─ Next milestone (upcoming assessment/deadline)
  ├─ Pending submissions
  ├─ Open findings count
  └─ Open CSMS Issues count
- Filter: Active/Completed
- Search: Project code, name, location

DISPLAY:
- Card/table view showing:
  ├─ Project Code & Name
  ├─ Lokasi
  ├─ Status (visual indicator)
  ├─ Start & End dates
  ├─ Days remaining (to next milestone)
  └─ Alert badge (if any overdue items)

INTERACTIONS:
- Click project card → drill down to project detail view
- Bulk actions: Mark projects as completed (after Final Evaluation approved)
```

#### **MODULE 2: Project Detail View**

```
SECTIONS:

A. PROJECT MASTER DATA
   - Kode, Nama, Lokasi
   - Kontraktor, PIC Construction, HSSE Lokasi contact
   - Tanggal Start MPL, Durasi MPL, Tanggal End MPL (auto-calculated)
   - Tanggal Start Pekerjaan Lokasi, Tanggal End Pekerjaan Lokasi
   - Status workflow: Pre Project → ... → Completed
   - Edit: Allow update of dates/stakeholders

B. TIMELINE & MILESTONES
   - Visual timeline of:
     ├─ Pre Job Assessment Region date
     ├─ Pre Job Assessment Lokasi date
     ├─ WIP Assessment cycles (dates of each assessment)
     ├─ Final Evaluation date (H+1 End MPL)
     └─ Project completion date
   - If paused: Show pause/resume periods
   - Days remaining to next milestone

C. DOCUMENT SUBMISSION TRACKER
   - Table showing all documents:
     ├─ Document type
     ├─ Deadline
     ├─ Submitted date (if received)
     ├─ Status (Pending/Received)
     └─ Actions: View, Upload (if applicable)
   - Color coding: Green (on-time), Yellow (approaching deadline), Red (overdue)
   - Count: X/Y documents received

D. WIP ASSESSMENT TRACKING
   - Upcoming WIP dates & status
   - Current cycle: Show input data status
     ├─ Pre Job Assessment Lokasi received? (Yes/No + date)
     ├─ HSSE Work Practice received? (Yes/No + date)
     ├─ Evidence KPI submissions (3 months): count received
     └─ Leading Indicator: Auto-calculated %
   - Form to fill: WIP score + notes
   - Review status: Pending → Under Review → Approved
   - Review deadline: H+30

E. FINAL EVALUATION
   - Assessment date (H+1 End MPL)
   - Input data status: Same as WIP
   - Form to fill: Final evaluation score + notes
   - Review status: Pending → Under Review → Approved
   - Review deadline: H+30

F. FINDINGS & TEMUAN
   - List all findings per project
   - Status: Open, Tindak Lanjut Submitted, Pending Signature, Closed
   - Date found, description, tindak lanjut submission date
   - Signature status: signed/pending
   - Filter by status, sort by date

G. CSMS ISSUES
   - List CSMS issues created by Anda
   - Status: Open, In Progress, Closed
   - Created date, description, deadline, priority
   - Actions: Edit, Close, Add notes
   - Count: X open, Y closed

H. PROJECT NOTES
   - Free-text notes area
   - Edit & view history (audit trail)
   - Last updated: timestamp
   - Use for: Reminders, important observations, follow-ups
```

#### **MODULE 3: WIP Assessment Form**

```
INPUT FIELDS:
├─ Assessment date (auto-populated)
├─ Input data verification:
│  ├─ Pre Job Assessment Lokasi received? (Yes/No + date)
│  ├─ HSSE Work Practice received? (Yes/No + date)
│  └─ Evidence KPI submissions complete? (Yes/No + count)
├─ Scores (numerical or scale-based):
│  ├─ Pre Job Assessment Lokasi score
│  ├─ HSSE Work Practice score
│  └─ Leading Indicator (auto-calculated from submission rate)
├─ Overall WIP Assessment result
├─ Notes & observations
└─ Sign-off: Anda review & submit

WORKFLOW:
- Draft → Submitted to HSSE Region → Approved by Manager
- Show review status & approver comments
- Submission deadline: H+30 after assessment date
```

#### **MODULE 4: Final Evaluation Form**

```
SAME STRUCTURE AS WIP, WITH:
├─ Assessment date (H+1 End MPL)
├─ Input data verification (same as WIP)
├─ Scores (same as WIP)
├─ Additional input: Laporan Harian full project summary
├─ Overall project result
├─ Recommendations for next cycle
└─ Sign-off & approval workflow
```

#### **MODULE 5: Finding/Temuan Tracker**

```
DISPLAY:
- Table of all findings per project
- Columns:
  ├─ Finding ID/Date
  ├─ Description
  ├─ Source (MWT, PEKA, Audit, HSSE Meeting)
  ├─ Status (Open → Tindak Lanjut Submitted → Pending Signature → Closed)
  ├─ Tindak Lanjut submission date
  ├─ HSSE Lokasi signature status
  └─ Actions: View details, Update status

STATUS WORKFLOW:
- Open: Finding received
- Tindak Lanjut Submitted: Kontraktor submitted laporan tindak lanjut
- Pending Signature: Waiting HSSE Lokasi to sign
- Closed: Signed by HSSE Lokasi

ACTIONS:
- Mark tindak lanjut as received
- Confirm signature received
- Add notes
- Filter by status, sort by date
```

#### **MODULE 6: CSMS Issues Tracker**

```
DISPLAY:
- List of all CSMS issues per project
- Columns:
  ├─ Issue ID / Created date
  ├─ Description / Category
  ├─ Status (Open, In Progress, Closed)
  ├─ Priority (High, Medium, Low)
  ├─ Deadline
  ├─ Days remaining
  └─ Actions: Edit, Close, Add notes

ACTIONS:
- Create new issue: Form with description, deadline, priority
- Update issue: Edit status, deadline, add notes
- Close issue: Mark as resolved + optional closure notes
- View history: Show created date, updates, status changes

NOTES:
- Each issue is manual (not auto-generated from reports)
- Discretionary by supervisor
```

#### **MODULE 7: Project Notes**

```
DISPLAY:
- Text area for free-form notes
- Rich text editor (bold, italic, lists)
- Timestamp of last update

FUNCTIONALITY:
- Create/Edit/Delete notes
- View history of changes (audit trail)
- Search notes across all projects (future)

PURPOSE:
- Supervisor reminders
- Important observations
- Follow-up items
- Project-specific context
```

### 8.2 Notifications & Alerts

```
✓ Persistent notification banner on dashboard
✓ Show: Project name, document, deadline, days remaining
✓ Color coding: Green (OK), Yellow (5 days), Red (overdue)
✓ "Mark as Done" button to dismiss
✓ WhatsApp integration: Via messaging (manual or via API in V2)
✓ Auto-email reminders: 5 days, 1 day, overdue
✓ Email recipients: Kontraktor, HSSE Lokasi, Manager, stakeholders
✓ Email template with project details
✓ Audit trail of all emails sent
```

### 8.3 Data Management

```
✓ Auto-calculation: Tanggal End MPL, WIP Assessment dates, Final Eval date, Leading Indicator
✓ Data validation: Ensure dates are logical (End >= Start, etc.)
✓ Bulk actions: Mark multiple projects as completed
✓ Export: Basic export to CSV/Excel (for reporting)
✓ Search & filter: Project code, name, status, location
```

---

## 9. WIREFRAME CONCEPTS

### 9.1 Dashboard Layout - Project Overview

```
┌─────────────────────────────────────────────────────────────┐
│  CSMS PROJECT MONITORING DASHBOARD                          │
│  Welcome, Gelomoy | Last updated: 9 May 2026, 2:30 PM      │
└─────────────────────────────────────────────────────────────┘

┌─ ALERTS SECTION ─────────────────────────────────────────────┐
│ 🔴 Project A: Evidence KPI due in 2 days     [Mark as Done]  │
│ 🟡 Project B: WIP Assessment due in 5 days   [Mark as Done]  │
│ 🔴 Project C: HSSE Work Practice not submitted [Mark as Done]│
└──────────────────────────────────────────────────────────────┘

┌─ STATS SUMMARY ──────────────────────────────────────────────┐
│  Active Projects: 28  │  Completed: 2  │  Overdue Items: 3  │
│  Open Findings: 12    │  Open Issues: 5 │  Upcoming WIP: 4   │
└──────────────────────────────────────────────────────────────┘

┌─ FILTER & SEARCH ────────────────────────────────────────────┐
│ Filter: [Active ▼] Search: [________________] [🔍]           │
└──────────────────────────────────────────────────────────────┘

┌─ PROJECT LIST ───────────────────────────────────────────────┐
│                                                              │
│  ┌─────────────────────────────────────────────────────┐   │
│  │ PRJ-001 | Pembangunan Gedung A      │ Jakarta       │   │
│  │ Status: Work In Progress (WIP Cycle 2)             │   │
│  │ Kontraktor: PT ABC | PIC: Budi Santoso            │   │
│  │ Start: 1 Jan 2026 | End: 31 Mar 2026 (60 days left)   │
│  │                                                    │   │
│  │ Next: WIP Assessment on 31 Mar (14 days)   [🔴]   │   │
│  │ Pending: Evidence KPI x1 | HSSE WP x1             │   │
│  │ Findings: 3 open | CSMS Issues: 1 open            │   │
│  │                                          [View ➜]   │   │
│  └─────────────────────────────────────────────────────┘   │
│                                                              │
│  ┌─────────────────────────────────────────────────────┐   │
│  │ PRJ-002 | Renovasi Gudang B        │ Surabaya      │   │
│  │ Status: Final Evaluation                           │   │
│  │ Kontraktor: PT XYZ | PIC: Andi Wijaya             │   │
│  │ Start: 15 Oct 2025 | End: 15 Jan 2026 (Completed) │   │
│  │                                                    │   │
│  │ Final Eval: 16 Jan 2026 (Assessment pending)       │   │
│  │ Status: Submitted to HSSE Region (pending approval)│   │
│  │ Findings: 2 open | CSMS Issues: 0                 │   │
│  │                                          [View ➜]   │   │
│  └─────────────────────────────────────────────────────┘   │
│                                                              │
│  [Load More ▼]                                             │
│                                                              │
└──────────────────────────────────────────────────────────────┘
```

### 9.2 Project Detail View

```
┌──────────────────────────────────────────────────────────────┐
│ CSMS PROJECT DETAILS: PRJ-001 | Pembangunan Gedung A         │
│ [← Back]                                                     │
└──────────────────────────────────────────────────────────────┘

┌─ PROJECT INFO ───────────────────────────────────────────────┐
│ Kode: PRJ-001           │ Lokasi: Jakarta                   │
│ Nama: Pembangunan Gedung A                                  │
│ Kontraktor: PT ABC      │ PIC: Budi Santoso                │
│ HSSE Lokasi: Rinto Suryanto | Contact: 0812-xxxx-xxxx      │
│                                                              │
│ MPL Duration: 90 days   │ Start MPL: 1 Jan 2026            │
│ End MPL: 31 Mar 2026    │ Start Pekerjaan: 1 Jan 2026      │
│ End Pekerjaan: TBD (awaiting BA Commissioning)             │
│ [Edit]                                                      │
└──────────────────────────────────────────────────────────────┘

┌─ PROJECT TIMELINE ───────────────────────────────────────────┐
│                                                              │
│  Pre Job    Pre Job      WIP 1         WIP 2      Final     │
│  Assess Reg Assess Lok   (31 Mar)      (30 Jun)   Eval      │
│  (✓ Done)   (✓ 1 Jan)    (→ Today)     (pending)  (H+1 End) │
│  ▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░     │
│  0 days     15 Jan       31 Mar        30 Jun     31 Mar    │
│  │←──── 90 days project duration ────→│                    │
│                                                              │
└──────────────────────────────────────────────────────────────┘

┌─ DOCUMENT SUBMISSION STATUS ─────────────────────────────────┐
│                                                              │
│ PRE-JOB ASSESSMENT:                                         │
│ ✓ Pre Job Assessment Region (1 Jan 2026)                   │
│ ✓ Pre Job Assessment Lokasi (1 Jan 2026)                   │
│                                                              │
│ LAPORAN HARIAN:                                             │
│ ✓ Jan 2026 (submitted 15 Jan)                              │
│ ✓ Feb 2026 (submitted 15 Feb)                              │
│ ⏳ Mar 2026 (due 15 Mar - 3 days remaining) [Upload]       │
│                                                              │
│ EVIDENCE KPI:                                               │
│ ✓ Jan 2026 (submitted 15 Jan)                              │
│ ✓ Feb 2026 (submitted 15 Feb)                              │
│ ⏳ Mar 2026 (due 15 Mar - 3 days remaining) [Upload]       │
│                                                              │
│ HSSE WORK PRACTICE:                                         │
│ ⏳ Due 15 Mar (for WIP Assessment) [Upload]                │
│                                                              │
│ SUMMARY: 5/7 documents received                            │
│                                                              │
└──────────────────────────────────────────────────────────────┘

┌─ WIP ASSESSMENT (CYCLE 1) ───────────────────────────────────┐
│                                                              │
│ Assessment Date: 31 Mar 2026 (Today!)                       │
│ Status: ⏳ Pending Input                                    │
│                                                              │
│ INPUT DATA:                                                 │
│ Pre Job Assessment Lokasi Score: [________] (out of 100)   │
│ HSSE Work Practice Score: [________] (out of 100)          │
│ Leading Indicator: [Auto-calculated after 15 Mar]          │
│                                                              │
│ Overall WIP Result:                                         │
│ (Will auto-calculate from above inputs)                    │
│                                                              │
│ Observations & Notes:                                       │
│ ┌─────────────────────────────────────────────────────┐   │
│ │                                                     │   │
│ │ [Free text area for notes]                          │   │
│ │                                                     │   │
│ └─────────────────────────────────────────────────────┘   │
│                                                              │
│ [Save Draft] [Submit to HSSE Region]                       │
│                                                              │
│ Review Status: Not yet submitted                           │
│ Approval Deadline: 30 April 2026                           │
│                                                              │
└──────────────────────────────────────────────────────────────┘

┌─ FINDINGS / TEMUAN ──────────────────────────────────────────┐
│                                                              │
│ Filter: [All ▼]  Open: 3  |  Closed: 2  |  Total: 5       │
│                                                              │
│ ┌─────────────────────────────────────────────────────┐   │
│ │ Finding #1 (15 Jan 2026) - MWT                      │   │
│ │ Desc: PPE tidak lengkap di area excavation          │   │
│ │ Status: Open                                         │   │
│ │ Tindak Lanjut: Not yet submitted                    │   │
│ │                                    [Edit] [Details ➜]   │
│ └─────────────────────────────────────────────────────┘   │
│                                                              │
│ ┌─────────────────────────────────────────────────────┐   │
│ │ Finding #2 (28 Feb 2026) - Audit                    │   │
│ │ Desc: Safety signage incomplete                     │   │
│ │ Status: Pending Signature                           │   │
│ │ Tindak Lanjut: Submitted 15 Mar (awaiting HSSE sign)│   │
│ │                                    [Edit] [Details ➜]   │
│ └─────────────────────────────────────────────────────┘   │
│                                                              │
└──────────────────────────────────────────────────────────────┘

┌─ CSMS ISSUES ────────────────────────────────────────────────┐
│                                                              │
│ Filter: [All ▼]  Open: 1  |  Closed: 0                    │
│                                                              │
│ ┌─────────────────────────────────────────────────────┐   │
│ │ Issue #1 - Administrative (Created 28 Feb 2026)     │   │
│ │ Desc: HSSE Work Practice submission delayed         │   │
│ │ Status: Open  |  Priority: High  |  Due: 15 Mar     │   │
│ │ Days remaining: 3                                   │   │
│ │ Action: [Update] [Close] [View History]             │   │
│ └─────────────────────────────────────────────────────┘   │
│                                                              │
│ [+ Create New Issue]                                       │
│                                                              │
└──────────────────────────────────────────────────────────────┘

┌─ PROJECT NOTES ──────────────────────────────────────────────┐
│                                                              │
│ Last updated: 5 Mar 2026 by Gelomoy                        │
│                                                              │
│ ┌─────────────────────────────────────────────────────┐   │
│ │ - Follow up with kontraktor re: PPE issue           │   │
│ │ - Site visit scheduled 10 Mar                       │   │
│ │ - HSSE Lokasi mentions potential delay in WIP data  │   │
│ │ - Check BA Commissioning status next week           │   │
│ │                                                     │   │
│ └─────────────────────────────────────────────────────┘   │
│                                                              │
│ [Edit Notes] [View History]                                │
│                                                              │
└──────────────────────────────────────────────────────────────┘
```

### 9.3 Email Reminder Template

```
FROM: CSMS Dashboard <no-reply@csms-dashboard.local>
TO: kontraktor@ptabc.com, budi.santoso@ptabc.com
CC: manager@company.com, hsse.region@company.com
SUBJECT: [REMINDER] Evidence KPI Report Due - PRJ-001 Pembangunan Gedung A

---

Yth. Bapak/Ibu,

Ini adalah automated reminder dari CSMS Monitoring Dashboard.

PROJECT DETAILS:
─────────────────────────────────────────
Project Code    : PRJ-001
Project Name    : Pembangunan Gedung A
Location        : Jakarta
Contractor      : PT ABC

DOCUMENT REQUIRED:
─────────────────────────────────────────
Document Type   : Evidence KPI Report (Mar 2026)
Deadline        : 15 Mar 2026
Days Remaining  : 2 days

WHAT TO SUBMIT:
─────────────────────────────────────────
Laporan Evidence KPI untuk bulan Maret 2026, including:
- Findings dari MWT, PEKA, Audit, HSSE Meeting
- Safety metrics dan leading indicators
- Laporan Tindak Lanjut Temuan (jika ada)

HOW TO SUBMIT:
─────────────────────────────────────────
Email to: supervisor@company.com
Subject: [PRJ-001] Evidence KPI - Mar 2026
Attachment: Document file

IMPORTANT NOTES:
─────────────────────────────────────────
- Submission deadline: 15 Mar 2026 (2 days)
- Late submission will impact WIP Assessment timeline
- If you have questions, contact PIC HSSE: Rinto (0812-xxxx-xxxx)

---

Terima kasih,
CSMS Monitoring Dashboard
Automated by: Gelomoy (CSMS Project Supervisor)

[This is an automated message. Do not reply to this email.]
```

---

## 10. IMPLEMENTATION NOTES & RISKS

### 10.1 Technical Considerations

```
DATABASE STRUCTURE:
├─ Projects table (master data, status, dates)
├─ Documents table (tracking submissions)
├─ Findings table (temuan with status workflow)
├─ CSMS_Issues table (admin-level issues)
├─ WIP_Assessment table (form data, approval status)
├─ Final_Evaluation table (form data, approval status)
├─ Project_Notes table (free-text notes with history)
├─ Email_Log table (audit trail of sent reminders)
└─ Notifications table (dashboard notifications state)

AUTO-CALCULATIONS:
├─ Tanggal End MPL: Start + Durasi - 1
├─ WIP Assessment dates: Based on Start Pekerjaan Lokasi
├─ Final Evaluation date: End MPL + 1
├─ Leading Indicator: (Submissions on-time) / (Expected) × 100%
└─ Days remaining: (Deadline - Today)

NOTIFICATIONS:
├─ Cron job to check deadlines daily & trigger reminders
├─ Dashboard to show persistent notifications (until marked done)
├─ Email service to send automated reminders
└─ WhatsApp integration: Optional in V2

VALIDATION:
├─ Date logic: End >= Start
├─ Mandatory fields: Cannot create project without master data
├─ Status workflow: Prevent invalid status transitions
└─ Data integrity: Prevent deletion of projects with active assessments
```

### 10.2 Risk Assessment

| Risk | Probability | Impact | Mitigation |
|------|-------------|--------|-----------|
| **HSSE Lokasi still delays despite reminders** | HIGH | HIGH | Dashboard provides visibility; Establish clear SLA with HSSE Region; Consider escalation protocol |
| **User forgets to mark notifications as done** | MEDIUM | LOW | Notifications auto-clear after X days; Or require action to clear |
| **Email reminders sent multiple times** | MEDIUM | MEDIUM | Deduplication logic; Check email log before sending |
| **WIP Assessment schedule disrupted by project pause** | MEDIUM | MEDIUM | Clear logic for pause/resume; Manual override capability |
| **Temuan status out of sync with actual documents** | MEDIUM | MEDIUM | Integrate HSSE signature verification; Clear instructions for updating status |
| **Leading Indicator doesn't reflect quality** | LOW | MEDIUM | Add quality scoring in V2; Document current KPI limitations |
| **CSMS Issues become cluttered/unmaintained** | LOW | LOW | Regular cleanup; Archive old issues; Define creation criteria |

### 10.3 Success Metrics (Post-MVP)

```
✓ WIP Assessments never missed (currently every month)
✓ Average time to identify missing documents: < 2 days
✓ Finding closure rate: > 90%
✓ CSMS Issues closure rate: > 80%
✓ Email reminder open rate: Track via survey
✓ User satisfaction: Admin finds dashboard reduces manual tracking time by 80%+
```

### 10.4 Assumptions & Constraints

```
ASSUMPTIONS:
✓ User is single person - no role-based access needed
✓ ~30 projects is manageable scope for MVP
✓ Projects completed after Final Evaluation can be archived
✓ HSSE Lokasi will eventually respond to reminders (visibility helps)
✓ No integration with external systems (email, contractor portal) in MVP
✓ Manual data entry for MPL details (no system integration)
✓ Project pause/resume is exception, not norm

CONSTRAINTS:
✓ WhatsApp integration out of scope (requires API & external service)
✓ HSSE Lokasi portal out of scope (V2 feature)
✓ Advanced analytics/reporting out of scope (V2)
✓ No integration with existing contractors' systems
✓ Single language (Indonesian) for now
✓ Desktop-first design (mobile responsive optional)
```

---

## CONCLUSION

This comprehensive dashboard **addresses all 5 major pain points** identified during discovery:

1. ✅ WIP Assessment never missed → Persistent 2-week reminders
2. ✅ HSSE Lokasi delays → Centralized visibility + 2-week reminders
3. ✅ Temuan tracking missing → Dedicated finding tracker with status workflow
4. ✅ Unknown submission status → Centralized document tracker
5. ✅ CSMS Issues undocumented → Dedicated issues module

The **MVP scope is focused & achievable** - concentrating on visibility, automation, and persistence for the single supervisor user. Future V2 features (HSSE Lokasi portal, advanced reporting) can be added based on MVP learnings.

**Next Phase:** Move to wireframe refinement, then technical design & development.

---

*Document prepared by: Product Analyst (Discovery & Requirements Phase)*  
*Date: 9 May 2026*  
*Status: READY FOR MVP DESIGN APPROVAL*
