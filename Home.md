# LLM Wiki CLI

LLM Wiki CLI helps coding agents maintain a structured, repo-local architecture wiki from source code. It extracts project structure, writes Markdown pages for modules, entities, workflows, and infrastructure, and gives agents strict rules for keeping those pages current after code changes.

The package is published as `agent-wiki-cli`, and the console command is `llm-wiki`.

These pages follow the repository's default branch. Match a tagged source
revision to an installed release when checking version-specific behavior.

> Warning: manual `trigger-agent` can invoke external coding-agent CLIs. Use it
> only in repositories and execution environments you trust.

## What It Does

- Creates a local project wiki, usually at `docs/llm_wiki/`.
- Extracts structure from Python, TypeScript/JavaScript/TSX/JSX, Go, Rust, Haskell,
  Dockerfiles, Compose files, GitHub Actions workflows, Kubernetes manifests,
  and targeted runtime/config YAML.
- Generates registry-backed entity, module, workflow, user-flow,
  infrastructure, dependency, and load-order surfaces.
- Installs agent instruction files such as `CLAUDE.md`, `.github/copilot-instructions.md`, `.cursorrules`, or `AGENTS.md`.
- Supports explicit wiki maintenance, reviewed prompts, and manual CLI-agent triggers.
- Lints the wiki for broken links, stale pages, missing modules, missing entities, and undocumented infrastructure.
- Exposes read-only wiki context through an optional local MCP server and a
  supported Python API for source inventory and context payloads.
- Provides read-only codebase source-adapter outputs for tools that need stable JSON records without adopting the generated wiki format.
- Supports local plugins, shared team policy, static review reports, metrics,
  Obsidian mirror exports, and static-site mirror export/check commands from
  the canonical Markdown wiki. Static-site mirrors derive from the same
  canonical surfaces instead of becoming another editable source.
- Prepares isolated, agent-driven human-documentation workspaces from either a
  read-only source tree or an existing LLM-enriched wiki, without installing
  agent instructions into the target project or invoking a model in the core.
- Maps public wiki topics to source evidence and installed CLI/behavior
  declarations, prepares exact wiki candidates, and supports separately enabled
  reviewed delivery with source and target checks.

## Start Here

- [[Getting Started|Getting-Started]]
- [[Examples|Examples]]
- [[Installation and Requirements|Installation-and-Requirements]]
- [[Core Concepts|Core-Concepts]]
- [[Command Reference|Command-Reference]]
- [[Public Behavior Reference|Public-Behavior-Reference]]
- [[Security Model|Security-Model]]
- [[Maintaining a Sibling Wiki|Maintaining-a-Sibling-Wiki]]

## Common Workflows

### New project setup

```bash
pip install agent-wiki-cli
llm-wiki init --agent copilot
llm-wiki prepare-extractors --src-dir .
llm-wiki bootstrap --src-dir . --wiki-dir docs/llm_wiki
llm-wiki lint --strict --wiki-dir docs/llm_wiki --src-dir . --jobs 1
```

### Existing codebase bootstrap

```bash
llm-wiki init --agent claude
llm-wiki prepare-extractors --src-dir .
llm-wiki bootstrap --src-dir . --wiki-dir docs/llm_wiki --depth full
llm-wiki lint --strict --src-dir . --wiki-dir docs/llm_wiki --jobs 1
```

### IDE agent sync

```bash
llm-wiki generate-prompt --print
```

Paste the generated prompt into Copilot, Cursor, or another IDE agent.

### Manual CLI trigger

```bash
llm-wiki trigger-agent --agent claude
```

This explicit command delegates the last commit diff to a CLI agent.

### MCP and team workflows

```bash
pip install "agent-wiki-cli[mcp]"
llm-wiki mcp --wiki-dir docs/llm_wiki --src-dir .
llm-wiki team init
llm-wiki ci-check --src-dir . --wiki-dir docs/llm_wiki --jobs 1
```

Use MCP for read-only agent access to the wiki, `team` for shared policy, and
`ci-check` for strict validation reports.

### Codebase source adapter

```bash
llm-wiki extract --src-dir <repo> --summary --read-only
llm-wiki context --src-dir <repo> --budget 8000 --format json --focus changed --read-only
llm-wiki bootstrap --src-dir <repo> --wiki-dir sources/code_wikis/<source_id> --format json --source-adapter
```

Use this path when another system needs source evidence or architecture records without making LLM Wiki the maintained documentation format. The context budget and focus bound the emitted payload after a full deep source inventory; they do not make the scan computationally cheap, so serialize it with other repository-wide work.

### Standalone human documentation

```bash
llm-wiki docs prepare \
  --workspace ./project-docs \
  --baseline existing-wiki \
  --input-wiki-dir /path/to/project/docs/llm_wiki \
  --src-dir /path/to/project \
  --wiki-freshness require-current \
  --allow-external-src \
  --site-name "Project"
```

This path validates and snapshots the input wiki, preserves prior semantic
enrichments, and emits provider-neutral stage packets for a caller-owned agent
host. See [[Standalone Documentation Workspaces|Standalone-Documentation-Workspaces]].

## Project Facts

- Repository: `https://github.com/Denissvgn/python-wiki-llm`
- Distribution package: `agent-wiki-cli`
- Import package: `llm_wiki_cli`
- Console command: `llm-wiki`
- License: MIT
- Run `llm-wiki --version` to identify the installed CLI.
- See [published releases](https://github.com/Denissvgn/python-wiki-llm/releases) for version-specific changes.
- Python requirement: 3.11 or newer
- Current setup storage: `packed-v4-deflate` knowledge and `indexed-v8` manifest
- Supported agents: Claude Code, Aider, OpenCode, Copilot, Cursor, Generic

## More Pages

- [[Agent Support|Agent-Support]]
- [[Bootstrapping a Wiki|Bootstrapping-a-Wiki]]
- [[Standalone Documentation Workspaces|Standalone-Documentation-Workspaces]]
- [[Keeping the Wiki in Sync|Keeping-the-Wiki-in-Sync]]
- [[Maintaining a Sibling Wiki|Maintaining-a-Sibling-Wiki]]
- [[Multi-Language Extraction|Multi-Language-Extraction]]
- [[Infrastructure Documentation|Docker-and-Compose-Documentation]]
- [[MCP Server|MCP-Server]]
- [[Plugins and Skills|Plugins-and-Skills]]
- [[Team Workflows|Team-Workflows]]
- [[Obsidian Integration|Obsidian-Integration]]
- [[CI Checks and Metrics|CI-Checks-and-Metrics]]
- [[Wiki as Context Protocol|Wiki-as-Context-Protocol]]
- [[Codebase Source Integration|Codebase-Source-Integration]]
- [[Linting and Troubleshooting|Linting-and-Troubleshooting]]
- [[Migration and Upgrades|Migration-and-Upgrades]]
- [[Uninstalling|Uninstalling]]
- [[FAQ|FAQ]]
- [[Architecture|Architecture]]
- [[Development and Testing|Development-and-Testing]]
- [[Release and Publishing|Release-and-Publishing]]
