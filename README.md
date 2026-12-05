# k8s-learning

Hands-on Kubernetes notes, one lesson at a time, on a local 3-node [kind](https://kind.sigs.k8s.io/) cluster.

| # | Lesson | Key ideas |
|---|--------|-----------|
| 00 | [Setup & architecture](lessons/00-setup-and-architecture.md) | control plane vs nodes, desired state, reconcile loop |

**Case studies:** real deployments to revisit as the lessons go on.

| # | Case study | Key ideas |
|---|------------|-----------|
| 01 | [My four apps on kind](case-studies/01-my-four-apps-on-kind.md) | namespaces, Deployments vs StatefulSets, Services, ConfigMaps/Secrets, PVCs, probes, init containers, four real failures |

**Company playbook:** [company-playbook.md](company-playbook.md): every project I have, run together as one small software company: who uses what, the port map, booting it all, shipping a service end to end, runbooks and the gaps still to close.

## Lab

On a new machine, follow the [fresh Linux setup guide](docs/fresh-linux-setup.md).

```bash
kind create cluster --config manifests/00-setup/kind-cluster.yaml   # create (only if `kind get clusters` is empty)
docker start learn-control-plane learn-worker learn-worker2          # after a reboot: the cluster exists, nodes are stopped
kind delete cluster --name learn                                     # wipe & start over anytime
```

After a reboot, see [Restart after a reboot](docs/fresh-linux-setup.md#restart-after-a-reboot-or-reset-the-lab). Port-forwards need to be run again.

Progress log: [PROGRESS.md](PROGRESS.md)

Tools: `kubectl` v1.37.3, `kind` v0.33.0 (in `~/.local/bin`), Docker.
