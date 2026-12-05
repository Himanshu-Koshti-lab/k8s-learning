# Set up the kind lab on a fresh Linux machine

Run these commands from your regular Linux terminal. The lab uses Docker Engine, kind, and kubectl. The install commands cover Ubuntu, Debian, and Arch Linux on x86-64 or ARM64.

## 1. Install and start Docker

On Ubuntu or Debian, install the base tools and Docker from your distribution's package repository.

```bash
sudo apt update
sudo apt install -y ca-certificates curl git make openssl docker.io
```

On Arch Linux, install the equivalent packages.

```bash
sudo pacman -Syu --needed ca-certificates curl git make openssl docker
```

Start Docker and give your user access to it. Membership in the `docker` group grants root-level privileges. Log out and back in after running these commands. [Docker post-installation guide](https://docs.docker.com/engine/install/linux-postinstall/)

```bash
sudo systemctl enable --now docker.service
sudo usermod -aG docker "$USER"
```

After signing back in, verify that Docker works under your user account.

```bash
docker run --rm hello-world
```

## 2. Install kubectl and kind

These are the versions listed in this repo's README. The commands pick the binary for your CPU and check the kubectl download before installing it. [kubectl installation guide](https://kubernetes.io/docs/tasks/tools/install-kubectl-linux/) · [kind quick start](https://kind.sigs.k8s.io/docs/user/quick-start/)

```bash
(
  set -e
  case "$(uname -m)" in
    x86_64) arch=amd64 ;;
    aarch64) arch=arm64 ;;
    *) echo "Unsupported CPU architecture" >&2; exit 1 ;;
  esac

  install_dir=$(mktemp -d)
  trap 'rm -rf "$install_dir"' EXIT
  cd "$install_dir"

  kubectl_url="https://dl.k8s.io/release/v1.37.3/bin/linux/${arch}/kubectl"
  curl -fsSLo kubectl "$kubectl_url"
  curl -fsSLo kubectl.sha256 "$kubectl_url.sha256"
  printf '%s  kubectl\n' "$(cat kubectl.sha256)" | sha256sum --check

  curl -fsSLo kind "https://kind.sigs.k8s.io/dl/v0.33.0/kind-linux-${arch}"
  sudo install -m 0755 kubectl kind /usr/local/bin/
)
kubectl version --client
kind version
```

## 3. Create the cluster

```bash
git clone https://github.com/Himanshu-Koshti-lab/k8s-learning.git
cd k8s-learning

kind create cluster --config manifests/00-setup/kind-cluster.yaml --wait 180s
kubectl --context kind-learn get nodes
kubectl --context kind-learn get pods -A
```

Expect three `Ready` nodes named `learn-control-plane`, `learn-worker`, and `learn-worker2`. The [kind manifest](../manifests/00-setup/kind-cluster.yaml) publishes host TCP port `30080` to port `30080` on the control-plane node. An app can use that mapping once you deploy a Service with NodePort `30080`. kind also publishes the Kubernetes API on a local port. Use `kubectl --context kind-learn cluster-info` to see the API address on your machine.

## 4. Deploy apps and open them locally

The fresh cluster starts with Kubernetes system workloads. Deploy the apps from their own repositories using their deployment instructions. Start with the [company playbook's boot order](../company-playbook.md#6-boot-the-company) and the [application case study](../case-studies/01-my-four-apps-on-kind.md). For Red Skull, follow its README for PostgreSQL and login Secret setup, and use the existing `kind-learn` cluster. [Red Skull setup](https://github.com/Himanshu-Koshti-lab/red-skull#readme)

After deploying an app, run its port-forward in a separate terminal. It stays active while that command runs. For example, Red Skull is available at `http://localhost:8091` after running:

```bash
kubectl --context kind-learn -n red-skull port-forward svc/red-skull 8091:80
```

| Namespace | Service | TCP service port | Local port with port-forward |
|---|---|---:|---:|
| `red-skull` | `red-skull` | 80 | 8091 |
| `rpaas` | `rpaas` | 4000 | 8101 |
| `pgaas` | `pgaas` | 8090 | 8102 |
| `vault-manager` | `vault-manager` | 8080 | 8103 |
| `taskmanager` | `taskmanager` | 8080 | 8104 |

The playbook also covers starting Jenkins and Nexus separately in Docker.

## 5. See what is running and where

```bash
kubectl --context kind-learn get pods,svc,ingress -A -o wide
kubectl --context kind-learn get endpointslices -A
docker ps --format 'table {{.Names}}\t{{.Ports}}'
sudo ss -lntup
```

Use `kubectl get svc` for Kubernetes service ports and EndpointSlices for their backend ports. Use `docker ps` for Docker port mappings. For example, `127.0.0.1:8080->8080/tcp` publishes a container port on the host loopback interface. Use `ss` to find active host listeners, including running port-forwards.

## Restart after a reboot or reset the lab

The cluster survives a reboot or a Docker restart: its nodes are Docker containers, and their data stays on disk. The containers often stay stopped, though. Then `kubectl` fails with `connection refused` on `127.0.0.1:<port>`, and `docker ps -a` shows the `learn-*` nodes as `Exited` (observed 2026-12-06).

**Containers stopped (usual after a reboot):** start them again. Don't run `kind create`. It fails with "node(s) already exist", and deleting and recreating the cluster would lose every deployed app.

```bash
sudo systemctl start docker.service        # skip if Docker starts on boot
docker ps -a --filter name=learn           # learn-control-plane, learn-worker, learn-worker2
docker start learn-control-plane learn-worker learn-worker2
kubectl --context kind-learn wait --for=condition=Ready nodes --all --timeout=180s
kubectl --context kind-learn get pods -A   # apps come back on their own
```

Port-forwards don't survive a restart. Run them again for the apps you need (the table in step 4 lists the ports):

```bash
cd ~/Work/RPaaS && make port-forward          # 8101
cd ~/Work/PGaas && make port-forward          # 8102
cd ~/Work/vault-manager && make port-forward  # 8103
cd ~/Work/TaskManager && make port-forward    # 8104
kubectl --context kind-learn -n red-skull port-forward svc/red-skull 8091:80
```

**Cluster gone (`kind get clusters` prints nothing):** create it from this repo's config, `manifests/00-setup/kind-cluster.yaml`. Don't use Red Skull's `deploy/kind-cluster.yaml`, which lacks the 30080 mapping. Then redeploy the apps with the `make deploy` loop in the [company playbook](../company-playbook.md#61-once-day-zero-setup).

| Situation | Command |
|---|---|
| Nodes `Exited` after a reboot | `docker start learn-control-plane learn-worker learn-worker2` |
| No cluster at all | `kind create cluster --config manifests/00-setup/kind-cluster.yaml`, then `make deploy` per app |
| Start over on purpose | `kind delete cluster --name learn`, then create it again |

Deleting the cluster removes its workloads and data stored on the kind nodes.
