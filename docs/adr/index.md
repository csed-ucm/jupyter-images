# Architecture Decisions

This project currently has **no materialized ADRs**.

Decisions are proposed/accepted in GitHub Discussions (category *ADRs*) and materialized to `docs/adr/` via `scripts/adr-sync.py` — see the MADR template in `kb/templates/adr-template.md`.

> **Note:** Discussions are **disabled** on `csed-ucm/jupyter-images` (`has_discussions: false`), so the Discussion-driven flow cannot be used yet. The decision topics below are recorded here as proposed history candidates; convert them to real proposed ADRs when Discussions are enabled.

## Candidate decision topics (from image conventions)

| # | Topic | Status |
|---|---|---|
| — | jovyan UID/GID 1000 standardization across all images | proposed (no discussion) |
| — | Advertise-vs-ship CI matrix (docs/README must match built images) | proposed (no discussion) |
| — | Per-environment tagging scheme (`<dir>` + `<dir>-sha`) | proposed (no discussion) |
| — | GPU/CUDA base image choice (nvidia/cuda Devel vs runtime) | proposed (no discussion) |
| — | Image size vs startup latency trade-off (esp. test-forge / Ollama) | proposed (no discussion) |
| — | GHCR versioning / immutability strategy | proposed (no discussion) |
