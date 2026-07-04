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

Export a multi-wiki hub from source-adapter wikis:

```bash
llm-wiki site export --wiki-root sources/code_wikis --out-dir site --format docusaurus
llm-wiki site export --wiki sources/code_wikis/api --wiki sources/code_wikis/web --out-dir site
```

Hub exports namespace each source wiki under `<out-dir>/<source_id>/`, write a
top-level hub `index.md`, group MkDocs and Docusaurus navigation by source ID,
and namespace Docusaurus document IDs to avoid cross-wiki collisions.

`--format` supports `plain`, `mkdocs`, and `docusaurus`. MkDocs exports include
safe `llm_wiki` metadata front matter in each exported page and write a
generated `mkdocs.yml` with registry-ordered navigation. Docusaurus exports
include Docusaurus front matter in each exported page and write a generated
`sidebars.json` with registry-ordered sidebar metadata. When multiple pages
share a Markdown heading, generated MkDocs and Docusaurus labels may include
page-id context such as `agent / ArtifactStore` to keep navigation
unambiguous. Add `--front-matter` to include `llm_wiki` metadata in plain
exports.

MkDocs exports set `docs_dir: "."` and `site_dir: "../_site"` in the generated
config. Run `mkdocs build --strict -f site/mkdocs.yml` from the project root or
with an explicit config path; the built site is written to `_site` next to the
export directory, not inside `site/`. Docusaurus exports are content-only: they
include Markdown pages and `sidebars.json`, but not `package.json` or
`docusaurus.config.js`, so build them from an existing Docusaurus app that owns
the exported docs directory.

## Check

Validate an existing mirror:

```bash
llm-wiki site check --wiki-dir docs/llm_wiki --out-dir site
llm-wiki site check --wiki-root sources/code_wikis --out-dir site
```

`check` reports hard `issues` for missing mirror pages, broken or unsafe local
Markdown links, malformed generated front matter, generated metadata
mismatches, duplicate Docusaurus document ids, and output paths outside
`--out-dir`. Mixed mirrors that include front matter on some pages but not
others emit non-failing `warnings` in text and JSON output. The command exits
nonzero only when hard issues are present:

```bash
llm-wiki site check --out-dir site --output-format json
```

The command does not run MkDocs, Docusaurus, Node, Mermaid CLI, or network
calls. The generated MkDocs config includes comments noting that Mermaid fences
are preserved and need a site-side Mermaid plugin to render diagrams.
Docusaurus exports escape MDX-sensitive text outside inline code and fenced code
while preserving Mermaid fences.
