# Multi-Language Extraction

LLM Wiki CLI uses language-specific extractors behind a shared inventory format.

## Supported Languages

| Language | Extractor | Requirements |
|---|---|---|
| Python | stdlib `ast` | Python 3.11+ |
| TypeScript/JavaScript/TSX/JSX | `ts-morph` through bundled Node script | Prepared helper dependencies |
| Go | Go stdlib AST through bundled Go helper | Prepared helper binary |
| Rust | `syn` through bundled Rust helper | Prepared helper binary |
| Haskell | Bundled GHC parser helper for syntax-only inventory | Prepared helper binary |

Infrastructure documentation for Docker, Compose, GitHub Actions, Kubernetes,
and targeted runtime/config YAML is handled separately. See [[Infrastructure Documentation|Docker-and-Compose-Documentation]].

## Shared Inventory

Each extractor contributes file entries with compatible fields for:

- File path.
- Language.
- Module docstring or comments when available.
- Classes, interfaces, structs, or types.
- Functions and methods.
- Imports and references.

Commands such as `bootstrap`, `sync`, `lint`, `context`, and `generate-prompt`
consume this shared inventory. Modern inventory generation builds one filtered
source snapshot and reuses it for built-in language extraction, Docker/Compose
discovery, targeted infrastructure YAML discovery, package stamping, and cache
decisions. Deep extract, bootstrap, and sync also reuse resolved call edges and
data-flow analysis indexes across generated user flows within a run.

`.gitignore` filtering is applied before extractors run. Unescaped trailing
ASCII spaces in ignore entries are ignored, while `\ ` preserves a literal
final space. A root, unanchored `lib/` rule is treated as a generic build-output
pattern for TypeScript projects, so `.ts`, `.tsx`, `.js`, and `.jsx` files under
`src/lib/` remain first-party source. Top-level `lib/`, dependency/build
directories, and explicit nested `.gitignore` rules still stay excluded.
Checked-in hashed or minified JavaScript static bundles under asset output
directories such as `static/assets`, `public/assets`, `static/js`, and
`public/js` are excluded from default source snapshots and reported as advisory
generated JavaScript bundle entries.

## Unsupported Source Visibility

The shared source snapshot also records known source extensions that do not
have an active extractor. Those files appear under `unsupported_sources` in
extract/bootstrap JSON and as non-blocking diagnostics in lint and CI.
Generated JavaScript static bundles use the same advisory channel with the
`generated_javascript_bundle` key so source-adapter callers can see what was
omitted without polluting module or entity navigation.

Haskell `.hs` and `.lhs` files are registered as built-in source files, so they
no longer appear under `unsupported_sources`. Its bundled helper emits
syntax-only inventory. Ordinary analysis can prepare it automatically when GHC
is available; offline or strict read-only work requires a prewarmed helper.
Haskell internal dependency edges resolve through
declared module names from inventory entries, which keeps nested package roots
linked correctly.

## Python

Python extraction is always available because it uses the standard library.

Deep extraction includes:

- Module docstrings.
- Class docstrings.
- Function signatures.
- Declaration-order parameter kinds, including positional-only, variadic,
  keyword-only, and variadic-keyword parameters.
- Attributes with annotations and defaults.
- TypedDict key presence from declared totality and resolvable
  `Required`/`NotRequired` overrides. `total=False` applies to locally declared
  keys; inherited keys retain their original presence rules. Entity pages show
  a separate Presence column, independently of nullability and defaults. Deep
  inventory marks known TypedDicts with `model_kind: "typeddict"` and retains
  explicit totality expressions in `class_keywords.total`. Unknown totality
  remains unknown unless the key has an explicit presence override.
- Normalized Pydantic v1/v2 fields with independent required/nullability state,
  aliases, factories, constraints, descriptions/examples, `Annotated`
  metadata, validators/config, enums, literals, and type aliases.
- Decorators.
- Imports, including relative import levels.
- Optional function/method `data_effects` records with bounded inputs, selected
  global/attribute reads, writes, returns, and boundary effects such as
  filesystem, environment, process, network, output, and logging calls.
- Optional function/method `calls` records with compact `args` and `kwargs`
  expression summaries for Python call sites.

Python call targets follow lexical binding evidence. Builtins remain file-less
calls; local/imported aliases are resolved when justified. Parameters, uncertain
assignments, and closures cannot borrow unrelated same-named definitions.
Optional callable `call_bindings` entries parallel `calls`; per-file
`python_bindings` and `main_block_call_bindings` retain module and guarded-entry
binding evidence without executing source.

Python import candidates are scoped to selected source and packaging roots,
including conventional `src` layouts. `python_import_scope` records known
project/search roots. Setuptools literal `package-dir` or `find.where`, and
Poetry package `from`, support custom source layouts. Nested basenames are not
global aliases; ambiguous candidates do not become unconditional import edges.
Explicit relative imports, shared declared packages, and legitimate local
stdlib shadowing remain supported. Runtime import hooks and `sys.path` changes
are not executed.

### FastAPI and OpenAPI contracts

Deep extraction records syntax-only FastAPI applications, routers,
`include_router` edges, and route decorators under each Python file's
`frameworks.fastapi`. The top-level `api_contracts` block composes nested
prefixes, emits every method/path operation, normalizes Path/Query/Body/Form/
File/Header/Cookie wire fields and declared responses, excludes test-source and
`include_in_schema=False` production operations, and reports dynamic values as
unknowns or diagnostics. FastAPI, Pydantic, and target modules are never
imported.

Add `--openapi-file PATH` to `extract --deep`, bootstrap, or sync to use a
source-contained OpenAPI 3.0/3.1 JSON/YAML export authoritatively. Local
component references are resolved; external references are diagnosed and never
fetched. Static handlers are linked by exact method/path and then unique
explicit `operation_id`, with mismatches retained as diagnostics.

## Prepared Helper Extractors

TypeScript/JavaScript, Go, Rust, and Haskell extraction use bundled helper
assets. Ordinary source analysis prepares a missing or stale helper when the
selected files need it. Install the language toolchain first. Prewarm helpers
explicitly for offline or strictly read-only work:

```bash
llm-wiki prepare-extractors --src-dir .
llm-wiki prepare-extractors --cache-dir .cache/llm-wiki-helpers
```

When `--language` is omitted, the command prepares only languages present in
the current source tree. Repeat `--language typescript`, `--language go`, or
`--language rust`, or `--language haskell` to force a specific helper.

Helper cache location is resolved in this order:

1. `--cache-dir`.
2. `LLM_WIKI_CACHE_DIR`.
3. The nearest Git directory, under `.git/llm-wiki-extractors/`.

This is the explicit preparation command's search order. Ordinary automatic
setup uses a shared managed user cache and can reuse valid project helpers.
Keep an explicit `LLM_WIKI_CACHE_DIR` consistent across preparation and reads,
or pass the prepared path to source commands with `--helper-cache-dir`.

`--helper-preparation auto` may download locked dependencies or compile the
bundled helper in its managed cache. It does not install language toolchains
or project dependencies. `--helper-preparation never` reuses validated helpers
without setup. Explicit `--read-only`, previews and dry runs never prepare
helpers. Snapshot-only reads do not trigger preparation, and setup failures do
not become empty successful inventories.

When inventory cache and helper cache should live separately, prepare helpers
in one directory and pass that directory to consuming commands:

```bash
llm-wiki prepare-extractors --cache-dir .cache/llm-wiki-helpers
llm-wiki sync --cache-dir .cache/llm-wiki-inventory --helper-cache-dir .cache/llm-wiki-helpers
```

## TypeScript, JavaScript, TSX, and JSX

TypeScript/JavaScript preparation requires Node.js and npm. The package
includes the extractor script and package metadata. Helper preparation copies
those bundled inputs into the managed helper-cache build directory and installs
the locked dependencies there, preserving the installed package's files.

Deep TypeScript/JavaScript extraction includes module pages for first-party
entrypoint, service-client, barrel-export, declaration, and setup files even
when they do not define classes or exported functions. These module-only entries
can include imports, exports, top-level constants, and module-call signals.
Otherwise-undocumented empty or comment-only TypeScript/JavaScript files can be
skipped with an explicit diagnostic. A previously documented source can instead
receive a narrow valid-empty-module qualification, retaining its module page
and source commitment while removed members remain history. Missing parser
coverage or parse failures do not establish an empty module, and this route
does not add every otherwise-undocumented empty file to the wiki.

Supported file extensions include:

- `.ts`
- `.tsx`
- `.d.ts`
- `.js`
- `.jsx`

JavaScript entries use `language: "javascript"` in inventory output while
sharing the TypeScript helper and dependency reconciliation path. Native
knowledge records the selected producing extractor separately from the source
language label, including TypeScript-family plugins that emit JavaScript.
Known JavaScript producer configuration therefore participates in freshness
comparison just like TypeScript configuration.
Plain `.js` files include named top-level function declarations in their
`functions` list even when those declarations are local CommonJS helpers. Those
functions render on module pages only; entity pages remain scoped to
class/type/declaration-style records. Raw Node `http.createServer` and
`https.createServer` calls create HTTP entry points for deep extraction,
flow pages, and data-flow summaries. Named handler arguments resolve to the
handler symbol when available; inline callbacks use a stable module-level
fallback. Lint and CI keep `javascript_flow_unsupported` only for uncovered
`createServer` patterns outside the supported raw Node `http`/`https` shape.

## Go

Go preparation requires a runnable Go toolchain. By default, the CLI resolves
`go` from `PATH`. Set `LLM_WIKI_GO=/path/to/go` to select a specific binary
when the default executable is a wrapper, a broken installation, or the wrong
version. If Go is found but cannot run, the error names the executable path and
the underlying stderr so the installation can be fixed.

The prepared helper is compiled into the helper cache and reused by extraction
commands. The build uses a helper-cache-local `GOCACHE` when the environment
does not already define one.

Go `_test.go` files are excluded by default so generated docs focus on
production source. Pass `--include-tests go` to `extract`, `bootstrap`, `sync`,
`lint`, or `ci-check` when behavior-spec or integration-test files should be
part of the inventory and generated module pages.

Deep extraction promotes common Go `net/http` server surfaces to HTTP entry
points when source inventory is available. Supported hints include
`http.HandleFunc`, `http.Server`, and `ListenAndServe`.

Dependency maps for Go projects use the nearest `go.mod` module path to resolve
same-module imports, including nested module roots in monorepos. For example,
a file under `libs/client/example/` that imports the module path declared by
`libs/client/go.mod` links to source files in that nested module instead of
reporting the import as an undeclared external package. Standard library and
external imports are not matched through local file stems, so a stdlib import
such as `context` will not create a false edge to a local `context.go` file.

Supported file extensions include:

- `.go`

## Rust

Rust preparation requires Cargo/Rust. `prepare-extractors` builds the bundled
Rust helper into the helper cache using the packaged `Cargo.lock`.

Supported file extensions include:

- `.rs`

## Haskell

Haskell preparation requires a runnable GHC. By default, the CLI resolves `ghc`
from `PATH`. Set `LLM_WIKI_GHC=/path/to/ghc` to select a specific binary when
the default executable is a wrapper, a broken installation, or the wrong
version. GHC 9.6.x is the supported Haskell helper toolchain for this release.
Newer GHC 9.x releases are best-effort, and helper preparation fails clearly
for malformed or older GHC version output.

`prepare-extractors --language haskell` builds the packaged syntax-only helper
into the helper cache. The helper emits syntax-only Haskell inventory without
typechecking the target project and does not start Haskell Language Server.
Haskell dependency reconciliation parses Cabal `build-depends` statically,
scopes nested Cabal packages by nearest manifest directory, treats Stack
`extra-deps` and Nix hints as optional, and ignores unknown imports rather than
guessing package names. Normal extraction invokes the prepared helper and
reports a clear Haskell preparation message when the helper is missing.
Generated Haskell module pages display declared module names,
import qualification and aliases, top-level signatures and values, and
type-oriented declarations such as data, newtype, type alias, type class,
and instance entries.

Deep extraction promotes common Haskell Servant/Warp surfaces to HTTP entry
points when source inventory is available. Supported hints include
`Application`, `serve`, and `run` patterns.

Supported file extensions include:

- `.hs`
- `.lhs`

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
Generated hashed or minified JavaScript bundles under static asset output
directories are skipped by default. Use an exact `--paths` entry when a bundle
file should be documented intentionally.

## Inventory Cache and Parallelism

`lint`, `sync`, and `ci-check` use a persistent deep-inventory cache by
default when a Git directory is available. Warm cache hits reuse unchanged
built-in extractor results and skip helper startup for those files. New or
changed files are still hashed and extracted, so cache use does not reduce lint
or sync quality.

Choose concurrency by environment:

| Environment | Job setting | Orchestration |
|---|---|---|
| Interactive IDE or unknown capacity | `--jobs 1` | The supervisor runs one heavy gate at a time. |
| Isolated terminal | `auto` only when no other repository-wide gate is running | Keep tests, builds, context, sync, lint, and CI serialized. |
| Controlled CI | `auto` only with explicitly reserved capacity | Do not add nested test/build/extractor fan-out in the same pool. |

For example, the opt-in form below is for an isolated terminal, not an
interactive IDE session:

```bash
llm-wiki lint --strict --src-dir . --wiki-dir docs/llm_wiki --jobs auto
```

Before extraction, `lint`, `sync`, and `ci-check` emit one flushed stderr line:

```text
Extractor plan: requested=auto resolved=20 eligible_parallel=2 effective_workers=2 parallel=python,typescript sequential=- cache_elided=-
```

`requested` preserves the CLI value; `resolved` is the positive integer limit
after resolving `auto`; `eligible_parallel` counts fresh parallel-safe plans;
and `effective_workers` is the maximum simultaneous extraction work (`0` when
there is no work and `1` for sequential-only work). The deterministic plan-id
lists separate parallel-safe, sequential, and warm-cache-elided work. Planning
happens after absent languages and warm-cache hits have been removed. Built-in
language plans and plugin extractors declaring `"parallel_safe": true` may join
the parallel set; other plugins remain sequential.

`llm-wiki context` uses a fixed sequential plan and prints the same kind of
stderr diagnostic. Its token budget and focus bound emitted output only after a
full deep inventory, so context remains a heavy gate and must be serialized with
other repository-wide work.

## Inspecting Extraction

Use compact output:

```bash
llm-wiki extract --src-dir . --summary
```

Use deep output:

```bash
llm-wiki extract --src-dir . --deep
llm-wiki extract --src-dir . --deep --openapi-file openapi.yaml
```

Deep output adds detected entry points, per-flow static data-flow summaries, and
cross-module dependency data to the top-level payload: `entrypoints`,
`data_flows`, `dependencies.edges`, `dependencies.cycles`, per-language
`dependencies.external`, optional per-language `versions` metadata, and
`dependencies.load_order`. Version metadata is best-effort from supported
lockfiles or exact pins and is omitted when unavailable or malformed. Haskell
appears under `dependencies.external.haskell` when static reconciliation
recognizes external imports, but Haskell lockfile pinning is out of scope for
this metadata. With partial extract flags, those blocks describe the emitted
inventory rather than hidden files.
The data-flow fields are optional additions under `llm-wiki-extract/v1`; the
schema version changes only for incompatible changes to existing field shapes.
Python `frameworks.fastapi`, entry-point `routes`, and top-level
`api_contracts` are also optional additive fields under that same v1 contract.

Inspect specific files:

```bash
llm-wiki extract --src-dir . --paths src/package/module.py
```

Limit to changed files:

```bash
llm-wiki extract --src-dir . --changed
```
