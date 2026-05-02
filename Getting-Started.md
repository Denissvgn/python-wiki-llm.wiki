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
pip install -e .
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

Generate pages from the current codebase:

```bash
llm-wiki bootstrap --src-dir . --wiki-dir docs/llm_wiki
```

This scans supported source files, creates module and entity pages, writes an index and log, and stores a sync manifest for future incremental updates.

## 4. Check the Result

```bash
llm-wiki lint --wiki-dir docs/llm_wiki --src-dir .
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
llm-wiki bootstrap --src-dir . --wiki-dir docs/llm_wiki
llm-wiki lint --wiki-dir docs/llm_wiki --src-dir .
llm-wiki install-hook
```

Then review wiki diffs manually for a few commits before enabling a headless CLI agent.

## Next Pages

- [[Installation and Requirements|Installation-and-Requirements]]
- [[Agent Support|Agent-Support]]
- [[Keeping the Wiki in Sync|Keeping-the-Wiki-in-Sync]]
- [[Security Model|Security-Model]]
