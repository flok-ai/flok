# ADR-021: Step composition — toolchain in agent-images, steps in workflows, phases inside a step

- **Status:** Proposed
- **Date:** 2026-12-29
- **Context:** Cloud tier and evals. How an agent step is packaged, versioned and split, across [flok-ai/agent-images](https://github.com/flok-ai/agent-images), [flok-ai/workflows](https://github.com/flok-ai/workflows) and [flok-ai/evals](https://github.com/flok-ai/evals).

## Context

- [Milestone III](https://github.com/flok-ai/flok/issues/58) changes steps and measures the effect with evals. Early reviewer evals already show weaknesses to fix.
- What a step does is spread over two version axes: the agent image tag, and the workflows commit that applied recipes and scripts to the cluster.
- Recipes and scripts reach pods as ConfigMaps, one copy per name on the cluster. A WorkflowTemplate applied alone can report a newer workflows version than the shared recipes it runs ([ADR-019](./019-run-provenance.md) records the version, not what each ConfigMap held).
- The evals repository copies production to run a single step: the goose command line, mount paths, the success rule from `reviewer.sh`, and an edited planner recipe that skips GitHub and the artifact upload. Copies drift silently.
- Most recipes fetch their own inputs and deliver their own results (`gh issue view`, plan download, `git push`, `gh pr create`, plan upload). An eval can't run them on frozen inputs without editing them.
- The reviewer is the exception: `reviewer.sh` fetches inputs, the recipe works only on files, and the script posts the review ([workflows#42](https://github.com/flok-ai/workflows/issues/42)).
- Every step mounts the shared `agent-scripts` ConfigMap, so an agent can read scripts of other steps. Recipes are already mounted one per pod.
- [ADR-010](./010-agent-images.md) planned role images in agent-images that differ only in skills, with recipes mounted by the workflow and no goose config in the image. Since agent-base 0.6.0 the image carries goose defaults and the provider allowlist. This ADR moves role images to workflows as step images.

## Decision

> [!IMPORTANT]
> **agent-images holds the toolchain. workflows holds everything a step does and builds one image per step. Inside a step, setup, work, handoff and post are separate phases, and only work runs the agent. Evals run the work phase of the same image.**

### Vocabulary

**Workflow > step > phase.** A step is one agent role in one pod: planner, coder, reviewer, coder-fix. A phase is a stretch of work inside a step.

| Phase | Runs | Does |
|---|---|---|
| **setup** | Before work | Deterministic. Turns the step's inputs into a ready `/workspace`, e.g. `issue.json` from `gh issue view`, a checkout. Runs in production too. |
| **work** | After setup succeeds | Usually an agent. Works on `/workspace`. |
| **handoff** | Only if work succeeds | Moves outputs out of the pod: forge operations (PR, review, comment) and flok operations (artifact upload), from files written in work. Deterministic where possible. |
| **post** | Always: success, failure, SIGTERM | Step reporting (`report-step.ts` today). Same semantics as `post` in GitHub Actions. |

- **Inputs and outputs are data, not phases.** Inputs: issue, plan, PR URL, repository and SHA. Outputs: files and commits.
- **A step has the phases it needs.** Four is the common case, not a rule.
- **"Handoff"** follows [ADR-005](./005-state-and-artifacts.md): state crosses agent boundaries only by explicit handoff.
- **"Phase"** overlaps with Argo's node `phase` field. flok users never see Argo. Where the field is meant, docs say "Argo node phase".
- **Entrypoint:** each step image has a `<step>-entrypoint` (e.g. `reviewer-entrypoint`) with the phases as subcommands. The existing `agent-entrypoint` (credentials, Git identity, signing) wraps it.

### What the work phase may do

The test: can an eval swap the destination without changing the instructions?

| Operation | In work? | Why |
|---|---|---|
| Files in `/workspace`, tests, lint, builds, local commits | Yes | Nothing leaves the pod |
| Reads: dependency installs, `gh` or the web for more context | Yes | Live reads add noise; that's the nature of evals |
| `git push`, `git fetch` | Yes | Any remote works; an eval gives a local bare repository as `origin`. Pushing as it goes keeps progress on a timeout |
| The step's defined inputs (issue, plan, checkout, PR diff) | No, setup | An eval must be able to freeze them |
| PR, review, comment, artifact upload | No, handoff | They need the GitHub or platform-services API, which an eval can't redirect |

Recipes carry no environment switch ("if a remote is set, push"). The eval would measure a different agent, and production would carry an eval branch.

### Ownership

| Repository | Owns |
|---|---|
| agent-images | The toolchain: goose, Node, Python, `gh`, `git`, `jq`; `agent-entrypoint`; goose defaults (provider, mode, telemetry) as image `ENV`; the provider allowlist of Vercel model IDs and `is-model-allowed`. Tools that several steps or most target repositories need. |
| workflows | Each step's recipe, entrypoint and scripts; the step images; the step contract; the WorkflowTemplates that wire steps together; models and turn caps. Tools only one step needs go in that step's image. |
| evals | Cases, answer keys, scoring. It takes a step image and the contract at the same workflows commit, and runs the work phase. |

The provider allowlist stays in agent-images: models are chosen in workflows, but any choice is a Vercel model ID. A model missing from the allowlist should fail loudly ([agent-images#37](https://github.com/flok-ai/agent-images/issues/37)).

### Step images

- **One image per step,** built in workflows `FROM agent-base`, containing only that step's recipe and scripts, plus scripts shared by all steps.
- **Why per step:** an agent shouldn't find on local disk how another step works, e.g. the coder reading how the reviewer grades. workflows is a public repository, so a determined agent could still look the recipes up. An agent working on its assigned task doesn't go looking.
- **One version axis.** The step image is built from one workflows commit and one agent-base tag, so its tag identifies recipe, scripts and toolchain together.
- **Run-time choices stay outside the image:** model, turn cap and credentials are environment variables, as today.

### Step contract

- Each step's interface is described in a **contract**, in YAML: inputs, parameters, outputs, outcome (success rule, exit codes), phases and guarantees. It covers behaviour, so it's more than a schema.
- The contract lives in workflows, versioned with the step. Evals and CI read it at the same commit as the image.
- Layout, file name and level of detail are left to the workflows repository. It starts loose.

### Evals

- Evals run only the work phase of a step image, on frozen inputs, with Docker Compose. No Argo, no recipe copies.
- Production and evals run the same recipe. Nothing in it tells the model it is being tested.
- Eval containers have no GitHub credentials, so `gh` reads during work fail and the agent continues with `/workspace`.

### Versions and local trials

- **Kept results use immutable refs:** a release or commit tag for anything compared against later or cited.
- **Local trials are unrestricted.** While trying things out, the human developer builds step images locally, with any tag and the native architecture, and evals runs them without a registry. The line is drawn when an image leaves the laptop or an eval is trusted to measure what it should.

### Target design

As above. The step contract may grow machine checks where something breaks.

### MVP / POC scope

Built today, before this decision:

- One image, `agent-base:0.6.0`, for every agent step. Goose defaults are baked in as `ENV` since 0.6.0.
- Recipes and scripts reach pods as ConfigMaps from workflows.
- Only the reviewer separates setup, work and handoff (`reviewer.sh`). The planner, coder and coder-fix fetch inputs and deliver results from their recipes.
- The evals repository runs `agent-base` with the reviewer recipe fetched from workflows, and copies the command line and success rule.

Not built yet: step images, `<step>-entrypoint`, the contract, and moving setup and handoff out of the planner, coder and coder-fix recipes.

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
| workflows needs an image build pipeline and registry push | A new place in the supply chain. Pushes follow the existing release boundary: the human developer approves registry pushes. |
| More images to keep | A base image fix means rebuilding every step image. |
| Recipes must be refactored | Setup and handoff move out of the planner, coder and coder-fix recipes. |
| Recipes stay readable on GitHub | Per-step images remove the local shortcut, not access. |

## Open

- The contract's layout and detail, and where the per-step Dockerfiles live: left to the workflows repository.
- Several versions of a workflow on the cluster at once: deferred. A template suffixed with the commit SHA is the sketch; clean-up is [workflows#75](https://github.com/flok-ai/workflows/issues/75).
- How the image build pipeline and retention work.

## Verification

- The reviewer runs as a step image on the cluster, and the evals repository runs the work phase of the same image tag, without copying the command line or the success rule.
