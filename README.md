# flok

**Unsupervised coding agents in the cloud.** [flok](https://github.com/flok-ai) takes a scoped GitHub issue to a reviewed pull request — with real isolation boundaries, agents with their own identity, and an enforced multi-agent workflow. Built in public; this repo is its design and context layer.

![Two modes: an interactive session on my laptop writes scoped issues to GitHub; unsupervised agents in the cloud pull issues and open pull requests](./images/two-modes.svg)

**Pair & delegate.** Architecture and scoping stay interactive — me and a coding agent, on my laptop. Implementation runs headless in the cloud, one pod per agent step. GitHub issues are the handoff.

**100% open source.** Most open source agent tools run on a developer's laptop as wrappers around Codex or Claude Code, and the scalable ones keep key parts closed. flok is cloud-native and fully open: every component, from the infrastructure to the token broker, is in the open.

## What's here

This repo is where I design the platform and scope work. The components are built in their own repositories, where agents pick up the scoped tickets — without context from here, so a badly scoped ticket shows up as a failure.

- [Architecture](./architecture/) — how the platform works: use case, architecture, requirements, workflow
- [Decisions](./architecture/decisions/) — ADRs, one decision per file, target design vs. what the POC builds

### Components

Each component is built, versioned and deployed on its own.

| Repository | What it does |
|---|---|
| [agent-images](https://github.com/flok-ai/agent-images) | `agent-base` image: goose, runtime entrypoint, credential and signing setup |
| [github-broker](https://github.com/flok-ai/github-broker) | Just-in-time GitHub tokens, scoped to an agent's role and one repository |
| [infrastructure](https://github.com/flok-ai/infrastructure) | Terraform for Azure: AKS, workload identities, Key Vault, storage, PostgreSQL |
| [platform-services](https://github.com/flok-ai/platform-services) | Runs, pod authentication with ServiceAccount tokens, and the artifact API |
| [workflows](https://github.com/flok-ai/workflows) | Argo workflows, and one image per step with its recipe and scripts |

> [!IMPORTANT]
> This is _not_ a reference architecture. It's a portfolio piece and proof of concept I'm building out in public to share my learnings – and to put my money where my mouth is. Although a POC, I'm still applying 10+ years of cloud engineering experience to set up enough guardrails and enforced security boundaries that I will let agents work unsupervised for me.
>
> For most individuals this setup is overkill. For most organizations, however, as a former enterprise architect, I consider this to be _minimum_ due diligence.

## Project Status

- **Design** — [principles](./architecture/00-principles.md) and [ADR-001 – 021](./architecture/decisions/) accepted
- **Dev container agent** — working: own GitHub account, GPG-signed commits, unattended runs after a confirmed read-back ([ADR-001](./architecture/decisions/001-dev-container-agent-identity.md))
- **goose in a container** — working with `docker run`: issue in, PR out
- **Cloud platform on AKS** — [cluster deployed](https://github.com/flok-ai/infrastructure), Argo Workflows installed, agent secrets from Key Vault through workload identity
- **Platform services** — [deployed in the cluster](https://github.com/flok-ai/platform-services): create a run, pod authentication with ServiceAccount tokens (one credential per pod), artifact API with SAS URLs, Entra authentication to PostgreSQL
- **Workflow** — [`foreman → planner → coder → reviewer`](https://github.com/flok-ai/workflows) runs end to end with `argo submit`: issue in, signed and reviewed PR out. If the reviewer requests changes, one `coder-fix` round runs. Each step runs its own image, and a branch can be previewed next to production.
- **Run data** — each step reports its timing, token usage, cost and transcript to platform services; an exit handler reports the run's status, duration, PR and failures.
- **Run viewer** — a read-only view of runs, steps, transcripts and cost in platform services, with GitHub sign-in ([ADR-018](./architecture/decisions/018-human-sign-in-to-the-run-viewer.md)). Reached with `kubectl port-forward` for now.
- **Evals** — first end-to-end eval run by hand (2026-12-02): one task on a frozen copy of a real repository, graded by hidden tests. Step evals for the reviewer run its step image on frozen inputs.
- **GitHub token broker** — [in use by the workflow](https://github.com/flok-ai/github-broker): each agent pod gets a just-in-time GitHub token scoped to its role and one repository. PRs are opened by the GitHub App; commits stay signed by the agent. No shared GitHub token is in use.

### Milestones

- [x] **Initial release** (2026-11-11) — one issue end to end in the cluster: a planner writes a plan, a coder implements it and opens a signed PR, I review and merge.
- [x] **Just-in-time credentials** (2026-11-20) — every component runs on short-lived, scoped credentials; the shared GitHub token is retired.
- [x] **Demo-able** (2026-12-08) — reviewer step, run data, a first eval and a read-only run viewer ([#35](https://github.com/flok-ai/flok/issues/35)).

#### Current priorities

- **Now:** measured quality: evals and a scorecard ([milestone 3](https://github.com/flok-ai/flok/issues/58)).
- **Later:** webhook trigger, review loops beyond one fix round, skills baked into the step images.

### Example workflow run

To save cost, the Kubernetes cluster doesn't run full time, so a webhook trigger isn't practical yet. Runs are submitted by hand instead.

This is Argo's output for a run on 2026-12-04, when the workflow was still called `initial-release` and steps had no images of their own: issue [flok-ai/infrastructure#47](https://github.com/flok-ai/infrastructure/issues/47) to [pull request #65](https://github.com/flok-ai/infrastructure/pull/65).

```text
Name:                initial-release-bf6qb
Namespace:           agents
ServiceAccount:      planner
Status:              Succeeded
Conditions:
 PodRunning          False
 Completed           True
Created:             Fri Dec 04 17:39:46 +0100 (12 minutes ago)
Started:             Fri Dec 04 17:39:46 +0100 (12 minutes ago)
Finished:            Fri Dec 04 17:51:58 +0100 (1 second ago)
Duration:            12 minutes 12 seconds
Progress:            5/5
ResourcesDuration:   22m7s*(100Mi memory),2m8s*(1 cpu)
Parameters:
  acr:               aisdlctb1fcr.azurecr.io
  repository:        flok-ai/infrastructure
  issue:             47
  planner_model:     openai/gpt-5.2-codex
  coder_model:       openai/gpt-5.2-codex
  reviewer_model:    openai/gpt-5.2-codex
  coder_fix_model:   openai/gpt-5.2-codex
Output Parameters:
  pr-url:            https://github.com/flok-ai/infrastructure/pull/65

STEP                             TEMPLATE                   PODNAME                                       DURATION  MESSAGE
 ✔ initial-release-bf6qb         initial-release
 ├───✔ foreman                   foreman/foreman            initial-release-bf6qb-foreman-1115979559      12s
 ├───✔ planner                   planner                    initial-release-bf6qb-planner-1846833548      2m
 ├───✔ coder                     coder                      initial-release-bf6qb-coder-831089454         7m
 ├───✔ reviewer                  reviewer                   initial-release-bf6qb-reviewer-870429893      40s
 └───○ coder-fix                 coder-fix                                                                          when 'approve == changes_requested' evaluated false

 ✔ initial-release-bf6qb.onExit  report-run
 └───✔ run-reporter              run-reporter/run-reporter  initial-release-bf6qb-run-reporter-613204215  4s
```

The reviewer approved, so the `coder-fix` step was skipped. After the last step, the exit handler reports the run's outcome to platform services.

The workflow itself is still early and bare-bones. So far, the work has gone into the foundations: security first, cloud-native and built to scale.

## What's New?

### 2026-12-31

**Changed**

- **One image per step.** Recipes and scripts are baked into each step image, and only the work phase runs the agent, so an eval can run exactly what production runs ([ADR-021](./architecture/decisions/021-step-composition.md)).
- **Principles written down.** The disposable pod and its per-role credentials are the boundary; inside it, agents run code freely ([principles](./architecture/00-principles.md)).

**Added**

- **Branch previews.** A branch's workflow deploys next to production.

### 2026-12-08

**Added**

- **Run viewer.** Runs, steps, transcripts and cost per step, read-only, behind GitHub sign-in. Reached with `kubectl port-forward`; no public URL yet.

**Fixed**

- **Prompt caching for Claude models.** Claude runs through the AI gateway were billed at the uncached price. A custom goose provider now turns on the gateway's caching. In the verification run, the planner read 89% and the coder 95% of their input from cache ([workflows#38](https://github.com/flok-ai/workflows/issues/38)).

### 2026-12-02

**Added**

- **Reviewer step** (2026-11-29). A reviewer agent reads the plan and the PR and posts a comment review with a verdict. If it requests changes, the coder gets one fix round, without a second review. It can only comment: the GitHub App can't approve a PR it opened itself.
- **Run data** (2026-11-30). Each step reports its timing, exit code, token usage and cost, and uploads its session transcript. An exit handler reports the run's status, duration, PR and failures. A failed precondition or a time limit is recorded as its own cause, so a system failure isn't counted against the agent.

**Validated**

- **First eval, by hand.** One task on a frozen copy of a real repository, graded by hidden tests: pass, in about 3 minutes, for $0.15.

**Changed**

- **Loosened the `main` rules one step.** Agents could neither push nor merge to `main`; now a pull request with one approval can be merged. The gap this opens is documented in [GitHub configuration](./architecture/reference/github-configuration.md#controls).

**Learned**

- **The coder didn't run its tests, and the reviewer approved anyway.** The hidden tests confirmed the code was right; the approval alone was no evidence of that.

### 2026-11-29

**Changed**

- **No shared credentials between pods.** Agent pods authenticate to platform services with their own Kubernetes ServiceAccount token, as they already do with the token broker, instead of HMAC step tokens. Every pod gets its own credential and its own step record, so a second coder pod in a fix round never reuses the first one's. The `foreman` step only registers the run; it no longer hands out secrets. See [ADR-017](./architecture/decisions/017-serviceaccount-caller-authentication.md) and the [credential flow](./architecture/reference/credential-flow.md).

**Learned**

- **Argo keeps Workflow labels as flat keys.** An expression reading the `workflow-template` label stayed unresolved, and the first run after the switch failed at `foreman`. The workflow type is now written into each template.

### 2026-11-20

**Changed**

- **Renamed to flok** — like a flock of geese: every agent runs goose. The repositories moved to the [flok-ai](https://github.com/flok-ai) organization, and pull requests are now opened by `flok-ai[bot]`.
- **Open source licenses:** components under AGPL-3.0-only, docs and diagrams under CC BY-SA 4.0, with attribution required (see [License](#license)). Releases [v0.1.0](https://github.com/flok-ai/flok/releases/tag/v0.1.0) (the POC, MIT) and [v0.2.0](https://github.com/flok-ai/flok/releases/tag/v0.2.0) (relicensed) pin each component.
- **Submodules removed:** each component is built, versioned and deployed on its own; see [Components](#components).

**Milestone**

- **Every component runs with just-in-time credentials.** Agent pods get their GitHub token from the broker at startup, scoped to their role and one repository and valid for an hour. The shared GitHub token is revoked and removed from the cluster and its Key Vault grants. The first run without it opened a PR as the GitHub App, with a **Verified** commit and green CI.

**Validated**

- **Infrastructure access re-checked, nothing left unverified.** Every workload identity holds only the secret-scoped grants it needs, nothing inherited. A pod can't mount another identity's secrets, agent pods still can't reach the cloud metadata endpoint, and logs stay within budget. See the [verification log](https://github.com/flok-ai/infrastructure/blob/main/docs/verification-log.md).

**Learned**

- **A bare registry name pulls from Docker Hub.** `aisdlc…cr` instead of `aisdlc…cr.azurecr.io` made the planner wait for an image that doesn't exist until its deadline. `make submit` now rejects it up front.

### 2026-11-18

**Validated**

- **GitHub token broker works in the cluster.** A pod presents its own Kubernetes token and gets a GitHub token that lasts an hour, limited to its role and one repository. The planner's push was denied, the coder's succeeded, and every wrong caller was refused: missing assignment, wrong role, wrong token audience, or a request trying to choose its own repository. No token reached the logs. See the [token broker reference](./architecture/reference/token-broker.md).

**Learned**

- **A GitHub App has two IDs that are easy to mix up.** The App ID comes from the App's own settings page; the installation ID belongs to the App's installation on a repository. With the wrong one, GitHub answers "Integration not found", and because the broker deliberately hides upstream errors, finding it took a direct call to GitHub.

### 2026-11-11

**Milestone**

- **Initial release works end to end.** One `argo submit` with a repository and issue number: a trusted `foreman` step creates the run, a planner writes and uploads a plan, a coder implements it and opens a signed PR. The first agent PR took under 2.5 minutes, showed **Verified** on GitHub, and I merged it.

**Decided**

- **Agents transfer artifacts themselves**, with `curl` commands in their instructions, rather than through wrapper code. Accepted trade-off: the model can read its own short-lived step token. The pod already holds stronger credentials, so hiding it would have added code without adding protection.
- **Agent instructions live in the workflows repo** next to the templates, for now. A practical choice for this release, not an architecture decision.

**Learned**

- `goose run` exits successfully even when the model call fails. Each step now checks that its result exists: an uploaded plan, an opened PR.
- Argo copies the agent container's volume mounts, including secrets, into its own helper container. The templates remove those copies.

### 2026-11-10

**Added**

- **Platform services deployed on AKS**: HMAC step tokens, creating a run, and a workload identity token for PostgreSQL. Migrations run at startup as the service's own identity. Verified from an agent pod: create a run, upload a plan, download it.
- **Agent image entrypoint**: loads the secrets mounted from Key Vault and sets up the Git identity and commit signing.

**Decided**

- **Agents read the long-lived secrets they need** through workload identity, one secret-scoped grant each. Replaces the signing-key-only exception. See [ADR-003](./architecture/decisions/003-platform-services-vs-agent-pods.md#workload-identity-for-long-lived-secrets).
- **Step tokens expire after 15 minutes** as a cost cap: a slow run fails rather than keeps spending.

### 2026-11-05

**Decided**

- **Initial release scope:** one issue end to end in the cluster. Start a run with the Argo CLI; a planner writes a plan, a coder implements it and opens a PR, and I review and merge. No reviewer step yet.
- **HMAC tokens for platform services**, reusing my Tally Split implementation, so callers work without a cluster. Kubernetes ServiceAccount authentication is deferred. See [ADR-016](./architecture/decisions/016-hmac-caller-authentication.md).
- **One exception to "agents have no cloud identity":** the coder can read only its commit-signing key from Key Vault. See [ADR-003](./architecture/decisions/003-platform-services-vs-agent-pods.md#exception-workload-identity-for-the-commit-signing-key).
- **Shared agent instructions** now prefer the smallest implementation that meets the acceptance criteria, after agents kept proposing production-grade machinery for a POC.

**Added**

- **Argo Workflows installed** on AKS with Helm. See [Infrastructure](https://github.com/flok-ai/infrastructure).
- **Trusted `foreman` step:** its own identity and RBAC to create a run and hand each agent step a scoped token. Platform services consolidated into one identity.
- **Key Vault secrets created** by script: platform-service tokens and the agent's GPG signing key.

### 2026-11-04

**Validated**

- **Artifact SAS URLs** signed with user delegation keys, no storage account keys. Upload, download and overwrite work against Azure; wrong permissions and other containers return 403. See [ADR-015](./architecture/decisions/015-sas-signing-and-local-identity.md).

### 2026-11-01

**Added**

- **Artifact API** in [Platform services](https://github.com/flok-ai/platform-services): register, upload and download artifacts through scoped SAS URLs, backed by PostgreSQL. Plus logging, a readiness endpoint and an API docs site.

**Changed**

- Removed an unneeded service layer from platform services in favor of explicit guards and plain functions.

### 2026-10-27

**Added**

- **Cost control:** GitHub workflow stops AKS and PostgreSQL manually and daily at 8pm.

### 2026-10-25

**Decided**

- **Commit signing:** native Git with GPG, one key per agent role. See [ADR-014](./architecture/decisions/014-commit-signing.md).

**Added**

- [GitHub token broker](https://github.com/flok-ai/github-broker) bootstrapped, and the [workflows](https://github.com/flok-ai/workflows) repo created.

**Validated**

- **Agent pod restrictions:** agent pods can't reach the cloud metadata endpoint (IMDS), and privileged pods such as `hostNetwork` are rejected.

### 2026-10-22

**Added**

- **Azure infrastructure deployed:** AKS cluster, networking, shared services and workload identities. See [Infrastructure](https://github.com/flok-ai/infrastructure).
- **Agent base image built:** Goose on Debian, with Python and Node, running as a non-root user. AMD64 build and offline smoke checks passed. See [Agent images](https://github.com/flok-ai/agent-images).

**Decided**

- Use GitHub CLI for GitHub operations and keep Goose a light wrapper around capable models, prioritizing API-token cost efficiency. See [Image ADRs](https://github.com/flok-ai/agent-images/tree/main/architecture/decisions).

### 2026-10-20

**Design**

- Established the platform architecture and ADRs covering isolation, Argo orchestration, agent identity, credentials and completion gates. See [Architecture](./architecture/).

**Validated**

- Dev container agents commit under their own GitHub identity with GPG signatures. See [ADR-001](./architecture/decisions/001-dev-container-agent-identity.md)

## Resources

Inspired by

- [Build Systems, Not Code - Angie Jones, Agentic AI Foundation](https://www.youtube.com/watch?v=ZD9-4fW2HhM) AI Engineer, YouTube, 25 June 2026
- [Building an Autonomous Engineering Org - Angie Jones, Agentic AI Foundation](https://youtu.be/whue9_YquGA?si=7K0xn9DqN3oSDtUT) – AI Engineer, YouTube, 28 June 2026
- [Agents Without Code: Skills, YAML, and Filesystems Replaced Python — Philipp Schmid, Google DeepMind](https://www.youtube.com/watch?v=fjF8EKnxKCU) – AI Engineer, YouTube, 28 June 2026
- [Why Software Factories Fail – Dex Horthy, Human Layer](https://www.youtube.com/watch?v=Ib5GBkD555M)  AI Engineer, YouTube, 23 July 2026
- [The State of AI in Software Development: Data from 400+ Orgs — Justin Reock, DX](https://www.youtube.com/watch?v=Se8jHLliLXE) – AI Engineer, YouTube, 30 Sept. 2026.
- [12 Factor Agents - Principles for building reliable LLM applications](https://github.com/humanlayer/12-factor-agents) Human Layer, 2025.

## License

Docs, architecture decision records and diagrams in this repository are licensed under [CC BY-SA 4.0](./LICENSE); scripts under AGPL-3.0-only (see [REUSE.toml](./REUSE.toml)). The flok components are AGPL-3.0-only in their own repositories. Reuse requires attribution as described in [NOTICE](./NOTICE); GitHub's "Cite this repository" uses [CITATION.cff](./CITATION.cff).
