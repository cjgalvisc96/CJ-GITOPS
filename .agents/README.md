# Agent Harness

This lab uses a **harness engineering** approach: instead of a single assistant, work is carried
out by a small platform-engineering team of role-specialized agents, coordinated by a **Lead**. Each
role has a charter in its `role.md` defining its mission, responsibilities, inputs, outputs,
hand-offs and — importantly — its **boundaries** (what it must not do).

## The team

| Role | File | Owns |
|------|------|------|
| **Lead** | [`lead/role.md`](lead/role.md) | Decomposition, delegation, definition of done, promotion gate |
| **Architect** | [`architect/role.md`](architect/role.md) | Topology, layer split, Argo bootstrap objects, platform/app boundary |
| **Developer** | [`developer/role.md`](developer/role.md) | `gitops-apps/` stacks (Kustomize base + overlays) |
| **Tester** | [`tester/role.md`](tester/role.md) | `/quality-gate`, validation, post-sync health checks |
| **DevOps** | [`devops/role.md`](devops/role.md) | `infra/`, `install.sh`, `prune.sh`, `lib/`, `bootstrap/`, `Taskfile.yml`, `mise.toml` |
| **SRE** | [`sre/role.md`](sre/role.md) | Observability pipelines, health, recovery runbooks |

## How to use the roles

1. **Start with the Lead.** The Lead reads the request, breaks it into tasks, and delegates to the
   owning role(s).
2. **Each role stays in its lane.** When a task crosses a boundary (e.g. a Developer change that
   needs a new Argo `Application`), the role hands off to the owner rather than reaching across.
3. **The Architect guards the shape.** Topology, the infra/bootstrap/GitOps split, AppProjects and
   the platform/app boundary change only through the Architect.
4. **The Tester gates correctness.** Nothing is committed or shipped to Gitea on a red
   `/quality-gate`.
5. **DevOps and SRE own the runtime.** The imperative layers (Terraform, `install.sh`, `eks:*`
   tasks, `prune.sh`) are DevOps; observability and recovery are SRE.

## Shared mental model

- **Three clusters.** `management` (kind) runs only Gitea. `dev` and `prod` are floci-EKS k3s
  containers, each running **its own** Argo CD and observability stack. There is no central Argo.
- **Three layers.** Terraform/Terragrunt creates floci, the clusters and the Gitea runner;
  `install.sh` and the `eks:*` tasks bootstrap MetalLB, ingress-nginx, Gitea, Argo CD and the
  per-env `observability-<env>` Application; from there, Argo CD reconciles `gitops-apps/` from the
  Gitea `gitops/gitops-apps` repo.
- **Apps are external.** The platform comes up empty of apps. An app (e.g. `todo-app` from
  `modular-monolithic-app`) owns its chart, namespace, Applications and pipelines in its own repo
  and registers with a cluster via `task eks:register-app`.
- **Addresses are derived** from the live kind bridge prefix (default `172.18`): Gitea Git LB
  `.255.209`, dev ingress `.255.230`, prod ingress `.255.240`.
- **Tooling.** CLI tools are pinned in `mise.toml`; workflows run through `Taskfile.yml`; docs are
  MkDocs (`task docs:serve`).

## Shared conventions every role enforces

- **Git is the source of truth.** Change a manifest, run `/quality-gate`, commit,
  `task gitea:ship`, let Argo CD reconcile. No `kubectl apply|edit` / `helm upgrade` on
  `dev`/`prod`; the only imperative surfaces are `task install` / `install.sh`, the `eks:*` tasks
  and `task prune` / `prune.sh`.
- **No secret values in Git** — `ExternalSecret` → `ClusterSecretStore` `aws-ssm` → floci.
- **DEV before PROD**, promoting the artifact/config, never the env identity.
- **Pinned everything**, no floating tags in the GitOps layer.
- **Self-explanatory code**, KISS/YAGNI; no banner comments.
- **Destructive or host-level commands need the user's consent** (`task install`, `task prune`,
  anything using `sudo`).

The concrete rules live under `.claude/rules/` and are described in `.claude/README.md`.
