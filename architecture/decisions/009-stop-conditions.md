# ADR-009: Stop conditions — cap, green, human

- **Status:** Accepted — partly built: deadlines (2026-11-11), one review round (2026-11-29)
- **Date:** 2026-10-21 (decided 2026-10-20)
- **Context:** Cloud tier, coder ↔ reviewer / QA loops ([ADR-004](./004-orchestration-argo-workflows.md)).

## Context

- Loops cost money per pass. An unbounded loop is an unbounded bill.
- Exit code 0 does not mean the task succeeded ([goose-k8s-prep](https://github.com/flok-ai/flok/tree/b16299616359b00fe1ac51abae835d25fad05008/spikes/goose-k8s-prep)).

## Decision

Stop conditions stack:

1. **Iteration cap** — always on. Cost ceiling.
2. **QA green** — the normal exit.
3. **Human escalation** — when the cap is hit without green.

Per feature, only the cap value and the definition of "green" change.

- **Code for objective gates, prose for judgment.** Checkable gates (tests, lint) are code; judgment calls are instructions.
- **Long human waits:** pause at a defined checkpoint and let the pod go away. Resume as a new run or sub-run from the workflow service's state.
- Reviewers always start fresh.
- **Gates that need an LLM: consider OpenAI's [Decisions API](https://developers.openai.com/api/docs/guides/decisions).** Returns typed answers — probability a condition holds, a pick from fixed choices, a rating on ordered levels — instead of free text. Cost-effective: input tokens only, $0.10 per 1M. Status: public beta, one model (`gpt-6-luna`). Checked 2026-10-21.
  - Provider-agnosticism applies **most strongly** to coding — harness and coding models ([ADR-006](./006-models-and-llm-access.md), [ADR-007](./007-harness.md)). Workflow gates may use a provider-specific API where it is the best tool. No Anthropic equivalent known as of 2026-10-21.
  - **Alternative: [Jev](https://typesafe.ai/) by TypeSafe** — "returns typed decisions with calibrated probabilities." Early access. $42 per 1B input tokens. Its site does not answer whether output is deterministic or how it differs from structured outputs. Checked 2026-10-21.
  - Either option: hosted, not self-hosted, and called **via the AI gateway** ([ADR-006](./006-models-and-llm-access.md)).

### Target design

As above.

### MVP / POC scope

Partly built. Since 2026-11-29 the reviewer writes a verdict, and `changes_requested` runs one `coder-fix` step with no second review, so the iteration cap is effectively one round and there is no human escalation step yet. The `changes_requested` path has not run on the cluster yet ([workflows#31](https://github.com/flok-ai/workflows/issues/31)). No QA gate: the reviewer's verdict is a judgment call, not a test run.

Cost is bounded by `activeDeadlineSeconds` per step and per workflow, and, until 2026-11-29, by HMAC step tokens that expired 15 minutes after run creation. Since [ADR-017](./017-serviceaccount-caller-authentication.md) pod tokens refresh, so the deadlines are the only time-based cap.

Each step reports its exit code; a failed precondition (exit 78), a temporary GitHub outage (exit 75) and the time limit (exit 143) are recorded as failure causes, so a system failure is not counted as an agent failure.

Verified: `goose run` exits 0 even when the model call fails. Each step therefore fails unless its outcome exists (an uploaded plan, an opened PR), consistent with "exit code 0 is not a success signal".

## Consequences

**Accepted trade-offs**

| Trade-off | Notes |
|---|---|
| Bounded loops unroll into new DAG nodes | **Unverified:** Argo has no true loops; cycles are template recursion with a `when` guard. |

## Open

- **Decisions API — deterministic?** OpenAI's guide does not say outputs are deterministic or repeatable for identical input. What is bounded is the output *shape* (fixed choices, typed answers). Verify before relying on repeatability.
- **Unverified:** whether the Decisions API and Jev are available through the POC gateway (Vercel AI Gateway) ([ADR-006](./006-models-and-llm-access.md)).
- Coder on rework: full session resume vs. fresh start vs. fresh start + structured handoff (review comments + notes via the artifact service).
- E2E environment: shared vs. per-branch preview; triage step (real bug / flaky / environment) before a failure reaches the coder.
