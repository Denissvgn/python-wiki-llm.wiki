# Getting Started

For complete Python, FastAPI, Go HTTP, and plugin projects with commands and expected output, see [[Examples|Examples]].

This guide gets a project from no wiki to a generated, linted LLM Wiki.

## 1. Install the CLI

```bash
pip install agent-wiki-cli
```

From a source checkout:

```bash
git clone https://github.com/Denissvgn/python-wiki-llm.git
cd python-wiki-llm
pip install -e ".[dev]"
```

## 2. Initialize Agent Rules

Run `init` from the root of the project you want to document:

```bash
llm-wiki init --agent copilot
```

If you want the generated agent rules to ask for local reports when the
`llm-wiki` CLI itself misbehaves, opt in explicitly:

```bash
llm-wiki init --agent copilot --issue-reporting
```

This only adds local guidance; it does not submit reports or enable telemetry.

Choose the agent you actually use:

- `claude`, `aider`, `opencode`: CLI agents that can be invoked manually with `trigger-agent`.
- `copilot`, `cursor`, `generic`: IDE agents that use generated prompts.

`init` creates the wiki directory structure, writes agent-specific instruction
files, and saves the local agent and instruction preferences in
`.git/.llm-wiki-agent`.

New setup installs the `wiki-reference` skill by default, enables quality hints,
and leaves local issue reporting disabled unless requested. `init` does not
prepare extractor helpers unless `--prepare-extractors` is supplied.

## 3. Bootstrap the Wiki

If the project contains TypeScript/JavaScript, Go, Rust, or Haskell sources,
install the corresponding toolchain. Ordinary bootstrap prepares needed bundled
helpers automatically. Prewarm them explicitly for offline or strictly read-only
work:

```bash
llm-wiki prepare-extractors --src-dir .
```

Generate pages from the current codebase:

```bash
llm-wiki bootstrap --src-dir . --wiki-dir docs/llm_wiki
```

This scans supported source files, creates module and entity pages, writes an index and log, and stores a sync manifest for future incremental updates.

Current setup uses `packed-v4-deflate` knowledge and an `indexed-v8` manifest.
Existing wiki formats remain an observed property of that wiki; inspect them
before choosing a migration or compatibility option.

## 4. Check the Result

```bash
llm-wiki lint --wiki-dir docs/llm_wiki --src-dir . --jobs 1
llm-wiki status --wiki-dir docs/llm_wiki
```

`lint` should exit `0` before the wiki is considered healthy.

## 5. Keep It Updated

After relevant source changes, run:

```bash
llm-wiki sync --src-dir . --wiki-dir docs/llm_wiki --jobs 1
llm-wiki lint --strict --src-dir . --wiki-dir docs/llm_wiki --jobs 1
```

Review affected semantic sections and re-sync if that review changes Markdown.
Use `llm-wiki generate-prompt --print` when a reviewed agent prompt is useful.
Existing installations retire unmodified Git hooks with `llm-wiki upgrade`.

For verified cleanup of superseded storage after a successful update, opt in
with `llm-wiki sync --prune-storage`. Recovery copies are retained outside the
wiki before deletion. `llm-wiki knowledge storage-check --require-referenced`
checks for leftovers without changing the wiki.

## Recommended First Workflow

For most teams, start with an IDE agent until you trust the generated diffs:

```bash
llm-wiki init --agent copilot
llm-wiki prepare-extractors --src-dir .
llm-wiki bootstrap --src-dir . --wiki-dir docs/llm_wiki
llm-wiki lint --strict --wiki-dir docs/llm_wiki --src-dir . --jobs 1
```

Then review wiki diffs manually for a few commits before using the explicit
`trigger-agent` command in trusted CLI-agent workflows.

For day-to-day manual updates, run:

```bash
llm-wiki sync --src-dir . --wiki-dir docs/llm_wiki --jobs 1
llm-wiki lint --strict --wiki-dir docs/llm_wiki --src-dir . --jobs 1
```

## Optional Team and CI Setup

After the generated wiki is stable, teams can add shared policy and strict CI
validation:

```bash
llm-wiki team init --wiki-dir docs/llm_wiki
llm-wiki ci-check --src-dir . --wiki-dir docs/llm_wiki --jobs 1
```

Use the MCP server when an agent or editor integration needs read-only wiki
context:

```bash
pip install "agent-wiki-cli[mcp]"
llm-wiki mcp --wiki-dir docs/llm_wiki --src-dir .
```

## Next Pages

- [[Installation and Requirements|Installation-and-Requirements]]
- [[Agent Support|Agent-Support]]
- [[Keeping the Wiki in Sync|Keeping-the-Wiki-in-Sync]]
- [[MCP Server|MCP-Server]]
- [[Team Workflows|Team-Workflows]]
- [[CI Checks and Metrics|CI-Checks-and-Metrics]]
- [[Security Model|Security-Model]]
