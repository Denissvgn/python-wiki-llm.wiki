# Release and Publishing

This page documents the release-related workflows visible in the repository.

## Version Source

The current distribution package name and version are declared in `pyproject.toml`.

At the time this wiki source was updated, the release metadata is:

```text
name = agent-wiki-cli
version = 1.3.0
```

The latest stamped release documented in `CHANGELOG.md` is `1.3.0` (2026-07-11).

## Current Release

Version `1.3.0` adds reconstructable, syntax-only Python and HTTP API contracts
without importing or executing target applications. Deep Python inventory now
preserves complete parameter kinds and normalizes Pydantic field metadata,
validators, configuration, enums, literals, and type aliases.

FastAPI analysis composes router graphs into operation-level contracts with
wire parameter locations, aliases, responses, schemas, and content types.
Projects can opt into the canonical `api-contracts.md` surface with
`bootstrap --api-contracts`; an exported OpenAPI 3.0/3.1 JSON or YAML file can
instead provide the authoritative wire contract through `--openapi-file`.
OpenAPI files must remain inside the source root, are loaded safely, and never
cause external references to be fetched.

Existing wikis can preview and selectively initialize missing flow, dependency,
and API-contract pages with `sync --initialize-surfaces ... --dry-run`.
Manifest v4 persists category, test-exclusion, and OpenAPI policies so later
syncs do not unexpectedly expand an intentionally narrow backfill. Broad
initializations require `--force`, and existing semantic `## Behavior` and
`## Notes` content remains preserved.

See [GitHub issue #10: reconstructable Python/FastAPI API contracts and
explicit surface backfill](https://github.com/Denissvgn/python-wiki-llm/issues/10)
for the originating feature request and acceptance scope.

## Manual Version Bump

Use `llm-wiki bump` to update supported version files:

```bash
llm-wiki bump --patch
llm-wiki bump --minor
llm-wiki bump --patch --stage
```

Supported version files include:

- `pyproject.toml`
- `setup.cfg`
- `package.json`
- `VERSION`

## Changelog Release Stamping

Use `llm-wiki release` to stamp the `[Unreleased]` section with the current version:

```bash
llm-wiki release
llm-wiki release --changelog CHANGELOG.md
llm-wiki release --stage
```

The changelog follows Keep a Changelog and Semantic Versioning. For release
prep, verify the current `[Unreleased]` section is empty or contains only
post-release notes, and verify the latest stamped section matches
`pyproject.toml`.

## Build Locally

```bash
.venv/bin/python -m pip install --no-cache-dir build
.venv/bin/python -m build
```

CI also performs a package build check.

## PyPI Publishing Workflow

The repository includes `.github/workflows/publish.yml`.

Current behavior:

- Publishing is manual through `workflow_dispatch`.
- Tag publishing is present but commented out.
- The workflow uses PyPI trusted publishing through OIDC.
- PyPI trusted publisher project name: `agent-wiki-cli`.
- The publishing job builds with Python 3.12 and uses `pypa/gh-action-pypi-publish`.

## Before Publishing

Recommended checks:

```bash
.venv/bin/pytest tests/ -v
.venv/bin/python -m build
```

Review:

- `pyproject.toml` version.
- `CHANGELOG.md`.
- GitHub Actions CI status.
- Package metadata and README rendering.

For the 1.3.x release line, run the focused release/package tests, the full
pytest suite, Ruff, Pyright, `compileall`, package build, artifact inspection,
CLI smoke checks, and `git diff --check`. Record any local blockers directly in
the release PR body instead of implying skipped commands passed.

## After Publishing

Confirm the package can be installed:

```bash
pip install agent-wiki-cli
llm-wiki --version
```

For release notes, summarize user-visible command, extraction, safety, and documentation changes first.
