# LLM Wiki CLI

LLM Wiki CLI helps coding agents maintain a structured, repo-local architecture wiki from source code. It extracts project structure, writes Markdown pages for modules, entities, workflows, and infrastructure, and gives agents strict rules for keeping those pages current after code changes.

The package is published as `agent-wiki-cli`, and the console command is `llm-wiki`.

> Warning: background auto-sync can invoke external coding-agent CLIs without human confirmation. Only enable headless automation in repositories and execution environments you trust.

## What It Does

- Creates a local project wiki, usually at `docs/llm_wiki/`.
- Extracts structure from Python, TypeScript/TSX, Go, Rust, Dockerfiles, and Compose files.
- Generates entity, module, workflow, and infrastructure pages.
- Installs agent instruction files such as `CLAUDE.md`, `.github/copilot-instructions.md`, `.cursorrules`, or `AGENTS.md`.
- Supports both headless CLI agents and IDE agents that need a ready-to-paste sync prompt.
- Lints the wiki for broken links, stale pages, missing modules, missing entities, and undocumented infrastructure.
- Exposes read-only wiki context through an optional local MCP server.
- Provides read-only codebase source-adapter outputs for tools that need stable JSON records without adopting the generated wiki format.
- Supports local plugins, shared team policy, static review reports, metrics, and Obsidian mirror exports.

## Start Here

- [[Getting Started|Getting-Started]]
- [[Installation and Requirements|Installation-and-Requirements]]
- [[Core Concepts|Core-Concepts]]
- [[Command Reference|Command-Reference]]
- [[Security Model|Security-Model]]

## Common Workflows

### New project setup

```bash
pip install agent-wiki-cli
llm-wiki init --agent copilot
llm-wiki prepare-extractors --src-dir .
llm-wiki bootstrap --src-dir . --wiki-dir docs/llm_wiki
llm-wiki lint --strict --wiki-dir docs/llm_wiki --src-dir . --jobs auto
```

### Existing codebase bootstrap

```bash
llm-wiki init --agent claude
llm-wiki prepare-extractors --src-dir .
llm-wiki bootstrap --src-dir . --wiki-dir docs/llm_wiki --depth full
llm-wiki lint --strict --src-dir . --wiki-dir docs/llm_wiki --jobs auto
llm-wiki install-hook
```

### IDE agent sync

```bash
llm-wiki generate-prompt --print
```

Paste the generated prompt into Copilot, Cursor, or another IDE agent.

### Headless CLI sync

```bash
llm-wiki install-hook --agent claude
```

After each commit, the post-commit hook starts a background sync process.

### MCP and team workflows

```bash
pip install "agent-wiki-cli[mcp]"
llm-wiki mcp --wiki-dir docs/llm_wiki --src-dir .
llm-wiki team init
llm-wiki ci-check --src-dir . --wiki-dir docs/llm_wiki --jobs auto
```

Use MCP for read-only agent access to the wiki, `team` for shared policy, and
`ci-check` for strict validation reports.

### Codebase source adapter

```bash
llm-wiki extract --src-dir <repo> --summary --read-only
llm-wiki context --src-dir <repo> --budget 12000 --format json --focus all --read-only
llm-wiki bootstrap --src-dir <repo> --wiki-dir sources/code_wikis/<source_id> --format json --source-adapter
```

Use this path when another system needs source evidence or architecture records without making LLM Wiki the maintained documentation format.

## Project Facts

- Repository: `https://github.com/Denissvgn/python-wiki-llm`
- Distribution package: `agent-wiki-cli`
- Import package: `llm_wiki_cli`
- Console command: `llm-wiki`
- License: MIT
- Current source metadata version: `0.5.2`
- Latest documented release: `0.5.2` (2026-05-10)
- Python support in CI: Python 3.9, 3.12, and 3.13 on Ubuntu, macOS, and Windows
- Supported agents: Claude Code, Aider, OpenCode, Copilot, Cursor, Generic

## More Pages

- [[Agent Support|Agent-Support]]
- [[Bootstrapping a Wiki|Bootstrapping-a-Wiki]]
- [[Keeping the Wiki in Sync|Keeping-the-Wiki-in-Sync]]
- [[Multi-Language Extraction|Multi-Language-Extraction]]
- [[Docker and Compose Documentation|Docker-and-Compose-Documentation]]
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
