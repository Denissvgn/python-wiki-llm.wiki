# Static Site Distribution

`llm-wiki site` exports the canonical `docs/llm_wiki/` Markdown surface into a
derived mirror for static-site tooling. The mirror is generated distribution
output; keep semantic edits in the canonical wiki and regenerate the mirror.

## Export

Write a MkDocs-compatible Markdown mirror:

```bash
llm-wiki site export --wiki-dir docs/llm_wiki --out-dir site --format mkdocs
```

Preview planned writes without changing files:

```bash
llm-wiki site export --wiki-dir docs/llm_wiki --out-dir site --format mkdocs --dry-run
```

Use JSON output for automation:

```bash
llm-wiki site export --wiki-dir docs/llm_wiki --out-dir site --format mkdocs --dry-run --output-format json
```

`--format` supports `plain`, `mkdocs`, and `docusaurus`. Add
`--front-matter` to include safe `llm_wiki` metadata front matter in each
exported page.

## Check

Validate an existing mirror:

```bash
llm-wiki site check --wiki-dir docs/llm_wiki --out-dir site
```

`check` reports missing mirror pages plus broken or unsafe local Markdown links.
It exits nonzero when validation fails:

```bash
llm-wiki site check --out-dir site --output-format json
```

The command does not run MkDocs, Docusaurus, Node, Mermaid CLI, or network
calls. Generating site-specific config and stricter front matter validation are
tracked as follow-up static-site work.
