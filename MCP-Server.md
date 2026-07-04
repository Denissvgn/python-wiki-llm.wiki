# MCP Server

`llm-wiki mcp` runs a local, read-only MCP server for agents and editor tools
that need structured access to the wiki and source inventory.

Install the optional dependency first. MCP support requires Python 3.10 or newer because the official MCP Python SDK does not support Python 3.9:

```bash
pip install "agent-wiki-cli[mcp]"
```

## Start the Server

Use stdio for agent launchers that manage the process:

```bash
llm-wiki mcp --wiki-dir docs/llm_wiki --src-dir .
```

Use local HTTP for clients that connect to a running endpoint:

```bash
llm-wiki mcp --transport http --host 127.0.0.1 --port 8765 --path /mcp
```

HTTP mode is intended for local loopback use. Add `--allowed-origin` only for
trusted local clients.

## Exposed Capabilities

The MCP server exposes read-only tools and resources for:

- wiki search across all registry-backed surfaces, including guides, flows, and dependency architecture pages;
- entity and module page fetches;
- flow page fetches through `get_flow(flow_id)`;
- dependency architecture fetches through `get_architecture_page(page)`, where `page` is `dependencies` or `load-order`;
- bounded documentation graph queries through `query_graph(query)`, with structured requests such as `{"type": "callers", "value": "run", "limit": 20}`;
- direct resources for index, log, entities, modules, workflows, guides, flows, infrastructure, dependencies, and load order;
- token-budgeted context payloads;
- lint summaries;
- status information with registry-backed page counts.

`query_graph` supports `flow_for_entrypoint`, `data_flow_for_entrypoint`,
`callers`, `callees`, `dependency_neighborhood`, and `pages_for_symbol`. Query
results are read-only JSON-compatible answers from the same documentation graph
service used by the Python API. Caller and callee results are bounded from raw
call edges and set `truncated: true` when the requested limit hides additional
edges. Page mappings are bounded as well, so use the selected file path or
module page when a complete owner-page answer matters.

The `get_status` tool returns counts under `pages` for `entities`, `modules`,
`workflows`, `guides`, `flows`, `infrastructure`, `dependencies`, and
`load-order`.
It also includes `architecture_pages`, the aggregate count of existing
dependency architecture pages. Missing optional flow and architecture surfaces
are reported as zero counts.

It does not edit wiki files or run headless agent automation. Context-building failures are converted to MCP errors rather than terminating the server process, and returned paths are normalized for cross-platform clients.

## Related Pages

- [[Wiki as Context Protocol|Wiki-as-Context-Protocol]]
- [[Command Reference|Command-Reference]]
- [[Security Model|Security-Model]]
