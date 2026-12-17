# Features

## Shipped environments

| Image | Base | Stack | jovyan remap | CMD |
|---|---|---|---|---|
| `manim` | `manimcommunity/manim:latest` | Manim + jupyterhub/jupyterlab/notebook (system Python) | ✅ `manimuser`→`jovyan` | `jupyterhub-singleuser` (explicit) |
| `tinygrad` | `nvidia/cuda:13.0.2-devel-ubuntu24.04` | tinygrad (git, editable) + torch (`cu130` index, guarded) + jupyterhub/lab | ✅ `ubuntu`→`jovyan` | `jupyterhub-singleuser` (explicit) |
| `test-forge` | `quay.io/jupyter/datascience-notebook:latest` | langchain (+ollama, +qdrant, +community, +text-splitters), qdrant-client, ollama, mlflow, devtools, pydantic, python-dotenv | ✅ (base already jovyan) | inherited from base |

## Standardization features

- **jovyan UID/GID 1000** on every custom image → portable PVCs across JupyterHub clusters.
- **Home migration** (`usermod -m`) keeps base-image content (e.g. `/manim` → `/home/jovyan`).
- **`jupyterhub-singleuser` default** → drop-in for KubeSpawner with no extra config.

## CI features

- **Matrix discovery** — adding a `Dockerfile` directory is all it takes to publish a new image.
- **Dual tags** — reproducible SHA tags + simple env tags.
- **Manual dispatch** — `workflow_dispatch` for rebuilds without a commit.

## Not shipped / gaps

- `minimal`, `datascience`, `pytorch`, `tensorflow` are **advertised in README but no Dockerfiles exist**.
- No automated tests that verify jovyan UID/GID or the CMD (convention is enforced by eye only).
- No matrix for `test-forge`'s Ollama runtime size (multi-GB image) vs startup time.
