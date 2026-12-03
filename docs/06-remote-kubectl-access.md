# Remote Kubernetes Cluster Access Using kubectl

## 1. Overview

This document explains how remote access to the Kubernetes cluster was configured using `kubectl` from the Jumpbox virtual machine.

Instead of managing the cluster directly from the Control Plane machine, the Jumpbox was configured as the administration environment.

The Jumpbox communicates with the Kubernetes API Server over the Azure private network.

This approach demonstrates how Kubernetes clusters can be administered remotely using authenticated API requests.

## 2. Environment Architecture

The environment contains four Azure virtual machines:

| Machine | Role | Private IP |
|---|---|---|
| `jumpbox` | Kubernetes administration | `172.16.0.4` |
| `server` | Kubernetes Control Plane | `172.16.0.5` |
| `node-0` | Worker Node | `172.16.0.6` |
| `node-1` | Worker Node | `172.16.0.7` |

The Kubernetes API Server runs on the Control Plane machine.

The API Server endpoint used by the Jumpbox is:

`https://server.kubernetes.local:6443`

## 3. kubectl Configuration

kubectl is the command-line tool used to communicate with the Kubernetes API Server.

A kubeconfig file provides the information required to connect to a Kubernetes cluster, including:

- Cluster API Server endpoint.
- Certificate Authority information.
- User authentication credentials.
- Cluster and user context.

The administrator kubeconfig file was used to authenticate administrative requests.

The original administrator kubeconfig file was generated during the cluster bootstrap process.

## 4. Configuring Remote Cluster Access

The Jumpbox was configured to trust the Kubernetes Certificate Authority and communicate with the API Server.

The API Server endpoint was configured using:

```bash
{
  kubectl config set-cluster kubernetes-the-hard-way \
    --certificate-authority=ca.crt \
    --embed-certs=true \
    --server=https://server.kubernetes.local:6443

  kubectl config set-credentials admin \
    --client-certificate=admin.crt \
    --client-key=admin.key \
    --embed-certs=true

  kubectl config set-context kubernetes-the-hard-way \
    --cluster=kubernetes-the-hard-way \
    --user=admin

  kubectl config use-context kubernetes-the-hard-way
}

```

This configuration defines the Kubernetes cluster connection information in the kubectl configuration.

The CA certificate is embedded into the generated cluster configuration so that kubectl can verify the API Server certificate.

## 5. Verifying API Server Connectivity

Before using kubectl, API Server connectivity was tested from the Jumpbox.

```bash
curl --cacert ca.crt \
  https://server.kubernetes.local:6443/version
```

The request successfully returned Kubernetes version information.

The Kubernetes version returned was `v1.32.3`.

## 6. Managing the Cluster from the Jumpbox

After configuring the administrator kubeconfig, kubectl was used to manage the remote Kubernetes cluster.

### Check Cluster Information

```bash
kubectl cluster-info
```

### List Worker Nodes

```bash
kubectl get nodes
```

Both worker nodes successfully appeared in the cluster with a `Ready` status.

### List Kubernetes Pods

```bash
kubectl get pods -A -o wide
```

This command displays Pods across all namespaces, including their assigned nodes and IP addresses.

## 7. Why Use a Jumpbox?

A Jumpbox provides a dedicated administration entry point for accessing private infrastructure.

In this implementation, it was used to:

- Access the Kubernetes API Server remotely.
- Execute kubectl commands.
- Inspect cluster resources.
- Manage Kubernetes workloads.
- Verify cluster functionality.

The worker nodes and Control Plane were accessed through the private network rather than requiring direct public SSH access to every machine.

## 8. Security Considerations

The following security practices were considered:

- Use certificate-based authentication for Kubernetes API access.
- Protect administrator private keys and kubeconfig credentials.
- Restrict SSH access through Azure Network Security Group rules.
- Avoid committing sensitive credentials to public GitHub repositories.
- Use the API Server's TLS certificate verification when connecting remotely.

## 9. Summary

This implementation demonstrated how to configure remote Kubernetes administration using kubectl from an Azure Jumpbox.

The Jumpbox successfully communicated with the Kubernetes API Server through its private network endpoint.

Both worker nodes were visible and manageable from the Jumpbox, demonstrating successful remote cluster administration.