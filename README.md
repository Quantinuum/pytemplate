# pytemplate

This is a Python package template called `pytemplate`, supporting Python 3.12+ with Python 3.15 as the default. The project uses `uv` for dependency management, `ruff` for linting and formatting, `ty` for type checking, `pytest` with coverage for tests, `prek` for repository checks, `uv audit` for dependency vulnerability scanning, and Sphinx for docs.

Requires [uv](https://docs.astral.sh/uv/#getting-started) **0.13.4+**.

To use an older supported Python version:

```sh
uv python pin 3.12
uv sync --locked --all-groups
```

For Docker, use `docker build --build-arg PYTHON_VERSION=3.12 -t pytemplate .`.

<details>

<summary>Project Structure</summary>

## Project Structure

The source code lives in `src/pytemplate`, and the tests live in `tests`.

Project configuration is centralized in `pyproject.toml`.

The project includes Docker with a `Dockerfile` in the repository root.

The project includes `ty` for static type checking, `typos` for spell checking, `ruff` for linting and formatting, and `prek` for repository checks before commits and in CI. Tool configuration lives in `pyproject.toml` and `.pre-commit-config.yaml`.

The project includes Sphinx documentation in `docs`.
Building the documentation requires Python 3.13 or newer. If the project is
pinned to Python 3.12, run `UV_PYTHON=3.13 make docs` instead.

The project includes GitHub Actions CI in `.github/workflows/python-app.yml`.

</details>

## Template Setup

- Replace all mentions of `pytemplate` with your package name.
- Rename `src/pytemplate` to your package name and update imports in `tests/`.
- Update package metadata in `pyproject.toml`, including name, description, authors, and repository URL.
- Update the console script name in `pyproject.toml` if you do not want to keep `pytemplate`.
- Update Sphinx metadata in `docs/source/conf.py`, then run `make docs`.
- Review `.github/workflows/python-app.yml` and align it with your intended CI triggers and install commands.
- Enable GitHub code scanning for the new repository as described below.
- Agentic coding tools should follow the repository guidance in `AGENTS.md`.

## Installation

Install dependencies and tooling with:

```sh
uv sync --all-groups
uv run prek install
```

The package also exposes a console entry point:

```sh
uv run pytemplate
```

See `Makefile` for the common workflows.

## Testing

Use `make test` or `uv run pytest`.

## Linting and Type Checking

Use `make lint` to run `ruff`, `ty`, and `prek`.

## Dependency Audit

Use `make audit` or `uv audit --locked` to scan locked dependencies for known vulnerabilities.

If you want an extra supply-chain safeguard, consider enabling `uv`'s `exclude-newer` setting to avoid resolving to very recently uploaded packages until the ecosystem has had time to surface compromises or bad releases. This template leaves that policy disabled by default, but includes a commented example in `pyproject.toml`.

## Code Scanning

For a repository created from this template, enable [GitHub code scanning with CodeQL default setup](https://docs.github.com/en/code-security/how-tos/find-and-fix-code-vulnerabilities/configure-code-scanning/configure-code-scanning):

1. In the repository's **Settings**, open **Advanced Security** and select **Set up** > **Default** for CodeQL analysis.
2. Review the detected languages, including Python, and start with the **Default** query suite. Enable CodeQL and review the initial scan and its coverage.
3. Consider the **Extended** query suite if you want additional security checks and can triage the potentially less precise results.

Code scanning settings must be enabled for each new repository, unless managed by your organization. Code scanning is available for public repositories; private organization repositories require GitHub Code Security. Use an advanced CodeQL workflow if you need custom triggers or queries. Code scanning complements the dependency audit above; it does not replace it.
