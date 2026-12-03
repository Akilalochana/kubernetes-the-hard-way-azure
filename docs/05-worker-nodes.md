# Kubernetes Worker Node Configuration

## 1. Overview

Worker Nodes are responsible for running containerized applications within a Kubernetes cluster.

In this implementation, two Debian GNU/Linux 12 virtual machines were configured as Kubernetes Worker Nodes:

- `node-0`
- `node-1`

Each worker node was manually configured with the required container runtime, Kubernetes components and networking plugins.

The configuration was completed without using automated Kubernetes installation tools such as `kubeadm`.

## 2. Worker Node Architecture

Each Worker Node contains several components that work together to run Kubernetes workloads.

| Component | Responsibility |
|---|---|
| kubelet | Communicates with the API Server and manages Pods on the node |
| kube-proxy | Implements Kubernetes Service networking |
| containerd | Manages container lifecycle and execution |
| runc | Provides low-level container execution |
| CNI Plugins | Configure container and Pod networking |

## 3. Container Runtime Installation

Kubernetes requires a container runtime to execute containers.

For this implementation, containerd was installed on both worker nodes.

### Component Versions

| Component | Version |
|---|---|
| containerd | `2.1.0-beta.0` |
| runc | `1.3.0-rc.1` |
| crictl | `v1.32.0` |

### containerd Configuration

containerd was configured using:

`/etc/containerd/config.toml`

The container runtime was configured as a systemd-managed service.

### Verification

```bash
containerd --version
systemctl status containerd
```

The containerd service was verified as `active` on both worker nodes.

## 4. Container Execution with runc

runc is a low-level container runtime that provides container execution functionality.

It works with containerd to create and manage containers according to the OCI runtime specification.

Verification command:

```bash
runc --version
```

## 5. Container Network Interface (CNI)

The Container Network Interface (CNI) provides the networking configuration required for containers and Kubernetes Pods.

CNI plugins were installed on both worker nodes.

### CNI Configuration Files

The following configuration files were placed in:

`/etc/cni/net.d/`

| File | Purpose |
|---|---|
| `10-bridge.conf` | Configures bridge-based Pod networking |
| `99-loopback.conf` | Configures loopback networking |

CNI plugin binaries were installed under:

`/opt/cni/bin/`

### Pod CIDR Assignments

Each worker node was assigned a separate Pod CIDR range.

| Worker Node | Pod CIDR |
|---|---|
| node-0 | `10.200.0.0/24` |
| node-1 | `10.200.1.0/24` |

These ranges provide separate Pod IP address spaces for the two worker nodes.

### Kernel Networking Configuration

To allow `iptables` to inspect bridged Pod traffic, the `br-netfilter` kernel module was loaded and bridge sysctl parameters were enabled (`net.bridge.bridge-nf-call-iptables = 1`). Swap memory was also verified as disabled (`swapoff -a`) to meet Kubelet requirements.


## 6. Kubelet Configuration

The kubelet is the primary node agent responsible for managing Pods assigned to a worker node.

It communicates with the Kubernetes API Server and ensures that the required containers are running.

Each worker node was configured with its own kubelet configuration and kubeconfig file.

### Configuration Files

| File / Directory | Purpose |
|---|---|
| `/var/lib/kubelet/kubelet-config.yaml` | Kubelet configuration |
| `/var/lib/kubelet/kubeconfig` | Kubelet API authentication configuration |
| `/var/lib/kubelet/` | Kubelet state and configuration directory |

### Verification

```bash
kubelet --version
systemctl status kubelet
```

The kubelet service was verified as `active` on both worker nodes.

## 7. Kube-proxy Configuration

kube-proxy is responsible for implementing Kubernetes Service networking on worker nodes.

It configures the required networking rules so that traffic can reach the appropriate Service backends.

Each worker node was configured with kube-proxy and its own kubeconfig file.

### Verification

```bash
kube-proxy --version
systemctl status kube-proxy
```

The kube-proxy service was verified as `active` on both worker nodes.

## 8. Worker Node Registration

After configuring the container runtime, kubelet, kube-proxy and required certificates, both worker nodes successfully registered with the Kubernetes Control Plane.

The nodes were verified from the Jumpbox using:

```bash
kubectl get nodes
```

Both nodes successfully reached the `Ready` state.

The verified cluster nodes were:

| Node | Status | Kubernetes Version |
|---|---|---|
| node-0 | Ready | v1.32.3 |
| node-1 | Ready | v1.32.3 |

## 9. Summary

This implementation provided practical experience with configuring Kubernetes Worker Nodes manually.

It covered container runtime installation, container execution, CNI networking, kubelet configuration, kube-proxy setup and worker node registration.

Both worker nodes successfully joined the Kubernetes cluster and reached the `Ready` state.