# Standalone Documentation Workspaces

Standalone documentation mode prepares an isolated, agent-driven human
documentation workspace without enrolling the source project in LLM Wiki's
managed agent workflow. The deterministic core prepares evidence, versioned
packets, and validation gates. A caller-owned agent host performs semantic
writing and returns a structured result.

The mode is additive. Existing `init`, `bootstrap`, `sync`, hooks, and
repo-local wiki workflows keep their current behavior.

## Choose a baseline

Build a new canonical workspace wiki from a read-only source tree:

```bash
llm-wiki docs prepare \
  --workspace ./project-docs \
  --baseline bootstrap-source \
  --src-dir /path/to/project \
  --allow-external-src \
  --site-name "Project" \
  --audience user,operator
```

Or adopt an existing wiki created and optionally LLM-enriched by `llm-wiki`
commands or skills:

```bash
llm-wiki docs prepare \
  --workspace ./project-docs \
  --baseline existing-wiki \
  --input-wiki-dir /path/to/project/docs/llm_wiki \
  --src-dir /path/to/project \
  --wiki-freshness require-current \
  --allow-external-src \
  --site-name "Project" \
  --audience user,operator
```

Existing-wiki adoption validates regular files and supported metadata, records
input and per-file hashes, copies the initial snapshot byte-for-byte, and
classifies prior semantic prose as `candidate_reuse`, `needs_grounding`,
`needs_enhancement`, or `incompatible`. The input wiki remains read-only.
Snapshot and resume fingerprinting share fixed fail-closed limits: 8,192
entries, 4,096 files, 64 MiB per file, 512 MiB total, and 16 path components.
Semantic inspection has tighter limits of 4 MiB per Markdown page and 16 MiB
across inspected Markdown. Usage and limits are recorded in `wiki-input.json`;
oversized inputs are never partially copied.

Freshness choices are explicit:

- `require-current` builds the current supported-source inventory and compares
  its path set and hashes with the imported manifest, so added, removed, and
  changed supported files are detected. It does not prove semantic completeness
  or the relevance of unsupported files.
- `refresh-snapshot` rebuilds only the isolated workspace copy from source and
  preserves agent-owned semantic prose for new grounding work.
- `allow-unverified` permits a source-unavailable local artifact but can never
  produce a source-verified `publish_ready` verdict.

## Run the stages

The host exchanges one packet and one result per stage:

```bash
llm-wiki docs status --workspace ./project-docs --format json
llm-wiki docs packet --workspace ./project-docs --stage wiki-enrichment --format markdown
llm-wiki docs record-result --workspace ./project-docs --result ./wiki-result.json --format json
llm-wiki docs packet --workspace ./project-docs --stage user-docs --format markdown
llm-wiki docs record-result --workspace ./project-docs --result ./user-docs-result.json --format json
llm-wiki docs packet --workspace ./project-docs --stage review --format markdown
llm-wiki docs record-result --workspace ./project-docs --result ./review-result.json --format json
llm-wiki docs export --workspace ./project-docs --format mkdocs --output-format json
llm-wiki docs verify --workspace ./project-docs --format json --no-advance
```

`agent-docs` is exported into the run for the caller's supervisor. Stage
packets select the stage-specific skills, including `wiki-semantic-enhance` for
the first semantic pass and the human-doc/review skills later. The core never
invokes a model.

Every result is reconciled against the actual wiki diff, read-only source and
input hashes, generated-owner fingerprints, known work IDs, canonical evidence
pages, and lifecycle-owned lint/CI evidence. Selected P1 work cannot be
silently deferred. Deferred items require one explicit rationale each. Every
changed imported semantic page also requires a structured `imported_page_edits`
record with its work ID, canonical path, supervisor-matched before/after hashes,
evidence pages, and rationale. A completed independent review must cite at least
one sampled canonical Markdown page; a blocked or partial review can return
without samples and remains resumable.

Compatible repeated `prepare` calls resume the same run. Changed roots,
freshness, budget, loop limit, format, link mode, or plugin trust require an
explicit `--refresh` or a new workspace. When source changed, refresh archives
the prior run and carries prior agent-owned prose into the new worklist as
`needs_grounding` continuation evidence.

Resume first binds the portable policy labels to the current runtime paths and
verifies the recorded initial integrity anchors. Replacing a baseline evidence
file cannot make a changed source or input tree compatible. Run v1 readers also
reject coercible trusted values: intake, timestamps, policy labels, source and
schema metadata, and exported skill ids/paths must keep their canonical types
and relationships.

A same-process failure during the first `prepare` rolls back only lifecycle-owned
artifacts. After abrupt process loss (`SIGKILL`, host crash, or power loss),
inspect the workspace before reuse and prefer a new workspace when ownership is
uncertain.

## P0 calibration diagnostics

Preparation writes two supervisor-owned calibration inputs under
`.llm-wiki-docs/evidence/`:

- `p0-calibration-census.json` is a priority-blind flow inventory with
  detector/language provenance, routes, bounded call/data-flow evidence,
  boundary confidence and gaps, dependency metrics, source/page hashes,
  source citations, and explicit unknowns. Preliminary exact-normalized
  families remain `unadjudicated` and are not claims of semantic equivalence.
- `p0-calibration-shadow.json` records current v1 priority/reason codes beside
  separate candidate fields. Ordinary preparation emits `evidence_only` with
  `candidate_evaluated=false`; it has no sealed labels or qualified policy to
  score.

These artifacts are included in the control-integrity snapshot but do not
change the semantic worklist. A legacy wiki without surface flow records is
marked as an incomplete flow-page fallback. A host must keep the v1 heuristic
unless a separately authorized calibration proves independent labels,
enforceable role/holdout isolation, real-agent comparison, compatibility, and
generalization gates. Missing authority or isolation is `BLOCKED_NO_SHIP`, not
permission to generate labels or candidate results in-process.

## Protected calibration admission

Protected calibration is a sibling lifecycle. It does not advance or alter
either documentation control. Start it from a new controller root outside the
source, both controls, worker outputs, packet outputs, and implementation
worktrees:

The paths below assume `/path/to/operator-calibration` is a dedicated operator
directory outside the source and implementation checkout. Its controller, two
controls, manifests, and pre-created packet directory are siblings. Substitute
equivalent absolute paths on Windows.

```bash
llm-wiki docs calibration prepare \
  --root /path/to/operator-calibration/controller \
  --control-workspace /path/to/operator-calibration/control-a \
  --control-workspace /path/to/operator-calibration/control-b \
  --execution-manifest /path/to/operator-calibration/execution-manifest.json
llm-wiki docs calibration admit \
  --root /path/to/operator-calibration/controller \
  --authority-grant /path/to/operator-calibration/authority-grant.json
llm-wiki docs calibration status \
  --root /path/to/operator-calibration/controller
```

For `local_no_egress`, the exact-field execution manifest has this shape.
Replace the schematic executable, hashes, and image identities with canonical
host-specific values; mutable image tags are rejected:

```json
{
  "schema_version": "llm-wiki-p0-calibration-execution-manifest/v1",
  "profile": "local_no_egress",
  "roles": ["intake-a", "intake-b", "intake-c", "verifier"],
  "budgets": {
    "max_concurrent_workers": 3,
    "max_attempts_per_role": 2,
    "max_total_calls": 8,
    "max_packet_bytes": 1048576,
    "max_result_bytes": 1048576
  },
  "oci": {
    "runtime": "docker",
    "executable": "/absolute/path/to/docker",
    "executable_sha256": "sha256:<64 lowercase hex characters>",
    "worker": {
      "image": "registry.example/worker@sha256:<64 lowercase hex characters>",
      "entrypoint": ["/opt/calibration-worker"]
    },
    "probe": {
      "image": "registry.example/probe@sha256:<64 lowercase hex characters>",
      "entrypoint": ["/opt/calibration-probe"]
    },
    "user": "1000:1000",
    "resources": {
      "pids_limit": 32,
      "memory_bytes": 536870912,
      "cpu_millis": 750,
      "tmpfs_bytes": 16777216
    },
    "timeout_seconds": 120,
    "termination_grace_seconds": 5,
    "max_packet_bytes": 1048576,
    "output_limits": {
      "stdout_bytes": 8192,
      "stderr_bytes": 4096,
      "result_bytes": 1048576
    }
  },
  "external_routes": []
}
```

After `prepare`, copy its exact `cohort_id`, `execution_manifest_hash`, and
`evidence_bundle_hash` into the grant. Copy `budgets` and `external_routes`
unchanged from the frozen manifest:

```json
{
  "schema_version": "llm-wiki-p0-calibration-authority-grant/v1",
  "grant_id": "operator-grant-001",
  "cohort_id": "<prepare output cohort_id>",
  "decision_scope": "p0_policy_default",
  "profile": "local_no_egress",
  "evidence_bundle_hash": "<prepare output evidence_bundle_hash>",
  "execution_manifest_hash": "<prepare output execution_manifest_hash>",
  "allowed_roles": ["intake-a", "intake-b", "intake-c", "verifier"],
  "budgets": {
    "max_concurrent_workers": 3,
    "max_attempts_per_role": 2,
    "max_total_calls": 8,
    "max_packet_bytes": 1048576,
    "max_result_bytes": 1048576
  },
  "external_routes": [],
  "issued_at": "<current UTC RFC 3339 timestamp>",
  "expires_at": "<later UTC RFC 3339 timestamp>",
  "revocation": {
    "reference": "operator-revocations/001",
    "revoked": false
  },
  "authentication": {
    "method": "host-protected-operator",
    "principal": "<operator audit identity>",
    "reference": "<approval reference>",
    "verified_by_host": true
  }
}
```

The authentication object is audit metadata, not proof supplied by JSON. The
controller independently binds the grant to the current owner-only protected
root. Missing authority, invalid bindings, or unavailable enforcement is
terminal `BLOCKED_NO_SHIP`.

Preparation requires identical source identity, worklist, complete census, and
read-only-source evidence from exactly two independently prepared controls.
The controller also freezes the portable path, kind, size, and hash inventory
for every selected documentation/wiki input. It freezes a deterministic
priority-blind evidence bundle and records immutable numbered artifacts plus
hash-linked transitions. A dedicated lock, generation/head comparisons,
guarded no-follow I/O, atomic snapshots, and fail-closed recovery protect
mutations. Unknown state, ambiguous dispatch, or unavailable enforcement
blocks the cohort without erasing evidence; source/control mutation or ledger
tampering rejects it.

The qualifying `local_no_egress` profile takes its Docker or Podman executable,
digest-pinned images, entrypoints, limits, and timeouts only from the frozen
manifest. Admission runs live probes with no network, a read-only root
filesystem, dropped capabilities, no new privileges, a non-root identity,
bounded resources, no engine socket, and isolated mounts. Only one pre-created
private result file is writable; its directory is not mounted and its hard
file-size limit equals the frozen result budget. Controller, source,
credential, other-role, holdout-sentinel, network, engine-socket, over-limit
output, and sibling-output access must all be denied. Qualification is
host-specific and cannot be inferred for another operating system or runtime
installation.

The `external_authorized` schema is credential-free but cannot authenticate
itself. An embedding host must establish broker identity outside submitted JSON
and return structured proofs bound to the attestation and every receipt. The
ordinary CLI exposes no authenticator selector, and the package ships no
provider credential, SDK, dynamic authenticator loader, or provider adapter.
Embedding Python hosts scope already-authenticated calls with
`use_p0_calibration_host_broker_authenticator`; the stock CLI remains
fail-closed outside that context.

After admission, issue `intake-a`, `intake-b`, and `intake-c` independently,
then the verifier:

```bash
llm-wiki docs calibration packet \
  --root /path/to/operator-calibration/controller \
  --role intake-a \
  --output /path/to/operator-calibration/packets/intake-a.json
llm-wiki docs calibration dispatch \
  --root /path/to/operator-calibration/controller \
  --role intake-a
llm-wiki docs calibration verify \
  --root /path/to/operator-calibration/controller \
  --no-advance
```

Packets are written only to explicit files and never printed. `dispatch` owns
the local OCI result path; `record-result` is for a separately executed,
host-authenticated broker. Every accepted or rejected verifier claim must
account for proposal claims and cite frozen source evidence. A successful run
ends at `INTAKE_FROZEN` with a task oracle and versioned field/search contracts,
but no labels, scores, weights, candidate policy, adoption decision, release
authority, or publication authority.

## Provider-neutral host routing

Packets contain no provider credential, endpoint, SDK, or provider-specific
invocation. A host may use native Anthropic or Google Gemini runners,
OpenAI/Codex or an explicit OpenAI-compatible backend, Mistral, DeepSeek,
Alibaba/Qwen, a gateway/cloud backend, or a qualified local/self-hosted model.
OpenAI API compatibility is only an endpoint protocol; it is not provider
identity.

The supported Python model-policy objects can select host-owned labels for
`generic-agent` and `handoff` modes. Routine wiki updates should default to a
qualified low-cost binding. Balanced/capability routes require a configured
signal or explicit user override. These labels do not prove current price,
capability, native transport, or which model actually ran. The host owns model
qualification, credentials, invocation, and an authoritative execution
receipt outside the provider-neutral packet.

Concrete multi-provider binding/adaptor work remains a separate proposed
backlog. Do not interpret the local selection metadata as shipped provider
integration.

## Trust and filesystem boundaries

The source and adopted input wiki are read-only evidence. The normal writable
surface is the explicit workspace:

```text
project-docs/
  .llm-wiki-docs/   run, policy, packets, results, evidence, exported skills
  wiki/              canonical workspace wiki
  site/              derived source-form export
  _site/             optional derived built site
```

The workspace, helper cache, and capture roots must not overlap source or input
wiki roots. Pre-existing symlink/reparse redirects for the workspace root,
control directory, wiki, site, or built-site directory are rejected before a
write. Source plugins are inert unless `--trust-source-plugins` is supplied.

General source/workspace baselines are bounded to 100,000 regular files,
128 MiB per file, and 2 GiB in aggregate, with limits enforced during streamed
hashing. Project-brief, intake, and result file inputs are read only through
their 1,000,000-byte limit plus one detection byte. Oversized content fails closed
without accepting a partial baseline or allocating the whole CLI input.

`--observe-live-service` records permission only. It requires an explicit
non-secret URL, access mode, and disposable capture directory, but the core
does not make an HTTP request, run a capture tool, or expose the absolute
capture root in a worker packet. Any caller-owned observation remains a
separate authorized action and its response is untrusted evidence.

## Export and limitations

`docs export` creates a derived site mirror. A builder runs only with `--build`
and explicit argv supplied after `--builder-command`; no shell is used. The
workflow never deploys remotely.

Builder stdout and stderr are spooled under the supervisor-owned evidence
directory. Final reports retain only the last 10,000 bytes per stream and
record total-byte and truncation metadata, preventing noisy builder output from
becoming unbounded supervisor memory.

An authorized build safety-checks and removes only the prior derived `_site`,
then requires the builder to recreate a safe, non-empty HTML tree. A no-op or
marker-only command cannot reuse stale output, byte-identical deterministic
rebuilds remain valid, and a failed current build cannot inherit an earlier
`publish_ready` verdict.

Publication readiness requires source-current evidence, semantic readiness,
valid evidence-linked guides, lint/CI evidence, an independent review ledger,
and a successful built-site check. A wiki-only or source-unverified run can
produce a useful local handoff with visible limitations, not a source-verified
publication claim.

See also:

- [[Command Reference|Command-Reference]]
- [[Security Model|Security-Model]]
- [[Plugins and Skills|Plugins-and-Skills]]
- [[Linting and Troubleshooting|Linting-and-Troubleshooting]]
- [[Static Site Distribution|Static-Site-Distribution]]
