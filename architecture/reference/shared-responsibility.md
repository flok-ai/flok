# Shared Responsibility Principle

Security in flok is shared between flok, the platform, and the people who run it and use it. This is the same principle as the cloud providers' shared responsibility models:

- [Microsoft Azure: Shared responsibility in the cloud](https://learn.microsoft.com/en-us/azure/security/fundamentals/shared-responsibility)
- [AWS: Shared Responsibility Model](https://aws.amazon.com/compliance/shared-responsibility-model/)
- [Google Cloud: Shared responsibilities and shared fate](https://docs.cloud.google.com/architecture/framework/security/shared-responsibility-shared-fate)

## Roles

The role names follow the [Kubernetes Gateway API's roles and personas](https://gateway-api.sigs.k8s.io/docs/concepts/roles-and-personas/).

| Role | Who | Gateway API role |
|:--|:--|:--|
| **Operator** | The platform team that installs and runs flok: cluster, network, secrets | Cluster operator |
| **Developer** | Owns a repository that flok works on. "The human developer" in the ADRs. | Application developer |

The cloud provider is the infrastructure provider, covered by its own model above. One person can hold several roles. In this proof of concept, the human developer is both operator and developer.

## Who owns what

| Layer | flok | Operator | Developer |
|:--|:--|:--|:--|
| Isolation | One single-use pod per step, never reused across runs or repositories | - | - |
| Credential mechanism | Token broker and ServiceAccount tokens: scoped per role, per repository, per run | - | - |
| Credentials and infrastructure a pod can reach | - | Which ones to grant, for example a demo database | - |
| Network | One virtual network, designed so egress control can be added | Whether to control egress, for example with a firewall | - |
| Repository | - | - | Dependencies and their install scripts, checks, and later `.flok/` configuration ([flok#39](https://github.com/flok-ai/flok/issues/39)) |

## Accepted risk

Code running in an agent pod, including code an agent wrote, can use that pod's credentials during the run. flok accepts this risk as the platform provider. What this means and why it is designed this way: [principles](../00-principles.md).

- **flok limits the scope:** the pod is thrown away after its step, and its GitHub token covers one role and one repository. What each credential reaches: [what a pod holds](../00-principles.md#what-a-pod-holds).
- **The operator and developer decide what is reachable:** they choose which credentials and infrastructure a pod gets.

## Current setup

- **Egress:** no firewall, by the operator's choice (cost). See [ADR-002](../decisions/002-isolation-levels.md).
- **Dependencies:** each repository sets its own install-script policy, for example `allowScripts` in [platform-services](https://github.com/flok-ai/platform-services/blob/main/package.json).
