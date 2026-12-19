# Week 4: Azure Virtual Machines

## Project Overview
Deployed an Ubuntu Linux virtual machine for the fictional Contoso Design Group development environment. The goal is to gain practical experience with Azure VM provisioning, security, administration, troubleshooting, and cost management.

## VM Configuration
| Setting | Configuration |
|---|---|
| Subscription | Contoso Design Group |
| Resource group | RG-Contoso-Development |
| VM name | VM-DEV-LINUX01 |
| Region | East US |
| Operating system | Ubuntu Server 24.04 LTS (planned image; verify deployed version) |
| VM size | Standard_B2als_v2 |
| vCPUs | 2 |
| RAM | 4 GiB |
| OS disk | 32 GiB Standard SSD LRS (E4) |
| Virtual network | VNET-CONTOSO-01 |
| Subnet | SNET-Servers (10.0.2.0/24) |
| Subnet NSG | NSG-Servers |
| Public IP | None |
| Authentication | SSH public key |

## Security Decisions
- Used SSH key authentication instead of password authentication.
- Did not configure a public IP or open public inbound SSH ports.
- Reused the Server subnet and its associated NSG.
- Stored the SSH private key securely and excluded it from GitHub.
- Interactive SSH connectivity has not yet been configured or tested.

## Deployment and Quota Troubleshooting
Initial validation failed with QuotaExceeded because the Standard Basv2 VM-family quota in East US was 0 vCPUs.
- Required: 2 vCPUs.
- Submitted an Azure support request for a quota increase.
- Support request was closed; deployment was subsequently completed successfully.
- Confirmed VM-DEV-LINUX01 was Running.

## Estimated Cost and Cost Controls
- VM compute estimate: $27.45/month.
- OS disk estimate: $2.40/month.
- Combined portal estimate: $29.85/month, assuming the estimate's monthly usage basis.
- Preferred lab budget: under $40 total.
- Maximum lab budget: $60 total.
- Deallocate the VM after each lab session to stop compute charges.
- Managed disk charges may continue while the VM is deallocated.
- Verify actual spending in Azure Cost Management.

## Administration: Azure Run Command
Status: Pending verification.
Planned commands:
```bash
whoami
hostname
uname -a
cat /etc/os-release
free -h
df -h
```
Run Command can execute scripts through the VM agent without opening an inbound SSH port. Record command results and any errors after testing.

## Linux User and Group Inspection

uid=1000(azureadmin) gid=1000(azureadmin) groups=1000(azureadmin),4(adm),24(cdrom),27(sudo),30(dip),105(lxd)
azureadmin:x:1000:1000:Ubuntu:/home/azureadmin:/bin/bash
azureadmin : azureadmin adm cdrom sudo dip lxd

## Linux User Administration

Created a standard Linux user named labuser01

Commands practiced:
- useradd
- id 
- groups
- ls -ld

Security objective:
Demonstrate least-privilege access by creating a user without administrative permissions. 

## Understanding The Commands 
- whoami: Shows which user is executing the commands.
- hostname: Displays the server hostname
- uname -a: Shows kernel and system information
- cat /etc/os-release: Identifies the Ubuntu release
- free -h: Shows memory usage
- df -h: Shows filesystem disk usage
- id: displays the user's UID, GID, and group memberships
- getent passwd: Retrieves the user's account information
- groups: Lists the groups the user belongs to.
- chown: Changes ownership
- chmod: Changes permissions
- ls -l: Displays permissions and ownership


## Outbound Connectivity Troubleshooting

Problem:
Ubuntu package updates failed because the VM
could not reach the package repository.

Findings:
- NSG outbound rules permitted internet traffic.
- SNET-Servers was configured as a private subnet.
- No explicit outbound internet method was configured.

Lab remediation:
Disabled private subnet mode to test Azure
default outbound access.

Verification:
Retested HTTP connectivity and apt-get update.

Production consideration:
Use an explicit, controlled outbound connectivity
method rather than relying on default outbound access.



## Lessons Learned
- VM-family vCPU quotas are subscription- and region-specific.
- VM deployment validation can fail even when configuration settings are valid.
- Public IP exposure and remote administration access must be designed deliberately.
- Compute and storage are billed separately.
- Deployment success must be verified before claiming the VM is ready.


