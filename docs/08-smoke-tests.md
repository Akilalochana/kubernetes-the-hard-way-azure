# 08 - Kubernetes Cluster Smoke Tests

## 1. Overview

After setting up the Kubernetes control plane and worker nodes, a series of smoke tests were performed to verify that the cluster was functioning correctly.

These tests checked:

- Worker node registration and readiness
- Pod creation and execution
- Kubernetes Service configuration
- HTTP connectivity through port forwarding
- HTTP connectivity through NodePort
- Container logs and command execution
- Secret encryption at rest in etcd

## 2. Verify Worker Nodes

The following command was used to check whether both worker nodes successfully joined the cluster.

```bash
kubectl get nodes
```

**Verified result:**

- `node-0` - Ready
- `node-1` - Ready

Both worker nodes registered successfully with the Kubernetes control plane and reported Kubernetes version `v1.32.3`.

## 3. Verify Kubernetes Pods

The following command was used to inspect Pods across all namespaces.

```bash
kubectl get pods -A -o wide
```

**Verified result:**

A single Nginx Pod was running successfully on `node-1`.

| Property | Observed value |
|---|---|
| Pod name | `nginx-54c98b4f84-mh5n5` |
| Namespace | `default` |
| Ready | `1/1` |
| Status | `Running` |
| Pod IP | `10.200.1.3` |
| Worker node | `node-1` |

The Pod had one restart recorded in the observed output.

## 4. Verify Kubernetes Services

The following command was used to inspect the Services.

```bash
kubectl get services
```

**Verified services:**

| Service | Type | Cluster IP | Port |
|---|---|---|---|
| kubernetes | ClusterIP | `10.0.0.1` | `443/TCP` |
| nginx | NodePort | `10.0.0.33` | `80:30448/TCP` |

The Nginx Service exposed port `80` through NodePort `30448`.

## 5. Test Pod Connectivity Using Port Forwarding

Port forwarding was used to access the Nginx Pod through the local machine.

```bash
kubectl port-forward pod/nginx-54c98b4f84-mh5n5 8080:80
```

In another terminal, the following command was executed:

```bash
curl -I http://127.0.0.1:8080
```

**Verified result:**

```text
HTTP/1.1 200 OK
```

This confirmed that the Nginx application responded successfully through Kubernetes port forwarding.

## 6. Test NodePort Connectivity

The Nginx application was also accessed through the NodePort Service using the private IP address of `node-1`.

```bash
curl -I http://172.16.0.7:30448
```

**Verified result:**

```text
HTTP/1.1 200 OK
```

This confirmed that the Nginx Service was reachable through the NodePort configured on the worker node.

## 7. Verify Container Logs

The Nginx container logs were inspected using:

```bash
kubectl logs nginx-54c98b4f84-mh5n5
```

The logs showed the HTTP HEAD request generated during the connectivity test.

This helped confirm that the application received and processed the request.

## 8. Verify Commands Inside the Container

The following command was used to execute a command inside the running Nginx container.

```bash
kubectl exec nginx-54c98b4f84-mh5n5 -- nginx -v
```

**Verified result:**

```text
nginx version: nginx/1.31.10
```

This confirmed that commands could be executed inside the running container through the Kubernetes API.

## 9. Verify Secret Encryption at Rest

A Kubernetes Secret was created using:

```bash
kubectl create secret generic kubernetes-the-hard-way \
  --from-literal="mykey=mydata"
```

The Secret was then inspected in etcd using `etcdctl` and `hexdump`.

The stored data contained the encryption prefix:

```text
k8s:enc:aescbc:v1:key1:
```

This verified that the Secret data was stored in encrypted form in etcd using the configured AES-CBC encryption provider.

**Security note:** Actual encryption keys and sensitive credentials must never be committed to this GitHub repository.

## 10. Smoke Test Summary

| Test | Result |
|---|---|
| Worker node registration | Passed |
| Worker node readiness | Passed |
| Nginx Pod creation | Passed |
| Nginx Pod running status | Passed |
| Kubernetes Service inspection | Passed |
| Port-forward HTTP request | Passed |
| NodePort HTTP request | Passed |
| Container log inspection | Passed |
| Command execution inside container | Passed |
| Secret encryption at rest | Passed |

## 11. Conclusion

The smoke tests confirmed that the manually configured Kubernetes cluster was operational.

Both worker nodes successfully joined the cluster, an Nginx Pod ran on a worker node, and the application was accessible through both port forwarding and NodePort.

The tests also verified container log access, command execution inside a container, and encryption of Kubernetes Secret data at rest in etcd.

These results demonstrate the successful completion of the core Kubernetes The Hard Way lab setup and its basic validation.

---

**Note:** These results represent the tests performed during this lab implementation. They do not represent a comprehensive production-readiness, security, scalability, or high-availability assessment.