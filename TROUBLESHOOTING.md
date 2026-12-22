# Troubleshooting Log

Problems I hit while building this GitOps lab, and also the problems I created intentinally to lean troubleshooting steps. 

## Environment

- Windows with WSL2 (Ubuntu) and Docker Desktop
- Kubernetes cluster created with [kind](https://kind.sigs.k8s.io/) (single node)
- Argo CD installed from the official manifests (version: `<fill in: output of argocd version>`)
- GitHub repository (public) as the source of truth
- GitHub Actions to build images and publish them to GitHub Container Registry (GHCR)

## 1. Argo CD cannot read a SHA-256 Git repository

- **Symptom:** The app could not load its target state:
  `failed to list refs: pkt-line 3: no space after hash (... object-format=sha256 ...)`
- **Investigation:** The error message came from the repo-server and showed `object-format=sha256` in the Git server's response. I had chosen SHA-256 as the object format when creating the repository.
- **Root cause:** Git's SHA-256 object format is not the default. The Git client used by Argo CD expected 40-character SHA-1 hashes and could not parse the longer SHA-256 hashes, so listing refs failed.
- **Fix:** Recreated the repository with the default SHA-1 format, copied the manifests over, and hard-refreshed the app (`argocd app get web --hard-refresh`).
- **Takeaway:** SHA-256 here is Git's hashing format, not encryption. Newer Git features can be unsupported by surrounding tools, so for a standard setup use defaults. The raw error text pointed straight at the cause once I read the `object-format` value.

## 2. Deleting a file in Git removed the resource (prune) and restoring it brought it back

- **What I tested:** With `prune: true` and `selfHeal: true`, I deleted `manifests/service.yaml` and pushed.
- **Observation:** Argo CD removed the Service from the cluster. I restored the file with `git revert` and the Service was recreated on the next sync.
- **Takeaway:** Git is the source of truth. Commit history (`git log`) lines up with `argocd app history web`, which makes audits and rollbacks straightforward.

## 3. Image pull fails after making the GHCR package private

- **Symptom:** After a new build, the new pod stayed in `ErrImagePull` / `ImagePullBackOff` and the app showed Progressing, then Degraded. The previous pods kept serving during the rollout.
- **Investigation:** `kubectl describe pod -n web -l app=web` showed an authorization error from `ghcr.io` in the Events (not a "not found" error, which is what a wrong tag looks like). `<fill in: paste the exact Events message>`
- **Root cause:** The package was private, and the cluster had no credentials to pull from GHCR.
- **Fix:** Created a docker-registry secret and referenced it from the Deployment:
  ```bash
  kubectl create secret docker-registry ghcr-pull \
    --docker-server=ghcr.io \
    --docker-username=<github-username> \
    --docker-password=<token with read:packages> -n web
  ```
  ```yaml
  spec:
    template:
      spec:
        imagePullSecrets:
          - name: ghcr-pull
        containers:
          - name: nginx
            image: ghcr.io/<owner>/gitops-lab-web:<tag>
  ```
- **Takeaway:** `ImagePullBackOff` looks the same whether the tag is missing or authorization failed; the Events section tells them apart. The secret is created by hand and is not stored in Git. In a real environment I would manage it with Sealed Secrets, External Secrets Operator, or SOPS.

### 3a. Package visibility: "Inherit access from source repository"

- **Symptom:** I expected the new package to be private, but my image was public by default and pulls worked without credentials.
- **Root cause:** The account setting "Inherit access from source repository" makes new packages take the visibility of the repository, which was public.
- **Fix:** To test a private image, I unchecked the inherit setting on the package and set its visibility to private.
- **Takeaway:** My assumption that packages are private by default was out of date for my account. Check the actual settings before assuming a failure mode.

### 3b. Indentation mistake: `imagePullSecrets` in the wrong place

- **Symptom:** The pull secret existed but the pod still did not use it.
- **Root cause:** In `deployment.yaml`, `imagePullSecrets` was indented under the container item. It is a pod-level field and must sit directly under the pod `spec:`, at the same level as `containers`.
- **Fix:** Moved it up one level, committed, pushed, refreshed. Verified with:
  ```bash
  kubectl get deploy web -n web -o jsonpath='{.spec.template.spec.imagePullSecrets}'
  ```
- **Takeaway:** A valid-looking YAML file can still put a field in the wrong place. Check what the cluster actually holds, not only what is in Git.

### 3c. Fine-grained personal access token did not work; classic token did

- **Symptom:** After creating a fine-grained personal access token and using it in the pull secret, the image pull still failed. `<fill in: the exact error you saw>`
- **Investigation:** Rechecked the token's permissions and the secret's contents. `<fill in: anything else you checked>`
- **Root cause:** GitHub Container Registry authenticates with a classic personal access token; fine-grained tokens did not work for pulling from `ghcr.io` in my case. (Check GitHub's current documentation, as support may change.)
- **Fix:** Created a classic token with only the `read:packages` scope and a short expiry, then recreated the secret:
  ```bash
  kubectl create secret docker-registry ghcr-pull \
    --docker-server=ghcr.io \
    --docker-username=<github-username> \
    --docker-password=<new-token> -n web \
    --dry-run=client -o yaml | kubectl apply -f -
  ```
- **Takeaway:** When authentication fails, the token type matters as much as its scope. Use the least privilege that works (`read:packages` only), set an expiry, and never commit tokens. Changing the secret does not affect running pods; stuck pods retry, or can be restarted with `kubectl rollout restart deployment web -n web`.

---