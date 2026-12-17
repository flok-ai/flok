# ADR-012: Agent identity — commits vs. GitHub tokens

- **Status:** Accepted — built: commits and signing (2026-11-11), token broker (2026-11-20). Read-only broker roles for trusted workflow steps: decided 2026-12-15, not built.
- **Date:** 2026-10-21
- **Context:** Cloud tier (Level 2, K8s pods), no human starts the run. Dev container identity is [ADR-001](./001-dev-container-agent-identity.md).

## Context

- Same principle as ADR-001: the agent has its own identity, never commits as the human developer.
- Pods are disposable and run untrusted code. Each step needs short-lived GitHub access issued on demand, rather than a standing credential shared across runs.
- That access must also be scoped to the step's role and **one** repository. Expiration alone is insufficient.
- Commits must show **Verified** — unverified commits are not acceptable.
- Commits are made with plain `git commit` and GPG signing ([ADR-014](./014-commit-signing.md)); forge CLI selection is [ADR-008](./008-scm-agnostic-cli-over-mcp.md).

## Decision

> [!IMPORTANT]
> **Decisive requirement: short-lived GitHub credentials issued on demand for each agent step, scoped to its repository and role.** The broker obtains installation tokens for the assigned step; the platform does not distribute a standing access token across runs. Keeping the long-lived App private key in one trusted issuer is the accepted cost of this lifecycle.

| Concern | Mechanism |
|---|---|
| Committer | Agent **user account** (`julieio-goose`), separate from the dev container's `julieio-agent` ([ADR-001](./001-dev-container-agent-identity.md)) |
| Commit verification | Role-specific **GPG** key registered with that account, signed at `git commit` ([ADR-014](./014-commit-signing.md)) |
| Access — push + forge API | **GitHub App installation token**, minted per pod by the [token broker](../reference/token-broker.md), ≤ 1 hour |
| Token scope | Downscoped per request to the pod's role and one repository |
| App private key | Only in the broker, read from Key Vault via the broker's workload identity. Never in an agent pod. |

**Why a GitHub App + broker:** the installation-token API supports on-demand issuance with repository and permission restrictions. The broker derives those restrictions from the validated pod's assignment and keeps the App private key out of agent pods. Tokens expire after one hour ([issuance and scope](https://docs.github.com/en/apps/creating-github-apps/authenticating-with-a-github-app/generating-an-installation-access-token-for-a-github-app)). They work for native Git over HTTPS and the forge API ([installation authentication](https://docs.github.com/en/apps/creating-github-apps/authenticating-with-a-github-app/authenticating-as-a-github-app-installation)).

**Per-step issuance is platform policy, not single-use or run-bound enforcement by GitHub.** Installation tokens remain reusable within their granted repository/permissions until expiry or revocation. Deleting the pod does not automatically revoke its issued GitHub token. The broker avoids intentionally sharing credentials across runs; it does not make a stolen token unusable elsewhere during its lifetime.

**Why a user account still commits:** ADR-014 retains native Git + GPG for clean rebases and portability. GitHub verification associates the public key and matching committer email with the agent account; role metadata need not imply separate accounts. Integrations also use the agent account (Vercel preview builds, see ADR-001).

**Signing and access are independent mechanisms.** The signature is made locally at `git commit`; the App token only authenticates the HTTPS push and API calls. Which token pushes has no bearing on the signature.

**The signing key is a secret, not a credential.** It grants access to nothing; it only marks commits Verified. Its presence in the pod does not contradict "no credentials in agent pods".

| Role | Token permissions |
|---|---|
| planner | issues: write, contents: read |
| coder | contents: write |
| reviewer | contents: read, pull requests: write |
| open-PR step | pull requests: write |

The App needs the union of these.

**GitLab:** Project Access Tokens. No equivalent to per-request downscoping; the gain is "not a human's personal token".

### Trusted workflow steps read GitHub through the broker

Decided 2026-12-15. Two trusted steps need read access to GitHub for work that is deterministic and needs no model. They get it from the broker, like agent pods, with read-only roles.

| ServiceAccount | Token permissions | Needed for |
|---|---|---|
| `foreman` | contents: read, issues: read | Checking that no `agent/<issue>-` branch exists before any agent pod starts ([workflows#56](https://github.com/flok-ai/workflows/issues/56)); the issue title and body for its TL;DR ([workflows#52](https://github.com/flok-ai/workflows/issues/52)) |
| `run-reporter` | pull requests: read | The pull request title and body ([workflows#55](https://github.com/flok-ai/workflows/issues/55)) |

- **Why through the broker:** same issuance as for agent pods: short-lived, one repository, scoped to the ServiceAccount's role, App key only in the broker. Both pods already have their own ServiceAccount and a `platform-services` token, so the broker identifies them the same way.
- **Why these steps may hold GitHub access:** both run only flok's own code. No model drives them and they run no agent-written code.
- **Why not in the planner:** the branch check ran in the planner step. A rerun on an existing branch then showed as a failed planning step, and an agent pod started with its GitHub and gateway credentials only to make one API call. The check belongs to the run, not to the planning.
- **Read-only, no write permissions.** Neither role can push, comment or open a pull request.
- **Each pod needs the `flok-ai.com/repo` annotation,** set from the run's `repository` parameter as for agent pods. The broker still rejects any repository outside its allowlist.
- **The foreman no longer talks only to platform services.** [ADR-017](./017-serviceaccount-caller-authentication.md) and [ADR-003](./003-platform-services-vs-agent-pods.md) still hold: the foreman is the only role that creates runs, and agent pods never do.
- **Status:** the roles are in [github-broker#49](https://github.com/flok-ai/github-broker/issues/49). The workflows that call them are not built. Update the [token broker](../reference/token-broker.md) and [credential flow](../reference/credential-flow.md) references when they are.

### Target design

As above.

### MVP / POC scope

Built. Since 2026-11-11, the coder commits as the agent account `@julieio-goose`, signs with its GPG key, and GitHub shows the commits as **Verified**. Since 2026-11-20, every agent pod gets its GitHub token from the [token broker](../reference/token-broker.md), and pull requests are opened by the GitHub App as `flok-ai[bot]`; the temporary shared PAT is retired ([credential flow](../reference/credential-flow.md)).

- Roles built: planner, coder and reviewer (2026-11-29). There is no open-PR step: the coder opens the PR, so its token also has `pull_requests: write`. Permissions per role: [token broker](../reference/token-broker.md#initial-release).

## Alternatives considered

The requirement combines on-demand short-lived issuance, per-step repository/role scoping, and trusted custody of the issuer key. [PATs can expire](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/managing-your-personal-access-tokens); expiry alone is not why they lose this comparison. [Deploy keys have no expiry date](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/managing-deploy-keys#cons-of-deploy-keys).

| Option | Why not |
|---|---|
| Classic PAT in pods (as ADR-001) | Supports Git + API and configurable expiration, but distributes a standing user credential instead of using the per-step issuance exchange. |
| Fine-grained PAT | Supports repository/permission scoping and configurable expiration, but scope is configured at creation; no per-request installation-token exchange for step-specific access. |
| Deploy key | One-repository Git access, but no expiry date or forge API access; does not meet the short-lived Git + API requirement. |
| App commits via API (auto-signed) | Evaluated in ADR-014; native Git retained for clean rebases, portability and less custom publication behavior. |
| App private key mounted in the pod | Can mint short-lived tokens, but exposes long-lived issuance authority to untrusted code. Keeping that authority in the broker is part of the requirement. |
| Codex / claude.ai GitHub connectors | OAuth as the developer — commits attributed to them. |
| Platform services reads GitHub for the foreman and the run reporter | Adds a second issuer of GitHub access beside the broker, or gives the workflow service its own GitHub credential. The broker already issues read-only, one-repository tokens. |
| Run the foreman or the run reporter as an existing agent ServiceAccount (`planner`, `reviewer`) | The ServiceAccount also sets the identity at platform services, and the foreman must stay the only role that creates runs. The `reviewer` role carries `pull_requests: write`. |
| Cloud vault per-run secrets | Needs per-pod cloud identity; vaults not built for per-run churn. See token-broker.md. |

## Consequences

**Positive**

- No standing access credential in any agent pod.
- Per-step, per-repo, per-role token.
- Commits Verified under the agent's user account.

**Accepted trade-offs**

| Trade-off | Notes |
|---|---|
| Two GitHub identities | Commits show the user; pushes, PRs, comments show the App bot. |
| Signing key in every committing pod | Secret, not a credential. Blast radius: forged Verified commits as the agent. |
| Long-lived App private key and broker operations | Accepted to obtain short-lived, per-step GitHub access without giving agents the issuer key. The key can mint for installed repos within App permissions; its custody and rotation remain platform responsibilities. |
| Broker is a hard dependency | If it is down, no agent starts. With the trusted-step roles, the foreman can no longer run its branch check either; how a failed check is recorded is open in [workflows#56](https://github.com/flok-ai/workflows/issues/56). |
| Two more pods hold a GitHub token | Read-only, one repository, one hour, and only flok's own code runs in them. Blast radius: reading the run's repository, which the planner can already do. |
| Untrusted issue and pull request text reaches pods with GitHub and gateway credentials | The foreman and the run reporter pass issue and pull request text to a model for the TL;DR. That call has no tools and its output is length-capped, which was accepted in [platform-services#116](https://github.com/flok-ai/platform-services/issues/116). |

## Decision log

| Date | Clarification | Reasoning |
|---|---|---|
| 2026-12-15 | Read-only broker roles for the trusted `foreman` and `run-reporter` steps | Deterministic reads of branches, issues and pull requests need no agent pod. [Section above](#trusted-workflow-steps-read-github-through-the-broker). |
| 2026-11-20 | Token broker in use; shared PAT retired | Every agent pod gets a per-role, one-repository installation token. |
| 2026-10-25 | Link signing rationale to ADR-014 | Native Git is retained after evaluating App commits, without relying on the unverified bot GPG-key claim. |
| 2026-10-24 | Highlight short-lived per-step issuance and distinguish it from single-use/run binding | This lifecycle justifies managing the long-lived App key in a trusted broker; configurable PAT expiry alone does not supply the chosen issuance/scoping exchange. |
| 2026-10-24 | Rename ADR to commits vs. GitHub tokens | Makes the separation between attribution/signing and access credentials discoverable by filename. |

## Open

- Broker availability: replicas + readiness, or mint in the workflow service before the pod starts.
- Projected token `expirationSeconds` (min 600) vs. longest step.

**Resolved:** signing key delivery (Key Vault through CSI, [ADR-014](./014-commit-signing.md)); App naming (PRs appear as `flok-ai[bot]`); the planner's **Issues** permission (in the broker's role mapping).
