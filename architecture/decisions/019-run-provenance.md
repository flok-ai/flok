# ADR-019: Run provenance — workflows version, turn caps and agent image recorded per run and step

- **Status:** Accepted — built (verified 2026-12-09, [platform-services#104](https://github.com/flok-ai/platform-services/issues/104)). Image pinning and the declared image source changed on 2026-12-29, see the [decision log](#decision-log).
- **Date:** 2026-12-09
- **Context:** Cloud tier. What platform services record about the code and image a run executed. Tracked in [platform-services#104](https://github.com/flok-ai/platform-services/issues/104).

## Context

- [Milestone III](https://github.com/flok-ai/flok/issues/58) compares eval results across recipe and image changes. A better score is only meaningful if the run records what changed.
- Before this decision, a run recorded the model per step and nothing about the recipes, templates or image ([run data](../reference/run-data.md)).
- Before this decision, the templates ran `agent-base:latest`. The tag says nothing about which image ran, and it moves with every push.
- Recipes, templates and the goose provider config reach the cluster through `make update-workflow` from [flok-ai/workflows](https://github.com/flok-ai/workflows). Nothing records which commit was applied.
- The human developer applies the workflows repository only after its changes are merged to `main`.
- [ADR-017](./017-serviceaccount-caller-authentication.md): a submitter must not be able to change what a run claims about itself. The workflow type is a literal foreman argument for that reason. Reading a Workflow label from inside the template failed on Argo v4.1.6: an expression can't index flat keys with dots and slashes.
- Platform services already read the live agent pod on every step report (`pods: get` in `agents`), for the `flok-ai.com/model` annotation.

## Decision

**Each run records the workflows version it was applied from and its turn caps. Each step records the agent image it was meant to run and the image it actually ran. Every value comes from the template, the submit parameters or Kubernetes, never from the agent pod's own report. The image is never `latest`.**

| Value | Recorded on | Example | Source |
|---|---|---|---|
| Workflow type | run | `initial-release` | Literal foreman argument, written by `make update-workflow` from the template's `metadata.name` |
| Workflows version | run | `v0.3.1-2-g1a2b3c4` | `git describe --tags --always --dirty`, written by `make update-workflow` as a literal foreman argument |
| Turn caps | run | `{"planner": 60, "coder": 150, …}` | Submit parameters (`planner_max_turns` etc.), sent by the foreman like the models |
| Agent image (declared) | step | `agent-base:0.6.0` | The `main` container's image in the pod spec, written into the template at render time ([platform-services#129](https://github.com/flok-ai/platform-services/issues/129); before that the pod annotation `flok-ai.com/agent-image`) |
| Agent image ID (observed) | step | `<acr>/agent-base@sha256:…` | Pod status `containerStatuses[main].imageID`, set by the kubelet |

### Workflows version

```mermaid
flowchart LR
  subgraph laptop["👤 Human developer's laptop"]
    git["workflows repo, main"]
    apply["make update-workflow<br/>git describe --tags --always --dirty<br/>stamped as literal foreman arguments"]
  end
  subgraph cluster["☸️ Cluster, namespace agents"]
    template["WorkflowTemplate<br/>foreman arguments:<br/>workflow-type, workflows-version"]
    workflow["Workflow"]
    foreman["foreman pod"]
  end
  runs[("platform services<br/>runs")]

  git --> apply -- "kubectl apply" --> template
  submit["make submit-workflow"] -- "argo submit --from" --> workflow
  template --> workflow --> foreman
  foreman -- "POST /api/runs" --> runs
```

- **Stamped after rendering.** Kustomize can't run commands, so `make update-workflow` renders the bundle and a `yq` script then writes the version into every foreman call. A check fails the deploy if any foreman call is unstamped. `make workflows-version` prints the version without applying anything.
- **Written at apply time.** A commit can't contain its own SHA, so the version is added to the rendered template, not committed.
- **Literal arguments, not annotations or parameters.** A parameter can be overridden with `argo submit -p`. An annotation would need the foreman to resolve `{{workflow.annotations.flok-ai.com/…}}`, the pattern that failed in ADR-017. `make` may also write the values as Workflow annotations for people reading `kubectl get workflow`; the foreman doesn't depend on them.
- **`-dirty` is kept.** Applies happen from merged `main`, so it should not appear. If it does, it flags the exception.

### Turn caps

- **Not covered by the workflows version.** Step deadlines are template literals, so the version covers them. Turn caps are submit parameters ([workflows#37](https://github.com/flok-ai/workflows/issues/37)): two runs of the same version can have different caps, and `turn_limit_reached` at a cap of 2 means something else than at 60.
- **Sent by the foreman, like `step_models`.** The foreman runs only flok's own code and passes the run's configuration on unchanged ([run data](../reference/run-data.md#trusted-steps-foreman-and-run-reporter)).

### Agent image

```mermaid
flowchart LR
  release["agent-images<br/>release v0.6.0"] -- "CI push" --> acr[("ACR<br/>agent-base:0.6.0")]
  pin["workflows repo<br/>defaults.env / values.env<br/>AGENT_BASE_IMAGE per workflow<br/>(bumped by a PR)"] --> apply["make update-workflow<br/>render"]
  apply -- "kubectl apply" --> pod["step pod<br/>image: …/agent-base:0.6.0"]
  acr -- "pull by tag" --> pod
  pod -- "spec image (declared)" --> steps[("platform services<br/>steps")]
  pod -- "status imageID (observed)" --> steps
```

- **Pinned in a commit, per workflow.** `AGENT_BASE_IMAGE` in the workflows repository's `defaults.env` sets the image for every agent container; a workflow overrides it in its own `values.env`. A new agent-images release needs a PR that bumps it, so Git shows which image each workflows version meant to run.
- **ACR tags, not release names.** The value holds the tag as it exists in ACR. ACR tags drop the release's `v`: release `v0.6.0` is `agent-base:0.6.0`.
- **The workflows version identifies the image.** The value is committed, so the workflows version points to exactly one image tag. The dependency runs one way: workflows pins agent-images, and agent-images releases without knowing about workflows.
- **Never visible to flok users.** The image an agent pod runs is a security boundary and belongs to the platform operator. Target repositories and their `.flok/` configuration ([flok#39](https://github.com/flok-ai/flok/issues/39)) can't set it.
- **Tag in the template, no digest.** Rendering writes the full image reference, registry included, into every agent container. Immutability can be configured in the container registry, so a tag can identify one image (see the [decision log](#decision-log)).
- **Declared and observed.** The pod spec says which image was meant; the pod status says which image ran. Platform services read both from the live pod at step report time. If they ever disagree, the mismatch is visible. The workflows version alone isn't enough: `-dirty` applies don't identify a committed file, and a per-step value can be queried without Git.
- **Recorded per step.** [ADR-010](./010-agent-images.md) plans one image per role, so the image is recorded on the step, next to the model. Today every agent step of a workflow runs the same image.

### Target design

As above. Policy that rejects images without a digest at admission is out of scope.

### MVP / POC scope

Built in two sub-issues of [platform-services#104](https://github.com/flok-ai/platform-services/issues/104):

- [platform-services#110](https://github.com/flok-ai/platform-services/issues/110): columns, reading the pod, the create-run fields, the run viewer. Deployed first.
- [workflows#47](https://github.com/flok-ai/workflows/issues/47): `agent-images.versions.yaml`, `make resolve-versions`, the stamps and pre-apply check in `make update-workflow`, the foreman payload with version and turn caps.

Verified on 2026-12-09 with one run capped at 2 planner turns: the run viewer showed the workflows version, all four turn caps, `agent-base:0.4.0` on the planner step, and the digest that `make update-workflow` stamped.

## Alternatives considered

| Option | Why not |
|---|---|
| Workflow parameter for the version | `argo submit -p` overrides it. |
| Workflow annotation read by the foreman | Unverified on Argo v4.1.6 and close to the label lookup that failed in ADR-017. Literal arguments work today. |
| The pod reports its image digest | Self-reported; the kubelet's value can't be misreported. |
| Platform services resolve the digest to a release in ACR | Needs a new registry credential for platform services. A digest can carry several tags or none. Pinning makes the lookup unnecessary. |
| `make` picks the highest semver tag in ACR | A new image release silently changes the next apply, and Git doesn't record which image was meant. |
| One version for every step, in a file of its own | Can't give steps different images, and a bare version string says nothing about what it is or how it is bumped. First built this way in [workflows PR #48](https://github.com/flok-ai/workflows/pull/48). |
| A Kustomize `images` entry | Likely won't match the image string in a WorkflowTemplate (a custom resource, with the registry as an Argo expression). |
| The image in each goose recipe | goose reads the recipe inside the pod; the image is set on the pod before goose starts. |
| Image name and version as separate annotations | Little gain. `name:tag` is one familiar value, and a query by version is a string match. |
| Hash of the rendered bundle | Covers uncommitted applies, which don't happen in this workflow. `-dirty` is enough. |

## Consequences

### Positive

- Every eval result can be attributed to a workflows version, its turn caps and an exact image.
- No value in the provenance is self-reported by the agent.
- `latest` disappears from the templates.

### Accepted trade-offs

| Trade-off | Notes |
|---|---|
| A new image release needs a workflows PR | One-line bump. Matches the existing habit of applying only merged changes. |
| Null for templates applied without `make update-workflow` | The template applied before this ships, or a plain `kubectl apply`. Existing runs stay null. |
| The declared image is set by the template author | Same trust as the model annotation and the node ID ([ADR-017](./017-serviceaccount-caller-authentication.md#accepted-trade-offs)). The observed image ID is the check. |

## Decision log

| Date | Decision | Reasoning |
|---|---|---|
| 2026-12-29 | **Digest pinning loosened, not removed.** Templates reference the agent image by ACR tag only. `make resolve-versions` and its digest stamp are gone ([workflows PR #73](https://github.com/flok-ai/workflows/pull/73)). | Immutability can be configured in the container registry, so a tag can identify one image. Digest pinning can come back if it is needed; the observed image ID would show a tag that changed. |
| 2026-12-29 | **Image pinned per workflow, not per step.** `AGENT_BASE_IMAGE` in `defaults.env`, overridable in a workflow's `values.env`, replaces `agent-images.versions.yaml` ([workflows PR #73](https://github.com/flok-ai/workflows/pull/73)). | Every step ran the same image, and the workflows refactor moved all per-workflow settings into one place. Per-step images return with step images ([ADR-021](./021-step-composition.md)). |
| 2026-12-29 | **Declared image read from the pod spec.** Platform services read the `main` container's image instead of the `flok-ai.com/agent-image` annotation ([platform-services#129](https://github.com/flok-ai/platform-services/issues/129)). The workflows templates still write the annotation. | Kubernetes already holds the value next to the observed image ID, so the annotation was a copy that could disagree. |
