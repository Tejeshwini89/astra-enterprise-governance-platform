# ASTRA — Enterprise Application Governance Platform

**ASTRA (Application, Service & Technical Risk Analyzer)** is a custom scoped ServiceNow application for assessing enterprise applications, calculating a governance quality score, tracking findings, and generating remediation recommendations through an automated workflow.

> Built on ServiceNow App Engine Studio / Studio as a practical enterprise-governance engineering project.

---

## 🎯 Problem Statement

Enterprise applications need continuous governance across security, performance, configuration, maintainability, and development best practices. In many environments, assessment results are scattered across spreadsheets, tickets, and manual reviews.

ASTRA brings the governance lifecycle into one connected ServiceNow application:

```text
Project
   ↓
Application
   ↓
Quality Scan
   ↓
Findings
   ↓
Recommendations
```

The goal is to make application quality **structured, traceable, repeatable, and actionable**.

---

## 🚀 Current Capabilities

### 1. Enterprise Governance Data Model

ASTRA contains five core custom tables:

| Table | Purpose |
|---|---|
| **Project** | Groups enterprise applications into projects |
| **Application** | Registers applications and associates them with projects |
| **Quality Scan** | Stores governance assessment results and overall score |
| **Finding** | Stores governance issues identified during a scan |
| **Recommendation** | Stores remediation actions linked to findings |

Reference relationships provide end-to-end traceability from a project to its recommended remediation.

### 2. Automated Quality Scan Creation

When a new Application is created, the **Create Initial Quality Scan** Flow automatically creates its initial Quality Scan.

The scan date is populated dynamically from the Flow trigger rather than using a hardcoded timestamp.

### 3. Quality Scan Engine

The `QualityScanEngine` Script Include executes the governance assessment server-side.

It:

- Retrieves the Quality Scan record
- Evaluates governance criteria
- Calculates a deterministic weighted governance score
- Stores the overall score
- Creates findings across governance categories
- Prevents duplicate findings for the same scan
- Marks the scan as `Completed` or `Failed`
- Logs execution failures through ServiceNow server-side logging

Current governance categories:

- **Security** — 30%
- **Performance** — 20%
- **Configuration** — 15%
- **Maintainability** — 20%
- **Best Practice** — 15%

The scoring approach is intentionally deterministic and reproducible so the same application metadata produces a predictable result.

### 4. Recommendation Engine

The `RecommendationEngine` Script Include converts findings into actionable recommendations.

It:

- Reads findings belonging to a Quality Scan
- Prevents duplicate recommendations for the same finding
- Generates category-specific remediation guidance
- Maps finding severity to recommendation priority
- Links every recommendation back to its source finding
- Creates recommendations with an initial `Pending` status

### 5. End-to-End Flow Automation

The primary Flow is:

```text
Application Created
       ↓
Create Quality Scan Record
       ↓
Run Quality Scan Engine
       ↓
Generate Recommendations
```

This allows the governance assessment lifecycle to execute automatically after application registration.

### 6. Executive Quality Dashboard

ASTRA includes a **Quality Intelligence Dashboard** with KPI-style metrics for:

- Applications
- Open Findings
- Critical Findings
- Overall Quality Score
- Open Recommendations

The dashboard provides an executive-level view of the current governance state of the application portfolio.

---

## 🧠 Server-Side Architecture

ASTRA separates orchestration from governance logic:

```text
ServiceNow Flow Designer
        │
        ├── Create Quality Scan
        │
        ├── Run Quality Scan Engine Action
        │          │
        │          └── QualityScanEngine
        │
        └── Generate Recommendations Action
                   │
                   └── RecommendationEngine
```

### Why this architecture?

- **Flow Designer** handles process orchestration.
- **Scripted Actions** provide a clean Flow-to-server-code boundary.
- **Script Includes** encapsulate reusable governance logic.
- **Custom tables** persist governance state and maintain relationships.
- **Related lists** provide record-level traceability.
- **Dashboard components** expose portfolio-level metrics.

This keeps business logic out of the Flow where possible and makes the engines independently testable and reusable.

---

## 🔐 Security & Platform Design

ASTRA is implemented as a custom scoped application and uses ServiceNow platform security concepts including:

- Scoped application architecture
- Application roles
- Access Controls (ACLs)
- Reference relationships
- Choice fields
- Server-side GlideRecord operations

The application is designed around ServiceNow-native configuration and scripting rather than an external application stack.

---

## 🧪 Verified End-to-End Test

A controlled regression test was successfully completed after the governance engine upgrade.

Example successful execution:

```text
Application Created
        ↓
Quality Scan automatically created
        ↓
Overall Score = 100
        ↓
Status = Completed
        ↓
5 Findings created
        ↓
5 Recommendations generated
```

The Quality Scan also received a dynamically populated scan timestamp matching the application creation workflow.

Duplicate-protection behavior has also been tested for findings and recommendations so rerunning the relevant logic does not create duplicate records for the same scan/finding.

---

## 🛠️ Technology Stack

- **Platform:** ServiceNow
- **Application Development:** App Engine Studio, ServiceNow Studio
- **Automation:** Flow Designer
- **Server-side scripting:** JavaScript / ServiceNow Script Includes
- **Database:** ServiceNow custom tables
- **Security:** ServiceNow ACLs and application roles
- **Reporting:** ServiceNow UI Builder / dashboard components
- **Source Control:** GitHub

---

## 📂 Repository Structure

The repository contains the ServiceNow application export and supporting project documentation.

```text
astra-enterprise-governance-platform/
│
├── 864d54b02fee43104046f3807fa4e33f/
│   ├── sys_app_*.xml
│   ├── dictionary/
│   ├── update/
│   ├── author_elective_update/
│   └── checksum
│
└── README.md
```

> **Note:** The live ServiceNow PDI is the source of truth for the latest application configuration. The repository contains the ServiceNow application export maintained through source control.

---

## 📈 Project Evolution

ASTRA was developed incrementally:

1. Application foundation
2. Relational governance data model
3. Reference relationships and related lists
4. Security and application roles
5. Automated Quality Scan creation
6. Server-side Quality Scan Engine
7. Automated Finding generation
8. Recommendation Engine
9. End-to-end Flow orchestration
10. Quality Intelligence Dashboard
11. Deterministic governance scoring and regression validation

The project evolved from a basic ServiceNow data model into a working governance workflow with server-side engineering and executive reporting.

---

## 🔮 Future Enhancements

Potential next iterations include:

- Configurable governance-rule records instead of hardcoded assessment rules
- More granular technical governance checks
- Scheduled portfolio-wide governance scans
- Technical debt tracking
- Trend analysis across historical scans
- Approval/remediation workflows
- Integration with external engineering or code-quality systems
- AI-assisted finding analysis and recommendation generation

These are intentionally future enhancements; the current version focuses on a reliable ServiceNow-native governance workflow.

---

## 🎓 Learning Outcomes

Building ASTRA provided practical experience with:

- ServiceNow scoped application development
- Relational data modeling
- Reference fields and related lists
- Flow Designer automation
- Scripted Actions
- Script Includes and server-side JavaScript
- GlideRecord
- Business Rules and execution control
- ACLs and application security
- Deterministic scoring logic
- Duplicate-prevention patterns
- UI Builder/dashboard configuration
- GitHub source control
- End-to-end ServiceNow testing and troubleshooting

---

## 👩‍💻 Author

**Tejeshwini Walikar**

- ServiceNow Certified System Administrator (CSA)
- ServiceNow Certified Application Developer (CAD)
- B.Tech — Artificial Intelligence & Robotics

ASTRA is a practical engineering project demonstrating how ServiceNow can be used to build an enterprise application governance platform rather than a simple CRUD application.
