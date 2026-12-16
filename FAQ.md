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

An up-to-date result means that sync found no work to apply for the selected
inputs. If a page still looks wrong, check the source and wiki directories,
the source selection and any optional inputs such as a saved OpenAPI export.

1. Preview the same inputs with `--dry-run`. Leave `--verify` off the
   preview command. Omit `--force` and `--prune-storage` for a simple preview.
   Check the affected pages and any warnings about incomplete analysis.
2. Compare the rendered headings, signatures, links and retired rows with
   the source. Editing a description or refreshing the manifest alone cannot
   repair an obsolete signature. Preserve any authored explanation that still
   belongs with the current code.
3. After the appropriate refresh, run `ci-check --require-fresh` with the same
   roots. Use `queue` and `maintenance status` to inspect native review work.

A passing local check leaves the editorial decision to the maintainers.
Use `docs impact` to find mapped public topics that need a review. For a
separate storage audit, use `knowledge storage-check --require-referenced`.

## Why did `sync` stop on a large diff?

A writing sync stops when it would affect more than 50 source files. With at
least 10 sources in the previous manifest, it also stops above 30% of that
count. For example, 31 affected files out of 100 trigger the percentage guard.
Infrastructure changes and optional page creation have separate counts.

Run the preview command printed with the refusal. Check the proposed
creations and removals, including authored content on retiring pages. Use
`--force` only for an explicitly approved broad update. If the inputs change,
repeat the preview. See [[Sync safety|Keeping-the-Wiki-in-Sync#sync-safety]].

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

These pages follow the source default branch. The v4.0.1 package predates
the sibling-wiki commands. Run `llm-wiki --version` and `llm-wiki docs wiki
--help` in the environment you actually use. If the command is missing,
choose a version that includes it or follow the
[[source checkout instructions|Installation-and-Requirements#python-package]].
The current project includes its Markdown renderer as a runtime dependency.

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
