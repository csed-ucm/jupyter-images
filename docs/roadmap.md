# Roadmap

- [x] 1. Publish `manim` image (jovyan remap, singleuser CMD)
- [x] 2. Publish `tinygrad` (CUDA 13.0.2, guarded torch install)
- [x] 3. Publish `test-forge` (Qdrant + LangChain + Ollama on datascience-notebook)
- [x] 4. CI: matrix-discovered build-and-publish to GHCR (mutable + SHA tags)
- [ ] 5. Ship the **advertised but missing** envs: `minimal`, `datascience`, `pytorch`, `tensorflow` (or remove them from the docs/README matrix)
- [ ] 6. CI convention tests: assert UID/GID 1000 and `jupyterhub-singleuser` CMD after build
- [ ] 7. Layer caching (buildx cache) to speed up rebuilds
- [ ] 8. Image scanning (Trivy/Grype) + SBOM
- [ ] 9. Signing (cosign) for supply-chain trust
- [ ] 10. Multi-arch builds (arm64) if cluster fleet diversifies
- [ ] 11. Size vs startup-latency benchmarks per env (see ADR topic below)
