# ADR-019: Run provenance — workflows version, turn caps and agent image recorded per run and step

- **Status:** Accepted — built (verified 2026-12-09, [platform-services#104](https://github.com/flok-ai/platform-services/issues/104)). Agent steps run their own step images since 2026-12-30, and image pinning and the declared image source have changed, see the [decision log](#decision-log).
- **Date:** 2026-12-09
- **Context:** Cloud tier. What platform services record about the code and image a run executed. Tracked in [platform-services#104](https://github.com/flok-ai/platform-services/issues/104).

## Context

- [Milestone III](https://github.com/flok-ai/flok/issues/58) compares eval results across recipe and image changes. A better score is only meaningful if the run records what changed.
- Before this decision, a run recorded the model per step and nothing about the recipes, templates or image ([run data](../reference/run-data.md)).
- Before this decision, the templates ran `agent-base:latest`. The tag says nothing about which image ran, and it moves with every push.
- At the time of the decision, recipes, templates and the goose provider config reached the cluster by applying [flok-ai/workflows](https://github.com/flok-ai/workflows). Nothing recorded which commit was applied.
- The human developer deploys production from merged `main`, and can deploy a branch next to it as a preview.
- [ADR-017](./017-serviceaccount-caller-authentication.md): a submitter must not be able to change what a run claims about itself. The workflow type is a literal foreman argument for that reason. Reading a Workflow label from inside the template failed on Argo v4.1.6: an expression can't index flat keys with dots and slashes.
- Platform services already read the live agent pod on every step report (`pods: get` in `agents`), for the `flok-ai.com/model` annotation.

## Decision

**Each run records the workflows version it was applied from and its turn caps. Each step records the agent image it was meant to run and the image it actually ran. Every value comes from the template, the submit parameters or Kubernetes, never from the agent pod's own report. The image is never `latest`.**

| Value | Recorded on | Example | Source |
|---|---|---|---|
| Workflow type | run | `factory-v1`, or `factory-v1-<sha>` for a preview | Literal foreman argument, set at render time from the template's `metadata.name` |
| Workflows version | run | `v0.3.0-28-g5e81c1e` | `git describe --tags --always --dirty`, set at render time as a literal foreman argument |
| Turn caps | run | `{"planner": 60, "coder": 150, …}` | Submit parameters (`planner_max_turns` etc.), sent by the foreman like the models |
| Agent image (declared) | step | `<acr>/workflows/reviewer:v0.3.0-28-g5e81c1e` | The `main` container's image in the pod spec, written into the step template at render time ([platform-services#129](https://github.com/flok-ai/platform-services/issues/129)) |
| Agent image ID (observed) | step | `<acr>/workflows/reviewer@sha256:…` | Pod status `containerStatuses[main].imageID`, set by the kubelet |

### Workflows version

```mermaid
flowchart LR
  subgraph laptop["👤 Human developer's laptop"]
    git["workflows repo"]
    images["make push-factory-images<br/>one image per step,<br/>tagged with the workflows version"]
    deploy["make deploy-factory-v1<br/>render, stamp, check"]
  end
  acr[("ACR")]
  subgraph cluster["☸️ Cluster, namespace agents"]
    template["WorkflowTemplates<br/>step image tags<br/>foreman arguments"]
    workflow["Workflow"]
    foreman["foreman pod"]
  end
  runs[("platform services<br/>runs")]

  git --> images --> acr
  git --> deploy -- "kubectl apply" --> template
  submit["make submit-workflow"] -- "argo submit --from" --> workflow
  template --> workflow --> foreman
  foreman -- "POST /api/runs" --> runs
```

- **One version for the run and its images.** The workflows version is the tag of every step image and the foreman's `workflows-version` argument. `make workflows-version` prints it.
- **Stamped at render time.** A commit can't contain its own SHA, so the version is added to the rendered templates, not committed. factory-v1 does this in a generated Kustomize overlay; the frozen `poc` uses a `yq` script. A check fails the render if a foreman call or step image lacks the version.
- **Literal arguments, not annotations or parameters.** A parameter can be overridden with `argo submit -p`. An annotation would need the foreman to resolve `{{workflow.annotations.flok-ai.com/…}}`, the pattern that failed in ADR-017.
- **Only committed code is deployed.** The deploy and push targets refuse a dirty checkout, and production also requires `main` at the remote tip. A preview deploys a branch commit, with the commit in its template names and workflow type.

### Turn caps

- **Not covered by the workflows version.** Step deadlines are template literals, so the version covers them. Turn caps are submit parameters ([workflows#37](https://github.com/flok-ai/workflows/issues/37)): two runs of the same version can have different caps, and `turn_limit_reached` at a cap of 2 means something else than at 60.
- **Sent by the foreman, like `step_models`.** The foreman runs only flok's own code and passes the run's configuration on unchanged ([run data](../reference/run-data.md#trusted-steps-foreman-and-run-reporter)).

### Agent image

```mermaid
flowchart LR
  release["agent-images<br/>release v0.6.0"] -- "CI push" --> base[("ACR<br/>agent-base:0.6.0")]
  pin["workflows repo<br/>docker-bake.hcl: agent-base tag<br/>steps/&lt;step&gt;/: recipe, scripts, contract"] --> build["make push-factory-images"]
  base --> build
  build --> step[("ACR<br/>workflows/&lt;step&gt;:&lt;version&gt;")]
  step -- "pull by tag" --> pod["step pod"]
  pod -- "spec image (declared)" --> steps[("platform services<br/>steps")]
  pod -- "status imageID (observed)" --> steps
```

- **One image per step.** Each agent step has its own image, built `FROM agent-base` with its recipe, scripts and contract ([ADR-021](./021-step-composition.md)).
- **The toolchain is pinned in a commit.** `docker-bake.hcl` in the workflows repository sets the agent-base tag for all step images. A new agent-images release needs a PR that bumps it.
- **ACR tags, not release names.** ACR tags drop the release's `v`: release `v0.6.0` is `agent-base:0.6.0`.
- **The workflows version identifies the image.** The step image tag is the workflows version. The declared image no longer names agent-base; that comes from `docker-bake.hcl` at that commit.
- **Never visible to flok users.** The image an agent pod runs is a security boundary and belongs to the platform operator. Target repositories and their `.flok/` configuration ([flok#39](https://github.com/flok-ai/flok/issues/39)) can't set it.
- **Tag in the template, no digest.** A tag identifies one build only if the registry keeps it immutable (see the [decision log](#decision-log)).
- **Declared and observed.** The pod spec says which image was meant; the pod status says which image ran. Platform services read both from the live pod. If a tag was moved, the observed image ID shows it.
- **Recorded per step,** next to the model.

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
| A new agent-base release needs a workflows PR and new step images | One-line bump, then one build and push. |
| Null or placeholder for templates applied without the make targets | A plain `kubectl apply` of the unrendered files. Existing runs stay null. |
| The declared image is set by the template author | Same trust as the model annotation and the node ID ([ADR-017](./017-serviceaccount-caller-authentication.md#accepted-trade-offs)). The observed image ID is the check. |

## Decision log

| Date | Decision | Reasoning |
|---|---|---|
| 2026-12-29 | **Digest pinning loosened, not removed.** Templates reference images by ACR tag only. `make resolve-versions` and its digest stamp are gone ([workflows PR #73](https://github.com/flok-ai/workflows/pull/73)). | An immutable tag identifies one image. The workflows repository treats ACR tags as immutable; nothing in the infrastructure code enforces that, and it was not enabled when checked on 2026-12-29. Digest pinning can come back if needed; the observed image ID shows a tag that changed. |
| 2026-12-29 | **Image pinned per workflow, not per step.** `AGENT_BASE_IMAGE` replaced `agent-images.versions.yaml` ([workflows PR #73](https://github.com/flok-ai/workflows/pull/73)). Replaced for factory-v1 the next day. | Every step ran the same image. |
| 2026-12-29 | **Declared image read from the pod spec.** Platform services read the `main` container's image instead of the `flok-ai.com/agent-image` annotation ([platform-services#129](https://github.com/flok-ai/platform-services/issues/129)). Only `poc` and the smoke test still write the annotation. | Kubernetes already holds the value next to the observed image ID, so the annotation was a copy that could disagree. |
| 2026-12-30 | **One step image per agent step, tagged with the workflows version** ([workflows#76](https://github.com/flok-ai/workflows/pull/76), [#80](https://github.com/flok-ai/workflows/pull/80)). The agent-base tag moved to `docker-bake.hcl`; `poc` still runs agent-base directly. | Recipes and scripts are baked in, so one tag identifies everything a step runs ([ADR-021](./021-step-composition.md)). |
