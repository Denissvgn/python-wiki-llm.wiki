# Bootstrapping a Wiki

`bootstrap` generates the initial wiki for an existing codebase.

## Basic Command

```bash
llm-wiki bootstrap --src-dir . --wiki-dir docs/llm_wiki
```

By default, `bootstrap` uses full extraction and writes:

- Entity pages for classes, interfaces, structs, and similar types.
- Module pages for source files.
- Workflow pages from the call graph when detected.
- Infrastructure pages for Dockerfiles and Compose files.
- `index.md`.
- `log.md`.
- `.llm-wiki-manifest.json`.

## Before Bootstrapping

Run from the root of the target project.

Install any language toolchains used by that repository:

- Node.js and npm for TypeScript/TSX.
- Go for Go.
- Cargo/Rust for Rust.

Check what extraction sees:

```bash
llm-wiki extract --src-dir . --summary
```

## Full vs Shallow

Full mode is default:

```bash
llm-wiki bootstrap --depth full
```

Full mode includes richer structure such as docstrings, imports, attributes, methods, and relationships.

Shallow mode creates lighter name-only pages:

```bash
llm-wiki bootstrap --depth shallow
```

Use shallow mode when you need a fast initial map or want an agent to fill in prose manually.

## Overwriting Existing Pages

By default, `bootstrap` skips existing entity and module pages:

```bash
llm-wiki bootstrap --src-dir . --wiki-dir docs/llm_wiki
```

Force regeneration with:

```bash
llm-wiki bootstrap --overwrite
```

Use `--overwrite` carefully because generated content can replace hand-edited page sections.

## Skipping Workflow Pages

```bash
llm-wiki bootstrap --skip-workflows
```

This still generates entities, modules, infrastructure, index, log, and manifest.

## Generated Page Naming

The wiki uses collision-aware naming:

| Page type | Pattern | Example |
|---|---|---|
| Entity | `entities/<ClassName>.md` | `User.md` |
| Entity collision | includes module context | `pkg_a_cli_Parser.md` |
| Module | `modules/<file_stem>.md` | `cli.md` |
| Module collision | includes parent dirs | `pkg_a_cli.md` |
| Workflow | `workflows/<name>.md` | `user_auth_flow.md` |
| Infrastructure | transformed source path | `docker-compose_yml.md` |

These names are generated and validated by the CLI.

Workflow pages also use collision-aware module links. If a project has multiple `task.py` files, generated workflow links point to pages such as `models_task.md` or `schemas_task.md`, not a raw `task.md` page.

## After Bootstrapping

Always lint:

```bash
llm-wiki lint --wiki-dir docs/llm_wiki --src-dir .
```

Then commit the generated wiki only after reviewing the files.
