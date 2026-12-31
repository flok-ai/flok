# Credential flow — one run, end to end

Who creates each credential, where it lives, and which pod may hold it, for one run of the `factory-v1` workflow: `argo submit` → `foreman` → planner → coder → reviewer → `coder-fix` (only if the reviewer requests changes) → exit handler. Each agent step runs its own image and, around the agent, deterministic setup and handoff phases ([ADR-021](../decisions/021-step-composition.md)). Checked against [flok-ai/workflows](https://github.com/flok-ai/workflows) on 2026-12-31.

- **No shared credentials between pods.** Every pod proves who it is with its own projected Kubernetes ServiceAccount token: audience `platform-services` for platform services ([ADR-017](../decisions/017-serviceaccount-caller-authentication.md)), audience `token-broker` for the [GitHub token broker](./token-broker.md). Neither service accepts the other's token.
- **Only trusted steps create and close runs.** Platform services accept run creation only from the `foreman` ServiceAccount and the run report only from the `run-reporter` ServiceAccount (the exit handler), and agent calls only from pods whose Workflow already has a run.
- **Long-lived secrets arrive only by mount**, for agent pods and for the `foreman` and `run-reporter` steps. Key Vault values arrive through the CSI driver under the pod's own workload identity, one secret-scoped grant each ([ADR-003](../decisions/003-platform-services-vs-agent-pods.md#workload-identity-for-long-lived-secrets)).
- **Artifact bytes go directly to Blob Storage** with short-lived, one-blob SAS URLs. Platform services sign them with a user delegation key and never hold a storage account key ([ADR-015](../decisions/015-sas-signing-and-local-identity.md)).
- **Credentials stay out of Argo's helper containers.** `init` and `wait` get neither the workload identity token, the projected tokens nor the mounted secrets. The planner's own `setup` init container gets the broker token only, to check for a task branch and clone.

## Sequence

```mermaid
sequenceDiagram
  autonumber
  box rgb(232,241,253) Human
    participant H as 👤 Laptop
  end
  box rgb(243,244,246) Trusted platform
    participant K as ☸️ Kubernetes (Argo, kubelet, CSI, API)
    participant F as ⚙️ foreman step
    participant X as ⚙️ run-reporter (exit handler)
    participant S as Platform services
    participant T as 🎟️ Token broker
  end
  box rgb(244,252,232) agents namespace (untrusted)
    participant P as 🪿 Planner
    participant C as 🪿 Coder
    participant R as 🪿 Reviewer
  end
  box rgb(243,244,246) Azure
    participant V as 🔐 Key Vault
    participant B as 🗄️ Blob Storage
  end
  participant G as 🐙 GitHub
  participant L as 🧠 AI gateway

  rect rgb(232,241,253)
    Note over H,F: Start a run
    H->>K: argo submit (repository, issue) with own kube login
    K->>V: CSI as foreman-mi: read AI gateway key
    K->>F: mount AI gateway key, project tokens (platform-services, token-broker), main container only
    F->>T: exchange token-broker token
    T->>K: TokenReview, get pod: ServiceAccount foreman, flok-ai.com/repo annotation
    T-->>F: GitHub App token: contents read, issues read, one repository
    F->>G: read issue title and body (App token)
    F->>L: one model call, no tools: issue TL;DR (AI gateway key, EU inference)
    F->>S: POST /api/runs, Bearer projected token<br/>workflow type, repository, issue, models, issue title and TL;DR
    S->>K: TokenReview, get pod: ServiceAccount foreman, Workflow UID from owner reference
    Note over S: create the run, keyed by Workflow UID
    S-->>F: runId (no credentials)
  end

  rect rgb(244,252,232)
    Note over P,L: Planner pod
    Note over P: setup (init container, flok's code, broker token only)
    P->>T: exchange token-broker token
    T-->>P: GitHub App token: contents read, issues read, one repository
    P->>G: check for a task branch, clone, read issue (App token)
    K->>V: CSI as planner-mi: read AI gateway key
    K->>P: mount AI gateway key, project tokens (platform-services, token-broker)
    Note over P: main container, checkout mounted read-only
    P->>T: exchange token-broker token
    T->>K: TokenReview, get pod: ServiceAccount planner, flok-ai.com/repo annotation
    T-->>P: GitHub App token: contents read, issues read, one repository
    P->>L: work: model calls (AI gateway key)
    Note over P,S: handoff: upload the plan
    P->>S: POST /api/artifacts, Bearer platform-services token
    S->>K: TokenReview, get pod: run by Workflow UID, step record by node ID (created on first call)
    S->>B: get user delegation key (own workload identity)
    S-->>P: write SAS: one blob, 5 min
    P->>B: PUT plan (SAS)
    P->>S: report upload: size, sha256
  end

  rect rgb(244,252,232)
    Note over C,L: Coder pod
    K->>V: CSI as coder-mi: read AI gateway key, GPG key
    K->>C: mount AI gateway key, GPG key, project tokens
    C->>T: exchange token-broker token
    T-->>C: GitHub App token: contents write, pull requests write, issues read, one repository
    Note over C,S: setup: plan, issue, clone
    C->>S: list artifacts, GET /api/artifacts/ID/sas (Bearer platform-services token)
    S-->>C: read SAS: one blob, 5 min
    C->>B: GET plan (SAS), check size and sha256
    C->>L: work: model calls (AI gateway key)
    Note over C: sign commits locally (GPG, as julieio-goose)
    C->>G: handoff: push agent/ branch, gh pr create (App token, as flok-ai[bot])
  end

  rect rgb(244,252,232)
    Note over R,L: Reviewer pod
    K->>V: CSI as reviewer-mi: read AI gateway key
    K->>R: mount AI gateway key, project tokens
    R->>T: exchange token-broker token
    T-->>R: GitHub App token: contents read, pull requests write, issues read, one repository
    R->>S: GET /api/artifacts/ID/sas for the plan
    R->>B: GET plan (SAS)
    R->>G: setup: read issue and PR diff (App token)
    R->>L: work: model calls (AI gateway key)
    R->>G: handoff: comment review with verdict, attached to the reviewed commit
  end

  Note over C,R: Verdict changes_requested: one coder-fix pod runs as the coder,<br/>with its own tokens and step record. Its handoff pushes to the same branch and replies
  Note over P,S: Every agent pod, in post, also after a failure: upload its transcript (write SAS)<br/>and POST /api/steps/report (timing, exit code, token usage)

  rect rgb(243,244,246)
    Note over X,S: Exit handler, after the last step
    K->>V: CSI as run-reporter-mi: read AI gateway key
    K->>X: mount AI gateway key, project tokens (platform-services, token-broker)
    X->>T: exchange token-broker token
    T-->>X: GitHub App token: pull requests read, one repository
    X->>G: read pull request title and body (App token)
    X->>L: one model call, no tools: pull request TL;DR (AI gateway key, EU inference)
    X->>S: POST /api/runs/report: status, duration, PR URL, failures,<br/>pull request title and TL;DR
    S->>K: TokenReview, get pod: ServiceAccount run-reporter
  end

  rect rgb(232,241,253)
    Note over H,G: Review and cleanup
    H->>G: review and merge (own identity)
    K->>K: 1 hour after completion: TTL deletes the Workflow, garbage collection deletes its pods
  end
```

Platform services' own access, not shown above: TokenReview (cluster-wide) and `pods: get` in `agents`, the same pair as the broker; its workload identity is exchanged for Entra tokens to PostgreSQL and Blob Storage. It mounts no Key Vault secrets.

## Credentials

| Credential | Created by | Stored in | Held by | Scope | Lifetime |
|---|---|---|---|---|---|
| Projected token, audience `platform-services` | Kubernetes | Pod, `main` container | `foreman`, planner, coder, reviewer, `run-reporter` | Identifies one pod (ServiceAccount, pod UID) to platform services; role from the ServiceAccount | 10 minutes, refreshed by the kubelet |
| Projected token, audience `token-broker` | Kubernetes | Pod, `main` container; also the planner's `setup` container | `foreman`, planner, coder, reviewer, `run-reporter` | Identifies one pod to the broker | 10 minutes, refreshed by the kubelet |
| GitHub App installation token | Token broker | Pod memory | One pod | Its role's permissions on one allowlisted repository | 1 hour (GitHub) |
| GitHub App private key | Human | Key Vault, mounted by CSI | Token broker only | Mints installation tokens | Until rotated |
| Upload / download SAS | Platform services | Nowhere: response only | One agent pod | One blob, write or read | 5 minutes |
| AI gateway key | Human | Key Vault, mounted by CSI | `foreman`, planner, coder, reviewer, `run-reporter` | Model calls | Static |
| GPG private key | Human | Key Vault, mounted by CSI | `coder` and `coder-fix` pods only (both run as the coder) | Signs commits as `@julieio-goose`. Not a credential: it grants no access. | Key expiry |
| Workload identity token | Kubernetes, projected | Pod | `foreman`, planner, coder, reviewer, `run-reporter`, platform services, broker | Exchanged for its own managed identity's grants only | Auto-rotated |
| Argo executor token | Human, once | Kubernetes Secret | Argo's `init` and `wait` containers | Report step results | Static |
| Human Azure and kube login | Human | Laptop | Human | Cluster admin | Session |

Retired on 2026-11-29: the HMAC signing key, the per-step HMAC tokens and the platform-services admin token ([ADR-016](../decisions/016-hmac-caller-authentication.md), superseded). Their Key Vault secrets and `foreman`'s Key Vault access were removed in [infrastructure#54](https://github.com/flok-ai/infrastructure/issues/54). The shared GitHub PAT was retired on 2026-11-20.

## Isolation inside a pod

- **Workload identity token:** the pod annotation `azure.workload.identity/skip-containers: init;wait` keeps it out of Argo's helper containers; the planner also skips its `setup` container. `foreman` and `run-reporter` have their own identities since 2026-12-17 (`foreman-mi`, `run-reporter-mi`), each allowed to read only the AI gateway key.
- **Mounted secrets and projected tokens:** Argo copies every `main` volume mount into its `wait` container under `/mainctrfs`. A `podSpecPatch` in each template deletes the credential copies.
- **Kubernetes API:** no pod in the run gets a Kubernetes API token. `automountServiceAccountToken` is off; the projected tokens carry audiences that only platform services and the broker accept.
- **Between roles:** each pod mounts only its own CSI class. Planner and reviewer can't read the GPG key, and their GitHub tokens can't push.
- **Between pods of one role:** each pod has its own token and its own step record, so a second coder pod never reuses the first one's credential.

## Accepted trade-offs

- **The model can read every credential in its pod**: the projected tokens, the GitHub App token and the AI gateway key. The token is there for setup and handoff, which run in the same container as the agent. Recipes tell the agent not to call GitHub and never to print secrets; that is guidance, not enforcement. Why this is accepted: [principles](../00-principles.md).
- **Whoever submits a Workflow chooses its parameters** (repository, image registry, entrypoint). Accepted while only allowlisted repositories without outside triggers are used ([ADR-017](../decisions/017-serviceaccount-caller-authentication.md#accepted-trade-offs)).
- **Issue and pull request text reaches a model in the trusted steps.** The `foreman` and `run-reporter` send it to the gateway for the TL;DR. The call has no tools and its output is length-capped ([ADR-012](../decisions/012-agent-identity-commits-vs-github-tokens.md#consequences)).
- **SAS URLs and model output reach the step logs.** Logs stay in the cluster and disappear with the Workflow TTL.

## Target design

| Today | Target |
|---|---|
| `argo submit` by the human | GitHub webhook to the workflow service |
| One GPG key for `@julieio-goose` | One key per role ([ADR-014](../decisions/014-commit-signing.md)) |
| Argo templates and parameters chosen by the submitter | Declarative repository configuration; flok sets every Argo field ([flok#39](https://github.com/flok-ai/flok/issues/39)) |
