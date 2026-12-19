# ASTRA Testing and Validation

## Test scope

The tests below validate the current ServiceNow PDI implementation and the end-to-end record-driven workflow. They are development-instance functional checks, not production certification.

## End-to-end validation

| Step | Test | Expected result | Observed result |
|---|---|---|---|
| 1 | Create a new Application | Application record is saved | Passed |
| 2 | Application-created Flow trigger | Flow starts for the new Application | Passed |
| 3 | Flow Create Record action | Associated Initial Quality Scan is created | Passed |
| 4 | After Insert Business Rule | Assessment logic executes on the new Quality Scan | Passed |
| 5 | QualityScanEngine | Five categorized Findings are inserted | Passed |
| 6 | Weighted scoring | Overall Score is populated | Passed |
| 7 | Scan completion | Quality Scan status becomes Completed | Passed |
| 8 | RecommendationEngine | Five Recommendations are inserted for the five Findings | Passed |
| 9 | Dashboard refresh | Dashboard visualizations reflect new records | Passed |

## Observed validation records

During the rebuilt PDI validation, observed examples included:

| Quality Scan | Overall Score | Status | Findings | Recommendations |
|---|---:|---|---:|---:|
| QSC0001001 | 68 | Completed | 5 | 5 |
| QSC0001002 | 69 | Completed | 5 | 5 |

A subsequent fresh Application test was also used to verify the automatic trigger and dashboard updates. The exact score is determined by the configured demonstration finding severities and weights.

## Dashboard checks

The following visualizations were configured and checked:

- Average Quality Score
- Applications Scanned
- Findings by Severity
- Findings by Category
- Recommendations by Priority

The Applications Scanned visualization currently counts Application records. It is not a distinct count of applications with a completed scan.

## Known limitations and future test work

The following have not been established as completed capabilities and should be tested or implemented in a later iteration:

1. **Duplicate prevention:** Re-running assessment or recommendation logic may create duplicate records. Add idempotency checks and test repeated execution.
2. **Error handling:** Test missing references, failed inserts, invalid choice values, and partial execution failures.
3. **Permissions:** Verify application roles, table ACLs, record access, and least-privilege behaviour with non-admin users.
4. **Input validation:** Test missing or invalid Application fields and optional Project references.
5. **Scale and performance:** Test larger record volumes and query performance.
6. **Real engineering analysis:** Validate any future rules against actual ServiceNow application metadata or source artefacts before presenting findings as detected defects.

## Test conclusion

The current PDI implementation successfully demonstrated the primary automated lifecycle: Application creation → Quality Scan creation → Findings and score generation → Recommendation creation → dashboard update.

The conclusion is limited to the configured rule-based demonstration workflow and the development-instance tests described above.
