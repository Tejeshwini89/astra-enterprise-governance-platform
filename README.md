# ASTRA — AI-Powered Engineering Intelligence Platform

ASTRA is a custom scoped ServiceNow application that demonstrates an automated engineering-quality assessment workflow. It registers applications, creates quality scans, generates categorized findings, calculates a weighted quality score, produces remediation recommendations, and presents portfolio-level metrics through a Platform Analytics dashboard.

> **Implementation note:** The current assessment engine is a deterministic, rule-based demonstration. It does not yet inspect actual application source code, scan ServiceNow configuration comprehensively, or use a trained AI model. Deeper technical analysis and AI-assisted assessment are future enhancements.

## Project at a glance

- **Platform:** ServiceNow
- **Application:** Astra
- **Scope:** `x_2187956_astra`
- **Instance used for validation:** Personal Developer Instance (PDI)
- **Automation:** Flow Designer / Workflow Studio and an After Insert Business Rule
- **Server-side logic:** JavaScript, GlideRecord, Script Includes
- **Analytics:** ServiceNow Platform Analytics
- **Source control:** GitHub

## Problem statement

Engineering quality information can be fragmented across application records, issue trackers, spreadsheets, and manual reviews. ASTRA demonstrates how a ServiceNow scoped application can connect application registration with a repeatable quality-assessment and remediation workflow.

The platform organizes assessment information across five dimensions:

- Security
- Performance
- Configuration
- Maintainability
- Best Practice

## Current implemented workflow

```mermaid
flowchart TD
    A[Application record created] --> B[Record-triggered Flow]
    B --> C[Create Quality Scan record]
    C --> D[After Insert Business Rule]
    D --> E[QualityScanEngine Script Include]
    E --> F[Generate five categorized Findings]
    E --> G[Calculate weighted score]
    F --> H[RecommendationEngine Script Include]
    H --> I[Create Recommendations]
    G --> J[Update Quality Scan score and status]
    I --> K[Quality Intelligence Dashboard]
    J --> K
```

1. An administrator creates an Application record.
2. The **Create Initial Quality Scan** Flow is triggered by the Application-created event.
3. The Flow creates an associated Quality Scan record.
4. The **ASTRA Automatic Quality Analysis** After Insert Business Rule on the Quality Scan table invokes the server-side assessment logic.
5. `QualityScanEngine` creates five demonstration findings, calculates a weighted score, and updates the Quality Scan status to Completed.
6. The Business Rule retrieves the findings and invokes `RecommendationEngine` for each one.
7. The dashboard visualizations display the resulting scan, finding, and recommendation data.

## ServiceNow data model

The scoped application contains five custom tables:

| Table | Purpose |
|---|---|
| Application — `x_2187956_astra_application` | Registers applications and optionally associates them with a project |
| Project — `x_2187956_astra_project` | Groups related applications |
| Quality Scan — `x_2187956_astra_quality_scan` | Stores scan name, application reference, score, date, and status |
| Finding — `x_2187956_astra_finding` | Stores findings linked to a Quality Scan, including category, severity, and status |
| Recommendation — `x_2187956_astra_recommendation` | Stores remediation guidance linked to a Finding, including priority and status |

### Relationship overview

- Project → Application: one-to-many reference relationship where an application may be associated with a project.
- Application → Quality Scan: one-to-many.
- Quality Scan → Finding: one-to-many.
- Finding → Recommendation: one-to-many.

## Server-side components

### QualityScanEngine

A scoped Script Include that:

- Retrieves the Quality Scan record and its associated Application.
- Creates five illustrative findings, one for each assessment category.
- Assigns a severity to each finding.
- Calculates a weighted score using the category weights and severity deductions.
- Updates the Quality Scan's overall score and completion status.

### RecommendationEngine

A scoped Script Include that:

- Retrieves a Finding.
- Reads its category and severity.
- Selects category-specific remediation guidance.
- Adds urgency guidance for Critical or High severity findings.
- Creates a Recommendation linked to the source Finding.

### Business Rule: ASTRA Automatic Quality Analysis

An **After Insert** Business Rule on the Quality Scan table. It calls `QualityScanEngine`, retrieves findings for the scan, and calls `RecommendationEngine` for each finding. Failures are written to ServiceNow server-side logs.

### Flow: Create Initial Quality Scan

A record-triggered Flow on the Application table. Its trigger is **Created**; its action creates a Quality Scan associated with the triggering Application.

## Weighted scoring model

The current demonstration uses the following category weights:

| Category | Weight |
|---|---:|
| Security | 30 |
| Performance | 20 |
| Configuration | 15 |
| Maintainability | 20 |
| Best Practice | 15 |
| **Total** | **100** |

Severity-based deductions applied to each category's weight:

| Severity | Deduction |
|---|---:|
| Critical | 100% of category weight |
| High | 60% of category weight |
| Medium | 30% of category weight |
| Low | 10% of category weight |

The score is calculated by subtracting the deductions from 100 and flooring the result at zero. This is a deterministic demonstration model, not a validated industry risk or compliance score.

## Quality Intelligence Dashboard

The ASTRA Quality Intelligence Dashboard is built in ServiceNow Platform Analytics and currently contains five visualizations:

1. **Average Quality Score** — average of the Overall Score field on Quality Scan records.
2. **Applications Scanned** — count of Application records (the current visualization counts registered applications; it is not a distinct count of applications with completed scans).
3. **Findings by Severity** — count of Finding records grouped by Severity.
4. **Findings by Category** — count of Finding records grouped by Category.
5. **Recommendations by Priority** — count of Recommendation records grouped by Priority.

## Validation performed

The rebuilt application was validated in a ServiceNow PDI with an end-to-end record-creation test:

- Creating an Application triggered the Flow.
- The Flow created an associated Quality Scan.
- The After Insert Business Rule executed the assessment logic.
- The scan was updated with a calculated score and Completed status.
- Five Findings were generated for the scan.
- Five Recommendations were generated for those findings.
- The dashboard reflected the newly created records.

Observed scan scores during the validation sessions included 68 and 69. The exact score depends on the configured demonstration findings and severity deductions.

These tests validate the current configured workflow in the development instance. They do not constitute production-scale, security, performance, or comprehensive code-analysis testing.

## Technology and ServiceNow concepts

- ServiceNow scoped application development
- App Engine Studio / ServiceNow Studio
- Custom tables, dictionary fields, references, and related lists
- Flow Designer / Workflow Studio
- Record-triggered automation
- After Insert Business Rules
- Script Includes and server-side JavaScript
- GlideRecord
- ServiceNow Platform Analytics
- GitHub source control

## Repository structure

```text
astra-enterprise-governance-platform/
├── 864d54b02fee43104046f3807fa4e33f/  # ServiceNow-generated application export
├── docs/
│   ├── ARCHITECTURE.md
│   ├── DEMO_GUIDE.md
│   └── TESTING.md
├── README.md
└── sn_source_control.properties
```

The ServiceNow-generated export folder and `sn_source_control.properties` are maintained for ServiceNow source-control integration. The live PDI is the current reference for the rebuilt configuration; the export should be refreshed from that instance when a new source-control commit is captured.

## Future enhancements

The following are planned improvements, not claims about current functionality:

1. **Duplicate prevention and stronger error handling** — make scan, finding, and recommendation generation safely repeatable; improve transaction and failure handling.
2. **Permissions and access controls review** — verify role design and table/record ACL behaviour for intended user personas.
3. **Form and user-experience refinement** — improve forms, list layouts, navigation, and feedback.
4. **Deeper engineering analysis** — inspect real application configuration and source artefacts using explicit, explainable rules.
5. **AI-assisted analysis** — explore AI-supported finding classification and recommendation drafting after a reliable evidence-based analysis layer exists.
6. **Historical trend reporting** — compare scores and findings across scans over time.

## Author

**Tejeshwini Walikar**

- ServiceNow Certified System Administrator (CSA)
- ServiceNow Certified Application Developer (CAD)
- B.Tech — Artificial Intelligence & Robotics

ASTRA is a ServiceNow engineering project demonstrating how scoped application development, server-side scripting, workflow automation, and analytics can be combined into an application-quality governance workflow.
