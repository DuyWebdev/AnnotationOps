# Documentation

This index is the entry point for the repository's technical and operational documentation.

> [!NOTE]
> The repository includes material from different development stages. Some documents are inherited historical records and may contain older implementation descriptions, example identifiers, dates, metrics, or team-specific context. Verify a document against the current source before treating it as an implementation guarantee. See [Project origin](PROJECT_ORIGIN.md).

## Recommended reading order

| Step | Goal | Document |
|---:|---|---|
| 1 | Understand provenance, attribution, and reuse constraints | [Project origin](PROJECT_ORIGIN.md) |
| 2 | Understand the system's intended architecture | [System architecture](01-architecture/SYSTEM_ARCHITECTURE.md) |
| 3 | Understand the documented workflows | [Workflow diagrams](01-architecture/WORKFLOWS.md) |
| 4 | Run the documented CVAT/GitHub integration | [Integration guide](03-integrations/README.md) |
| 5 | Understand the normalized output fields | [Data contract](03-integrations/DATA_CONTRACT.md) |
| 6 | Review metrics and report design | [Analytics specification](02-data-and-analytics/PROJECT_ANALYTICS_SPEC.md) |
| 7 | Review current known gaps and handoff notes | [Integration handoff](03-integrations/HANDOFF.md) |

## By topic

### Architecture

- [System architecture](01-architecture/SYSTEM_ARCHITECTURE.md)
- [Workflow diagrams](01-architecture/WORKFLOWS.md)
- [Hybrid Power BI architecture](01-architecture/HYBRID_POWERBI_ARCHITECTURE.md)

### Data and analytics

- [Project analytics specification](02-data-and-analytics/PROJECT_ANALYTICS_SPEC.md)
- [Metrics ETL technical documentation](02-data-and-analytics/METRICS_ETL_PROCESSORS_TECH_DOC.md)
- [Report template specification](02-data-and-analytics/REPORT_TEMPLATE_SPEC.md)
- [Mentor report sample](02-data-and-analytics/MENTOR_REPORT_SAMPLE.md)

### Integrations

- [CVAT/GitHub integration overview and setup](03-integrations/README.md)
- [CVAT integration reference](03-integrations/CVAT_INTEGRATION_GUIDE.md)
- [Data contract](03-integrations/DATA_CONTRACT.md)
- [Handoff and known gaps](03-integrations/HANDOFF.md)

### Operations and delivery

- [Power BI documentation](../powerbi/README.md)
- [Project workflows](01-architecture/WORKFLOWS.md)

## Documentation quality rules

When changing documentation:

1. Identify the code path, module, or commit the document describes.
2. Label features as implemented, partially implemented, or planned where that distinction matters.
3. Separate observed behavior from design proposals and future work.
4. Include commands that can be reproduced from a clean checkout.
5. State prerequisites, required permissions, and expected outputs.
6. Never include credentials, private snapshots, personal information, or unredacted production logs.
7. Preserve attribution for inherited material and do not imply ownership of work you did not create.

Historical documents should not be silently rewritten to make the current project appear more complete. Correct them with a dated clarification or keep them clearly marked as historical.
