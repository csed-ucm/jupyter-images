# User Stories

## Epic: Consistent course environments

- **As a** course instructor, **I want** a prebuilt Jupyter image for my course's tooling (Manim, tinygrad, LLM/vector), **so that** students get a working environment without setup.
  - *Acceptance:* one image per environment, pullable at `ghcr.io/csed-ucm/jupyter-images:<dir>`.
- **As a** cluster admin, **I want** every image to run as `jovyan` UID/GID 1000, **so that** persistent volumes mount with correct permissions.
  - *Acceptance:* `docker run ... id` shows `1000:1000`; `HOME=/home/jovyan`.

## Epic: Drop-in JupyterHub integration

- **As a** JupyterHub operator, **I want** images that default to `jupyterhub-singleuser`, **so that** KubeSpawner needs no per-image override.
  - *Acceptance:* `CMD ["jupyterhub-singleuser"]` in each custom Dockerfile; hub spawns notebook servers directly.

## Epic: Ship what we advertise

- **As a** user, **I want** every environment listed in the README/docs to actually exist as an image, **so that** I never try to pull something missing.
  - *Acceptance:* matrix in docs/features.md matches `find . -name Dockerfile`; README matches the matrix.
- **As a** contributor, **I want** CI to automatically build any new environment directory, **so that** publishing is just "add a Dockerfile".
  - *Acceptance:* `build-and-publish.yaml` discovers directories and pushes `<dir>` + SHA tags.

## Epic: Reproducible builds

- **As a** developer, **I want** SHA-tagged images per commit, **so that** I can pin and reproduce an exact build.
  - *Acceptance:* `ghcr.io/csed-ucm/jupyter-images:<dir>-<sha>` published each push.
