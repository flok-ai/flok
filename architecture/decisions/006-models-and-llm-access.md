# ADR-006: Models and LLM access — subscription on the laptop, API keys in the cloud

- **Status:** Accepted
- **Date:** 2026-10-21
- **Context:** Both tiers.

## Context

- Laptop runs start with the human developer's prompt ([ADR-001](./001-dev-container-agent-identity.md)). Cloud runs start without a human.
- Goal: fit-for-purpose models — cheap for narrow, mechanical steps; stronger for judgment.

## Decision

| | Dev container (Level 1) | Cloud (Level 2) |
|---|---|---|
| Billing | developer's Claude Code / Codex **subscription** | **API keys**, agent's own |
| Login | browser login, integration via Zed | none — key supplied at runtime |
| Models | Opus for interactive work | task-fit per step — Sonnet or Codex under consideration |
| Gateway | — | **AI gateway** |

- **Model per step.** One goose process cannot switch models mid-run, but each step is its own pod, so each gets its own model via `GOOSE_PROVIDER` / `GOOSE_MODEL`. Env vars override the baked `active_provider` in-container — confirmed in the [goose-container](https://github.com/flok-ai/flok/tree/b16299616359b00fe1ac51abae835d25fad05008/spikes/goose-container) and [goose-k8s-prep](https://github.com/flok-ai/flok/tree/b16299616359b00fe1ac51abae835d25fad05008/spikes/goose-k8s-prep) spikes.
- The agent's GitHub identity is its own in both tiers; only the LLM billing differs.

### Target design

- Any AI gateway. An organization that wants to lock down egress uses its cloud provider's AI gateway offering.

- API key delivered as a **file**, per the principle "credentials as files, never env vars".

### MVP / POC scope

- Dev container on subscription: in use.
- AI gateway = **Vercel AI Gateway**, used by every agent step in the cluster since the initial release (2026-11-11). The key is mounted as a file from Key Vault; the image entrypoint reads it and exports `AI_GATEWAY_API_KEY` for goose, so the "never env vars" target is not met yet.
- Model per step: the workflow takes one model parameter per step (`planner_model`, `coder_model`, `reviewer_model`, `coder_fix_model`), chosen by the human developer at submit time. Each defaults to `openai/gpt-5.2-codex`.
- Prompt caching for Claude models ([workflows#38](https://github.com/flok-ai/workflows/issues/38)): every step uses the custom goose provider `vercel_ai_gateway_cached`. goose sends no cache markers through the built-in `vercel_ai_gateway`.
  - The provider definition is baked into `agent-base` from 0.5.0 ([agent-images#31](https://github.com/flok-ai/agent-images/issues/31)), so every run of the image has it by default, including evals and local runs. A workflow can override it for one run by mounting a file at the same path, for example to try a model before the next image release. The definition does not select a provider or model; the workflow still does.
  - Until 2026-12-23 the definition was a ConfigMap in [flok-ai/workflows](https://github.com/flok-ai/workflows), chosen in workflows#38 so that adding a model needed no image release. Every other place that ran the image then needed its own copy.
  - The provider lists every model in use with its `context_limit`. goose resolves the limit by provider name, so it assumes 128k for an unlisted model under the custom name.
  - Claude entries add Vercel's `caching: "auto"` option. OpenAI models cache on their own.
  - Verified 2026-12-08 on a small run: the Claude Sonnet 5 planner and coder read 89% and 95% of their input from cache, and the Codex reviewer still reported cache reads.

## Alternatives considered

| Option | Why not |
|---|---|
| Subscription for cloud agents | No human present; the subscription belongs to the developer. |
| Claude-only | Model-agnostic is a goal; Codex, Qwen etc. via the gateway. |

## Consequences

**Accepted trade-offs**

| Trade-off | Notes |
|---|---|
| Laptop agent borrows the developer's LLM subscription | GitHub identity stays separate. |
| POC gateway (Vercel) is outside the VNet | Credits and easy provider swapping. Not the enterprise answer — see Target design. |
| Caching and context limits depend on a model list | A model missing from the custom provider runs with a 128k context limit; a Claude model also runs without caching. Neither fails. Add each new model when it is first used. |

## Open

- Don't verify a model swap by asking the model; check billing or goose config.
