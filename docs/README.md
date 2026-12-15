# Documentation

This directory contains the technical documentation supplied with the project, organized by
topic. Some documents are historical records from the upstream project and may describe older
implementations, team assignments, test results, or local machine paths.

## Where to start

| Goal | Read |
|---|---|
| Understand project structure and provenance | [Project origin](PROJECT_ORIGIN.md) |
| Understand architecture | [System architecture](01-architecture/SYSTEM_ARCHITECTURE.md) |
| Understand data and metrics | [Analytics specification](02-data-and-analytics/PROJECT_ANALYTICS_SPEC.md) |
| Configure CVAT/GitHub integration | [Integration guide](03-integrations/README.md) |
| Configure automation | [Deployment and workflow](04-devops-automation/DEPLOYMENT_AND_WORKFLOW.md) |
| Understand tests | [Testing specification](06-testing/TESTING_SPECIFICATION_AND_REPORTS.md) |
| Browse historical project reports | [`../reports/`](../reports/) |

## Documentation status

The supplied Markdown files have not all been revalidated against the current code. Treat
historical dates, test counts, benchmark claims, task IDs, personal names, local paths, and
acceptance statements as source-project records—not as claims about the current maintainer or
the current state of this copy.

When updating a document:

1. State the code version or commit it describes.
2. Separate verified behavior from planned work.
3. Include reproducible commands for test results.
4. Replace machine-specific paths with repository-relative paths.
5. Remove credentials and private dataset details.
6. Keep upstream attribution where the content or implementation is inherited.

## Directory map

- `01-architecture/` — architecture and workflows.
- `02-data-and-analytics/` — metrics, data models, and report specifications.
- `03-integrations/` — CVAT and GitHub integration.
- `04-devops-automation/` — deployment and scheduled workflows.
- `05-project-management/` — historical planning and responsibility records.
- `06-testing/` — test specifications and historical test reports.
- `07-pitch-deck/` — presentation material.
- `08-video-demo/` — demonstration script.
