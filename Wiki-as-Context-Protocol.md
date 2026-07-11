# Wiki as Context Protocol

The `llm-wiki-context/v1` protocol lets external tools request a stable,
token-budgeted context payload from `llm-wiki context`.

## Basic Usage

```bash
llm-wiki context --request request.json --src-dir .
cat request.json | llm-wiki context --request - --src-dir .
llm-wiki context --request request.json --src-dir . --wiki-dir docs/llm_wiki
llm-wiki context --budget 8000 --format json --focus changed --read-only --output context.json
```

## Execution Cost and Orchestration

The token budget, focus, and filters constrain the payload assembled after a
full deep source inventory. They reduce what a caller receives, but they do not
turn context into a partial or computationally cheap source scan.

For broad repository work, run one context command by itself, then read only the
selected source and wiki pages. For a narrow supplied diff or file list, skip the
full context scan and use the wiki index only for navigation. In interactive or
capacity-unknown environments, the supervising agent serializes context with
full tests, coverage, builds, browser suites, sync, lint, and CI; subagents do
not start those gates unless explicitly assigned.

The CLI emits one flushed `Extractor plan:` diagnostic to stderr before the
inventory work begins. Context uses a fixed sequential plan. JSON or Markdown
stdout, explicit output files, the Python API response, and the
`llm-wiki-context/v1` protocol shape do not include that diagnostic.

## Request Shape

```json
{
  "protocol": "llm-wiki-context/v1",
  "budget_tokens": 8000,
  "focus": ["changed", "neighbors"],
  "format": "json",
  "filters": {
    "language": "python",
    "module": "llm_wiki_cli.*",
    "symbol": "build_context",
    "entrypoint": "llm-wiki-context",
    "surface": "flows"
  }
}
```

Fields:

- `protocol`: must be `llm-wiki-context/v1`.
- `budget_tokens`: positive integer token budget.
- `focus`: `["all"]`, `["changed"]`, or `["changed", "neighbors"]`.
- `format`: `json` or `markdown`.
- `filters.language`: optional language filter for the budgeted `files` payload.
- `filters.module`: optional path or dotted-module glob for the budgeted `files` payload.
- `filters.symbol`: optional symbol query. Exact symbols and `path.py:symbol` disambiguation use the documentation graph query service.
- `filters.entrypoint`: optional entry-point id, symbol, or label query for flow and data-flow context.
- `filters.surface`: optional canonical surface kind such as `modules`, `flows`, `dependencies`, or `load-order`.

## Response Shape

Successful responses include:

- `ok: true`;
- requested budget and used token count;
- selected focus and filters;
- `files` for JSON output or `content` for Markdown output;
- optional `graphs.symbol` with bounded callers, callees, and page references;
- optional `graphs.entrypoint` with bounded flow and data-flow payloads;
- optional `surface` with bounded canonical page references for the requested surface.

The token budget and `used_tokens` apply to the file-priority payload. Graph and surface sections are separately bounded so agents can request graph-relevant context without displacing changed-file context.

Symbol graph queries report bounded raw call-edge data for `callers` and
`callees`. If more raw results exist than the query limit, the corresponding
result sets `truncated: true`; do not treat the returned list as the complete
blast radius. `pages_for_symbol` is also bounded, so a truncated page list can
omit an otherwise valid owner page that should be checked directly.

Invalid requests return `ok: false` with an `invalid_request` error payload and
exit code `1`. Extractor failures are reported the same way with `field: src_dir`, so protocol and MCP callers receive structured errors instead of having the process terminated by an internal `sys.exit`.

## Source Adapter Options

For source-adapter usage, `context` supports:

- `--output PATH`: write JSON or Markdown directly instead of printing to stdout.
- `--wiki-dir PATH`: read canonical wiki surface metadata used by `symbol`, `entrypoint`, and `surface` filters.
- `--read-only`: document and enforce the no-wiki-write integration path, except for explicit `--output`.
- `--allow-external-src`: analyze a trusted source root outside the current working directory.

The supported Python API in `llm_wiki_cli.api.build_context()` returns the current JSON payload for `format="json"` and accepts `wiki_dir=` for graph/surface enrichment. For `format="markdown"`, it returns rendered `content` plus the raw payload.

## Related Pages

- [[MCP Server|MCP-Server]]
- [[Command Reference|Command-Reference]]
- [[Codebase Source Integration|Codebase-Source-Integration]]
