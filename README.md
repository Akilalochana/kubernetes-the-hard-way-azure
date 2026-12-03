# Kubernetes The Hard Way on Microsoft Azure

![Kubernetes](https://img.shields.io/badge/Kubernetes-v1.32.3-326CE5?logo=kubernetes&logoColor=white)
![Microsoft Azure](https://img.shields.io/badge/Microsoft_Azure-Cloud-0078D4?logo=microsoftazure&logoColor=white)
![Debian](https://img.shields.io/badge/Debian-12-A81D33?logo=debian&logoColor=white)
![containerd](https://img.shields.io/badge/containerd-2.1.0--beta.0-575757?logo=containerd&logoColor=white)

> A hands-on Kubernetes cluster implementation on Microsoft Azure, inspired by [Kelsey Hightower's Kubernetes The Hard Way](https://github.com/kelseyhightower/kubernetes-the-hard-way).

## 📌 Project Overview

This project documents my hands-on experience building and configuring a Kubernetes cluster manually using **Microsoft Azure Virtual Machines**.

Following the learning approach of 'Kubernetes The Hard Way,' I explored the fundamental components and configurations involved in bootstrapping a Kubernetes cluster—without relying on managed services like Azure Kubernetes Service (AKS) or automated installation tools such as `kubeadm`.

The main objective was to understand how various Kubernetes components interact, covering aspects such as infrastructure provisioning, networking, TLS authentication, data encryption, control plane configuration, and worker node setup.

This is a learning-focused implementation and is not intended for production-ready Kubernetes deployment.

## Architecture & Technical Diagrams

This section provides visual representations of the Azure infrastructure and Kubernetes cluster implementation.

### 1. Azure Infrastructure Architecture

Illustrates the four Azure virtual machines, including the Jumpbox, Control Plane, and two Worker Nodes.

![Azure Kubernetes Architecture](diagrams/architecture.png)

### 2. Kubernetes Pod Networking

Illustrates the worker node network configuration, Pod CIDR allocations, CNI configuration, and verified Nginx Service access paths.

![Kubernetes Pod Networking](diagrams/networking.png)

### 3. Kubernetes Authentication & PKI

Illustrates the Certificate Authority (CA), Kubernetes client certificates, API Server authentication, kubelet authentication, and RBAC authorization.

![Kubernetes Authentication Architecture](diagrams/authentication.png)

## Verification Evidence

The following screenshots demonstrate the successful implementation
and verification of the Kubernetes cluster.

### 1. Cluster Overview

Shows both worker nodes in Ready state and the Kubernetes version.

![Cluster Overview](screenshots/cluster-overview.png)

### 2. Control Plane Services

Shows the active status of the Kubernetes control plane services
and etcd.

![Control Plane](screenshots/control-plane.png)

### 3. Nginx Service Test

Shows the running Nginx Pod, NodePort Service, and successful
HTTP 200 response.

![Nginx Service Test](screenshots/nginx-service-test.png)


### Infrastructure Overview

| Machine | Role | Private IP | Pod CIDR |
|---|---|---|---|
| `jumpbox` | Administration / Jump Host | `172.16.0.4` | N/A |
| `server` | Control Plane & etcd | `172.16.0.5` | N/A |
| `node-0` | Worker Node | `172.16.0.6` | `10.200.0.0/24` |
| `node-1` | Worker Node | `172.16.0.7` | `10.200.1.0/24` |

**Cloud infrastructure:** Microsoft Azure  
**Operating System:** Debian GNU/Linux 12 (Bookworm)  
**Kubernetes Version:** v1.32.3

**Azure Network Configuration**

- Resource Group: `rg-kubernetes-lab`
- Region: `East US`
- Virtual Network: `vnet-eastus-1`
- VNet Address Space: `172.16.0.0/16`
- Subnet: `snet-eastus-1`
- Subnet Range: `172.16.0.0/24`

## ⚙️ Technology Stack

| Technology | Purpose |
|---|---|
| Microsoft Azure | Virtual machine and network infrastructure |
| Debian Linux 12 | Operating system |
| Kubernetes v1.32.3 | Container orchestration |
| etcd | Kubernetes cluster data storage / memory |
| containerd | Container runtime |
| runc | Container execution |
| CNI Plugins | Container networking |
| crictl | Container runtime debugging |
| OpenSSL / CFSSL | Certificate generation and management |
| systemd | Linux service management |
| kubectl | Kubernetes cluster administration |

### Component Versions

The following versions were used during the implementation:

| Component | Version |
|---|---|
| Kubernetes | `v1.32.3` |
| etcd | `v3.6.0-rc.3` |
| containerd | `v2.1.0-beta.0` |
| runc | `v1.3.0-rc.1` |
| CNI Plugins | `v1.6.2` |
| crictl | `v1.32.0` |

## 📚 Documentation

This repository organizes the implementation into the following technical sections.

| # | Documentation | Description |
|---|---|---|
| 01 | [Azure Infrastructure](docs/01-azure-infrastructure.md) | Azure VMs, private networking, hostnames, SSH and Network Security Groups |
| 02 | [PKI & Authentication](docs/02-pki-and-authentication.md) | Certificate Authority, TLS certificates, private keys, CSRs and kubeconfig files |
| 03 | [etcd & Data Encryption](docs/03-etcd-and-encryption.md) | etcd setup and Kubernetes Secret encryption at rest |
| 04 | [Control Plane](docs/04-control-plane.md) | API Server, Scheduler, Controller Manager and RBAC configuration |
| 05 | [Worker Nodes](docs/05-worker-nodes.md) | containerd, runc, CNI plugins, kubelet and kube-proxy |
| 06 | [Remote kubectl Access](docs/06-remote-kubectl-access.md) | Accessing the Kubernetes API Server remotely from the Jumpbox |
| 07 | [Pod Networking](docs/07-pod-networking.md) | Pod CIDRs, Linux routing and cross-node Pod communication |
| 08 | [Smoke Tests](docs/08-smoke-tests.md) | Secret encryption, Deployments, port-forwarding, logs, exec and NodePort |
| 09 | [Azure Troubleshooting](docs/09-azure-troubleshooting.md) | Issues encountered during the implementation and their solutions |

## 🔍 Key Technical Concepts Explored

### 1. Infrastructure and Networking
- Provisioning and accessing Azure Virtual Machines through SSH.
- Configuring hostnames and private IP-based communication.
- Understanding Virtual Networks and Network Security Groups.
- Configuring Pod CIDRs and Linux network routes.

### 2. PKI and Authentication
- Creating a Certificate Authority (CA).
- Generating private keys, Certificate Signing Requests (CSRs) and certificates.
- Understanding TLS authentication between Kubernetes components.
- Generating kubeconfig files for cluster components and administrators.

### 3. Control Plane and etcd
- Understanding the Kubernetes API Server.
- Configuring etcd as the cluster's data store.
- Setting up the Scheduler and Controller Manager.
- Configuring RBAC permissions for Kubelet authorization.

### 4. Worker Node Configuration
- Installing containerd and runc.
- Configuring CNI bridge and loopback networking.
- Installing and configuring kubelet and kube-proxy.
- Understanding Kubernetes binary locations, configuration directories and systemd unit files.

### 5. Security and Data Encryption
- Configuring TLS certificates for Kubernetes components.
- Understanding Kubernetes authentication and authorization.
- Configuring encryption at rest for Kubernetes Secrets.

## ✅ Cluster Validation

After completing the cluster setup, I performed end-to-end smoke tests to verify the main Kubernetes functionality.

| Validation | Result |
|---|---|
| Kubernetes API Server access | Passed |
| Worker node registration | Passed |
| Worker node readiness | Passed |
| Kubernetes Secret encryption at rest | Passed |
| Nginx Deployment | Passed |
| Pod status (`Running`) | Passed |
| Pod port-forwarding | Passed |
| Container logs retrieval | Passed |
| Container command execution using `kubectl exec` | Passed |
| NodePort Service access | Passed |

### Example Verification

**Worker Nodes**

```bash
kubectl get nodes
```

Both worker nodes successfully reached the `Ready` state.

**Running Workload**

```bash
kubectl get pods -A
```

An Nginx Pod was successfully deployed and reached the `Running` state.

**HTTP Connectivity**

HTTP connectivity was verified through:

- `kubectl port-forward`, returning HTTP `200`.
- NodePort access through `node-1`, returning HTTP `200`.

**Secret Encryption**

Verified the encrypted representation of a Kubernetes Secret in etcd using `etcdctl` and `hexdump`.

## 📂 Repository Structure

```text
kubernetes-the-hard-way-azure/
│
├── README.md
├── .gitignore
│
├── docs/
│   ├── 01-azure-infrastructure.md
│   ├── 02-pki-and-authentication.md
│   ├── 03-etcd-and-encryption.md
│   ├── 04-control-plane.md
│   ├── 05-worker-nodes.md
│   ├── 06-remote-kubectl-access.md
│   ├── 07-pod-networking.md
│   ├── 08-smoke-tests.md
│   └── 09-azure-troubleshooting.md
│
├── diagrams/
│   └── architecture.png
│
├── screenshots/
│   ├── azure-vm-overview.png
│   ├── cluster-overview.png
│   ├── control-plane.png
│   └── nginx-service-test.png
│
└── scripts/
    └── verify-cluster.sh
```

## 🎯 Key Learning Outcomes

Through this implementation, I gained practical experience in:

- Understanding Kubernetes architecture and its core components.
- Provisioning and managing cloud-based Linux infrastructure.
- Working with TLS certificates and Kubernetes authentication.
- Understanding container runtimes and Linux system services.
- Configuring Kubernetes networking and Pod communication.
- Verifying Kubernetes workloads and cluster functionality.
- Troubleshooting infrastructure and cluster configuration issues.

## 👨‍💻 Author

**Akila Lochana**

Computer Science Undergraduate | Cloud & DevOps Enthusiast

- GitHub: [Akila Lochana](https://github.com/Akilalochana)
- LinkedIn: [Akila Lochana](https://www.linkedin.com/in/akilalochana/)

## 🙏 Acknowledgements

This project was inspired by and follows the learning approach of:

[Kelsey Hightower – Kubernetes The Hard Way](https://github.com/kelseyhightower/kubernetes-the-hard-way)

The original project provided the foundation for understanding the manual Kubernetes bootstrap process. This repository documents my own Azure-based implementation, configuration experience and learning notes.

---

*Built as a hands-on learning project to understand Kubernetes internals, cloud infrastructure and container orchestration.*
