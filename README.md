# AnnotationOps

**A toolkit for collecting, processing, and reporting annotation-project data.**

Maintained by **DuyWebdev**.

> **Project status:** This repository is an independently maintained working copy derived from
> `nolanminhdinh/auto-annotation-reporter`. The source repository did not include a `LICENSE`
> file when inspected. This documentation update does not grant permission to copy, modify,
> publish, or relicense the original source code. Obtain written permission from the original
> author or replace the inherited code with independently implemented modules before public
> redistribution. See [PROJECT_ORIGIN.md](docs/PROJECT_ORIGIN.md).

## What this repository contains

The supplied codebase combines several areas:

- CVAT and GitHub data collection/integration.
- Python processing and reporting modules.
- SQLite-based data storage and analytics.
- Power BI report assets and setup guides.
- Automated checks and GitHub Actions workflows.
- Technical documentation, sample data, and historical project reports.

The repository contains both a newer reporting pipeline and older integration/Power BI
materials. Do not assume every document describes the same execution path. Start with the
actual entry points and verify the workflow on your machine before using it with production data.

## Repository map

| Path | Purpose |
|---|---|
| `src/` | Main application modules |
| `metrics-etl-processors/` | Metrics processing package and tests |
| `docs/` | Architecture, integration, and operating documentation |
| `powerbi/` | Power BI assets and operating guides |
| `tests/` | Automated tests |
| `sample_data/` | Example and demo inputs |
| `reports/` | Historical implementation and test reports |
| `.github/workflows/` | GitHub Actions automation |

## Quick start

The project targets Python 3.10 or newer. On Windows PowerShell:

```powershell
py -3 --version
py -3 -m venv .venv
.\.venv\Scripts\python.exe -m pip install --upgrade pip
```

Then install the dependencies required by the workflow you intend to run. Check the relevant
requirements file and the corresponding guide under `docs/` or `powerbi/`; the repository
contains multiple workflows and not all of them use the same dependencies.

Before running a live integration:

1. Copy `.env.example` to `.env` if the selected workflow requires environment variables.
2. Add credentials locally; never paste tokens into issues, commits, or chat.
3. Confirm that your CVAT account and GitHub token have the required read permissions.
4. Use a test task/repository or an offline snapshot first.
5. Review the generated manifest and output files before relying on the report.

## Run tests

Use the test command documented for the module you are changing. For the root Python test
suite, first inspect the repository's current test layout, then run:

```powershell
.\.venv\Scripts\python.exe -m unittest discover -s tests -v
```

The result may differ from historical counts recorded in `reports/` and older documents.
Only publish a test badge or claim a passing count after rerunning the suite in the current
environment.

## Configuration and data safety

- Keep `.env`, API tokens, personal snapshots, and private exports out of Git.
- Use synthetic or sanitized data in examples.
- Do not commit CVAT annotations or private GitHub issue content without authorization.
- Check `.gitignore` before staging files under `data/`, `reports/`, or local configuration paths.

## Documentation guide

- [Documentation index](docs/README.md)
- [Project origin and ownership notes](docs/PROJECT_ORIGIN.md)
- [CVAT/GitHub integration notes](docs/03-integrations/README.md)
- [Power BI guide](powerbi/README.md)

## Maintainer workflow

1. Create a feature branch.
2. Make a focused change.
3. Run the relevant tests and validate the generated outputs.
4. Update the relevant Markdown documentation.
5. Open a pull request with a concise summary, test evidence, and any migration notes.

## Credits and licensing

The inherited implementation and historical documents originate from the upstream project
identified in [PROJECT_ORIGIN.md](docs/PROJECT_ORIGIN.md). No license file was present in the
provided archive. Do not add an MIT/Apache/GPL license or claim exclusive ownership of inherited
code unless the rights holder has explicitly authorized that licensing and redistribution.

For original modules written by this maintainer, add clear authorship and licensing terms only
after confirming that the work does not incorporate code or assets whose terms prohibit it.
