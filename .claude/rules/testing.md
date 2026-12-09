# Rule: Testing

This repo has no unit tests and no CI workflow of its own (app pipelines run in Gitea Actions from
the app repos — see `docs/cicd.md`). "Testing" means static validation before a push and a health
check after Argo CD syncs. The runnable gate is `/quality-gate`
(`.claude/commands/quality-gate.md`).

## Static gates (required before any commit)

| Gate | Command | Required when |
|------|---------|---------------|
| Kustomize render | `task validate:kustomize` (part of `task validate`) | always — every overlay must build |
| Script lint | `task validate:scripts` (part of `task validate`) | always — `bash -n` + `shellcheck -x` on `install.sh`, `prune.sh`, `lib/common.sh` |
| Terraform format | `terraform fmt -check -recursive infra/terraform` | you touched `infra/` |
| Helm render | `helm template` with the pinned version + values (see the `validate-manifests` skill) | you touched `bootstrap/gitea/values.yaml`, `bootstrap/ingress-nginx/values.yaml` or a chart version in `lib/common.sh` |
| YAML parse | the `validate-manifests` skill, step 3 | you touched non-Kustomize YAML under `bootstrap/` |
| Docs build | `task docs:build` (then delete `site/`) | you touched `docs/` or `mkdocs.yml` |

- `task validate` renders the overlays and lints the scripts; despite its description it does not
  parse standalone YAML or render Helm — run those steps explicitly when they apply.
- `validate:scripts` prints `(shellcheck not installed; skipped)` both when shellcheck is missing
  **and** when it reports findings. Read the output above that line; new code must be clean at
  `shellcheck -S warning`.
- If a new overlay is added, add it to `KUSTOMIZE_DIRS` in `Taskfile.yml` in the same change.

## Dynamic checks (after `task gitea:ship` or `task install`, when a lab is running)

- `task k8s:status ENV=dev` and `ENV=prod` — every Argo application `Synced` + `Healthy`. These
  read `/tmp/floci-eks-<env>.kubeconfig`; write it with `task eks:kubeconfig ENV=<env>`.
- `task dns:test` — every lab host answers over http.
- Grafana (`http://grafana.<env>.local`) shows data from the `prometheus`, `loki` and `tempo`
  datasources (Tempo only once an app emits spans).
- Promotion: a DEV change is visible in `dev` and absent in `prod` until promoted.

Never run `task install`, `task prune`, `./install.sh` or `./prune.sh` just to test — they rebuild
or destroy the lab and need `sudo`. Ask first.

## Pass criteria

- No gate is skipped, weakened or worked around (no editing `KUSTOMIZE_DIRS` to drop a failing
  overlay, no `|| true` added to make a check pass).
- A failing render or lint is a defect in the change, not in the gate.
