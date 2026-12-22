# Lab Notes

A step-by-step record of how this GitOps lab was built, so it can be reproduced.

Actual and created issues to simulate troubleshooting is recorded in
[TROUBLESHOOTING.md](TROUBLESHOOTING.md).

Replace `<github-username>` with your own GitHub username wherever it appears.

## Goal

Learn Argo CD hands-on by building a complete GitOps loop on a local Kubernetes cluster:

```
git push (app/ change)
   -> GitHub Actions builds the image
   -> image pushed to ghcr.io/<github-username>/gitops-lab-web:<short-sha>
   -> workflow commits the new image tag to manifests/deployment.yaml
   -> Argo CD detects the Git change and syncs
   -> kind cluster pulls the image from GHCR and rolls out new pods
```

## Environment

| Item | Value |
|---|---|
| OS | Windows with WSL2 (Ubuntu) |
| Container runtime | Docker Desktop (WSL integration enabled) |
| Cluster | kind, single node, cluster name `gitops-lab` |
| GitOps tool | Argo CD (version: `<fill in: argocd version>`) |
| CI | GitHub Actions |
| Registry | GitHub Container Registry (GHCR) |
| Date | December 2026 |

## Repository layout

```
.
├── app/                      # sample app and Dockerfile (built by CI)
│   ├── Dockerfile
│   └── index.html
├── argocd/
│   └── app.yaml              # Argo CD Application (applied once by hand)
├── manifests/                # what Argo CD syncs to the cluster
│   ├── deployment.yaml
│   └── service.yaml
├── .github/workflows/
│   └── build.yaml            # build image, push to GHCR, update manifest
├── LAB_NOTES.md
└── TROUBLESHOOTING.md
```

The Application definition lives in `argocd/`, outside the synced `manifests/` path, so Argo CD does not try to manage itself.

---

## Step 0: Prerequisites

- Installed WSL2 with Ubuntu, and Docker Desktop with WSL integration turned on for the Ubuntu distro.
- Installed `kubectl`, `kind`, `helm` and the `argocd` CLI inside WSL, following each project's official install instructions.
- Created a GitHub account and confirmed Docker works from WSL:

```bash
docker ps
```

## Step 1: Create the cluster

```bash
kind create cluster --name gitops-lab
kubectl get nodes
```

The node showed `Ready`. kind runs the Kubernetes node as a Docker container (`docker ps` shows `gitops-lab-control-plane`). Its kubeconfig context is `kind-gitops-lab`.

## Step 2: Install Argo CD

```bash
kubectl create namespace argocd
kubectl apply -n argocd --server-side --force-conflicts \
  -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
kubectl get pods -n argocd -w
```

Components that came up: `argocd-server`, `argocd-repo-server`, `argocd-application-controller`, `argocd-redis`, `argocd-dex-server` and others.

Access the UI:

```bash
kubectl port-forward svc/argocd-server -n argocd 8080:443   # leave running
argocd admin initial-password -n argocd                      # in another terminal
```

Opened `https://localhost:8080` (self-signed certificate warning is expected) and logged in as `admin`.

## Step 3: First app (guestbook)

Created an Application from Argo CD's public example repository:

| Field | Value |
|---|---|
| Name | `guestbook` |
| Project | `default` |
| Sync policy | Manual |
| Repo URL | `https://github.com/argoproj/argocd-example-apps.git` |
| Revision | `HEAD` |
| Path | `guestbook` |
| Cluster | `https://kubernetes.default.svc` |
| Namespace | `default` |

- Synced manually and watched the resource tree build (Service, Deployment, ReplicaSet, Pod).
- Learned the two separate statuses: **sync status** (Synced / OutOfSync) compares Git with the cluster; **health status** (Healthy / Progressing / Degraded / Missing) says whether resources actually work.
- Used the CLI as well:

```bash
argocd login localhost:8080 --username admin --password '<password>' --insecure
argocd app list
argocd app get guestbook
argocd app history guestbook
argocd app diff guestbook
```

- Caused drift on purpose with `kubectl scale deployment guestbook-ui --replicas=3 -n default`. The app went OutOfSync and the DIFF view showed the change. With manual sync, Argo CD did not revert it until I clicked Sync.

## Step 4: My own GitOps repository

1. Created a public repository `gitops-lab` on GitHub (default SHA-1 object format; see TROUBLESHOOTING.md for why this matters) and cloned it in WSL.
2. Added `manifests/deployment.yaml` and `manifests/service.yaml` (nginx Deployment and Service).
3. Added `argocd/app.yaml` with automated sync:

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: web
  namespace: argocd
spec:
  project: default
  source:
    repoURL: https://github.com/<github-username>/gitops-lab.git
    targetRevision: HEAD
    path: manifests
  destination:
    server: https://kubernetes.default.svc
    namespace: web
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
    syncOptions:
      - CreateNamespace=true
```

4. Pushed to GitHub and applied the Application once by hand:

```bash
git add . && git commit -m "Add web manifests and Argo CD application" && git push
kubectl apply -f argocd/app.yaml
kubectl get all -n web
```

### GitOps tests

| Test | What I did | What happened |
|---|---|---|
| Git drives the cluster | Changed `replicas` from 1 to 3 in Git and pushed | Argo CD synced after refresh; 3 pods appeared |
| Self-heal | `kubectl scale deployment web --replicas=1 -n web` | Argo CD scaled it back to 3 |
| Prune | Deleted `manifests/service.yaml` in Git and pushed | The Service was removed from the cluster |
| Restore | `git revert HEAD` and push | The Service was recreated |

Argo CD polls Git about every 3 minutes by default; a manual Refresh skips the wait. `argocd app history web` lines up with `git log --oneline`.

## Step 5: CI/CD with GitHub Actions

Added a small nginx app and a Dockerfile in `app/`, plus `.github/workflows/build.yaml`:

- Triggers on pushes to `main` that change files under `app/`. This path filter prevents the bot's own commit to `manifests/` from retriggering the workflow.
- Logs in to GHCR with the built-in `GITHUB_TOKEN`, builds and pushes `ghcr.io/<github-username>/gitops-lab-web:<short-sha>`.
- Uses `sed` to update the `image:` line in `manifests/deployment.yaml`, then commits and pushes as `github-actions`.
- Needs `contents: write` and `packages: write` permissions.

After the bot's commit, I ran `git pull --rebase` locally before making further changes.

Verified the loop:

```bash
kubectl port-forward svc/web -n web 8082:80
```

Changed `app/index.html` from Version 1 to Version 2, pushed, waited for the Actions run, refreshed Argo CD, and saw the new page.

Where the image lives: GitHub profile, Packages tab, `gitops-lab-web`. The kind node pulls it from `ghcr.io` and caches it.

Note: the package was public by default because the account setting "Inherit access from source repository" makes new packages follow the repository's visibility.

## Step 6, scenario 4: Private image without a pull secret

1. Unchecked "Inherit access from source repository" on the package and set its visibility to private.
2. Changed `app/index.html` to Version 3 and pushed (a new tag, so the node had to pull it).
3. The new pod went to `ErrImagePull` / `ImagePullBackOff`. `kubectl describe pod -n web -l app=web` showed an authorization error from `ghcr.io`.
4. Created a **classic** personal access token with only `read:packages` and a short expiry. (A fine-grained token did not work; see TROUBLESHOOTING.md.)
5. Created the pull secret and referenced it in the Deployment's pod spec:

```bash
kubectl create secret docker-registry ghcr-pull \
  --docker-server=ghcr.io \
  --docker-username=<github-username> \
  --docker-password=<token> -n web
```

```yaml
    spec:
      imagePullSecrets:
        - name: ghcr-pull
      containers:
        - name: nginx
          image: ghcr.io/<github-username>/gitops-lab-web:<tag>
```

6. Committed, pushed and refreshed; the pods pulled the image and the rollout completed.

The secret was created by hand and is **not stored in Git**. Real setups would use Sealed Secrets, External Secrets Operator or SOPS.

To rotate the token:

```bash
kubectl create secret docker-registry ghcr-pull \
  --docker-server=ghcr.io --docker-username=<github-username> \
  --docker-password=<new-token> -n web \
  --dry-run=client -o yaml | kubectl apply -f -
```

## Useful commands

```bash
# Argo CD
argocd app get web
argocd app get web --refresh
argocd app get web --hard-refresh
argocd app history web
argocd app diff web

# Kubernetes
kubectl get all -n web
kubectl describe pod <name> -n web
kubectl logs -n argocd deploy/argocd-repo-server
kubectl rollout restart deployment web -n web

# kind
kind get clusters
kind delete cluster --name gitops-lab
```

## What I learned

- GitOps means the cluster is reconciled to match Git, and manual changes are reverted when self-heal is on.
- Synced does not mean Healthy: Argo CD can apply exactly what Git says and the workload can still fail.
- `ImagePullBackOff` looks the same for a missing tag and for an authorization failure; the pod Events tell them apart.
- A short, repeatable investigation order (app status, pod events, component logs) speeds up diagnosis.

## Not covered yet

Failing sync hooks, invalid manifests, wrong destination namespaces, private Git repositories with Argo CD credentials, ApplicationSets and Argo Rollouts.