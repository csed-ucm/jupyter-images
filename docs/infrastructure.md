# Infrastructure

## Registry — GHCR

| Item | Value |
|---|---|
| Registry | `ghcr.io/csed-ucm/jupyter-images` |
| Tags | `<dir>` (mutable, per env) and `<dir>-<sha>` (immutable, per commit) |
| Visibility | Public |
| Auth | `GITHUB_TOKEN` — `packages: write` (workflow permission) |

## CI — GitHub Actions

- **Workflow:** `.github/workflows/build-and-publish.yaml`
- **Triggers:** push to `main`; `workflow_dispatch`.
- **Runner:** self-hosted `omen` (has Docker + CUDA toolchain for tinygrad).
- **Jobs:** `discover` (dirs with `Dockerfile`, `maxdepth 2`) → `build_and_publish` (matrix).
- Actions: `docker/login-action@v3`, `docker/build-push-action@v6` (context = dir, file = dir/Dockerfile).

## Cluster usage

Built for Kubernetes JupyterHub clusters (e.g. MicroK8s). Images are pulled by KubeSpawner config (`singleuser.image` = `ghcr.io/csed-ucm/jupyter-images:<dir>`); `jovyan` 1000 + `jupyterhub-singleuser` makes them drop-in.

## Secrets

None stored in repo; `GITHUB_TOKEN` provides registry push. No private credentials.

## Notes / gaps

- No image scan, no SBOM, no signing (cosign) yet.
- No caching layers in the build action — every run rebuilds from scratch.
- No cross-arch builds (amd64 only assumption).
