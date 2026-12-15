# CSED Jupyter Images (jupyter-images)

Public **Jupyter environments** for CSED courses/research, built for Kubernetes JupyterHub clusters. Built/published to GHCR by CI; each subdirectory is one image tagged by directory name.

## Status

- Active: ~20 commits (2026-03); MIT.
- **Advertised vs shipped:** `manim/`, `tinygrad/`, `test-forge/` exist as Dockerfiles; **`minimal/`, `datascience/`, `pytorch/`, `tensorflow/` are advertised in the matrix but not yet shipped.**
- Wiki: enabled, empty (not maintained).

## Images (shipped)

| Image | Base | Purpose |
|---|---|---|
| `manim` | manimcommunity/manim | Math animations (Manim Community), JupyterLab/Hub added |
| `tinygrad` | nvidia/cuda:13.0.2-devel-ubuntu24.04 | Tinygrad + PyTorch (CUDA) |
| `test-forge` | quay.io/jupyter/datascience-notebook | Qdrant + LangChain + Ollama / LLM-vector experimentation |

All images: user remapped to **`jovyan` UID/GID 1000**, home migrated, default CMD **`jupyterhub-singleuser`**.

## Usage

```bash
docker pull ghcr.io/csed-ucm/jupyter-images:<environment-name>
```

See [`docs/index.md`](docs/index.md) for full details, and [docs site](https://csed-ucm.github.io/jupyter-images/).
