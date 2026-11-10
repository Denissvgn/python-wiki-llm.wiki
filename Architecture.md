# Architecture

This page describes the implementation structure of `agent-wiki-cli` for maintainers.

## Package Layout

```text
src/llm_wiki_cli/
  api.py
  cli.py
  config.py
  commands/
  extractors/
  services/
```

## CLI Entrypoint

`src/llm_wiki_cli/cli.py` defines the `argparse` command tree and dispatches to command modules. `src/llm_wiki_cli/api.py` exposes the supported Python source-adapter API for library callers.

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
| `hook_cmd.py` | Reject legacy hook-installation calls; retain compatibility imports for ownership checks. |
| `trigger_cmd.py` | Run explicit manual CLI-agent sync. |
| `generate_prompt_cmd.py` | Build sync prompts. |
| `context_cmd.py` | Produce token-budgeted source context. |
| `mcp_cmd.py` | Start the read-only MCP server. |
| `plugins_cmd.py` / `install_cmd.py` | Manage local plugin installs. |
| `team_cmd.py` | Manage shared team policy and generated-wiki conflict resolution. |
| `obsidian_cmd.py` | Export and check Obsidian mirror vaults. |
| `site_cmd.py` | Export and check static-site mirror directories. |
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
- `io.py`: Markdown file read/write helpers and explicit output artifact writing.
- `contracts.py`: stable machine-readable schema version constants for source-adapter outputs.
- `source_snapshot.py`: one filtered source-tree walk shared by inventory,
  Docker/Compose discovery, targeted infrastructure YAML discovery, package
  stamping, and cache decisions.
- `wiki_surface.py`: canonical page-kind registry for generated wiki root
  pages, directory-backed pages, architecture pages, MCP URI names, and mirror
  metadata.
- `relationships.py`: pure entity/callable relationship summary builder that
  derives class inheritance, class references, caller/callee links, and
  flow-membership data for later generated diagrams without writing pages.
- `documentation_queries.py`: pure read-only documentation graph query service
  over in-memory inventory, call edges, data-flow summaries, dependency
  analysis, and the wiki surface index for later API/MCP/context adapters.
- `module_maps.py`: pure module dependency mini-map summary builder that
  projects existing dependency analysis into bounded inbound/outbound, cycle,
  external-count, and package-collapsed data for later module-page diagrams.
- `inventory_cache.py`: persistent built-in extractor cache used by lint, sync,
  and CI validation.
- `extractor_helpers.py`: explicit helper preparation and prepared-helper
  resolution for TypeScript/JavaScript, Go, Rust, and Haskell extraction.
- `lockfile.py`: cross-platform sync lock.
- `circuit_breaker.py`: manual trigger-agent failure breaker.
- `paths.py`: source path normalization and shell quoting.
- `packages.py`: Python package discovery, literal packaging source roots, and
  inventory scope stamping.
- `python_imports.py`: source-relative Python module indexing shared by import
  consumers; ambiguous candidates remain separate from asserted graph edges.
- `python_calls.py`: shared binding-aware resolution for legacy and detailed
  Python call observations.
- `python_stdlib.py`: version-compatible standard-library module knowledge.
  The extractor companion `extractors/python_bindings.py` records lexical
  bindings without importing inspected application code.
- `plugins.py`: local plugin validation, installation, discovery, and template rendering.
- `team.py`: shared team policy, convention checks, and generated-wiki conflict resolution.
- `metrics.py`: local metrics events and summaries.
- `mcp_server.py`: MCP resource and tool wiring.
- `obsidian.py`: Obsidian mirror export and validation.
- `site_export.py`: pure static-site Markdown mirror export and validation for
  plain, MkDocs-compatible, and Docusaurus-compatible output, including
  generated MkDocs front matter and `mkdocs.yml` navigation plus Docusaurus
  front matter and `sidebars.json` metadata, with CI-friendly validation for
  links, front matter, duplicate ids, and output path containment.
- `secure_file.py`: owner-private prompt/report file writing where supported.
- `versioning.py`: version file detection, reading, writing, and bumping.

## Configuration

`config.py` centralizes:

- Default wiki directory: `docs/llm_wiki`.
- Agent choices.
- CLI-agent and IDE-agent classification.
- Extractor registry.
- Path validation, including source-root validation with an explicit external-source opt-in.
- Gitignore matching.
- Local agent config read/write.

## Extractor Registry

Extractors are registered by language:

- Python: `llm_wiki_cli.extractors.python_extractor:PythonExtractor`
- TypeScript/JavaScript: `llm_wiki_cli.extractors.ts_extractor:TypeScriptExtractor`
- Go: `llm_wiki_cli.extractors.go_extractor:GoExtractor`
- Rust: `llm_wiki_cli.extractors.rust_extractor:RustExtractor`
- Haskell: `llm_wiki_cli.extractors.haskell_extractor:HaskellExtractor`

`extract_cmd.get_inventory_result()` loads built-in and installed plugin
extractors and aggregates their results.

Built-in extractors can receive precomputed source files from a `SourceSnapshot`.
The snapshot excludes generated agent worktree copies such as `.claude/worktrees/**`
from default scans while still allowing exact explicit path selection.
Plugin extractors keep the older `extract(src_dir, only_files=None, deep=False)`
API for compatibility. Persistent inventory caching applies to built-in
extractor output only; plugin extractors run fresh.

TypeScript/JavaScript, Go, Rust, and Haskell use bundled helpers. Ordinary source
analysis can prepare a needed missing or stale helper in a managed cache;
language toolchains must already be installed. Explicit `prepare-extractors`
prewarms that cache. `--helper-preparation never` reuses validated assets without
setup; strict read-only, previews and dry runs never prepare helpers.
The Haskell helper emits syntax-only
inventory without typechecking the target project. Haskell dependency
reconciliation is a static advisory pass: Cabal manifests are parsed without
running Cabal, Stack `extra-deps` and Nix package hints are optional metadata,
and unknown imports are ignored rather than guessed.

## Source Adapter API

`llm_wiki_cli.api` is the supported import surface for tools that need extraction, context payloads, registry page metadata, or documentation graph answers without depending on command internals. It exports `extract_source(...)`, `build_context(...)`, `list_wiki_pages(...)`, `build_documentation_query_service(...)`, DS-501 query wrappers, `EXTRACT_SCHEMA_VERSION`, `BOOTSTRAP_SUMMARY_SCHEMA_VERSION`, and typed API exceptions.

The same surface exposes the protected calibration run, status, packet,
result, dispatch-receipt, and verification-report types plus the seven
calibration lifecycle functions. Embedding hosts that have separately
authenticated an external broker scope those calls with
`use_p0_calibration_host_broker_authenticator`; the core does not load a
provider or authentication adapter.

The API routes through the same inventory, context, canonical surface registry, surface-index, and documentation-query builders as the CLI, preserving source path validation and extractor failure handling while keeping command modules free to evolve internally.

## Generated Wiki Pipeline

The core flow is:

1. Build a `SourceSnapshot` from one filtered source-tree walk.
2. Reuse the snapshot for language files, Docker/Compose candidates, targeted
   infrastructure YAML candidates, package markers, and `.gitignore`
   fingerprinting.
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

`bootstrap --format json` records created, updated, and skipped files and emits a `llm-wiki-bootstrap-summary/v1` summary. `bootstrap --source-adapter` skips agent constraint-file updates so writes stay under `--wiki-dir`.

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

## Explicit Maintenance and Legacy Hook Cleanup

Maintenance and prompt generation run through explicit commands. The legacy
hook installer is removed. `services/legacy_hooks.py` recognizes historical
script templates and shares ownership inspection and guarded deletion between
upgrade and uninstall. Status interfaces report verified legacy residue.

`upgrade` removes unmodified library hooks from ordinary Git directories, linked
worktree common directories, and repository-local `core.hooksPath` locations.
Customized, unrelated, and external/global hooks remain user-managed.

`trigger-agent` remains an explicit manual CLI-agent path protected by a lock,
circuit breaker, diff size guard, prompt size guard, and timeout.

## Extension Points

Local plugins can register extractor, entry-point detector, diagram-style,
prompt-template, lint-rule, and skill components. Entry-point detector hooks run
inside the same deterministic entrypoint pipeline as built-in detectors: they
receive the extracted inventory, return normalized entry-point records, and
surface failures as warnings while built-in detection continues. For `extract`,
`bootstrap`, and `sync`, entry-point detector and diagram-style hooks are
discovered from the scanned source root before falling back to cwd-installed
components. Diagram-style hooks return normalized flowchart style hints only;
Markdown emission, labels, and href sanitization remain owned by the core
diagram renderers. Team policy
can require installed plugin rules or skills, and strict validation includes
those requirements.
