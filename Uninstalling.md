# Uninstalling

`llm-wiki uninstall` removes LLM Wiki integration artifacts from a target project.

By default, it preserves generated wiki documentation.

## Preview First

```bash
llm-wiki uninstall --dry-run
```

The dry run reports:

- Git hooks that would be removed.
- Agent constraint blocks that would be stripped.
- Whether the wiki directory would be kept or removed.
- Runtime artifacts that would be removed.

## Remove Integration, Keep Wiki

```bash
llm-wiki uninstall
```

This removes hooks, agent constraint blocks, and local runtime artifacts where safe.

Generated wiki pages are kept.

## Remove Integration and Wiki

```bash
llm-wiki uninstall --remove-wiki
```

This also removes the configured wiki directory.

Use this only when you no longer need the generated documentation.

## Safety Guarantees

`uninstall` is designed to preserve user work:

- Wiki docs are kept unless `--remove-wiki` is passed.
- Agent schema files have only the LLM Wiki constraint block stripped.
- Schema files are deleted only if they contain no user content outside the managed block.
- Git hooks are removed only if they contain the LLM Wiki signature.
- Custom user hooks are not touched.

## Python Package Removal

The uninstall command removes project integration artifacts. It does not uninstall the CLI package itself.

Remove the Python package separately:

```bash
pip uninstall agent-wiki-cli
```
