# Development and Testing

This page is for maintainers working on `agent-wiki-cli`.

## Local Setup

```bash
git clone https://github.com/Denissvgn/python-wiki-llm.git
cd python-wiki-llm
python -m venv .venv
. .venv/bin/activate
.venv/bin/python -m pip install --no-cache-dir -e ".[dev]"
```

Install MCP test dependencies when working on the server integration:

```bash
.venv/bin/pip install -e ".[dev,mcp]"
```

On Windows PowerShell, activate the environment with:

```powershell
.\.venv\Scripts\Activate.ps1
```

## Run Tests

```bash
.venv/bin/pytest tests/ -v
```

With coverage:

```bash
.venv/bin/pytest tests/ -v --cov=llm_wiki_cli --cov-report=term-missing
```

Run the M4 dogfood smoke when changing generated wiki surfaces, flow diagrams,
surface indexes, or static-site distribution. It copies this repository to a
temporary project, bootstraps a full wiki, runs `sync`, exports a MkDocs mirror,
checks the mirror, and verifies generated Mermaid output stays bounded:

```bash
.venv/bin/pytest tests/test_bootstrap.py::TestGenerateFlowMd tests/test_m4_dogfood.py -q
```

For release-readiness closure, also run the focused metadata/release tests,
MCP/API/context/site export/plugin tests, `compileall`, package build, the full
pytest suite, Ruff, Pyright, CLI smoke checks, artifact inspection, and
`git diff --check`. Record any local blockers plainly in the release PR body
instead of implying skipped commands passed.

## ctx Pilot Documentation Creation Tests

The ctx pilot suite is opt-in because it uses a large external checkout and
TypeScript/Rust helper toolchains.

```bash
export LLM_WIKI_CTX_PILOT_REPO=/tmp/ctx-pilot  # prepared outside this repo
LLM_WIKI_CTX_PILOT_REPO=/tmp/ctx-pilot LLM_WIKI_CACHE_DIR=.git .venv/bin/pytest tests/test_ctx_pilot_documentation_creation.py -m ctx_pilot -q
```

The suite copies the checkout into a temp directory, generates `docs/llm_wiki`,
runs strict lint/CI checks, sync no-churn and source-change checks, public-topic
coverage checks, API/MCP/status checks, Obsidian export, and static-site
export/check for plain, MkDocs, and Docusaurus mirrors.

## Build Package

```bash
.venv/bin/python -m pip install --no-cache-dir build
.venv/bin/python -m build
```

## CI Matrix

GitHub Actions runs tests and package build checks on:

- Ubuntu latest with Python 3.10.
- Windows latest with Python 3.13.
- macOS latest with Python 3.14.

This paired matrix covers each supported operating-system family and selected
Python versions, including the supported boundaries, without running every
operating-system and Python combination.

The CI workflow installs the project with:

```bash
.venv/bin/python -m pip install --no-cache-dir -e ".[dev]"
```

Then runs:

```bash
.venv/bin/pytest tests/ -v --cov=llm_wiki_cli --cov-report=term-missing
```

## Test Coverage Areas

The test suite covers:

- Package metadata, package marker error handling, and community health files.
- Init/bootstrap/sync/lint flows.
- Hook installation and prompt generation.
- Trigger-agent behavior, lock, and circuit breaker paths.
- Migration, upgrade, status, release, bump, and uninstall.
- MCP server, context protocol, plugins, team policy, metrics, static review, and Obsidian export.
- Programmatic API/MCP/context additive contracts, including old-client payload projections and structured error envelopes.
- Navigation regressions across legacy and M4 wiki layouts for MCP, Obsidian, status, lint, and sync.
- Full-repo M4 dogfood coverage for bootstrap, sync, surface indexes, bounded Mermaid diagrams, and static-site export/check.
- Python, TypeScript/JavaScript, Go, Rust, Docker, and Compose extraction.
- Collision-aware naming and path validation.

## Development Constraints

Keep changes conservative:

- Prefer existing command-module patterns.
- Keep generated wiki naming collision-aware.
- Preserve user-written content outside managed schema blocks.
- Avoid adding runtime dependencies unless the benefit is clear.
- Keep path validation and gitignore filtering consistent across extractors.

## Contribution Stance

The repository currently does not maintain a formal contribution process. There is no `CONTRIBUTING.md` or pull request template.

The code is MIT licensed, so users may fork, adapt, and run their own version under the license terms. Public issues remain useful for reproducible bugs and project discussion.

Security vulnerabilities should not be reported in public issues. See [[Security Model|Security-Model]].
