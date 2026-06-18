# Wiki as Context Protocol

The `llm-wiki-context/v1` protocol lets external tools request a stable,
token-budgeted context payload from `llm-wiki context`.

## Basic Usage

```bash
llm-wiki context --request request.json --src-dir .
cat request.json | llm-wiki context --request - --src-dir .
llm-wiki context --budget 12000 --format json --focus all --read-only --output context.json
```

## Request Shape

```json
{
  "protocol": "llm-wiki-context/v1",
  "budget_tokens": 8000,
  "focus": ["changed", "neighbors"],
  "format": "json",
  "filters": {
    "language": "python",
    "module": "llm_wiki_cli.*"
  }
}
```

Fields:

- `protocol`: must be `llm-wiki-context/v1`.
- `budget_tokens`: positive integer token budget.
- `focus`: `["all"]`, `["changed"]`, or `["changed", "neighbors"]`.
- `format`: `json` or `markdown`.
- `filters.language`: optional language filter.
- `filters.module`: optional path or dotted-module glob.

## Response Shape

Successful responses include:

- `ok: true`;
- requested budget and used token count;
- selected focus and filters;
- `files` for JSON output or `content` for Markdown output.

Invalid requests return `ok: false` with an `invalid_request` error payload and
exit code `1`. Extractor failures are reported the same way with `field: src_dir`, so protocol and MCP callers receive structured errors instead of having the process terminated by an internal `sys.exit`.

## Source Adapter Options

For source-adapter usage, `context` supports:

- `--output PATH`: write JSON or Markdown directly instead of printing to stdout.
- `--read-only`: document and enforce the no-wiki-write integration path, except for explicit `--output`.
- `--allow-external-src`: analyze a trusted source root outside the current working directory.

The supported Python API in `llm_wiki_cli.api.build_context()` returns the current JSON payload for `format="json"`. For `format="markdown"`, it returns rendered `content` plus the raw payload.

## Related Pages

- [[MCP Server|MCP-Server]]
- [[Command Reference|Command-Reference]]
- [[Codebase Source Integration|Codebase-Source-Integration]]
