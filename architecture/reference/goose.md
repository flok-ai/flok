# goose — the agent runtime

[goose](https://goose-docs.ai/) runs the agent loop in the cloud tier — a thin harness over swappable models ([ADR-007](../decisions/007-harness.md)). Model lives behind a provider config.

```
┌─────────────────────────────────────────────────┐
│ 🐳 Container                                    │
│ namespace isolation, but shared kernel          │
│                                                 │
│  ┌───────────────────────────────────────────┐  │
│  │ 🪿 goose                                  │  │
│  │ open-source agent runtime                 │  │
│  │                                           │  │
│  │  ┌─────────────────────────────────────┐  │  │
│  │  │ 🧠 LLM                              │  │  │
│  │  │ model-agnostic                      │  │  │
│  │  └─────────────────────────────────────┘  │  │
│  └───────────────────────────────────────────┘  │
└─────────────────────────────────────────────────┘
```

## Why goose?

- Model-agnostic. Swapping providers doesn't change the front-end.
- Prepackages plugins, skills, extensions per agent.
- Runs headless outside an IDE — the point of the whole setup.

> [!IMPORTANT]
> I chose goose because it's an [Agentic AI Foundation (AAIF)](https://aaif.io/projects/goose) project — foundation-governed with same reasoning as picking CNCF over proprietary tools: no vendor lock-in.

## ACP built in

`goose session`, `goose acp`, and `goosed` are the **same Agent core** with different interfaces:

| | Interface |
|---|---|
| `goose session` | interactive CLI prompt |
| `goose run --text` | one-shot, headless |
| `goose acp` | stdio JSON-RPC |
| `goosed` | REST + SSE |

One brain, swappable mouth. ACP is native — no `claude-agent-acp`-style wrapper needed.

**Consequence:** no sidecar. The ACP server *is* the goose binary 💃👌

## Local Development (Mac only)

The target architecture has remote agents. But local testing is important to nail down configuration, instructions, etc.

<details>
  <summary><strong>Install goose and connect Claude (macOS)</strong></summary>

### Authentication via Claude subscription

Alternative to API keys while prototyping. Uses my Claude Max subscription via ACP.

> [!WARNING]
> **Do not mount `~/.claude`.** Per Anthropic usage policy: authN via ACP, then `/login` _within_ the ACP session. Otherwise use an API token.

```
goose (client) → ACP → claude-agent-acp → Claude Code
```

`claude-agent-acp` is an adapter on the official Claude Agent SDK. A client wrapper, not a replacement — same reasoning [Zed](https://zed.dev/acp) uses for its chat panel.

### Setup

```sh
brew install --cask block-goose      
brew install block-goose-cli        
npm install -g @agentclientprotocol/claude-agent-acp
goose configure
```

- Select **"Claude Code ACP"** as provider. **Not** "Anthropic" — that's API-key based.
- Default model is fine.
- Claude Code CLI does the authenticating (normal `/login` OAuth). goose orchestrates around it, doesn't hold the subscription.
- MCP extensions configured in goose pass through to Claude — existing `.mcp.json` carries through.

<img src="../../images/goose-ui-configure-provider.png" alt="Goose UI connected to Claude via ACP" width="400">

### Known gap

**No `session resume` / `session fork` on ACP providers.** Native goose providers only.
</details>


## Linux (container)

What I'm calling `goose-in-a-box`.

```sh
apt-get install -y bzip2 curl ca-certificates
curl -fsSL https://github.com/aaif-goose/goose/releases/download/stable/download_cli.sh \
  | CONFIGURE=false bash
```

[Full instructions &rarr;](https://goose-docs.ai/docs/getting-started/installation)

### goose provider config

No `~/.config/goose/config.yaml` in the image, no `goose configure`, no interactive prompts. The base image sets the provider and mode as environment variables; the workflow sets `GOOSE_MODEL` for each step, and each step image carries its recipe ([ADR-010](../decisions/010-agent-images.md)).

The provider is an **AI gateway** ([ADR-006](../decisions/006-models-and-llm-access.md)). For the POC that is Vercel AI Gateway.

- Provider slug is `vercel_ai_gateway_cached`, a [custom provider](https://github.com/flok-ai/agent-images/tree/main/providers) baked into `agent-base` that turns on prompt caching ([ADR-006](../decisions/006-models-and-llm-access.md)). The built-in slug, `vercel_ai_gateway`, comes from goose's [declarative JSON](https://goose-docs.ai/docs/guides/providers/#vercel-ai-gateway).
- Model strings are `creator/model-name`.
- API key via env: `AI_GATEWAY_API_KEY`. In the cluster the key is mounted as a file from Key Vault and the image entrypoint exports it. Target: goose reads the file directly ([ADR-006](../decisions/006-models-and-llm-access.md)).
- Environment-only routing, without a config file, is verified offline by the [agent-images](https://github.com/flok-ai/agent-images) checks.
- The spikes baked a `config.yaml`; `GOOSE_PROVIDER` / `GOOSE_MODEL` override it. ✅ Verified in-container 2026-08-30 — a bogus `GOOSE_PROVIDER` beat the baked `active_provider` and errored with "No model configured."

> [!Tip]
> See [identity.md](./identity.md) for auth and credential handling.

### Driving it from a controller

**Each agent step runs `goose run --recipe`** in its work phase, with a turn cap — one process per pod, no client. The recipe is baked into the step image and reads its inputs from files in `/workspace` ([ADR-021](../decisions/021-step-composition.md)). Recipes replaced `--text` in the spikes ([goose-k8s-prep](https://github.com/flok-ai/flok/tree/b16299616359b00fe1ac51abae835d25fad05008/spikes/goose-k8s-prep)).

`goose acp` + an ACP client is the alternative when a controller needs streaming progress, permission prompts, or mid-task intervention. Proven working: [`spikes/goose-acp-spawn/`](https://github.com/flok-ai/flok/tree/b16299616359b00fe1ac51abae835d25fad05008/spikes/goose-acp-spawn).

## Decision log

| Date | Decision | Notes |
|---|---|---|
| 2026-12-30 | Config | Provider defaults baked into agent-base, recipes into step images. The model still comes from the workflow. [ADR-010](../decisions/010-agent-images.md) |
| 2026-10-22 | Config | Not baked. Env vars from the workflow select provider and model; recipes are mounted. Replaces the 2026-10-19 decision. [ADR-010](../decisions/010-agent-images.md) |
| 2026-10-21 | Invocation | `goose run --recipe` per agent step. ACP available but not needed. [ADR-007](../decisions/007-harness.md) |
| 2026-10-21 | AuthN (cloud) | API keys via an AI gateway, vendor-agnostic. [ADR-006](../decisions/006-models-and-llm-access.md) |
| 2026-10-21 | AuthN (local goose testing) | Either API key, or Claude subscription via ACP. The dev container agent itself is Claude Code / Codex. [ADR-007](../decisions/007-harness.md) |
| 2026-10-21 | Skills location | goose reads `.agents/skills/` and `AGENTS.md` natively. [ADR-011](../decisions/011-skills-location.md) |
| 2026-10-20 | Sidecar | None. ACP is native to the goose binary. [ADR-004](../decisions/004-orchestration-argo-workflows.md) |
| 2026-10-19 | Config | ~~Baked into the image at `~/.config/goose/config.yaml`.~~ Replaced 2026-10-22. No interactive setup. [ADR-010](../decisions/010-agent-images.md) |
| 2026-09-04 | Harness | goose. Model-agnostic, headless, AAIF-governed — a thin harness. [ADR-007](../decisions/007-harness.md) |

### Accepted Trade-Offs

| Tradeoff | Notes |
|---|---|
| No session resume/fork on ACP | Doesn't matter. ACP is local dev only; prod uses API tokens. |
| POC gateway (Vercel) adds a hop | Credits, easy provider swapping. Enterprise: the cloud provider's AI gateway. |

## Misc.

### Alternatives

- [LangChain "Deep Agents"](https://docs.langchain.com/oss/javascript/deepagents/overview) — more of a harness library, requiring more plumbing.

## References

From official goose documentation

- [Configuration Overview](https://goose-docs.ai/docs/guides/config-files/)
- [Providers > Vercel AI Gateway Definition JSON](https://goose-docs.ai/docs/guides/providers/#vercel-ai-gateway), loaded via [openai_compatible.rs](https://github.com/aaif-goose/goose/blob/main/crates/goose-providers/src/openai_compatible.rs)
- [CI/CD](https://goose-docs.ai/docs/tutorials/cicd/) — feeding instructions, pushing to GitHub via `gh` CLI
- [Automate Development Tasks with goose Headless Mode](https://goose-docs.ai/docs/tutorials/headless-goose)
