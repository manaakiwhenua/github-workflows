# GitHub Reusable Workflows

Reusable GitHub Actions workflows for building Docker images with secure GitOps deployments.

## Architecture

```
┌─────────────────────┐     ┌─────────────────────┐
│  GitHub Repo        │     │  Harbor             │
│  (source code)      │────►│  (container images) │
│                     │     │                     │
│  • Builds images    │     └──────────┬──────────┘
│  • NO GitOps access │                │
└─────────────────────┘                │ polls for new images
                                       ▼
                        ┌─────────────────────────┐
                        │  ArgoCD Image Updater   │
                        │  (runs in cluster)      │
                        ├─────────────────────────┤
                        │  • Detects new tags     │
                        │  • Updates k8s-apps-    │
                        │    config via Git       │
                        │  • Uses ArgoCD's own    │
                        │    repo credentials     │
                        └───────────┬─────────────┘
                                    │ commits
                                    ▼
                        ┌─────────────────────────┐
                        │  k8s-apps-config        │
                        │  (GitOps repo)          │
                        └───────────┬─────────────┘
                                    │ syncs
                                    ▼
                        ┌─────────────────────────┐
                        │  ArgoCD                 │
                        │  (deploys to cluster)   │
                        └─────────────────────────┘
```

## Security Model

| Component | Access Level | Why |
|-----------|--------------|-----|
| GitHub Actions (source repos) | Harbor only | Can't modify GitOps = can't affect prod |
| ArgoCD Image Updater | GitOps repo write | Runs in-cluster, uses existing ArgoCD credentials |
| Prod deployments | Require PR approval | Human review before production changes |

**Key benefit:** Compromising a GitHub repo's secrets cannot directly affect production workloads.

## Workflows

### docker-build.yml

Builds Docker images using `docker buildx bake`, pushes them to Harbor (`registry.landcareresearch.co.nz`) and pushes the build index as an OCI artifact. Harbor is internal-only, so builds run on the self-hosted `tak-k8s-ci` runner.

```yaml
jobs:
  build:
    uses: manaakiwhenua/github-workflows/.github/workflows/docker-build.yml@main
    with:
      bake_file: docker-bake.hcl
      bake_target: default
      harbor_username: robot$github-builder
      runs_on: tak-k8s-ci
    secrets:
      HARBOR_TOKEN: ${{ secrets.HARBOR_TOKEN }}
```

**Outputs:**
- `build_id` - Build identifier (e.g., `42-abc123def`)
- `registry_prefix` - Registry path for images
- `metadata_url` - URL to build index JSON

#### Push to ECR as well (apps that deploy to EKS)

The EKS clusters in Auckland cannot reach Harbor, so they pull from ECR (`523538245009.dkr.ecr.ap-southeast-6.amazonaws.com`). An app that deploys there sets `ecr_push: true`; everything else is unchanged. Harbor stays the source of truth and keeps the build index and metadata.

```yaml
jobs:
  build:
    uses: manaakiwhenua/github-workflows/.github/workflows/docker-build.yml@main
    permissions:
      id-token: write    # the job's OIDC token is exchanged for the ECR push role
      contents: read
    with:
      harbor_username: robot$github-builder
      runs_on: tak-k8s-ci
      ecr_push: true
    secrets:
      HARBOR_TOKEN: ${{ secrets.HARBOR_TOKEN }}
```

Before the first build with it on:

1. **Register the repositories** in `aws-config` (`layers/ecr/main.tf`, the `repositories` map), named exactly as in Harbor: `mwlr-private/<image_name>[/<target>]`. The push role cannot create repositories, so an unregistered name fails with `name unknown` at the copy step, on purpose.
2. **Backfill the tags the app still deploys** with `bin/ecr-backfill.sh` from the `docker-build-pipe` repository (copies Harbor images to ECR by digest). Only builds after the opt-in land in ECR by themselves.

With it on, the workflow assumes `mwlr-ecr-push` through GitHub's OIDC provider before the build (so a broken opt-in fails fast), and after the Harbor push copies each target to ECR by digest (`oras cp`) under the same `<project>/<repo>:<tag>` path, verifying the tag resolves to the same digest. This happens before the build index is pushed: a build index only ever names a build that is in both registries, and a failed copy fails the build. The image index is copied with every manifest in it (SBOM and provenance included), so a `tag@sha256` pin in k8s-apps-config works against either host.

| Input | Default | Description |
|-------|---------|-------------|
| `ecr_push` | `false` | Also push every target to ECR. The calling job needs `permissions: id-token: write`. |
| `ecr_registry` | `523538245009.dkr.ecr.ap-southeast-6.amazonaws.com` | ECR registry host. |
| `ecr_role_arn` | `arn:aws:iam::523538245009:role/mwlr-ecr-push` | Role assumed with the job's OIDC token; trusts `repo:manaakiwhenua/*`. |

### k8s-promote.yml (Optional)

Generates promotion information for manual PR-based deployments. Useful for prod environments.
Reads the build index that `docker-build.yml` pushed to Harbor (`builds/<image_name>:<build_id>`).
Harbor is internal-only, so run it on a self-hosted runner.

```yaml
jobs:
  promote-prod:
    uses: manaakiwhenua/github-workflows/.github/workflows/k8s-promote.yml@main
    with:
      environment: prod
      build_id: ${{ needs.build.outputs.build_id }}
      harbor_username: robot$github-builder
      runs_on: tak-k8s-ci
    secrets:
      HARBOR_TOKEN: ${{ secrets.HARBOR_TOKEN }}
```

## Setup

### 1. GitHub Secrets

Configure these secrets in your GitHub organization or repository:

| Secret | Description |
|--------|-------------|
| `HARBOR_TOKEN` | Token for the Harbor push robot named in the `harbor_username` input (e.g. `robot$github-builder`) |

**Note:** No GitOps credentials needed! Image Updater handles deployment.

### 2. Bake File

Add a `docker-bake.hcl` to your repository:

```hcl
variable "REGISTRY_PREFIX" {}
variable "IMAGE_TAG" {}

target "default" {
  targets = ["app"]
}

target "app" {
  context    = "."
  dockerfile = "Dockerfile"
  tags       = ["${REGISTRY_PREFIX}/app:${IMAGE_TAG}"]
}
```

### 3. ArgoCD Image Updater

Deploy ArgoCD Image Updater to your cluster (see `k8s-apps-config/clusters/tak-k8s-nonprod/applications/argocd-image-updater/`).

### 4. Application Annotations

Add Image Updater annotations to your ArgoCD Application:

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: dev-my-app
  annotations:
    argocd-image-updater.argoproj.io/image-list: |
      app=registry.landcareresearch.co.nz/mwlr-private/my-app/app
    argocd-image-updater.argoproj.io/app.update-strategy: newest-build
    argocd-image-updater.argoproj.io/app.allow-tags: "regexp:^[0-9]+-[a-f0-9]+$"
    argocd-image-updater.argoproj.io/write-back-method: git
```

## Deployment Flow

### Dev (Automatic)
1. Push to main → GitHub Actions builds & pushes images
2. Image Updater detects new image (polls every 2 min)
3. Image Updater commits to k8s-apps-config
4. ArgoCD syncs changes to cluster

### Prod (Manual PR)
1. Push to main → GitHub Actions builds & pushes images
2. Developer creates PR to k8s-apps-config with new image
3. Team reviews and approves PR
4. Merge → ArgoCD syncs to production

## Complete Example

```yaml
# .github/workflows/ci.yml
name: CI/CD

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  build:
    uses: manaakiwhenua/github-workflows/.github/workflows/docker-build.yml@main
    with:
      bake_file: docker-bake.hcl
      bake_target: default
      push: ${{ github.event_name != 'pull_request' }}
      harbor_username: robot$github-builder
      runs_on: tak-k8s-ci
    secrets:
      HARBOR_TOKEN: ${{ secrets.HARBOR_TOKEN }}

  summary:
    needs: build
    if: github.ref == 'refs/heads/main'
    runs-on: ubuntu-latest
    steps:
      - run: |
          echo "## Build Complete" >> $GITHUB_STEP_SUMMARY
          echo "Build ID: \`${{ needs.build.outputs.build_id }}\`" >> $GITHUB_STEP_SUMMARY
          echo "" >> $GITHUB_STEP_SUMMARY
          echo "Dev deployment: Automatic via Image Updater" >> $GITHUB_STEP_SUMMARY
```

## Manifest Path Convention

Image Updater expects manifests at:
```
clusters/{cluster}/applications/{app-name}/{environment}/{component}/deployment.yaml
```

Example:
```
clusters/tak-k8s-nonprod/applications/barcode-data-portal-mwlr/dev/fastapi-app/deployment.yaml
```
