# Multi-Language Extraction

LLM Wiki CLI uses language-specific extractors behind a shared inventory format.

## Supported Languages

| Language | Extractor | Requirements |
|---|---|---|
| Python | stdlib `ast` | Python 3.9+ |
| TypeScript/TSX | `ts-morph` through bundled Node script | Node.js and npm |
| Go | Go stdlib AST through bundled Go script | Go toolchain |
| Rust | `syn` through bundled Rust extractor | Cargo/Rust toolchain |

Docker and Compose documentation is handled separately. See [[Docker and Compose Documentation|Docker-and-Compose-Documentation]].

## Shared Inventory

Each extractor contributes file entries with compatible fields for:

- File path.
- Language.
- Module docstring or comments when available.
- Classes, interfaces, structs, or types.
- Functions and methods.
- Imports and references.

Commands such as `bootstrap`, `sync`, `lint`, `context`, and `generate-prompt` consume this shared inventory.

## Python

Python extraction is always available because it uses the standard library.

Deep extraction includes:

- Module docstrings.
- Class docstrings.
- Function signatures.
- Attributes with annotations and defaults.
- Decorators.
- Imports, including relative import levels.

## TypeScript and TSX

TypeScript extraction requires Node.js and npm. The package includes the extractor script and its package metadata. Bundled npm dependencies install on first use.

Supported file extensions include:

- `.ts`
- `.tsx`

## Go

Go extraction requires the Go toolchain on `PATH`. The bundled extractor uses Go's AST support.

Supported file extensions include:

- `.go`

## Rust

Rust extraction requires Cargo. The bundled extractor builds on first use using the packaged `Cargo.lock`.

Supported file extensions include:

- `.rs`

## Excluded Paths

Source scans skip common generated, dependency, cache, environment, and build directories such as:

- `.git`
- `.venv`
- `venv`
- `node_modules`
- `site-packages`
- `__pypackages__`
- `.nox`
- `.tox`
- `.direnv`
- `build`
- `dist`
- `target`

`.gitignore` filtering is also applied before subprocess extractors run.

## Inspecting Extraction

Use compact output:

```bash
llm-wiki extract --src-dir . --summary
```

Use deep output:

```bash
llm-wiki extract --src-dir . --deep
```

Inspect specific files:

```bash
llm-wiki extract --src-dir . --paths src/package/module.py
```

Limit to changed files:

```bash
llm-wiki extract --src-dir . --changed
```
