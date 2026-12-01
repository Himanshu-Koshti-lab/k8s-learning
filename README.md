# k8s-learning

Hands-on Kubernetes notes, one lesson at a time, on a local 3-node [kind](https://kind.sigs.k8s.io/) cluster.

| # | Lesson | Key ideas |
|---|--------|-----------|
| 00 | [Setup & architecture](lessons/00-setup-and-architecture.md) | control plane vs nodes, desired state, reconcile loop |

## Lab

```bash
kind create cluster --config manifests/00-setup/kind-cluster.yaml   # start
kind delete cluster --name learn                                     # wipe & start over anytime
```

Progress log: [PROGRESS.md](PROGRESS.md)

Tools: `kubectl` v1.37.3, `kind` v0.33.0 (in `~/.local/bin`), Docker.
