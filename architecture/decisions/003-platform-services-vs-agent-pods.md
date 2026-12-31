# ADR-003: Platform services vs. agent pods — trust split

- **Status:** Accepted — built: initial release (2026-11-11), token broker (2026-11-20), ServiceAccount caller authentication (2026-11-29)
- **Date:** 2026-10-21 (decisions from 2026-10-10)
- **Context:** Cloud tier (Level 2, K8s). See [ADR-002](./002-isolation-levels.md).

## Context

- Agent pods run untrusted, model-driven code. Legitimate outbound traffic: GitHub (push, forge API), platform services (artifact authorization, step status), Azure Blob Storage (artifact transfers using SAS URLs), the LLM gateway.
- Platform services (workflow service, artifact service, token broker) are authored by the platform team and need cloud resources: database, Blob Storage, Key Vault.
- Distinct Secret mounts do not require a namespace per role. Anyone authorized to create pods in a namespace can mount its Secrets, so trusted controllers choose mounts; agents must have neither Secret-read permissions nor permissions to create/modify workloads ([Kubernetes Secret access](https://kubernetes.io/docs/concepts/configuration/secret/#information-security-for-secrets)).

## Decision

| | Platform services | Agent pods |
|---|---|---|
| Examples | workflow service, artifact service, token broker, Argo | planner, coder, reviewer, open-PR step |
| Trust | trusted | untrusted |
| Cloud identity | workload identity → PostgreSQL, Blob, Key Vault | **none**, except read access to the long-lived secrets the pod needs (below) |
| GitHub | broker holds the App key | short-lived token from the broker ([ADR-012](./012-agent-identity-commits-vs-github-tokens.md)) |
| Kubernetes | normal | no API access; projected ServiceAccount tokens, audiences `token-broker` and `platform-services`; planner, coder and reviewer also carry the workload identity token (below) |
| Platform services | — | projected ServiceAccount token, audience `platform-services` (below) |

- **One `agents` namespace, one ServiceAccount per role.** ServiceAccount = role, pod = run.
- Namespaces: `argo`, `platform` (workflow + artifact service), `github-broker`, `agents`. Namespaces stay free for tenancy (per team or client) later.
- Agents request artifact access and report status **through platform services**. The artifact service validates the pod's token, finds its run and step, checks the permission for the specific artifact, then issues a scoped Blob SAS URL. Pods upload/download artifact bytes directly to/from Azure Storage; the artifact service does not stream them.
- `automountServiceAccountToken: false` on agent pods; only the Argo controller may create pods in `agents`.

Detail: [token-broker.md](../reference/token-broker.md).

### Agent → platform services: ServiceAccount tokens

Agents authenticate to platform services with a **projected Kubernetes ServiceAccount token**, audience `platform-services`, validated with TokenReview as the broker does. The role comes from the ServiceAccount, the run from the pod's Workflow owner reference, and each pod gets its own step record. Detail: [ADR-017](./017-serviceaccount-caller-authentication.md), which supersedes the HMAC tokens of [ADR-016](./016-hmac-caller-authentication.md).

Separate from the broker's token, which is audience `token-broker` only.

<a id="exception-workload-identity-for-the-commit-signing-key"></a>

### Workload identity for long-lived secrets

Added 2026-11-05 for the commit-signing key, generalized 2026-11-07. Granular, secret-scoped permissions in infrastructure code replace blanket denial.

Agent pods read the long-lived secrets they need directly from Key Vault. The Key Vault CSI driver mounts them using a workload identity per role.

- **Only secrets the pod needs anyway**, for example the AI gateway key and the commit-signing key.
- **One managed identity per role**, federated only to that role's ServiceAccount.
- **One `Key Vault Secrets User` grant per secret**, at secret scope. No vault-scope grants, no other roles.
- **IMDS stays blocked** in `agents`, unchanged.

| Role | Secrets (initial release) |
|---|---|
| planner | AI gateway key |
| coder | AI gateway key, commit-signing key |
| reviewer | AI gateway key (since 2026-11-29) |
| `foreman` | AI gateway key (since 2026-12-17), for the issue TL;DR |
| `run-reporter` | AI gateway key (since 2026-12-17), for the pull request TL;DR |

The `foreman` and `run-reporter` are trusted steps, not agent pods, and use the same pattern for their one model call: `foreman-mi` and `run-reporter-mi`, each allowed to read only the AI gateway key.

- **Why acceptable:** every delivery option places the secret in the pod. An identity that can read only those secrets adds no capability; a leaked workload identity token reaches only what the pod already holds.
- **Why not copies in Kubernetes Secrets:** manual or per-run copies in etcd, rotated by hand. The CSI mount reads the current value.
- **Why not the CSI add-on identity:** AKS attaches it to every node pool, and IMDS is blocked only in `agents`. Trusted pods in other namespaces could read the secrets.
- **Per-run credentials need no delivery.** Platform services and the broker identify each pod by its projected ServiceAccount token, so no per-run secret is created or mounted ([ADR-017](./017-serviceaccount-caller-authentication.md)).

GitHub access no longer needs a long-lived secret: the broker issues per-role tokens. The shared PAT the initial release used was retired on 2026-11-20.

### Target design

As above.

### MVP / POC scope

Built for the initial release (2026-11-11). See the [credential flow](../reference/credential-flow.md).

- `agents` namespace, one ServiceAccount per role; planner, coder and reviewer run as separate pods (reviewer since 2026-11-29). The `coder-fix` step runs as the coder.
- Agent → platform services: projected ServiceAccount tokens, one step record per pod ([ADR-017](./017-serviceaccount-caller-authentication.md), built 2026-11-29). HMAC step tokens ([ADR-016](./016-hmac-caller-authentication.md)) were used until then.
- Long-lived secrets by workload identity and CSI, one secret-scoped grant each: planner and reviewer read the AI gateway key; coder also the GPG key.
- GitHub tokens per pod from the [token broker](../reference/token-broker.md) (2026-11-20), replacing the temporary shared PAT.

### The pod is the boundary

Added 2026-12-31. "Untrusted" describes what runs in an agent pod, not a reason to isolate further inside it.

- The disposable pod and its per-role credentials are the boundary. Agents run code, including code they wrote, in their own pod.
- A risk is judged by what it lets a run reach beyond that boundary.
- **Why:** what a pod holds is already limited, for example to a one-repository token that expires and a budget-capped gateway key. The isolation is there so agents can run unattended and do better work: run code, try things, prove out an approach. Separating a pod from its own credentials adds steps and takes that away.
- **Accepted:** code in a pod can use what the pod holds, and with no egress firewall ([ADR-002](./002-isolation-levels.md)) can send it elsewhere.

Summary: [principles](../00-principles.md).

## Alternatives considered

| Option | Why not |
|---|---|
| Namespace per role solely to separate Secret mounts | Not required when trusted controllers select mounts and agents cannot read Secrets or create/modify workloads. |
| Workload identity for agent pods | Gives untrusted code cloud access it does not need. Exception: read access to the long-lived secrets the pod needs (above). |

## Consequences

**Positive**

- Agent pods have no storage account keys and no cloud identity beyond reading the long-lived secrets the pod needs. Their Blob access uses artifact-scoped SAS URLs issued by the artifact service.
- Role-based scoping without per-role Secrets.

**Accepted trade-offs**

| Trade-off | Notes |
|---|---|
| Shared `agents` namespace | Anyone allowed to create pods there could pick any role's ServiceAccount. Mitigated by RBAC: only the Argo controller creates pods. |
| Every agent capability needs a platform service | Artifact authorization, status, tokens — all mediated. Artifact bytes transfer directly to/from Blob Storage. More services to build. |

## Decision log

| Date | Clarification | Reasoning |
|---|---|---|
| 2026-12-31 | The pod and its per-role credentials are the boundary; no further isolation inside it to hide a pod's own credentials | Agents kept proposing extra containers and steps for that. [The pod is the boundary](#the-pod-is-the-boundary). |
| 2026-12-17 | `foreman` and `run-reporter` read the AI gateway key through their own workload identities | One TL;DR call each, no tools, length-capped output. Same secret-scoped pattern as the agent roles ([Workload identity for long-lived secrets](#workload-identity-for-long-lived-secrets)). |
| 2026-12-15 | Trusted workflow steps (`foreman`, `run-reporter`) get read-only GitHub tokens from the broker | The trust split is unchanged: they run only flok's own code, and the foreman is still the only role that creates runs. [ADR-012](./012-agent-identity-commits-vs-github-tokens.md#trusted-workflow-steps-read-github-through-the-broker). |
| 2026-11-29 | Agent → platform services: ServiceAccount tokens replace HMAC step tokens | [ADR-017](./017-serviceaccount-caller-authentication.md): no credential reuse between pods, one step record per pod; `foreman` no longer delivers per-run Secrets. Planner and coder no longer hold a PAT (broker since 2026-11-20). |
| 2026-11-07 | Generalize the exception: planner and coder read the long-lived secrets they need (AI gateway key, PAT, signing key) through workload identity, one secret-scoped grant each | Same reasoning as the signing key: the secret is in the pod regardless. Simpler than copying values into Kubernetes Secrets. Granular grants in infrastructure code instead of blanket denial. |
| 2026-11-05 | Committing roles get a workload identity that can read only the signing key | Signing grants no access; the key is in the pod regardless. The CSI add-on identity would expose the key to every node pool. |
| 2026-10-24 | Secret mounts do not inherently require namespaces per role | Access depends on API permissions and control of pod creation/mounts, not on the mere presence of Secrets in a shared namespace. |

## Open

- **Unverified:** default ServiceAccount token lifetime on AKS may be extended for compatibility. Not relied on — automount off, dedicated projected token.
