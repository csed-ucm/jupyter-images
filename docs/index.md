---
title: jupyter-images
short_description: Public GHCR Jupyter environment images (jovyan UID/GID 1000, jupyterhub-singleuser) for CSED JupyterHub clusters, built by CI matrix discovery per subdirectory.
status: active
stack: Docker, GitHub Actions, GHCR, JupyterHub, CUDA (tinygrad), Qdrant/LangChain/Ollama (test-forge), Manim
links:
  site: https://csed-ucm.github.io/jupyter-images/
  repo: https://github.com/csed-ucm/jupyter-images
tags: [jupyter, docker, ghcr, jupyterhub, kubernetes, images, ucmerced]
---

# CSED Jupyter Images

Public Docker images providing pre-configured Jupyter environments for CSED coursework and research, optimized for Kubernetes-based JupyterHub clusters. Each subdirectory contains one image; CI builds and publishes each to **GHCR** (`ghcr.io/csed-ucm/jupyter-images:<dir>`).

## Exact status of the environment matrix

| Image | Dockerfile | Published by CI | Notes |
|---|---|---|---|
| `manim` | ✅ `manim/Dockerfile` | ✅ | Manim Community base + JupyterLab/Hub |
| `tinygrad` | ✅ `tinygrad/Dockerfile` | ✅ | CUDA 13.0.2 + tinygrad + torch |
| `test-forge` | ✅ `test-forge/Dockerfile` | ✅ | datascience-notebook + Qdrant/LangChain/Ollama |
| `minimal` | ❌ advertised, **missing** | ❌ | README claims Python-only |
| `datascience` | ❌ advertised, **missing** | ❌ | README claims R + Julia stack |
| `pytorch` | ❌ advertised, **missing** | ❌ | README claims PyTorch + CUDA |
| `tensorflow` | ❌ advertised, **missing** | ❌ | README claims TF + CUDA |

> ⚠️ **Advertise vs ship:** only 3 of the 7 listed environments actually exist. Keep the README/docs matrix in sync with the Dockerfiles.

## Conventions (see [architecture](architecture.md))

- **jovyan UID/GID 1000** — base users remapped to `jovyan`, home migrated (`usermod -l`/`groupmod -n`), so PVCs mount with correct permissions.
- **Default CMD `jupyterhub-singleuser`** — works as-is with standard JupyterHub.

## Links

- [Quick start](quickstart.md) · [Architecture](architecture.md) · [Infrastructure](infrastructure.md)
- [Features](features.md) · [Problem](problem.md) · [User stories](user-stories.md) · [Use cases](use-cases.md)
- [Diagrams](diagrams.md) · [Roadmap](roadmap.md) · [ADRs](adr/index.md)
