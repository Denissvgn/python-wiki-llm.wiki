# CI Checks and Metrics

`ci-check` runs strict wiki validation, writes a report, records a local metrics
event, and exits nonzero when validation fails.

## CI Check

```bash
llm-wiki ci-check --src-dir . --wiki-dir docs/llm_wiki
llm-wiki ci-check --format markdown --report .git/llm-wiki-ci-report.md
llm-wiki ci-check --format json
```

Strict validation includes:

- required wiki files and directories;
- fresh sync manifest;
- broken links and orphan pages;
- stale or missing entities, modules, workflows, and infrastructure pages;
- plugin lint rules;
- team policy checks.

## Pre-Commit Validation

Install an opt-in strict validation hook:

```bash
llm-wiki install-hook --enable-validation
```

Use this only when the team is ready for stale wiki coverage to block commits.

## Metrics

```bash
llm-wiki metrics --last 30d
llm-wiki metrics --format json
```

Metrics are local to the repository and are stored under
`.git/llm-wiki-metrics.jsonl` when Git metadata is available.

## Related Pages

- [[Linting and Troubleshooting|Linting-and-Troubleshooting]]
- [[Team Workflows|Team-Workflows]]
- [[Command Reference|Command-Reference]]
