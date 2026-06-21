# Release and Publishing

This page documents the release-related workflows visible in the repository.

## Version Source

The current distribution package name and version are declared in `pyproject.toml`.

At the time this wiki source was updated, the release metadata is:

```text
name = agent-wiki-cli
version = 0.6.1
```

The latest stamped release documented in `CHANGELOG.md` is `0.6.1` (2026-06-14).

## Current Release

Version `0.6.1` fixes extractor inventory loader return annotations and adds contract coverage for empty-dict fallback behavior. The current `[Unreleased]` section contains the Milestone 4 documentation-surface work, including registry-backed wiki surfaces, static-site export/check, MCP graph resources, Python API graph wrappers, context filters, plugin component types, migration closure, and the M4 dogfood smoke.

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

The changelog follows Keep a Changelog and Semantic Versioning. The current `[Unreleased]` section compares `v0.6.1...HEAD`.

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
- `M4_RELEASE_READINESS.md` for the documentation-surface verification matrix
  when closing M4 work.

## M4 Release Readiness

`M4_RELEASE_READINESS.md` is the durable matrix for the Milestone 4
documentation-surface closure. It records the canonical wiki surface registry,
landing page, surface index, `flows/`, `dependencies.md`, `load-order.md`,
static-site export/check, Obsidian mirror, MCP graph tools, Python API wrappers,
context filters, plugin component types, migration/upgrade compatibility, and
dogfood evidence. It also records local `.venv` verification commands and the
compatible CI matrix for Ubuntu, macOS, and Windows on Python 3.9, 3.12, and
3.13.

## After Publishing

Confirm the package can be installed:

```bash
pip install agent-wiki-cli
llm-wiki --version
```

For release notes, summarize user-visible command, extraction, safety, and documentation changes first.
