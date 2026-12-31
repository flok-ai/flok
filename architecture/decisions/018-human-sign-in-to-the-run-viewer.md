# ADR-018: Human sign-in to the run viewer — authentication with GitHub, flok's own accounts and session

- **Status:** Accepted — built ([platform-services#58](https://github.com/flok-ai/platform-services/issues/58), [infrastructure#47](https://github.com/flok-ai/infrastructure/issues/47))
- **Date:** 2026-12-04
- **Context:** How a human signs in to the run viewer in platform services, and why that uses a different GitHub app from the agents. **Authentication only.** Authorization (what a signed-in user may see or do) is out of scope.

> [!NOTE]
> **TL;DR:** **GitHub proves who the person is. flok decides whether that person has a flok account, and keeps its own session.** Sign-in uses a GitHub OAuth app that acts on behalf of the person and has no scopes. The account must already exist in flok's database: it's seeded, and there is no sign-up path. The agents' GitHub App stays separate: it acts on **GitHub resources** (repositories, issues, pull requests). The OAuth app only signs people in to **flok**.

## Context

- The run viewer ([platform-services#59](https://github.com/flok-ai/platform-services/issues/59)) shows runs, steps, transcripts and cost. Transcripts can contain repository content and command output, so the viewer needs sign-in before anyone else can reach it.
- flok already has a GitHub App: `flok-ai[bot]`. It holds repository permissions, and the [token broker](../reference/token-broker.md) mints short-lived installation tokens from it for agent pods ([ADR-012](./012-agent-identity-commits-vs-github-tokens.md)). It acts **as itself**.
- Agent pods authenticate to platform services with ServiceAccount tokens ([ADR-017](./017-serviceaccount-caller-authentication.md)). Humans have no way in yet.
- Decided 2026-11-21: use `nuxt-auth-utils` with GitHub sign-in. Never build authentication from scratch.

## Decision

**A separate GitHub OAuth app verifies the person's GitHub identity. platform services accept them only if that identity matches an existing flok account, and then keep flok's own session. GitHub's token is used once, at sign-in, and then discarded.**

| | GitHub App `flok-ai[bot]` | GitHub OAuth app (viewer) |
|---|---|---|
| Acts | as itself, a bot identity | on behalf of the signed-in human |
| Used by | token broker, for agent pods | platform services, for the viewer |
| GitHub permissions | per role, on installed repositories | none: no scopes, so public profile only |
| Domain | GitHub resources | flok |
| What GitHub decides | what the agent may do on GitHub | only who the person is |

### Target design

- **GitHub sign-in:** GitHub OAuth through `nuxt-auth-utils` (`defineOAuthGitHubEventHandler`). The app requests **no scopes**. Without scopes, an OAuth token grants read-only access to public information, and flok only needs the user's identity.
- **flok accounts:** a users table in platform services' database. Each row is matched on the **numeric GitHub user ID**, not the login, because logins can be renamed and a freed login can be claimed by someone else. **No sign-up path:** accounts are seeded in the database, not configured through an environment variable. A valid GitHub sign-in without a matching account is refused.
- **Session:** flok's own **sealed cookie** (encrypted with a session password from Key Vault). The cookie holds the flok user, not GitHub's token. GitHub's access token is not stored.
- **Account check at sign-in only.** Sign-in updates the account matched on the GitHub ID and refuses unknown IDs. Per request, only the session is checked. Same pattern as the human developer's Tally Split app ([sign-in handler](https://github.com/julie-ng/tally-split-ai/blob/main/server/api/auth/github.get.js), [request guard](https://github.com/julie-ng/tally-split-ai/blob/main/server/utils/guards/require-authentication.js)).
- **Separation from agents (ADR-017):** agent API routes accept only ServiceAccount tokens. Viewer pages and their API routes accept only a user session. Neither accepts the other.
- **Owner:** the OAuth app belongs to the `flok-ai` organization. Its client ID, client secret and the session password live in Key Vault and are mounted into platform services ([infrastructure#47](https://github.com/flok-ai/infrastructure/issues/47)).

### MVP / POC scope

- One account, seeded in the database: the human developer.
- **No authorization model.** Every signed-in user can see every run. Roles and per-resource permissions on flok resources need their own decision once there is more than one user.
- How the viewer is reached (port-forward or a public URL) is decided separately ([infrastructure#48](https://github.com/flok-ai/infrastructure/issues/48)). It sets the OAuth app's callback URL.

## Alternatives considered

| Alternative | Status |
|---|---|
| Reuse the agents' GitHub App for sign-in | Rejected: GitHub Apps can sign users in, but the human session would depend on the agents' App and its client secret. Human access and agent access would share a credential, against the separation in ADR-017. |
| A second GitHub App with no permissions | Rejected. GitHub generally recommends GitHub Apps over OAuth apps, mainly because their user tokens expire and can be refreshed. That matters only if GitHub's token is the session. Here flok keeps its own session and discards GitHub's token after sign-in, so the advantage doesn't apply. The OAuth app is simpler and is what `nuxt-auth-utils` documents. |
| Accept anyone who is a member of the `flok-ai` organization | Rejected: who has a flok account would be decided by a GitHub setting, and reading private memberships needs the `read:org` scope. |
| Accounts listed in an environment variable | Rejected: accounts live in the database, like the rest of flok's state. |
| Own username and password authentication | Rejected: never build authentication from scratch. |

## Consequences

### Positive

- A clear split: GitHub answers "who is this?", flok answers "is this a flok user?" and owns the session. Changing the identity provider later doesn't change flok's accounts.
- The OAuth app has no access to repositories, so a leaked client secret or session password exposes no GitHub resources.
- Human and agent credentials share nothing.

### Accepted trade-offs

- Three new long-lived secrets in Key Vault: the OAuth client ID, the client secret and the session password.
- A GitHub account is required to use the viewer.
- The session cookie is stateless and the account is checked only at sign-in, so a deleted account keeps its session until the cookie expires.

## Open

- Callback URL and exposure ([infrastructure#48](https://github.com/flok-ai/infrastructure/issues/48)).
- Authorization for flok resources, once there is more than one user: a separate decision.

**Resolved 2026-12-04:** the account is checked at sign-in only (Target design).

## Verification

Built: both issues were closed on 2026-12-04 and 2026-12-05, and the run viewer behind GitHub sign-in was part of the 2026-12-08 milestone ([flok#35](https://github.com/flok-ai/flok/issues/35)). No step-by-step verification is recorded here.

## Sources

- [Differences between GitHub Apps and OAuth apps](https://docs.github.com/en/apps/oauth-apps/building-oauth-apps/differences-between-github-apps-and-oauth-apps)
- [Scopes for OAuth apps](https://docs.github.com/en/apps/oauth-apps/building-oauth-apps/scopes-for-oauth-apps): "(no scope) Grants read-only access to public information"
- [nuxt-auth-utils](https://github.com/atinux/nuxt-auth-utils)
