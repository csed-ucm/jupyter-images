# Use Cases

## UC1: Pull and run Manim in JupyterHub

1. Admin sets KubeSpawner `singleuser.image` to `ghcr.io/csed-ucm/jupyter-images:manim`.
2. Student starts a server → JupyterLab with Manim installed, running as `jovyan:1000`.
3. PVC mounts; notebooks writing files succeed (correct ownership inherited).

## UC2: GPU compute with tinygrad

1. Cluster node has NVIDIA GPU + CUDA drivers.
2. Student spawns `ghcr.io/csed-ucm/jupyter-images:tinygrad` (CUDA 13.0.2 base).
3. `import tinygrad; from tinygrad import Tensor` works; `torch.cuda.is_available()` reports GPU.
4. Fallback path: if `torch cu130` wheel unavailable, build **warns** but still ships with tinygrad (guarded `||`).

## UC3: LLM/vector experimentation (test-forge)

1. Student spawns `ghcr.io/csed-ucm/jupyter-images:test-forge`.
2. Notebook imports `langchain`, `qdrant_client`, `ollama` and runs a local Ollama service (mounted/configured by the cluster).
3. Vector DB + LLM chain runs inside the notebook.

## UC4: Add a new environment

1. Contributor creates `myenv/Dockerfile`.
2. Optional: follow jovyan remap pattern (if base user isn't already `jovyan`).
3. Push to `main` → CI discovers `myenv`, builds, pushes `:myenv` + `:myenv-<sha>`.
4. Contributor updates the matrices in README + `docs/features.md` (same commit) — advertised == shipped.

## UC5 (failure): env advertised but missing

1. User looks up the README matrix, picks `datascience` (currently listed).
2. `docker pull ghcr.io/csed-ucm/jupyter-images:datascience` → **404** (no Dockerfile, no image).
3. **Mitigation:** keep the matrix honest; note missing envs under "not shipped".

## UC6: Reproduce an exact build

1. Admin notes the SHA tag printed on a previous deploy: `jupyter-images:manim-<sha>`.
2. Later, pulls that tag — identical layers, regardless of later pushes to `:manim`.
