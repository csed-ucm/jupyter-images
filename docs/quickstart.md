# Quick Start

## Pull an environment

```bash
docker pull ghcr.io/csed-ucm/jupyter-images:manim
docker pull ghcr.io/csed-ucm/jupyter-images:tinygrad
docker pull ghcr.io/csed-ucm/jupyter-images:test-forge
```

## Run locally (as jupyterhub-singleuser with a token)

```bash
docker run --rm -p 8888:8888 \
  -e JUPYTERHUB_API_TOKEN=test \
  ghcr.io/csed-ucm/jupyter-images:manim
```

> The default CMD is `jupyterhub-singleuser`; for a standalone notebook server, override:

```bash
docker run --rm -p 8888:8888 ghcr.io/csed-ucm/jupyter-images:manim \
  jupyter lab --ip=0.0.0.0 --no-browser --allow-root
```

## Add a new environment

1. Create `myenv/Dockerfile` in the repo (base from `quay.io/jupyter/*` or a vendor image).
2. Enforce the conventions: **jovyan UID/GID 1000** + home migration + `CMD ["jupyterhub-singleuser"]`.
3. Push to `main` — CI discovers the directory and publishes `ghcr.io/csed-ucm/jupyter-images:myenv`.
4. Update the matrix in [features.md](features.md) and the README **in the same commit** (advertise-what-you-ship).

## CI runs

- Triggered on push to `main` and `workflow_dispatch` (see `.github/workflows/build-and-publish.yaml`).
- Runs on the `omen` self-hosted runner.
