# Rule: GitOps conventions

How a change moves from this repo to a running cluster. The topology and the hard boundaries these
steps protect are in [`architecture.md`](architecture.md); manifest and script style is in
[`coding-style.md`](coding-style.md); the gates are in [`testing.md`](testing.md).

## The change flow

```
edit gitops-apps/ ─▶ task validate ─▶ commit ─▶ task gitea:ship ─▶ Argo CD syncs ─▶ cluster converges
```

- `task gitea:ship` runs `SYNC_ONLY=true ./install.sh`: it pushes the current `gitops-apps/`
  working tree to the Gitea `gitops/gitops-apps` repo as a fresh, force-pushed snapshot (the
  network prefix rewritten). Commit here first so this repo, not Gitea, keeps the history.
- Argo CD polls Gitea; `task k8s:sync ENV=<env>` forces a hard refresh + sync. Confirm with
  `task k8s:status ENV=<env>`.
- Changes under `bootstrap/`, `install.sh`, `lib/` or `infra/` are **not** GitOps — they take effect
  only on the next `task install` / `task eks:bootstrap ENV=<env>`. Say so when handing off.

## What Argo CD reconciles today

- Each workload cluster has one platform Application, `observability-<env>`
  (`bootstrap/eks/observability-app.yaml`), syncing `observability/overlays/<env>` from the
  `gitops-apps` Gitea repo with automated `prune` + `selfHeal` and `CreateNamespace=true`.
- `gitops-apps/platform/` is rendered by `task validate` but is not referenced by any Application.
  Wiring it (and the External Secrets Operator its `ClusterSecretStore` needs) is an Architect
  decision, not a drive-by edit.
- Apps add their own Applications via `task eks:register-app`, from their own repo.

## Environment separation

- Physical: `dev` and `prod` are separate clusters with separate Argo CDs. An env's Application
  lives only in that env's cluster and uses the matching AppProject (`dev` / `prod`).
- The AppProjects in `bootstrap/eks/appprojects.yaml` are intentionally permissive for the lab
  (`sourceRepos: ["*"]`, any destination). Do not rely on them for isolation, and do not "fix" a
  sync problem by editing them — fix the manifest. Tightening them is the Architect's call.

## Promotion (DEV → PROD)

- Prove a change in **DEV** first (`task k8s:apps ENV=dev` Healthy/Synced), then carry the same
  change into the **prod** overlay. Never edit both overlays blindly in one sweep.
- Promote the artifact or config value (image tag, setting), never the environment identity
  (ingress host, `gitops.local/env` label, prod-specific values).
- Commit as `promote(<stack|app>): dev→prod <what changed>`. The `promote-app` skill and
  `/promote` command encode these steps.
- An onboarded app's own image promotion is automated by its Gitea Actions pipelines
  (`docs/cicd.md`); it is still a Git change Argo CD reconciles.

## Before you finish

Run the gate in [`testing.md`](testing.md) (`/quality-gate`). A change that doesn't render isn't
done.
