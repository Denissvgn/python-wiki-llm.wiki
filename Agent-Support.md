# Agent Support

LLM Wiki CLI supports CLI agents that can be invoked manually and IDE agents that require a human to paste a prompt into the editor chat. All agents use explicit maintenance commands; Git hooks are not installed.

## Supported Agents

| Agent | Schema file | Sync mode |
|---|---|---|
| `claude` | `CLAUDE.md` | Explicit sync; optional manual CLI trigger |
| `aider` | `.aider.conf.yml` | Explicit sync; optional manual CLI trigger |
| `opencode` | `.opencode/instructions.md` | Explicit sync; optional manual CLI trigger |
| `copilot` | `.github/copilot-instructions.md` | IDE prompt |
| `cursor` | `.cursorrules` | IDE prompt |
| `generic` | `AGENTS.md` | IDE prompt |

New generic-mode installs and upgrades write `AGENTS.md`. Legacy `.agents.md` files are not migrated automatically; uninstall and plugin removal still scan them for managed LLM Wiki blocks.

## CLI Agents

CLI agents can be launched explicitly through `llm-wiki trigger-agent`.

The explicit trigger command:

1. Reads the last commit diff.
2. Extracts current source structure.
3. Writes `.git/llm-wiki-prompt.txt`.
4. Starts the selected agent process.
5. Expects the agent to update the wiki, run lint, and commit the wiki update.

CLI agents must already be installed on `PATH`. `init` warns when a selected CLI agent is missing for manual trigger-agent use, but it still writes files.

Generated instructions tell agents to use the current safe command flow:

```bash
llm-wiki sync --src-dir . --wiki-dir docs/llm_wiki --jobs 1
llm-wiki lint --strict --src-dir . --wiki-dir docs/llm_wiki --jobs 1
```

## Resource-Aware Agent Execution

Generated instructions distinguish broad review from a narrow, supplied scope.
For broad repository work, the supervising agent runs one serialized context
scan before selecting source and wiki pages:

```bash
llm-wiki context --src-dir . --budget 8000 --focus changed --read-only
```

`--budget` and `--focus` bound the emitted payload after a full deep inventory;
they do not make context computationally cheap. For a narrow supplied diff or
file list, skip that full context scan and use `index.md` only for navigation.

In an interactive IDE or an environment with unknown capacity, the supervisor
owns all heavy-gate scheduling and runs at most one of context, full tests,
coverage, builds, browser suites, sync, lint, or CI at a time. Subagents may do
bounded read-only inspection, but they must not start a heavy gate unless the
supervisor explicitly assigns it. Generated incremental-sync prompts begin with
`llm-wiki extract --changed --summary`, inspect `git diff --stat`, and then read
only targeted diffs before running serialized sync and lint commands with
`--jobs 1`.

If a run reports `ENOSPC`, file-descriptor exhaustion, memory exhaustion,
executor-start failure, severe swapping, or editor unresponsiveness, stop
launching work. Preserve the evidence, mark unfinished gates inconclusive, and
recover capacity before at most one manual `--jobs 1` retry. Do not replay the
same parallel burst automatically.

Tool-issue reporting instructions are optional. Enable them during initialization
with `llm-wiki init --issue-reporting`, or toggle an existing installation with
`llm-wiki upgrade --issue-reporting` / `--no-issue-reporting`. When enabled,
agents are asked to record `llm-wiki` failures as local
`llm-wiki-issues/*.md` files. Nothing is uploaded or submitted automatically;
review and redact a report before sharing it outside the repository.

When `dependencies.md` or `load-order.md` exists, generated instructions also tell agents to inspect those regenerated architecture pages. Their `## Notes` sections are agent-owned: agents should document intentional import cycles, dynamic imports, side effects, load-order caveats, and notable dependency rationale discovered from the current change. Projects bootstrapped with `--skip-dependencies`, or older wikis without those architecture pages, are left untouched by this workflow.

When `flows/` pages exist, generated instructions also tell agents to inspect the regenerated `## Data flow` sections. Agents should use boundary effects and static-analysis gaps as review inputs, then keep the human-authored `## Behavior` section aligned with observed side effects, outputs, and flow responsibilities.

Generated Mermaid diagrams, generated tables, canonical links, headings, and filenames are CLI-owned structure. Agents should not edit generated diagrams by hand; they should maintain semantic sections such as descriptions, `## Behavior`, `## Notes`, and concise `log.md` summaries.

Lint reports import cycles, undeclared dependencies, and unused declared dependencies as warning diagnostics. Agents should review and document intentional findings, even though those warnings do not fail `lint --strict` by themselves.

For TypeScript/JavaScript, Go, Rust, or Haskell repositories, agents are also instructed to prepare helpers when extraction reports a missing prepared helper:

```bash
llm-wiki prepare-extractors --src-dir .
```

If Go is installed but the default executable cannot run, set `LLM_WIKI_GO=/absolute/path/to/go` before running `prepare-extractors`. If GHC needs to be selected explicitly, set `LLM_WIKI_GHC=/absolute/path/to/ghc`.

## Reviewed Prompts

Generate a prompt explicitly and review it before sending it to the agent:

```bash
llm-wiki generate-prompt --print
```

Git hook installation is retired. `llm-wiki upgrade` removes unmodified legacy
LLM Wiki hooks and preserves customized or unrelated scripts.

## Bundled Agent Skills

The package ships reusable agent skills — `SKILL.md` workflow directories
(Claude Code-compatible) — under `llm_wiki_cli/skills/`. Bundled skills include:

- `wiki-sync` refreshes generated content and guides edits to authored prose.
  Review the result locally. Make a separate wiki commit only when authorized.
- `wiki-bootstrap`: first-time wiki creation with deterministic bootstrap,
  centrality-ranked semantic follow-through, and a resumable remainder backlog.
- `attack-surface`: deep read-only extraction, security-model discovery,
  data-flow gap/truncation review, and prioritized exposure reporting.
- `dep-audit`: dependency diagnostic triage for cycles, undeclared,
  unused, visibility, and documentation-drift findings.
- `dep-vuln-triage`: vulnerable-dependency exposure triage using lockfile
  versions, advisory lookup, and import-site reachability.
- `doc-hub`: multi-repo documentation hub aggregation with
  `site export --wiki-root` and `site check`.
- `doc-review`: documentation finding triage from review JSON, branch diffs,
  lint reports, or sync diagnostics.
- `impact-analysis`: read-only blast-radius tracing through graph queries and a
  docs-to-update checklist.
- `infra-review`: deployment-surface review for Docker, Compose, Kubernetes,
  and GitHub Actions infrastructure pages.
- `usage-examples`: real usage evidence capture, media attachment under
  `assets/<surface>/<page-stem>/`, media validation cleanup, and honest
  capture-blocker reporting.
- `onboarding-guide`: persona-scoped "start here" guide authoring from current
  wiki evidence.
- `publish-docs`: static-site export/check plus real builder handoff when the
  builder is installed.
- `user-docs-author`: full user documentation authoring from deterministic
  `sync`/`lint`/`site export --profile user`/`site check` evidence, with
  semantic guide prose and validation-backed adjustment.
- `wiki-reference`: environment-aware command selection, context-cost guidance,
  extractor execution-plan semantics, and safe validation orchestration.

```bash
llm-wiki skills list
llm-wiki skills install
llm-wiki skills install --skill native-coding
llm-wiki skills export --dest ~/.claude/skills # personal skills directory
```

`skills install` uses `.claude/skills/` for a configured Claude project and
`.llm-wiki/skills/` for other configured agents; an unconfigured project keeps
the Claude default. A new-project `init` provisions only the managed
`wiki-reference` tree by default. Other bundled workflows, including
`native-coding`, remain explicit install/export choices and include their
bundled dependencies.

Ordinary skill installation and export preserve locally edited files unless
`--force` is requested. `upgrade` is the deliberate refresh path for expected
managed reference files. Unexpected or unsafe entries stay preserved and block
the refresh until inspected. See [[Command Reference|Command-Reference]] and
[[Public Behavior Reference|Public-Behavior-Reference]] for current choices.

## Choosing an Agent

Use a prompt-only workflow when:

- You want to review the prompt before the agent acts.
- The repository contains sensitive or unfamiliar code.
- You are evaluating the tool for the first time.

Use manual `trigger-agent` only when:

- You trust the repository and the agent environment.
- You are comfortable reviewing agent commits after they are created.
- You intentionally want to delegate a sync to a CLI process.

## Local Agent Preference

`init` saves the selected agent and generated-instruction preferences in
`.git/.llm-wiki-agent`. This includes the opt-in issue-reporting setting. The
file is local to each developer's checkout and is not meant to be committed.
Later `init` runs reuse this agent when `--agent` is omitted, so a preference
toggle updates the same agent instruction file.

Switch the stored agent with:

```bash
llm-wiki upgrade --agent aider
```

## Safety Notes

Manual trigger-agent sync grants substantial local authority to the external agent process. Treat it like any other automation that can edit files and run commands in your repository.

Do not use manual trigger-agent sync in untrusted repositories.

Watcher-limit or inotify symptoms are evidence of host or IDE resource pressure.
They are not, by themselves, proof that `llm-wiki` leaked watchers or caused an
editor restart; preserve them as non-causal evidence and investigate the host
and integration separately.

`sync` also has built-in safety behavior that generated instructions expect agents to respect:

- invalid manifest hashes are repaired without editing wiki pages;
- broad source diffs stop before page writes unless `--force` is used;
- `--force` should be used only after confirming the broad update is intended;
- lint should be run in strict mode after sync.
