# Beginner Guide: GitHub Container Registry + Databricks

This guide walks you through:

1. Creating and using a container image in GitHub Container Registry (GHCR).
2. Connecting that image to Databricks compute.
3. What to check when your company has blocked access.

## 1. Quick background

A "container registry" is a place to store container images (versioned runtime snapshots).

- You build an image once (with Python/system libraries already installed).
- You push it to a registry (GHCR, ECR, ACR, etc.).
- Databricks pulls that image when starting compute.

This can reduce repeated dependency installation at cluster startup.

## 2. Before you start: access checks

Do these checks first so you do not lose time.

### 2.1 GitHub checks

1. Confirm you can access the package page in your org:
   - `https://github.com/orgs/<ORG_NAME>/packages`
2. Confirm org policy allows packages/containers.
3. Confirm you are allowed to create a Personal Access Token (PAT).
4. If your org enforces SSO, make sure your token is SSO-authorized.

### 2.2 Local machine checks

1. Install Docker Desktop (or Podman if your company standard uses that).
2. Verify Docker works:

```bash
docker --version
docker run --rm hello-world
```

### 2.3 Databricks checks

1. Confirm your workspace/compute policy allows custom containers.
2. Confirm network egress from Databricks to `ghcr.io` is allowed.
3. Confirm you can store secrets in Databricks secret scopes.
4. Confirm your cluster policy does not block `docker_image` settings.

## 3. Create your first GHCR image

> Important: GHCR package visibility and permissions are often controlled by org policy.

### 3.1 Create a PAT for GHCR

Create a GitHub PAT (classic is still common in enterprises) with at least:

- `read:packages`
- `write:packages`

Also add:

- `repo` (if you will push from private repos)
- `delete:packages` (optional, for cleanup)

If your company uses fine-grained PAT only, request equivalent package permissions.

### 3.2 Login to GHCR

Open a terminal — this can be the VS Code integrated terminal, iTerm, or macOS Terminal. It does not matter which you use, as long as `docker --version` works in it.

Avoid putting your PAT directly in the command to keep it out of shell history. Use this safer pattern instead — it will prompt you to type the PAT without echoing it:

```bash
export GH_USER="<your_github_username>"
read -s GH_PAT
echo "$GH_PAT" | docker login ghcr.io -u "$GH_USER" --password-stdin
unset GH_PAT
```

Expected result:

- `Login Succeeded`

### 3.3 Create a minimal Dockerfile

First, create a dedicated folder for these files somewhere on your machine (outside the repo is fine for a test). In your terminal:

```bash
mkdir -p ~/Desktop/docker_temp
cd ~/Desktop/docker_temp
```

Create the two empty files and open them for editing:

```bash
touch Dockerfile requirements.txt
open -e Dockerfile
open -e requirements.txt
```

> `open -e` opens the file in TextEdit. You can also open the folder in VS Code with `code .` and edit them there.

Paste the following into `Dockerfile` and save:

```dockerfile
FROM python:3.12-slim

WORKDIR /app
COPY requirements.txt /app/requirements.txt
RUN pip install --no-cache-dir -r /app/requirements.txt

CMD ["python", "--version"]
```

Paste the following into `requirements.txt` and save:

```txt
numpy==2.1.1
pandas==2.2.2
```

Confirm both files exist before moving on:

```bash
ls -1
# Dockerfile
# requirements.txt
```

### 3.4 Build and tag image

Use your org/user namespace:

```bash
export IMAGE="ghcr.io/<org_or_user>/mlops-runtime:0.1.0"
docker build -t "$IMAGE" .
```

### 3.5 Push image

```bash
docker push "$IMAGE"
```

Then check:

1. `https://github.com/orgs/<ORG_NAME>/packages`
2. If you saved it to your user then check `https://github.com/<USERNAME>?tab=packages` instead.
3. The package exists and tag `0.1.0` is visible.

## 4. Common permission failures and what they mean

### Error: `denied: permission_denied: write_package`

Likely cause:

- Token lacks `write:packages`, or org policy blocks package creation.

What to do:

1. Regenerate PAT with required scopes.
2. Ensure token is SSO-authorized.
3. Ask org admin to grant package publish permission.

### Error: `unauthorized: authentication required`

Likely cause:

- Login failed, PAT expired, or wrong username/token.

What to do:

1. Re-run `docker login`.
2. Confirm PAT validity and SSO authorization.

### Error: package not visible to teammates

Likely cause:

- Package visibility or package-level permissions not configured.

What to do:

1. Set package visibility appropriately (private/internal/public per policy).
2. Grant team read permissions to the package.

## 5. Connect GHCR image to Databricks

The exact UI path differs by cloud/runtime, but the pattern is the same.

### 5.1 Store credentials in Databricks secrets

Store:

- GitHub username (or service account username)
- GitHub PAT

Use Databricks secret scopes (not notebook plaintext).

### 5.2 Configure compute with custom image

In cluster/job compute settings:

1. Enable custom container image (if supported by your workspace/policy).
2. Set image URL, for example:
   - `ghcr.io/<org_or_user>/mlops-runtime:0.1.0`
3. If needed, configure registry auth from secret values.

### 5.3 Test pull

Run a tiny job/notebook command:

```python
import sys
print(sys.version)
```

If startup fails, inspect cluster event logs for image pull/auth/network errors.

## 6. If your company blocks GHCR access

This is common in enterprise environments. Use this checklist.

### 6.1 What to ask your platform/security team

1. Is GHCR publishing allowed for our org/user?
2. Is GHCR pulling allowed from Databricks network/VNet?
3. Are PATs allowed? If yes, what token type and scopes are approved?
4. Is SSO enforcement required for PAT usage?
5. Do cluster policies allow custom container images?
6. Is there an approved registry we must use instead (ECR/ACR/Artifact Registry)?

### 6.2 Fallback options if GHCR is blocked

1. Use cloud-native registry mandated by your platform team:
   - AWS: ECR
   - Azure: ACR
   - GCP: Artifact Registry
2. Keep using Databricks runtime + init scripts, but optimize:
   - Pin dependency versions
   - Reduce install set
   - Use cluster pools/warm compute
3. Package your Python project as wheels and install from an approved artifact store.

## 7. Suggested request template to admin

Copy and send:

```text
Subject: Access request for containerized Databricks runtime

Hi Team,

I need to reduce Databricks cluster startup time by pre-building dependencies into a container image.
Could you confirm and/or enable the following:

1) Permission to publish container images to GHCR (or approved registry).
2) Permission for Databricks compute to pull images from that registry.
3) Approved authentication method (PAT/service principal/managed identity).
4) Required token scopes and SSO requirements.
5) Cluster policy support for custom container image settings.

If GHCR is not approved, please provide the approved registry and onboarding steps.

Thanks.
```

## 8. First successful end-to-end test criteria

You are done when all are true:

1. `docker push` to your registry succeeds.
2. Databricks compute starts using the custom image.
3. No runtime `pip install` is needed for core dependencies.
4. A test notebook/job runs successfully.
5. Startup time is measurably lower than your previous baseline.

---

If you want, the next step is to create a company-specific version of this guide for your exact cloud (AWS/Azure/GCP) and Databricks workspace policy model.
