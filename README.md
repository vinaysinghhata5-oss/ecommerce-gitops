# ecommerce-gitops

Desired state for the **Summit Outfitters** e-commerce app on Amazon EKS. Argo CD
watches this repo; what is on `main` is what runs.

| Repo | Owns |
|---|---|
| [ecommerce-app](https://github.com/vinaysinghhata5-oss/ecommerce-app) | source, Dockerfiles, tests, image builds to Docker Hub |
| **ecommerce-gitops** (this) | Kubernetes manifests per environment, Argo CD projects and applications |
| [eks-production-platform](https://github.com/vinaysinghhata5-oss/eks-production-platform) | VPC, EKS, AWS Load Balancer Controller, EBS CSI |

```mermaid
flowchart LR
  app[ecommerce-app: merge to main] --> ci[CI: test, scan, push sha-xxxxxxx to Docker Hub]
  ci -->|deploy key, commit new tag| dev[apps/ecommerce/overlays/dev]
  dev -->|auto-sync| argodev[Argo CD: ecommerce-dev]
  promote[promote workflow] -->|branch + PR, human merge| prod[apps/ecommerce/overlays/prod]
  prod -->|manual sync| argoprod[Argo CD: ecommerce-prod]
```

## Layout

```
argocd/
  root.yaml                 app-of-apps (applied once by hand)
  projects/ecommerce.yaml   AppProject: this repo only, its namespaces only
  apps/ecommerce-dev.yaml   auto-sync + self-heal
  apps/ecommerce-prod.yaml  manual sync
apps/ecommerce/
  base/                     Deployments, StatefulSet (Redis on EBS gp3), Ingress (ALB), NetworkPolicies, HPA, PDBs
  overlays/dev/             namespace ecommerce-dev, image tags bumped by app CI
  overlays/prod/            namespace ecommerce-prod, 3 replicas, tags changed only via promote PRs
```

## Why a separate repo
- **Different change cadence and audit trail:** deploy history (`git log`) is separate from code history.
- **Least privilege:** developers merge code; only CI (deploy key, this repo only) and reviewers change what runs.
- **No rebuild for config:** scaling or a config change doesn't trigger an image build.
- **Argo CD polls a small repo** with only deployable state, never application source.

## Rules enforced by CI (`validate.yml`)
- every overlay renders with kustomize
- schemas valid (kubeconform, incl. Argo CD CRDs)
- images pinned to `sha-<commit>` or a digest, never `latest`

## Operations
| Task | How |
|---|---|
| Bootstrap Argo CD | `kubectl apply -f argocd/root.yaml` (once) |
| Promote dev → prod | Actions → **promote**, open the PR from the link, merge, then sync `ecommerce-prod` |
| Roll back | `git revert` the deploy commit (Argo CD redeploys the previous tag) |
| Add an app | add `apps/<name>/` and `argocd/apps/<name>-<env>.yaml` |
