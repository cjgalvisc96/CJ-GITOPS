---
description: Promote a platform-stack change from DEV to PROD via Git (Argo CD then syncs).
argument-hint: <stack> [what changed, e.g. image tag]
---

Promote `$ARGUMENTS` from DEV to PROD using the `promote-app` skill: diff the dev/prod overlays,
carry the proven change into the prod overlay only (keeping prod-specific identity), run
`/quality-gate`, and commit with a `promote(...)` message. Do not touch the running cluster — the
promotion is a Git change that the prod cluster's Argo CD reconciles after `task gitea:ship`.
Ask before running `task gitea:ship`.
