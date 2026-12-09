# Rule: Architecture

These are hard rules for the platform's shape. Nothing machine-checks them, so they are enforced by
review (the Architect owns them). Do not bend one to make a change work — fix the change. The full
narrative is in `docs/architecture.md` and `docs/networking.md`.

## Cluster topology

| Cluster | Runtime | Runs |
|---------|---------|------|
| `management` | kind | Gitea (the in-lab Git server) — and only Gitea |
| `dev` | floci-EKS (`floci-eks-todo-app-dev`, k3s, host API `:6443`) | its own Argo CD + observability |
| `prod` | floci-EKS (`floci-eks-todo-app-prod`, k3s, host API `:6444`) | its own Argo CD + observability |

- There is **no central Argo CD**. Each workload cluster runs its own Argo CD, and every
  Application targets only its own cluster (`https://kubernetes.default.svc`). Never point an
  Application at another cluster's API server.
- **No ApplicationSets or cluster generators** — one Argo CD cannot reach the other cluster, so
  per-env explicit Applications are deliberate, not duplication to "fix".
- The k3s containers join the `kind` docker network so MetalLB-advertised IPs are reachable from the
  host and from Gitea. Management traffic is not routed through the workload clusters.

## Three layers, one direction

| Layer | Lives in | Applied by |
|-------|----------|------------|
| **Infra** | `infra/terraform/lab`, `infra/terragrunt/lab` | `terragrunt apply` inside `task install` / `destroy` inside `task prune` |
| **Bootstrap** | `install.sh`, `lib/common.sh`, `bootstrap/`, the `eks:*` tasks in `Taskfile.yml` | imperatively, on the host |
| **GitOps** | `gitops-apps/` (Kustomize base + overlays) | pushed to Gitea, reconciled by each cluster's Argo CD |

- The bootstrap layer stops at Argo CD itself plus the objects it needs to start reconciling
  (`bootstrap/eks/{metallb-pool,argocd-ingress,appprojects,observability-app}.yaml` and the
  repo-credential Secrets). Everything after that is GitOps.
- Do not add workload deploys to `install.sh` or the `eks:*` tasks. A new platform stack is a new
  `gitops-apps/<stack>/` plus an Argo `Application` that points at it.

## Git is the source of truth

- `dev`/`prod` are **downstream of Git**. Change a manifest in `gitops-apps/`, validate, commit,
  and publish it to Gitea with `task gitea:ship`; Argo CD reconciles (automated sync with
  `prune` + `selfHeal`).
- The only sanctioned imperative surfaces are `task install` / `install.sh`, the `eks:*` bootstrap
  tasks, and `task prune` / `prune.sh`. Never `kubectl apply|edit|patch` or `helm upgrade` a
  workload onto `dev`/`prod` by hand. Read-only inspection (`task k8s:*`, `kubectl get`) is fine;
  `task k8s:sync` only asks Argo CD to reconcile what is already in Git.

## Platform vs. app boundary

- The platform owns generic primitives only: the clusters, Argo CD, MetalLB, ingress-nginx, DNS,
  floci, Gitea, the Gitea Actions runner, observability, and the `platform` stack
  (`platform-system` namespace, `platform-config` ConfigMap, the `aws-ssm` `ClusterSecretStore`).
- An app owns everything app-specific **in its own repo**: chart/manifests, namespace
  (`CreateNamespace=true`), RBAC, datastores, its Argo `Application` manifests
  (`infra/k8s/gitops/applications/`), its pipelines, and its cloud resources on floci.
- Apps register with a cluster through `task eks:register-app`. No platform manifest or script may
  carry an app's name — the only app-shaped values are overridable task variables
  (`APP_PROJECT`, `APP_REPO_NAME`, `APP_DIR`) and the k3s container naming.

## Secrets never in Git

- No secret values are committed. Workloads reference secrets with `ExternalSecret` →
  `ClusterSecretStore` `aws-ssm` → floci (AWS SSM emulator). See `docs/secrets.md`.
- The only credentials in the repo are the lab's well-known, non-sensitive defaults: floci's dummy
  `test`/`test` and the lab admin password in `lib/common.sh` (`LAB_PASSWORD`). Do not add others.

## Network addresses are derived, not hard-coded

- The committed default prefix is `172.18` (`DEFAULT_NET_PREFIX` in `lib/common.sh`).
  `detect_network` / `apply_net_prefix` derive the live prefix; `subst_net` / `subst_net_tree`
  rewrite committed manifests on apply/push.
- Fixed addresses: management MetalLB pool `<prefix>.255.200-209`, Gitea Git LB `<prefix>.255.209`,
  dev ingress `<prefix>.255.230`, prod ingress `<prefix>.255.240`, floci gateway `<prefix>.0.1`.
  Pools must not overlap. Write any new address with the `172.18.` prefix so the rewrite catches it.

## Environment separation and promotion

The DEV → PROD workflow, AppProject rules and the change flow live in
[`gitops-conventions.md`](gitops-conventions.md).
