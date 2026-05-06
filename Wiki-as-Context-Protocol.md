# Wiki as Context Protocol

The `llm-wiki-context/v1` protocol lets external tools request a stable,
token-budgeted context payload from `llm-wiki context`.

## Basic Usage

```bash
llm-wiki context --request request.json --src-dir .
cat request.json | llm-wiki context --request - --src-dir .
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

## Related Pages

- [[MCP Server|MCP-Server]]
- [[Command Reference|Command-Reference]]
