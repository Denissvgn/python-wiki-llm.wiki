# Static Site Distribution

`llm-wiki site` exports the canonical `docs/llm_wiki/` Markdown surface into a
derived mirror for static-site tooling. The mirror is generated distribution
output; keep semantic edits in the canonical wiki and regenerate the mirror.

## Export

Write a MkDocs-compatible Markdown mirror:

```bash
llm-wiki site export --wiki-dir docs/llm_wiki --out-dir site --format mkdocs --profile reference
```

`--profile reference` is the default agent/reference mirror. It keeps the
canonical wiki shape and exposes generated entities, modules, workflows, and
architecture pages as the primary navigation.

For a human-facing documentation site, publish the user profile with a real site
name:

```bash
llm-wiki site export --wiki-dir docs/llm_wiki --out-dir site --format mkdocs --profile user --site-name "Project Docs"
```

The user profile writes a concise root landing page, expects at least one
authored guide page, groups product and operations surfaces ahead of generated
reference material, and moves the exhaustive generated index to
`generated-reference.md`. `site check --profile user --site-name ...` fails on
default site names, missing guides, oversized landing pages, and placeholder
text in primary human docs.

When the user profile fails because guides or narrative docs are missing, run
the bundled `user-docs-author` skill before publishing. That workflow starts
from deterministic `sync`, `lint`, `site export --profile user`, and
`site check` output, then writes only evidence-linked semantic wiki prose and
rechecks the exported site before handoff.

MkDocs defaults are suitable for hosted docs. For a static handoff opened
directly from disk, opt into file-friendly output:

```bash
llm-wiki site export --wiki-dir docs/llm_wiki --out-dir site --format mkdocs --profile user --site-name "Project Docs" --file-friendly
```

`--file-friendly` is MkDocs-only. It writes `use_directory_urls: false`, a small
MkDocs theme override for file-safe home links, and reports
`distribution_mode: "file"` in JSON and text output.

Usage screenshots, recordings, and other authored media should live in the
agent-owned `assets/` surface. Use the mirrored path convention
`assets/<surface>/<page-stem>/<name>.<ext>`, for example
`assets/guides/site-export/export-result.svg` for
`guides/site-export.md`. `site export` copies referenced `.png`, `.jpg`,
`.jpeg`, `.webp`, `.gif`, `.svg`, `.mp4`, and `.webm` media into the mirror,
including media stored beside a page outside `assets/` when it resolves inside
the wiki root. Local `srcset` candidates are mirrored too. Symlinked media
that resolves outside the wiki root is warning-visible and is not mirrored.
Asset operations are reported separately from page operations.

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
llm-wiki site check --wiki-dir docs/llm_wiki --out-dir site --profile user --site-name "Project Docs"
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

The source mirror check does not run MkDocs, Docusaurus, Node, Mermaid CLI, or
network calls. After an external builder writes HTML, validate built links with
the distribution contract that matches the generated config:

```bash
llm-wiki site check --wiki-dir docs/llm_wiki --out-dir site --built-site-dir _site --link-mode http
llm-wiki site check --wiki-dir docs/llm_wiki --out-dir site --built-site-dir _site --link-mode file --profile user --site-name "Project Docs"
```

`--link-mode http` accepts MkDocs directory URLs that resolve to `index.html`.
`--link-mode file` requires concrete `.html` targets and reports
directory-style links as hard issues. Built-site checks also validate media
targets and local `srcset` candidates from `<img>`, `<video>`, and `<source>`
tags, so copied usage assets are checked after the real builder has produced
HTML. The generated MkDocs
config includes comments noting that Mermaid fences are preserved and need a
site-side Mermaid plugin to render diagrams. Docusaurus exports escape
MDX-sensitive text outside inline code and fenced code while preserving Mermaid
fences.
