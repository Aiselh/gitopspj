# GitOps repository

Argo CD deploys everything under `systems/`. These files are not edited by hand: the CI pipeline
(Jenkins, in Aiselh/dockerpj) renders the Helm chart with `helm template` and commits the result.

## Structure

    systems/<department>/<env>/<app>.yaml    plain Kubernetes manifests, one file per application
    ApplicationSet/systems-manifests.yaml    one Argo CD Application per file in systems/*/dev/

- department = Kubernetes namespace (here: `digital`)
- env = `dev`, `qa` or `prd`

## Environment differences

| | dev | qa | prd |
|---|---|---|---|
| Replicas | 1 | 2 | 3 |
| Service type | ClusterIP | ClusterIP | LoadBalancer |
| CPU / memory limit | 500m / 256Mi | 500m / 256Mi | 1 / 512Mi |

Only dev is deployed in the lab (one cluster). With a cluster per environment, the generator path becomes `systems/*/*/*.yaml`.

## Deploy and update

- **New version:** the pipeline builds image tag = build number, renders
  `helm template domainops-web ./helmchart -f values-dev.yaml --set image.tag=<build>`, and commits
  `systems/digital/dev/domainops-web.yaml`. Argo CD notices within about 3 minutes and syncs.
- **Promote to qa/prd:** render with `values-qa.yaml` / `values-prd.yaml` and the tested tag.
- **Roll back:** `git revert` the commit; Argo CD syncs the previous version back.
- **First-time setup:** create the namespace and the image pull secret (never stored in git), then
  `kubectl apply -n argocd -f ApplicationSet/systems-manifests.yaml`.