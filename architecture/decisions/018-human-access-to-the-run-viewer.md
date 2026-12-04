# ADR-018: Human access to the run viewer — authentication with GitHub, authorization owned by flok

- **Status:** Accepted — not built ([platform-services#58](https://github.com/flok-ai/platform-services/issues/58), [infrastructure#47](https://github.com/flok-ai/infrastructure/issues/47))
- **Date:** 2026-12-04
- **Context:** How a human signs in to the run viewer in platform services, and why that uses a different GitHub app from the agents.

> [!NOTE]
> **TL;DR:** **Authentication with GitHub, authorization by flok.** GitHub proves who the person is, through a GitHub OAuth app acting on behalf of that person. What they may see is decided by flok alone: an allowlist that flok manages, and flok's own session cookie. The agents' GitHub App stays separate: it acts on **GitHub resources** (repositories, issues, pull requests). The OAuth app only signs people in to **flok resources** (runs, steps, transcripts, cost).

## Context

- The run viewer ([platform-services#59](https://github.com/flok-ai/platform-services/issues/59)) shows runs, steps, transcripts and cost. Transcripts can contain repository content and command output, so the viewer needs sign-in before anyone else can reach it.
- flok already has a GitHub App: `flok-ai[bot]`. It holds repository permissions, and the [token broker](../reference/token-broker.md) mints short-lived installation tokens from it for agent pods ([ADR-012](./012-agent-identity-commits-vs-github-tokens.md)). It acts **as itself**.
- Agent pods authenticate to platform services with ServiceAccount tokens ([ADR-017](./017-serviceaccount-caller-authentication.md)). Humans have no way in yet.
- Decided 2026-11-21: use `nuxt-auth-utils` with GitHub sign-in and a fixed allowlist. Never build authentication from scratch.

## Decision

**A separate GitHub OAuth app authenticates the human. flok authorizes them against its own allowlist and keeps its own session. GitHub's token is used once, at sign-in, and then discarded.**

| | GitHub App `flok-ai[bot]` | GitHub OAuth app (viewer) |
|---|---|---|
| Acts | as itself, a bot identity | on behalf of the signed-in human |
| Used by | token broker, for agent pods | platform services, for the viewer |
| GitHub permissions | per role, on installed repositories | none: no scopes, so public profile only |
| Domain | GitHub resources | flok resources |
| What GitHub decides | what the agent may do on GitHub | only who the person is |

### Target design

- **Authentication (authN):** GitHub OAuth through `nuxt-auth-utils` (`defineOAuthGitHubEventHandler`). The app requests **no scopes**. Without scopes, an OAuth token grants read-only access to public information, and flok only needs the user's identity.
- **Authorization (authZ):** an **allowlist table in platform services' database**, managed by flok. It is keyed on the **numeric GitHub user ID**, not the login, because logins can be renamed and a freed login can be claimed by someone else. A GitHub account that is not on the list is refused, however valid its sign-in.
- **Session:** flok's own **sealed cookie** (encrypted with a session password from Key Vault). The cookie holds the flok user, not GitHub's token. GitHub's access token is not stored.
- **Separation from agents (ADR-017):** agent API routes accept only ServiceAccount tokens. Viewer pages and their API routes accept only a user session. Neither accepts the other.
- **Owner:** the OAuth app belongs to the `flok-ai` organization. Its client ID, client secret and the session password live in Key Vault and are mounted into platform services ([infrastructure#47](https://github.com/flok-ai/infrastructure/issues/47)).

### MVP / POC scope

- One allowlisted user: the human developer.
- Read-only viewer. No roles or per-resource permissions: being on the allowlist means seeing everything.
- How the viewer is reached (port-forward or a public URL) is decided separately ([infrastructure#48](https://github.com/flok-ai/infrastructure/issues/48)). It sets the OAuth app's callback URL.

## Alternatives considered

| Alternative | Status |
|---|---|
| Reuse the agents' GitHub App for sign-in | Rejected: GitHub Apps can sign users in, but the human session would depend on the agents' App and its client secret. Human access and agent access would share a credential, against the separation in ADR-017. |
| A second GitHub App with no permissions | Rejected. GitHub generally recommends GitHub Apps over OAuth apps, mainly because their user tokens expire and can be refreshed. That matters only if GitHub's token is the session. Here flok keeps its own session and discards GitHub's token after sign-in, so the advantage doesn't apply. The OAuth app is simpler and is what `nuxt-auth-utils` documents. |
| Authorization by GitHub membership, for example "member of the `flok-ai` organization" | Rejected: access to flok resources would be decided by a GitHub setting, and reading private memberships needs the `read:org` scope. Authorization stays with flok. |
| Own username and password authentication | Rejected: never build authentication from scratch. |

## Consequences

### Positive

- A clear split: GitHub answers "who is this?", flok answers "may they see this?". Changing the identity provider later doesn't change authorization.
- The OAuth app has no access to repositories, so a leaked client secret or session password exposes no GitHub resources.
- Human and agent credentials share nothing.

### Accepted trade-offs

- Three new long-lived secrets in Key Vault: the OAuth client ID, the client secret and the session password.
- A GitHub account is required to use the viewer.
- The session cookie is stateless. Until it expires, a session can outlive a GitHub account change that isn't reflected in the allowlist.

## Open

- How the first allowlist entry is seeded.
- Whether the allowlist is checked on every request or only at sign-in. This decides how quickly removing a user takes effect.
- Callback URL and exposure ([infrastructure#48](https://github.com/flok-ai/infrastructure/issues/48)).

## Verification

None yet: not built.

## Sources

- [Differences between GitHub Apps and OAuth apps](https://docs.github.com/en/apps/oauth-apps/building-oauth-apps/differences-between-github-apps-and-oauth-apps)
- [Scopes for OAuth apps](https://docs.github.com/en/apps/oauth-apps/building-oauth-apps/scopes-for-oauth-apps): "(no scope) Grants read-only access to public information"
- [nuxt-auth-utils](https://github.com/atinux/nuxt-auth-utils)
