# Linting and Troubleshooting

`lint` is the main health check for generated wiki content.

```bash
llm-wiki lint --wiki-dir docs/llm_wiki --src-dir .
llm-wiki lint --strict --wiki-dir docs/llm_wiki --src-dir . --jobs 1
llm-wiki lint --wiki-dir docs/llm_wiki --src-dir . --include-tests go
```

It exits `0` when the wiki is healthy and `1` when issues are found.

## What Lint Checks

`lint` checks for:

- Broken local Markdown links.
- Broken local media links for image and video usage assets.
- Orphan pages.
- Undocumented classes.
- Stale entity pages.
- Missing module pages.
- Broken workflow links.
- Undocumented Docker, Compose, GitHub Actions, and Kubernetes infrastructure files.
- Stale infrastructure pages.
- Optional dependency architecture pages (`dependencies.md` and
  `load-order.md`) when they exist.
- Plugin lint rule issues.
- Team policy and convention issues.
- Strict-mode structure and manifest freshness.

Workflow broken-link diagnostics are shown separately for readability. If the same link is already counted by the general broken-link pass, it is not counted a second time in the final issue total.

When `dependencies.md` or `load-order.md` exists, lint reruns dependency
analysis from the current source inventory. Import cycles, undeclared
dependencies, and unused declared dependencies are diagnostics with warning
severity; they are visible in human output and profile JSON but do not make
`lint` or `ci-check` fail by themselves. If one of those pages exists but the
current analysis finds no source modules, lint reports a stale architecture
page issue.
For monorepos, Python `requirements*.txt`, TypeScript/JavaScript
`package.json`, and Go `go.mod` manifests are scoped to their directory subtree.
Go imports matching the nearest module path, including nested module roots, are
treated as internal before undeclared/unused reconciliation. TypeScript imports
are resolved through the nearest `tsconfig.json` `baseUrl`/`paths` aliases before
dependency reconciliation. Generic internal import matching is scoped by the
importer's language before external dependency reconciliation, so same-stem
files in other languages do not consume external imports. Supported lockfiles
and exact pins may add optional dependency `versions` metadata, but malformed
or missing lockfiles do not change lint pass/fail behavior. Dependency manifests
inside generated agent worktree copies, gitignored directories, and other paths
outside the default source snapshot boundary are ignored during reconciliation.
Haskell Cabal manifests are scoped by nearest manifest directory; Stack
`extra-deps` and Nix hints are optional only, and the Haskell classifier reports
only explicit known module-prefix mappings. Go `// indirect` requirements are
treated as transitive dependencies rather than unused direct imports.

Known but unsupported source files are diagnostics with info severity. These
notices mean the wiki is complete for active extractors only; they do not fail
`lint`, `lint --strict`, or `ci-check`. Haskell `.hs` and `.lhs` files are now
registered as built-in source files. Its bundled helper emits syntax-only
inventory, with automatic preparation during ordinary source analysis when
GHC is available. Offline and strict read-only runs need a prewarmed helper.

Archived legacy pages under `legacy/` are ignored by lint.

Media files under `assets/` are semantic, agent-owned documentation assets.
Markdown image embeds and media links, same-page reference-style images, raw
`<img>`, `<video>`, and `<source>` tags, and local `srcset` candidates are
recognized for `.png`, `.jpg`, `.jpeg`, `.webp`, `.gif`, `.svg`, `.mp4`, and
`.webm` files. Fenced examples are ignored by media lint. Missing referenced
media is a hard `media_link_broken` issue. Missing image alt text, media files
above the default 2 MB threshold, unreferenced media files, page-local media
outside `assets/`, unrecognized non-hidden files under `assets/`, and
symlinked media that resolves outside the wiki root are warning diagnostics:
`media_missing_alt_text`, `media_oversize`, `media_orphan`,
`media_outside_assets`, `asset_unrecognized_type`, and
`media_symlink_escape`. Tune the size warning with
`--media-size-warn-bytes`.

## Runtime outputs and progress

An unwritable implicit inventory cache is disabled with a stderr warning.
Explicit `--cache-dir` and `LLM_WIKI_CACHE_DIR` destinations are checked before
extraction. A late cache-save failure preserves the computed findings and is
visible without `--cache-stats`. `--no-cache` cannot be combined with
`--cache-dir` or `--rebuild-cache`.

For CI without a report file, use `ci-check --no-report --format json`.
`--report-schema v2` includes cache/report status and separates the check's
exit code from a required report-write failure. An implicit report failure
preserves check exit `0` or `1`; explicit destination errors and late required
report failures exit `2`. Report replacement is atomic.

Automatic CI JSON uses v1 for legacy knowledge and v4 for migrated knowledge
with analysis compatibility metadata. Select `--comparison-policy exact-v1`
when requesting explicit v2 or v3 output for a migrated wiki.

Use `--progress always --progress-format json` for flushed phase events on
stderr, or `--progress never` to suppress phase events. Automatic progress
includes heartbeats during long non-interactive operations. Result JSON
remains on stdout.

A successful sync can record reusable generation inputs. Later unchanged runs
still validate the committed snapshot and check live input identity before
skipping knowledge generation. Use `--rebuild-knowledge` for a full-builder
comparison; disabling the source cache alone does not force knowledge rebuild.
Governed writes continue to require their ledger and governance lock.

## Profile and Cache Diagnostics

Use `--profile` when automation needs machine-readable lint output and timing
data:

```bash
llm-wiki lint --profile --wiki-dir docs/llm_wiki --src-dir . --jobs 1
```

With `--profile`, stdout is a single JSON object containing report fields,
diagnostics, and phase timings, including the `dependencies` phase when the
architecture-page checks run. This remains true when extraction fails; the
failure is returned as an `extractor_failure` issue and the command exits `1`.

Profile JSON also includes additive execution metadata:

```json
{
  "execution": {
    "extractor_jobs": {
      "requested_jobs": 1,
      "resolved_jobs": 1,
      "eligible_parallel_plans": 2,
      "effective_workers": 1,
      "parallel_plan_ids": ["python", "typescript"],
      "sequential_plan_ids": [],
      "cache_elided_plan_ids": []
    }
  }
}
```

Default report serialization and MCP lint responses omit `execution`. Every CLI
lint scan emits one flushed `Extractor plan:` line to stderr before extractor
work starts, so profile stdout remains one parseable JSON object.

`lint` uses a persistent deep-inventory cache by default when a Git directory is
available. Cache controls:

```bash
llm-wiki lint --cache-stats
llm-wiki lint --rebuild-cache
llm-wiki lint --no-cache
llm-wiki lint --cache-dir .cache/llm-wiki-inventory
llm-wiki lint --cache-dir .cache/llm-wiki-inventory --helper-cache-dir .cache/llm-wiki-helpers
llm-wiki lint --include-tests go
llm-wiki lint --src-dir /path/to/repo --wiki-dir docs/llm_wiki --allow-external-src
```

Use `--jobs 1` for interactive or capacity-unknown validation. A positive
integer or `auto` can opt fresh parallel-safe extraction plans into concurrency
when the command has isolated or explicitly reserved capacity. Cached plans are
elided, and plugin extractors without `parallel_safe` remain sequential.
`--helper-cache-dir` points Go/Rust/Haskell extraction at prepared helpers; it is
separate from the inventory cache controlled by `--cache-dir`.
Use `--include-tests go` when the wiki intentionally documents Go `_test.go`
files; otherwise lint uses the default production-source inventory.
Use `--allow-external-src` only for trusted source roots outside the current
working directory; `--wiki-dir` remains constrained to the runner project.

## CI Reports

Use `ci-check` when CI needs a strict report artifact:

```bash
llm-wiki ci-check --src-dir . --wiki-dir docs/llm_wiki
llm-wiki ci-check --src-dir . --wiki-dir docs/llm_wiki --jobs 1
llm-wiki ci-check --src-dir . --wiki-dir docs/llm_wiki --include-tests go
llm-wiki ci-check --format markdown --report .git/llm-wiki-ci-report.md
llm-wiki ci-check --format markdown --report ../artifacts/llm-wiki-ci-report.md
llm-wiki ci-check --format json
```

Diagnostic-only dependency warnings and unsupported-source notices keep
`ci-check` passing. Markdown, text, and JSON reports include diagnostics so CI
artifacts still show dependency drift and extractor coverage gaps.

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

Install the missing toolchain, then prepare extractors and rerun extraction or
bootstrap.

Examples:

- Node.js and npm for TypeScript/JavaScript.
- Go for Go projects.
- Cargo/Rust for Rust projects.
- GHC for Haskell projects.

```bash
llm-wiki prepare-extractors --src-dir .
```

If Go is installed but the default executable cannot run, set `LLM_WIKI_GO` to
the intended binary:

```bash
LLM_WIKI_GO=/absolute/path/to/go llm-wiki prepare-extractors --language go
```

If GHC is installed but the default executable cannot run, set `LLM_WIKI_GHC`
to the intended binary:

```bash
LLM_WIKI_GHC=/absolute/path/to/ghc llm-wiki prepare-extractors --language haskell
```

Ordinary source analysis can prepare a needed missing or stale bundled helper.
That may download locked dependencies or compile the helper in its managed
cache. Install the language toolchain first; helper setup does not install
toolchains or project dependencies. Prewarm explicitly before offline work and
use `--helper-preparation never` to avoid setup. Strict read-only, previews and
dry runs require existing helpers. The Haskell helper emits syntax-only
inventory without typechecking the target project or starting Haskell Language
Server. Haskell dependency
reconciliation parses Cabal metadata statically, treats Stack `extra-deps` and
Nix hints as optional advisory metadata, and ignores unknown import prefixes
rather than guessing package names. GHC 9.6.x is the supported Haskell helper
toolchain for this release; newer GHC 9.x releases are best-effort, and older
or malformed GHC version output fails during helper preparation.

### Resource capacity exhausted

Resource-specific guidance is reported for `ENOSPC`, `EMFILE`, `ENFILE`,
`ENOMEM`, `EAGAIN`, `MemoryError`, and executor-start failures. Recover host
capacity first, then attempt at most one manual retry with `--jobs 1`. The CLI
does not automatically repeat extraction after work may already have started.

Treat `ENOSPC` as non-causal: it can mean disk or quota exhaustion, or host
watcher capacity exhaustion. Inotify or watcher-limit messages and editor
unresponsiveness are evidence of host or IDE resource pressure, not proof that
`llm-wiki` leaked watchers or caused an editor restart. Preserve the original
error and inspect host/integration behavior separately before assigning cause.

### Sync stopped on a large diff

Check the affected count in the refusal. More than 50 source files triggers
the count guard. With at least 10 sources in the previous manifest, more than
30% also triggers the percentage guard. Infrastructure sources and optional
page creation are measured separately.

Run the preview command from the refusal and check the proposed changes.
For the default setup, use the following override only after reviewing and
approving the broad update and any removals.

```bash
llm-wiki sync --force
```

`--force` can authorize broad updates and stale generated-surface retirement,
including authored `Behavior` on retired surfaces. Inspect `sync --dry-run`
first and repeat the preview if inputs change. Force does not waive ownership,
integrity, extractor, path or manifest checks; the force run recomputes its plan
from current inputs.

### Manifest repaired without page updates

If source hashes in `.llm-wiki-manifest.json` are missing or malformed, `sync`
repairs the manifest from the current inventory and exits without modifying
entity, module, index, or log pages. Run `sync` again after reviewing the
manifest repair.

### OpenAPI input rejected or persisted contracts cannot refresh

`--openapi-file` must resolve inside `--src-dir` and contain UTF-8 OpenAPI
3.0.x or 3.1.x JSON/YAML no larger than 16 MiB. The CLI safely loads YAML and
never fetches external `$ref` targets. Missing or malformed persisted
`generation_inputs.openapi` state fails before sync writes; restore the recorded
file or run:

```bash
llm-wiki sync --clear-openapi-file
```

Unresolved local/external references, dynamic router prefixes, dependency
parameters, and static/OpenAPI mismatches remain explicit diagnostics. Test
sources and `include_in_schema=False` routes are intentionally excluded from
the production operation inventory while raw declarations remain extractable.

### Surface initialization requires preview or force

`--dry-run` also previews ordinary sync. For explicit surface initialization,
review its category, exclusion, deferred-source, policy, and page counts. If creation exceeds 50
pages or 30% of an existing wiki with at least 10 pages, rerun with `--force`
only after confirming the scope.

### Legacy Git hooks

Git hook installation is retired. Remove unmodified LLM Wiki hooks with:

```bash
llm-wiki upgrade
```

Customized and unrelated scripts remain untouched, including when an older
script passes `upgrade --force`. If cleanup reports an unsafe or unreadable
path, inspect that path before retrying. A hook changed during cleanup is
preserved; upgrade reports the failed cleanup instead of overwriting it.

### Circuit breaker is open

After repeated subagent failures, manual trigger-agent sync disables itself.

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

`ci-check --report` is different: it is an explicit output path. It may point
outside the repository, and parent directories are created when possible.

### Standalone documentation prepare will not resume

Compatible `llm-wiki docs prepare` calls resume the recorded run. A changed
source/input hash, helper or capture root, semantic budget, adjustment-loop
limit, output format, link mode, freshness policy, or source-plugin trust
decision fails closed. Review `docs status`, then choose a new workspace or use
the explicit `--refresh` option. Refresh archives only owned workspace
artifacts; it never updates the source or adopted input wiki in place.

### Existing wiki freshness cannot be verified

Use `require-current` when the imported manifest must match the available
source. Choose `refresh-snapshot` only when rebuilding the isolated workspace
copy is intended. Use `allow-unverified` only when a visibly limited local
artifact is acceptable; it cannot become source-verified `publish_ready`.

`require-current` verifies manifest-listed source paths. If source files were
added after that manifest was produced, refresh the workspace snapshot before
claiming coverage.

### Standalone run is blocked by semantic readiness

Inspect these local evidence files:

```text
.llm-wiki-docs/evidence/semantic-worklist.json
.llm-wiki-docs/evidence/semantic-readiness.json
.llm-wiki-docs/evidence/lint.json
.llm-wiki-docs/evidence/ci-check.json
```

Every required P0 and selected P1 item must be completed or validly accounted
for. Reuse is allowed only for grounded, reuse-eligible imported prose.
Completed/reused work cites its canonical page, and every deferral has exactly
one rationale. A selected P1 deferral keeps the readiness gate closed.

### Live-service observation produced no capture

This is expected from the deterministic core. `--observe-live-service` records
permission only and requires a disposable `--capture-dir`; it does not make an
HTTP request or run capture tooling. The caller-owned host must separately
authorize and execute observation, treat responses as untrusted evidence, and
return only supported result/evidence records.

### Provider/model selection is unverified

Standalone packets are provider-neutral. The host may select a native
Anthropic/Gemini, OpenAI/Codex, OpenAI-compatible, Mistral, DeepSeek,
Alibaba/Qwen, other hosted, gateway, or local model, but core routing metadata
is only a caller-maintained label. Keep credentials outside packets, qualify
the exact runner/backend/model, and store an authoritative execution receipt
separately. Do not infer actual cost or model use from the requested tier.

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

Inspect authoritative API reconciliation or preview a backfill:

```bash
llm-wiki extract --src-dir . --deep --openapi-file openapi.yaml
llm-wiki sync --initialize-surfaces api-contracts --openapi-file openapi.yaml --dry-run
```

Prepare helpers for non-Python extraction:

```bash
llm-wiki prepare-extractors --src-dir .
```

Generate an IDE prompt without writing a file:

```bash
llm-wiki generate-prompt --print
```
