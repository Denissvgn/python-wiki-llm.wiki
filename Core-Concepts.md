# Core Concepts

## Local LLM Wiki

The product output is a local Markdown wiki, usually:

```text
docs/llm_wiki/
```

That generated wiki belongs to the project being documented. It is different from this repository's GitHub Wiki source in `wiki/`.

## Wiki Structure

A generated project wiki contains:

| Path | Purpose |
|---|---|
| `index.md` | Table of contents for generated pages. |
| `log.md` | Append-only chronological record of wiki changes. |
| `entities/` | Pages for classes, interfaces, structs, and similar entities. |
| `modules/` | Pages for source files/modules. |
| `workflows/` | Pages for detected cross-module workflows. |
| `infrastructure/` | Pages for Dockerfiles and Compose files. |
| `.llm-wiki-manifest.json` | Incremental sync state. |

## Extraction

Extraction turns source files into a structured inventory that agents can read without loading every raw file.

The inventory includes source file paths, classes, functions, methods, imports, docstrings/comments, and relationships where supported.

## Bootstrap

`bootstrap` creates the first generated wiki from an existing codebase:

```bash
llm-wiki bootstrap --src-dir . --wiki-dir docs/llm_wiki
```

It performs a deep extraction by default and writes the sync manifest for later incremental updates.

## Sync

`sync` updates generated pages for files that changed since the previous bootstrap or sync:

```bash
llm-wiki sync --src-dir . --wiki-dir docs/llm_wiki
```

It uses `.llm-wiki-manifest.json` to compare source file hashes.

## Agent Constraint Files

`init` writes instructions into the file expected by the selected agent:

| Agent | Instruction file |
|---|---|
| `claude` | `CLAUDE.md` |
| `aider` | `.aider.conf.yml` |
| `opencode` | `.opencode/instructions.md` |
| `copilot` | `.github/copilot-instructions.md` |
| `cursor` | `.cursorrules` |
| `generic` | `AGENTS.md` |

Those instructions tell the agent to consult and maintain the generated wiki. For the generic agent, `AGENTS.md` is the canonical instruction file for new installs and upgrades; legacy `.agents.md` files are cleanup-only compatibility targets.

## Lint

`lint` validates the generated wiki against source structure:

```bash
llm-wiki lint --wiki-dir docs/llm_wiki --src-dir .
```

It reports broken links, orphan pages, missing modules, stale entities, undocumented classes, broken workflow links, and undocumented infrastructure files.

## Safety Fuses

Headless automation includes safeguards:

- A lock prevents concurrent wiki syncs.
- A circuit breaker opens after repeated subagent failures.
- Diff and prompt size guards skip oversized syncs unless forced.
- Generated prompt files are written under `.git/` and should not be committed.

These safeguards reduce risk but do not make untrusted automation safe.
