# ADR-020: Task size — estimated minutes of an experienced engineer, bucketed in code

- **Status:** Accepted — built
- **Date:** 2026-12-17
- **Context:** Cloud tier. The planner's self-assessment of a task, stored with the run as context. Part of run context ([platform-services#116](https://github.com/flok-ai/platform-services/issues/116)); built in [workflows#54](https://github.com/flok-ai/workflows/issues/54).

## Context

- Run context stores the planner's assessment of the task next to the measured cost and tokens. It is context for a human reading the run, not the main signal.
- The human developer alternates GPT and Claude models across runs. A size must mean the same thing whichever model family judges it.
- Story points and T-shirt sizes are relative to one team. Their meaning comes from the team's shared history, so they carry no meaning across model families.
- Agent evaluation already uses an absolute unit: the time an experienced human engineer needs for the task.
  - SWE-bench Verified labels each task with an estimated fix time in four buckets: under 15 minutes, 15 minutes to 1 hour, 1 to 4 hours, over 4 hours.
  - METR measures model capability as a time horizon: the task length, in human-expert time, at which a model succeeds half the time.

## Decision

> [!IMPORTANT]
> **Size is the estimated time, in minutes, that an experienced engineer new to the repository needs to complete the task.** The planner reports minutes. Code assigns the bucket. The planner never chooses a size label.

| Size | Estimated minutes | Reference |
|---|---|---|
| `trivial` | < 15 | SWE-bench "< 15 min" |
| `small` | 15 – 59 | SWE-bench "15 min – 1 h" |
| `medium` | 60 – 239 | SWE-bench "1 – 4 h" |
| `large` | 240 – 959 | 4 – 16 hours, up to about two working days |
| `x_large` | ≥ 960 | Beyond what METR measures reliably |

- **Human-expert time, because the unit is absolute.** The first three buckets match SWE-bench Verified, so flok's runs are comparable with published results. METR reports model capability in the same unit.
- **Minutes, not labels, because boundaries then mean the same for every model.** A model interprets "small" its own way; it can't interpret 45 minutes differently. Storing minutes also lets the buckets be re-cut later without losing data.
- **The top bucket starts at 16 hours.** METR treats time horizons above 16 hours as unreliable with its current task suite, and converts SWE-bench's open-ended "> 4 h" bucket with a 16-hour upper limit.
- **New to the repository.** METR describes its time horizon as closer to what a low-context person, such as a new hire or a contractor, can do. That matches an agent starting from a fresh clone.
- **The planner estimates, after exploring the repository.** It has read the code by then, so its estimate is informed. Its estimate varies with the model the run uses.
- **Disagreement between models is expected,** as it is between human estimators. It is measured, not prevented. Small disagreements are acceptable.
- **Splitting a task is not a size.** Whether a task is too large depends on the executor: the model's capability and the run's turn caps and deadlines. The same task can suit one model and not another. The `too-large` value is removed from the size scale; the decision to split belongs to the coder → planner loop ([workflows#35](https://github.com/flok-ai/workflows/issues/35)).
- **Size is context, not a gate.** No workflow decision uses it until agreement between models has been measured.

### Target design

- **Measure agreement,** as part of the [Milestone III](https://github.com/flok-ai/flok/issues/58) evals:
  - across models: both planners assess the same issues; count exact bucket matches and matches within one bucket;
  - within a model: the same model assesses the same issue three times;
  - against outcomes: estimates compared with the measured diff size, cost and run result.
- **Anchor examples:** one or two tasks per bucket from flok's own repositories in the planner instructions. For example, JSDoc for one file of helpers is `trivial`.
- **Measured size as the counterpart:** lines changed in the pull request, backfilled from GitHub with the other measured numbers ([platform-services#116](https://github.com/flok-ai/platform-services/issues/116)).
- **A fixed assessor** (one model for every run) only if cross-model disagreement turns out too large to use.

### MVP / POC scope

Built and verified on 2026-12-17.

- The planner's assessment contract (version 1) reports estimated minutes in place of the size label. No run had sent an assessment, so the contract changed in place and stays version 1.
- Platform services derives the size bucket from the minutes, in one shared definition ([platform-services#125](https://github.com/flok-ai/platform-services/issues/125)).
- The planner instructions and the planner step's report are in [workflows#54](https://github.com/flok-ai/workflows/issues/54).
- First run (run `c9e210f8`, julie-ng/aks-architect-ai#7, `openai/gpt-5.2-codex`): JSDoc for five helpers in one file, estimated at 30 minutes, `small`. The anchor example above puts the same kind of task at `trivial`. The planner had also written the code before assessing it ([workflows#67](https://github.com/flok-ai/workflows/issues/67)), so this data point is not clean.
- `kind` (`docs`, `fix`, `feature`, `refactor`, `other`) and `specification` (`open`, `partial`, `detailed`) keep their current values and remain provisional.

## Alternatives considered

| Option | Why not |
|---|---|
| Story points or T-shirt sizes | Relative to one team's history; no shared meaning across model families. |
| Diff size labels, such as the Kubernetes `size/*` labels by lines changed | Measured after the work, so they describe the outcome, not the estimate. Kept as the measured counterpart. |
| The planner chooses a size label | Each model interprets the boundaries its own way, and labels can't be re-cut later. |
| SWE-bench's four buckets only | The top bucket, "> 4 h", is open-ended. A task of half a day and one of a week would share it. |
| A fixed assessor, such as the model that writes the TL;DR | Consistent across runs, but it sees only the issue text, not the code. Revisit if cross-model disagreement is too large. |

## Consequences

**Positive**

- Sizes are comparable across model families and with published benchmarks.
- Buckets can be re-cut from the stored minutes.
- Disagreement between models becomes a measured property, not hidden noise.

**Accepted trade-offs**

| Trade-off | Notes |
|---|---|
| Time estimates are optimistic | METR timed some SWE-bench "< 15 min" tasks: its engineers took 8 to 84 minutes. Treat estimates as relative, not as a schedule. |
| LLM time estimates are unproven | No published evidence shows model estimates are calibrated or consistent across families. The agreement measurements above are how flok finds out. |
| The same model can disagree with itself | Measured with repeated assessments of the same issue. |
| The planner's model varies per run | Accepted for an informed estimate; a fixed assessor is the fallback. |

## Open

- Anchor examples for each bucket.
- What level of disagreement is acceptable.
- The Kubernetes `size/*` thresholds (roughly XS under 10 lines changed, S under 30, M under 100, L under 500, XL under 1,000) are not verified against the plugin source.

## References

- [Introducing SWE-bench Verified](https://openai.com/index/introducing-swe-bench-verified/) (OpenAI): the four fix-time buckets and how annotators estimated them.
- [What skills does SWE-bench Verified evaluate?](https://epoch.ai/blog/what-skills-does-swe-bench-verified-evaluate) (Epoch AI): about 90% of the tasks take an experienced engineer under an hour.
- [Measuring AI Ability to Complete Long Software Tasks](https://arxiv.org/html/2503.14499v3) (METR, arXiv): the time horizon, the task suite from 1 minute to 30 hours, the 16-hour limit for SWE-bench's top bucket, and the timed check of "< 15 min" tasks.
- [Time Horizon 1.1](https://metr.org/blog/2025-03-19-measuring-ai-ability-to-complete-long-tasks/) (METR): measurements above 16 hours are unreliable with the current task suite.
- [Task-Completion Time Horizons of Frontier AI Models](https://metr.org/time-horizons/) (METR): current horizons per model, and the low-context framing.
- [METR Time Horizons](https://epoch.ai/benchmarks/metr-time-horizons) (Epoch AI): the horizon data as a benchmark.
- [Multi-SWE-bench](https://arxiv.org/pdf/2504.02605) (arXiv): reuses the SWE-bench buckets as easy, medium and hard.
- [An Empirical Study on Failures in Automated Issue Solving](https://arxiv.org/pdf/2509.13941) (arXiv): groups failures by the same buckets.
- [action-size](https://awesome.ecosyste.ms/projects/github.com%2Factions-ecosystem%2Faction-size): a GitHub Action modeled on the Kubernetes Prow `size` plugin.
