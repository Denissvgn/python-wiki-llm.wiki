# llm-wiki behavior reference

This snapshot comes from `llm-wiki reference behavior --format markdown`.
Run the command in your own environment to compare package requirements,
setup defaults, compatibility choices and bundled skills. For local setup,
see [[Installation and Requirements|Installation-and-Requirements]].

## Installed package

| Setting | Value |
| --- | --- |
| Distribution | ` agent-wiki-cli ` |
| Version | ` 6.4.0 ` |
| Requires Python | ` >=3.11 ` |

## Setup defaults

| Setting | Value |
| --- | --- |
| Setup policy | ` current ` |
| Wiki directory | ` docs/llm_wiki ` |
| New-project agent | ` generic ` |
| Available agents | ` aider `, ` claude `, ` copilot `, ` cursor `, ` generic `, ` opencode ` |
| Quality hints | ` true ` |
| Install reference skill | ` true ` |
| Reference skill | ` wiki-reference ` |
| Issue reporting | ` false ` |
| Prepare extractors during init | ` false ` |

### Helper preparation

| Setting | Value |
| --- | --- |
| Analysis | ` auto ` |
| Offline | ` never ` |
| Preview | ` never ` |
| Strict read only | ` never ` |

## Native storage

| Setting | Value |
| --- | --- |
| Setup and upgrade knowledge format | ` packed-v4-deflate ` |
| Setup and upgrade manifest format | ` indexed-v8 ` |
| Explicit bootstrap knowledge formats | ` packed-v3 `, ` packed-v3-deflate `, ` packed-v4 `, ` packed-v4-deflate `, ` packed-v4-fine `, ` packed-v4-fine-deflate `, ` sharded-v2 `, ` v1 ` |
| Explicit migration targets | ` indexed-v6 `, ` indexed-v8 `, ` packed-v3 `, ` packed-v3-deflate `, ` packed-v4 `, ` packed-v4-deflate `, ` sharded-v2 ` |
| Compatibility export formats | ` v1 ` |

Use `llm-wiki knowledge storage-check` to inspect an existing wiki's storage.

## Task defaults

| Setting | Value |
| --- | --- |
| Request recorded by setup and upgrade | ` llm-wiki-task-request/v2 ` |
| Compact view recorded by setup and upgrade | ` llm-wiki-task-view-request/v2 ` |
| Storage selection recorded by setup and upgrade | ` required-facets-v1 ` |
| Storage receipt recorded by setup and upgrade | ` compact-v1 ` |
| Omitted request schema | ` llm-wiki-task-request/v2 ` |
| Task kind | ` orientation ` |
| Storage options for an omitted request schema | ` {"receipt": "compact-v1", "selection": "required-facets-v1"} ` |
| CLI delivery view | ` canonical ` |
| Default compact view schema | ` llm-wiki-task-view-request/v2 ` |
| Explicit compact view schemas | ` llm-wiki-task-view-request/v1 `, ` llm-wiki-task-view-request/v2 ` |
| Explicit v1 request | ` llm-wiki-task-request/v1 ` |
| Omitted storage options in explicit v1 | Omitted |
| Explicit v2 request | ` llm-wiki-task-request/v2 ` |
| Omitted storage options in explicit v2 | Omitted |
| Empty storage options in explicit v2 | ` {"receipt": "expanded-v1", "selection": "all-collections-v1"} ` |

### Default workflow profile

| Setting | Value |
| --- | --- |
| Schema | ` llm-wiki-workflow-profile/v1 ` |
| budget_mode | ` estimated ` |
| budget_tokens | ` 32000 ` |
| counter_id | Omitted |
| knowledge_mode | ` auto ` |
| max_files | ` 64 ` |
| max_followups | ` 4 ` |
| max_graph_items | ` 100 ` |
| max_read_rounds | ` 4 ` |
| max_retries | ` 1 ` |
| max_source_bytes | ` 8388608 ` |
| max_wiki_bytes | ` 8388608 ` |
| prefer_fresh | ` true ` |
| read_scope | ` selected ` |

## Bundled skills

### ` agent-docs `

Name ` agent-docs `

Document a project from an external workspace without modifying or committing to it. Use to run the full supervised documentation pipeline over a read-only source repository or existing LLM Wiki, with packetized stages, reconciliation, and a locally verified handoff.

Files ` SKILL.md `, ` reference.md `

### ` attack-surface `

Name ` attack-surface `

Map a maintained repository's attack surface from deep LLM Wiki extraction and a bounded source sink scan. Use to scope defensive security review and prioritize suspicious paths; this is reconnaissance, not a SAST replacement.

Files ` SKILL.md `, ` reference.md `

### ` dep-audit `

Name ` dep-audit `

Triage LLM Wiki dependency diagnostics such as import cycles, undeclared or unused dependencies, visibility mismatches, and documentation drift. Use when lint, CI, or a review reports a dependency warning that needs an evidence-backed source, manifest, documentation, or deferral decision.

Files ` SKILL.md `, ` reference.md `

### ` dep-vuln-triage `

Name ` dep-vuln-triage `

Check a repository for vulnerable dependencies and rank hits by whether the code actually imports them. Use for a bounded dependency-risk review from manifests, lockfiles, and explicitly selected advisory data; unresolved versions stay unknown, never safe.

Files ` SKILL.md `, ` reference.md `

### ` doc-hub `

Name ` doc-hub `

Aggregate two or more validated LLM Wikis into one deterministic static-site hub. Use for source selection, hub export/check, and mechanical-index ownership; never invent cross-repository synthesis, run a site builder, or deploy.

Files ` SKILL.md `, ` reference.md `

### ` doc-review `

Name ` doc-review `

Triage documentation review findings from JSON, diffs, review comments, lint, or sync diagnostics. Use to validate feedback, apply the smallest authorized wiki or source-doc fix, revalidate, and report every unresolved finding.

Files ` SKILL.md `, ` reference.md `

### ` impact-analysis `

Name ` impact-analysis `

Trace a change's blast radius, finding what else is affected when a symbol, file, entrypoint, or concept changes. Use for what-breaks-if-I-change-this and which-docs-need-updating questions; reports affected code, wiki pages, and a documentation-update checklist without editing anything.

Files ` SKILL.md `, ` reference.md `

### ` infra-review `

Name ` infra-review `

Review a maintained repository's deployment surface across Docker, Compose, Kubernetes, and GitHub Actions using bounded LLM Wiki observations plus current source inspection. Use for defensive container, orchestration, or CI configuration review with redacted findings.

Files ` SKILL.md `, ` reference.md `

### ` native-coding `

Name ` native-coding `

Gather qualified source and committed-wiki evidence before and during a code change. Use when the caller has explicitly chosen the native coding workflow for an authorized edit and needs task context, bounded follow-up queries, and a validated handoff for resume.

Files ` SKILL.md `, ` profile.json `

### ` onboarding-guide `

Name ` onboarding-guide `

Write persona-scoped navigation guides for an existing LLM Wiki. Use when contributors, operators, reviewers, or users need evidence-linked "start here" tours; use wiki-bootstrap for an absent wiki and user-docs-author for a broader documentation pass.

Files ` SKILL.md `, ` reference.md `

### ` publish-docs `

Name ` publish-docs `

Build and hand off a publishable site from one validated wiki or a hub already exported by \`doc-hub\`. Use for builder detection, build/check, and deploy handoff; never aggregate hub sources or deploy without confirmation.

Files ` SKILL.md `, ` reference.md `

### ` usage-examples `

Name ` usage-examples `

Capture evidence-linked usage examples for existing user guides, including command output, screenshots, or recordings. Use after guide authoring; validate media and defer unavailable flows without inventing behavior, installing capture tools, or editing generated output.

Files ` SKILL.md `, ` reference.md `

### ` user-docs-author `

Name ` user-docs-author `

Author evidence-backed user docs for an existing LLM Wiki through deterministic sync, semantic guide writing, and validated site export. Use for a complete human documentation pass; route focused navigation or media work to their dedicated skills.

Files ` SKILL.md `, ` reference.md `

### ` wiki-bootstrap `

Name ` wiki-bootstrap `

Bootstrap the first LLM Wiki for an existing codebase. Use only for first-time wiki creation, covering generation, a bounded semantic pass on central pages, a deferred-page backlog, validation, and handoff; route existing wikis to wiki-sync or migration.

Files ` SKILL.md `, ` reference.md `

### ` wiki-reference `

Name ` wiki-reference `

Reference policy for working in a repository that has an LLM Wiki. Use before editing wiki pages, interpreting wiki or knowledge query results, choosing a context query, handing wiki changes to Git, or running extraction, governance, publishing, or heavy validation.

Files ` SKILL.md `, ` reference.md `, ` references/context-query.md `, ` references/development-workflow.md `, ` references/extractors-dependencies.md `, ` references/governance.md `, ` references/knowledge-consumption.md `, ` references/maintenance.md `, ` references/publishing.md `, ` references/repository-handoff.md `, ` references/resources-context.md `, ` references/surfaces-naming.md `

### ` wiki-semantic-enhance `

Name ` wiki-semantic-enhance `

Run the semantic-enrichment pass that fills in the prose of a generated wiki inside a documentation workspace. Use after agent-docs prepares a baseline, for resumable packetized P0/P1 work and readiness-ledger updates; never writes or commits the source or input wiki.

Files ` SKILL.md `, ` reference.md `

### ` wiki-sync `

Name ` wiki-sync `

Sync an existing LLM Wiki after code changes. Use after editing source or before review to regenerate pages, refresh affected prose, re-anchor, validate strictly, and hand off; route a missing wiki to wiki-bootstrap and legacy layouts to migration.

Files ` SKILL.md `
