# Plugins and Skills

Plugins are local project extensions declared with an `llm-wiki-plugin.json`
manifest. They can add extractors, prompt templates, lint rules, and managed
agent skill blocks.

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

## Component Types

- `extractor`: adds a language extractor entry point.
- `prompt_template`: adds a reusable prompt body for `generate-prompt`.
- `lint_rule`: adds checks to `llm-wiki lint`.
- `skill`: adds managed skill text to supported agent instruction files.

Installed skill blocks are refreshed by `init`, `install`, and `upgrade`, and
are removed when the plugin is removed.

## Safety Rules

Plugin manifests are validated before install. Component paths cannot escape the
plugin directory, and duplicate extractor languages are rejected.

## Related Pages

- [[Team Workflows|Team-Workflows]]
- [[Command Reference|Command-Reference]]
- [[Architecture|Architecture]]
