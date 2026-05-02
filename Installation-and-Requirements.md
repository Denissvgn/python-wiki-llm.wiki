# Installation and Requirements

## Python Package

Install from PyPI:

```bash
pip install llm-wiki-cli
```

Install from a local checkout:

```bash
pip install -e .
```

Uninstall the Python package with:

```bash
pip uninstall llm-wiki-cli
```

The console command installed by the package is:

```bash
llm-wiki --version
```

## Python Version

The package requires Python 3.9 or newer. The project CI currently tests Python 3.9, 3.12, and 3.13 on Ubuntu, macOS, and Windows.

## Runtime Dependencies

The core Python extractor uses the Python standard library. The package has no heavy runtime dependency stack.

For Python versions older than 3.11, `tomli` is used for TOML parsing.

## Optional Language Toolchains

Optional package extras are declared for language groups, but non-Python extraction depends on external toolchains:

| Language | Required toolchain | Notes |
|---|---|---|
| Python | Python 3.9+ | Included through stdlib `ast`. |
| TypeScript/TSX | Node.js and npm | Bundled npm dependencies install on first use. |
| Go | Go toolchain | The bundled extractor runs with `go`. |
| Rust | Cargo/Rust toolchain | The bundled extractor builds on first use. |

If a required toolchain is missing, extraction for that language will fail or be skipped depending on command context. For a complete bootstrap, install the toolchains used by the target repository before running `llm-wiki bootstrap`.

## Git Requirement

Several workflows assume the target project is a Git repository:

- `install-hook` writes to `.git/hooks/post-commit`.
- `trigger-agent` reads `git diff HEAD~1..HEAD`.
- `generate-prompt` builds prompts around the last commit.
- `extract --changed` uses Git to find changed files.

`init` can still create files outside a Git repository, but local agent config normally lives in `.git/.llm-wiki-agent`.

## Agent Requirements

CLI agents must be installed separately and available on `PATH`:

- `claude`
- `aider`
- `opencode`

IDE agents do not require a headless executable:

- `copilot`
- `cursor`
- `generic`

See [[Agent Support|Agent-Support]] for mode differences.
