# Release and Publishing

This page documents the release-related workflows visible in the repository.

## Version Source

The current distribution package name and version are declared in `pyproject.toml`.

At the time this wiki source was updated, the release metadata is:

```text
name = agent-wiki-cli
version = 1.3.1
```

The latest stamped release documented in `CHANGELOG.md` is `1.3.1` (2026-07-11).

## Current Release

Version `1.3.1` makes the generated instructions for reporting `llm-wiki` tool
issues opt-in. New projects omit the guidance by default; use
`init --issue-reporting` to include it, or
`upgrade --issue-reporting` / `--no-issue-reporting` to change the persisted
choice. The guidance only creates local Markdown files under
`llm-wiki-issues/`; it never uploads reports, submits issues, or enables
telemetry.

Instruction refreshes now preserve the configured agent and other stored
preferences when their flags are omitted. The effective issue-reporting choice
is visible through both `llm-wiki status` and MCP status responses, while older
configurations without the preference migrate to the disabled default.

Source discovery also matches Git's trailing-space rules for `.gitignore`:
unescaped trailing ASCII spaces are ignored, while an escaped `\ ` remains a
literal final space. Extract and source-snapshot paths therefore stay aligned
with the files Git considers ignored.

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
