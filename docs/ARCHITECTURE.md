# ASTRA Technical Architecture

## 1. Architecture summary

ASTRA is a scoped ServiceNow application. The current implementation separates record-triggered process orchestration from server-side assessment and recommendation logic.

- **Flow Designer** reacts to Application creation and creates the initial Quality Scan.
- **Business Rule** reacts to Quality Scan insertion and orchestrates the two Script Includes.
- **QualityScanEngine** creates demonstration findings and calculates a score.
- **RecommendationEngine** creates category-specific remediation recommendations.
- **Platform Analytics** presents aggregate information from the custom tables.

## 2. Component diagram

```mermaid
flowchart TB
    subgraph UI[ServiceNow user interface]
      U[Administrator / developer]
      APP[Application form]
      DASH[ASTRA Quality Intelligence Dashboard]
    end

    subgraph DATA[ASTRA scoped data model]
      P[(Project)]
      A[(Application)]
      Q[(Quality Scan)]
      F[(Finding)]
      R[(Recommendation)]
    end

    subgraph AUTO[Automation and server-side logic]
      FLOW[Create Initial Quality Scan Flow]
      BR[ASTRA Automatic Quality Analysis<br/>After Insert Business Rule]
      QSE[QualityScanEngine Script Include]
      RE[RecommendationEngine Script Include]
    end

    U --> APP
    APP --> A
    P -. optional reference .-> A
    A --> FLOW
    FLOW -->|Create associated scan| Q
    Q --> BR
    BR --> QSE
    QSE -->|Insert findings| F
    QSE -->|Update score and status| Q
    BR --> RE
    F -->|Read each finding| RE
    RE -->|Insert recommendation| R
    A --> DASH
    Q --> DASH
    F --> DASH
    R --> DASH
```

## 3. Record lifecycle

```mermaid
sequenceDiagram
    actor Admin
    participant App as Application table
    participant Flow as Record-triggered Flow
    participant Scan as Quality Scan table
    participant BR as After Insert Business Rule
    participant QSE as QualityScanEngine
    participant RE as RecommendationEngine
    participant Analytics as Platform Analytics

    Admin->>App: Create Application
    App-->>Flow: Created event
    Flow->>Scan: Insert Initial Quality Scan
    Scan-->>BR: After Insert
    BR->>QSE: runScan(qualityScanId)
    QSE->>Scan: Read scan and application
    QSE->>Scan: Insert five category findings
    QSE->>Scan: Update score and status
    QSE-->>BR: Return scan result
    loop Each finding for this scan
      BR->>RE: generateForFinding(findingId)
      RE->>RE: Select category guidance
      RE->>RE: Apply severity urgency text
      RE->>Recs: Insert Recommendation
    end
    Analytics->>Scan: Aggregate scan scores
    Analytics->>App: Count applications
    Analytics->>RE: Aggregate recommendation records
    Analytics->>Findings: Aggregate finding records\n    Analytics->>Recs: Aggregate recommendation records
```

## 4. Data model and references

| Parent / source | Child / target | Relationship | Purpose |
|---|---|---|---|
| Project | Application | One-to-many | Group applications under a project |
| Application | Quality Scan | One-to-many | Keep each scan associated with its application |
| Quality Scan | Finding | One-to-many | Trace findings to the scan that generated them |
| Finding | Recommendation | One-to-many | Trace remediation guidance to its finding |

### Custom table names

| Table | Scoped table name |
|---|---|
| Application | `x_2187956_astra_application` |
| Project | `x_2187956_astra_project` |
| Quality Scan | `x_2187956_astra_quality_scan` |
| Finding | `x_2187956_astra_finding` |
| Recommendation | `x_2187956_astra_recommendation` |

## 5. Flow configuration

**Flow name:** Create Initial Quality Scan

- Trigger type: Record
- Table: Application (`x_2187956_astra_application`)
- Trigger condition: Created
- Action: Create Record
- Target table: Quality Scan (`x_2187956_astra_quality_scan`)
- Scan name: Initial Quality Scan
- Application reference: triggering Application record

The Flow's responsibility is to create and associate the Quality Scan. The After Insert Business Rule performs the subsequent assessment and recommendation orchestration.

## 6. Business Rule configuration

**Name:** ASTRA Automatic Quality Analysis

- Table: Quality Scan
- When: After
- Insert: enabled
- Update: disabled
- Advanced: enabled
- Active: enabled

Execution outline:

1. Instantiate `x_2187956_astra.QualityScanEngine`.
2. Call `runScan(current.getUniqueValue())`.
3. If the scan engine reports failure, write an error to the ServiceNow system log and stop.
4. Query Finding records whose `quality_scan` reference matches the current scan.
5. Instantiate `x_2187956_astra.RecommendationEngine`.
6. Call `generateForFinding()` for each matching finding.
7. Log recommendation failures and completion.

## 7. QualityScanEngine scoring

The current demonstration creates one finding in each category and uses these weights:

| Category | Weight |
|---|---:|
| Security | 30 |
| Performance | 20 |
| Configuration | 15 |
| Maintainability | 20 |
| Best Practice | 15 |
| **Total** | **100** |

For each finding, the engine deducts a proportion of the category weight according to severity:

| Severity | Deduction fraction |
|---|---:|
| Critical | 1.00 |
| High | 0.60 |
| Medium | 0.30 |
| Low | 0.10 |

Conceptually:

`Score = max(0, 100 - sum(categoryWeight × severityDeduction))`

The implementation rounds the resulting score to an integer. The score is deterministic for a given set of generated categories and severities. It is an illustrative engineering-quality score, not a certified risk rating.

## 8. RecommendationEngine

The engine reads the Finding's category and severity, chooses category-specific remediation text, appends an urgency sentence for Critical or High severity, and inserts a Recommendation.

The current recommendation record stores:
- Finding reference
- Recommendation title (the generated remediation guidance)
- Priority (mapped from the finding severity)
- Status (initially `open`)

## 9. Dashboard data sources

| Visualization | Source table | Aggregation |
|---|---|---|
| Average Quality Score | Quality Scan | Average of Overall Score |
| Applications Scanned | Application | Count of records |
| Findings by Severity | Finding | Count grouped by Severity |
| Findings by Category | Finding | Count grouped by Category |
| Recommendations by Priority | Recommendation | Count grouped by Priority |

**Metric clarification:** The current Applications Scanned visualization is configured as a count of Application records. It should be interpreted as registered application count, not a distinct count of applications with completed scans.

## 10. Current boundaries

The current version demonstrates a complete record-driven workflow. It does not yet:
- Inspect arbitrary application source code or configuration to discover real defects.
- Use a trained machine-learning model or generative AI model in the scan path.
- Guarantee idempotent re-execution; duplicate prevention is a planned enhancement.
- Represent a production security review or validated compliance assessment.

See [TESTING.md](TESTING.md) and [DEMO_GUIDE.md](DEMO_GUIDE.md) for validation evidence and the demonstration walkthrough.
