# Codebase Source Integration

`llm-wiki` can be used as a read-only codebase source adapter when another system needs structured evidence from a repository without adopting the generated LLM Wiki as its maintained documentation format.

This is useful for research workspaces, repository comparison, implementation-availability checks, code-understanding benchmarks, and source-note generation systems that need normalized code records.

## Recommended Read-Only Commands

Use `extract` and `context` for the default source-adapter path:

```bash
llm-wiki extract --src-dir <repo> --summary --read-only
llm-wiki context --src-dir <repo> --budget 8000 --format json --focus changed --read-only
```

These commands do not write wiki pages, hooks, manifests, local config, helper preparation output, or cache state. They may read source files, `.gitignore`, package markers, prepared helper metadata, and Git metadata. If `--output PATH` is supplied, that explicit output artifact is written by caller request.

The context budget, focus, and filters bound emitted output after a full deep
inventory; they do not reduce the scan to only changed files. Run context by
itself for broad work, then read only the selected files. For a narrow supplied
diff or file list, skip the context scan and inspect that bounded scope directly.
The CLI writes a fixed sequential `Extractor plan:` diagnostic to stderr before
context inventory work without changing the response payload.

## Stable Extract Contract

`extract` JSON now includes a stable schema version:

```json
{
  "schema_version": "llm-wiki-extract/v1",
  "inventory": {
    "models.py": {
      "language": "python",
      "package": "sample",
      "classes": ["User"],
      "functions": ["load_user"]
    }
  }
}
```

The v1 contract preserves these rules:

- Top-level `schema_version` is `llm-wiki-extract/v1`.
- Top-level `inventory` contains source records.
- Top-level `docker` may appear when Dockerfiles or Compose files are discovered.
- Top-level `dependencies` appears with `--deep` and contains internal edges,
  cycles, per-language external dependency reconciliation, and load order for
  the emitted inventory before any `--summary` collapse.
- Inventory keys are POSIX paths relative to `--src-dir`, never absolute source paths.
- Additive fields are allowed in v1; incompatible shape changes require a new schema version.
- `--summary` keeps compact string arrays for `classes`, `functions`, and
  module-level JavaScript/TypeScript metadata such as `imports`, `exports`,
  `constants`, and `module_calls`, while retaining useful metadata such as
  `language` and `package` when available.

Haskell source inventory uses the same v1 contract without changing the schema
version. A Haskell file entry includes `language`, `imports`, `classes`, and
`functions`; `module` is present when the file declares a module:

```json
{
  "schema_version": "llm-wiki-extract/v1",
  "inventory": {
    "hls-analysis/src/HLSAnalysis/API.hs": {
      "language": "haskell",
      "module": "HLSAnalysis.API",
      "imports": [
        {
          "module": "Data.Text",
          "qualified": false,
          "alias": null,
          "line": 4
        }
      ],
      "classes": [
        {
          "name": "User",
          "kind": "data",
          "line": 8
        }
      ],
      "functions": [
        {
          "name": "loadUser",
          "kind": "signature",
          "signature": "UserId -> Maybe User",
          "line": 18
        },
        {
          "name": "loadUser",
          "kind": "function",
          "line": 19
        }
      ],
      "language_pragmas": ["FlexibleInstances"]
    }
  }
}
```

Haskell import records use `module`, `qualified`, `alias`, and `line`.
The `classes` bucket stores type-oriented declarations with `kind` values such
as `data`, `newtype`, `type`, `class`, and `instance`. The `functions` bucket
stores top-level signatures, functions, and values with `kind` values such as
`signature`, `function`, and `value`. Haskell-specific fields such as
`language_pragmas`, `exports`, and `deriving` are optional best-effort metadata.

Write JSON directly without shell redirection:

```bash
llm-wiki extract --src-dir <repo> --summary --read-only --output sources/code.json
```

## Context Output Files

`context` also supports direct output:

```bash
llm-wiki context --src-dir <repo> --budget 12000 --format json --focus all --read-only --output context.json
llm-wiki context --src-dir <repo> --budget 12000 --format markdown --focus all --read-only --output context.md
```

Without `--output`, the command keeps the previous stdout behavior.

## External Source Roots

By default, `--src-dir` must resolve inside the current working directory. To analyze a trusted source tree outside the current project, pass:

```bash
llm-wiki extract --src-dir /path/to/repo --allow-external-src --summary --read-only
llm-wiki context --src-dir /path/to/repo --allow-external-src --budget 12000 --focus all
llm-wiki sync --src-dir /path/to/repo --wiki-dir sources/code_wikis/<source_id> --allow-external-src
llm-wiki lint --src-dir /path/to/repo --wiki-dir sources/code_wikis/<source_id> --allow-external-src
llm-wiki ci-check --src-dir /path/to/repo --wiki-dir sources/code_wikis/<source_id> --allow-external-src --report ci-report.md
```

When external sources are enabled, `--src-dir` must still be an existing directory, and explicit `--paths` are constrained to stay inside that source root. `sync`, `lint`, and `ci-check` use the same opt-in to continue a source-adapter wiki generated by `bootstrap`, while write paths such as `--wiki-dir` still use the normal project-root guard. `ci-check --report` is an explicit caller-selected artifact path and may point outside the project root.

## Optional Bootstrap Adapter Mode

`bootstrap` remains a wiki-generation command, but it can be used as an optional adapter output under a caller-controlled generated source directory:

```bash
llm-wiki bootstrap --src-dir <repo> --wiki-dir sources/code_wikis/<source_id> --format json --source-adapter
llm-wiki sync --src-dir <repo> --wiki-dir sources/code_wikis/<source_id> --allow-external-src
llm-wiki lint --src-dir <repo> --wiki-dir sources/code_wikis/<source_id> --allow-external-src
llm-wiki ci-check --src-dir <repo> --wiki-dir sources/code_wikis/<source_id> --allow-external-src --report ci-report.md
```

`--source-adapter` skips agent constraint-file updates so bootstrap writes only under `--wiki-dir`. `--format json` moves progress logs to stderr and prints a parseable summary to stdout:

```json
{
  "schema_version": "llm-wiki-bootstrap-summary/v1",
  "src_dir": "/path/to/repo",
  "generated_wiki_path": "sources/code_wikis/repo",
  "depth": "full",
  "source_files": 12,
  "classes": 8,
  "functions": 31,
  "docker_files": 1,
  "workflows": 2,
  "guides": 0,
  "cross_references": 14,
  "created_files": ["sources/code_wikis/repo/index.md"],
  "updated_files": [],
  "skipped_files": [],
  "manifest_path": "sources/code_wikis/repo/.llm-wiki-manifest.json"
}
```

## Python API

Library consumers should use the supported API instead of importing command internals:

```python
from llm_wiki_cli.api import (
    build_context,
    build_documentation_query_service,
    callers,
    extract_source,
    list_wiki_pages,
)

extract_payload = extract_source("/path/to/repo", summary=True, allow_external_src=True)
context_payload = build_context(
    "/path/to/repo",
    budget=12000,
    focus="all",
    filters={"symbol": "run", "surface": "flows"},
    wiki_dir="docs/llm_wiki",
    allow_external_src=True,
)
pages = list_wiki_pages("docs/llm_wiki")
service = build_documentation_query_service(".", wiki_dir="docs/llm_wiki")
caller_graph = callers("run", service=service)
```

`build_context(...)` returns a `ContextPayload` by default or with `format="json"`,
and a `MarkdownContextResult` with `format="markdown"`. Type hints expose the
corresponding fields when the format is a literal; a runtime-selected format
retains the union of both result types.

The API exports:

- `EXTRACT_SCHEMA_VERSION`
- `BOOTSTRAP_SUMMARY_SCHEMA_VERSION`
- `extract_source(...)`
- `build_context(...)`
- `list_wiki_pages(...)`
- `build_documentation_query_service(...)`
- `flow_for_entrypoint(...)`, `data_flow_for_entrypoint(...)`, `callers(...)`, `callees(...)`, `dependency_neighborhood(...)`, and `pages_for_symbol(...)`
- `LlmWikiApiError`, `ExtractionError`, and `PathPolicyError`

`list_wiki_pages(...)` only reads existing wiki pages through the canonical registry. `build_context(...)` accepts `symbol`, `entrypoint`, and `surface` filters plus `wiki_dir=` to add bounded graph and surface sections to the context payload. Graph query wrappers build the DS-501 read-only query service from extracted inventory, derived graph data, and the wiki surface index. `callers(...)` and `callees(...)` use raw call edges for their bounded result lists and set `truncated: true` when the limit hides additional raw edges.

## Non-Goals

The adapter path does not adopt another workspace taxonomy, generate research notes, install network dependencies, prepare helper toolchains, install hooks, or make headless agent sync part of source ingestion.
