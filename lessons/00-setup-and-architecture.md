# 00 — Setup & architecture

## The one idea
You give Kubernetes **desired state** (YAML) and **controllers** keep running a loop until
**actual state** matches it. You don't run steps yourself. You describe the result you want.

```mermaid
flowchart LR
    You["you: kubectl apply -f app.yaml"] -->|desired state| API[kube-apiserver]
    API <--> ETCD[(etcd)]
    API --> C{controller loop}
    C -->|observe actual| W[cluster]
    C -->|diff ≠ 0 → act| W
    W -->|status| API
```

## Our lab: kind = Kubernetes in Docker
Every "node" is a Docker container (`docker ps` shows `learn-control-plane`, `learn-worker`, `learn-worker2`).
Inside each one: a kubelet + containerd running the real pods.

```mermaid
flowchart TB
    subgraph host["your laptop (Docker)"]
        subgraph cp["learn-control-plane"]
            api[kube-apiserver] --- etcd[(etcd)]
            api --- sch[kube-scheduler]
            api --- cm[kube-controller-manager]
            kl0[kubelet + containerd]
        end
        subgraph w1["learn-worker"]
            kl1[kubelet + containerd]
            kp1[kube-proxy]
        end
        subgraph w2["learn-worker2"]
            kl2[kubelet + containerd]
            kp2[kube-proxy]
        end
    end
    kubectl([kubectl]) -->|HTTPS| api
    kl1 -->|watch / report| api
    kl2 -->|watch / report| api
```

| Component | Lives on | Job |
|-----------|----------|-----|
| **kube-apiserver** | control plane | The *only* front door. Everything (kubectl, kubelets, controllers) talks to it. |
| **etcd** | control plane | Key-value DB holding all cluster state. Lose it = lose the cluster. |
| **kube-scheduler** | control plane | Picks *which node* a new pod goes to. |
| **kube-controller-manager** | control plane | Runs the reconcile loops (Deployments, ReplicaSets, Nodes…). |
| **kubelet** | every node | Agent: "API says pod X should run here" → tells containerd to run it. |
| **kube-proxy** | every node | Programs networking rules so Services route to pods. |
| **CNI (kindnet)** | every node | Gives pods IPs and connects them across nodes. |
| **CoreDNS** | as pods | Cluster DNS (`my-svc.my-ns.svc.cluster.local`). |

> Control-plane components themselves run *as pods* in the `kube-system` namespace —
> Kubernetes manages itself.

## Observed in the lab
Right after `kind create cluster`:
- nodes were `NotReady` and CoreDNS was `Pending`. The network plugin (CNI) hadn't started yet, so the
  scheduler had nowhere valid to put CoreDNS.
- A few seconds later the CNI started, the nodes went `Ready` and CoreDNS was scheduled. **That was the reconcile loop in action.**

## Commands
```bash
kubectl get nodes -o wide              # nodes, IPs, runtime
kubectl get pods -n kube-system -o wide # control-plane pods + which node they run on
kubectl describe node learn-worker     # capacity, conditions, pods on it
kubectl api-resources                  # every object type the API knows
kubectl explain pod.spec.containers    # built-in docs for any field
```

## Check yourself
1. Which component decides *where* a pod runs? Which one actually *starts* it?
2. What happens to running pods if the kube-apiserver goes down? (hint: kubelet already has its instructions)
3. Why can't CoreDNS start before the CNI is ready?
