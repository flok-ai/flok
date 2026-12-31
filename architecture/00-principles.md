# 00 · Principles — security first, at the boundary

flok is security first. The boundary is designed once, in the platform, so agents can work freely inside it.

This page covers agent pods in the cloud. For the laptop tier, see [isolation levels](./01-use-case.md#isolation-levels).

## The boundary

The boundary is the disposable pod and its per-role credentials.

- One pod per step, used once.
- One ServiceAccount per role.
- GitHub tokens come from the [token broker](./reference/token-broker.md). The GitHub App private key never enters an agent pod.
- No Kubernetes API access.

## What a pod holds

The model can read all of it. What matters is what each one reaches.

| Credential | Reaches |
|---|---|
| GitHub token | One repository, the role's permissions, 1 hour |
| AI gateway key | Model calls, capped by the budget set on the gateway. The key itself is static. |
| Projected ServiceAccount tokens | Platform services and the token broker, as this pod |
| Workload identity token | Only the Key Vault secrets of its own role |
| GPG key (coder only) | The GPG key is only used for signing Git commits and tags. It is not used as a credential. |

Scopes and lifetimes in detail: [credential flow](./reference/credential-flow.md).

## What follows

- Agents run code, including code they wrote, in their own pod.
- A risk is judged by what it lets a run reach beyond the boundary.
- Isolation inside the boundary, to hide a pod's credentials from its own agent, is not added.

## Shared responsibility

- **flok** provides the isolation and the credential mechanism.
- **The user** decides which credentials and infrastructure a pod can reach. flok accepts that code in a pod can use what the pod holds.

## Known gap

There is no egress firewall yet ([ADR-002](./decisions/002-isolation-levels.md)), so code in a pod can send data anywhere.

Decision: [ADR-003](./decisions/003-platform-services-vs-agent-pods.md#the-pod-is-the-boundary).
