# Obsidian Integration

The Obsidian integration exports an Obsidian-friendly mirror of the canonical
LLM Wiki. The canonical source of truth remains `docs/llm_wiki/`.

## Export a Mirror

```bash
llm-wiki obsidian export --wiki-dir docs/llm_wiki --vault-dir ~/Vaults/project
```

The mirror adds frontmatter, wikilinks, related links, and sidecar human notes.
Page discovery uses the canonical wiki surface registry, so exports include
entities, modules, workflows, guides, flows, infrastructure, and optional
top-level `dependencies.md` and `load-order.md` pages when they exist. Existing
entity/module/workflow note paths and mirror folders remain stable.

During export, canonical page content is reused from the page discovery pass so
link analysis and mirror rendering do not reread every wiki page.
Use `--dry-run` to preview writes:

```bash
llm-wiki obsidian export --wiki-dir docs/llm_wiki --vault-dir ~/Vaults/project --dry-run
```

## Check a Mirror

```bash
llm-wiki obsidian check --wiki-dir docs/llm_wiki --vault-dir ~/Vaults/project
```

The check reports missing pages and broken wikilinks.

## Companion Plugin

Install the bundled Obsidian plugin into a vault:

```bash
llm-wiki obsidian install-plugin --vault-dir ~/Vaults/project
```

The source plugin lives in `integrations/obsidian/llm-wiki`.

## Related Pages

- [[Command Reference|Command-Reference]]
- [[Core Concepts|Core-Concepts]]
