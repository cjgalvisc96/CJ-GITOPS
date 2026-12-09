# GitOps Enterprise Lab

A fully local, reproducible multi-cluster GitOps platform. One command builds a kind
`management` cluster running Gitea plus two **floci-EKS** workload clusters, `dev` and `prod`
(k3s containers emulating EKS on [floci](https://github.com/floci-io/floci), a local AWS emulator).
Each workload cluster runs its own Argo CD and observability stack, reconciling from Gitea. No
cloud account required.

This repo is the **platform**. It comes up empty of apps; applications live in their own repos and
deploy onto it.

## Prerequisites

- **Linux** with **Docker** running and usable by your user. MetalLB LoadBalancer IPs on the kind
  Docker network must be routable from the host.
- **git** and **curl**.
- **[mise](https://mise.jdx.dev)** and **[Task](https://taskfile.dev)** to drive the workflows.
  `task tools` installs the rest of the pinned toolchain from `mise.toml` (kubectl, kind, helm,
  argocd, kustomize, terraform, awscli, trivy, uv, …).
- **Terragrunt** on your `PATH` — `task install` and `task prune` call it, and it is not pinned in
  `mise.toml`.
- **sudo** — the installer runs a dnsmasq on `127.0.0.1:5300`, adds a systemd-resolved drop-in for
  `*.dev.local` / `*.prod.local`, writes a `# gitops-lab` block to `/etc/hosts`, and may install
  `dnsmasq` with your package manager.
- **Free host ports**: `4566` (floci), `6443` / `6444` (dev/prod k3s API), `5300` (dnsmasq), and
  `3000` briefly while Gitea is seeded. Host port 80 is not needed — ingress is served on MetalLB
  IPs, not host-mapped ports.
- Internet access on the first install (images, charts and upstream manifests are downloaded).

## Quick start

```bash
task tools      # install the pinned CLI toolchain (mise)
task install    # build the whole lab — idempotent, re-runnable
```

`task install` runs three stages:

1. **Infra** — Terragrunt (`infra/terragrunt/lab` → `infra/terraform/lab`) creates floci, the kind
   `management` cluster and the floci-EKS `dev` / `prod` clusters; a second apply adds the Gitea
   Actions runner once Gitea issues a token.
2. **Management layer** — `install.sh` installs MetalLB, ingress-nginx and Gitea, seeds the
   `gitops/gitops-apps` repo, and wires DNS.
3. **Per-EKS bootstrap** — `task eks:bootstrap ENV=dev|prod` installs MetalLB, ingress-nginx,
   Argo CD and the `observability-<env>` Application into each workload cluster.

## URLs and logins

Everything is plain `http://`; DNS is wired by the installer.

| URL | What | Login |
|-----|------|-------|
| <http://gitea.dev.local> | Gitea (Git server, management cluster) | `adminlocal` / `adminlocal1` |
| <http://argo.dev.local> | Argo CD — dev | `admin` / `task argo:password ENV=dev` |
| <http://argo.prod.local> | Argo CD — prod | `admin` / `task argo:password ENV=prod` |
| <http://grafana.dev.local> | Grafana — dev | `admin` / `adminlocal1` |
| <http://grafana.prod.local> | Grafana — prod | `admin` / `adminlocal1` |

Gitea's user is `adminlocal` because Gitea reserves `admin`. Argo CD's password is random per
cluster. Check every host with `task dns:test`.

## Onboard an app

Apps onboard themselves from **their own repo**. For the example `todo-app`
(`modular-monolithic-app`), with the lab running:

```bash
task gitea:create-repo   # create the app's repo in Gitea
task gitea:ship          # push it — the DEV pipeline builds, provisions and deploys
```

The app's Gitea Actions pipeline builds the image, provisions the app's own resources on floci,
and registers its Argo `Application`s with the dev cluster through this repo's
`task eks:register-app`. PROD is a manual promote from the app repo. See
[Launch](docs/launch.md) and [CI/CD](docs/cicd.md).

## Change the platform

```bash
# edit gitops-apps/<stack>/{base,overlays/<env>}
task validate              # render every overlay + lint the scripts
git commit -am "…"
task gitea:ship            # publish gitops-apps/ to Gitea; Argo CD reconciles
task k8s:status ENV=dev    # watch it land (task k8s:sync ENV=dev to force)
```

Prove a change in `dev` before carrying it into the `prod` overlay. See
[GitOps workflow](docs/workflow.md).

## Architecture at a glance

```
                 management (kind) — Gitea, gitops/gitops-apps repo
                              │  clone over pinned LB IP <prefix>.255.209
              ┌───────────────┴────────────────┐
              ▼                                ▼
   dev  (floci-EKS, ingress .230)    prod (floci-EKS, ingress .240)
   Argo CD + observability           Argo CD + observability
   + onboarded apps                  + onboarded apps
```

- **Per-cluster Argo CD** — no central Argo, no ApplicationSets; each cluster reconciles itself.
- **Kustomize base + per-env overlays** in `gitops-apps/` (`platform`, `observability`).
- **Observability** — OpenTelemetry → Prometheus / Loki / Tempo → Grafana, live before any app.
- **Secrets** — apps reference them with External Secrets backed by floci SSM (`aws-ssm`
  `ClusterSecretStore`); no secret values in Git.
- **Derived networking** — every address follows the live kind subnet (default `172.18`).
- **Pinned everything** — tools in `mise.toml`, charts and images in `lib/common.sh` and the
  manifests.

The clusters are downstream of Git: the only imperative surfaces are `task install` (Terragrunt +
`install.sh` + the `eks:*` tasks) and `task prune`.

## Documentation

The full docs are an MkDocs site in [`docs/`](docs/):

```bash
task docs:serve   # http://127.0.0.1:8080
```

Start with [Launch](docs/launch.md), [Getting started](docs/getting-started.md) and
[Architecture](docs/architecture.md); [Operations](docs/operations.md) lists every task.

## AI harness

The repo carries a Claude Code harness so agents work within the platform's rules:

- [`CLAUDE.md`](CLAUDE.md) — golden rules and everyday commands.
- [`.claude/`](.claude/README.md) — rules (architecture, GitOps conventions, coding style,
  testing), skills (`promote-app`, `validate-manifests`) and commands (`/quality-gate`,
  `/validate`, `/promote`, `/status`).
- [`.agents/`](.agents/README.md) — role charters (Lead, Architect, Developer, Tester, DevOps, SRE)
  with responsibilities, boundaries and hand-offs.

## Teardown

```bash
task prune       # Terragrunt destroy (runner, kind, floci-EKS, floci) + host cleanup (DNS, /etc/hosts, contexts)
task prune:all   # prune.sh --tools only: removes the lab's containers, DNS and contexts directly
                 # (no Terragrunt destroy) and uninstalls the mise-managed CLI tools
```
