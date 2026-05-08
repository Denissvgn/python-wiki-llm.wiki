# Agent Support

LLM Wiki CLI supports two kinds of agents: CLI agents that can run headlessly and IDE agents that require a human to paste a prompt into the editor chat.

## Supported Agents

| Agent | Schema file | Sync mode |
|---|---|---|
| `claude` | `CLAUDE.md` | Headless background process |
| `aider` | `.aider.conf.yml` | Headless background process |
| `opencode` | `.opencode/instructions.md` | Headless background process |
| `copilot` | `.github/copilot-instructions.md` | IDE prompt |
| `cursor` | `.cursorrules` | IDE prompt |
| `generic` | `AGENTS.md` | IDE prompt |

New generic-mode installs and upgrades write `AGENTS.md`. Legacy `.agents.md` files are not migrated automatically; uninstall and plugin removal still scan them for managed LLM Wiki blocks.

## CLI Agents

CLI agents are launched by the post-commit hook through `llm-wiki trigger-agent`.

The hook:

1. Reads the last commit diff.
2. Extracts current source structure.
3. Writes `.git/llm-wiki-prompt.txt`.
4. Starts the selected agent in a detached process.
5. Expects the agent to update the wiki, run lint, and commit the wiki update.

CLI agents must already be installed on `PATH`. `init` warns when a selected CLI agent is missing, but it still writes files.

Generated instructions tell agents to use the current safe command flow:

```bash
llm-wiki sync --src-dir . --wiki-dir docs/llm_wiki --jobs auto
llm-wiki lint --strict --src-dir . --wiki-dir docs/llm_wiki --jobs auto
```

For TypeScript, Go, or Rust repositories, agents are also instructed to prepare
helpers when extraction reports a missing prepared helper:

```bash
llm-wiki prepare-extractors --src-dir .
```

If Go is installed but the default executable cannot run, set
`LLM_WIKI_GO=/absolute/path/to/go` before running `prepare-extractors`.

## IDE Agents

IDE agents cannot be started safely by a Git hook. For these agents, `install-hook` writes a post-commit hook that generates a prompt file instead:

```bash
llm-wiki install-hook --agent copilot
```

After committing, paste `.git/llm-wiki-prompt.txt` into the IDE agent chat.

You can generate the prompt manually:

```bash
llm-wiki generate-prompt --print
```

## Choosing an Agent

Use an IDE agent when:

- You want to review the prompt before the agent acts.
- The repository contains sensitive or unfamiliar code.
- You are evaluating the tool for the first time.

Use a CLI agent when:

- You trust the repository and the agent environment.
- You are comfortable reviewing bot commits after they are created.
- You want wiki maintenance to happen automatically after commits.

## Local Agent Preference

`init` saves the selected agent in `.git/.llm-wiki-agent`. This file is local to each developer's checkout and is not meant to be committed.

Override the stored value when installing hooks:

```bash
llm-wiki install-hook --agent aider
```

## Safety Notes

Headless sync grants substantial local authority to the external agent process. Treat it like any other automation that can edit files and run commands in your repository.

Do not use headless sync in untrusted repositories.

`sync` also has built-in safety behavior that generated instructions expect
agents to respect:

- invalid manifest hashes are repaired without editing wiki pages;
- broad source diffs stop before page writes unless `--force` is used;
- `--force` should be used only after confirming the broad update is intended;
- lint should be run in strict mode after sync.
