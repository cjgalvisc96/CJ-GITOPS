---
name: validate-manifests
description: Validate the GitOps lab — build every Kustomize overlay, render the bootstrap Helm charts with their values, parse all YAML, and lint the shell scripts. Use before committing or shipping changes to gitops-apps/, bootstrap/, lib/ or the scripts.
---

# Skill: Validate manifests

Run the full static-validation sweep and report a concise pass/fail per area. `task validate`
covers steps 1 and 4; steps 2 and 3 are manual. Rules: `.claude/rules/testing.md`.

## Steps

1. **Kustomize overlays** — `task validate:kustomize`, or by hand:
   ```bash
   for d in gitops-apps/platform/overlays/dev \
            gitops-apps/platform/overlays/prod \
            gitops-apps/observability/overlays/dev \
            gitops-apps/observability/overlays/prod; do
     kustomize build "$d" >/dev/null && echo "OK   $d" || echo "FAIL $d"
   done
   ```

2. **Helm renders** — the bootstrap charts with their pinned versions and values:
   ```bash
   source lib/common.sh
   helm template gitea gitea --repo https://dl.gitea.com/charts \
     --version "$GITEA_CHART_VERSION" -f bootstrap/gitea/values.yaml >/dev/null
   helm template ingress-nginx ingress-nginx \
     --repo https://kubernetes.github.io/ingress-nginx \
     --version "$INGRESS_NGINX_VERSION" -f bootstrap/ingress-nginx/values.yaml >/dev/null
   ```

3. **YAML parse** — every `*.yaml` under `bootstrap/` and `gitops-apps/`:
   ```bash
   uvx --with pyyaml python -c 'import glob, sys, yaml
   bad = 0
   for f in sorted(glob.glob("bootstrap/**/*.yaml", recursive=True) + glob.glob("gitops-apps/**/*.yaml", recursive=True)):
       try: list(yaml.safe_load_all(open(f)))
       except Exception as e: bad = 1; print("FAIL", f, e)
   sys.exit(bad)'
   ```

4. **Scripts** — `task validate:scripts` (`bash -n` + `shellcheck -x` on `install.sh`,
   `prune.sh`, `lib/common.sh`). Read the shellcheck output: the task prints
   `(shellcheck not installed; skipped)` whenever shellcheck reports anything.

## Output

One line per check: `OK`/`FAIL` + path. End with a single summary verdict. Do not modify files —
this skill only validates.

> `kustomize` not installed? It's pinned in `mise.toml` (`task tools`), or use
> `kubectl kustomize <dir>`.
