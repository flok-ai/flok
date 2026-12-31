# ADR-007: Harness — goose in the cloud, Claude Code / Codex on the laptop

- **Status:** Accepted
- **Date:** 2026-10-21 (goose chosen 2026-09-04)
- **Context:** Both tiers. Detail: [goose](../reference/goose.md).

## Context

- Cloud agents run headless, outside an IDE.
- The underlying coding agent and model should be swappable.
- Principle: no vendor lock-in; prefer foundation-governed tools (CNCF, AAIF).

## Decision

| Tier | Harness |
|---|---|
| Dev container | Claude Code or Codex, on the developer's subscription ([ADR-006](./006-models-and-llm-access.md)) |
| Cloud | **goose** ([AAIF](https://aaif.io/projects/goose)) |

**Why goose:**

- Model-agnostic — provider config, not front-end changes.
- Headless: `goose run` with recipes; no interactive setup.
- ACP native — `goose session`, `goose acp`, `goosed` are one agent core. No sidecar, no ACP adapter.
- Recipes, skills, extensions configurable per agent role.
- Foundation-governed.

**goose is a thin harness.** Its job is a unified interface over swappable models. The model does the coding work; Claude and Codex are strong enough to do the rest on their own.

### Evidence — the model matters more than the harness

| Study | Finding |
|---|---|
| Liu, Han — *What Does a Harness Buy? Tokens, Mostly* (arXiv, 2026-10-03) [^tokens] | 447 SWE-bench Verified tasks: heaviest and lightest harness (Claude Code, mini-SWE-agent) "equivalent within five points". Swapping harness changed outcomes about as often as rerunning the same one. "What the harness does decide is the bill" — up to 3× cost per task. |
| Pan et al. — *HarnessTax* (UC Berkeley, Arena Intelligence) [^harnesstax] | 21 model–harness pairs, SWE-bench Lite + Terminal-Bench 2.0. "Harness choice has little effect on task success rate, but can significantly affect the cost." Average harness effect on success within ±2% (SWE-bench Lite) and ~±5% (Terminal-Bench). "A simple harness can be competitive." |
| Brilliantov, Hernández-Cano, Abbé — *How Much of a Harness Does a Strong Agent Need…* (Apple ML, 2026-10) [^apple] | Same backbone, equal time budget: open-source SOTA harnesses no better than a single session of a minimal coding agent — "pointing to the backbone as the primary driver for performance." |

**Why this holds as models improve:** HarnessTax's authors: "For day-to-day tasks, coding agents are essentially interfaces to model intelligence … As models become more capable, coding agents may need less of today's scaffolding." [^harnesstax] Their outlook, consistent with the measured results; the studies compare harnesses on current models rather than across model generations.

**The harness tax:** the measured finding behind the name — the same model reaches similar success at up to 5× the cost depending on harness. Claude Code's initial context is over 10× Pi's. [^harnesstax]

**Commits:** the agent commits itself, in small atomic commits. goose does not commit unless told to, so the recipe must say so. Today the [coder recipe](https://github.com/flok-ai/workflows/blob/main/steps/coder/recipe.yaml) asks for signed commits of coherent changes — not yet for small atomic commits.

### Target design

As above.

### MVP / POC scope

goose headless in agent pods, issue → PR, since the initial release (2026-11-11). First proven with `docker run` in the [goose-k8s-prep](https://github.com/flok-ai/flok/tree/b16299616359b00fe1ac51abae835d25fad05008/spikes/goose-k8s-prep) spike. Recipes live in [flok-ai/workflows](https://github.com/flok-ai/workflows).

## Alternatives considered

| Option | Why not |
|---|---|
| Claude Code headless in pods | Vendor-specific. |
| LangChain Deep Agents | Harness library; more plumbing. |
| Custom harness on goose primitives — orchestrator + sub-agents, Summon delegation, cycle guards | The harness tax: minimal gains for the extra tokens (see Evidence). Orchestration, gates and delegation live in the Argo DAG instead ([ADR-004](./004-orchestration-argo-workflows.md)). |

## Consequences

**Accepted trade-offs**

| Trade-off | Notes |
|---|---|
| Two harnesses | Laptop and cloud differ. Shared surface is instructions and skills — goose reads `AGENTS.md` and `.agents/skills/` natively ([ADR-011](./011-skills-location.md)). |
| goose's cost overhead unmeasured | All three studies agree the harness drives **cost** (up to 3–5×), mainly via fixed system prompt + tool schemas per call. goose was not among the harnesses tested. |
| goose skills have no per-recipe governance | Extensions are scoped per recipe, skills are not; a skill can derail a headless run. |

## References

[^tokens]: Yangze Liu, Zhongyi Han. *What Does a Harness Buy? Tokens, Mostly.* arXiv:2610.04433, 2026-10-03. https://arxiv.org/abs/2610.04433
[^harnesstax]: Melissa Z. Pan, Shuo Yang, Negar Arabzadeh, Wei-Lin Chiang, Ion Stoica, Matei Zaharia. *HarnessTax: How Much Does the Harness Matter for Coding Agents?* UC Berkeley, Arena Intelligence. https://harnesstax.github.io/
[^apple]: Kirill Brilliantov, Alejandro Hernández-Cano, Emmanuel Abbé. *How Much of a Harness Does a Strong Agent Need for Autonomous ML Engineering?* Apple Machine Learning Research, 2026-10. https://machinelearning.apple.com/research/harness-autonomous-ml-engineering
