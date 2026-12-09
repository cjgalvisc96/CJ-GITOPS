# CLAUDE.md

Local multi-cluster GitOps platform: a kind `management` cluster running Gitea plus two floci-EKS
(k3s) workload clusters, `dev` and `prod`, each with its own Argo CD and an OTel → Prometheus /
Loki / Tempo → Grafana stack. Apps live in their own repos and deploy onto it.

## Golden rules

- **Git is the source of truth.** Change `gitops-apps/`, validate, commit, `task gitea:ship`, let
  Argo CD reconcile. Never `kubectl apply|edit` / `helm upgrade` onto `dev`/`prod`.
- **Imperative only in the bootstrap**: `infra/` (Terragrunt), `install.sh`, the `eks:*` tasks,
  `prune.sh`. No workload deploys there.
- **One Argo CD per cluster, no ApplicationSets**; no app names in platform code; DEV before PROD.
- **No secret values in Git** — `ExternalSecret` → `ClusterSecretStore` `aws-ssm` → floci.
- **Ask before** `task install`, `task prune`, `./install.sh`, `./prune.sh` — they rebuild or
  destroy the lab and use `sudo` on the host.

Details: `.claude/rules/{architecture,gitops-conventions,coding-style,testing}.md`.
Personas: `.agents/`. How-to: `.claude/skills/{promote-app,validate-manifests}/`.
Gate: `/quality-gate`.

## Commands (Taskfile)

```bash
task validate                                   # kustomize build every overlay + bash -n/shellcheck
terraform fmt -check -recursive infra/terraform # when infra/ changes
task docs:build                                 # when docs/ changes (then rm -rf site)
task gitea:ship                                 # publish gitops-apps/ to Gitea (lab running)
task k8s:status ENV=dev                         # in-EKS Argo app health (also ENV=prod)
task k8s:sync ENV=dev                           # hard-refresh + sync Argo apps
task docs:serve                                 # http://127.0.0.1:8080
```

## Layout

```
infra/        terraform/lab + terragrunt/lab — floci, kind management, floci-EKS dev/prod, runner
install.sh    management layer: MetalLB, ingress-nginx, Gitea + seed gitops-apps, DNS
prune.sh      host cleanup (DNS, /etc/hosts, contexts, docker artifacts, --tools)
lib/          common.sh — pinned versions, network derivation, log/kc helpers
bootstrap/    eks/ (Argo ingress, AppProjects, MetalLB pool, observability Application), gitea/, ingress-nginx/
gitops-apps/  Kustomize stacks: platform, observability (base + overlays/{dev,prod})
docs/         MkDocs site (mkdocs.yml)
```

## Gotchas

- `task gitea:ship` force-pushes a fresh snapshot of `gitops-apps/` to Gitea — commit here first.
- Only `observability-<env>` is wired to Argo CD; `gitops-apps/platform` renders but no
  Application syncs it.
- `task k8s:*` reads `/tmp/floci-eks-<env>.kubeconfig` — create it with
  `task eks:kubeconfig ENV=<env>`.
- `task validate:scripts` prints "shellcheck not installed; skipped" whenever shellcheck reports
  findings — read its output.
- Write new addresses with the `172.18.` prefix; `subst_net` rewrites it to the live kind subnet.
