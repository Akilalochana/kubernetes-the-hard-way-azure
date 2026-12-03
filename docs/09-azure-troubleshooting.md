# 09 - Azure Infrastructure Troubleshooting

## 1. Overview

During the Kubernetes The Hard Way implementation on Microsoft Azure, a few infrastructure-related issues were encountered.

This document describes the problems, their causes, and the solutions applied during the lab setup.

## 2. SSH Connection Timeout to Jumpbox

### Problem

An SSH connection attempt from the local Windows machine to the Azure Jumpbox failed with a connection timeout.

Example command:

```powershell
ssh -i "$env:USERPROFILE\Downloads\jumpbox_key.pem" azureuser@JUMPBOX_PUBLIC_IP
```

Observed error:

```text
ssh: connect to host JUMPBOX_PUBLIC_IP port 22: Connection timed out
```

### Cause

The Azure Network Security Group (NSG) did not have an appropriate inbound SSH rule allowing connections from the current public IP address of the local machine.

SSH traffic uses TCP port `22`.

### Solution

The inbound security rule of the Jumpbox NSG was updated through the Azure Portal.

The following rule configuration was applied:

| Setting | Configuration |
|---|---|
| Source | IP Addresses |
| Source IP address | Current public IP with `/32` |
| Source port ranges | `*` |
| Destination | Any |
| Service | SSH |
| Destination port | `22` |
| Protocol | TCP |
| Action | Allow |
| Priority | `300` (if available) |
| Rule name | `Allow-SSH-My-IP` |

The `/32` CIDR notation restricts the rule to a single IPv4 address.

### Verification

The current public IP address was checked from Windows PowerShell:

```powershell
Invoke-RestMethod https://api4.ipify.org
```

After updating the NSG rule, SSH access to the Jumpbox was successfully restored.

```powershell
ssh -i "$env:USERPROFILE\Downloads\jumpbox_key.pem" azureuser@JUMPBOX_PUBLIC_IP
```

**Result:** Successfully connected to the Azure Jumpbox.

## 3. Dynamic Public IP Address Consideration

### Problem

The local internet connection may use a dynamic public IP address.

If the public IP changes, the previously configured NSG inbound rule may no longer allow SSH access.

### Solution

Check the current public IP address before connecting:

```powershell
Invoke-RestMethod https://api4.ipify.org
```

If the IP address has changed:

1. Open the Azure Portal.
2. Navigate to the Jumpbox Network Security Group.
3. Open Inbound security rules.
4. Update the source IP address of `Allow-SSH-My-IP`.
5. Save the rule and retry the SSH connection.

**Security consideration:** Avoid allowing SSH access from `0.0.0.0/0` unless there is a specific, temporary, justified requirement. Restrict SSH access to trusted source IP addresses whenever possible.

## 4. SSH Authentication Attempt from Jumpbox to Itself

### Problem

While already logged into the Jumpbox, an SSH connection was attempted to the same machine:

```bash
ssh root@jumpbox
```

The command returned:

```text
Permission denied (publickey).
```

### Cause

The SSH client attempted to authenticate as `root` using public-key authentication.

However, the required SSH key or corresponding authentication configuration was not available for that login attempt.

This was not a Kubernetes cluster failure.

### Solution

Since the terminal was already connected to the Jumpbox, another SSH connection was unnecessary.

The existing Jumpbox session was used to continue the lab commands.

## 5. Troubleshooting Checklist

Before investigating Kubernetes components, check the underlying infrastructure.

- [ ] Confirm that the Jumpbox VM is running.
- [ ] Verify the Jumpbox public IP address.
- [ ] Check the current local public IP address.
- [ ] Confirm that the NSG allows inbound TCP port `22` from the correct source IP.
- [ ] Verify that the correct SSH private key is being used.
- [ ] Confirm that the SSH username is correct.
- [ ] Test SSH connectivity again.

## 6. Conclusion

The main connectivity issue encountered during the lab was caused by the Azure NSG inbound SSH configuration.

Updating the source IP address to the current public IP restored access to the Jumpbox.

These troubleshooting steps helped establish a reliable administrative connection to the Azure environment before continuing with Kubernetes cluster configuration.

---

**Security note:** Never commit SSH private keys, passwords, access tokens, or other sensitive credentials to a public GitHub repository.