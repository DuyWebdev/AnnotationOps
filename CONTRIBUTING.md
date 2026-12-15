# Contributing to AnnotationOps

Thank you for considering a contribution.

Before contributing, review the [project origin and rights statement](docs/PROJECT_ORIGIN.md). The repository contains inherited material whose redistribution and relicensing rights have not been established. Submit only work you are authorized to contribute; do not copy code or assets from third parties unless their license or written permission allows it.

## Development principles

- Keep changes focused and explain the problem they solve.
- Prefer small, reviewable pull requests.
- Do not present planned behavior as implemented behavior.
- Preserve compatibility unless a breaking change is intentional and documented.
- Keep credentials, private datasets, generated databases, and personal information out of Git.
- Add or update tests when changing executable behavior.
- Keep documentation aligned with the actual code path.

## Local setup

Use Python 3.10 or newer. For the documented CVAT/GitHub integration, from the repository root:

~~~powershell
py -3 -m venv .venv
.\\.venv\\Scripts\\python.exe -m pip install --upgrade pip
.\\.venv\\Scripts\\python.exe -m pip install requests python-dotenv
if (-not (Test-Path .env)) { Copy-Item .env.example .env }
~~~

Configure .env with credentials and resource identifiers for your own test environment. Never commit that file.

Other modules may require additional dependencies. Review requirements.txt and the relevant module documentation before running them.

## Before opening a pull request

Run the tests relevant to your change. For the root test suite:

~~~powershell
.\\.venv\\Scripts\\python.exe -X utf8 -m unittest discover -s tests -v
~~~

In your pull request, include:

- A concise problem statement and change summary.
- The affected modules and user-visible behavior.
- Commands executed and their actual results.
- Example output using synthetic or sanitized data, where useful.
- Any configuration, migration, or compatibility impact.
- Known limitations or follow-up work.

Do not claim tests passed unless you ran them against the submitted changes.

## Documentation changes

- Use clear headings and descriptive link text.
- Prefer repository-relative links.
- Mark historical examples and unverified assumptions.
- Include prerequisites and expected output for operational instructions.
- Keep secrets and private identifiers out of examples.
- Update the documentation index when adding or moving a guide.

## Git workflow

1. Create a feature branch from the current default branch.
2. Make one logical change at a time.
3. Review git diff and git status.
4. Run relevant tests and documentation-link checks where available.
5. Push your branch and open a pull request.

Suggested branch names: docs/<short-topic>, feat/<short-topic>, or fix/<short-topic>.

## Security and sensitive data

Do not report vulnerabilities by publishing exploit details, tokens, or private data in a public issue. Redact logs before sharing them. If a security concern involves a live credential, revoke or rotate it immediately and notify the relevant service owner through an appropriate private channel.
