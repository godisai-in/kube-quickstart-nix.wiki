# Local Kubernetes without installing it

[Problem statement](https://github.com/tossconf/TossHack26-ProblemStatements/issues/24) | [Issues](https://github.com/godisai-in/kube-quickstart-nix/issues) | [Project board](https://github.com/orgs/godisai-in/projects/14)

This is the intended approach. It is a starting point: change it through discussion on an issue.

## What we are building

One or two commands that start a chosen Kubernetes version, run a hello-world service and clean up again.

## Intended approach

1. Confirm the constraints first. k0s runs on Linux and needs root to run a node; other systems would need a Linux virtual machine.
2. Provide k0s and kubectl through a Nix flake with pinned versions and hashes.
3. Run a single-node cluster with its data in one project folder.
4. Select the Kubernetes version by selecting a pinned k0s release.
5. Make cleanup as dependable as start.

## Design

```mermaid
flowchart LR
    U[User] --> F[Nix flake]
    F --> K[Pinned k0s and kubectl]
    K --> S[up script]
    S --> C[Single-node cluster]
    C --> H[Hello-world deployment and service]
    H --> L[localhost]
    S --> D[down script removes data and processes]
```

## Sample workflow

These command names are a proposal:

```bash
nix run github:godisai-in/kube-quickstart-nix#up
```

```bash
nix run github:godisai-in/kube-quickstart-nix#down
```

```mermaid
sequenceDiagram
    actor User
    participant Script
    participant Cluster
    User->>Script: up
    Script->>Cluster: Start single node
    Script->>Cluster: Wait until ready
    Script->>Cluster: Apply hello-world
    Script-->>User: localhost address
    User->>Script: down
    Script->>Cluster: Stop, reset and delete data
```

## Plan

| Stage | Issues | Done when |
|---|---|---|
| Feasibility | [1](https://github.com/godisai-in/kube-quickstart-nix/issues/1) | Supported platforms are written down |
| Run | [2](https://github.com/godisai-in/kube-quickstart-nix/issues/2), [3](https://github.com/godisai-in/kube-quickstart-nix/issues/3), [5](https://github.com/godisai-in/kube-quickstart-nix/issues/5) | A fresh machine reaches the hello-world page |
| Versions and cleanup | [4](https://github.com/godisai-in/kube-quickstart-nix/issues/4), [6](https://github.com/godisai-in/kube-quickstart-nix/issues/6) | Two versions work and cleanup leaves nothing |
| Explain | [7](https://github.com/godisai-in/kube-quickstart-nix/issues/7), [8](https://github.com/godisai-in/kube-quickstart-nix/issues/8) | Comparison and guide published |

## Open questions

- Can any part run without root?
- What is the smallest machine it must work on?
- How are macOS and Windows users served?
