# Getting Started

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

Choose the agent you actually use:

- `claude`, `aider`, `opencode`: CLI agents that can run headless auto-sync.
- `copilot`, `cursor`, `generic`: IDE agents that use generated prompts.

`init` creates the wiki directory structure, writes agent-specific instruction files, and saves the local agent preference in `.git/.llm-wiki-agent`.

## 3. Bootstrap the Wiki

If the project contains TypeScript, Go, or Rust sources, prepare helper
extractors first:

```bash
llm-wiki prepare-extractors --src-dir .
```

Generate pages from the current codebase:

```bash
llm-wiki bootstrap --src-dir . --wiki-dir docs/llm_wiki
```

This scans supported source files, creates module and entity pages, writes an index and log, and stores a sync manifest for future incremental updates.

## 4. Check the Result

```bash
llm-wiki lint --wiki-dir docs/llm_wiki --src-dir . --jobs auto
llm-wiki status --wiki-dir docs/llm_wiki
```

`lint` should exit `0` before the wiki is considered healthy.

## 5. Keep It Updated

For IDE agents:

```bash
llm-wiki install-hook --agent copilot
```

After each commit, the hook writes `.git/llm-wiki-prompt.txt`. Paste it into the IDE agent chat.

For CLI agents:

```bash
llm-wiki install-hook --agent claude
```

After each commit, the hook starts a detached background sync.

## Recommended First Workflow

For most teams, start with an IDE agent until you trust the generated diffs:

```bash
llm-wiki init --agent copilot
llm-wiki prepare-extractors --src-dir .
llm-wiki bootstrap --src-dir . --wiki-dir docs/llm_wiki
llm-wiki lint --strict --wiki-dir docs/llm_wiki --src-dir . --jobs auto
llm-wiki install-hook
```

Then review wiki diffs manually for a few commits before enabling a headless CLI agent.

For day-to-day manual updates, run:

```bash
llm-wiki sync --src-dir . --wiki-dir docs/llm_wiki --jobs auto
llm-wiki lint --strict --wiki-dir docs/llm_wiki --src-dir . --jobs auto
```

## Optional Team and CI Setup

After the generated wiki is stable, teams can add shared policy and strict CI
validation:

```bash
llm-wiki team init --wiki-dir docs/llm_wiki
llm-wiki ci-check --src-dir . --wiki-dir docs/llm_wiki --jobs auto
llm-wiki install-hook --enable-validation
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
