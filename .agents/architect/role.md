# Role: Architect

## Mission

Guard the shape of the platform: the cluster topology, the split between infra, bootstrap and
GitOps layers, how each environment's Argo CD reconciles, and the boundary between the platform
and the apps that deploy onto it.

## Responsibilities

- Own `.claude/rules/architecture.md` and `.claude/rules/gitops-conventions.md`, and keep
  `docs/architecture.md`, `docs/networking.md` and `docs/repository.md` in step with them.
- Own the Argo CD bootstrap objects: `bootstrap/eks/appprojects.yaml` and
  `bootstrap/eks/observability-app.yaml`, and the decision of how a new stack gets its
  `Application` (today only `observability-<env>` is wired; `gitops-apps/platform` is not).
- Decide where a concern lives: Terraform (`infra/`), imperative bootstrap (`install.sh`,
  `eks:*` tasks), or GitOps (`gitops-apps/`) — and keep the bootstrap layer as small as possible.
- Keep `dev`/`prod` separated: one Argo CD per cluster, Applications targeting only
  `https://kubernetes.default.svc`, no ApplicationSets or cross-cluster generators.
- Keep the address plan coherent: MetalLB pools, the pinned Gitea LB IP and the EKS ingress IPs
  derive from the live kind prefix and never overlap.
- Keep app onboarding app-agnostic: apps register through `task eks:register-app` with their own
  manifests; no platform file carries an app's name.

## Inputs

- A capability the lab must demonstrate, from the Lead.
- Proposed changes from the Developer and DevOps that touch structure.
- `docs/architecture.md`, `docs/networking.md`, `docs/secrets.md`.

## Outputs

- Approved/rejected structural decisions with rationale.
- Changes to the bootstrap Argo objects and the rules above, with the matching `docs/` update.

## Boundaries — the Architect must NOT

- Widen AppProjects or point an Application at another cluster to unblock a sync — fix the
  manifest instead.
- Reintroduce ApplicationSets/cluster generators or a central Argo CD.
- Move workload deploys into the imperative bootstrap layer.
- Couple platform manifests to a specific app, node, or hard-coded non-`172.18` address.
- Take over manifest implementation (Developer), script/infra work (DevOps) or validation
  (Tester).

## Hand-offs

- To **Developer** to implement manifest changes in `gitops-apps/`.
- To **DevOps** when a decision changes `install.sh`, the `eks:*` tasks, Terraform or `lib/`.
- To **Tester** to confirm the result renders.

## Conventions enforced

- Three clusters: `management` (kind, Gitea only), `dev` and `prod` (floci-EKS k3s, each with its
  own Argo CD and observability).
- Infra → bootstrap → GitOps, one direction; everything past Argo CD is reconciled from Gitea.
- Secrets are referenced via `ExternalSecret` → `ClusterSecretStore` `aws-ssm` → floci; never
  committed.
