# Diagrams

## Image contract + build pipeline

```mermaid
flowchart LR
    subgraph Repo[repo/csed-ucm/jupyter-images]
        D1[manim/Dockerfile]
        D2[tinygrad/Dockerfile]
        D3[test-forge/Dockerfile]
        D4[myenv/Dockerfile *future*]
    end
    Repo --> GH[GitHub Actions - push main]
    GH --> DISC[discover: dirs with Dockerfile]
    DISC --> MAT[matrix include]
    MAT --> BP[build + push per dir]
    BP --> GHCR[(ghcr.io/csed-ucm/jupyter-images)]
    GHCR --> TAGS[:&lt;dir&gt; mutable / :&lt;dir&gt;-&lt;sha&gt; immutable]
```

## jupyterhub-singleuser drop-in

```mermaid
sequenceDiagram
    participant H as JupyterHub (KubeSpawner)
    participant K as Cluster kubelet
    participant I as Image (jovyan 1000)
    H->>K: spawn pod (image = ghcr.io/csed-ucm/jupyter-images:&lt;dir&gt;)
    K->>I: run CMD jupyterhub-singleuser (token env)
    I->>H: register / serve notebook
```

## jovyan remap (custom bases)

```mermaid
graph LR
    BASE[base: manimuser:1000 / ubuntu:1000] --> GRP[groupmod -n jovyan]
    GRP --> USR[usermod -l jovyan -d /home/jovyan -m -g 1000]
    USR --> CHOWN[chown -R 1000:1000 /home/jovyan]
    CHOWN --> USER[USER 1000:1000 + CMD jupyterhub-singleuser]
```
