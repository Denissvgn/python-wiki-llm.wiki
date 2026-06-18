# Release and Publishing

This page documents the release-related workflows visible in the repository.

## Version Source

The current distribution package name and version are declared in `pyproject.toml`.

At the time this wiki source was updated, the release metadata is:

```text
name = agent-wiki-cli
version = 0.5.2
```

The latest release documented in `CHANGELOG.md` is `0.5.2` (2026-05-10).

## Current Release

Version `0.5.2` focuses on codebase source-adapter workflows and safer Markdown output. It adds stable `llm-wiki-extract/v1` JSON from `extract`, explicit `--output`, `--read-only`, and `--allow-external-src` support for `extract` and `context`, JSON bootstrap summaries with `--format json`, `bootstrap --source-adapter`, public extraction/context API helpers, and atomic UTF-8 writing for generated Markdown files.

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

The changelog follows Keep a Changelog and Semantic Versioning. The current `[Unreleased]` section compares `v0.5.2...HEAD`.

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
