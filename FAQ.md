# FAQ

## Is this repository's `wiki/` folder the same as `docs/llm_wiki/`?

No.

The public GitHub wiki is a separate Git repository at
`https://github.com/Denissvgn/python-wiki-llm.wiki.git`. There is no tracked
`wiki/` directory in this source repository. Its manual topics are edited in
the sibling wiki; explicitly repository-owned topics use the source documents
declared in `.llm-wiki/publication.json`.

`docs/llm_wiki/` is this repository's native architecture wiki. The same CLI
creates that kind of repo-local wiki in adopting projects. It includes native
knowledge and manifest artifacts that are separate from the public pages.
See [[Maintaining a Sibling Wiki|Maintaining-a-Sibling-Wiki]].

## Which agent should I choose first?

Use `copilot`, `cursor`, or `generic` first if you want a human review step before the agent edits files.

Use `claude`, `aider`, or `opencode` with `trigger-agent` only when you trust
the repository and the CLI agent environment.

## Does `init` require the selected CLI agent to be installed?

No. If a CLI agent such as `claude`, `aider`, or `opencode` is missing from `PATH`, `init` warns but still creates files.

Manual `trigger-agent` will not work until the executable is installed.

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

`sync` compares the selected source and existing wiki evidence with the
manifest. A no-change result means its deterministic update found no required
change; it does not establish that authored semantic prose or public sibling
topics have been reviewed. Changes to wiki text, generated artifacts or source
selection can still require a refresh even when source file hashes match.

Use `queue` and `maintenance status` for native review work, and `docs impact`
for mapped public topics. `knowledge storage-check --require-referenced`
checks storage reachability separately.

## Why did `sync` stop on a large diff?

`sync` stops before writing pages when the affected source set is larger than
`50` files or more than `30%` of the existing manifest. Review the changed file
list and rerun with `llm-wiki sync --force` only when the broad update is
intentional.

## Why did `sync` repair the manifest but not update pages?

The existing `.llm-wiki-manifest.json` had missing or malformed source hashes.
`sync` treats that as unsafe for incremental page updates, rebuilds the manifest
from the current inventory, and exits without touching generated pages. Run
`sync` again after reviewing the repair.

## How do I fix a missing prepared helper error?

Run helper preparation from the project root:

```bash
llm-wiki prepare-extractors --src-dir .
```

This prepares TypeScript/JavaScript, Go, Rust, and Haskell helpers needed by the
current source tree. Ordinary source analysis can also prepare a missing or
stale bundled helper automatically. Install its language toolchain first.
Use `--helper-preparation never` after prewarming for offline work; strict
read-only and dry-run modes never perform helper setup. Follow the reported
tool, download or cache error rather than treating missing evidence as empty.

## Why does my v4.0.1 installation lack the sibling-wiki commands?

These pages follow the source default branch. The published v4.0.1 package was
created before the sibling-wiki workflow landed, and main still has the same
package metadata version. Use a source checkout containing the new commands,
install its `publication` extra, and inspect `llm-wiki docs wiki --help` and
`llm-wiki reference behavior --format json`. See
[[Installation and Requirements|Installation-and-Requirements]].

## Go is installed. Why does helper preparation still fail?

The default `go` executable may be a wrapper or a broken installation. The
error should name the executable path and stderr. Select the intended binary
explicitly:

```bash
LLM_WIKI_GO=/absolute/path/to/go llm-wiki prepare-extractors --language go
```

## Can `lint --profile` emit invalid JSON when extraction fails?

No. With `--profile`, stdout remains a single JSON object. Extractor failures
are included as `extractor_failure` issues, and the command exits `1`.

## Why did trigger-agent stop running?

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
