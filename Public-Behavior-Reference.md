# llm-wiki behavior reference

This reference is rendered from the installed provider's owning declarations
with `llm-wiki reference behavior --format markdown`. It describes the source
checkout at `16ad57ad784e13636829acee3d1ebf5e749762d6`. The published v4.0.1
package predates this reference command and the sibling-wiki workflow.
See [[Installation and Requirements|Installation-and-Requirements]] for the
source-checkout installation route. Setup defaults, explicit compatibility
choices and observed existing-wiki formats are separate facts.

## Installed package

| Setting | Value |
| --- | --- |
| Distribution | ` agent-wiki-cli ` |
| Version | ` 4.0.1 ` |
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
| Explicit bootstrap knowledge formats | ` packed-v3 `, ` packed-v3-deflate `, ` packed-v4 `, ` packed-v4-deflate `, ` sharded-v2 `, ` v1 ` |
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

Orchestrate provider-neutral documentation in an explicit external workspace from a read-only source project or existing LLM Wiki. Use for packetized semantic and user-doc stages, isolated reconciliation, and locally verified handoff without target installation or commits.

Files ` SKILL.md `, ` reference.md `

### ` attack-surface `

Name ` attack-surface `

Map a maintained repository's attack surface from deep LLM Wiki extraction and a bounded source sink scan. Use to scope defensive security review and prioritize suspicious paths; this is reconnaissance, not a SAST replacement.

Files ` SKILL.md `, ` reference.md `

### ` dep-audit `

Name ` dep-audit `

Triage LLM Wiki dependency diagnostics for cycles, undeclared or unused dependencies, visibility mismatches, and documentation drift. Use when lint, CI, review output, or a user report needs an evidence-backed source, manifest, documentation, or deferral decision.

Files ` SKILL.md `, ` reference.md `

### ` dep-vuln-triage `

Name ` dep-vuln-triage `

Triage vulnerable dependency exposure from supported manifests, lockfiles, deep extraction, and explicitly selected advisory data. Use for bounded repository dependency-risk review; preserve unresolved versions, scopes, coverage, and advisory limits instead of claiming safety.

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

Trace a proposed change's blast radius through exact native concepts, bounded typed relationships, and authorized source topology. Use to identify affected code, wiki pages, and semantic sections and produce a qualified documentation-update checklist.

Files ` SKILL.md `, ` reference.md `

### ` infra-review `

Name ` infra-review `

Review a maintained repository's deployment surface across Docker, Compose, Kubernetes, and GitHub Actions using bounded LLM Wiki observations plus current source inspection. Use for defensive container, orchestration, or CI configuration review with redacted findings.

Files ` SKILL.md `, ` reference.md `

### ` native-coding `

Name ` native-coding `

Gather qualified source or committed wiki evidence for an explicitly chosen coding workflow, support an authorized source change, and preserve a validated handoff for resume.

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

Bootstrap a first LLM Wiki for an existing codebase, complete a bounded semantic pass, record deferred pages, validate, and hand off safely. Use only for first-time wiki creation; route existing wikis to wiki-sync or migration.

Files ` SKILL.md `, ` reference.md `

### ` wiki-reference `

Name ` wiki-reference `

Route an LLM Wiki task to one bounded managed contract. Use for substantive development, maintenance, canonical surfaces, repository handoff, qualified knowledge, context queries, governance, extraction, publishing, or resource-aware execution without loading unrelated policy.

Files ` SKILL.md `, ` reference.md `, ` references/context-query.md `, ` references/development-workflow.md `, ` references/extractors-dependencies.md `, ` references/governance.md `, ` references/knowledge-consumption.md `, ` references/maintenance.md `, ` references/publishing.md `, ` references/repository-handoff.md `, ` references/resources-context.md `, ` references/surfaces-naming.md `

### ` wiki-semantic-enhance `

Name ` wiki-semantic-enhance `

Run the resumable semantic-enrichment pass for a documentation-workspace wiki after source bootstrap or validated wiki adoption. Use for packetized P0/P1 prose work, imported-content grounding, readiness-ledger updates, and supervisor handoff without writing or committing the source or input wiki.

Files ` SKILL.md `, ` reference.md `

### ` wiki-sync `

Name ` wiki-sync `

Synchronize an existing LLM Wiki after source changes, preserve semantic prose, re-anchor generated artifacts, validate strictly, and hand off safely. Use after code changes or before review; route absent wikis to wiki-bootstrap and legacy layouts to migration.

Files ` SKILL.md `, ` reference.md `
