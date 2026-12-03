# Kubernetes Pod Networking

## 1. Overview

Kubernetes Pod Networking enables Pods running on worker nodes to communicate with other Pods and services within the cluster.

In this implementation, Pod networking was configured manually using Linux networking components and Container Network Interface (CNI) plugins.

Each worker node was assigned a separate Pod CIDR range to provide IP addresses for Pods running on that node.

This document covers:

- Pod CIDR allocation.
- CNI bridge and loopback configuration.
- Linux network routing.
- Worker node networking.
- Pod networking verification.

## 2. Pod CIDR Allocation

Each worker node was assigned a dedicated Pod CIDR range.

| Worker Node | Private IP | Pod CIDR |
|---|---|---|
| node-0 | `172.16.0.6` | `10.200.0.0/24` |
| node-1 | `172.16.0.7` | `10.200.1.0/24` |

The Pod CIDR ranges provide separate IP address spaces for workloads running on each worker node.

The node-specific Pod CIDRs were configured as part of the worker node bootstrap process.

## 3. Container Network Interface (CNI)

The Container Network Interface (CNI) is a specification that allows container runtimes to configure networking for containers.

CNI plugins were installed on both worker nodes.

### CNI Directories

The following directories were used:

| Directory | Purpose |
|---|---|
| `/opt/cni/bin/` | CNI plugin binaries |
| `/etc/cni/net.d/` | CNI network configuration files |

### CNI Configuration Files

The following configuration files were deployed:

| File | Purpose |
|---|---|
| `10-bridge.conf` | Configures bridge-based container networking |
| `99-loopback.conf` | Configures loopback networking |

The bridge configuration allows containers to connect to a Linux network bridge on the worker node.

The loopback configuration provides the standard loopback interface inside containers.

## 4. Linux Network Routing

Linux routing is used to determine how network packets are forwarded between different network destinations.

In this implementation, routes were configured to support communication between the Pod CIDR ranges assigned to the worker nodes.

The worker node network information was maintained using the `machines.txt` configuration file.

Example entries:

```text
172.16.0.5 server.kubernetes.local server
172.16.0.6 node-0.kubernetes.local node-0 10.200.0.0/24
172.16.0.7 node-1.kubernetes.local node-1 10.200.1.0/24
```

The Pod CIDR information was used during the network configuration process.


### Inspecting Network Interfaces

The following command was used to inspect network interfaces:

```bash
ip -br addr
```

### Inspecting Routing Tables

Linux routing information can be inspected using:

```bash
ip route
```

These commands help identify configured network interfaces and routes on each worker node.

### Configuring Static Routes

To route Pod traffic across the cluster nodes, static routes were added on the control plane and worker nodes:

- **On `server`:**
  ```bash
  ip route add 10.200.0.0/24 via 172.16.0.6
  ip route add 10.200.1.0/24 via 172.16.0.7
  ```

- **On `node-0`:**
  ```bash
  ip route add 10.200.1.0/24 via 172.16.0.7
  ```

- **On `node-1`:**
  ```bash
  ip route add 10.200.0.0/24 via 172.16.0.6
  ```

> **Azure Networking Note:** Because Pod CIDRs (`10.200.0.0/24` and `10.200.1.0/24`) exist outside the Azure Virtual Network address space (`172.16.0.0/16`), **IP forwarding** must be enabled on the Azure Network Interfaces (NICs) of the worker nodes (or managed via an Azure Route Table) so Azure's SDN allows Pod-to-Pod traffic to flow between VMs.


## 5. Pod-to-Pod Communication

Pods are assigned IP addresses from the Pod CIDR range associated with their worker node.

Kubernetes networking allows Pods to communicate across worker nodes when the underlying network configuration supports the required packet forwarding and routing.

In this implementation, Pod networking was configured using CNI plugins and Linux networking settings.

The deployed Nginx workload was used as part of the cluster networking verification.

## 6. Kubernetes Service Networking

Kubernetes Services provide a stable network endpoint for accessing a group of Pods.

A NodePort Service was created to expose the Nginx workload through a port on a worker node.

The following Service was observed:

| Property | Value |
|---|---|
| Service Type | NodePort |
| Service Name | `nginx` |
| ClusterIP | `10.0.0.33` |
| Service Port | `80` |
| NodePort | `30448` |

The NodePort Service provided an additional way to verify access to the deployed Nginx workload.

## 7. Networking Verification

The following commands were used to inspect the cluster networking configuration.

### Inspect Worker Nodes

```bash
kubectl get nodes -o wide
```

### Inspect Pods and Their IP Addresses

```bash
kubectl get pods -A -o wide
```

### Inspect Services

```bash
kubectl get services
```

### Inspect Linux Network Interfaces

```bash
ip -br addr
```

### Inspect Linux Routes

```bash
ip route
```

The Nginx workload was successfully accessed through the NodePort Service, and an HTTP `200` response was received.

## 8. Summary

This implementation provided practical experience with Kubernetes Pod networking, CNI configuration, Pod CIDR allocation, Linux network interfaces and routing.

It also demonstrated how Kubernetes Services expose workloads through stable network endpoints.

The networking configuration formed an important part of the manually bootstrapped Kubernetes cluster.