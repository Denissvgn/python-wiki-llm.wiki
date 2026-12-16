# Core Concepts

## Local LLM Wiki

The product output is a local Markdown wiki, usually:

```text
docs/llm_wiki/
```

That generated wiki belongs to the project being documented. This repository's
public GitHub wiki lives in the separate
`https://github.com/Denissvgn/python-wiki-llm.wiki.git` repository. Manual public
topics are edited there; repository-owned topics use the source documents
declared by the sibling-wiki mapping. There is no tracked `wiki/` source folder.

## Canonical Wiki Surfaces

The wiki surface registry defines the canonical Markdown pages and directories.
Generated diagrams, tables, links, headings, and canonical filenames are
CLI-owned structure. Agents keep semantic prose current in descriptions,
workflow notes, guide prose, `flows/*` `## Behavior` sections,
architecture-page `## Notes` sections, custom `index.md` notes, and `log.md`
summaries.

| Path | Role | Purpose |
|---|---|---|
| `index.md` | mixed | Registry-backed landing page with page-kind counts and navigation for generated pages. |
| `log.md` | generated / agent-appended | Chronological record of wiki changes. |
| `entities/` | semantic | Pages for classes, interfaces, structs, and similar entities, with generated relationship summaries. |
| `modules/` | semantic | Pages for source files/modules, with generated local dependency maps when dependency analysis is enabled. |
| `workflows/` | mixed | Pages for detected or manually maintained cross-module workflows. |
| `guides/` | semantic | Agent-authored onboarding, operator, and contributor guides. |
| `flows/` | mixed | User-flow pages generated from detected entry points. |
| `infrastructure/` | mixed | Pages for Dockerfiles, Compose files, GitHub Actions workflows, Kubernetes manifests, and targeted runtime/config YAML. |
| `api-contracts.md` | mixed | Optional static FastAPI or authoritative OpenAPI production HTTP inventory; `## Notes` is semantic. |
| `dependencies.md` | mixed | Optional dependency architecture summary. |
| `load-order.md` | mixed | Optional load-order architecture notes. |
| `.llm-wiki-manifest.json` | generated | Incremental sync state. |
| `.llm-wiki-surface.json` | generated | Machine-readable index of canonical pages, source mappings, flow metadata, dependency-page presence, counts, and internal wiki links. |

Static-site mirrors are derived distribution output. `llm-wiki site export`
copies registry-backed wiki pages into plain, MkDocs-compatible, or
Docusaurus-compatible Markdown while preserving Mermaid fences and local
navigation. `llm-wiki site check` validates the mirror for missing pages and
broken or unsafe local Markdown links, generated front matter metadata,
duplicate static-site ids, and path containment. The exported mirror is not an
editable source of truth.

## Extraction

Extraction turns source files into a structured inventory that agents can read without loading every raw file.

The inventory includes source file paths, classes, functions, methods, imports,
docstrings/comments, and relationships where supported. Full bootstrap renders
those relationships as generated Mermaid diagrams and compact tables on entity
pages, and renders bounded local dependency mini-maps on module pages when
dependency analysis is enabled.

Deep Python inventory reconstructs parameter kinds and model/type declarations
without importing target code. FastAPI applications, routers, inclusions, and
routes appear under per-file `frameworks.fastapi`; assembled production
operations appear under optional top-level `api_contracts`. An exported
source-contained OpenAPI document can authoritatively replace wire fields while
static source links and mismatches remain available.

The CLI builds a shared source snapshot so language extraction, Docker/Compose
discovery, targeted infrastructure YAML discovery, package stamping, and cache
decisions use the same filtered view of the repository. Generated agent worktree
copies such as `.claude/worktrees/**` are excluded from default snapshots, and
an exact explicit path can opt into one file when needed. `lint`, `sync`, and
`ci-check` use a persistent deep-inventory cache by default when a Git directory
is available. The cache reuses unchanged built-in extractor results, while
changed files are still hashed and extracted.

TypeScript/JavaScript, Go, Rust, and Haskell use bundled helper assets.
Ordinary source analysis prepares a needed missing or stale helper when its
language toolchain is available. Prewarm explicitly for offline or strictly
read-only work, then select `--helper-preparation never`:

```bash
llm-wiki prepare-extractors --src-dir .
```

## Codebase Source Adapter

`extract` and `context` can be used without adopting the generated wiki as the maintained documentation format:

```bash
llm-wiki extract --src-dir <repo> --summary --read-only
llm-wiki context --src-dir <repo> --budget 8000 --format json --focus changed --read-only
```

`extract` emits `schema_version: "llm-wiki-extract/v1"` with relative source paths. `--output` writes JSON or Markdown directly, and `--allow-external-src` opts into trusted source roots outside the current working directory. Exact `--paths` entries can select a file under an otherwise excluded generated agent worktree. A context token budget and focus constrain output only after a full deep inventory scan, so run context as a serialized heavy gate.

## Bootstrap

Current project setup uses `packed-v4-deflate` knowledge, an `indexed-v8`
manifest and task-request v2 defaults. These are setup and upgrade choices;
explicit legacy formats remain compatibility options, and an existing wiki's
formats must be inspected rather than inferred. See
[[Public Behavior Reference|Public-Behavior-Reference]].

`bootstrap` creates the first generated wiki from an existing codebase:

```bash
llm-wiki bootstrap --src-dir . --wiki-dir docs/llm_wiki
```

It performs a deep extraction by default and writes the sync manifest for later incremental updates.
`--api-contracts` opts into the canonical API page, and `--openapi-file` implies
that surface plus full depth.

## Sync

Run `sync` to bring the local wiki in line with the selected source tree.

```bash
llm-wiki sync --src-dir . --wiki-dir docs/llm_wiki --jobs 1 --dry-run
```

The manifest records source hashes, generation inputs and the policies for
optional pages. A change to an OpenAPI export, a Dockerfile or a dependency
can affect the index and related pages even when a particular module has
the same hash. Review the preview before repeating the command without
`--dry-run`.

A generated table can contain two kinds of content. If a function changes
its parameters, sync can refresh its signature while preserving the
description attached to that function. Check that the description still
explains the new behavior. If a function disappears, inspect the old row and
links to it. Moving a row under another heading leaves the old signature in
front of readers.

Local integrity checks and review of public documentation answer separate
questions. See [[Manual sync|Keeping-the-Wiki-in-Sync#manual-sync]] and
[[Maintaining a sibling wiki|Maintaining-a-Sibling-Wiki#inspect-impact]].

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
llm-wiki lint --strict --wiki-dir docs/llm_wiki --src-dir . --jobs 1
```

It reports broken links, orphan pages, missing modules, stale entities, undocumented classes, broken workflow links, and undocumented infrastructure files.

Use `llm-wiki lint --profile` when automation needs one JSON object containing
issues, diagnostics, and timing data. Extractor failures are represented as
lint issues in that JSON output.

## Safety Fuses

Manual `trigger-agent` automation includes safeguards:

- A lock prevents concurrent wiki syncs.
- A circuit breaker opens after repeated subagent failures.
- Diff and prompt size guards skip oversized syncs unless forced.
- Generated prompt files are written under `.git/` and should not be committed.

These safeguards reduce risk but do not make untrusted agent execution safe.
