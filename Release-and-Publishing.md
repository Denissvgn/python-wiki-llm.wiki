# Release and Publishing

## Version and Release History

The distribution is named `agent-wiki-cli`. Its source version is declared in
[`pyproject.toml`](https://github.com/Denissvgn/python-wiki-llm/blob/main/pyproject.toml).
The installed CLI reads its version from installed package metadata:

```bash
llm-wiki --version
```

[`CHANGELOG.md`](https://github.com/Denissvgn/python-wiki-llm/blob/main/CHANGELOG.md)
describes versioned changes and migration notes. A stamped changelog entry is
release preparation; the [GitHub releases](https://github.com/Denissvgn/python-wiki-llm/releases)
and [PyPI project](https://pypi.org/project/agent-wiki-cli/) show published versions.

## Version Bump and Changelog

From a clean release branch, update the version and summarize user-visible
changes under `[Unreleased]`:

```bash
llm-wiki bump --patch
llm-wiki release
```

Use `--minor` for a minor version bump. `bump` recognizes `pyproject.toml`,
`setup.cfg`, `package.json`, and `VERSION` in that order. `release` stamps the
nonempty `[Unreleased]` section with the source version and date, then refreshes
changelog comparison links. Both commands support `--stage` for explicitly
staging their changed file.

These commands do not create a Git tag, a GitHub release, or a PyPI upload.

## Prepare Immutable Artifacts

The repository's **Release qualification** workflow runs through manual
`workflow_dispatch`. Select a pushed branch and supply its exact full tip SHA
as `candidate-sha`. The workflow definition and candidate must identify the
same commit. Leave `discovery-mode` disabled when preparing a release.

The candidate version must be newer than the existing release tags and unused
on PyPI. The workflow produces a `qualified-release` bundle containing the
wheel, source distribution, and their recorded identity and hashes. Preserve
that bundle for publication; changes to the candidate require a new bundle.

Keep main-repository changes and companion-wiki documentation commits separate.
Release descriptions should explain user-visible behavior and required
migration steps.

## Manual Publication

The **Promote qualified artifacts to PyPI** workflow is also manually
dispatched and defaults to a dry run. It accepts:

- `qualification-run-id`: the run that produced the bundle.
- `candidate-sha`: the exact commit qualified by that run.
- `qualification-ref`: the full branch ref used for that run.
- `wheel-sha256` and `sdist-sha256`: hashes of the qualified distributions.
- `publish`: leave false to verify without uploading; enable for publication.

Create the intended `vX.Y.Z` tag at the qualified commit before publication.
The publishing workflow verifies that tag and the bundle identity, then uploads
the already-qualified distributions through PyPI trusted publishing with OIDC
and the `pypi` environment. It does not rebuild the distributions. Creating or
pushing a tag alone does not trigger a package upload.

Create the GitHub release separately with the intended tag and version-specific
upgrade notes. Confirm both the GitHub release and PyPI version before calling
the release published.

## Refresh Existing Wikis

After installing a newer package in each project environment, use `llm-wiki
upgrade` for managed workspace instructions and explicit `sync` for generated
documentation. Review broad changes with `sync --dry-run --jobs 1` before
applying them.

For historical knowledge records with unknown JavaScript producer configuration,
use `sync --rebuild-knowledge --jobs 1`. Corrected workflow detection can retire
obsolete generated pages. Sync stops with exit code 2 when an obsolete page
contains authored `Behavior`; archive that content before allowing removal.
The `--force` flag also authorizes removal of those authored pages, so use it
only after reviewing the scope and preserving the content you need.
