# Set up Kubernetes on Amazon Linux 2023 EC2

Build a single-node Kubernetes lab directly on an EC2 instance using kubeadm, containerd, and Flannel. The instance runs both the control plane and application pods. This setup is for learning and has a single point of failure.

## 1. Launch and connect to EC2

- Choose a current Amazon Linux 2023 AMI and an instance with at least 2 vCPUs and 4 GiB RAM. Allocate enough EBS space for container images and logs, such as 30 GiB for this lab.
- Keep the instance reachable by SSH. If you connect through a public IP, allow inbound TCP 22 only from your IP. The steps below run kubectl on the instance and use an SSH tunnel to reach the sample app. They require no inbound Kubernetes API or application ports.
- Give the instance outbound HTTPS access to package repositories and image registries, plus working DNS.
- Check that `10.244.0.0/16` (pods) and `10.96.0.0/12` (Services) do not overlap the VPC or connected networks. If they overlap, choose unused ranges, pass them to kubeadm, and set the same pod range in Flannel's manifest before applying it.

Connect as `ec2-user`. Replace `EC2_HOST` with the instance's reachable address, and adjust the key path.

```bash
ssh -i ~/.ssh/ec2-lab.pem ec2-user@EC2_HOST
```

## 2. Prepare the instance

These commands use the containerd 2.x package on current AL2023 AMIs. Run them on the instance. [AL2023 package list](https://docs.aws.amazon.com/linux/al2023/release-notes/all-packages-AL2023.12.html) · [Kubernetes container runtime requirements](https://v1-35.docs.kubernetes.io/docs/setup/production-environment/container-runtimes/)

```bash
sudo dnf install -y containerd iproute iptables-nft
containerd --version

sudo swapoff -a
swapon --show
getenforce
```

If `/etc/fstab` has a swap entry, remove or comment it out so swap stays off after reboot. AL2023 defaults to SELinux permissive mode, which this lab assumes. If your AMI enforces a custom SELinux policy, check its container runtime and CNI requirements before proceeding. [AL2023 SELinux defaults](https://docs.aws.amazon.com/linux/al2023/ug/selinux.html)

```bash
sudo tee /etc/modules-load.d/kubernetes.conf >/dev/null <<'MODULES'
overlay
br_netfilter
MODULES
sudo modprobe overlay
sudo modprobe br_netfilter

sudo tee /etc/sysctl.d/99-kubernetes.conf >/dev/null <<'SYSCTL'
net.bridge.bridge-nf-call-iptables = 1
net.bridge.bridge-nf-call-ip6tables = 1
net.ipv4.ip_forward = 1
SYSCTL
sudo sysctl --system
```

On this fresh instance, generate the default containerd configuration and set the runc runtime to use systemd cgroups, matching kubeadm's kubelet configuration.

```bash
sudo install -d /etc/containerd
containerd config default |
  sed 's/SystemdCgroup = false/SystemdCgroup = true/' |
  sudo tee /etc/containerd/config.toml >/dev/null
grep 'SystemdCgroup = true' /etc/containerd/config.toml
sudo systemctl enable containerd
sudo systemctl restart containerd
```

## 3. Install Kubernetes

This guide uses the Kubernetes v1.35 RPM repository so kubeadm, kubelet, and kubectl install from the same minor release. [Install kubeadm](https://v1-35.docs.kubernetes.io/docs/setup/production-environment/tools/kubeadm/install-kubeadm/)

```bash
sudo tee /etc/yum.repos.d/kubernetes.repo >/dev/null <<'REPO'
[kubernetes]
name=Kubernetes v1.35
baseurl=https://pkgs.k8s.io/core:/stable:/v1.35/rpm/
enabled=1
gpgcheck=1
gpgkey=https://pkgs.k8s.io/core:/stable:/v1.35/rpm/repodata/repomd.xml.key
exclude=kubelet kubeadm kubectl cri-tools kubernetes-cni
REPO

sudo dnf install -y --disableexcludes=kubernetes kubeadm kubelet kubectl
sudo crictl --runtime-endpoint unix:///run/containerd/containerd.sock info
sudo systemctl enable --now kubelet
```

The kubelet may restart while it waits for kubeadm to write its configuration.

## 4. Initialize the cluster and install pod networking

Use the instance's **primary private IPv4 address** from the EC2 console. Set the Kubernetes version to the installed kubeadm version for this bootstrap. [Create a cluster with kubeadm](https://v1-35.docs.kubernetes.io/docs/setup/production-environment/tools/kubeadm/create-cluster-kubeadm/)

```bash
PRIVATE_IP=10.0.1.23  # Replace with the instance's primary private IPv4 address.
sudo kubeadm init \
  --kubernetes-version="$(kubeadm version -o short)" \
  --apiserver-advertise-address="$PRIVATE_IP" \
  --cri-socket=unix:///run/containerd/containerd.sock \
  --pod-network-cidr=10.244.0.0/16

install -d -m 0700 "$HOME/.kube"
sudo install -m 0600 -o "$(id -u)" -g "$(id -g)" \
  /etc/kubernetes/admin.conf "$HOME/.kube/config"
```

The kubeconfig grants cluster-admin access. Keep it on the instance and use the `ec2-user` account for the remaining kubectl commands.

Install Flannel and allow workloads to run on the control-plane node. CoreDNS can stay Pending until networking is installed and the node can schedule it. [Flannel v0.28.11 release](https://github.com/flannel-io/flannel/releases/tag/v0.28.11)

```bash
kubectl apply -f https://github.com/flannel-io/flannel/releases/download/v0.28.11/kube-flannel.yml
kubectl taint nodes --all node-role.kubernetes.io/control-plane-
kubectl wait --for=condition=Ready node --all --timeout=180s
kubectl -n kube-system rollout status deployment/coredns --timeout=180s
kubectl get nodes -o wide
kubectl get pods -A
```

## 5. Start an app and verify access

Run a sample NGINX Deployment and Service on EC2. Leave the port-forward running in your SSH session.

```bash
kubectl create deployment web --image=nginx:alpine
kubectl expose deployment web --port=80 --target-port=80
kubectl rollout status deployment/web --timeout=180s
kubectl port-forward --address 127.0.0.1 svc/web 8080:80
```

From a second terminal on your own machine, open an SSH tunnel to the EC2 loopback port.

```bash
ssh -i ~/.ssh/ec2-lab.pem -N -o ExitOnForwardFailure=yes \
  -L 127.0.0.1:8080:127.0.0.1:8080 ec2-user@EC2_HOST
```

Open `http://127.0.0.1:8080` on your machine. You should see the NGINX welcome page. Stop both forwarding commands with Ctrl+C when finished.

## Check ports and recover after a reboot

Run these commands on EC2. If the node or pods fail to come back, inspect the containerd and kubelet logs.

```bash
sudo systemctl status containerd kubelet --no-pager
kubectl get nodes -o wide
kubectl get pods,svc -A -o wide
sudo ss -lntup
sudo journalctl -u containerd -u kubelet -n 100 --no-pager
```

Both services start on boot. Restart the port-forward and SSH tunnel when needed. To remove the sample app, run `kubectl delete deployment/web service/web`. When finished with the lab, terminate the instance and check for any retained EBS volumes or public IP allocations that can still incur charges.
