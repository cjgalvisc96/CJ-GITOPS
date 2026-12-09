# Rule: Coding Style

Conventions actually used in `lib/`, `install.sh`, `prune.sh`, `Taskfile.yml`, `bootstrap/`,
`gitops-apps/` and `infra/`. Partly checked by `task validate:scripts` (`bash -n` + `shellcheck`)
and `terraform fmt -check`; the rest is review.

## Comments

- Code explains itself: clear names and structure over comments. No banner/section comments, no
  narration of *what* a line does.
- Keep the rare comment that records a non-obvious *why* — a workaround, a version constraint, a
  load-bearing marker (e.g. the `# gitops-lab` tag in `/etc/hosts`, which `prune.sh` deletes by).

## Shell (`install.sh`, `prune.sh`, `lib/common.sh`)

- Shebang `#!/usr/bin/env bash`. `install.sh` runs `set -euo pipefail`; `prune.sh` runs
  `set -uo pipefail` on purpose so teardown keeps going past failures.
- Scripts `cd "$(dirname "${BASH_SOURCE[0]}")"`, `source lib/common.sh`, then
  `ensure_mise_path`. Shared constants and helpers live in `lib/common.sh` — never redefine them.
- Output only through the helpers: `step` (stage header), `log`, `warn`, `err`, `die`. Use
  `require_cmd` for tool checks, `kc <cluster> …` / `ctx <cluster>` for kubectl against kind,
  `pkg_install` for system packages.
- One `snake_case` function per step, composed in `main()`; constants are `UPPER_SNAKE` and
  `export`ed from `lib/common.sh`. Declare function locals with `local`.
- **Idempotent and re-runnable**: `helm upgrade --install`, `kubectl apply`, create-or-ignore
  (`… || true`), marker-checked edits to user files. `prune.sh` must stay the complete inverse of
  what install creates.
- `sudo` only for host changes that need it (dnsmasq, systemd-resolved drop-in, `/etc/hosts`,
  package installs) — never for docker/kubectl/helm.
- Quote expansions; new code must be clean at `shellcheck -S warning` (existing findings are
  info-level `SC2015`/`SC2016`/`SC2086`).

## Versions

- CLI tools are pinned in `mise.toml`. Charts and bootstrap images are pinned in
  `lib/common.sh` (`GITEA_CHART_VERSION`, `INGRESS_NGINX_VERSION`, `METALLB_VERSION`, …) or as
  defaulted task vars (`ARGOCD_VERSION`, `METALLB_VERSION` in `eks:*`), and Terraform images in
  `infra/terraform/lab/variables.tf`.
- Container images in `gitops-apps/` carry an explicit tag — no `latest` in the GitOps layer.
- Bump a version in exactly one place; if a value is mirrored (e.g. `LAB_PASSWORD` and the Grafana
  admin password in `gitops-apps/observability/base/grafana.yaml`), update both.

## Taskfile

- `group:action` names (`validate:kustomize`, `eks:bootstrap`, `k8s:status`), each with a `desc`.
- Env-scoped tasks take `ENV=dev|prod` (default `dev`); override knobs are vars with
  `| default "…"`. Multi-line task scripts that must fail fast start with `set -euo pipefail`, as
  the `eks:*` tasks do.

## Kubernetes YAML and Kustomize

- Two-space indent, one resource per document, `---` between documents in a file.
- Every stack is `gitops-apps/<stack>/base/` + `overlays/{dev,prod}/`. The base is env-neutral; the
  overlay adds `commonLabels: gitops.local/env: <env>`, sets `namespace:` where the stack is
  namespaced, and holds env-specific objects (ingress) and JSON6902 `patches`.
- Ingress hosts are `<svc>.<env>.local` with `ingressClassName: nginx` and
  `nginx.ingress.kubernetes.io/ssl-redirect: "false"` (the lab is http-only).
- Platform labels use the `gitops.local/` prefix (`gitops.local/env`, `gitops.local/tier`).
- Pods that expose metrics carry `prometheus.io/{scrape,port,path}` annotations; the OTel
  Collector discovers them — no per-app scrape config.
- Bootstrap manifests that need per-env values use `__UPPER_SNAKE__` placeholders
  (`__ENV__`, `__EKS_LB_IP__`, `__GITEA_REPO_URL__`) rendered with `sed` by the task that applies
  them.

## Terraform / Terragrunt

- `terraform fmt` clean. Every variable has `description`, `type` and (where optional) `default`.
- Terragrunt keeps state local under `infra/terraform/.lab-state/` (git-ignored); the root
  `infra/terragrunt/terragrunt.hcl` supplies common inputs (`repo_root`).
- Lab docker resources carry the `com.docker.compose.project` label so `prune.sh` can find them.

## Design discipline

- Smallest change that satisfies the request (KISS/YAGNI). No new abstraction, wrapper script or
  tool for a hypothetical need; overengineering is a defect.
