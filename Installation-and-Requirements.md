# Installation and Requirements

## Python Package

Install from PyPI:

```bash
pip install agent-wiki-cli
```

Install from a local checkout:

```bash
pip install -e ".[dev]"
```

Install with MCP server support:

```bash
pip install "agent-wiki-cli[mcp]"
```

Uninstall the Python package with:

```bash
pip uninstall agent-wiki-cli
```

The distribution installs the existing console command:

```bash
llm-wiki --version
```

The Python import package remains `llm_wiki_cli`; only the PyPI distribution name is `agent-wiki-cli`.

## Python Version

The package requires Python 3.10 or newer. The project CI uses a paired matrix
that tests Python 3.10 on Ubuntu, Python 3.13 on Windows, and Python 3.14 on
macOS.

## Standalone Documentation Mode

No additional package extra is required for `llm-wiki docs`. Installing the
package does not create a documentation workspace or write agent instructions;
the caller must supply an explicit `--workspace` and baseline.

The deterministic core invokes no model and needs no provider SDK or API key.
An external host may consume the provider-neutral packets with its own native
Anthropic/Gemini, OpenAI/Codex, OpenAI-compatible, Mistral, DeepSeek,
Alibaba/Qwen, other hosted, gateway, or local runner. That runner, its
credentials, and any site builder or capture tool are installed and authorized
separately.

Source projects containing optional non-Python languages still require their
helpers to be prepared before a source-backed standalone baseline. Pass the
prepared cache with `docs prepare --helper-cache-dir PATH`.

## Runtime Dependencies

The core package depends on `PyYAML>=6` so source-contained OpenAPI 3.0/3.1
JSON or YAML exports can be loaded with `yaml.safe_load`. For Python versions
older than 3.11, `tomli` is also used for TOML parsing.

Python extraction itself still uses the standard-library `ast` module. FastAPI,
Pydantic, and the target application are not runtime dependencies: their
declarations are inspected as syntax and target modules are never imported or
executed.

The optional MCP server uses the official Python MCP SDK and requires Python
3.10 or newer:

```bash
pip install "agent-wiki-cli[mcp]"
```

## Optional Language Toolchains

Optional package extras are declared for language groups, but non-Python extraction depends on external toolchains:

| Language | Required toolchain | Notes |
|---|---|---|
| Python | Python 3.10+ | Included through stdlib `ast`; FastAPI/Pydantic metadata is syntax-only. |
| OpenAPI input | `PyYAML>=6` | OpenAPI 3.0/3.1 JSON or safely loaded YAML; external `$ref` targets are never fetched. |
| TypeScript/JavaScript/TSX/JSX | Node.js and npm | Required by `prepare-extractors` for the TypeScript helper. |
| Go | Go toolchain | Required by `prepare-extractors` for the Go helper; `LLM_WIKI_GO` can select the binary. |
| Rust | Cargo/Rust toolchain | Required by `prepare-extractors` for the Rust helper. |
| Haskell | GHC 9.6.x | Required by `prepare-extractors` for the Haskell helper; `LLM_WIKI_GHC` can select the binary. Newer GHC 9.x releases are best-effort. |
| MCP server | Python MCP SDK | Installed with `agent-wiki-cli[mcp]`. |

If a target repository contains TypeScript/JavaScript, Go, Rust, or Haskell
files, prepare helper extractors before running full wiki generation or
validation:

```bash
llm-wiki prepare-extractors --src-dir .
llm-wiki prepare-extractors --language haskell
```

Normal extraction commands use prepared helpers only. They do not run package
installs or helper builds during `lint`, `ci-check`, `sync`, `bootstrap`,
`migrate`, or `extract`. If a required helper is missing, extraction fails with
an actionable message. The Haskell helper emits syntax-only inventory without
typechecking the target project and does not start Haskell Language Server.
Haskell dependency reconciliation parses Cabal metadata statically, treats Stack
`extra-deps` and Nix hints as optional advisory metadata, and ignores unknown
import prefixes rather than guessing package names. GHC 9.6.x is the supported
Haskell helper toolchain for this release; newer GHC 9.x releases are
best-effort, and older or malformed GHC version output fails during helper
preparation.

Helper cache location is resolved in this order:

1. `--cache-dir`.
2. `LLM_WIKI_CACHE_DIR`.
3. The nearest Git directory, under `.git/llm-wiki-extractors/`.

If the default Go executable is a wrapper or cannot run in the current
environment, set:

```bash
LLM_WIKI_GO=/absolute/path/to/go llm-wiki prepare-extractors --language go
```

If GHC is installed in a nonstandard location, set:

```bash
LLM_WIKI_GHC=/absolute/path/to/ghc llm-wiki prepare-extractors --language haskell
```

## Updating an Existing Checkout

```bash
pip install --upgrade agent-wiki-cli
llm-wiki upgrade
```

Run `upgrade` from each repository that used LLM Wiki. It removes unmodified
legacy Git hooks before refreshing managed agent instructions. Cleanup does
not require an agent preference; a later configuration error still needs the
reported repair before the remaining upgrade can finish. Edited hooks and
external/global hook directories remain user-managed. Package installation
does not search for repositories, and read-only commands do not remove hooks.

## Git Requirement

Several workflows assume the target project is a Git repository:

- `upgrade` removes recognized legacy LLM Wiki hooks from repository-owned Git hook directories.
- `trigger-agent` reads `git diff HEAD~1..HEAD` when invoked manually.
- `generate-prompt` builds prompts around the last commit.
- `extract --changed` uses Git to find changed files.
- `metrics` stores local event data under `.git/llm-wiki-metrics.jsonl`.
- `ci-check` writes reports under `.git/llm-wiki-ci-report.md` by default.
- `lint`, `sync`, and `ci-check` use `.git/llm-wiki-inventory-cache.json` by
  default when a Git directory is available.
- `prepare-extractors` writes helper assets under `.git/llm-wiki-extractors/`
  by default when a Git directory is available.

`init` can still create files outside a Git repository, but local agent config normally lives in `.git/.llm-wiki-agent`.

Metrics writes are best-effort. If `.git/llm-wiki-metrics.jsonl` cannot be
created or appended, validation and command exit codes are not affected.

## Agent Requirements

CLI agents must be installed separately and available on `PATH`:

- `claude`
- `aider`
- `opencode`

IDE agents and explicit prompt generation do not require an agent CLI executable:

- `copilot`
- `cursor`
- `generic`

See [[Agent Support|Agent-Support]] for mode differences.
