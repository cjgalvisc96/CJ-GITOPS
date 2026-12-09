---
description: Run the full pre-commit gate — kustomize renders, script lint, terraform fmt, and (when relevant) helm renders, YAML parse and the docs build.
---

# Command: quality-gate

Run the full static gate. This repo has no CI workflow of its own, so this gate **is** the CI: it
must pass before any commit or `task gitea:ship`. Static only — it never touches a cluster.
Do not modify files while running it.

## Run

```bash
task validate && terraform fmt -check -recursive infra/terraform
```

Then, depending on what the change touched (see `.claude/rules/testing.md`):

```bash
# docs/ or mkdocs.yml changed — remove site/ afterwards (it is git-ignored output)
task docs:build && rm -rf site

# bootstrap/ Helm values or a chart version in lib/common.sh changed,
# or non-Kustomize YAML under bootstrap/ changed:
#   run steps 2-3 of the validate-manifests skill
```

## What each step checks

| Step | Checks |
|------|--------|
| `task validate:kustomize` | `kustomize build` of every overlay in `KUSTOMIZE_DIRS` (`gitops-apps/{platform,observability}/overlays/{dev,prod}`) |
| `task validate:scripts` | `bash -n` + `shellcheck -x` on `install.sh`, `prune.sh`, `lib/common.sh` |
| `terraform fmt -check` | formatting of `infra/terraform/lab` |
| `task docs:build` | MkDocs (Material) builds `mkdocs.yml` + `docs/` through `uvx` at pinned versions |
| Helm / YAML steps | `helm template` of Gitea and ingress-nginx with their values; every `*.yaml` under `bootstrap/` and `gitops-apps/` parses |

## Pass criteria

- Every overlay renders; every script passes `bash -n`.
- `shellcheck`: no findings at warning severity or above. Note `validate:scripts` prints
  `(shellcheck not installed; skipped)` whenever shellcheck exits non-zero, so read the output —
  today only info-level `SC2015`/`SC2016`/`SC2086` findings exist.
- `terraform fmt -check` exits 0; the docs build exits 0; Helm renders and YAML parse succeed.

## Report

One line per step: `OK` / `FAIL` / `SKIPPED (not touched)`, then a single verdict. On failure, show
the offending path and error and propose the minimal fix.

## If it fails

- **Render / parse** → fix the manifest; never drop the overlay from `KUSTOMIZE_DIRS`.
- **Lint / fmt** → fix the script or `.tf`; do not add `|| true` or disable checks.
- **Docs** → fix the page or the nav entry in `mkdocs.yml`.

Do not commit or ship on a red gate. Post-sync health (`task k8s:status`, `task dns:test`) is a
separate step — use `/status` when a lab is running.
