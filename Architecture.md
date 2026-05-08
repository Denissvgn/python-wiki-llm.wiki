# Architecture

This page describes the implementation structure of `agent-wiki-cli` for maintainers.

## Package Layout

```text
src/llm_wiki_cli/
  cli.py
  config.py
  commands/
  extractors/
  services/
```

## CLI Entrypoint

`src/llm_wiki_cli/cli.py` defines the `argparse` command tree and dispatches to command modules.

The installed console script is configured in `pyproject.toml`:

```toml
llm-wiki = "llm_wiki_cli.cli:main"
```

## Command Modules

Each major behavior lives under `src/llm_wiki_cli/commands/`:

| Module | Responsibility |
|---|---|
| `init_cmd.py` | Scaffold wiki directories and agent constraints. |
| `bootstrap_cmd.py` | Generate initial wiki pages and manifest. |
| `extract_cmd.py` | Build source and infrastructure inventories. |
| `sync_cmd.py` | Incrementally update generated wiki pages. |
| `lint_cmd.py` | Validate wiki consistency. |
| `ci_check_cmd.py` | Run strict validation and write CI reports. |
| `hook_cmd.py` | Install post-commit hooks. |
| `trigger_cmd.py` | Run headless agent sync. |
| `generate_prompt_cmd.py` | Build IDE-agent sync prompts. |
| `context_cmd.py` | Produce token-budgeted source context. |
| `mcp_cmd.py` | Start the read-only MCP server. |
| `plugins_cmd.py` / `install_cmd.py` | Manage local plugin installs. |
| `team_cmd.py` | Manage shared team policy and generated-wiki conflict resolution. |
| `obsidian_cmd.py` | Export and check Obsidian mirror vaults. |
| `metrics_cmd.py` | Render local metrics summaries. |
| `review_cmd.py` | Run static wiki-aware review reports. |
| `migrate_cmd.py` | Reconcile legacy generated pages. |
| `upgrade_cmd.py` | Refresh managed schema, hook, and dir artifacts. |
| `uninstall_cmd.py` | Remove integration artifacts safely. |
| `bump_cmd.py` | Bump project version files. |
| `release_cmd.py` | Stamp changelog releases. |
| `status_cmd.py` | Report integration state. |

## Shared Services

`services/` contains reusable helpers:

- `schema.py`: managed agent constraint blocks and schema content.
- `io.py`: Markdown file read/write helpers.
- `source_snapshot.py`: one filtered source-tree walk shared by inventory,
  Docker/Compose discovery, package stamping, and cache decisions.
- `inventory_cache.py`: persistent built-in extractor cache used by lint, sync,
  and CI validation.
- `extractor_helpers.py`: explicit helper preparation and prepared-helper
  resolution for TypeScript, Go, and Rust extraction.
- `lockfile.py`: cross-platform sync lock.
- `circuit_breaker.py`: headless sync failure breaker.
- `paths.py`: source path normalization and shell quoting.
- `packages.py`: Python package discovery and inventory stamping.
- `plugins.py`: local plugin validation, installation, discovery, and template rendering.
- `team.py`: shared team policy, convention checks, and generated-wiki conflict resolution.
- `metrics.py`: local metrics events and summaries.
- `mcp_server.py`: MCP resource and tool wiring.
- `obsidian.py`: Obsidian mirror export and validation.
- `secure_file.py`: owner-private prompt/report file writing where supported.
- `versioning.py`: version file detection, reading, writing, and bumping.

## Configuration

`config.py` centralizes:

- Default wiki directory: `docs/llm_wiki`.
- Agent choices.
- CLI-agent and IDE-agent classification.
- Extractor registry.
- Path validation.
- Gitignore matching.
- Local agent config read/write.

## Extractor Registry

Extractors are registered by language:

- Python: `llm_wiki_cli.extractors.python_extractor:PythonExtractor`
- TypeScript: `llm_wiki_cli.extractors.ts_extractor:TypeScriptExtractor`
- Go: `llm_wiki_cli.extractors.go_extractor:GoExtractor`
- Rust: `llm_wiki_cli.extractors.rust_extractor:RustExtractor`

`extract_cmd.get_inventory_result()` loads built-in and installed plugin
extractors and aggregates their results.

Built-in extractors can receive precomputed source files from a `SourceSnapshot`.
Plugin extractors keep the older `extract(src_dir, only_files=None, deep=False)`
API for compatibility. Persistent inventory caching applies to built-in
extractor output only; plugin extractors run fresh.

TypeScript, Go, and Rust helpers are prepared by `prepare-extractors`. Normal
lint, CI, sync, bootstrap, migrate, and extract paths use prepared helper
assets only and do not run package installs or helper builds.

## Generated Wiki Pipeline

The core flow is:

1. Build a `SourceSnapshot` from one filtered source-tree walk.
2. Reuse the snapshot for language files, Docker/Compose candidates, package
   markers, and `.gitignore` fingerprinting.
3. Load reusable built-in extractor entries from the inventory cache when the
   caller enables cache options.
4. Run fresh built-in extractors, optionally in parallel for lint, sync, and
   CI.
5. Run plugin extractors through the compatibility API.
6. Build a shared inventory and stamp package metadata.
7. Resolve collision-aware entity and module page names.
8. Generate Markdown pages.
9. Rebuild `index.md`.
10. Append `log.md`.
11. Write or refresh `.llm-wiki-manifest.json`.

## Sync Pipeline

Incremental sync:

1. Load manifest.
2. Extract current inventory.
3. Repair invalid manifest source hashes without modifying pages.
4. Compare file hashes and known page names.
5. Stop broad source diffs unless the user passes `--force`.
6. Apply created, updated, deleted, moved, and collision-aware entity changes.
7. Skip no-op page writes when generated Markdown is unchanged.
8. Rebuild index and append log when a real sync applies changes.
9. Save a new manifest.

Small incremental syncs build relationships only for affected entities. Full
bootstrap and migrate paths use the indexed import resolver for relationship
generation.

## Hook and Agent Pipeline

`install-hook` writes one of two post-commit hooks:

- CLI-agent hook: starts `llm-wiki trigger-agent` with `nohup`.
- IDE-agent hook: runs `llm-wiki generate-prompt`.

`trigger-agent` protects execution with a lock, circuit breaker, diff size guard, prompt size guard, and timeout.

## Extension Points

Local plugins can register extractor, prompt-template, lint-rule, and skill
components. Team policy can require installed plugin rules or skills, and strict
validation includes those requirements.
