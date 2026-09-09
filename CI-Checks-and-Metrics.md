# CI Checks and Metrics

`ci-check` runs strict wiki validation, writes a report, records a local metrics
event when possible, and exits nonzero when validation fails.

## CI Check

```bash
llm-wiki ci-check --src-dir . --wiki-dir docs/llm_wiki
llm-wiki ci-check --src-dir . --wiki-dir docs/llm_wiki --jobs 1
llm-wiki ci-check --src-dir . --wiki-dir docs/llm_wiki --include-tests go
llm-wiki ci-check --src-dir /path/to/repo --wiki-dir docs/llm_wiki --allow-external-src
llm-wiki ci-check --format markdown --report .git/llm-wiki-ci-report.md
llm-wiki ci-check --format markdown --report ../artifacts/llm-wiki-ci-report.md
llm-wiki ci-check --format json
```

On a controlled CI runner with explicitly reserved CPU and no competing
repository-wide gates, parallel resolution can be enabled deliberately:

```bash
llm-wiki ci-check --src-dir . --wiki-dir docs/llm_wiki --jobs auto
```

Do not combine that setting with nested test, build, coverage, browser, sync, or
lint fan-out in the same capacity pool.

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
`"parallel_safe": true`. Other plugin extractors remain sequential. Use `1`
when runner capacity is not explicitly reserved.
Use `--include-tests go` when CI validates a wiki that intentionally includes
Go `_test.go` files. Without it, CI uses the default production Go inventory.
Use `--allow-external-src` only for trusted source roots outside the runner
workspace; `--wiki-dir` still uses the normal project-root write guard.

Every `ci-check` CLI run emits one flushed `Extractor plan:` line to stderr
after absent and cache-elided work is removed and before extraction begins. JSON
stdout stays parseable. `--format json` adds execution metadata under
`execution.extractor_jobs`, including the raw request, resolved limit, eligible
parallel-plan count, effective worker count, and deterministic parallel,
sequential, and cache-elided plan-id lists. Text and Markdown reports, default
lint serialization, MCP responses, sync state, and manifests omit this object.
The command exits `1` when validation issues exist.

```json
{
  "execution": {
    "extractor_jobs": {
      "requested_jobs": "auto",
      "resolved_jobs": 20,
      "eligible_parallel_plans": 2,
      "effective_workers": 2,
      "parallel_plan_ids": ["python", "typescript"],
      "sequential_plan_ids": [],
      "cache_elided_plan_ids": []
    }
  }
}
```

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

## Explicit Validation

Run strict validation directly or use the read-only GitHub Actions gate:

```bash
llm-wiki lint --strict --src-dir . --wiki-dir docs/llm_wiki --jobs 1
```

Git hook installation is retired. `llm-wiki upgrade` removes unmodified legacy
validation hooks.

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
