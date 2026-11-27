# Project 03 | Azure Network Security & Troubleshooting

**Completed:** November 27, 2026  
**Environment:** Live Microsoft Azure lab | East US  
**Scope:** Secure administrative and HTTP connectivity to a Linux virtual machine.

## Objective

Deploy a Linux web server in an Azure virtual network, control inbound access with network security groups (NSGs), troubleshoot connectivity and SSH authentication failures, and validate the solution from a Windows workstation.

## Architecture

```mermaid
flowchart TD
    A[Windows workstation] -->|SSH TCP 22 / HTTP TCP 80| B[Azure public IP]
    subgraph V[VNET-AZ104-LAB]
        subgraph S[Subnet-web]
            C[Subnet NSG: NSG-web] --> D[NIC NSG: vm-web01-nsg]
            D --> E[vm-web01 / Ubuntu 24.04 / Nginx]
        end
    end
    B --> C
```

Conceptual inbound traffic path; both applicable NSGs must permit traffic.

| Resource | Configuration |
|---|---|
| Resource group | `RG-AZ104-Networking` |
| Virtual network | `VNET-AZ104-LAB` |
| Web subnet | `Subnet-web` |
| Subnet NSG | `NSG-web` |
| VM/NIC NSG | `vm-web01-nsg` |
| Virtual machine | `vm-web01` |
| Operating system | Ubuntu 24.04 LTS |
| OS disk | Standard HDD |
| Web service | Nginx |
| Administrative access | SSH key authentication |

## Network security configuration

- SSH (TCP 22): inbound access restricted to the workstation's public IP using **My IP** in Azure. SSH access was enabled through both applicable NSGs.
- HTTP (TCP 80): the subnet NSG already contained an HTTP Allow rule. A workstation-scoped HTTP Allow rule was added to the NIC NSG.
- HTTPS was not configured in this lab.

## Deployment and validation commands

Connect from Windows PowerShell (replace placeholders with your own values):

```powershell
ssh -i "<private-key-path>" azureuser@<vm-public-ip>
```

Install and start Nginx within the Ubuntu SSH session:

```bash
sudo apt update
sudo apt install nginx -y
sudo systemctl enable --now nginx
curl -I http://localhost
```

From a separate Windows PowerShell session, test external HTTP connectivity:

```powershell
Test-NetConnection <vm-public-ip> -Port 80
```

Then navigate to `http://<vm-public-ip>` in a web browser.

## Troubleshooting and resolution

| Incident | Diagnosis | Resolution and validation |
|---|---|---|
| SSH connection timed out | TCP 22 was unreachable. Both subnet and NIC NSGs needed to permit SSH; the source IP initially entered was the VM's address rather than the workstation's. | Used the workstation's public IP as the source and configured SSH access through both NSGs. SSH progressed to authentication. |
| SSH private key rejected | Windows OpenSSH reported an unprotected private key file due to overly broad file permissions. | Restricted the private key's Windows ACL using `icacls`, removed an extraneous access entry, and authenticated successfully. |
| HTTP website initially unreachable | Nginx returned HTTP 200 locally, but the NIC NSG lacked an HTTP Allow rule. | Added TCP 80 access in the NIC NSG. Windows TCP connectivity test returned True; the Nginx welcome page subsequently loaded in Chrome. |

## Validation results

| Test | Observed result |
|---|---|
| SSH login to Ubuntu | Successful |
| Local Nginx HTTP request | `HTTP/1.1 200 OK` |
| External TCP 80 test | `TcpTestSucceeded : True` |
| External browser HTTP request | Nginx welcome page displayed |

## Evidence to retain

- Azure VM overview and both NSGs' inbound security rules.
- Successful SSH session and local HTTP 200 response.
- Windows PowerShell TCP 80 test showing True.
- Chrome displaying the Nginx welcome page.

Redact public IP addresses, subscription IDs, personal account identifiers, and private key paths before publishing screenshots. Never upload the private key.

## Cost management and cleanup

The displayed VM compute estimate was $0.0622/hour; storage and public IP charges may be separate. After capturing evidence, stop the VM in Azure Portal and verify **Stopped (deallocated)**. Remove unneeded resources if the lab is no longer required. Deallocation and resource deletion have not yet been confirmed.

## Skills demonstrated

Azure virtual networks and subnets, subnet- and NIC-level NSGs, source IP restrictions, Linux administration, SSH key authentication, Windows file permissions, Nginx deployment, layered connectivity troubleshooting, PowerShell network diagnostics, and validation of an externally accessible service.
