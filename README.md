# Graduation-Project
# 📊 BPAP — Blistering Production Analytics Platform

<p align="center">
  <b>A production data analytics platform for the Blistering department at JOSWE Pharmaceutical</b><br>
  Graduation Project — Yarmouk University, Faculty of Information Technology and Computer Science, IT Department<br>
  In cooperation with <b>JOSWE Pharmaceutical Company</b> — 2025/2026
</p>

---

## 📌 Overview

JOSWE Pharmaceutical currently relies on manual **Excel** spreadsheets to track daily output, machine downtime, defect rates, and batch yields across six production rooms (**B1, B3, B4, B5, B6, B7**). Over time, this manual approach has led to:

- Accumulated formula errors (`#REF!`, `#DIV/0!`, `#VALUE!`, `#N/A`)
- Inconsistent data formats
- **Silent logical errors** that produce incorrect results without triggering any visible Excel error indicator

**BPAP** is a structured data analytics and quality-improvement solution that transitions raw Excel data into a centralized **Microsoft SQL Server** database, focusing on improving data integrity through systematic cleaning, validation, and error correction — while delivering actionable insights through an interactive dashboard and a controlled data-entry interface.

> ⚠️ The system is designed as a **supporting analytical/reporting layer**, not a replacement for official GMP records. It does not modify source Excel workbooks and does not integrate with the existing ERP system. It aligns with **ALCOA+** data integrity principles.

---

## 🎯 Project Objectives

| Objective | Description |
|---|---|
| **Enhance Data Integrity** | Clean and standardize data, eliminate formula errors and silent logical errors |
| **Enforce Secure Data Entry** | A web-based UI with strict validation rules to minimize direct interaction with raw Excel cells |
| **Automate Performance Metrics** | Automatically calculate OEE, defect rate, production efficiency, and machine utilization |
| **Centralize Reporting** | A unified BI dashboard (Power BI / Excel) aggregating all departmental KPIs |
| **Ensure Operational Continuity** | Fully document the ETL pipeline for smooth handover to future analysts |

---

## 🧩 Implementation Phases

```
Phase 1 → Audit & Error Repair
Phase 2 → Data Cleaning + ETL + Database Design & Implementation
Phase 3 → Dashboard Construction
Phase 4 → Data Entry UI
```

---

## 🏗️ System Architecture

```
Excel Files (B1–B7)
      │
      ▼
 Data Cleaning ──▶ Validation Rules ──▶ ETL Pipeline
      │                                      │
      │                                      ▼
HTML Data Entry UI ───────────────▶ SQL Server Database
                                              │
                                              ▼
                                     KPI Calculation
                                              │
                                              ▼
                                   Power BI Dashboard
                                              │
                                              ▼
                                  Management Insights
```

### Stakeholders
- **Production Operators** → enter shift production data
- **Data Analysts** → run/configure ETL, review exception logs
- **Managers & Executives** → view dashboards, export reports

---

## 🗄️ Data Model

The `Laila_Production` database is organized into four schemas:

| Schema | Description |
|---|---|
| `shared` | Dimension and bridge tables |
| `blistering` | Fact table for blistering production |
| `etl` | Staging and load-logging tables |
| `coating` | Out of scope for the current BPAP phase |

**Star Schema:**
- `Fact_Production` (central fact table)
- Dimensions: `Dim_Date`, `Dim_Product`, `Dim_Room`, `Dim_Shift`, `Dim_Machine`, `Dim_Batch`, `Dim_Employee`
- Supporting tables: `AuditLog`, `CleaningLog`, `DefectLog`, `DowntimeLog`, `KPIResult`, `etl.LoadLog`

Data sources: 8 Excel workbooks — `B1-2025.xlsx` … `B7-2025.xlsx`

---

## 📐 Calculated KPIs

| KPI | Formula |
|---|---|
| **Production Efficiency** | `Actual Output ÷ Planned Output` |
| **Defect Rate** | `Rejected Units ÷ Total Units` (%) |
| **OEE** | `Availability × Performance × Quality` |
| **Downtime %** | `Downtime Minutes ÷ Scheduled Time` |
| **Achieved %** | Percentage of fully completed batches (DAX) |
| **Idle Time** | `Fixed Hours − Operation Hours` |
| **Total Utilization** | Line utilization measured over 24h, including overtime and night shift |

---

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| **Backend** | Node.js / Express.js (REST API) — a C#/.NET variant is also documented |
| **Database** | Microsoft SQL Server + SSMS |
| **ETL / Staging** | Microsoft Excel + Power Query (M Language) |
| **Frontend (Data Entry UI)** | HTML, CSS, JavaScript |
| **BI & Reporting** | Power BI + DAX |
| **Security** | Helmet, CORS, rate limiting (global + login-specific) |
| **Development Environment** | Visual Studio Code |

### Backend Highlights
- `helmet` for HTTP header hardening
- CORS restricted to an allow-list of origins (`ALLOWED_ORIGINS`)
- Global rate limiting (100 requests/15 min) + strict login rate limiting (10 attempts/15 min)
- Centralized error handling (`errorHandler`) and request logging (`requestLogger`)
- API routes: `/api/auth`, `/api/production`, `/api/dashboard`, `/api/audit`, `/api/export`
- Graceful shutdown of the database connection pool on `SIGTERM` / `SIGINT`

---

## 🖥️ Data Entry UI (System Screens)

1. **Dashboard** — overview: active batches, daily productivity, average cycle time, recent activity, top delays
2. **Session/Batch Info** — shift, day, date, batch number, product name (with auto-filled product code), room number, market
3. **Activity Log** — process code, activity, feeder mode, start/end time, duration, overtime, night shift, quantities (planned/actual/rejected), yield %
4. **Delays & Notes** — auto-generated delay code/group/category, delay cause, downtime duration, additional notes
5. **Review** — final summary for verification and confirmation before submission

---

## ✅ Key Functional Requirements (FRs)

- Import and integrate data from 8 source Excel workbooks while preserving room/shift/batch identifiers
- A documented policy for handling missing values (reject/exclude/flag as "Unspecified")
- Duplicate detection and removal with an auditable log
- Format standardization (date `DD/MM/YYYY`, numeric precision, text casing)
- Strict validation rules on sensitive fields (data type, dropdown lists, value ranges)
- Formula error detection and correction with `IFERROR` protection
- Cross-validation: mass balance, time consistency, range checks, reference checks
- An exportable interactive dashboard (PDF/image) with period-over-period comparison

*(The full list of functional and non-functional requirements is documented in `docs/BPAP-GP-Documentation.pdf`.)*

---

## 📈 Key Non-Functional Requirements

| ID | Requirement | Acceptance Criteria |
|---|---|---|
| NFR-01 | Performance | Dashboard loads within 3 seconds; KPI refresh within 5 seconds |
| NFR-02 | Usability | Shift data entry completed within 10 minutes |
| NFR-03 | Data Integrity | Raw data remains unmodified in a separate layer |
| NFR-04 | Reliability | ETL runs three consecutive times without failure |
| NFR-05 | Scalability | Performance remains stable when scaling from 1 to 3 years of data |
| NFR-06 | Maintainability | A new analyst can understand/modify ETL rules within 60 minutes using documentation alone |

---

## 📁 Suggested Project Structure

```
BPAP/
├── backend/                 # Node.js/Express API
│   ├── routes/               # auth, production, dashboard, audit, export
│   ├── middleware/            # requestLogger, errorHandler
│   ├── config/                 # db.js
│   └── server.js
├── frontend/                 # HTML/CSS/JS - data entry UI
│   ├── dashboard.html
│   ├── session-info.html
│   ├── activity-log.html
│   ├── delays-notes.html
│   └── review.html
├── etl/                       # Power Query M scripts + Excel staging templates
├── database/                  # SQL Server DDL scripts (schemas, tables)
│   ├── shared_schema.sql
│   ├── blistering_schema.sql
│   └── etl_schema.sql
├── dashboard/                  # Power BI files (.pbix) + DAX measures
├── docs/
│   └── BPAP-GP-Documentation.pdf
└── README.md
```

---

## ⚙️ Getting Started (Backend)

```bash
# Install dependencies
npm install

# Set up environment variables
cp .env.example .env
# Edit: DB connection string, ALLOWED_ORIGINS, PORT, RATE_LIMIT_*

# Run the server
npm start
```

Once running, check the health endpoint:
```
GET http://localhost:5000/health
```

---

## 👥 Team

| Name | Student ID |
|---|---|
| **Laila Al-Omari** | 2022903105 |
| **Salsabeel Qura'an** | 2022903114 |
| **Rowa'a Hatamleh** | 2022903100 |
| **Noor Shakhatreh** | 2022903084 |

**Supervisor:** Dr. Alaadeen Al-Hmoud
**In cooperation with:** JOSWE Pharmaceutical Company — Blistering Production Department (special thanks to Data Analyst Owais Almasri)

---

## 📚 References

- [Microsoft SQL Server](https://www.microsoft.com/en-us/sql-server)
- [Power BI](https://app.powerbi.com/)
- [JOSWE Pharmaceutical Company](https://www.joswe.com/en-US)
- [ALCOA+ Data Integrity](https://www.gmp-compliance.org/gmp-news/alcoa-what-does-it-mean)

---

## 📄 License

This project was prepared as an academic graduation requirement at Yarmouk University in cooperation with JOSWE Pharmaceutical Company. The production data used is proprietary to the company and is not published in this repository.
