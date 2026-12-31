# Run data — what a run records, and where each value comes from

Every value platform services store for a run and its steps, with its source and who can influence it. For one run of the `factory-v1` workflow. Companion to the [credential flow](./credential-flow.md), which follows the credentials through the same run.

## Sources, by trust

A value is only as trustworthy as its source. Five kinds:

| Source | Examples | Who can influence it |
|---|---|---|
| **Template** | workflow type, the `flok-ai.com/model` annotation | The human developer, who writes the WorkflowTemplate and deploys it |
| **Submit parameter** | repository, issue, model per step, turn caps | The human developer at `argo submit` |
| **Kubernetes** | Workflow UID, ServiceAccount, node ID, Argo status | The Argo controller, the kubelet and the API server. Platform services read them from the Kubernetes API; the pod can't change them. |
| **Agent pod (self-reported)** | timing, exit code, token usage, stop signal, PR URL | The agent pod. `report-step.ts` runs in the same container as goose, so a misbehaving agent could alter these values. |
| **Computed** | cost, failure cause | Platform services, from the values above |

### Trusted steps: foreman and run-reporter

**The foreman is trusted because it runs only flok's own code: deterministic, no goose, no model choosing what runs.** It passes the run's configuration to platform services unchanged. The same holds for `run-reporter`, the exit handler, which passes on Argo's outcome. Since 2026-12-17, each also makes one model call without tools, for the issue or pull request TL;DR ([credential flow](./credential-flow.md)).

| | foreman, run-reporter | Agent pods (planner, coder, reviewer, coder-fix) |
|---|---|---|
| Code | flok's own script (`foreman.ts`, `run-reporter.ts`) in its own step image on a pinned Node base. Deterministic. | goose and an LLM in the step image, built on `agent-base`. The model decides what runs. |
| Input | The run's configuration (template and parameters). For the TL;DR: the issue (foreman) or pull request (run-reporter) title and body. | Issue text and repository content written by others, which can carry prompt injection |
| Can do | Read GitHub through a read-only broker role, one model call without tools, one API call: create the run, or close it | Run arbitrary commands, including the repository's own code |
| Holds | Projected ServiceAccount tokens for platform services and the broker, a read-only GitHub App token, the AI gateway key | AI gateway key, GitHub App token, platform services token |

- Deterministic code alone is not enough: a step that ran repository code would be untrusted without an LLM.
- The TL;DR's model output is length-capped and stored as a summary; it never decides what the step does. Issue and pull request text reaching a model in a trusted step is an [accepted trade-off](./credential-flow.md#accepted-trade-offs).
- Values the foreman sends (`step_models`, turn caps) are the run's configuration, passed on unchanged.

> [!NOTE]
> **Today the configuration comes from the human developer:** the template they deploy, and the parameters they submit a run with. Once repositories declare their workflow in `.flok/` ([flok#39](https://github.com/flok-ai/flok/issues/39)), the parameters come from there.

### Self-reported values

- **Self-reported values are attribution, not proof.** They are fit for cost tracking and evals of a well-behaved agent. They are not a control: nothing grants access based on them.
- **Provenance values avoid self-reporting.** The workflows version, turn caps and agent images come from the template, the submit parameters and Kubernetes, not from the pod ([ADR-019](../decisions/019-run-provenance.md)).

## Flow

```mermaid
flowchart LR
  subgraph human["👤 Human developer"]
    apply["deploy<br/>e.g. make deploy"]
    submit["submit a run<br/>repository, issue, models, turn caps"]
  end

  subgraph k8s["☸️ Kubernetes"]
    template["WorkflowTemplate<br/>workflow type, workflows version (literals)<br/>one image per step, tagged with the workflows version"]
    argo["Argo controller<br/>status, duration, failures"]
    pod["Pod object<br/>owner reference → Workflow UID<br/>ServiceAccount → role<br/>annotations: node ID, model, agent image<br/>status: agent image ID"]
  end

  subgraph trusted["⚙️ Trusted steps"]
    foreman["foreman<br/>POST /api/runs"]
    reporter["run-reporter (exit handler)<br/>POST /api/runs/report"]
  end

  subgraph agents["🪿 Agent pods (untrusted)"]
    report["report-step.ts<br/>POST /api/steps/report<br/>timing, exit code, usage, stop signal"]
    transcript["transcript, plan<br/>(Blob Storage)"]
    prurl["coder output: PR URL"]
  end

  ps["Platform services"]
  runs[("runs")]
  steps[("steps")]

  apply --> template
  submit --> argo
  template --> argo
  argo --> pod
  template --> foreman
  argo --> reporter
  prurl --> reporter
  foreman --> ps
  reporter --> ps
  report --> ps
  transcript -. "size, sha256" .-> ps
  ps -- "reads the live pod" --> pod
  ps --> runs
  ps --> steps

  classDef untrusted fill:#f4fce8,stroke:#7cb342
  classDef trustedStep fill:#f3f4f6,stroke:#6b7280
  class report,transcript,prurl untrusted
  class foreman,reporter trustedStep
```

- **Run created:** the foreman registers the run when the workflow starts. Platform services take the Workflow UID from the foreman pod's owner reference, not from the request.
- **Step reported:** after goose exits, each agent pod uploads its transcript and reports itself. Platform services look up the live pod for its role, run, node ID and model.
- **Run closed:** the exit handler reports Argo's final status after the last step.

## Run record (`runs`)

| Field | Example | Source | Set by |
|---|---|---|---|
| `id` | UUID | Computed | Generated by platform services when the foreman registers the run |
| `workflow_uid` | `3f2a…` | Kubernetes | The foreman pod's owner reference, read by platform services |
| `workflow_type` | `factory-v1` | Template | Literal foreman argument ([ADR-017](../decisions/017-serviceaccount-caller-authentication.md)), set at render time from the template name. A preview is `factory-v1-<sha>`. |
| `repository_id` | internal UUID | Submit parameter | `repository`, resolved to a registered repository |
| `issue_number` | `47` | Submit parameter | `issue` |
| `step_models` | `{"planner": "openai/gpt-5.2-codex", …}` | Submit parameter | `planner_model`, `coder_model`, `reviewer_model`, `coder_fix_model` |
| `step_turn_caps` | `{"planner": 60, "coder": 150, …}` | Submit parameter | `planner_max_turns`, `coder_max_turns`, `reviewer_max_turns`, `coder_fix_max_turns`, sent by the foreman like `step_models` |
| `workflows_version` | `v0.3.0-28-g5e81c1e` | Template | `git describe --tags --always --dirty`, set at render time |
| `status` | `Failed` | Kubernetes | Argo `{{workflow.status}}`, via the exit handler |
| `duration_seconds` | `734.3` | Kubernetes | Argo `{{workflow.duration}}`, via the exit handler |
| `failures` | node, phase, message | Kubernetes | Argo `{{workflow.failures}}`, via the exit handler |
| `pr_url` | `https://github.com/…/pull/12` | Agent pod | The coder's `pr-url` output, via the exit handler. Must point at the run's repository. |
| `cause` | `turn_limit_reached` | Computed | The earliest failed step's cause, else `unclassified` |
| `cost_usd` | `0.29` | Computed | Sum of the step costs |
| `created_at`, `reported_at` | timestamps | Computed | Platform services' clock |

## Step record (`steps`)

One per agent pod, created on its first call ([ADR-017](../decisions/017-serviceaccount-caller-authentication.md)).

| Field | Example | Source | Set by |
|---|---|---|---|
| `id` | UUID | Computed | Generated by platform services when the step record is created |
| `run_id` | the run's `id` | Kubernetes | Platform services find the run from the pod's owner reference (Workflow UID) |
| `node_id` | `factory-v1-nb99c-206691202` | Kubernetes | Pod annotation `workflows.argoproj.io/node-id`. A template can override it ([ADR-017](../decisions/017-serviceaccount-caller-authentication.md#accepted-trade-offs)). |
| `role` | `coder` | Kubernetes | The pod's ServiceAccount. `coder-fix` runs as `coder`. |
| `model` | `anthropic/claude-sonnet-5` | Template + submit parameter | Pod annotation `flok-ai.com/model`, read from the live pod |
| `agent_image` | `<acr>/workflows/reviewer:v0.3.0-28-g5e81c1e` | Template | The `main` container's image in the pod spec: the step image, tagged with the workflows version ([ADR-019](../decisions/019-run-provenance.md)) |
| `agent_image_id` | `<acr>/workflows/reviewer@sha256:…` | Kubernetes | The pod status `containerStatuses[main].imageID`, set by the kubelet |
| `started_at`, `finished_at` | timestamps | Agent pod | Step report |
| `exit_code` | `1` | Agent pod | Step report |
| `input_tokens`, `output_tokens`, `cache_read_input_tokens`, `cache_write_input_tokens` | `1200` | Agent pod | Step report, from goose's `accumulated_usage` |
| `cause` | `credits_exhausted` | Computed | From the exit code and the reported stop signal. The stop signal itself is not stored. |
| `cost_usd` | `0.05` | Computed | Model price × token usage |
| `reported_at` | timestamp | Computed | Platform services' clock |

### Failure causes

| Cause | Set when | Failure of |
|---|---|---|
| `precondition_failed` | Exit code 78 | System |
| `timed_out` | Exit code 143, from a step or workflow deadline | Unclear; counts as agent for now |
| `upstream_unavailable` | Exit code 75, a temporary GitHub outage in setup or handoff | System |
| `credits_exhausted` | Stop signal | System |
| `auth_failed` | Stop signal | System |
| `turn_limit_reached` | Stop signal | Agent |
| `context_exceeded` | Stop signal | Agent |
| `unclassified` | Any other non-zero exit code | Unknown |

Exit codes 75, 78 and 143 take precedence over a stop signal. Contract: the [platform-services API docs](https://github.com/flok-ai/platform-services/blob/main/docs/api/README.md#step-report).

## Artifacts

| Artifact | Format | Produced by | Stored | Recorded in platform services |
|---|---|---|---|---|
| `plan` | Markdown | planner | Blob Storage | Name, producing step, size, SHA-256 (self-reported) |
| `transcript` | JSON (goose session export) | every agent step | Blob Storage | Same. Readable in the run viewer. |

## Not recorded

- **Which workflow deadline fired.** A step deadline and the workflow deadline both end as exit code 143, `timed_out`.
- **Recipe content.** Covered by the workflows version once it is recorded.
