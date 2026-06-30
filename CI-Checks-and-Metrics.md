# CI Checks and Metrics

`ci-check` runs strict wiki validation, writes a report, records a local metrics
event when possible, and exits nonzero when validation fails.

## CI Check

```bash
llm-wiki ci-check --src-dir . --wiki-dir docs/llm_wiki
llm-wiki ci-check --src-dir . --wiki-dir docs/llm_wiki --jobs auto
llm-wiki ci-check --src-dir . --wiki-dir docs/llm_wiki --include-tests go
llm-wiki ci-check --src-dir /path/to/repo --wiki-dir docs/llm_wiki --allow-external-src
llm-wiki ci-check --format markdown --report .git/llm-wiki-ci-report.md
llm-wiki ci-check --format markdown --report ../artifacts/llm-wiki-ci-report.md
llm-wiki ci-check --format json
```

Strict validation includes:

- required wiki files and directories;
- fresh sync manifest;
- broken links and orphan pages;
- stale or missing entities, modules, workflows, and infrastructure pages;
- stale dependency architecture pages when `dependencies.md` or
  `load-order.md` exists but current source analysis has no modules;
- plugin lint rules;
- team policy checks.

`ci-check` uses the persistent inventory cache by default when a Git directory
is available. `--jobs` accepts a positive integer or `auto` and parallelizes
fresh built-in extractor work plus plugin extractors whose manifests set
`"parallel_safe": true`. Other plugin extractors remain sequential.
Use `--include-tests go` when CI validates a wiki that intentionally includes
Go `_test.go` files. Without it, CI uses the default production Go inventory.
Use `--allow-external-src` only for trusted source roots outside the runner
workspace; `--wiki-dir` still uses the normal project-root write guard.

The JSON format is unchanged by cache and jobs support except for additive
diagnostics. It is intended for CI parsing and exits `1` when validation issues
exist.

Dependency cycles, undeclared dependencies, and unused declared dependencies
are warning diagnostics, not validation failures. Unsupported sources are info
diagnostics when known source extensions lack an active extractor. Text,
markdown, and JSON reports include diagnostics; diagnostic-only reports still
exit `0`.
Python monorepos may use nested `pyproject.toml` and `requirements*.txt`
manifests; those manifests apply to files under their directory. Python
import/distribution aliases such as `grpc` -> `grpcio` and local monorepo
distributions discovered from package manifests participate in dependency
reconciliation. Go `// indirect` requirements are transitive dependencies and
are not reported as unused direct imports.

## Report Paths

`--report` is an explicit output path. Relative paths are resolved from the
current working directory, absolute paths are accepted, and parent directories
are created before writing.

`--src-dir` and `--wiki-dir` still use project-root path validation.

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

Metrics writes are best-effort. If the metrics file or parent directory cannot
be created, `ci-check` still reports validation results and keeps the correct
exit code.

## Related Pages

- [[Linting and Troubleshooting|Linting-and-Troubleshooting]]
- [[Team Workflows|Team-Workflows]]
- [[Command Reference|Command-Reference]]
