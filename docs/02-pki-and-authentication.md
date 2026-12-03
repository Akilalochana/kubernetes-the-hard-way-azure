# PKI and Kubernetes Authentication

## 1. Overview

This document describes the Public Key Infrastructure (PKI) and authentication configuration used in the Kubernetes The Hard Way implementation.

Kubernetes uses certificates and private keys to establish trusted communication between its components.

During this implementation, I worked with:

- Certificate Authority (CA)
- Private keys and Certificate Signing Requests (CSRs)
- TLS certificates
- Kubernetes kubeconfig files
- Kubelet authentication and authorization
- Role-Based Access Control (RBAC)

## 2. Public Key Infrastructure (PKI)

PKI provides the foundation for secure communication between Kubernetes components.

A Certificate Authority (CA) is used to sign certificates and establish trust between participating components.

The main files involved in certificate management are:

| File Extension | Purpose |
|---|---|
| `.key` | Contains a private key |
| `.csr` | Certificate Signing Request |
| `.crt` | Signed certificate |

### Certificate Authority

A Certificate Authority was created to act as the trusted certificate issuer for the Kubernetes cluster.

The CA certificate is distributed to components that need to verify certificates signed by this CA.

The CA private key is used for signing certificates and must be protected.

## 3. TLS Certificates

TLS certificates are used to establish authenticated and encrypted communication between Kubernetes components.

During the cluster bootstrap process, certificates and private keys were generated for the required Kubernetes identities.

The certificate-generation workflow involved:

1. Generating private keys.
2. Creating Certificate Signing Requests (CSRs).
3. Signing CSRs using the Certificate Authority.
4. Distributing the required certificates and keys to the relevant machines.

These certificates support secure communication within the Kubernetes control plane and between the control plane and worker nodes.

## 4. Kubernetes Kubeconfig Files

Kubeconfig files provide the connection and authentication information required by Kubernetes clients and components.

They define information such as:

- Kubernetes API Server endpoint.
- Cluster Certificate Authority data.
- Client certificate and authentication information.
- Cluster and user contexts.

Kubeconfig files were generated for the required Kubernetes components and worker nodes.

Examples used in this implementation include:

| Kubeconfig File | Purpose |
|---|---|
| `admin.kubeconfig` | Cluster administration |
| `node-0.kubeconfig` | Kubelet authentication for node-0 |
| `node-1.kubeconfig` | Kubelet authentication for node-1 |
| `kube-proxy.kubeconfig` | Kube-proxy authentication |

The kubeconfig files allow Kubernetes components and administrators to communicate with the API Server using their configured identities.

## 5. Kubelet Authentication and Authorization

Kubelets communicate with the Kubernetes API Server to retrieve Pod specifications and report node status.

Each worker node uses its own kubeconfig configuration to authenticate with the API Server.

### API Server to Kubelet Communication

The Kubernetes API Server also needs permission to communicate with the Kubelet API on worker nodes.

A dedicated configuration file was created:

`/root/kube-apiserver-to-kubelet.yaml`

This configuration defines the RBAC permissions required for API Server communication with Kubelets.

The RBAC configuration was applied to the cluster.

## 6. Verifying API Server Connectivity

The API Server endpoint was verified from the Jumpbox using the CA certificate.

Example command:

```bash
curl --cacert ca.crt \
  https://server.kubernetes.local:6443/version
```

The request successfully returned Kubernetes version information.

The API Server endpoint used in this implementation was:

`https://server.kubernetes.local:6443`

## 7. Security Considerations

The following security practices were considered during the implementation:

- Private keys must be protected and should not be committed to Git repositories.
- CA certificates are used to establish trust.
- Component identities are configured through certificates and kubeconfig files.
- RBAC controls the permissions granted to Kubernetes identities.
- Authentication and authorization are separate security mechanisms.

**Important:** Never upload private keys, administrator credentials, or sensitive kubeconfig files to a public GitHub repository.

## 8. Summary

This implementation provided practical experience with Kubernetes PKI, TLS certificates, kubeconfig files, authentication and RBAC authorization.

These configurations establish the identity and trust mechanisms required for communication between Kubernetes components.
