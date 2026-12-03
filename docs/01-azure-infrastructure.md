# Azure Infrastructure Setup

## 1. Overview

This document describes the Azure infrastructure provisioned for the Kubernetes The Hard Way implementation.

The environment consists of four Debian GNU/Linux 12 (it is used for 'Kubernetes the Hard Way' primarily because it provides a minimal, predictable Linux foundation that is free from any preconceived opinions) virtual machines hosted on Microsoft Azure. These virtual machines provide the foundation for manually bootstrapping and managing a Kubernetes cluster.

The infrastructure was configured without using managed Kubernetes services such as Azure Kubernetes Service (AKS).

## 2. Infrastructure Architecture

The environment contains four virtual machines with separate responsibilities.

| Virtual Machine | Role | Private IP Address |
|---|---|---|
| `jumpbox` | Administration / Jump Host | `172.16.0.4` |
| `server` | Kubernetes Control Plane and etcd | `172.16.0.5` |
| `node-0` | Kubernetes Worker Node | `172.16.0.6` |
| `node-1` | Kubernetes Worker Node | `172.16.0.7` |

### Virtual Machine Configuration

| Property | Configuration |
|---|---|
| Cloud Provider | Microsoft Azure |
| Operating System | Debian GNU/Linux 12 (Bookworm) |
| CPU | 1 vCPU per VM |
| Memory | Approximately 1.9 GiB per VM |
| Disk | 30 GB per VM |
| Kubernetes Version | v1.32.3 |
| Azure rrgio | East US |
| Azure VM Size | Standard_F1als_v7 |

## 3. Virtual Network and Private Networking

All four virtual machines are deployed within the same Azure Virtual Network, allowing them to communicate using their private IP addresses.

### Azure Network Configuration

| Property | Configuration |
|---|---|
| Resource Group | `rg-kubernetes-lab` |
| Azure Region | East US |
| Virtual Network | `vnet-eastus-1` |
| VNet Address Space | `172.16.0.0/16` |
| Subnet | `snet-eastus-1` |
| Subnet Address Range | `172.16.0.0/24` |

### Private IP Assignments

| Machine | Private IP |
|---|---|
| Jumpbox | `172.16.0.4` |
| Control Plane | `172.16.0.5` |
| Worker Node 0 | `172.16.0.6` |
| Worker Node 1 | `172.16.0.7` |

### Kubernetes Pod CIDRs

Separate Pod CIDR ranges were assigned to the worker nodes:

| Worker Node | Pod CIDR |
|---|---|
| node-0 | `10.200.0.0/24` |
| node-1 | `10.200.1.0/24` |

The Azure VNet and subnet provide the private network for communication between virtual machines, while the Pod CIDRs identify the IP address ranges allocated to Pods on each worker node.

## 4. SSH Access and Network Security Groups

SSH was used to access and administer the Azure virtual machines.

The Jumpbox acts as the main administration machine from which the other virtual machines can be accessed.

An Azure Network Security Group (NSG) was configured to control inbound SSH access.

### SSH Inbound Rule

The SSH inbound rule was configured with the following settings:

| Setting | Configuration |
|---|---|
| Source | IP Addresses |
| Source Address | Administrator's current public IPv4 address `/32` |
| Source Port | `*` |
| Destination | Any |
| Destination Port | `22` |
| Protocol | TCP |
| Action | Allow |

The SSH source address was restricted to the administrator's current public IP address instead of allowing access from all internet addresses.

Because the public IP address provided by the internet service provider may change, the NSG rule may need to be updated when the public IP changes.

### SSH Connection

The Jumpbox can be accessed from a local machine using an SSH private key.

Example:

```bash
ssh -i <private-key-file> azureuser@<jumpbox-public-ip>
```

After connecting to the Jumpbox, the other virtual machines can be accessed through their private IP addresses or configured hostnames.

## 5. Hostname Configuration

The following hostnames were used throughout the implementation:

| Hostname | Machine |
|---|---|
| `jumpbox` | Administration machine |
| `server.kubernetes.local` | Control Plane |
| `node-0.kubernetes.local` | Worker Node 0 |
| `node-1.kubernetes.local` | Worker Node 1 |

The hostname mappings were configured to support communication between the machines during cluster setup.

## 6. Infrastructure Verification

The infrastructure was verified by checking the hostname, operating system, network interfaces, CPU, memory and disk information on the virtual machines.

Example Linux commands:

```bash
hostname
cat /etc/os-release
ip -br addr
nproc
free -h
df -h
```

SSH connectivity was also tested to confirm that the Jumpbox could be accessed successfully and used for administration.

## 7. Summary

The Azure infrastructure provided four Linux virtual machines for the manual Kubernetes cluster implementation.

The environment established the foundation for subsequent configuration tasks, including certificate generation, etcd deployment, control plane setup, worker node configuration and Kubernetes networking.

This infrastructure was created for learning and experimentation purposes and is not intended for production deployment.
