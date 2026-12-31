# ADR-005: State and artifacts — workflow service DB + artifact service

- **Status:** Accepted — artifact service built (2026-11-10); run and step reports built (2026-11-30); webhook and retries not built
- **Date:** 2026-10-21 (decisions from 2026-09-04 to 2026-10-20)
- **Context:** Cloud tier. Artifact service authorizes access; pods transfer artifact bytes directly to/from Blob Storage using SAS URLs — see [02 · Architecture](../02-architecture.md#state).

## Context

- Pods are stateless per task. State crosses agent boundaries only by explicit handoff.
- Agent pods have no access to Azure resources[^agent-secrets] ([ADR-003](./003-platform-services-vs-agent-pods.md)).
- Long-term goal: keep run data (logs, Markdown artifacts, screenshots) so agents can improve.
- **Run data lives exclusively in platform services**, backed by its own PostgreSQL database (`workflow`) and its own storage account (`artifacts`). Argo's own resources (the Workflow objects, and any archive, offloading or artifact repository it could be given) need not outlive the run: everything worth keeping is tracked in platform services.

## Decision

| State | Lives in |
|---|---|
| Business state — runs, retries, start times, per-task cost from goose token usage | **Workflow service**, own database |
| Execution state | **Argo** — minimal; small string params duplicated in both |
| Handoffs between steps — summaries, notes, logs, screenshots | **Blob Storage**, accessed using SAS URLs issued by the artifact service |
| Intermediate working state | **never** in GitHub/GitLab |

- Every agent step **emits an artifact** on completion and exits with one of a **fixed set of outcomes**, which drive DAG branching.
- **Create-only.** Each agent creates its own artifacts; none overwrites another's. Avoids concurrent-write conflicts by construction.
- **Artifact service is an HTTP authorization endpoint.** A pod requests access to a specific artifact with its projected ServiceAccount token ([ADR-017](./017-serviceaccount-caller-authentication.md); HMAC tokens until 2026-11-29). The service validates the token, the pod's run and step, and the requested permission for that artifact before issuing a scoped Blob SAS URL. Invalid authorization must not produce a SAS URL.
- Pods use the SAS URL to upload/download directly to/from Azure Storage. Artifact bytes are never streamed through the artifact service. The service uses its workload identity to issue user delegation SAS URLs; pods need no cloud identity or storage account keys.
- One PostgreSQL server for the platform services.
- **Argo gets no database** (changed 2026-12-03, see the decision log). Originally Argo was to get its own database on the same server for its workflow archive and node status offloading ([archive](https://argo-workflows.readthedocs.io/en/release-4.1/workflow-archive/), [offloading](https://argo-workflows.readthedocs.io/en/latest/offloading-large-workflows/)), with Entra ID token authentication through workload identity (`azureToken`, Argo v4.1 and later).
- etcd objects stay under 1MB by design — business state lives in the workflow service, not in Argo.

### Target design

As above, on AKS with Azure Blob Storage and PostgreSQL.

### MVP / POC scope

Partly built (2026-11-10), as one app: [platform services](https://github.com/flok-ai/platform-services).

- **Artifact service:** runs, steps and artifact metadata in PostgreSQL; bytes in Blob Storage through per-blob user delegation SAS ([ADR-015](./015-sas-signing-and-local-identity.md)). The planner writes `plan`; coder and reviewer read it. Every agent step uploads its own `transcript` (since 2026-11-30).
- **Workflow service:** run creation (`POST /api/runs`) by the trusted `foreman` step. Since 2026-11-30, each step reports its timing, exit code, token usage and cost, and uploads its transcript as an artifact; an Argo exit handler reports the run's status, duration, PR URL and failures. Retries and the webhook are not built.
- Argo keeps no archive, no artifact repository and no database. Its storage account (`aisdlc{suffix}argo`) and the two Argo workload identities (`argo-workflow-controller-mi`, `argo-server-mi`) were unused and were removed in [infrastructure#70](https://github.com/flok-ai/infrastructure/issues/70).

## Alternatives considered

| Option | Why not |
|---|---|
| State in the PR / issue comments | Floods humans with noise; ties state to one SCM. |
| Agents authenticate to Blob with their own cloud identity | Unnecessary cloud identity in agent pods; artifact-scoped SAS URLs provide direct transfers after service authorization. |

## Consequences

**Accepted trade-offs**

| Trade-off | Notes |
|---|---|
| Two places hold small params | Duplication accepted to keep Argo swappable. |

## Decision log

| Date | Decision | Reasoning |
|---|---|---|
| 2026-12-05 | Argo gets no artifact storage and no workload identities | Argo's Helm values configure no archive, offloading or artifact repository, and no workflow uses Argo artifacts: plans and transcripts go through the artifact service into the `artifacts` account. The Argo storage account and the identities `argo-workflow-controller-mi` and `argo-server-mi` therefore serve nothing. They are removed in [infrastructure#70](https://github.com/flok-ai/infrastructure/issues/70); the Argo ServiceAccounts stay, since the controller runs as one. |
| 2026-12-03 | Argo gets no database | The workflow archive and node status offloading were never enabled. Run history lives in platform services, filled by the step reports and the exit handler, and runs stay small. The unused database is dropped in [infrastructure#63](https://github.com/flok-ai/infrastructure/issues/63). |
| 2026-10-23 | Clarify artifact service as HMAC validation and SAS issuance, with direct pod ↔ Blob transfers | Architect confirmed the intended meaning of access "through the artifact service"; artifact bytes do not pass through it. |

## Open

- Artifact naming/addressing so a downstream step finds an upstream step's output.

[^agent-secrets]: Exception: agent roles read the long-lived secrets they need, one secret-scoped grant each. See [ADR-003](./003-platform-services-vs-agent-pods.md#workload-identity-for-long-lived-secrets).
