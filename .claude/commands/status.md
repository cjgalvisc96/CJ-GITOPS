---
description: Show the health of the GitOps lab — management cluster, floci-EKS clusters, Argo CD apps, and ingress hosts.
---

Report the current state of the lab. Read-only: never apply, patch, sync or restart anything.
Run (and summarize, don't dump):

```bash
kind get clusters                                   # management (Gitea)
docker ps --filter name=floci --format '{{.Names}}\t{{.Status}}'   # floci + floci-EKS k3s
kubectl --context kind-management -n gitea get pods
for env in dev prod; do
  task eks:kubeconfig ENV=$env >/dev/null 2>&1      # writes /tmp/floci-eks-<env>.kubeconfig
  task k8s:status ENV=$env                          # in-EKS Argo CD applications
done
task dns:test                                       # http status of every lab host
```

Argo CD runs **inside each floci-EKS cluster**, not on management.

Then give a one-paragraph verdict: which clusters/containers are up, which Argo applications are
Synced/Healthy vs degraded per env, and which hosts answer. Flag anything unhealthy and suggest the
next step — usually `task k8s:sync ENV=<env>`, inspecting the failing app with
`task k8s:apps ENV=<env>` / `task k8s:pods ENV=<env>`, or re-running `task eks:bootstrap ENV=<env>`
if Argo CD itself is missing. Do not run those yourself without asking.
