# FAQ

## Is this repository's `wiki/` folder the same as `docs/llm_wiki/`?

No.

`wiki/` is the GitHub Wiki source for this project.

`docs/llm_wiki/` is the generated product output that `llm-wiki` creates inside projects that use the CLI.

## Which agent should I choose first?

Use `copilot`, `cursor`, or `generic` first if you want a human review step before the agent edits files.

Use `claude`, `aider`, or `opencode` only when you trust the repository and the headless agent environment.

## Does `init` require the selected CLI agent to be installed?

No. If a CLI agent such as `claude`, `aider`, or `opencode` is missing from `PATH`, `init` warns but still creates files.

Headless auto-sync will not work until the executable is installed.

## Can I use a custom wiki directory?

Yes.

```bash
llm-wiki init --agent copilot --wiki-dir .wiki
llm-wiki bootstrap --src-dir . --wiki-dir .wiki
llm-wiki lint --wiki-dir .wiki --src-dir .
```

## Can I use this outside Git?

Some commands work without Git, but hook and diff-driven workflows assume a Git repository.

For normal use, run from the root of a Git repository.

## Why did `sync` say the wiki is up to date?

`sync` compares source file hashes against `.llm-wiki-manifest.json`. If no tracked source file changed, there is nothing to regenerate.

## Why did auto-sync stop running?

The circuit breaker may be open after repeated subagent failures.

Check status:

```bash
llm-wiki status
```

Then inspect `.git/llm-wiki-sync.log` and reset if appropriate:

```bash
llm-wiki trigger-agent --reset-breaker
```

## Does the project have a formal contribution process?

No. The source is MIT licensed and the project currently follows a fork-first stance. Public issues are still useful for reproducible bugs and discussion, and project spaces are governed by the code of conduct.

## Where should security issues go?

Do not file public issues for vulnerabilities. Use GitHub private vulnerability reporting if enabled, or contact the maintainer listed in `pyproject.toml`.

## What should I commit?

Commit generated wiki pages only after review.

Do not commit prompt files, background logs, circuit breaker state, local agent config, or other `.git/llm-wiki-*` runtime artifacts.
