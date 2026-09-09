# Team Workflows

Team workflows use `.llm-wiki/team.json` to share policy across a repository.
The policy can define the canonical wiki directory, prompt-template defaults,
required plugin lint rules, required skills, and generated-wiki conventions.

## Initialize Policy

```bash
llm-wiki team init --wiki-dir docs/llm_wiki
```

Commit `.llm-wiki/team.json` when the policy should apply to everyone.

## Check Policy

```bash
llm-wiki team check --src-dir . --wiki-dir docs/llm_wiki
llm-wiki team check --src-dir /path/to/repo --allow-external-src --wiki-dir docs/llm_wiki
llm-wiki lint --wiki-dir docs/llm_wiki --src-dir .
llm-wiki ci-check --src-dir . --wiki-dir docs/llm_wiki
```

Use `--allow-external-src` only for trusted source roots outside the current
project. The flag changes the source-read boundary for `team check`; wiki write
paths and conflict-resolution writes remain constrained by the normal wiki-dir
rules.

`lint` and `ci-check` include team issues when a team config is present.

When `team check` omits `--wiki-dir`, it uses `team.json.wiki_dir`. An
explicit path must resolve to that same directory. Lint and CI keep their
usual wiki defaults and reject policy mismatches before extraction; pass the
configured directory explicitly when it differs from the default.

Required files and directories use canonical wiki-relative paths with forward
slashes. Absolute paths, parent traversal, and symlinks escaping the wiki
cannot satisfy policy. A missing `log.md` produces one obligation even when
both `required_files` and `require_log` request it.

Naming checks use deep inventory and the generator's collision-aware names.
Supported infrastructure YAML and validated source-removal history are
accepted alongside live generated pages. Rogue pages and obsolete moved or
deselected names still fail. Team check supports `--jobs`, `--helper-cache-dir`,
`--include-tests`, and `--no-plugins` for source extraction.

## Resolve Generated-Wiki Conflicts

Preview first:

```bash
llm-wiki team resolve-conflicts --wiki-dir docs/llm_wiki
```

Apply conservative generated-page resolutions:

```bash
llm-wiki team resolve-conflicts --write --wiki-dir docs/llm_wiki
```

The resolver can regenerate safe entity, module, index, manifest, and log
content. It leaves manual workflow conflicts unresolved for human review.

## Related Pages

- [[Plugins and Skills|Plugins-and-Skills]]
- [[CI Checks and Metrics|CI-Checks-and-Metrics]]
- [[Command Reference|Command-Reference]]
