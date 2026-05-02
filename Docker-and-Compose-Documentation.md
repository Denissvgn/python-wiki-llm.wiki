# Docker and Compose Documentation

LLM Wiki CLI can document Dockerfiles and Docker Compose files as generated infrastructure pages.

## Where Pages Go

Infrastructure pages are written under:

```text
docs/llm_wiki/infrastructure/
```

They are also indexed by `index.md` and checked by `lint`.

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
- Stale infrastructure pages for files that no longer exist.
- Broken Markdown links from generated infrastructure pages.

Run:

```bash
llm-wiki lint --wiki-dir docs/llm_wiki --src-dir .
```
