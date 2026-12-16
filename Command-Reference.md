# Command Reference

For complete Python, FastAPI, Go HTTP, and plugin projects with commands and expected output, see [[Examples|Examples]].

The package installs the `llm-wiki` command. These pages follow the current
source checkout. Run `llm-wiki --version` and check the relevant command's
`--help` for the installed version. For a local checkout, see
[[Installation and Requirements|Installation-and-Requirements]].

For the complete command hierarchy, choices and declared defaults from the
provider you installed, export its versioned reference data:

```bash
llm-wiki reference cli --format json --output reports/cli-contract.json
llm-wiki reference behavior --format markdown --output reports/behavior.md
```

Parser defaults and effective setup defaults have separate meanings. See
[[Public Behavior Reference|Public-Behavior-Reference]] for the owning setup,
storage, task and installed-skill declarations.

```bash
llm-wiki --version
```

## `init`

Scaffold generated wiki structure and agent rules.

```bash
llm-wiki init --agent copilot
llm-wiki init --agent claude --wiki-dir docs/llm_wiki
llm-wiki init --agent copilot --no-quality-hints
llm-wiki init --agent generic --issue-reporting
```

Important flags:

- `--agent`: one of `claude`, `cursor`, `copilot`, `aider`, `opencode`,
  `generic`. When omitted, `init` reuses the stored agent or defaults to
  `generic` for a new project.
- `--wiki-dir`: wiki directory to create, default `docs/llm_wiki`.
- `--no-quality-hints`: omit extra editing quality guidance from agent constraints.
- `--issue-reporting` / `--no-issue-reporting`: include or omit local agent
  instructions for recording `llm-wiki` tool failures. The instructions are
  off by default and never submit reports automatically.

`init` creates the registry-standard directories `entities/`, `modules/`,
`workflows/`, `flows/`, `guides/`, and `infrastructure/`, plus `index.md` and `log.md`.
New setup installs the managed `wiki-reference` skill by default.
It does not create optional `dependencies.md` or `load-order.md` placeholders.

## `bootstrap`

Generate the first wiki for an existing codebase. Bootstrap accepts a new wiki or an untouched `init` scaffold. Use `sync` for an existing managed wiki, and `migrate --dry-run` to inspect a legacy wiki. The compatibility `--overwrite` option is rejected before changing files.

```bash
llm-wiki bootstrap --src-dir . --wiki-dir docs/llm_wiki
llm-wiki bootstrap --depth shallow
llm-wiki bootstrap --skip-workflows
llm-wiki bootstrap --skip-flows
llm-wiki bootstrap --skip-data-flow
llm-wiki bootstrap --skip-dependencies
llm-wiki bootstrap --api-contracts
llm-wiki bootstrap --openapi-file openapi.yaml
llm-wiki bootstrap --dependency-graph-detail package
llm-wiki bootstrap --include-tests go
llm-wiki bootstrap --helper-cache-dir .cache/llm-wiki-helpers
llm-wiki bootstrap --format json --source-adapter
llm-wiki bootstrap --src-dir /path/to/repo --allow-external-src --wiki-dir docs/llm_wiki
```

Important flags:

- `--src-dir`: source directory to scan.
- `--wiki-dir`: wiki output directory.
- `--depth shallow|full`: `full` is default.
- `--skip-workflows`: skip call-graph workflow pages.
- `--skip-flows`: skip user-flow pages.
- `--skip-data-flow`: keep user-flow pages but omit the generated `## Data flow` section.
- `--skip-dependencies`: skip `dependencies.md` and `load-order.md` architecture pages.
- `--api-contracts`: generate the optional static FastAPI contract inventory at
  `api-contracts.md` and concise contract sections on matching HTTP flows.
- `--openapi-file PATH`: use a source-root-contained OpenAPI 3.0/3.1 JSON or
  YAML export authoritatively; implies `--api-contracts` and full depth.
- `--dependency-graph-detail module|package|auto`: choose full module graphs,
  top-level package graphs, or automatic large-graph collapse; default is
  `auto`.
- `--include-tests go`: include Go `_test.go` files in extraction and generated module pages.
- `--helper-cache-dir PATH`: use prepared TypeScript/JavaScript, Go, Rust and Haskell extractor helpers from `PATH`.
- `--format text|json`: use normal text progress output or print one machine-readable bootstrap summary to stdout.
- `--source-adapter`: skip agent constraint updates so bootstrap writes only under `--wiki-dir`.
- `--allow-external-src`: allow `--src-dir` to point at a trusted source tree outside the current working directory.

Bootstrap diagnostics use stderr in text and JSON modes. Contract rejections exit with code 2, and extraction failures exit with code 1.

Full-depth bootstrap generates user-flow pages with `## Call sequence`,
generated static `## Data flow`, a boundary-effects table, static-analysis gaps,
and editable `## Behavior`. Use `--skip-data-flow` when a project wants the
call sequence and editable behavior notes without data-flow heuristics. Python
process-flow pages expand statically visible `__main__` wrappers such as
`asyncio.run(main_entry())` into the wrapped entrypoint and list related
internal import dependencies separately from modules reached by calls. Large
call-sequence diagrams select up to 30 representative interactions. Rendering
limits can shorten the overview further. Read the omission notes and the
evidence tables alongside the diagram.
It also generates dependency architecture pages unless `--skip-dependencies` is
used. It renders `index.md` as a registry-backed landing page with a surface
overview table, page-kind counts, grouped user-flow links, dependency
architecture links when present, and a log link. Full-depth entity pages include
generated `## Relationships` diagrams and tables when relationship metadata
exists. Module pages include generated `## Local dependency map` mini-maps when
dependency analysis is enabled.
Generated Mermaid diagrams, generated tables, links, headings, and canonical
filenames are CLI-owned structure; edit semantic sections such as descriptions,
`## Behavior`, `api-contracts.md` `## Notes`, custom `index.md` notes, and
`log.md` summaries. Static analysis never imports the FastAPI application. The production API graph excludes test-origin applications, routers, aliases, and mounts, including mounts added by a test to an imported production app. Raw test declarations remain available in the extraction inventory; legitimate production apps and mount contexts are preserved.

For repositories with TypeScript/JavaScript, Go, Rust, or Haskell sources,
install the language toolchain. Ordinary bootstrap can prepare a needed missing
or stale bundled helper automatically. Prewarm explicitly before offline or
strictly read-only work:

```bash
llm-wiki prepare-extractors --src-dir .
```

## `prepare-extractors`

Prepare TypeScript/JavaScript, Go, Rust, and Haskell helper assets outside the
lint, CI, and extraction hot path.

```bash
llm-wiki prepare-extractors --src-dir .
llm-wiki prepare-extractors --src-dir /path/to/repo --allow-external-src --cache-dir .cache/llm-wiki-helpers
llm-wiki prepare-extractors --language typescript --language go --language rust
llm-wiki prepare-extractors --language haskell
llm-wiki prepare-extractors --cache-dir .cache/llm-wiki-helpers
```

Pass `--allow-external-src` only when `--src-dir` points to a trusted source
root outside the current project. The flag relaxes source reads only; helper
cache paths remain explicit caller-selected outputs, and wiki/output write
paths keep their normal project-root guards.

When `--language` is omitted, the command prepares only helpers needed by the
current source tree. The helper cache root is resolved in this order:

1. `--cache-dir`.
2. `LLM_WIKI_CACHE_DIR`.
3. The nearest Git directory, under `.git/llm-wiki-extractors/`.

This list describes explicit `prepare-extractors`. Ordinary automatic setup
uses a shared managed user cache and can reuse an existing valid project helper.
For a fixed offline location, keep `LLM_WIKI_CACHE_DIR` consistent or pass the
preparation output path explicitly as `--helper-cache-dir` to source commands.

Ordinary source analysis uses `--helper-preparation auto` and can prepare a
needed missing or stale bundled helper. It may download locked dependencies
or compile the helper; language toolchains must already be installed and
project dependencies are not changed. Use `--helper-preparation never` after
prewarming for offline work. Strict read-only, preview and dry-run modes
never prepare helpers. The Haskell helper emits syntax-only inventory without typechecking the
target project. Haskell dependency reconciliation is static: Cabal
`build-depends` are parsed without running Cabal, Stack `extra-deps` and Nix
hints are optional advisory metadata, and unknown imports are ignored rather
than guessed. GHC 9.6.x is the supported Haskell helper toolchain for this
release; newer GHC 9.x releases are best-effort, and older or malformed GHC
version output fails during helper preparation.
Pass the same base directory to consuming commands with `--helper-cache-dir`:

```bash
llm-wiki sync --cache-dir .cache/llm-wiki-inventory --helper-cache-dir .cache/llm-wiki-helpers
```

For inventory-producing commands, `--cache-dir` controls only
`llm-wiki-inventory-cache.json`; `--helper-cache-dir` controls prepared
TypeScript/JavaScript, Go, Rust and Haskell helper lookup.

## `extract`

Print source structure as JSON.

```bash
llm-wiki extract --src-dir .
llm-wiki extract --src-dir . --changed
llm-wiki extract --src-dir . --summary
llm-wiki extract --src-dir . --paths src/example.py
llm-wiki extract --src-dir . --deep
llm-wiki extract --src-dir . --deep --openapi-file openapi.json
llm-wiki extract --src-dir . --package my_package
llm-wiki extract --src-dir . --include-empty
llm-wiki extract --src-dir . --include-tests go
llm-wiki extract --src-dir . --summary --read-only --output sources/code.json
llm-wiki extract --src-dir /path/to/repo --allow-external-src --summary
```

Use this to inspect what the CLI can see before bootstrapping or syncing. The
JSON output keeps `schema_version: "llm-wiki-extract/v1"`. Deep Python
functions expose every declaration-order parameter kind, while model/type
records may include Pydantic required/nullability/default/factory state,
aliases, constraints, descriptions/examples, `Annotated` metadata,
validators/config, enums, literals, and type aliases. Per-file
`frameworks.fastapi` declarations and top-level `api_contracts` are optional
additions; uncertainty is reported as `unknowns` or diagnostics. HTTP entry
points retain one flow per handler and may add a `routes` list.

`--openapi-file` requires `--deep`, resolves relative to `--src-dir`, must stay
inside that root, and accepts OpenAPI 3.0/3.1 JSON or YAML. OpenAPI operations
and wire fields are authoritative; static analysis supplies source/module/
entity/flow links and mismatch diagnostics. Local component references are
resolved, while external references are diagnosed and never fetched.

The payload also includes `inventory` plus optional `docker`,
`unsupported_sources`, `entrypoints`, `data_flows`, and `dependencies` blocks.
Deep callable records may carry bounded `data_effects` and `calls` argument
summaries. Installed entry-point detector plugins contribute to the same flow
inventory, with isolated failures reported under top-level `warnings`.

Go `_test.go` files remain excluded unless `--include-tests go` is supplied.
JavaScript uses the prepared TypeScript helper and retains module-only signals;
supported Node `createServer`, Go `net/http`, and Haskell Servant/Warp patterns
can create HTTP entry points. Generated/minified JavaScript bundles and agent
worktree copies stay excluded by default, while exact `--paths` can opt into a
specific file. Haskell uses its prepared helper and no longer appears as an
unsupported source when that helper is available.

With `--changed`, `--paths`, `--package`, or `--summary`, top-level flow and
dependency blocks describe the emitted inventory before summary collapse.
Inventory keys remain POSIX paths relative to `--src-dir`; `--output` writes
the JSON directly, `--read-only` documents source-adapter use, and
`--allow-external-src` opts into a trusted source root outside the current
working directory.

## `sync`

Incrementally update generated pages for changed source files.

```bash
llm-wiki sync --src-dir . --wiki-dir docs/llm_wiki
llm-wiki sync --src-dir . --wiki-dir docs/llm_wiki --jobs 1
llm-wiki sync --src-dir /path/to/repo --wiki-dir docs/llm_wiki --allow-external-src
llm-wiki sync --cache-stats
llm-wiki sync --rebuild-cache
llm-wiki sync --no-cache
llm-wiki sync --cache-dir .cache/llm-wiki-inventory --helper-cache-dir .cache/llm-wiki-helpers
llm-wiki sync --include-tests go
llm-wiki sync --force
llm-wiki sync --no-preserve-semantic
llm-wiki sync --initialize-surfaces flows,dependencies --flow-category http --exclude-tests --dry-run
llm-wiki sync --initialize-surfaces api-contracts --openapi-file openapi.yaml --dry-run
llm-wiki sync --clear-openapi-file
```

Use `sync --rebuild-knowledge` to force the full knowledge builder independently
of `--no-cache`. After a successful sync establishes its input commitments,
unchanged built-in, ungoverned runs can reuse validated knowledge without
rebuilding graphs or rewriting artifacts. Source/configuration, Markdown,
assets, implementation, and lifecycle changes invalidate reuse. Python cache
entries also retain per-source import and data-effect observations.

Sync, lint, and CI accept `--progress auto|always|never` and
`--progress-format text|json`. Events are flushed to stderr; result JSON stays
on stdout. Automatic mode emits interactive phases and long-running
non-interactive heartbeats. A heartbeat describes process activity.

`sync` requires a manifest from `bootstrap` or a pre-existing wiki that can be seeded.

Important flags:

- `--jobs JOBS`: run sequentially with `1` for interactive/unknown-capacity
  environments, or opt into a positive concurrency limit or `auto` only with
  isolated or explicitly reserved capacity.
- `--no-cache`: disable inventory cache load and save for this run.
- `--rebuild-cache`: ignore any existing inventory cache and write a fresh one.
- `--cache-stats`: print human-readable cache diagnostics after sync output.
- `--cache-dir PATH`: read and write `llm-wiki-inventory-cache.json` under
  `PATH`.
- `--helper-cache-dir PATH`: use prepared TypeScript/JavaScript, Go, Rust and Haskell extractor helpers from
  `PATH` instead of deriving helper lookup from the inventory cache location.
- `--include-tests go`: include Go `_test.go` files in the synced inventory.
- `--allow-external-src`: allow `--src-dir` to point at a trusted source tree
  outside the current working directory; `--wiki-dir` still uses the
  project-root write guard.
- `--force`: authorize broad updates and stale generated-surface retirement,
  including authored `Behavior` on retired surfaces. Inspect the matching
  `--dry-run` proposal first. This flag does not waive ownership or integrity
  checks, and a preview is not a saved approval token.
- `--initialize-surfaces flows,dependencies,api-contracts`: selectively create
  missing optional surfaces and persist their policy; comma-separated values
  and repeated uses are accepted.
- `--flow-category CATEGORY`: repeatable flow filter used only with explicit
  flow initialization.
- `--exclude-tests`: exclude common cross-platform test paths from requested
  flow/dependency analysis.
- `--dry-run`: preview ordinary sync or optional-surface initialization without
  wiki, manifest, projection, log, or cache writes.
- `--verify` runs strict checks with `--require-fresh` after writing the wiki.
  It cannot be combined with `--dry-run`. If validation reports an issue,
  sync exits with status 1 and leaves the written wiki available for review.
- `--openapi-file PATH`: enable API contracts and persist the relative
  OpenAPI path, hash and format in the manifest.
- `--clear-openapi-file`: clear persisted OpenAPI authority and regenerate
  from static declarations; mutually exclusive with `--openapi-file`.
- `--no-preserve-semantic`: regenerate semantic descriptions from the current
  extractor output instead of preserving user-authored descriptions.

By default, `sync` uses the same safe inventory cache as `lint` when a Git
directory is available. It also preserves user-authored semantic descriptions
while refreshing generated metadata, repairs manifests with invalid source
hashes without modifying wiki pages, stops broad diffs unless `--force` is
provided, and skips page rewrites when generated Markdown is unchanged.

After absent and warm-cache work is removed, sync writes one flushed
`Extractor plan:` line to stderr before extraction. It reports the raw requested
jobs value, resolved integer limit, eligible parallel-plan count, effective
workers, and deterministic parallel, sequential, and cache-elided plan ids.

For entity and module pages, `sync` keeps generated `## Relationships` and
`## Local dependency map` sections current when another changed source file
alters relationship or dependency data. These generated sections are refreshed
without rewriting user-authored semantic descriptions or table descriptions.
Older module pages without a generated local dependency map are left unchanged.

If `dependencies.md` or `load-order.md` already exists, `sync` regenerates those
architecture pages from the current dependency analysis and keeps their
human-authored `## Notes` sections unless `--no-preserve-semantic` is set.
Architecture pages are content-aware: unchanged generated Markdown is not
rewritten. Wikis that skipped dependency pages, or do not have them yet, are left
unchanged.

When existing `flows/*.md` pages are present, `sync` refreshes their generated
call-sequence and `## Data flow` sections from current source while preserving
the human-authored `## Behavior` section by default.

Initialization is surface-only: ordinary entity/module changes are counted and
deferred, while only missing requested pages plus index/log/surface-index and
manifest policy are written. Persisted category policy prevents a later sync
from broadening an HTTP-only backfill. API contracts preserve `## Notes`; a
specification-only hash change bypasses the source-clean early return.

When `sync` rebuilds `index.md`, it regenerates the landing-page overview and
per-surface links from the registry and current inventory. With semantic
preservation enabled, old custom top-level index sections are kept at the end,
and old free-form intro text is migrated under `## Notes`.

Use custom top-level index sections to classify pages outside the built-in
surfaces without breaking strict lint. For example, a wiki can keep
`## Configuration Docs` with links such as
`config_docs/recording_rules_yml.md` and `config_docs/grafana_dashboards.md`;
`sync` preserves that section by default, and `lint --strict` treats those linked
pages as indexed. `--no-preserve-semantic` regenerates a clean index and removes
those custom sections.

The `## Notes` sections are the agent-owned semantic layer for architecture
pages. Use them to explain intentional cycles, dynamic imports, side effects,
load-order caveats, and dependency rationale that static extraction cannot
prove.

## `lint`

Validate wiki health.

```bash
llm-wiki lint --wiki-dir docs/llm_wiki --src-dir .
llm-wiki lint --strict --wiki-dir docs/llm_wiki --src-dir .
llm-wiki lint --strict --wiki-dir docs/llm_wiki --src-dir . --jobs 1 --cache-stats
llm-wiki lint --wiki-dir docs/llm_wiki --src-dir /path/to/repo --allow-external-src
llm-wiki lint --wiki-dir docs/llm_wiki --src-dir . --profile
llm-wiki lint --no-cache
llm-wiki lint --rebuild-cache
llm-wiki lint --media-size-warn-bytes 4194304
```

Returns exit code `1` when issues are found, so it can be used in CI.

Important flags:

- `--strict`: include manifest freshness and generated-wiki structure checks.
- `--jobs JOBS`: run fresh built-in extractor work sequentially by default,
  with `auto` or a positive integer for opt-in parallelism only in an isolated
  terminal or explicitly capacity-reserved CI runner.
- `--profile`: print one JSON object to stdout containing lint results,
  diagnostics, phase timings, and additive `execution.extractor_jobs` metadata
  with requested/resolved jobs, eligible/effective counts, and deterministic
  parallel/sequential/cache-elided plan ids.
- `--cache-stats`: include cache diagnostics in human output, or a top-level
  `cache` object when combined with `--profile`.
- `--no-cache`, `--rebuild-cache`, `--cache-dir PATH`: control the persistent
  inventory cache.
- `--helper-cache-dir PATH`: use prepared TypeScript/JavaScript, Go, Rust and Haskell extractor helpers from a
  separate cache directory.
- `--include-tests go`: lint against an inventory that includes Go `_test.go`
  files.
- `--allow-external-src`: allow `--src-dir` to point at a trusted source
  tree outside the current working directory; `--wiki-dir` remains under
  the project-root write guard.
- `--media-size-warn-bytes`: warning threshold for referenced media assets
  under `assets/`; default is 2 MB.

With `--profile`, stdout stays valid JSON even when a source extractor fails;
the failure is reported as an `extractor_failure` issue and the process exits
`1`. The pre-execution `Extractor plan:` diagnostic is written only to stderr.
Default report serialization and MCP lint responses omit execution metadata.

When `dependencies.md` or `load-order.md` exists, lint also reruns dependency
analysis. Import cycles, undeclared dependencies, and unused declared
dependencies are warning diagnostics and do not make the command fail by
themselves; stale architecture pages with no current source modules are issues.
Nested Python `pyproject.toml` and `requirements*.txt` manifests plus
TypeScript/JavaScript manifests are scoped to their directory subtrees. Python
import/distribution aliases such as `grpc` -> `grpcio` and local monorepo
distributions discovered from package manifests participate in dependency
reconciliation. TypeScript path aliases from the nearest `tsconfig.json` are
resolved before imports are classified as external packages. Generic internal
import matching is scoped by the importer's language before external dependency
reconciliation, so same-stem files in other languages do not consume external
imports. Dependency manifests inside generated agent worktree copies,
gitignored directories, and other paths outside the default source snapshot
boundary are ignored during reconciliation. Haskell Cabal manifests are scoped
by nearest manifest
directory; Stack `extra-deps` and Nix hints are optional only, and the Haskell
classifier reports only explicit known module-prefix mappings.
Generated JavaScript static bundles that default snapshots exclude are reported
as info diagnostics, not failures.
When generated entity/module diagram sections exist, lint validates Mermaid
`click` links as hard broken-link issues and reports over-large generated
diagrams as warning diagnostics with page and section targets.
When semantic wiki pages embed local image or video files, lint validates those
targets separately from Markdown page links. Inline media links,
reference-style images, raw media HTML, and local `srcset` candidates are
recognized; fenced examples are ignored by the media pass. Missing media is a
hard `media_link_broken` issue. Missing image alt text, media over the
configured size threshold, unreferenced files under `assets/`, media outside
the preferred `assets/` convention, unrecognized non-hidden files under
`assets/`, and symlinked media that resolves outside the wiki root are warning
diagnostics: `media_missing_alt_text`, `media_oversize`, `media_orphan`,
`media_outside_assets`, `asset_unrecognized_type`, and
`media_symlink_escape`.
When flow pages exist, lint also reports generated data-flow gaps, such as
unresolved calls that static analysis cannot classify, as warning diagnostics.

## `ci-check`

Run strict local wiki validation and write a CI report. Check the command's
exit status. In JSON output, inspect the top-level `ok` and `issue_count`
fields, then review the individual issues.

| Goal | Option | How to read the result |
| --- | --- | --- |
| Check the wiki after a refresh | `--require-fresh` | A stale manifest fails validation even when trunk ownership would otherwise allow a pending refresh. |
| Inspect native knowledge freshness | `--knowledge-drift-report` | Includes diagnostic findings. Those findings alone do not fail the job. |
| Review public documentation | Run `docs impact` separately | Follow each mapped topic to its public page and review the wording. |

A local integrity result does not certify every generated row against two Git
revisions or establish editorial readiness. If an entry point is ambiguous or
a trace is incomplete, inspect the source and the affected destinations.

```bash
llm-wiki ci-check --src-dir . --wiki-dir docs/llm_wiki --jobs 1 --require-fresh --knowledge-drift-report --format json
llm-wiki ci-check --src-dir . --wiki-dir docs/llm_wiki
llm-wiki ci-check --src-dir . --wiki-dir docs/llm_wiki --jobs 1
llm-wiki ci-check --src-dir . --wiki-dir docs/llm_wiki --helper-cache-dir .cache/llm-wiki-helpers
llm-wiki ci-check --src-dir . --wiki-dir docs/llm_wiki --include-tests go
llm-wiki ci-check --src-dir /path/to/repo --wiki-dir docs/llm_wiki --allow-external-src
llm-wiki ci-check --format json --report .git/llm-wiki-ci-report.md
llm-wiki ci-check --format markdown
llm-wiki ci-check --report ../artifacts/llm-wiki-report.md
```

`ci-check` uses the inventory cache by default when a Git directory is
available. `--report` is an explicit output path: relative paths resolve from
the current working directory, absolute paths are allowed, and parent
directories are created. Local metrics writes are best-effort and never change
the validation exit code.
`--format json` adds the same `execution.extractor_jobs` object as lint profile
output while its pre-execution plan line stays on stderr. Text and Markdown
reports omit that object.
For trusted source roots outside the runner workspace, pass
`--allow-external-src`; `--wiki-dir` remains constrained to the current project
root.

Dependency and unsupported-source diagnostics are included in text, markdown,
and JSON output. Diagnostic-only reports still exit `0`, so coverage notices and
dependency warnings do not fail CI by themselves.

`ci-check` accepts `--cache-dir`, `--no-cache`, `--rebuild-cache`, and
`--cache-stats`. `--no-report` disables the Markdown file and is mutually
exclusive with `--report PATH`.

```bash
llm-wiki ci-check --format json --report-schema v2 --comparison-policy exact-v1 --no-report --cache-dir .cache/llm-wiki-inventory
```

Automatic JSON output uses `llm-wiki-ci-check/v1` for legacy knowledge and
`llm-wiki-ci-check/v4` for migrated knowledge carrying analysis compatibility
metadata. Opt-in v2 adds `runtime.cache`, `runtime.report`, `check_exit_code`,
and `command_exit_code`. Explicit v2 and v3 formats require
`--comparison-policy exact-v1` for migrated knowledge. The top-level integrity
result and process exit remain the blocking result; health and drift fields
retain their separate diagnostic meaning.
Report status is `written`, `disabled`, or `failed`. An implicit report failure
preserves check output and exit `0`/`1`; an unusable explicit destination or a
late required-report failure exits `2`. Computed findings remain available
when a report fails after validation.

## `install-hook`

Removed. Use explicit `sync`, `lint`, and `generate-prompt` commands.
`llm-wiki upgrade` removes recognized, unmodified legacy hooks; it preserves
customized and unrelated scripts.

## `trigger-agent`

Explicitly run a CLI agent against the last commit diff.

```bash
llm-wiki trigger-agent --agent claude
llm-wiki trigger-agent --agent claude --timeout 600
llm-wiki trigger-agent --agent claude --max-diff-lines 2000
llm-wiki trigger-agent --agent claude --max-prompt-bytes 3000000
llm-wiki trigger-agent --reset-breaker
llm-wiki trigger-agent --agent claude --force
```

IDE agents are rejected by this command because they do not expose a CLI process
for manual trigger-agent execution.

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
llm-wiki context --request request.json --src-dir . --wiki-dir docs/llm_wiki
llm-wiki context --budget 12000 --format json --focus all --read-only --output context.json
llm-wiki context --src-dir /path/to/repo --allow-external-src --budget 12000 --focus all
```

Explicit legacy protocol requests use `llm-wiki-context/v1` with `budget_tokens`, `focus`,
`format`, and optional `filters`. `filters.language` and `filters.module` scope the budgeted `files` payload; `filters.symbol`, `filters.entrypoint`, and `filters.surface` add bounded `graphs` or `surface` sections. `--wiki-dir PATH` selects the canonical wiki surface metadata for those graph and surface filters. `--output PATH` writes JSON or Markdown directly. `--read-only` guarantees no wiki, hook, manifest, local config, helper-preparation, or cache writes except an explicit `--output` artifact.

Current packet requests without a protocol use v2; v3 requests declare the
outer delivery format. Ordinary context calls without `--knowledge-mode`
preserve the legacy response. See
[[Wiki as Context Protocol|Wiki-as-Context-Protocol]] for the current packet,
task and compatibility interfaces.

Budget, focus, and filters bound the payload after a full deep source inventory;
they do not make context a partial or computationally cheap scan. Broad work
should run one serialized `--budget 8000 --focus changed --read-only` context
command, then read only selected pages. Narrow supplied-diff/file work should
skip context and use the wiki index for navigation. Context emits a fixed
sequential `Extractor plan:` line to stderr without changing stdout, output
files, Python API results, or the `llm-wiki-context/v1` response shape.

## Python API

Library consumers can use the supported source-adapter API instead of importing command internals:

```python
from llm_wiki_cli.api import (
    build_context,
    build_documentation_query_service,
    callers,
    extract_source,
    list_wiki_pages,
)

extract_payload = extract_source(".", summary=True)
context_payload = build_context(
    ".",
    budget=12000,
    focus="all",
    filters={"symbol": "run", "surface": "flows"},
    wiki_dir="docs/llm_wiki",
)
pages = list_wiki_pages("docs/llm_wiki")
service = build_documentation_query_service(".", wiki_dir="docs/llm_wiki")
caller_graph = callers("run", service=service)
```

The API exports schema constants, registry page metadata, DS-501 graph query wrappers, and typed exceptions: `EXTRACT_SCHEMA_VERSION`, `BOOTSTRAP_SUMMARY_SCHEMA_VERSION`, `LlmWikiApiError`, `ExtractionError`, and `PathPolicyError`.

See [[Codebase Source Integration|Codebase-Source-Integration]].

## `mcp`

Run a local MCP server exposing read-only wiki tools and resources.

```bash
llm-wiki mcp --wiki-dir docs/llm_wiki --src-dir .
llm-wiki mcp --transport http --host 127.0.0.1 --port 8765 --path /mcp
llm-wiki mcp --transport http --allowed-origin http://127.0.0.1:3000
```

HTTP mode defaults to `/mcp` and loopback-only access. Use `--allowed-origin` only for trusted local browser-based clients.
The server exposes registry-backed read-only resources, search, and status
counts for index, log, entities, modules, workflows, guides, flows,
infrastructure, dependencies, and load order. It also exposes `get_flow(flow_id)`,
`get_architecture_page(page)`, and structured graph queries such as
`query_graph({"type": "callers", "value": "run", "limit": 20})`.

See [[MCP Server|MCP-Server]].

## `install` and `plugins`

Install and manage local plugins.

```bash
llm-wiki install ./vendor/my-plugin --yes
llm-wiki install ./vendor/my-plugin --dry-run
llm-wiki plugins list
llm-wiki plugins validate ./vendor/my-plugin
llm-wiki plugins samples list
llm-wiki plugins samples export documentation-hooks --dest vendor/documentation-hooks
llm-wiki plugins remove my-plugin
```

See [[Plugins and Skills|Plugins-and-Skills]].

`entrypoint_detector` components are runtime hooks for framework-specific user
flow discovery. Each hook receives the extracted inventory and returns
`{category, file, symbol, label}` records; invalid records or hook failures are
warnings in `extract --deep`, `bootstrap`, and `sync`. `diagram_style`
components can style generated flowcharts through bounded direction, class, and
color hints without mutating Markdown or raw Mermaid content.

Runtime hook discovery is source-root-first for `extract --deep`, `bootstrap`,
and `sync`: installed components under the scanned `--src-dir` are used before
cwd fallback components. The fallback exists for older workflows that installed
plugins relative to the current working directory.

## `team`

Manage shared team policy and generated-wiki conflict resolution.

```bash
llm-wiki team init --wiki-dir docs/llm_wiki
llm-wiki team check --src-dir . --wiki-dir docs/llm_wiki
llm-wiki team check --src-dir /path/to/repo --allow-external-src --wiki-dir docs/llm_wiki
llm-wiki team resolve-conflicts --wiki-dir docs/llm_wiki
llm-wiki team resolve-conflicts --write --wiki-dir docs/llm_wiki
```

`team check --allow-external-src` permits trusted source reads outside the
current project. `team resolve-conflicts` remains wiki-write scoped and does not
need the source-read flag.

See [[Team Workflows|Team-Workflows]].

## `obsidian`

Export and check an Obsidian-friendly mirror of the canonical wiki.

```bash
llm-wiki obsidian export --wiki-dir docs/llm_wiki --vault-dir ~/Vaults/project
llm-wiki obsidian check --wiki-dir docs/llm_wiki --vault-dir ~/Vaults/project
llm-wiki obsidian install-plugin --vault-dir ~/Vaults/project
```

See [[Obsidian Integration|Obsidian-Integration]].

## `docs`

Prepare and supervise a standalone human-documentation workspace. These
commands do not install target agent instructions or invoke a model.

```bash
llm-wiki docs prepare \
  --workspace ./project-docs \
  --baseline bootstrap-source \
  --src-dir /path/to/project \
  --allow-external-src \
  --site-name "Project"

llm-wiki docs prepare \
  --workspace ./project-docs \
  --baseline existing-wiki \
  --input-wiki-dir /path/to/project/docs/llm_wiki \
  --src-dir /path/to/project \
  --wiki-freshness require-current \
  --allow-external-src \
  --site-name "Project"

llm-wiki docs status --workspace ./project-docs --format json
llm-wiki docs packet --workspace ./project-docs --stage wiki-enrichment --format markdown
llm-wiki docs record-result --workspace ./project-docs --result ./result.json --format json
llm-wiki docs verify --workspace ./project-docs --format json --no-advance
llm-wiki docs export --workspace ./project-docs --format mkdocs --output-format json
```

Important preparation flags:

- `--baseline bootstrap-source|existing-wiki`: choose exactly one explicit
  deterministic baseline.
- `--input-wiki-dir`: required for existing-wiki adoption; the input remains
  read-only and prior LLM enrichments are preserved for grounding/reuse.
- `--wiki-freshness require-current|refresh-snapshot|allow-unverified`: fail
  closed, rebuild only the workspace copy, or accept a visibly limited
  source-unverified snapshot.
- `--project-brief`, `--intake-file`, `--audience`, and
  `--audience-intent`: record trusted human intent once for resume.
- `--observe-live-service`: record caller authorization only; requires
  `--capture-dir` and does not make a request in the core.
- `--semantic-budget` and `--adjustment-loop-limit`: bound semantic P1 work
  and review adjustments.
- `--site-format`, `--link-mode`, and `--file-friendly`: persist distribution
  and built-link contracts.
- `--refresh`: archive the owned run and rebuild explicitly. A later source
  revision carries prior agent-owned semantic prose into continuation work that
  must be grounded again.

Compatible repeated preparation resumes the same run. Changing roots,
freshness, budget, format, link mode, loop limit, or plugin trust without
`--refresh` fails instead of silently reusing old options.

`docs export --build --builder-command ...` can run explicit installed builder
argv without a shell. It never deploys remotely. See
[[Standalone Documentation Workspaces|Standalone-Documentation-Workspaces]]
for the packet/result schema and trust boundary.

### Protected calibration

Use a fresh protected root and exactly two matching documentation controls.
The paths below assume `/path/to/operator-calibration` is a dedicated operator
directory outside the source and implementation checkout; its controller,
controls, manifests, broker files, and pre-created packet directory are
siblings. Substitute equivalent absolute paths on Windows:

```bash
llm-wiki docs calibration prepare \
  --root /path/to/operator-calibration/controller \
  --control-workspace /path/to/operator-calibration/control-a \
  --control-workspace /path/to/operator-calibration/control-b \
  --execution-manifest /path/to/operator-calibration/execution-manifest.json
llm-wiki docs calibration admit \
  --root /path/to/operator-calibration/controller \
  --authority-grant /path/to/operator-calibration/authority-grant.json
llm-wiki docs calibration status \
  --root /path/to/operator-calibration/controller
llm-wiki docs calibration packet \
  --root /path/to/operator-calibration/controller \
  --role intake-a \
  --output /path/to/operator-calibration/packets/intake-a.json
llm-wiki docs calibration dispatch \
  --root /path/to/operator-calibration/controller \
  --role intake-a
llm-wiki docs calibration record-result \
  --root /path/to/operator-calibration/controller \
  --dispatch-receipt /path/to/operator-calibration/broker/dispatch-receipt.json \
  --result /path/to/operator-calibration/broker/agent-result.json
llm-wiki docs calibration verify \
  --root /path/to/operator-calibration/controller \
  --no-advance
```

`packet` requires an explicit output file. Use `dispatch` for the frozen local
OCI backend. Local dispatch exposes only one pre-created, size-limited result
file to the container and admission must prove that over-limit and sibling
writes are denied. `record-result` accepts the external receipt contract only
when an embedding host authenticates the broker outside its JSON; the ordinary
CLI does not expose an authenticator selector. An embedding Python host can
invoke the command or lifecycle API inside
`use_p0_calibration_host_broker_authenticator`. Successful verification stops
at a frozen pre-labeling intake and does not change the v1 default policy.

## `site`

Export and check a static-site-friendly mirror of the canonical wiki.

```bash
llm-wiki site export --wiki-dir docs/llm_wiki --out-dir site --format mkdocs --profile reference
llm-wiki site export --wiki-dir docs/llm_wiki --out-dir site --format mkdocs --profile user --site-name "Project Docs"
llm-wiki site export --wiki-dir docs/llm_wiki --out-dir site --format mkdocs --profile user --site-name "Project Docs" --file-friendly
llm-wiki site export --wiki-dir docs/llm_wiki --out-dir site --format mkdocs --dry-run --output-format json
llm-wiki site export --wiki-root sources/code_wikis --out-dir site --format docusaurus
llm-wiki site export --wiki sources/code_wikis/api --wiki sources/code_wikis/web --out-dir site
llm-wiki site check --wiki-dir docs/llm_wiki --out-dir site
llm-wiki site check --wiki-dir docs/llm_wiki --out-dir site --profile user --site-name "Project Docs"
llm-wiki site check --wiki-dir docs/llm_wiki --out-dir site --built-site-dir _site --link-mode http
llm-wiki site check --wiki-dir docs/llm_wiki --out-dir site --built-site-dir _site --link-mode file --profile user --site-name "Project Docs"
llm-wiki site check --wiki-root sources/code_wikis --out-dir site
llm-wiki site check --out-dir site --output-format json
```

MkDocs exports write page front matter plus `mkdocs.yml`. Docusaurus exports
write Docusaurus page front matter plus `sidebars.json`. Generated MkDocs and
Docusaurus labels may include page-id context when duplicate Markdown headings
would otherwise make navigation ambiguous. Plain exports can add `llm_wiki`
page front matter with `--front-matter`. `--profile reference` is the default
agent/reference mirror. `--profile user --site-name ...` writes a concise human
landing page, expects guide pages, and moves the generated inventory to
`generated-reference.md`; user-profile checks add quality gates for missing
guides, default site names, oversized landing pages, and placeholder text in
primary docs. Usage media should live under
`assets/<surface>/<page-stem>/<name>.<ext>`; `site export` copies referenced
media into the mirror, including page-local media outside `assets/` when it
resolves inside the wiki root, and reports asset operations separately from
page operations. Local `srcset` candidates are mirrored and checked too.
`--file-friendly` is MkDocs-only and targets direct disk handoffs by writing
direct-file-safe configuration. After a builder writes HTML,
`site check --built-site-dir _site --link-mode http|file` validates built links
and built media targets from `<img>`, `<video>`, `<source>`, and local
`srcset` attributes; `http`
accepts hosted MkDocs directory URLs, while `file` requires concrete `.html`
targets. `--wiki-root` and repeated `--wiki` enable opt-in
hub export/check for multiple source wikis, namespacing output under
`<out-dir>/<source_id>/` and grouping generated navigation by source ID. `site
check` separates hard `issues` from non-failing `warnings` in JSON and text
reports.

See [[Static Site Distribution|Static-Site-Distribution]].

## `skills`

List, export, and install bundled agent skills — `SKILL.md` workflow
directories (Claude Code-compatible) shipped inside the package under
`llm_wiki_cli/skills/`. The current installed inventory has 17 skills:
`agent-docs`, `attack-surface`, `dep-audit`, `dep-vuln-triage`, `doc-hub`, `doc-review`, `impact-analysis`, `infra-review`, `native-coding`, `onboarding-guide`, `publish-docs`, `usage-examples`, `user-docs-author`, `wiki-bootstrap`, `wiki-reference`, `wiki-semantic-enhance`, `wiki-sync`.

Read `llm-wiki reference behavior --format json` or `llm-wiki skills list`
for the inventory belonging to the provider you installed.

```bash
llm-wiki skills list
llm-wiki skills install
llm-wiki skills install --skill native-coding
llm-wiki skills install --skill wiki-sync --force
llm-wiki skills export --dest ~/.claude/skills
llm-wiki skills export --dest exported --format json
```

`install` targets the current project's configured agent directory:
`.claude/skills/` for Claude and `.llm-wiki/skills/` for other configured
agents. An unconfigured project keeps the Claude default. The destination must
stay inside the project root; `export` accepts an explicit destination. Both keep
identical existing files and refuse to overwrite locally edited skill files
without `--force` (reported as `existing_file_differs`, non-zero exit).

Each requested workflow includes its bundled skill dependencies in dependency
order. New-project `init` provisions only the managed `wiki-reference` tree by
default. `init --no-skills` opts out and keeps expanded inline instructions.
`upgrade` deliberately refreshes the managed reference tree; inspect and move
aside unexpected or unsafe entries before retrying a blocked refresh.

## `task-context`

Gather explicit requirements using source-root-relative selectors in a request
file. Omitted schema uses `llm-wiki-task-request/v2`,
`required-facets-v1` storage selection and a `compact-v1` storage receipt.

```bash
llm-wiki task-context --request task.json --src-dir src --wiki-dir docs/llm_wiki
llm-wiki task-context --request task.json --src-dir src --wiki-dir docs/llm_wiki --view compact --view-budget-tokens 32000 --canonical-output receipts/task-context.json
```

Canonical CLI delivery remains the default. The compact view requires its own
budget and a canonical receipt outside the source and wiki roots. Explicit
v1 requests remain supported. See [[Wiki as Context Protocol|Wiki-as-Context-Protocol]].

## Native Knowledge and Review Maintenance

```bash
llm-wiki queue --src-dir . --wiki-dir docs/llm_wiki --format json
llm-wiki maintenance status --src-dir . --wiki-dir docs/llm_wiki --format json
llm-wiki knowledge storage-check --wiki-dir docs/llm_wiki --require-referenced
llm-wiki knowledge git-check --wiki-dir docs/llm_wiki --staged
```

Queue and maintenance status report scoped ordinary review work; a clean
deterministic sync is not semantic approval. Storage reachability and staged
Git completeness are separate read-only checks. For verified post-sync cleanup,
use `sync --prune-storage`. Check whether the command reports recovery from
Git HEAD or from external copies. Retain any reported recovery manifest
with the copies. See [[Keeping the Wiki in Sync|Keeping-the-Wiki-in-Sync]].

## Public Sibling Wiki Maintenance

Use the source checkout installation described above for these commands:

```bash
llm-wiki docs impact --target-dir sibling-wiki --output reports/wiki-impact.json
llm-wiki docs wiki export --target-dir sibling-wiki --output-dir reports/wiki-candidate --receipt reports/wiki-candidate.json
llm-wiki docs wiki check --target-dir sibling-wiki --candidate-dir reports/wiki-candidate --receipt reports/wiki-candidate.json
```

The mapping declares each topic's edit location and owning evidence. Edit manual
topics in their wiki and repository-authored topics in their source document.
Resolve findings against the proposed text, obtain an exact-candidate review,
and check the same artifact with accepted review records. `--require-ready`
fails while review obligations remain. Automatic publication is a separate v2
opt-in; candidate generation does not write a remote wiki.
See [[Maintaining a Sibling Wiki|Maintaining-a-Sibling-Wiki]].

## `metrics`

Show local quality and automation metrics.

```bash
llm-wiki metrics --last 30d
llm-wiki metrics --format json
```

## `review`

Run a static wiki-aware review of proposed code changes.

The cross-module import check indexes workflow page symbol occurrences once per review run,
so large patches avoid repeated full workflow scans while preserving the same findings.
Review discovery uses the full wiki surface: module/entity pages, source-linked
user-flow pages, workflow pages, infrastructure notes, and dependency/load-order
architecture pages can all satisfy documentation coverage for changed source or
dependency relationships.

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

Refresh framework-managed artifacts in place and remove unmodified legacy Git hooks.

```bash
llm-wiki upgrade
llm-wiki upgrade --agent copilot
llm-wiki upgrade --wiki-dir .wiki
llm-wiki upgrade --quality-hints
llm-wiki upgrade --no-quality-hints
llm-wiki upgrade --issue-reporting
llm-wiki upgrade --no-issue-reporting
```

Hook cleanup runs before agent preference resolution and instruction refresh.
It covers repository-owned hook directories, including linked worktrees and
repository-local `core.hooksPath`. Edited and external/global hooks are
preserved. Unsafe or changed candidates stop cleanup with an error. The old
`--force` flag is accepted for compatibility and does not override ownership.

`upgrade` maintains the same registry-standard directory set as `init`, adding
missing directories such as `guides/` and `flows/` idempotently without creating
optional guide pages or architecture page placeholders. Existing index, log, semantic wiki pages, and
optional architecture pages are preserved. Use `bootstrap` or `sync` when the
wiki should generate user-flow or dependency architecture pages; `site export`
and MCP flow resources pick up those pages after they exist.

The issue-reporting flags update the generated agent block and persist the
preference in local config. When neither flag is present, `upgrade` preserves
the stored choice; legacy configurations without the setting default to
disabled. Enabling it only asks agents to create local files under
`llm-wiki-issues/` and does not upload or submit them.

## `status`

Show current integration status.

```bash
llm-wiki status
llm-wiki status --wiki-dir docs/llm_wiki
```

Shows registry-backed wiki page counts for `Entities`, `Modules`,
`Workflows`, `Guides`, `Flows`, `Infrastructure`, and `Architecture pages`, plus
configured agent, hook status, quality hints, and circuit breaker state. Missing
optional flow or architecture surfaces are counted as zero. Status also shows
whether issue-reporting instructions are enabled, so older wikis remain valid.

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


## Go entrypoints and calls

Executable `main` functions are retained in shallow and full extraction. Full extraction also retains private functions and receiver methods, with export visibility recorded separately. Only a receiver-free `main` with no parameters or results in `package main` becomes a process entry; `init` does not.

HTTP handler detection uses AST evidence for global `net/http.HandleFunc`, a mux bound by `http.NewServeMux()` and registered with `mux.HandleFunc`, and supported named handlers passed to `ListenAndServe` or `ListenAndServeTLS`. Constructed `http.Server` literals remain explicit server entries. Import aliases, `http.HandlerFunc` wrappers, and same-package handlers in another selected source file are supported. Handler matching requires one defining file in the same directory and Go package; ambiguous matches remain unresolved. Dynamic receiver bindings and function values remain unresolved. A registration does not prove runtime reachability.

Full extraction captures direct body calls with package and receiver binding evidence. Selected Go module markers define import scopes. Calls into imported packages require explicit `exported: true` evidence on the target function; missing or malformed visibility remains unresolved. Private functions in the same package remain valid call targets. Nested function-literal bodies have separate callable records; function values and interface dispatch remain unresolved. Source order and `go`/`defer` markers are not a runtime execution trace. Workflow pages require resolved direct calls into three other selected project modules. When a receiver type and its method are declared in different files, workflow entry labels and source paths use the file that defines the method.

`bump` and `release` send validation and staging errors to stderr and exit with code 1. Successful summaries remain on stdout; rejected validation requests preserve version and changelog files.
