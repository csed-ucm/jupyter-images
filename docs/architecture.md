# Architecture

One image per subdirectory; CI discovers Dockerfiles and builds/publishes each. The **contract** every image must satisfy is the CSED JupyterHub convention.

## Image contract

```mermaid
flowchart LR
    subgraph Base[Base image]
        B1[quay.io/jupyter/*] 
        B2[vendor: manimcommunity / nvidia/cuda]
    end
    Base --> D[Dockerfile per env]
    D --> R1[Remap user to jovyan UID/GID 1000]
    R1 --> R2[Migrate home dir]
    R2 --> R3[Install env stack]
    R3 --> CMD[CMD jupyterhub-singleuser]
    CMD --> IMG[ghcr.io/csed-ucm/jupyter-images:&lt;dir&gt;]
```

### The jovyan remap pattern (manim, tinygrad)

```dockerfile
ARG NB_USER=jovyan
ARG NB_UID=1000
ARG NB_GID=1000
ENV HOME="/home/${NB_USER}"
RUN groupmod -n ${NB_USER} <base-group>          # e.g. manimuser / ubuntu
RUN usermod -l ${NB_USER} -d ${HOME} -m -g ${NB_GID} <base-user>
RUN chown -R ${NB_UID}:${NB_GID} ${HOME}
USER ${NB_UID}:${NB_GID}
```

Why: Kubernetes JupyterHub mounts persistent volumes owned by `1000:1000`. If the base image's user has the same UID but a different name, kernels/writes fail. Renaming (not re-UIDing) preserves base-image file ownership for `jovyan` with the same UID.

### test-forge

Extends `quay.io/jupyter/datascience-notebook:latest` (already `jovyan` UID 1000) and adds `langchain*`, `qdrant-client`, `ollama`, `mlflow`, `devtools`. No remap needed; CMD inherited correctly.

## CI build matrix (`build-and-publish.yaml`)

```mermaid
flowchart TD
    PUSH[push main / workflow_dispatch] --> DISCOVER[discover job]
    DISCOVER -->|find . -maxdepth 2 -name Dockerfile| MATRIX[matrix: {path: manim, tinygrad, test-forge}]
    MATRIX --> BUILD[build_and_publish per path]
    BUILD --> LOGIN[docker/login-action ghcr.io]
    BUILD --> BP[docker/build-push-action v6]
    BP --> TAGS[tags: :&lt;dir&gt; and :&lt;dir&gt;-&lt;github.sha&gt;]
    TAGS --> GHCR[push to ghcr.io/csed-ucm/jupyter-images]
```

- Discovered dirs become the matrix **include** entries (shell-generated JSON).
- Runs on self-hosted runner `omen` (permissions: `contents: read`, `packages: write`).
- Immutable **SHA tags** (`<dir>-<sha>`) plus a mutable per-env tag (`<dir>`).
