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

The repository includes a tested M4 sample plugin at
`examples/plugins/m4-documentation-hooks`:

```bash
llm-wiki plugins validate examples/plugins/m4-documentation-hooks
llm-wiki install examples/plugins/m4-documentation-hooks --yes
```

Its manifest declares `m4-documentation-hooks/worker-tasks`
(`detectors:detect_worker_tasks`) and
`m4-documentation-hooks/brand-flowcharts` (`styles:style_flowcharts`). The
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
run concurrently in a fresh instance.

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

Bundled documentation skills include `wiki-sync`, `wiki-bootstrap`,
`user-docs-author`, `publish-docs`, `doc-review`, `onboarding-guide`, and
`usage-examples`. The `usage-examples` skill captures real command output,
screenshots, or recordings into `assets/<surface>/<page-stem>/`, validates
media links and local `srcset` candidates, treats page-local media outside
`assets/` as cleanup work even though export mirrors it, and records deferred
capture blockers instead of staging fake captures.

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
