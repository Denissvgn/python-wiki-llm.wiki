# Keeping the Wiki in Sync

After the first bootstrap, keep the generated wiki aligned with code changes using explicit `sync` commands or reviewed IDE prompts.

## Manual Sync

Start with a preview. Run the writing command only after reviewing the
proposed changes, on a branch authorized to refresh this wiki.

```bash
llm-wiki sync --src-dir . --wiki-dir docs/llm_wiki --jobs 1 --dry-run
```

With the same roots, source selection and prepared helpers, apply the
refresh and check the written wiki.

```bash
llm-wiki sync --src-dir . --wiki-dir docs/llm_wiki --jobs 1 --verify
git diff -- docs/llm_wiki
git status --short -- docs/llm_wiki
```

`--verify` runs strict checks with freshness required after the write.
If a check reports an issue, the files remain available for inspection.
Run the preview and the verified write separately.

When reviewing the diff, follow a changed signature to its module and any
related entry points. Check removed rows as well as additions. Keep useful
human descriptions with the right rows and distinguish examples from live
API listings. Follow links from `index.md`, including the first infrastructure
page added to a project. Two entry points with similar names may need
separate review to establish which source each page describes.

For an agent-driven incremental update, keep discovery narrow before the two
heavy validation commands:

```bash
llm-wiki extract --src-dir . --changed --summary
git diff --stat
git diff -- path/to/changed/file
llm-wiki sync --src-dir . --wiki-dir docs/llm_wiki --jobs 1
llm-wiki lint --strict --wiki-dir docs/llm_wiki --src-dir . --jobs 1
```

The supervising agent owns this sequence. Do not run unrelated context scans,
full tests, coverage, builds, browser suites, sync, lint, or CI alongside it in
an interactive or capacity-unknown environment.

`sync` compares the live source tree with `.llm-wiki-manifest.json`.

Full bootstrap initializes reuse metadata for fully evaluated built-in source
knowledge. With unchanged source, wiki content, and generation settings, the
first sync preserves the generated files and their modification times.
`--no-cache` controls source-inventory caching. `--rebuild-knowledge` runs the
full knowledge builder; its output follows the same generation policies.

It can:

- Regenerate pages for changed files.
- Create pages for new files.
- Deprecate pages for deleted source files.
- Detect moved entities in common cases.
- Rebuild `index.md`.
- Append to `log.md`.

By default, `sync` preserves user-authored semantic descriptions in entity and
module pages while refreshing generated metadata such as source line numbers.
Use `--no-preserve-semantic` when you want regenerated pages to replace those
semantic descriptions with the current extractor output.

Generated entity `## Relationships` sections and module `## Local dependency
map` sections are also kept current when relationship or dependency data changes
because of another source file, including Haskell imports resolved by declared
module name. Sync replaces only those generated sections and does not rewrite
semantic descriptions, table descriptions, or older module pages that never
opted into local dependency maps.

When `dependencies.md` or `load-order.md` already exists, `sync` also
regenerates those architecture pages from the current dependency inventory. Their
human-authored `## Notes` sections are preserved by default, and the pages are
written only when regenerated content changes. Projects bootstrapped with
`--skip-dependencies`, or older wikis without those pages, stay untouched.
Agents own the semantic pass for those notes: document intentional cycles,
dynamic imports, side effects, load-order caveats, and notable dependency
rationale from the current source change.

When `flows/*.md` pages already exist, `sync` also refreshes their generated
call sequence and `## Data flow` sections from the current inventory. It reuses
the run's inventory, resolved call edges, and data-flow context while updating
those pages. Refreshed Python process flows also expand statically visible
`__main__` wrappers such as `asyncio.run(main_entry())` and keep related
internal import dependencies separate from the call-only modules touched list.
The human-authored `## Behavior` section remains the semantic preservation
boundary.

Ordinary sync also refreshes older verbose receiver labels into compact labels
such as `ReportBuilder(…).build` in both diagrams. The diagram is an overview. Check the evidence tables for the calls
shown in more detail and read the reported gaps and truncation notices before
drawing conclusions about a longer path. An unchanged repeat sync preserves
the refreshed pages and their modification times.

When `api-contracts.md` exists, sync refreshes its generated operation,
parameter, response, source-link, and diagnostic content while preserving
`## Notes`. Matching HTTP flows receive refreshed contract summaries without
changing their preserved `## Behavior` sections.

### Selective Surface Initialization

Older or intentionally minimal wikis can backfill only selected optional
surfaces:

```bash
llm-wiki sync --initialize-surfaces flows,dependencies --flow-category http --exclude-tests --dry-run
llm-wiki sync --initialize-surfaces flows,dependencies --flow-category http --exclude-tests
llm-wiki sync --initialize-surfaces api-contracts --openapi-file openapi.yaml --dry-run
```

This is a surface-only mode: ordinary entity/module source changes are reported
and deferred. Only missing requested pages and the necessary index, log,
`.llm-wiki-surface.json`, and manifest policy are written. Flow category and
test-exclusion choices persist in the manifest, including a zero-candidate
policy, so later source additions follow the same scope. Existing pages outside
the filter are never deleted.

`--dry-run` previews both ordinary sync and explicit surface initialization
without writes, including cache or helper setup. More than 50 planned pages, or more than 30% of a canonical wiki with
at least 10 pages, requires `--force` after reviewing the preview.

An explicit `--openapi-file` enables the API-contract surface and persists its
source-relative path, SHA-256, and format. A spec-only change refreshes the page
even when source hashes are clean. A missing or malformed persisted spec fails
before writes. Use `--clear-openapi-file` to return deliberately to static
authority.

When existing `guides/*.md` pages are present, `sync` links and counts them
from `index.md` for discoverability but does not create guide pages or rewrite
guide bodies.

When `sync` rebuilds `index.md`, it regenerates the registry-backed landing
page with surface counts, grouped page links, dependency architecture links only
when those pages exist, and a log link. With semantic preservation enabled, old
custom top-level index sections are kept at the end, and old free-form intro
text is migrated under `## Notes`. Use `--no-preserve-semantic` to regenerate a
clean index without those custom sections.

Custom top-level sections are the supported way to keep user-owned page
categories indexed. For example, keep `## Configuration Docs` in `index.md`
with links to `config_docs/recording_rules_yml.md` and
`config_docs/grafana_dashboards.md`; `sync` preserves the section by default, so
the linked pages are not reported as orphans by `lint --strict`.

`sync` also refreshes `.llm-wiki-surface.json`, the machine-readable surface
index beside the manifest. If source pages are already current but the surface
index is missing or stale, a no-change sync regenerates that JSON artifact from
the current Markdown pages and inventory.

During extraction, `sync` prints progress before and after the current source
inventory is built, then reports diff and write work. It uses the same
persistent deep-inventory cache as `lint` when a Git directory is available.
Use `--cache-stats` to print cache diagnostics after the normal sync summary.

## Cache and Parallel Extraction

### Verified Storage Cleanup

Successful updates can leave immutable storage objects from earlier
generations. To remove only verified, unreferenced objects after sync succeeds:

```bash
llm-wiki sync --src-dir . --wiki-dir docs/llm_wiki --jobs 1 --prune-storage
llm-wiki knowledge storage-check --wiki-dir docs/llm_wiki --require-referenced
```

Cleanup checks a stable generation, prepares a bounded plan, verifies
recovery, applies that plan and audits the result. Unknown objects,
incomplete inspection and changed inputs stop cleanup. Dry runs do not
prune.

When all removed objects match Git HEAD and no recovery directory was
specified, the commit provides recovery. In that case the command reports
the Git backup and writes no separate copy. To request copies outside the
wiki, use `--storage-recovery-dir PATH`. Retain any reported recovery
manifest with the copies.

`storage-check --require-referenced` performs a complete read-only audit and
fails for unreferenced or unrecognized storage. Ordinary Git-delivery checks
cover the referenced snapshot and do not replace this reachability check.

### Inventory Reuse

Warm `sync` runs reuse unchanged built-in extractor results from
`.git/llm-wiki-inventory-cache.json`. Current source files are still hashed, and
new or changed files are extracted before the manifest is updated.

```bash
llm-wiki sync --jobs 1 --cache-stats
llm-wiki sync --rebuild-cache
llm-wiki sync --no-cache
llm-wiki sync --cache-dir .cache/llm-wiki-inventory
llm-wiki sync --cache-dir .cache/llm-wiki-inventory --helper-cache-dir .cache/llm-wiki-helpers
llm-wiki sync --include-tests go
llm-wiki sync --src-dir /path/to/repo --wiki-dir docs/llm_wiki --allow-external-src
llm-wiki sync --no-preserve-semantic
```

Only when the command has an isolated terminal or explicitly reserved capacity,
opt into uncapped logical-CPU resolution:

```bash
llm-wiki sync --jobs auto --cache-stats
```

`--cache-dir` controls only `llm-wiki-inventory-cache.json`. Use
`--helper-cache-dir` when language helpers were prepared in a separate
cache with `llm-wiki prepare-extractors --cache-dir`.
`--include-tests go` opts Go `_test.go` files into the inventory, generated
module pages, and sync manifest. Omit it to keep the default production-source
inventory.

`--jobs` accepts a positive integer or `auto`. Use `1` for interactive and
capacity-unknown runs. Fresh built-in language plans and plugin extractors that
declare `parallel_safe` can run concurrently; other plugin plans stay
sequential. The CLI writes one flushed `Extractor plan:` line to stderr after
absent and warm-cache work is removed and before extraction begins. See
[[Multi-Language Extraction|Multi-Language-Extraction]] for requested, resolved,
and effective concurrency semantics.
Use `--allow-external-src` only for trusted source roots outside the current
working directory; pass it to `sync`, `lint`, and `ci-check` when a
source-adapter wiki points at an external source root. Wiki writes remain
constrained by `--wiki-dir`.
Sync also reports known unsupported sources when a visible source extension has
no active extractor, even when the supported-language wiki is up to date.
Haskell `.hs` and `.lhs` files are registered as built-in source files. Its
bundled helper emits syntax-only inventory; ordinary source analysis can
prepare it automatically when GHC is available. Offline and strict read-only
runs require an already prepared helper.

## Sync Safety

Review `sync --dry-run` before broad generator refreshes. Repeating with
`--force` can authorize stale generated-surface retirement, including authored
`Behavior` on the retired surfaces. The force run recomputes the plan from
current inputs, so repeat preview and review if those inputs change. Ownership
and integrity checks remain enforced.

`sync` has several safeguards for large repositories:

- If an existing manifest contains missing or malformed source hashes, `sync`
  repairs the manifest from the current inventory, prints that wiki pages were
  not modified, and exits successfully.
- The count guard triggers above 50 affected sources. The percentage guard
  triggers above 30% when the previous manifest contains at least 10 sources.
  A change affecting exactly 50 files can still trigger the percentage guard.
- Infrastructure sources and pages created by explicit initialization have
  separate counts. Read each reason and the proposed retirements before
  deciding whether to authorize a broad update.
- Generated entity pages, module pages, `index.md`, and deprecation updates are
  content-aware. If regenerated Markdown is identical, the file is not rewritten
  or counted as updated.
- Unchanged source files are summarized instead of printing one `SKIP` line per
  file.

## Entity Naming Collisions

Entity pages are collision-aware. If two modules define `GanttResponse`, sync
preserves both entities and uses module context in the page filenames, such as:

```text
entities/schemas_gantt_GanttResponse.md
entities/types_gantt_GanttResponse.md
```

Module links and `index.md` are regenerated against the same canonical page map
so adding a frontend/backend entity with the same name does not turn the older
entity into a stale or moved page. If one source file contains duplicate class
names, later occurrences use stable suffixes such as `TestErrorHandling_2.md`.

## IDE Agent Prompt Workflow

Generate a prompt when you want an agent to review the recent changes:

```bash
llm-wiki generate-prompt --print
llm-wiki generate-prompt --change-type feature
llm-wiki generate-prompt --template compact
```

Review the prompt before using it in the agent chat. Git commits do not trigger
library-managed prompt generation or maintenance.

## Manual CLI Agent Trigger

For trusted Claude Code, Aider, or OpenCode workflows, run `trigger-agent`
explicitly:

```bash
llm-wiki trigger-agent --agent claude
```

The command writes logs to:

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

## Explicit Validation and Legacy Hook Cleanup

Run validation at a maintenance checkpoint, or configure the read-only CI gate:

```bash
llm-wiki lint --strict --src-dir . --wiki-dir docs/llm_wiki --jobs 1
```

Git hook installation is retired. After updating the package, run
`llm-wiki upgrade` in each affected repository to remove unmodified legacy
`post-commit`, `pre-commit`, and `pre-push` hooks. Customized and unrelated hooks
are preserved. No bot-commit environment flag is required by current LLM Wiki
maintenance.

## Healthy Sync Criteria

Check the result against the intended change.

- Run the applicable strict checks with the same source and wiki roots.
- Confirm that affected pages, generated links and any new log entries
  describe the change. An unchanged run can leave the log untouched.
- Review authored text for accuracy and re-anchor semantic edits before
  committing. Assess mapped public topics separately with `docs impact`.
- Keep temporary prompt files and local automation logs out of the commit.
