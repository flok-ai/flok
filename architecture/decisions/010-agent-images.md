# ADR-010: Agent images — official goose base, skills baked, one image per role

- **Status:** Accepted — base image measured and built (2026-10-22); role images not built. Goose defaults and the provider allowlist baked in since agent-base 0.5.0/0.6.0, and role images proposed as step images in workflows ([ADR-021](./021-step-composition.md)); see the [decision log](#decision-log).
- **Date:** 2026-10-21 (image plan 2026-10-19)
- **Context:** Cloud tier, agent pods.

## Context

- Each agent step is its own container ([ADR-004](./004-orchestration-argo-workflows.md)); roles differ mainly in skills.
- The spikes baked goose's `config.yaml` into the image. Since 2026-10-22 the image carries no goose config: the workflow supplies provider, model and recipes, and secrets arrive as mounted files.

## Decision

- **Base image:** prefer the **official goose image** (`ghcr.io/aaif-goose/goose`), tag-pinned, **if it makes the image smaller**.
- Base adds: Python environments, `jq`, `gh`, `glab`.
- **No goose config in the image.** `GOOSE_PROVIDER` and `GOOSE_MODEL` come from the workflow per step ([ADR-006](./006-models-and-llm-access.md)); task recipes are mounted by the workflow. A config or recipe change needs no image rebuild.
- **Role images inherit from the base**, differing only in which skills are copied in, plus labels.
- Skills: how they get into the image is [ADR-013](./013-skills-distribution.md) — baked for the POC, target left to the platform.
- `CMD` is `bash`; the base image's `goose` `ENTRYPOINT` is reset.
- Install as root, drop to the unprivileged user last.

### Target design

As above, published per role.

### MVP / POC scope

- Skills baked into images, one image per role ([ADR-013](./013-skills-distribution.md)).
- One image, `agent-base` in [flok-ai/agent-images](https://github.com/flok-ai/agent-images), on `ghcr.io/aaif-goose/goose:v1.61.1` (since 2026-12-04, before that `v1.48.0`), pinned by digest. Every role runs it; no role images and no baked skills yet.
- Task recipes come from the `recipes` ConfigMap in [flok-ai/workflows](https://github.com/flok-ai/workflows), mounted per step. The image ships only an optional smoke recipe.
- `glab` is not installed: the platform is GitHub only for now.

## What the size claim rests on

First measured in the [goose-k8s-prep](https://github.com/flok-ai/flok/tree/b16299616359b00fe1ac51abae835d25fad05008/spikes/goose-k8s-prep) spike:

| | Size |
|---|---|
| Official goose base (bare) | 496MB |
| Hand-built image on `node:22-slim` | 946MB |
| Current image on official base, toolchain added | 1.06GB |

- goose arrives stripped upstream, ~60MB smaller than the hand-installed binary.
- The final image grew because it carries Python and TypeScript that the old one lacked.
- **Measured since (2026-10-22):** with the same toolchain, the image on the official goose base was 1.019 GB and the one on Microsoft's Ubuntu dev container base 1.913 GB, 46.7% smaller. The preference holds; decided in [agent-images ADR-001](https://github.com/flok-ai/agent-images/blob/main/architecture/decisions/001-agent-base-image.md).

## Alternatives considered

| Option | Why not (yet) |
|---|---|
| `devcontainers/base:ubuntu` + install goose, `agent` user | Earlier plan. 1.913 GB vs. 1.019 GB on the official base ([agent-images ADR-001](https://github.com/flok-ai/agent-images/blob/main/architecture/decisions/001-agent-base-image.md)). |
| Skills fetched at startup under the pod's identity | See [ADR-013](./013-skills-distribution.md) — options left to the platform; needs pod identity, ruled out here by ADR-003. |

## Consequences

**Accepted trade-offs**

| Trade-off | Notes |
|---|---|
| Large images | Coding agents are hefty; layers cache per node after first pull. |
| Skill change = image rebuild | The price of no runtime version management. |
| Official base user is `goose`, uid 1000 | Not renamable via `ARG`; uid matches the pod `securityContext`. |

## Decision log

| Date | Decision | Reasoning |
|---|---|---|
| 2026-12-29 | **Role images proposed as step images built in workflows**, one per step, each with only its own recipe and scripts ([ADR-021](./021-step-composition.md), Proposed). agent-base stays the toolchain. | Recipe, scripts and template wiring change together, so they belong to one workflows commit. Separate images keep a step from reading how another step works. |
| 2026-12-28 | **Goose defaults baked into agent-base** (0.6.0): `GOOSE_PROVIDER=vercel_ai_gateway_cached`, `GOOSE_MODE=auto`, `GOOSE_TELEMETRY_ENABLED=false` as image `ENV`; `ENTRYPOINT` is `agent-entrypoint` ([agent-images#36](https://github.com/flok-ai/agent-images/pull/36)). Supersedes "no goose config in the image" for these defaults. | Every step used the same provider, mode and telemetry setting. Workflows can still override all three and supply the model per step. |
| 2026-12-24 | **Provider allowlist baked into agent-base** (0.5.0): the `vercel_ai_gateway_cached` provider file with the allowed Vercel model IDs, plus the `is-model-allowed` preflight ([agent-images#32](https://github.com/flok-ai/agent-images/pull/32)). Previously supplied by workflows. | The gateway, allowed models and caching are the platform operator's choice, next to the toolchain. |
| 2026-12-04 | Base upgraded to `goose:v1.61.1` | Dependency upgrade in [agent-images](https://github.com/flok-ai/agent-images) ([`ae4da86`](https://github.com/flok-ai/agent-images/commit/ae4da86)). |
| 2026-10-22 | No goose config baked into the image | Environment variables select provider and model per step, so one image serves every role and model. Verified offline in the agent-images checks: routing works without a config file. Replaces the spikes' baked `config.yaml`. |
