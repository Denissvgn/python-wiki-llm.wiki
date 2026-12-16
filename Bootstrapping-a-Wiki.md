# Bootstrapping a Wiki

`bootstrap` generates the initial wiki for an existing codebase.

With built-in extractors and complete source evidence, full bootstrap records
validated knowledge and its reuse metadata together. An unchanged first sync
preserves the generated artifacts, including with `--no-cache` or
`--rebuild-knowledge`. Optional flow, dependency, and API-contract pages retain
the scope selected during bootstrap.

## Basic Command

```bash
llm-wiki bootstrap --src-dir . --wiki-dir docs/llm_wiki
llm-wiki bootstrap --format json --source-adapter --wiki-dir sources/code_wikis/repo
llm-wiki bootstrap --src-dir . --wiki-dir docs/llm_wiki --include-tests go
llm-wiki bootstrap --src-dir . --wiki-dir docs/llm_wiki --helper-cache-dir .cache/llm-wiki-helpers
llm-wiki bootstrap --src-dir . --wiki-dir docs/llm_wiki --dependency-graph-detail package
llm-wiki bootstrap --src-dir . --wiki-dir docs/llm_wiki --api-contracts
llm-wiki bootstrap --src-dir . --wiki-dir docs/llm_wiki --openapi-file openapi.yaml
```

By default, `bootstrap` uses full extraction and writes:

- Entity pages for classes, interfaces, structs, and similar types, including
  generated `## Relationships` summaries when relationship metadata exists.
- Module pages for source files, including TypeScript module-only setup,
  service-client, barrel, and declaration files plus generated
  `## Local dependency map` summaries when dependency analysis is enabled.
- Workflow pages for functions with resolved body calls into at least three
  other project modules. Sequences follow captured source order; annotations
  and docstrings do not create call steps.
- The `guides/` directory scaffold for agent-authored onboarding, operator,
  and contributor guides; bootstrap does not generate guide page bodies.
- User-flow pages with bounded call-sequence diagrams, generated static
  `## Data flow`, boundary effects, and editable `## Behavior`.
  Python process flows expand `if __name__ == "__main__"` wrappers such as
  `asyncio.run(main_entry())` into the wrapped entrypoint when the call is
  statically visible. Process-flow pages also show related internal modules for
  import-only dependencies separately from the call-sequence diagram.
- Infrastructure pages for Dockerfiles, Compose files, GitHub Actions workflows,
  Kubernetes manifests, and targeted runtime/config YAML.
- Dependency architecture pages: `dependencies.md` and `load-order.md`.
- Optional `api-contracts.md` when `--api-contracts` or `--openapi-file` is
  supplied, plus concise generated contract sections on matching HTTP flows.
- `index.md`, rendered as a registry-backed landing page with page-kind counts,
  grouped links, guide links when guide pages exist, dependency architecture links when present, and a log link.
- `log.md`.
- `.llm-wiki-knowledge.json`, containing validated source knowledge.
- `.llm-wiki-manifest.json`.
- `.llm-wiki-surface.json`, a deterministic machine-readable index of
  canonical pages, source mappings, flow metadata, dependency-page presence,
  counts, and outgoing internal wiki links.

Use `--skip-data-flow` to keep user-flow pages and editable `## Behavior`
sections while omitting generated static data-flow heuristics. Use
`--skip-flows` when the wiki should not contain user-flow pages at all.
Use `--skip-dependencies` when the wiki should not contain dependency or
load-order architecture pages.
Use `--api-contracts` to opt into syntax-only FastAPI contracts. Use
`--openapi-file PATH` when an exported OpenAPI 3.0/3.1 JSON/YAML document should
own the operation and wire contract; it implies full extraction and API-page
generation. The path is resolved inside `--src-dir`, and the application is
never imported or executed. Dynamic route expressions remain explicit unknowns
in API-contract evidence. Only concrete routes enter flow metadata; unresolved
paths do not prevent generation or become invented URLs.
Use `--dependency-graph-detail module|package|auto` to choose full module
graphs, top-level package graphs, or automatic large-graph collapse. The
default is `auto`.
Go `_test.go` files are excluded by default. Use `--include-tests go` when
behavior-spec or integration-test modules should appear in generated module
pages and the sync manifest.

For the built-in CLI, user-flow pages are generated for top-level commands from
the CLI dispatch table, such as `cli-bootstrap`, `cli-sync`, and `cli-site`.
Nested action subcommands such as `site export` or `plugins list` stay inside
their parent command flow rather than becoming separate flow pages.

A large call-sequence diagram selects up to 30 representative interactions.
Rendering limits can reduce that number further. Check the omission notes
before relying on the diagram to trace a path.
Participant identities distinguish same-named functions
in different modules and calls through different receivers. Delegation to
`service.check_wiki()` stays distinct from a `check_wiki` wrapper; genuine
self-calls retain their self-arrows.

Sequence and data-flow diagrams shorten arguments in call-result receivers:
`ReportBuilder(options).build()` appears as `ReportBuilder(…).build`. Matching
compact labels receive context or a number to distinguish their targets.
Complete captured expressions remain in `Call data` and `Static analysis gaps`.
Dashed arrows mark external or unresolved calls, including methods whose
receiver type is unknown.

Generated Mermaid diagrams, generated tables, links, headings, and canonical
filenames are CLI-owned. Agents should edit semantic prose such as page
descriptions, workflow notes, user-flow `## Behavior`, architecture-page
`## Notes`, `api-contracts.md` `## Notes`, custom `index.md` notes, and `log.md`
summaries. Contract unknowns and reconciliation diagnostics remain generated
evidence rather than asserted runtime facts.

## Before Bootstrapping

Run from the root of the target project.

Install any language toolchains used by that repository:

- Node.js and npm for TypeScript/JavaScript/TSX/JSX.
- Go for Go.
- Cargo/Rust for Rust.

Then prepare helper extractors so bootstrap can use already-built assets:

```bash
llm-wiki prepare-extractors --src-dir .
```

If the Go executable needs to be selected explicitly, set `LLM_WIKI_GO`:

```bash
LLM_WIKI_GO=/absolute/path/to/go llm-wiki prepare-extractors --language go
```

If GHC needs to be selected explicitly, set `LLM_WIKI_GHC`:

```bash
LLM_WIKI_GHC=/absolute/path/to/ghc llm-wiki prepare-extractors --language haskell
```

Check what extraction sees:

```bash
llm-wiki extract --src-dir . --summary
```

Ordinary `bootstrap` uses `--helper-preparation auto` and prepares a needed
missing or stale bundled helper before extraction. The required language
toolchain must already be installed. Use `--helper-preparation never` after
prewarming when the run must stay offline or avoid helper setup.
When helpers were prepared with `llm-wiki prepare-extractors --cache-dir PATH`,
pass the same base directory to bootstrap with `--helper-cache-dir PATH`.

Current setup defaults to `packed-v4-deflate` knowledge and an `indexed-v8`
manifest. Explicit storage-format options are compatibility choices; they are
separate from the formats observed in an existing wiki.

## Full vs Shallow

Full mode is default:

```bash
llm-wiki bootstrap --depth full
```

Full mode includes richer structure such as docstrings, imports, attributes,
methods, TypeScript module signals for exports/constants/import-time calls,
generated entity relationship diagrams/tables, and bounded per-module
dependency mini-map summaries for generated module-page diagrams. Haskell
module pages render declared module names, qualified imports, aliases,
signatures, values, and type declarations on the same module/entity surfaces.
Haskell declaration entity relationship summaries use declaration-kind wording
instead of Python-oriented methods and attributes columns. Empty relationship
or dependency maps render concise notes instead of blank Mermaid fences.
For Python it also reconstructs complete signatures and normalized
Pydantic/enum/type-alias metadata. FastAPI/OpenAPI contract generation always
uses full mode.

Shallow mode creates lighter name-only pages:

```bash
llm-wiki bootstrap --depth shallow
```

Use shallow mode when you need a fast initial map or want an agent to fill in prose manually.

## Existing Wikis

`bootstrap` accepts a nonexistent or empty target, or the untouched scaffold
created by `llm-wiki init`. A maintained wiki uses `sync`:

```bash
llm-wiki sync --src-dir . --wiki-dir docs/llm_wiki --jobs 1
```

For a legacy or partial layout, review `llm-wiki migrate --dry-run` before
migration. The retained `bootstrap --overwrite` compatibility option is
rejected before source extraction or wiki writes.

## Source Adapter Bootstrap

Use source-adapter mode when a caller wants generated code-wiki files under a controlled output directory without updating project agent instruction files:

```bash
llm-wiki bootstrap --src-dir <repo> --wiki-dir sources/code_wikis/<source_id> --format json --source-adapter
llm-wiki sync --src-dir <repo> --wiki-dir sources/code_wikis/<source_id> --allow-external-src
```

`--format json` writes progress to stderr and prints a machine-readable summary
to stdout. The summary uses `schema_version: "llm-wiki-bootstrap-summary/v1"`
and includes source counts, Docker, GitHub Actions, Kubernetes, infrastructure,
and workflow counts, cross-reference count, created/updated/skipped file lists,
the generated wiki path, and the manifest path. The surface index is written as
a wiki artifact, not embedded in the bootstrap summary.

If `<repo>` is outside the current working directory, pass `--allow-external-src` to both `bootstrap` and follow-up `sync`; `--wiki-dir` still uses the normal project-root write guard.

## Skipping Workflow Pages

```bash
llm-wiki bootstrap --skip-workflows
```

This still generates entities, modules, infrastructure, index, log, and manifest.

## Generated Page Naming

The wiki uses collision-aware naming:

| Page type | Pattern | Example |
|---|---|---|
| Entity | `entities/<ClassName>.md` | `User.md` |
| Entity collision | includes module context | `pkg_a_cli_Parser.md` |
| Entity duplicate in one file | occurrence suffix | `Parser_2.md` |
| Module | `modules/<file_stem>.md` | `cli.md` |
| Module collision | includes parent dirs, then source-path context if needed | `pkg_a_cli.md`, `scripts_compliance_report.md` |
| Workflow | `workflows/<name>.md` | `user_auth_flow.md` |
| Guide | `guides/<name>.md` | `operator_onboarding.md` |
| Infrastructure | transformed source path | `docker-compose_yml.md`, `_github_workflows_ci_yml.md`, `k8s_service_yaml.md` |
| API contracts | root singleton | `api-contracts.md` |

These names are generated and validated by the CLI.

Workflow pages also use collision-aware module links. If a project has multiple `task.py` files, generated workflow links point to pages such as `models_task.md` or `schemas_task.md`, not a raw `task.md` page.

## After Bootstrapping

Always lint:

```bash
llm-wiki lint --strict --wiki-dir docs/llm_wiki --src-dir . --jobs 1
```

Then commit the generated wiki only after reviewing the files.
