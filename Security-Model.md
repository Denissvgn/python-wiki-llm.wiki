# Security Model

LLM Wiki CLI runs locally in developer repositories and integrates with source
files, reviewed prompts, and explicitly invoked external coding-agent CLIs.

Do not run agent automation in untrusted repositories.

## Highest-Risk Areas

The security policy identifies these high-risk areas:

- Manual CLI-agent execution through `trigger-agent`.
- Prompt files generated from git diffs and source inventory.
- Path handling for `--src-dir`, `--wiki-dir`, and generated page links.
- Subprocess execution for TypeScript/JavaScript, Go, Rust, and Haskell extractors.
- Local plugin entry points and lint rules.
- Local MCP HTTP exposure.
- Preservation and migration of existing wiki content.

## Manual CLI-Agent Execution

Git hook installation is retired. Generate prompts explicitly for review.
The explicit `trigger-agent` command can run a CLI agent manually. For example,
the Claude path uses a command shape like:

```bash
claude -p
```

LLM Wiki does not add Claude's permission-bypass flag. Permission decisions stay
with the selected agent's normal permission model. Review your agent
configuration and local permissions before using manual trigger-agent sync.

## Reviewed Prompts

Generate a prompt explicitly when you want to inspect it before agent execution:

```bash
llm-wiki generate-prompt --print
```

LLM Wiki does not install Git hooks. During `upgrade`, exact historical script
recognition and guarded deletion retire library-owned hooks. Modified and
unrelated scripts are preserved; cleanup does not follow unsafe hook paths or
delete a replacement from stale ownership evidence.

## Generated Local Artifacts

Generated prompt and runtime files may contain code, diffs, or operational details.

Do not commit or share:

- `.git/llm-wiki-prompt.txt`
- `.git/llm-wiki-sync.log`
- `.git/llm-wiki-breaker.json`
- `.git/llm-wiki-*.txt`
- `.git/llm-wiki-*.log`

The project attempts to ignore local artifacts, but users remain responsible for reviewing commits.

Metrics and CI reports are also local runtime artifacts:

- `.git/llm-wiki-metrics.jsonl`
- `.git/llm-wiki-ci-report.md`

Inventory and helper caches are local runtime artifacts too:

- `.git/llm-wiki-inventory-cache.json`
- `.git/llm-wiki-extractors/`

## Path Boundaries

The CLI validates user-provided `--src-dir` and `--wiki-dir` values so they resolve inside the current project root by default.

`extract`, `context`, `bootstrap`, `sync`, `lint`, and `ci-check` have an explicit `--allow-external-src` opt-in for trusted source roots outside the current working directory. This relaxes only the source-read boundary: `--wiki-dir` and other write paths still use project-root validation, and explicit `--paths` are constrained to the selected source root. Default snapshots exclude generated agent worktree copies such as `.claude/worktrees/**`; an exact `--paths` entry can intentionally select one file there. `ci-check --report` is an explicit caller-selected artifact path and may point outside the project root.

`extract --read-only` and `context --read-only` are intended for source-adapter integrations. They do not write wiki files, hooks, manifests, local config, helper-preparation output, or cache state. They may still read source files, `.gitignore`, package markers, prepared helper metadata, and Git metadata; an explicit `--output` path is the caller-requested exception.

This reduces accidental writes outside the repository, but it is not a sandbox for arbitrary untrusted code.

## Subprocess Extractors

TypeScript/JavaScript, Go, Rust, and Haskell support uses bundled subprocess extractors and external toolchains.

Install those toolchains from trusted sources. Do not run extraction against untrusted repositories without understanding the toolchain behavior.

Ordinary source analysis can prepare a missing or stale bundled helper
automatically. That setup may download locked dependencies or compile the
helper in a managed cache; it does not install language toolchains or project
dependencies. Prewarm with `llm-wiki prepare-extractors`, then select
`--helper-preparation never` for offline runs or runs that must avoid setup.
Explicit `--read-only`, previews and dry runs never prepare helpers.
The Haskell helper emits syntax-only inventory without typechecking the target
project. Haskell dependency reconciliation parses local metadata only: Cabal
manifests are read statically, Stack `extra-deps` and Nix hints are optional
advisory metadata, and no package manager is executed. GHC 9.6.x is the
supported Haskell helper toolchain for this release; newer GHC 9.x releases are
best-effort, and older or malformed GHC version output fails during helper
preparation.

If the default Go executable is not the intended binary, set `LLM_WIKI_GO` to an
absolute path before preparing helpers.
If the default GHC executable is not the intended binary, set `LLM_WIKI_GHC` to
an absolute path before preparing Haskell helpers.

Local metrics writes are best-effort. Failure to write
`.git/llm-wiki-metrics.jsonl` does not change validation results or exit codes.

## Plugins

Plugins are project-local code. Install plugins only from trusted paths in the
repository. Manifest validation prevents path escapes, duplicate extractor
languages, and entry-point modules outside the plugin directory. Runtime loading
rechecks installed entry points before import, but trusted plugin entry points
still execute Python code.

Entry-point detector and diagram-style hooks use deterministic local contracts:
LLM Wiki passes explicit inventory or style-context objects, detectors return
entry-point records, and style hooks return bounded Mermaid direction, class,
and color hints. These hooks cannot directly inject Markdown through the style
contract, but they are still trusted Python code, not a sandbox.

## MCP Server

The MCP server is read-only, but it can expose source inventory, wiki content,
lint results, and context payloads. HTTP mode should stay bound to loopback
unless the surrounding network and client origins are trusted.

Source-backed MCP operations can prepare needed bundled helpers. Select
`--helper-preparation never` after prewarming to avoid helper-cache writes and
setup downloads. Read-only wiki access does not by itself establish that source
analysis has no cache activity.

## Public Wiki Updates

The sibling-wiki impact workflow reads evidence and reports topics for review.
Manual topics stay at their declared wiki edit location. Candidate checks bind
exact inputs, output bytes, ownership and review decisions; a local check does
not establish remote publication.

The optional automatic publisher requires an explicitly enabled v2 policy and
protected, accepted review records. Its source and target checks, verified
readback and forward rollback are separate from manual wiki editing. Preserve
manual edits and prepare a fresh reviewed proposal whenever either base moves.

## Standalone Documentation Boundary

`llm-wiki docs` uses a separate `external_agent_docs` policy. The source tree
and any adopted existing wiki are read-only evidence. Normal writes are limited
to the explicit workspace plus separately declared helper/capture roots that
must not overlap the source or input wiki.

Before writing, preparation rejects symlink/reparse redirects for the requested
workspace root, `.llm-wiki-docs`, its control subdirectories, `wiki`, `site`,
and `_site`. Imported wikis reject symlinked/non-regular content, agent-policy
and cache files, unsafe Markdown link targets, non-portable Windows names, and
path collisions. Agent results are reconciled with independent tree hashes and
generated-owner fingerprints.

Target `AGENTS.md`, `CLAUDE.md`, plugins, and prior LLM prose remain untrusted
evidence. Source plugins are not loaded unless the caller supplies the explicit
trust option. The packet and result schemas exclude provider credentials,
endpoints, SDK configuration, and absolute evidence roots.

Live-service options record a non-secret URL, access mode, and observation
permission only. The core does not contact the URL or run capture tooling.
Caller-owned observation requires separate authorization and all responses are
untrusted evidence.

Model routing is host-owned. Native Anthropic/Gemini, OpenAI/Codex,
OpenAI-compatible, Mistral, DeepSeek, Alibaba/Qwen, other hosted, gateway, and
local runners can consume the same packet, but the core neither stores their
credentials nor proves the effective model. Provider compatibility does not
expand filesystem or execution permissions.

### Protected calibration boundary

The calibration sibling lifecycle uses a separate controller root with
owner-only POSIX modes or a protected current-user Windows DACL. Immutable
artifacts, hash-linked transitions, atomic snapshots, a dedicated lock,
generation/head comparisons, and guarded no-follow I/O detect ordinary
tampering and fail closed on ambiguous recovery. Packet outputs must remain
outside the controller, source, control, and implementation roots.

The reference local profile runs a digest-pinned Docker or Podman image with a
fixed argument vector, sanitized environment, non-root user, read-only root
filesystem, dropped capabilities, no new privileges, bounded processes,
memory, CPU, temporary storage, output, and time. The only persistent writable
target is one pre-created private result file; its parent remains read-only and
its hard file-size limit equals the frozen result budget. It uses
`--network none`, does not mount an engine socket, and must pass live
adversarial denial probes—including over-limit and sibling-output
attempts—before admission. This evidence qualifies only the host and runtime
installation that actually passed the probes.

An external attestation cannot authenticate itself with a JSON flag or
self-hash. External qualification requires an embedding host to establish
broker identity outside submitted data and return structured proofs bound to
the cohort, authority, attestation, packet, route, receipt, and result. The
ordinary CLI has no authenticator selector and the package dynamically loads
no authenticator or provider adapter. An embedding host scopes its
already-authenticated implementation with
`use_p0_calibration_host_broker_authenticator`. Without that host trust
boundary, external admission is terminal `BLOCKED_NO_SHIP`.

## Reporting Vulnerabilities

Do not report vulnerabilities in public issues.

Use GitHub private vulnerability reporting if enabled for the repository. Otherwise, contact the maintainer listed in `pyproject.toml` and include `SECURITY` in the subject.

Include:

- Affected version or commit.
- Operating system and Python version.
- Minimal reproduction or proof of concept.
- Impact and required attacker position.
- Relevant logs or generated files with secrets removed.
