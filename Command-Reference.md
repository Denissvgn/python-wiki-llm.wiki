# Command Reference

The package installs the `llm-wiki` command.

```bash
llm-wiki --version
```

## `init`

Scaffold generated wiki structure and agent rules.

```bash
llm-wiki init --agent copilot
llm-wiki init --agent claude --wiki-dir docs/llm_wiki
llm-wiki init --agent copilot --no-quality-hints
```

Important flags:

- `--agent`: one of `claude`, `cursor`, `copilot`, `aider`, `opencode`, `generic`.
- `--wiki-dir`: wiki directory to create, default `docs/llm_wiki`.
- `--no-quality-hints`: omit extra editing quality guidance from agent constraints.

## `bootstrap`

Generate the first wiki for an existing codebase.

```bash
llm-wiki bootstrap --src-dir . --wiki-dir docs/llm_wiki
llm-wiki bootstrap --src-dir . --wiki-dir docs/llm_wiki --overwrite
llm-wiki bootstrap --depth shallow
llm-wiki bootstrap --skip-workflows
```

Important flags:

- `--src-dir`: source directory to scan.
- `--wiki-dir`: wiki output directory.
- `--overwrite`: regenerate existing pages instead of skipping them.
- `--depth shallow|full`: `full` is default.
- `--skip-workflows`: skip call-graph workflow pages.

For repositories with TypeScript, Go, or Rust sources, prepare helper extractors
before bootstrapping so extraction does not fail on a cold helper cache:

```bash
llm-wiki prepare-extractors --src-dir .
```

## `prepare-extractors`

Prepare TypeScript, Go, and Rust helper assets outside the lint, CI, and
extraction hot path.

```bash
llm-wiki prepare-extractors --src-dir .
llm-wiki prepare-extractors --language typescript --language go
llm-wiki prepare-extractors --cache-dir .cache/llm-wiki
```

When `--language` is omitted, the command prepares only helpers needed by the
current source tree. The helper cache root is resolved in this order:

1. `--cache-dir`.
2. `LLM_WIKI_CACHE_DIR`.
3. The nearest Git directory, under `.git/llm-wiki-extractors/`.

If no cache location can be found, preparation fails with a clear message.
Lint, CI, extract, bootstrap, migrate, and sync use prepared helpers only; they
do not run `npm install`, `go build`, or `cargo build`.

## `extract`

Print source structure as JSON.

```bash
llm-wiki extract --src-dir .
llm-wiki extract --src-dir . --changed
llm-wiki extract --src-dir . --summary
llm-wiki extract --src-dir . --paths src/example.py
llm-wiki extract --src-dir . --deep
llm-wiki extract --src-dir . --package my_package
llm-wiki extract --src-dir . --include-empty
```

Use this to inspect what the CLI can see before bootstrapping or syncing.

## `sync`

Incrementally update generated pages for changed source files.

```bash
llm-wiki sync --src-dir . --wiki-dir docs/llm_wiki
llm-wiki sync --src-dir . --wiki-dir docs/llm_wiki --jobs auto
llm-wiki sync --cache-stats
llm-wiki sync --rebuild-cache
llm-wiki sync --no-cache
llm-wiki sync --force
```

`sync` requires a manifest from `bootstrap` or a pre-existing wiki that can be seeded.

Important flags:

- `--jobs JOBS`: run fresh built-in extractor work with a positive integer
  concurrency limit, or `auto`.
- `--no-cache`: disable inventory cache load and save for this run.
- `--rebuild-cache`: ignore any existing inventory cache and write a fresh one.
- `--cache-stats`: print human-readable cache diagnostics after sync output.
- `--cache-dir PATH`: read and write `llm-wiki-inventory-cache.json` under
  `PATH`.
- `--force`: bypass only the large-diff safety stop.

By default, `sync` uses the same safe inventory cache as `lint` when a Git
directory is available. It also repairs manifests with invalid source hashes
without modifying wiki pages, stops broad diffs unless `--force` is provided,
and skips page rewrites when generated Markdown is unchanged.

## `lint`

Validate wiki health.

```bash
llm-wiki lint --wiki-dir docs/llm_wiki --src-dir .
llm-wiki lint --strict --wiki-dir docs/llm_wiki --src-dir .
llm-wiki lint --strict --wiki-dir docs/llm_wiki --src-dir . --jobs auto --cache-stats
llm-wiki lint --wiki-dir docs/llm_wiki --src-dir . --profile
llm-wiki lint --no-cache
llm-wiki lint --rebuild-cache
```

Returns exit code `1` when issues are found, so it can be used in CI.

Important flags:

- `--strict`: include manifest freshness and generated-wiki structure checks.
- `--jobs JOBS`: run fresh built-in extractor work sequentially by default,
  with `auto` or a positive integer for opt-in parallelism.
- `--profile`: print one JSON object to stdout containing lint results,
  diagnostics, and phase timings.
- `--cache-stats`: include cache diagnostics in human output, or a top-level
  `cache` object when combined with `--profile`.
- `--no-cache`, `--rebuild-cache`, `--cache-dir PATH`: control the persistent
  inventory cache.

With `--profile`, stdout stays valid JSON even when a source extractor fails;
the failure is reported as an `extractor_failure` issue and the process exits
`1`.

## `ci-check`

Run strict validation and write a CI report.

```bash
llm-wiki ci-check --src-dir . --wiki-dir docs/llm_wiki
llm-wiki ci-check --src-dir . --wiki-dir docs/llm_wiki --jobs auto
llm-wiki ci-check --format json --report .git/llm-wiki-ci-report.md
llm-wiki ci-check --format markdown
llm-wiki ci-check --report ../artifacts/llm-wiki-report.md
```

`ci-check` uses the inventory cache by default when a Git directory is
available. `--report` is an explicit output path: relative paths resolve from
the current working directory, absolute paths are allowed, and parent
directories are created. Local metrics writes are best-effort and never change
the validation exit code.

## `install-hook`

Install a post-commit hook.

```bash
llm-wiki install-hook
llm-wiki install-hook --agent aider
llm-wiki install-hook --wiki-dir .wiki
llm-wiki install-hook --force
llm-wiki install-hook --enable-validation
```

For CLI agents, the hook starts headless sync. For IDE agents, it generates `.git/llm-wiki-prompt.txt`.

## `trigger-agent`

Run the headless sync path used by CLI-agent hooks.

```bash
llm-wiki trigger-agent --agent claude
llm-wiki trigger-agent --agent claude --timeout 600
llm-wiki trigger-agent --agent claude --max-diff-lines 2000
llm-wiki trigger-agent --agent claude --max-prompt-bytes 3000000
llm-wiki trigger-agent --reset-breaker
llm-wiki trigger-agent --agent claude --force
```

IDE agents are rejected by this command because they cannot run headlessly.

## `generate-prompt`

Build a sync prompt for IDE agents.

```bash
llm-wiki generate-prompt
llm-wiki generate-prompt --print
llm-wiki generate-prompt --output my-sync-prompt.txt
llm-wiki generate-prompt --src-dir . --wiki-dir docs/llm_wiki
llm-wiki generate-prompt --change-type feature
llm-wiki generate-prompt --template compact
```

## `context`

Return priority-ranked source context within a token budget.

```bash
llm-wiki context --budget 8000 --src-dir . --format json
llm-wiki context --budget 8000 --src-dir . --format markdown
llm-wiki context --budget 8000 --focus changed
llm-wiki context --budget 8000 --focus all
llm-wiki context --request request.json --src-dir .
cat request.json | llm-wiki context --request - --src-dir .
```

Protocol requests use `llm-wiki-context/v1` with `budget_tokens`, `focus`,
`format`, and optional `filters`.

## `mcp`

Run a local MCP server exposing read-only wiki tools and resources.

```bash
llm-wiki mcp --wiki-dir docs/llm_wiki --src-dir .
llm-wiki mcp --transport http --host 127.0.0.1 --port 8765 --path /mcp
llm-wiki mcp --transport http --allowed-origin http://127.0.0.1:3000
```

HTTP mode defaults to `/mcp` and loopback-only access. Use `--allowed-origin` only for trusted local browser-based clients.

See [[MCP Server|MCP-Server]].

## `install` and `plugins`

Install and manage local plugins.

```bash
llm-wiki install ./vendor/my-plugin --yes
llm-wiki install ./vendor/my-plugin --dry-run
llm-wiki plugins list
llm-wiki plugins validate ./vendor/my-plugin
llm-wiki plugins remove my-plugin
```

See [[Plugins and Skills|Plugins-and-Skills]].

## `team`

Manage shared team policy and generated-wiki conflict resolution.

```bash
llm-wiki team init --wiki-dir docs/llm_wiki
llm-wiki team check --src-dir . --wiki-dir docs/llm_wiki
llm-wiki team resolve-conflicts --wiki-dir docs/llm_wiki
llm-wiki team resolve-conflicts --write --wiki-dir docs/llm_wiki
```

See [[Team Workflows|Team-Workflows]].

## `obsidian`

Export and check an Obsidian-friendly mirror of the canonical wiki.

```bash
llm-wiki obsidian export --wiki-dir docs/llm_wiki --vault-dir ~/Vaults/project
llm-wiki obsidian check --wiki-dir docs/llm_wiki --vault-dir ~/Vaults/project
llm-wiki obsidian install-plugin --vault-dir ~/Vaults/project
```

See [[Obsidian Integration|Obsidian-Integration]].

## `metrics`

Show local quality and automation metrics.

```bash
llm-wiki metrics --last 30d
llm-wiki metrics --format json
```

## `review`

Run a static wiki-aware review of proposed code changes.

```bash
llm-wiki review --base main --head HEAD
llm-wiki review --patch change.patch --format json
```

## `migrate`

Reconcile legacy wiki pages with current canonical page names.

```bash
llm-wiki migrate --src-dir . --wiki-dir docs/llm_wiki
llm-wiki migrate --dry-run
llm-wiki migrate --chunk-size 200 --plan-chunks
llm-wiki migrate --chunk-size 200
```

## `upgrade`

Refresh framework-managed artifacts in place.

```bash
llm-wiki upgrade
llm-wiki upgrade --agent copilot
llm-wiki upgrade --wiki-dir .wiki
llm-wiki upgrade --quality-hints
llm-wiki upgrade --no-quality-hints
llm-wiki upgrade --force
```

## `status`

Show current integration status.

```bash
llm-wiki status
llm-wiki status --wiki-dir docs/llm_wiki
```

Shows wiki page counts, configured agent, hook status, quality hints, and circuit breaker state.

## `bump`

Bump a project version file.

```bash
llm-wiki bump --patch
llm-wiki bump --minor
llm-wiki bump --patch --stage
```

Supported version files include `pyproject.toml`, `setup.cfg`, `package.json`, and `VERSION`.

## `release`

Stamp the current project version into the `[Unreleased]` changelog section.

```bash
llm-wiki release
llm-wiki release --changelog CHANGELOG.md
llm-wiki release --stage
```

## `uninstall`

Remove LLM Wiki integration artifacts from a target project.

```bash
llm-wiki uninstall
llm-wiki uninstall --dry-run
llm-wiki uninstall --remove-wiki
```

By default, generated wiki documentation is preserved.
