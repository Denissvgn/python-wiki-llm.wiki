# Keeping the Wiki in Sync

After the first bootstrap, keep the generated wiki aligned with code changes using `sync`, IDE prompts, or a post-commit hook.

## Manual Sync

Run incremental sync directly:

```bash
llm-wiki sync --src-dir . --wiki-dir docs/llm_wiki
llm-wiki lint --wiki-dir docs/llm_wiki --src-dir .
```

`sync` compares the live source tree with `.llm-wiki-manifest.json`.

It can:

- Regenerate pages for changed files.
- Create pages for new files.
- Deprecate pages for deleted source files.
- Detect moved entities in common cases.
- Rebuild `index.md`.
- Append to `log.md`.

## IDE Agent Prompt Workflow

For Copilot, Cursor, or Generic agents:

```bash
llm-wiki install-hook --agent copilot
```

After a commit, the hook writes:

```text
.git/llm-wiki-prompt.txt
```

Paste that prompt into the IDE chat. The prompt asks the agent to inspect the last commit, update affected wiki pages, run lint, and commit the result.

Generate a prompt manually:

```bash
llm-wiki generate-prompt --print
llm-wiki generate-prompt --change-type feature
llm-wiki generate-prompt --template compact
```

## CLI Agent Auto-Sync

For Claude Code, Aider, or OpenCode:

```bash
llm-wiki install-hook --agent claude
```

The post-commit hook starts `llm-wiki trigger-agent` in the background.

The background process writes logs to:

```text
.git/llm-wiki-sync.log
```

## Guardrails

`trigger-agent` includes several controls:

- `--timeout`: maximum agent runtime in seconds, default `300`.
- `--max-diff-lines`: skip oversized diffs, default `1000`.
- `--max-prompt-bytes`: skip oversized prompts, default `2000000`.
- `--force`: bypass diff and prompt size guards.
- `--reset-breaker`: reset the circuit breaker.

Example:

```bash
llm-wiki trigger-agent --agent claude --timeout 600 --max-diff-lines 2000
```

## Strict Validation Hook

Teams that want stale wiki coverage to block commits can add an opt-in
pre-commit validation hook:

```bash
llm-wiki install-hook --enable-validation
```

This runs `llm-wiki lint --strict` before commit. Use it only after the wiki is
already healthy.

## Avoiding Recursive Bot Commits

The hook checks `LLM_WIKI_AUTO_COMMIT`. Bot commits created with that environment variable set do not trigger another wiki sync.

```bash
LLM_WIKI_AUTO_COMMIT=1 git commit -m "docs(wiki): auto-update [bot]"
```

## Healthy Sync Criteria

A sync is complete when:

- `llm-wiki lint --wiki-dir docs/llm_wiki --src-dir .` exits `0`.
- `llm-wiki ci-check --src-dir . --wiki-dir docs/llm_wiki` exits `0` when strict validation is required.
- Only pages affected by the code change are modified.
- `log.md` has a concise entry.
- Generated prompt files and logs remain uncommitted.
