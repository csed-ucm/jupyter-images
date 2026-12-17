# jupyter-images — Copilot Instructions

> Public GHCR Jupyter environment images for CSED JupyterHub clusters. Docs page set per `kb/templates/project-docs/README.md`.

## Sources of truth (read before proposing changes)

*   **Docs site:** [`docs/index.md`](docs/index.md) and the page set under `docs/` (Zensical-rendered).
*   **Image matrix:** [`docs/features.md`](docs/features.md) — the **exact** advertised-vs-shipped state.
*   **CI:** [`.github/workflows/build-and-publish.yaml`](.github/workflows/build-and-publish.yaml) — the canonical build pipeline.
*   **ADRs:** [`docs/adr/index.md`](docs/adr/index.md) — MADR format; **read before proposing architecture changes**; decisions are proposed/accepted in GitHub Discussions (category *ADRs*), then materialized.

## Rules

*   **Image conventions:** every image MUST be `jovyan` **UID/GID 1000** with migrated home dir (for custom bases: `groupmod`/`usermod` pattern in `manim/Dockerfile` / `tinygrad/Dockerfile`), and MUST default to **`jupyterhub-singleuser`** as CMD. Never ship an image that violates this.
*   **Advertise-vs-ship accuracy:** the README matrix and `docs/features.md` MUST match the directories that actually contain Dockerfiles. Currently `minimal`, `datascience`, `pytorch`, `tensorflow` are advertised but **missing** — never add an environment to the docs without a Dockerfile, and never delete a Dockerfile without updating the docs (same commit).
*   **CI matrix:** images are discovered automatically (`find . -maxdepth 2 -name Dockerfile`) and published to `ghcr.io/csed-ucm/jupyter-images:<dir>` + `<dir>-<sha>` by CI per push to `main`. New env = new subdirectory + Dockerfile; do not hardcode new paths in the workflow.
*   **Anti-reinvention rule:** build on best-of-breed bases (`quay.io/jupyter/*`, vendor images) — never rebuild a Jupyter stack from scratch.
*   Do **not** duplicate project info into the README — it stays thin; point to docs/.
*   New ADR: create a Discussion (MADR template, status `proposed`); after acceptance, run `scripts/adr-sync.py pull`. **Discussions are currently disabled on this repo** — record proposed topics in `docs/adr/index.md` instead.
*   Edit ADR files **only** via the sync script or a Discussion — `docs/adr/` is generated content.
*   Diagrams: Mermaid; keep sources in `docs/`.
