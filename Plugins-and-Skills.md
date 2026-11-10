# Plugins and Skills

Plugins are local project extensions declared with an `llm-wiki-plugin.json`
manifest. They can add extractors, entry-point detectors, diagram styles,
prompt templates, lint rules, and managed agent skill blocks.

## Install and Manage Plugins

```bash
llm-wiki install ./vendor/my-plugin --yes
llm-wiki install ./vendor/my-plugin --dry-run
llm-wiki plugins list
llm-wiki plugins validate ./vendor/my-plugin
llm-wiki plugins remove my-plugin
```

Plugin references resolve from project-local paths or `.llm-wiki/catalog.json`.
Direct plugin paths must stay inside the project root.

The repository includes a sample plugin at
`examples/plugins/documentation-hooks` in source checkouts:

```bash
llm-wiki plugins validate examples/plugins/documentation-hooks
llm-wiki install examples/plugins/documentation-hooks --yes
```

Installed packages can export the same bundled sample before installing it:

```bash
llm-wiki plugins samples list
llm-wiki plugins samples export documentation-hooks --dest vendor/documentation-hooks
llm-wiki plugins validate vendor/documentation-hooks
llm-wiki install vendor/documentation-hooks --yes
```

Its manifest declares `documentation-hooks/worker-tasks`
(`detectors:detect_worker_tasks`) and
`documentation-hooks/brand-flowcharts` (`styles:style_flowcharts`). The
detector reads only the inventory object passed by LLM Wiki and returns task
handler entry-point records. The style hook returns only bounded Mermaid
direction, class, and color hints for generated flowcharts.

## Component Types

- `extractor`: adds a language extractor entry point.
- `entrypoint_detector`: declares an entry point for framework-specific documentation entry-point detection.
- `diagram_style`: declares an entry point for bounded generated-diagram style options.
- `prompt_template`: adds a reusable prompt body for `generate-prompt`.
- `lint_rule`: adds checks to `llm-wiki lint`.
- `skill`: adds managed skill text to supported agent instruction files.

Extractor components may set `"parallel_safe": true` to opt into `--jobs`
parallel execution. Leave it omitted or `false` unless the extractor is safe to
run concurrently in a fresh instance. Interactive and capacity-unknown runs
should still use `--jobs 1`; parallel-safe only makes a fresh plugin plan
eligible when the caller deliberately selects greater concurrency in an
isolated or capacity-reserved environment. The pre-execution `Extractor plan:`
diagnostic identifies parallel, sequential, and cache-elided plan ids.

Entry-point detector hooks are called with the plain extracted inventory and
return records shaped as `{category, file, symbol, label}`. `file` can be
`null` or a relative POSIX inventory path, `label` is optional, and plugin
provided `id` values are ignored so LLM Wiki keeps stable id assignment
centralized. Detector failures and invalid records are reported as warnings in
`extract --deep`, `bootstrap`, and `sync`; built-in detectors still run.

For `extract --deep`, `bootstrap`, and `sync`, installed entry-point detectors
are discovered from the scanned source root first. The current working
directory is used only as a legacy fallback when the scanned source root has no
installed detector components.

Diagram-style hooks receive a plain context object such as
`{"surface": "relationships"}` or `{"surface": "data_flow"}` and may return
only bounded style hints: `direction` (`TB`, `TD`, `BT`, `RL`, or `LR`),
`node_classes` mapping exact generated node labels to safe Mermaid class names,
and `category_colors` mapping safe class names to `#RGB` or `#RRGGBB` colors.
Invalid values and unknown keys are ignored, so plugins cannot inject Markdown,
labels, hrefs, or raw Mermaid lines; labels and `click` hrefs stay sanitized by
the core diagram renderers.

Generated diagram styles follow the same root rule as detector hooks: source
root components win, and cwd components are used only as a fallback when the
source root has no diagram-style components.

Detector and style hooks are deterministic local contracts over explicit inputs;
they do not perform network discovery and they do not mutate Markdown directly.
They are not a sandbox: installed plugins run trusted project-local Python code,
so install plugins only from paths you control.

Installed skill blocks are refreshed by `init`, `install`, and `upgrade`, and
are removed when the plugin is removed.

## Bundled Skills

The package also ships bundled skills that can be listed, installed, or
exported without writing a plugin:

```bash
llm-wiki skills list
llm-wiki skills install
llm-wiki skills export --dest exported-skills
```

The installed source provider ships 17 bundled skills:

- `agent-docs`: Orchestrate provider-neutral documentation in an explicit external workspace from a read-only source project or existing LLM Wiki. Use for packetized semantic and user-doc stages, isolated reconciliation, and locally verified handoff without target installation or commits.
- `attack-surface`: Map a maintained repository's attack surface from deep LLM Wiki extraction and a bounded source sink scan. Use to scope defensive security review and prioritize suspicious paths; this is reconnaissance, not a SAST replacement.
- `dep-audit`: Triage LLM Wiki dependency diagnostics for cycles, undeclared or unused dependencies, visibility mismatches, and documentation drift. Use when lint, CI, review output, or a user report needs an evidence-backed source, manifest, documentation, or deferral decision.
- `dep-vuln-triage`: Triage vulnerable dependency exposure from supported manifests, lockfiles, deep extraction, and explicitly selected advisory data. Use for bounded repository dependency-risk review; preserve unresolved versions, scopes, coverage, and advisory limits instead of claiming safety.
- `doc-hub`: Aggregate two or more validated LLM Wikis into one deterministic static-site hub. Use for source selection, hub export/check, and mechanical-index ownership; never invent cross-repository synthesis, run a site builder, or deploy.
- `doc-review`: Triage documentation review findings from JSON, diffs, review comments, lint, or sync diagnostics. Use to validate feedback, apply the smallest authorized wiki or source-doc fix, revalidate, and report every unresolved finding.
- `impact-analysis`: Trace a proposed change's blast radius through exact native concepts, bounded typed relationships, and authorized source topology. Use to identify affected code, wiki pages, and semantic sections and produce a qualified documentation-update checklist.
- `infra-review`: Review a maintained repository's deployment surface across Docker, Compose, Kubernetes, and GitHub Actions using bounded LLM Wiki observations plus current source inspection. Use for defensive container, orchestration, or CI configuration review with redacted findings.
- `native-coding`: Gather qualified source or committed wiki evidence for an explicitly chosen coding workflow, support an authorized source change, and preserve a validated handoff for resume.
- `onboarding-guide`: Write persona-scoped navigation guides for an existing LLM Wiki. Use when contributors, operators, reviewers, or users need evidence-linked "start here" tours; use wiki-bootstrap for an absent wiki and user-docs-author for a broader documentation pass.
- `publish-docs`: Build and hand off a publishable site from one validated wiki or a hub already exported by `doc-hub`. Use for builder detection, build/check, and deploy handoff; never aggregate hub sources or deploy without confirmation.
- `usage-examples`: Capture evidence-linked usage examples for existing user guides, including command output, screenshots, or recordings. Use after guide authoring; validate media and defer unavailable flows without inventing behavior, installing capture tools, or editing generated output.
- `user-docs-author`: Author evidence-backed user docs for an existing LLM Wiki through deterministic sync, semantic guide writing, and validated site export. Use for a complete human documentation pass; route focused navigation or media work to their dedicated skills.
- `wiki-bootstrap`: Bootstrap a first LLM Wiki for an existing codebase, complete a bounded semantic pass, record deferred pages, validate, and hand off safely. Use only for first-time wiki creation; route existing wikis to wiki-sync or migration.
- `wiki-reference`: Route an LLM Wiki task to one bounded managed contract. Use for substantive development, maintenance, canonical surfaces, repository handoff, qualified knowledge, context queries, governance, extraction, publishing, or resource-aware execution without loading unrelated policy.
- `wiki-semantic-enhance`: Run the resumable semantic-enrichment pass for a documentation-workspace wiki after source bootstrap or validated wiki adoption. Use for packetized P0/P1 prose work, imported-content grounding, readiness-ledger updates, and supervisor handoff without writing or committing the source or input wiki.
- `wiki-sync`: Synchronize an existing LLM Wiki after source changes, preserve semantic prose, re-anchor generated artifacts, validate strictly, and hand off safely. Use after code changes or before review; route absent wikis to wiki-bootstrap and legacy layouts to migration.

Standalone runs export hashed copies of their required skills into
`.llm-wiki-docs/skills/`. `agent-docs` is the host supervisor workflow; each
stage packet selects only its stage-specific skills. Exporting a skill does not
grant extra filesystem or model authority and never installs files into the
read-only target project.

`skills install` uses the configured project's agent directory:
`.claude/skills/` for Claude, `.llm-wiki/skills/` for other configured agents,
and the Claude default when no agent is configured. New-project `init`
provisions only the managed `wiki-reference` tree by default. Other workflows
remain explicit install/export choices. Selecting a workflow also includes
its bundled dependency skills in deterministic dependency order.

`init --no-skills` records an opt-out and retains expanded inline instructions.
Ordinary install/export preserves locally changed files unless force is
explicitly requested. `upgrade` deliberately refreshes expected managed
reference files while preserving and reporting unexpected or unsafe entries.

## Safety Rules

Plugin manifests are validated before install. Component paths cannot escape the
plugin directory, duplicate extractor languages are rejected, and extractor or
lint-rule, entry-point detector, and diagram-style entry points must resolve to
Python files inside the plugin directory. Installed entry points are checked
again before runtime import so a tampered lockfile cannot redirect a plugin
component to another installed plugin or an unrelated Python module.

## Related Pages

- [[Team Workflows|Team-Workflows]]
- [[Command Reference|Command-Reference]]
- [[Architecture|Architecture]]
