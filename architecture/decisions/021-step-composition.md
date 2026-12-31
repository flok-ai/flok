# ADR-021: Step composition — toolchain in agent-images, steps in workflows, phases inside a step

- **Status:** Accepted — built in workflows (2026-12-30), evals use it for the reviewer step
- **Date:** 2026-12-29
- **Context:** Cloud tier and evals. How an agent step is packaged, versioned and split, across [flok-ai/agent-images](https://github.com/flok-ai/agent-images), [flok-ai/workflows](https://github.com/flok-ai/workflows) and [flok-ai/evals](https://github.com/flok-ai/evals).

## Context

Before 2026-12-30:

- [Milestone III](https://github.com/flok-ai/flok/issues/58) changes steps and measures the effect with evals. Early reviewer evals showed weaknesses to fix.
- What a step did was spread over two version axes: the agent image tag, and the workflows commit that applied recipes and scripts to the cluster.
- Recipes and scripts reached pods as ConfigMaps, one copy per name on the cluster. A WorkflowTemplate applied alone could report a newer workflows version than the shared recipes it ran ([ADR-019](./019-run-provenance.md) records the version, not what each ConfigMap held).
- The evals repository copied production to run a single step: the goose command line, mount paths, the success rule and an edited planner recipe. Copies drift silently.
- Most recipes fetched their own inputs and delivered their own results, so an eval couldn't run them on frozen inputs without editing them.
- Every step mounted a shared scripts ConfigMap, so an agent could read other steps' scripts.
- [ADR-010](./010-agent-images.md) planned role images in agent-images that differ only in skills, with recipes mounted by the workflow. This ADR replaces them with step images in workflows.

## Decision

> [!IMPORTANT]
> **agent-images holds the toolchain. workflows holds everything a step does and builds one image per step. Inside a step, setup, work, handoff and post are separate phases, and only work runs the agent. Evals run the work phase of the same image.**

### Steps in a workflow

A snapshot of the `factory-v1` and `poc` workflows as of 2026-12-31, kept here to show how steps fit together. It isn't updated with the workflows. For the current diagram, see the [factory-v1 README](https://github.com/flok-ai/workflows/blob/main/workflows/factory-v1/README.md).

```mermaid
agentflow TB
  flow foreman["<strong>foreman</strong>"]
    summarize_issue["Summarize the issue"]@{ shape: tool }
    register["Register the run"]@{ shape: task }
    summarize_issue --> register
  end
  flow agents["Agent steps"]
    planner["<strong>planner</strong>"]@{ shape: task }
    coder["<strong>coder</strong>"]@{ shape: task }
    reviewer["<strong>reviewer</strong>"]@{ shape: task }
    verdict["Verdict?"]@{ shape: decision }
    fix["<strong>coder-fix</strong>"]@{ shape: task }
    planner --> coder --> reviewer --> verdict
    verdict -- changes_requested --> fix
  end
  flow reporter["<strong>run-reporter</strong> (onExit)"]
    summarize_pr["Summarize the PR"]@{ shape: tool }
    report["Report the run"]@{ shape: task }
    summarize_pr --> report
  end
  register --> planner
  verdict -- approve --> summarize_pr
  fix --> summarize_pr
```

### Vocabulary

**Workflow > step > phase.** A step is one unit of a workflow, in its own pod. An **agent step** (planner, coder, reviewer, coder-fix) runs a model; foreman and run-reporter don't. A phase is a stretch of work inside an agent step. Full list: [workflows vocabulary](https://github.com/flok-ai/workflows/blob/main/docs/vocabulary.md).

| Phase | Runs | Does |
|---|---|---|
| **setup** | Before work | Deterministic. Turns the step's inputs into a ready `/workspace`, e.g. `issue.json` from `gh issue view`, a checkout. |
| **work** | After setup succeeds | The agent. Reads and writes `/workspace`. |
| **handoff** | Only if work succeeds | Deterministic. Moves outputs out of the pod: push, PR, review, comment, artifact upload. |
| **post** | Always: success, failure, SIGTERM | Step reporting. Same semantics as `post` in GitHub Actions. |

- **Inputs and outputs are data, not phases.** Inputs: issue, plan, checkout, PR diff. Outputs: files and commits.
- **A step ships only the phases it needs.** The phases run in one container, except where setup runs in an init container: the planner, so its checkout is read-only.
- **"Handoff"** follows [ADR-005](./005-state-and-artifacts.md): state crosses agent boundaries only by explicit handoff.
- **Entrypoint:** `<step>-entrypoint run` runs the phases in order, `<step>-entrypoint work` runs one alone. The agent-base `agent-entrypoint` (credentials, Git identity, signing) wraps it.

### What the work phase does

The test: can an eval swap the destination without changing the instructions?

| Operation | In work? | Why |
|---|---|---|
| Files in `/workspace`, tests, lint, builds, local commits | Yes | Nothing leaves the pod |
| Dependency installs from package registries | Yes | Checks need them |
| GitHub and platform-services calls, including `git push` | No, setup and handoff | An eval must be able to freeze inputs and capture outputs |

- **This is what the recipes instruct, not a boundary.** The pod's GitHub token is present during work ([the pod is the boundary](./003-platform-services-vs-agent-pods.md#the-pod-is-the-boundary)).
- Recipes carry no environment switch. An eval would measure a different agent, and production would carry an eval branch.

### Ownership

| Repository | Owns |
|---|---|
| agent-images | The toolchain: goose, Node, Python, `gh`, `git`, `jq`; `agent-entrypoint`; goose defaults (provider, mode, telemetry) as image `ENV`; the provider allowlist of Vercel model IDs and `is-model-allowed`. Tools that several steps or most target repositories need. |
| workflows | Each step's recipe, scripts and contract; the step images; the WorkflowTemplates that wire steps together; models and turn caps. Tools only one step needs go in that step's image. |
| evals | Cases, answer keys, scoring. It takes a step image and the contract at the same workflows commit, and runs the work phase. |

The provider allowlist stays in agent-images: models are chosen in workflows, but any choice is a Vercel model ID. A model missing from the allowlist should fail loudly ([agent-images#37](https://github.com/flok-ai/agent-images/issues/37)).

### Step images

- **One image per step,** built in workflows `FROM agent-base`, containing that step's recipe, scripts and contract, plus scripts shared by all steps. foreman and run-reporter have their own images too, on a Node base.
- **Why per step:** an agent shouldn't find on local disk how another step works, e.g. the coder reading how the reviewer grades. workflows is a public repository, so a determined agent could still look the recipes up. An agent working on its assigned task doesn't go looking.
- **One version axis.** The step image is built from one workflows commit, which also sets the agent-base tag, so its tag identifies recipe, scripts and toolchain together.
- **Run-time choices stay outside the image:** model, turn cap, task inputs and credentials.
- **Workflows call each agent step through `templateRef`,** so a workflow is only the order of steps and their parameters.

### Step contract

- `steps/<step>/contract.yaml` names what work reads and writes in `/workspace`, and what counts as success, including exit codes.
- It is baked into the image and versioned with the step. It starts loose.

### Evals

- Evals run only the work phase of a step image, on frozen inputs, with Docker Compose. No Argo, no recipe copies.
- Production and evals run the same recipe. Nothing in it tells the model it is being tested.
- Eval containers get only the gateway key.

### Versions and local trials

- **Kept results use immutable refs:** a release or commit tag for anything compared against later or cited.
- **Local trials are unrestricted.** While trying things out, the human developer builds step images locally with any tag, and evals runs them without a registry. The line is drawn when an image leaves the laptop or an eval is trusted to measure what it should.

### Target design

As above. The step contract may grow machine checks where something breaks.

### MVP / POC scope

Built:

- Step images for `factory-v1`, built with Docker Bake on `agent-base:0.6.0`, tagged with the workflows version. The human developer pushes them.
- Setup, work, handoff and post for all four agent steps.
- A contract per agent step.
- Branch previews next to production, with the commit in the template names ([workflows#82](https://github.com/flok-ai/workflows/issues/82)).
- Evals run the work phase of a locally built reviewer image ([evals ADR-003](https://github.com/flok-ai/evals/blob/main/docs/decisions/003-test-step-images.md)).

Not built: evals for the other steps, images built and pushed by CI.

`poc` is frozen on `agent-base`, with recipes and scripts in ConfigMaps.

## Alternatives considered

| Option | Why not |
|---|---|
| Keep recipes and scripts in ConfigMaps; evals fetches a step folder at a workflows commit | No image build per change. But production keeps two version axes, an apply can change a running step's recipe, and evals still pins image and recipe separately. |
| ConfigMaps versioned by name (`recipes-<sha>`) | Closes the stamp gap, but needs garbage collection and keeps two axes. |
| One image with every recipe | Builds once, but every step can read every recipe. Worse than today for recipes. |
| No recipes in the image, mounted at run time | Fast recipe iteration. Brings back two version axes per step. |
| Step images in agent-images | Puts behaviour on the toolchain's release cycle. Recipe, scripts and template wiring change together, so they belong to one commit in workflows. |
| An eval switch in recipes ("write to disk instead of posting") | Production carries an eval branch, and the eval measures a different agent. |
| The agent delivers its own results | Posting a file is deterministic. An agent adds cost and variance without judgment to apply. |

## Consequences

### Positive

- A step image tag identifies everything the step runs. ADR-019's workflows version can no longer overstate.
- Evals stop copying production: command line, success rule and the planner recipe copy go away.
- A step can't read another step's recipe or scripts on local disk.
- Deterministic setup removes a class of input bugs, e.g. [workflows#59](https://github.com/flok-ai/workflows/issues/59): `gh issue view` printed no comments outside a terminal.
- Handoff can add facts the model shouldn't be trusted with, e.g. the reviewed commit SHA in the review comment ([workflows#74](https://github.com/flok-ai/workflows/issues/74)).

### Accepted trade-offs

| Trade-off | Notes |
|---|---|
| A recipe change needs an image build | Local builds keep trials fast. |
| workflows needs an image build and registry push | A new place in the supply chain. Pushes follow the existing release boundary: the human developer pushes. |
| More images to keep | A base image fix means rebuilding every step image. |
| Work doesn't push as it goes | A step that times out leaves no commits on GitHub. |
| Recipes stay readable on GitHub | Per-step images remove the local shortcut, not access. |

## Open

- How images are built and pushed from CI, and how long they are kept.

## Verification

- 2026-12-30: evals ran the work phase of a locally built reviewer step image ([evals ADR-003](https://github.com/flok-ai/evals/blob/main/docs/decisions/003-test-step-images.md)).
- 2026-12-31: the human developer confirmed several successful `factory-v1` runs on the cluster with step images, and that branch previews work.
- Not done yet: an eval of the same image tag as production.
