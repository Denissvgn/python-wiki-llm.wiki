# Release and Publishing

This page documents the release-related workflows visible in the repository.

## Version Source

The current distribution package name and version are declared in `pyproject.toml`.

At the time this wiki source was updated, the release metadata is:

```text
name = agent-wiki-cli
version = 0.5.0
```

The latest release documented in `CHANGELOG.md` is `0.5.0` (2026-05-09).

## Current Release

Version `0.5.0` focuses on lint and sync runtime performance, extractor helper preparation, and safer incremental sync. It adds persistent built-in inventory caching, `--jobs` parallel extraction for lint/sync/CI, `lint --profile`, `prepare-extractors`, `LLM_WIKI_GO`, broad-diff sync protection, manifest hash repair, content-aware sync writes, and collision-safe incremental entity naming.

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

The changelog follows Keep a Changelog and Semantic Versioning. The current `[Unreleased]` section compares `v0.5.0...HEAD`.

## Build Locally

```bash
python -m pip install --no-cache-dir build
python -m build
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
python -m pytest tests/ -v
python -m build
```

Review:

- `pyproject.toml` version.
- `CHANGELOG.md`.
- GitHub Actions CI status.
- Package metadata and README rendering.

## After Publishing

Confirm the package can be installed:

```bash
pip install agent-wiki-cli
llm-wiki --version
```

For release notes, summarize user-visible command, extraction, safety, and documentation changes first.
