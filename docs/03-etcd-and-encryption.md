# etcd and Kubernetes Data Encryption

## 1. Overview

This document describes the etcd deployment and Kubernetes Secret encryption configuration used in this Kubernetes The Hard Way implementation.

etcd is a distributed key-value store used by Kubernetes to persist cluster state and configuration data.

The Kubernetes API Server communicates with etcd to store and retrieve cluster information, including Kubernetes resources.

This implementation covers:

- etcd installation and configuration.
- etcd service management using systemd.
- Secure communication between the API Server and etcd.
- Kubernetes Secret encryption at rest.
- Verification of encrypted Secret data stored in etcd.

## 2. etcd Deployment

etcd was deployed on the Control Plane machine (`server`).

The following etcd components were used:

| Component | Version |
|---|---|
| etcd | `v3.6.0-rc.3` |
| etcdctl | `v3.6.0-rc.3` |

The etcd binaries and configuration files were installed on the server.

### etcd Configuration

The etcd configuration defines the settings required to run the etcd service.

These include:

- Data directory.
- Client communication endpoint.
- Peer communication endpoint.
- Cluster membership information.
- TLS certificate and key paths.

TLS certificates were configured for secure communication involving etcd.


| Directory / File Path | Purpose |
|---|---|
| `/usr/local/bin/etcd` & `etcdctl` | etcd server and CLI binaries |
| `/etc/etcd/` | TLS certificates (`ca.crt`, `kube-api-server.crt`, `kube-api-server.key`) |
| `/var/lib/etcd/` | Persistent etcd database storage (`chmod 700`) |
| `/etc/systemd/system/etcd.service` | systemd unit file managing the etcd daemon |


### etcd Service Management

etcd was configured as a systemd service.

The service was enabled and started using systemd.

Verification command:

```bash
systemctl status etcd
```

The etcd service was verified as `active`.

## 3. Kubernetes Secret Encryption at Rest

Kubernetes Secrets contain sensitive information such as credentials, tokens and configuration data.

By default, Kubernetes stores Secret objects in etcd. Encryption at rest adds an additional security layer by encrypting Secret data before it is persisted.

For this implementation, Kubernetes encryption at rest was configured using an EncryptionConfiguration and the AES-CBC encryption provider.

### Encryption Configuration

The encryption configuration defines the encryption provider used for Kubernetes resources.

The configuration includes:

- The resource type to encrypt.
- The AES-CBC encryption provider.
- The encryption key.
- The key identifier.

The configured encryption provider was used by the Kubernetes API Server when storing Secret resources in etcd.

## 4. Creating a Kubernetes Secret

A test Secret was created to validate the encryption configuration.

Command:

```bash
kubectl create secret generic kubernetes-the-hard-way \
  --from-literal="mykey=mydata"
```

Expected command output:

```text
secret/kubernetes-the-hard-way created
```

This created a Kubernetes Secret named `kubernetes-the-hard-way`.

## 5. Verifying Encryption in etcd

To verify encryption at rest, the stored Secret data was inspected directly in etcd using `etcdctl` and `hexdump`.

The encrypted value contained the following prefix:

```text
k8s:enc:aescbc:v1:key1:
```

This prefix indicates that the stored value uses the Kubernetes AES-CBC encryption format with the configured key identifier `key1`.

The presence of this encrypted representation provided evidence that the Secret was encrypted before being stored in etcd.

etcdctl get \
  --endpoints=https://127.0.0.1:2379 \
  --cacert=/etc/etcd/ca.crt \
  --cert=/etc/etcd/kube-api-server.crt \
  --key=/etc/etcd/kube-api-server.key \
  /registry/secrets/default/kubernetes-the-hard-way | hexdump -C


**Important:** The encrypted data should not be confused with the original plaintext Secret value.

## 6. Security Considerations

The following security considerations apply to this configuration:

- Protect encryption keys and private keys from unauthorized access.
- Do not commit encryption configuration files containing actual secret keys to public repositories.
- Restrict access to etcd data and its certificates.
- Back up encryption keys securely.
- Protect the etcd data directory.

Losing the encryption key can make previously encrypted Secret data unreadable.

## 7. Summary

This implementation provided practical experience with etcd as the Kubernetes cluster data store and Kubernetes Secret encryption at rest.

The encryption configuration was validated by creating a Kubernetes Secret and inspecting its stored representation in etcd.

This demonstrated how Kubernetes can protect sensitive resource data stored in its backing database.