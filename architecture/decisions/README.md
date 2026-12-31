# Architecture Decision Records

One decision per file, numbered. Accepted ADRs hold the reasoning and stay stable; evolving current state lives in the design docs, which link here.

Written in role terms ("the human developer"), not first person.

Sections:

- Status · Date · Context (where it applies)
- Context
- Decision
  - **Target design** — best practice, where this is going
  - **MVP / POC scope** — what is actually built, and what it deliberately skips
- Alternatives considered
- Consequences — positive, accepted trade-offs
- Open
- Verification

| ADR | Decision | Status |
|---|---|---|
| [001](./001-dev-container-agent-identity.md) | Dev container agent identity — own account, classic PAT, GPG signing | Accepted |
| [002](./002-isolation-levels.md) | Isolation levels — settings, dev container, K8s pod | Accepted |
| [003](./003-platform-services-vs-agent-pods.md) | Platform services vs. agent pods — trust split | Accepted — built |
| [004](./004-orchestration-argo-workflows.md) | Orchestration — Argo Workflows, one pod per agent step | Accepted — built; reviewer and one fix round |
| [005](./005-state-and-artifacts.md) | State and artifacts — workflow service DB + artifact service | Accepted — artifact service, run and step reports built; webhook not built |
| [006](./006-models-and-llm-access.md) | Models and LLM access — subscription on the laptop, API keys in the cloud | Accepted |
| [007](./007-harness.md) | Harness — goose in the cloud, Claude Code / Codex on the laptop | Accepted |
| [008](./008-scm-agnostic-cli-over-mcp.md) | SCM-agnostic tooling — Git and forge CLIs over MCP | Accepted |
| [009](./009-stop-conditions.md) | Stop conditions — cap, green, human | Accepted — deadlines, one review round |
| [010](./010-agent-images.md) | Agent images — official goose base, skills baked, one image per role | Accepted — base built; role images not built |
| [011](./011-skills-location.md) | Skills location — `.agents/skills/`, symlinked for Claude Code | Accepted |
| [012](./012-agent-identity-commits-vs-github-tokens.md) | Agent identity — commits vs. GitHub tokens; short-lived per-step access | Accepted — built |
| [013](./013-skills-distribution.md) | Skills distribution — baked for the POC, target left to the platform | Accepted — not built yet |
| [014](./014-commit-signing.md) | Commit signing — native Git with GPG | Accepted — built, one key for now |
| [015](./015-sas-signing-and-local-identity.md) | SAS signing — user delegation keys, service principal for local development | Accepted |
| [016](./016-hmac-caller-authentication.md) | Caller authentication — HMAC tokens for the first release, ServiceAccount deferred | Superseded by 017 (2026-11-29) |
| [017](./017-serviceaccount-caller-authentication.md) | Caller authentication — ServiceAccount tokens, one step record per pod | Accepted — built |
| [018](./018-human-sign-in-to-the-run-viewer.md) | Human sign-in to the run viewer — authentication with GitHub, flok's own accounts and session | Accepted — not built |
| [019](./019-run-provenance.md) | Run provenance — workflows version, turn caps and agent image recorded per run and step | Accepted — built |
| [020](./020-task-size-estimates.md) | Task size — estimated minutes of an experienced engineer, bucketed in code | Accepted — built |
| [021](./021-step-composition.md) | Step composition — toolchain in agent-images, steps in workflows, phases inside a step | Accepted — built; reviewer evals |
