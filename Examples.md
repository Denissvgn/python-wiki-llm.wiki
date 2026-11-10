# Examples

The repository contains small projects you can copy, document, change, and sync.
Use Python 3.11+ with the current `agent-wiki-cli` package. The documentation commands
run locally without a model, application server, or task worker.

| Example | What it demonstrates | Additional preparation |
|---|---|---|
| [Python basics](https://github.com/Denissvgn/python-wiki-llm/tree/main/examples/python-basic) | Task entity, module and process-flow pages, preserved authored descriptions, search, and estimated context budgeting | None |
| [FastAPI contracts](https://github.com/Denissvgn/python-wiki-llm/tree/main/examples/fastapi-contracts) | Two production router mounts, with temporary test applications and test-origin registrations excluded | FastAPI requirements only if you want to run or type-check the application |
| [Go HTTP](https://github.com/Denissvgn/python-wiki-llm/tree/main/examples/go-http) | ServeMux handler registration across files, package-scoped calls, and private-method refresh | Go toolchain and an explicitly prepared helper cache |
| [Plugin hooks](https://github.com/Denissvgn/python-wiki-llm/tree/main/examples/plugin-hooks) | A naming-convention task detector and an actual green entry node in a data-flow diagram | Export, inspect, and install the bundled plugin |

Copy the chosen example's `project/` contents, including `.gitignore`, into a
new directory and run its README commands from that directory. The examples
write their documentation to `wiki/`; generated output and helper/plugin
caches are ignored. Use `init` and `bootstrap` for the first run, then `sync`
for changes or repeated runs. Use a fresh copy when starting over.

The Python example places authored prose in the entity's **Description**
section. The FastAPI example uses the API page's **Notes** section. Their source
edits demonstrate structural refresh while preserving those explanations.
The Go example does not promise a workflow page: that requires resolved direct
calls into at least three other selected project modules. Captured call order
is not a runtime execution trace.

Ordinary tutorials are repository resources. The `documentation-hooks` plugin
and its self-contained README are also bundled with the CLI:

```sh
llm-wiki plugins samples export documentation-hooks --dest vendor/documentation-hooks
llm-wiki plugins validate vendor/documentation-hooks
llm-wiki install vendor/documentation-hooks --yes
```

Run these from the project where you want to install the plugin. Inspect the
exported files before installation; hooks execute Python code. The sample's
detector recognizes `handle_task` and `task_handler` in paths ending in
`tasks.py`. Its data-flow style matches the first numbered task node, such as
`1. handle_task`, while preserving renderer semantics and reserved classes.
It does not provide Celery/RQ scheduling semantics or style sequence diagrams.

See the [examples index](https://github.com/Denissvgn/python-wiki-llm/tree/main/examples)
for the complete commands and expected output, or [[Getting Started|Getting-Started]]
for general setup.
