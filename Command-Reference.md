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
```

`sync` requires a manifest from `bootstrap` or a pre-existing wiki that can be seeded.

## `lint`

Validate wiki health.

```bash
llm-wiki lint --wiki-dir docs/llm_wiki --src-dir .
llm-wiki lint --strict --wiki-dir docs/llm_wiki --src-dir .
```

Returns exit code `1` when issues are found, so it can be used in CI.

## `ci-check`

Run strict validation and write a CI report.

```bash
llm-wiki ci-check --src-dir . --wiki-dir docs/llm_wiki
llm-wiki ci-check --format json --report .git/llm-wiki-ci-report.md
llm-wiki ci-check --format markdown
```

`ci-check` records a local metrics event and exits nonzero on validation
failure.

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
