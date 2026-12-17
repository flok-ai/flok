# Token broker — just-in-time GitHub credentials for agent pods

> [!NOTE]
> **Built:** verified in the cluster on 2026-11-18, in use by every agent pod since 2026-11-20. Designed 2026-10-10. See [identity](./identity.md) and [02 · Architecture](../02-architecture.md).
>
> This page describes the **target design**. The build is a smaller MVP; where the two differ, see [Initial release](#initial-release).

A small platform service that issues each agent pod a short-lived GitHub installation token, downscoped to the pod's role and one repository. Agents never hold the GitHub App private key or a cloud identity.[^agent-secrets] For artifact transfers they receive scoped Blob SAS URLs from the artifact service ([ADR-005](../decisions/005-state-and-artifacts.md)).

## Why

- **Short-lived access issued on demand per agent step.** Avoid sharing a standing GitHub credential across runs; restrict each issuance to the assigned repository and role. This is the decisive lifecycle requirement behind accepting a long-lived App private key in the broker ([ADR-012](../decisions/012-agent-identity-commits-vs-github-tokens.md)).
- Agent pods run untrusted, model-driven code. They write to GitHub and transfer artifacts directly to/from Azure Storage using SAS URLs. In-cluster they call platform services for artifact authorization and step status. See [ADR-003](../decisions/003-platform-services-vs-agent-pods.md).
- Secret mounts can share the `agents` namespace when trusted controllers select them and agents cannot read Secrets through the API or create/modify workloads. Secret-per-role does not force namespace-per-role ([ADR-003](../decisions/003-platform-services-vs-agent-pods.md)).
- Pulling per-run tokens from a cloud vault (Key Vault, Secrets Manager, Secret Manager) fails two ways:
  - The pod needs a cloud identity to read the vault → per-pod workload identity comes back, or node identity loses per-role scoping, or a "secret zero" is needed.
  - Cloud vaults are built for long-lived secrets. Writing and deleting one secret per run hits rate limits, soft-delete/recovery windows, per-secret billing and audit noise. **Unverified:** exact limits and pricing per provider.
- Passing the token as an Argo parameter puts it in the Workflow object. Env vars surface in `kubectl describe` and logs.

## Identity split

| | Platform services | Agent pods |
|---|---|---|
| Examples | workflow service, artifact service, **token broker** | planner, coder, reviewer |
| Trust | trusted, authored by us | untrusted, model-driven |
| Cloud identity | **workload identity** → database, Blob Storage, Key Vault | none, except reading the long-lived secrets each role needs[^agent-secrets] |
| GitHub credential | broker holds App private key (from Key Vault) | short-lived installation token from broker |
| Kubernetes credential | normal | projected ServiceAccount token, audience `token-broker` only |

## Kubernetes tokens — how they work today

- **Bound, projected tokens** (default since roughly K8s 1.22–1.24). No auto-created, never-expiring token Secrets anymore.
- **One token per pod**, not per ServiceAccount. Minted by the kubelet via the TokenRequest API at pod start, mounted as a file.
- **Bound to the pod:** claims include pod name and UID. Invalid once the pod is deleted, even before expiry.
- **Time-limited, auto-rotated:** `expirationSeconds` on the projected volume (minimum 600s); kubelet refreshes the file before expiry.
- **Audience-bound:** audience `token-broker` makes the token useless against the Kubernetes API or anything else checking audience.

> [!IMPORTANT]
> The **default** mounted token may be issued with an extended lifetime on managed clusters, for compatibility with older clients. **Unverified** for the target AKS version. Do not rely on it:
> - `automountServiceAccountToken: false` on agent pods
> - Dedicated projected token volume: `audience: token-broker`, short `expirationSeconds`

## Role vs. run

**ServiceAccount = role. Pod = run.**

- One ServiceAccount per role (`planner`, `coder`, `reviewer`, and the trusted `foreman` and `run-reporter` steps), all in one `agents` namespace. Argo sets `serviceAccountName` per template.
- Concurrent pods of the same role share the **identity** (ServiceAccount), never the **token** (one per pod).
- Role comes from the ServiceAccount. Repository comes from the pod's metadata.

## Flow

1. Workflow service submits the workflow with run metadata (repository, issue).
2. Argo creates each step's pod, stamping labels/annotations from the workflow (workflow name, repository).
3. Agent pod starts, reads its projected token file, calls the broker URL: "give me my token". **The request names no repository.**
4. Broker validates the token via Kubernetes **TokenReview** → ServiceAccount (role) + bound pod name/UID.
5. Broker reads **that pod's** metadata from the Kubernetes API → repository.
6. Broker signs a JWT with the GitHub App private key, calls `POST /app/installations/<id>/access_tokens` with `repositories` and `permissions` downscoped to the role and repository.
7. Broker returns the token (1-hour expiry). Runs longer than an hour simply ask again.

## Security properties

- **Denied by construction:** a reviewer for repo B cannot get a token for repo A, because the request has no repository field. Nothing to reject, no check to get wrong.
- **Metadata set only by trusted code:** workflow service → Argo. Agent pods have no Kubernetes API access, so they cannot relabel themselves.
- **Broker trusts the API, never the request body.** The body is agent-controlled, ultimately model-controlled.
- **Private key never enters an agent pod.** Only the broker reads it, via its own workload identity.
- **Two credential lifetimes:** the Kubernetes credential is pod-bound and validated with TokenReview. The issued GitHub token expires after one hour and remains reusable within its scope until expiry or revocation; pod deletion does not automatically revoke it. Per-step issuance is platform policy, not GitHub-enforced run binding.

## Role → permission mapping (target design)

| Role | GitHub App permissions in minted token |
|---|---|
| planner | issues: write, contents: read |
| coder | contents: write |
| reviewer | contents: read, pull requests: write (posts review comments on the PR — confirmed 2026-10-11) |
| open-PR step | pull requests: write |

> [!NOTE]
> The App itself needs the **union** of these — including **Issues**, which the planner needs to read issues on private repos and to comment.

## Initial release

The first build is an MVP, not the target design. It proves one thing: pods get just-in-time, downscoped GitHub tokens, so the temporary PAT (`julieio-goose-github-pat`) can go. Anything not listed here waits.

| | Target design | Initial release |
|---|---|---|
| Roles | planner, coder, reviewer, open-PR step | `planner`, `coder` and `reviewer` (since 2026-11-29), plus the trusted `foreman` and `run-reporter` steps (since 2026-12-17). The coder opens the PR; there is no open-PR step. |
| Planner permissions | `issues: write`, `contents: read` | `contents: read`, `issues: read`. It only reads the issue and clones. |
| Coder permissions | `contents: write` | `contents: write`, `pull_requests: write`, `issues: read`. It opens the PR itself. |
| Reviewer permissions | `contents: read`, `pull_requests: write` | `contents: read`, `pull_requests: write`, `issues: read`. It posts a comment review; the App can't approve a PR it opened itself. |
| Foreman permissions | - | `contents: read`, `issues: read`. It reads the issue for its TL;DR; `contents: read` is for the branch check planned in [workflows#56](https://github.com/flok-ai/workflows/issues/56). |
| Run-reporter permissions | - | `pull_requests: read`. It reads the pull request for its TL;DR. |
| Assignment metadata | run, step and attempt identifiers plus the repository | one pod annotation, `flok-ai.com/repo` (`owner/repo`), set by the workflow template. Run, step and attempt labels wait for the workflow service. |
| Repository allowlist | broker configuration | YAML file `repos.flok.yaml`, mounted from a ConfigMap (since 2026-11-22), mapping `owner/repo` to its numeric repository ID and installation ID |
| App private key | broker reads Key Vault with its workload identity | mounted as a file by the Secrets Store CSI driver (`token-broker-gh-app-private-key`), so the broker needs no Azure SDK |
| Trigger | workflow service submits the workflow | the human developer runs `argo submit` |

- **Commits** stay signed by `@julieio-goose` with its GPG key; the broker token only authenticates the push ([ADR-012](../decisions/012-agent-identity-commits-vs-github-tokens.md)). Whether commits pushed with an App token still show **Verified** is checked early.
- **Left out on purpose:** retries and circuit breaking, rate limiting, token caching, metrics, replicas and availability, and key rotation beyond restarting the broker. See [open questions](#open-questions).
- **Implementation issues:** [#6 endpoint and policy](https://github.com/flok-ai/github-broker/issues/6), [#7 GitHub issuer](https://github.com/flok-ai/github-broker/issues/7), [#8 Kubernetes adapters](https://github.com/flok-ai/github-broker/issues/8).

## Implementation notes

- Own `github-broker` namespace, separate from `platform` (workflow + artifact service) — see [ADR-003](../decisions/003-platform-services-vs-agent-pods.md). Workload identity → Key Vault (App private key) only.
- Small surface: TokenReview, one pod lookup, one JWT sign, one GitHub API call. Estimate: a few hundred lines.
- Broker's own Kubernetes RBAC: `tokenreviews: create`, `pods: get` in the `agents` namespace. Nothing else.
- Label values can't contain `/` → put `owner/repo` in an **annotation**, or use the numeric repository ID as a label.
- **The role is fixed for a pod's lifetime; the annotation isn't.** `serviceAccountName` can't change on a running pod, but anyone with `pods: patch` in `agents` can change the annotation, and the broker reads it at request time. Only the Argo controller should hold that right; agent ServiceAccounts get no Role and no automounted token. **Unverified** against the live cluster.
- **Whoever submits a Workflow chooses the repo** (`workflow.parameters.repository`); the broker's allowlist is the limit. Once the workflow service submits Workflows, its trust question is which templates and parameters it may submit.
- Shared namespace caveat: anyone allowed to create pods in `agents` could pick any role's ServiceAccount. Restrict pod creation there to the Argo controller via RBAC.
- **JWT:** RS256, `iss` = App ID, `exp` ≤ 10 min. The minted token (`ghs_…`) is used as an HTTPS credential — `https://x-access-token:<token>@github.com/…` — and as `GH_TOKEN` for `gh`.
- GitHub issues the App key in **PKCS#1**; some JWT libraries (Node's `jsonwebtoken`) want PKCS#8. Convert with `openssl pkcs8 -topk8 -nocrypt`. Verify a key matches GitHub's record by comparing `openssl rsa -pubout | sha256 | base64` against the fingerprint on the App's settings page.
- Use Octokit (`@octokit/auth-app`) or PyGithub rather than hand-rolling JWT signing, unless debugging inside a container that lacks them.
- Possible off-the-shelf alternative: HashiCorp Vault / OpenBao Kubernetes auth + a community GitHub App token plugin. **Unverified** — check plugin maturity before considering.

## Open questions

- Broker availability: if it's down, no agent can start. Replicas + readiness are enough? Cache nothing — tokens are per pod.
- Exact projected-token `expirationSeconds` vs. longest expected step duration.

## Decision log

| Date | Decision | Notes |
|---|---|---|
| 2026-12-17 | Read-only `foreman` and `run-reporter` roles in use | The trusted steps read GitHub through the broker, which stays the single point of GitHub access. Verified live in run `c9e210f8`. [ADR-012](../decisions/012-agent-identity-commits-vs-github-tokens.md#trusted-workflow-steps-read-github-through-the-broker), [github-broker#49](https://github.com/flok-ai/github-broker/issues/49) |
| 2026-11-29 | Reviewer role: `contents: read`, `pull_requests: write`, `issues: read` | Comment review only; a second App so the reviewer can approve is a placeholder ([flok#38](https://github.com/flok-ai/flok/issues/38)). [github-broker#38](https://github.com/flok-ai/github-broker/pull/38) |
| 2026-11-22 | Allowlist read from a mounted YAML file | Add a repository without a new image. [github-broker#23](https://github.com/flok-ai/github-broker/issues/23) |
| 2026-11-22 | Pod annotation renamed to `flok-ai.com/repo`; all flok Kubernetes keys use the `flok-ai.com/` prefix | Was `ai-native-sdlc/repository`. The prefix only needs to be a domain flok controls; it never resolves. Applies to future run, step and attempt labels and any custom resource API group. Hard switch: broker and workflow templates change together, no dual-key support. [flok#36](https://github.com/flok-ai/flok/issues/36) |
| 2026-11-13 | First build is an MVP: two roles, one repository annotation, App key as a mounted file | [Initial release](#initial-release). The coder opens the PR, so it gets `pull_requests: write`; no run, step or attempt labels until the workflow service needs them. |
| 2026-10-24 | Clarify short-lived issuance and shared-namespace Secret access | Fresh per-step issuance avoids standing shared access tokens; issued GitHub tokens remain reusable until expiry/revocation. Secret mounts do not force per-role namespaces. |
| 2026-10-21 | Cloud: agent user commits and signs, broker's App token pushes | [ADR-012](../decisions/012-agent-identity-commits-vs-github-tokens.md) |
| 2026-10-21 | Broker in its own `github-broker` namespace | [ADR-003](../decisions/003-platform-services-vs-agent-pods.md) |
| 2026-10-11 | Reviewer posts review comments on the pull request | Reviewer token gets pull requests: write. Resolves the open question. |
| 2026-10-10 | Agent pods get no cloud identity | Workload identity reserved for platform services (DB, Blob, Key Vault). Artifact access clarified 2026-10-23: pods use service-issued SAS URLs. [ADR-003](../decisions/003-platform-services-vs-agent-pods.md), [ADR-005](../decisions/005-state-and-artifacts.md) |
| 2026-10-10 | One `agents` namespace, one ServiceAccount per role | Replaces namespace-per-role. Clarified 2026-10-24: shared namespaces also support distinct Secret mounts under controlled pod creation and restricted agent API permissions. Namespaces remain available for tenancy. [ADR-003](../decisions/003-platform-services-vs-agent-pods.md) |
| 2026-10-10 | Pull model via token broker, not cloud vault | Vault needs per-pod cloud identity and isn't built for per-run secret churn. Broker auth uses the cloud-agnostic K8s ServiceAccount token. |
| 2026-10-10 | Repository derived from pod metadata, never from the request | Denied by construction. |
| 2026-10-10 | Argo parameters carry references (broker URL, role), never tokens | Workflow objects are readable; tokens must not land there. |

[^agent-secrets]: Exception: agent roles read the long-lived secrets they need, one secret-scoped grant each. See [ADR-003](../decisions/003-platform-services-vs-agent-pods.md#workload-identity-for-long-lived-secrets).
