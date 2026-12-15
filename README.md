# AnnotationOps

**AnnotationOps is a working codebase for collecting annotation-project data and preparing structured progress and quality reports.**

The repository brings together CVAT/GitHub integration code, data-processing modules, report generation, tests, automation examples, and Power BI materials. The codebase contains components from different development stages; consult the implementation-specific guides before assuming that every proposed workflow is available in the current branch.

> [!IMPORTANT]
> **Provenance and licensing:** This repository is a separately maintained working copy derived from [nolanminhdinh/auto-annotation-reporter](https://github.com/nolanminhdinh/auto-annotation-reporter). The upstream source did not include a license file when inspected. Public availability on GitHub does not grant permission to redistribute or relicense another author's code. Do not treat the maintainer label as a claim of authorship over inherited code. See [Project origin, attribution, and rights](docs/PROJECT_ORIGIN.md). Obtain written permission or replace inherited material with independently implemented work before public redistribution.

## At a glance

| Area | What is included |
|---|---|
| Data integration | CVAT and GitHub data-collection components |
| Processing | Python modules for normalization and metrics |
| Reporting | Structured JSON and Markdown report materials |
| Analytics | SQLite and Power BI assets/documentation |
| Quality | Tests, issue templates, and GitHub Actions workflow files |
| Documentation | Architecture, integration, data-contract, and operating guides |

## Start here

1. Read [Project origin and licensing notes](docs/PROJECT_ORIGIN.md).
2. Review the [documentation index](docs/README.md).
3. For the CVAT/GitHub integration path, follow the [integration guide](docs/03-integrations/README.md).
4. Check the relevant module's requirements and tests before running a workflow.

### Prerequisites

- Windows, macOS, or Linux
- Python 3.10 or newer
- Access credentials for the CVAT/GitHub resources you intend to read
- Git for source control

### Quick setup (Windows PowerShell)

From the repository root:

~~~powershell
py -3 --version
py -3 -m venv .venv
.\\.venv\\Scripts\\python.exe -m pip install --upgrade pip
~~~

For the documented CVAT/GitHub CLI integration, install its runtime dependencies and prepare local configuration:

~~~powershell
.\\.venv\\Scripts\\python.exe -m pip install requests python-dotenv
if (-not (Test-Path .env)) { Copy-Item .env.example .env }
~~~

Edit .env locally with the values required by your environment. Never commit .env, access tokens, private exports, or production snapshots. Then follow the exact command and validation steps in [CVAT/GitHub integration](docs/03-integrations/README.md).

> The repository contains multiple modules and historical workflows. Installing the integration dependencies above does not install every optional component in the repository. Review requirements.txt and the relevant guide before using other modules.

## Repository layout

| Path | Purpose |
|---|---|
| src/ | Application and integration source |
| metrics-etl-processors/ | Metrics/ETL package and related tests |
| tests/ | Automated tests |
| docs/ | Technical and operational documentation |
| powerbi/ | Power BI assets and guides |
| assets/ | Diagrams and project visuals |
| .github/ | Issue templates and workflow automation |

Some directories also contain historical reports, examples, and archived prototypes. Review the documentation and .gitignore before adding generated data or binary assets.

## Validation

Run the test suite relevant to the module you changed. For the root test directory:

~~~powershell
.\\.venv\\Scripts\\python.exe -X utf8 -m unittest discover -s tests -v
~~~

This command is a starting point, not a statement that all tests currently pass. Record the Python version, command, and actual result when reporting validation. Do not publish a passing-test badge or test count without rerunning the tests on the commit being described.

## Data and security guidelines

- Keep credentials in local environment variables or GitHub Actions Secrets.
- Keep .env, database files, private CVAT exports, personal data, and generated snapshots out of commits unless their publication is explicitly authorized.
- Use synthetic or sanitized examples in documentation and tests.
- Review staged files before every commit; .gitignore does not remove files that are already tracked.
- Do not paste tokens, private URLs, or unredacted logs into public issues.

## Documentation

- [Documentation index](docs/README.md)
- [System architecture](docs/01-architecture/SYSTEM_ARCHITECTURE.md)
- [Workflows](docs/01-architecture/WORKFLOWS.md)
- [Analytics specification](docs/02-data-and-analytics/PROJECT_ANALYTICS_SPEC.md)
- [Report template specification](docs/02-data-and-analytics/REPORT_TEMPLATE_SPEC.md)
- [CVAT/GitHub integration guide](docs/03-integrations/README.md)
- [CVAT integration reference](docs/03-integrations/CVAT_INTEGRATION_GUIDE.md)
- [Project origin and rights](docs/PROJECT_ORIGIN.md)

## Contributing

Focused contributions are welcome where the contributor has the rights to submit the material. Read [CONTRIBUTING.md](CONTRIBUTING.md) before opening a change. Keep pull requests small, document behavior changes, and include reproducible test evidence.

## License and third-party materials

No license is asserted for inherited source code or assets in this working copy. Do not add a repository-wide MIT, Apache-2.0, GPL, or other license unless the rights to every covered file have been established. See [Project origin](docs/PROJECT_ORIGIN.md) for the required attribution and permission checks.
