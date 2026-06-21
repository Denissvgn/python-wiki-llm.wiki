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

`--format` supports `plain`, `mkdocs`, and `docusaurus`. MkDocs exports include
safe `llm_wiki` metadata front matter in each exported page and write a
generated `mkdocs.yml` with registry-ordered navigation. Docusaurus exports
include Docusaurus front matter in each exported page and write a generated
`sidebars.json` with registry-ordered sidebar metadata. Add `--front-matter` to
include `llm_wiki` metadata in plain exports.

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
calls. The generated MkDocs config includes comments noting that Mermaid fences
are preserved and need a site-side Mermaid plugin to render diagrams.
Docusaurus exports escape MDX-sensitive text outside inline code and fenced code
while preserving Mermaid fences. Stricter front matter validation remains
follow-up static-site work.
