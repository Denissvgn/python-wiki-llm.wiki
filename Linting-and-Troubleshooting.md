# Linting and Troubleshooting

`lint` is the main health check for generated wiki content.

```bash
llm-wiki lint --wiki-dir docs/llm_wiki --src-dir .
llm-wiki lint --strict --wiki-dir docs/llm_wiki --src-dir .
```

It exits `0` when the wiki is healthy and `1` when issues are found.

## What Lint Checks

`lint` checks for:

- Broken local Markdown links.
- Orphan pages.
- Undocumented classes.
- Stale entity pages.
- Missing module pages.
- Broken workflow links.
- Undocumented Docker and Compose files.
- Stale infrastructure pages.
- Plugin lint rule issues.
- Team policy and convention issues.
- Strict-mode structure and manifest freshness.

Workflow broken-link diagnostics are shown separately for readability. If the same link is already counted by the general broken-link pass, it is not counted a second time in the final issue total.

Archived legacy pages under `legacy/` are ignored by lint.

## CI Reports

Use `ci-check` when CI needs a strict report artifact:

```bash
llm-wiki ci-check --src-dir . --wiki-dir docs/llm_wiki
llm-wiki ci-check --format markdown --report .git/llm-wiki-ci-report.md
llm-wiki ci-check --format json
```

See [[CI Checks and Metrics|CI-Checks-and-Metrics]].

## Common Issues

### No wiki directory

Run `init` and `bootstrap`:

```bash
llm-wiki init --agent copilot
llm-wiki bootstrap --src-dir . --wiki-dir docs/llm_wiki
```

### Missing manifest

If `sync` reports no manifest but an older wiki exists, the first `sync` can seed a baseline without modifying pages.

If there is no wiki at all, run:

```bash
llm-wiki bootstrap --src-dir . --wiki-dir docs/llm_wiki
```

### Missing language toolchain

Install the missing toolchain, then rerun extraction or bootstrap.

Examples:

- Node.js and npm for TypeScript.
- Go for Go projects.
- Cargo/Rust for Rust projects.

### Existing unrelated hook

`install-hook` refuses to replace a post-commit hook that does not look like an LLM Wiki hook.

Inspect the existing hook manually, then use:

```bash
llm-wiki install-hook --force
```

Only use `--force` when replacing that hook is intentional.

### Circuit breaker is open

After repeated subagent failures, background sync disables itself.

Reset it with:

```bash
llm-wiki trigger-agent --reset-breaker
```

Review `.git/llm-wiki-sync.log` before resetting.

### Prompt or diff too large

`trigger-agent` skips sync when the diff or prompt exceeds configured limits.

Options:

```bash
llm-wiki trigger-agent --agent claude --max-diff-lines 2000
llm-wiki trigger-agent --agent claude --max-prompt-bytes 3000000
llm-wiki trigger-agent --agent claude --force
```

Use `--force` only when the agent can handle the larger prompt.

### Path validation failure

`--src-dir` and `--wiki-dir` must resolve inside the current project root.

Run commands from the repository root and use relative paths inside the project.

## Debugging Commands

Check installed integration state:

```bash
llm-wiki status --wiki-dir docs/llm_wiki
```

Inspect changed files only:

```bash
llm-wiki extract --src-dir . --changed --summary
```

Inspect one file:

```bash
llm-wiki extract --src-dir . --paths src/example.py --deep
```

Generate an IDE prompt without writing a file:

```bash
llm-wiki generate-prompt --print
```
