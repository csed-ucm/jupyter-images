# Problem

## Who has the problem

CSED instructors and students running **JupyterHub on Kubernetes** (e.g., course clusters) need consistent, correct-permission notebook environments. Each course wants different tooling (math animations, CUDA deep learning, LLM/vector experimentation) on the same cluster, without maintaining per-course images from scratch.

## Why existing solutions fail

- **Vendor images** (`manimcommunity/manim`, `nvidia/cuda`) are not JupyterHub-friendly: their users have arbitrary names/UIDs and no `jupyterhub-singleuser` entrypoint, so they break PVC permissions and spawner config.
- **`quay.io/jupyter/*`** solves that, but doesn't ship Manim, tinygrad+CUDA, or LLM tooling; users would bolt them on per course, producing divergence.
- **Ad hoc images** per project duplicate the jovyan remap logic and "just work on my machine" bases, making cluster behavior unpredictable.

## The gap

A small, standard set of **pre-configured, JupyterHub-ready images** (jovyan 1000, singleuser default) with one canonical build pipeline (matrix-discovered, GHCR-published, SHA-tagged).
