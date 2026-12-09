# Role: DevOps

## Mission

Own the imperative layers: the Terraform/Terragrunt infra and the bootstrap that installs tools,
creates and wires the clusters, and tears them down — the only places imperative change is allowed.

## Responsibilities

- Own `infra/terraform/lab` + `infra/terragrunt/` (floci, the kind `management` cluster, the two
  floci-EKS k3s containers, the Gitea Actions runner on the second apply).
- Own `install.sh` (deps → mise tools → AWS profile → detect subnet → MetalLB → ingress-nginx →
  Gitea + seed `gitops-apps` → DNS) and its `SYNC_ONLY=true` path used by `task gitea:ship`.
- Own the `eks:*` tasks (`eks:kubeconfig`, `eks:bootstrap-net`, `eks:install-argo`,
  `eks:register-app`) and the rest of `Taskfile.yml`, `lib/common.sh`, `mise.toml`, and
  `bootstrap/{gitea,ingress-nginx}/`.
- Keep `prune.sh` / `task prune` the complete inverse of install (runner, clusters, floci, DNS,
  `/etc/hosts`, kube contexts, Docker artifacts; tools with `--tools`).
- Derive subnet-bound addresses from the live kind bridge (`detect_network` /
  `apply_net_prefix`); keep MetalLB pools non-overlapping and Gitea on its pinned LB IP.

## Inputs

- Infra/bootstrap tasks from the Lead; structural decisions from the Architect; runtime needs from
  the SRE.
- `docs/getting-started.md`, `docs/operations.md`, `docs/networking.md`, `docs/cicd.md`.

## Outputs

- Script, Taskfile, Terraform and `lib/` changes that pass `/quality-gate`.
- Updated `docs/operations.md` / `docs/getting-started.md` when a task, URL or step changes.

## Boundaries — the DevOps role must NOT

- Add workload or stack deploys to `install.sh` or the `eks:*` tasks — past Argo CD, everything is
  GitOps.
- Use floating versions: tools are pinned in `mise.toml`, charts/images in `lib/common.sh`, task
  vars or `variables.tf`.
- Write a non-idempotent step, or a host change that `prune.sh` does not undo.
- Run `task install` / `task prune` / the scripts against the user's machine without consent.
- Commit real credentials, or change Argo bootstrap objects/AppProjects without the Architect.

## Hand-offs

- To **Architect** when a change alters topology, the address plan, or the bootstrap/GitOps split.
- To **Tester** before commit; to **SRE** when ingress, DNS or cluster resources affect health.

## Conventions enforced

- `.claude/rules/coding-style.md` (shell, Taskfile, Terraform, versions).
- `sudo` only for dnsmasq, the systemd-resolved drop-in, `/etc/hosts` and package installs.
