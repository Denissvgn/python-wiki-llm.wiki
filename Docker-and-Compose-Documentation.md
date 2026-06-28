# Infrastructure Documentation

LLM Wiki CLI can document Dockerfiles, Docker Compose files, GitHub Actions
workflows, and Kubernetes manifests as generated infrastructure pages.

## Where Pages Go

Infrastructure pages are written under:

```text
docs/llm_wiki/infrastructure/
```

They are also indexed by `index.md` and checked by `lint`.

Generic YAML files outside `.github/workflows/` and `k8s/` are not documented
unless they are detected as Compose files.

## Dockerfile Discovery

The CLI discovers conventional Dockerfile names, including:

- `Dockerfile`
- `Dockerfile.*`
- `*.dockerfile`

It searches subdirectories and avoids matching Markdown documentation files as Dockerfiles.

## Dockerfile Fields

The line-based Dockerfile parser extracts:

- `FROM` stages.
- `EXPOSE` ports.
- `ENV` values.
- `VOLUME` declarations.
- `COPY` and `ADD` sources.
- `WORKDIR`.
- `ARG`.
- `LABEL`.
- `ENTRYPOINT`.
- `CMD`.
- `HEALTHCHECK`.

Where possible, copied source paths are cross-referenced to generated module pages.

## Compose Discovery

The CLI discovers conventional names such as:

- `docker-compose.yml`
- `docker-compose.yaml`
- `docker-compose.*.yml`
- `compose.yml`
- `compose.yaml`
- `compose.*.yaml`

It also uses a content-based heuristic for non-standard Compose filenames.

## Compose Fields

The lightweight parser extracts useful service structure without requiring a YAML dependency:

- Services.
- Ports.
- Volumes.
- Environment.
- `depends_on`.
- Commands.
- Networks.
- Named volumes.
- Nested sections such as deploy and healthcheck where supported.

## GitHub Actions Discovery

The CLI documents workflow files under `.github/workflows/` with `.yml` or
`.yaml` suffixes.

GitHub Actions pages summarize:

- Workflow name.
- Triggers.
- Jobs.
- Runners.
- Job dependencies.
- Step names, `uses`, and `run` commands where available.

These pages stay under `infrastructure/`; application workflow pages remain
under `workflows/`.

## Kubernetes Discovery

The CLI documents manifests under `k8s/` with `.yml` or `.yaml` suffixes.

Kubernetes pages summarize:

- API version, kind, name, namespace, and replicas.
- Workload containers, images, container ports, and resource requests/limits.
- Service type, ports, target ports, protocol, and selectors.

When a targeted YAML file uses a shape outside the lightweight parser, the
generated page includes an advisory instead of silently omitting the file.

## Commands That Include Infrastructure

Infrastructure inventory is used by:

```bash
llm-wiki bootstrap --src-dir . --wiki-dir docs/llm_wiki
llm-wiki lint --wiki-dir docs/llm_wiki --src-dir .
llm-wiki extract --src-dir .
llm-wiki generate-prompt
```

## Linting Behavior

`lint` reports:

- Docker or Compose files in source that do not have infrastructure pages.
- GitHub Actions or Kubernetes files in source that do not have infrastructure pages.
- Stale infrastructure pages for files that no longer exist.
- Broken Markdown links from generated infrastructure pages.

Run:

```bash
llm-wiki lint --wiki-dir docs/llm_wiki --src-dir .
```
