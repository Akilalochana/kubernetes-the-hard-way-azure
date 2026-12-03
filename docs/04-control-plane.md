# Kubernetes Control Plane Configuration

## 1. Overview

The Kubernetes Control Plane is responsible for managing the overall state of the cluster.

It exposes the Kubernetes API, makes scheduling decisions and continuously works to maintain the desired state of the cluster.

In this implementation, the Control Plane components were manually installed and configured on the `server` virtual machine running Debian GNU/Linux 12.

The following components were configured:

- kube-apiserver
- kube-controller-manager
- kube-scheduler
- etcd

The Kubernetes components were configured without using automated installation tools such as `kubeadm`.

## 2. Control Plane Architecture

The Control Plane consists of multiple components with different responsibilities.

| Component | Responsibility |
|---|---|
| kube-apiserver | Exposes the Kubernetes API and handles API requests |
| etcd | Stores Kubernetes cluster state |
| kube-controller-manager | Runs controllers that maintain the desired cluster state |
| kube-scheduler | Assigns newly created Pods to suitable worker nodes |

### Component Interaction

1. Users and Kubernetes components communicate with the API Server.
2. The API Server validates requests and interacts with etcd to persist cluster state.
3. The Controller Manager monitors cluster resources and works to maintain their desired state.
4. The Scheduler selects suitable worker nodes for newly created Pods.

## 3. Kubernetes API Server

The kube-apiserver is the central entry point for interacting with the Kubernetes cluster.

It handles API requests, authentication, authorization and admission processing.

### Configuration

The API Server was installed and configured on the `server` machine.

The API Server endpoint used in this implementation was:

`https://server.kubernetes.local:6443`

TLS certificates were configured to support secure API communication.

The API Server was also configured to communicate with etcd and the worker-node Kubelet APIs.

### Verification

The API Server service was verified using systemd:

```bash
systemctl status kube-apiserver
```

The API endpoint was also tested from the Jumpbox:

```bash
curl --cacert ca.crt \
  https://server.kubernetes.local:6443/version
```

The request successfully returned Kubernetes version information.


| Directory / File Path | Purpose |
|---|---|
| `/usr/local/bin/` | Control plane binaries (`kube-apiserver`, `kube-controller-manager`, `kube-scheduler`, `kubectl`) |
| `/var/lib/kubernetes/` | TLS certificates, private keys, `encryption-config.yaml`, and component `kubeconfig` files |
| `/etc/kubernetes/config/` | Scheduler configuration file (`kube-scheduler.yaml`) |
| `/etc/systemd/system/` | systemd unit files (`kube-apiserver.service`, `kube-controller-manager.service`, `kube-scheduler.service`) |


## 4. Kubernetes Controller Manager

The kube-controller-manager runs the controllers responsible for maintaining the desired state of Kubernetes resources.

Examples include:

- Node Controller
- Replication Controller
- Endpoint Controller
- Service Account Controller

The Controller Manager was installed and configured on the Control Plane machine.

### Verification

```bash
systemctl status kube-controller-manager
```

The service was verified as `active`.

## 5. Kubernetes Scheduler

The kube-scheduler is responsible for selecting suitable worker nodes for newly created Pods.

It evaluates available nodes based on scheduling requirements and constraints.

In this implementation, the Scheduler was configured as a systemd-managed service on the Control Plane machine.

### Verification

```bash
systemctl status kube-scheduler
```

The service was verified as `active`.

## 6. Role-Based Access Control (RBAC)

Role-Based Access Control (RBAC) controls what authenticated users and service accounts are allowed to do within a Kubernetes cluster.

RBAC uses the following main resources:

| Resource | Purpose |
|---|---|
| Role | Defines permissions within a namespace |
| ClusterRole | Defines cluster-level or reusable permissions |
| RoleBinding | Grants a Role or ClusterRole to an identity within a namespace |
| ClusterRoleBinding | Grants a ClusterRole to an identity across the cluster |

### API Server to Kubelet Authorization

The Kubernetes API Server communicates with worker-node Kubelets for operations such as retrieving container logs and executing commands inside containers.

A dedicated RBAC configuration was created for API Server to Kubelet communication.

Configuration file:

`/root/kube-apiserver-to-kubelet.yaml`

The configuration was applied to the cluster to provide the required permissions.

## 7. Systemd Service Management

The Control Plane components were configured as systemd services.

The following services were enabled and started:

| Service | Purpose |
|---|---|
| `etcd` | Kubernetes cluster data storage |
| `kube-apiserver` | Kubernetes API |
| `kube-controller-manager` | Cluster controllers |
| `kube-scheduler` | Pod scheduling |

Services were managed using systemd commands.

Example:

```bash
systemctl is-active kube-apiserver
systemctl is-active kube-controller-manager
systemctl is-active kube-scheduler
systemctl is-active etcd
```

The services were verified as `active`.

## 8. Summary

This implementation provided practical experience with manually deploying and configuring the Kubernetes Control Plane.

It demonstrated how the API Server, etcd, Controller Manager and Scheduler work together to manage cluster resources and maintain the desired state.

RBAC configuration was also applied to support authorized communication between the API Server and worker-node Kubelets.