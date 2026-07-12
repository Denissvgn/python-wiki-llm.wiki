# Release and Publishing

This page documents the release-related workflows visible in the repository.

## Version Source

The current distribution package name and version are declared in `pyproject.toml`.

At the time this wiki source was updated, the release metadata is:

```text
name = agent-wiki-cli
version = 1.4.0
```

The latest stamped release documented in `CHANGELOG.md` is `1.4.0` (2026-07-12).

## Current Release

Version `1.4.0` makes extractor execution visible and resource-aware. `lint`,
`sync`, `ci-check`, and `context` emit one flushed pre-execution plan line to
stderr with requested, resolved, eligible, effective, parallel, sequential,
and cache-elided work. `lint --profile` and `ci-check --format json` also expose
the additive `execution.extractor_jobs` object while default lint reports, MCP,
CI text/Markdown, sync state, manifests, and `llm-wiki-context/v1` remain
unchanged.

Interactive and generated workflows now use `--jobs 1` and serialize heavy
gates under supervisor ownership. Uncapped `--jobs auto` remains available for
isolated terminals and capacity-reserved CI without nested fan-out. Context is
still a full deep inventory even when budget and focus reduce its output.

Portable resource diagnostics cover file, watcher, memory, and executor-start
capacity failures without automatic retry. ENOSPC and watcher-limit symptoms
remain non-causal evidence: recover capacity first, then consider one manual
`--jobs 1` retry instead of attributing the failure to an `llm-wiki` leak.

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

For the 1.4.x release line, run the focused release/package tests, the full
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
