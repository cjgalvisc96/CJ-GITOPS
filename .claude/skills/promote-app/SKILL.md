---
name: promote-app
description: Promote a proven change from DEV to PROD the GitOps way — diff the dev vs prod Kustomize overlay, copy the proven change (image tag, config value) into the prod overlay, validate, commit, and ship to Gitea so the PROD cluster's Argo CD syncs it. Use when asked to promote/release a platform stack to production.
---

# Skill: Promote DEV → PROD

Promotion is a **Git change**, not a cluster action. `dev` and `prod` each run their own Argo CD,
so promoting means editing the prod overlay. Follow `.claude/rules/gitops-conventions.md`.

## Scope

- **Platform stacks in this repo** (`gitops-apps/observability`, `gitops-apps/platform`): use this
  skill.
- **An onboarded app** (e.g. `todo-app`): its image promotion is the app repo's manual `promote`
  Gitea Actions workflow (`docs/cicd.md`). Nothing to edit here.

## Inputs

- The stack being promoted and what changed (image tag, config value).

## Steps

1. Show what differs between the environments:
   ```bash
   diff -ru gitops-apps/<stack>/overlays/dev gitops-apps/<stack>/overlays/prod || true
   ```
   A change made in `base/` already applies to both envs — there is nothing to promote; it must
   have been proven in DEV before it was shipped.
2. Confirm the change is healthy in DEV first (`task k8s:apps ENV=dev` shows the stack's
   Application `Synced` + `Healthy`), or ask the user to confirm.
3. Apply the same change to the **prod** overlay only. Keep prod identity intact (ingress host
   `*.prod.local`, `gitops.local/env: prod`, prod-only patches) — promote the artifact/config, not
   the environment.
4. Validate: run `/quality-gate` (at minimum `task validate`).
5. Commit, e.g. `promote(<stack>): dev→prod <what changed>`.
6. With the user's go-ahead, `task gitea:ship` publishes `gitops-apps/` to Gitea; the prod Argo
   CD syncs it (`task k8s:sync ENV=prod` to force). Verify with `task k8s:status ENV=prod`.

## Guardrails

- Never edit dev and prod in the same blind sweep — DEV is the proving ground.
- Don't touch the running prod cluster directly; let Argo CD reconcile from Git.
- Don't edit `bootstrap/eks/appprojects.yaml` to get a sync through — fix the manifest.
