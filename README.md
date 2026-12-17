# Azure Administrator Hands-On Lab | Contoso Design Group

**Status:** In progress | **Completed:** Weeks 1–2 and Week 3 networking configuration | **Cloud:** Microsoft Azure

## Project Overview

This repository documents my hands-on journey from IT support and Microsoft Entra user administration into broader Azure cloud administration. I am building a simulated environment for **Contoso Design Group**, practicing the decisions, configuration, access controls, cost awareness, and documentation expected of an Azure administrator.

My approach is to learn **what** a service does, **why** an organization would use it, **how** to implement it, and **how** to verify and document the result.

> **Lab environment:** Fictional company, personal Pay-As-You-Go Azure subscription. No production customer workloads or real company data.

## Project Goals

- Build an organized Azure environment using resource groups, naming standards, and tags.
- Manage identities and assign resource access using Microsoft Entra security groups and Azure RBAC.
- Design private networking with subnets and Network Security Groups (NSGs).
- Progress to virtual machines, storage, monitoring, backup, and governance.
- Keep total spending **under $40**, preferably much lower, by avoiding unnecessary paid services and removing temporary resources.
- Capture screenshots, implementation notes, and lessons learned as a portfolio of practical work.

## Progress

| Week | Focus | Status |
| --- | --- | --- |
| 1 | Microsoft Entra identity, groups, subscription RBAC, cost budget | ✅ Completed |
| 2 | Resource groups, tagging, naming conventions, resource-group RBAC | ✅ Completed |
| 3 | Virtual network, subnets, NSG associations, traffic restrictions | ✅ Configuration documented; further access-security exercises planned |
| 4 | Linux virtual machine deployment and administration | Planned |
| 5 | Azure storage and access controls | Planned |
| 6 | Monitoring and alerting | Planned |
| 7 | Backup and recovery | Planned |
| 8 | Azure Policy, cost review, and final documentation | Planned |

## Architecture (Current Lab)

- **Subscription:** Contoso Design Group
  - **RG-Contoso-Networking**
    - **VNET-CONTOSO-01:** `10.0.0.0/16`
      - **SNET-Management:** `10.0.1.0/24` → `NSG-Management`
      - **SNET-Servers:** `10.0.2.0/24` → `NSG-Servers`
      - **SNET-Web:** `10.0.3.0/24` → `NSG-Web`
  - **RG-Contoso-Development**
  - **RG-Contoso-Production**

**Implemented network rule:** `Deny-Web-to-Management`, an outbound rule on `NSG-Web` that denies traffic from `10.0.3.0/24` to `10.0.1.0/24` at priority 100.

> Subnets organize address space; they do **not** automatically block communication between each other. NSG rules are used to enforce traffic restrictions. This lab does not currently require public IP addresses or virtual machines.

## Identity and Access Design

Lab accounts were created for IT, HR, and Finance, with corresponding Entra security groups. Roles are assigned to groups rather than individually:

| Security group | Azure role | Scope |
| --- | --- | --- |
| `LAB-IT-Team` | Contributor | Contoso Design Group subscription |
| `LAB-HR-Team` | Reader | Contoso Design Group subscription |
| `LAB-Finance-Team` | Reader | Contoso Design Group subscription |
| `LAB-Azure-VM-Admins` | Virtual Machine Contributor | `RG-Contoso-Development` |

This illustrates **least privilege**, **role assignment scope**, and **downward inheritance**. A role assigned to Development does not automatically apply to the separate Production resource group.

## Cost and Safety

- **Overall lab spending cap:** $40.
- **Configured Azure budget:** $20, used for notifications and spending visibility.
- **Important:** A budget alert is **not** a hard spending limit.
- Paid resources will be deployed only when needed, monitored, and cleaned up after exercises.
- **Never commit** passwords, tokens, private keys, credentials, real account identifiers, or unredacted personal information.

## Lab Documentation

| Section | Contents |
| --- | --- |
| [Week 1: Identity](Week-01-Identity/notes.md) | Lab users, security groups, budget, and subscription-level RBAC |
| [Week 2: Governance](Week-02-Governance/notes.md) | Resource groups, tags, naming and scoped access |
| [Week 3: Networking](Week-03-Networking/notes.md) | VNet, subnets, NSGs, outbound deny rule |

Each week's directory includes a `screenshots/` folder with sanitized portal evidence. Additional diagrams and cost records will be added as the project progresses.

## Key Lessons So Far

1. **Identity first:** Authentication establishes identity; authorization determines permitted actions.
2. **Use groups for access:** Assigning RBAC to groups reduces individual permission maintenance.
3. **Scope matters:** Resource-group assignments do not grant rights to sibling resource groups.
4. **Subnets are not firewalls:** NSG rules are necessary to restrict unwanted traffic between subnets.
5. **Documentation matters:** Screenshots, rationale, and verification notes make the work understandable and repeatable.
6. **Cost awareness is an administrative skill:** Check anticipated charges before creating services.

## Technology and Tools

- Microsoft Azure Portal
- Microsoft Entra ID
- Azure Resource Manager and resource groups
- Azure RBAC
- Azure Virtual Network and Network Security Groups
- Azure Cost Management and budgets
- GitHub and Markdown

## Next Steps

- Finish Week 3 exercises for secure administrative access, SSH/RDP planning, and NSG verification.
- Deploy a temporary, cost-controlled Linux VM for Week 4.
- Document configuration decisions, tests, screenshots, and cleanup after each exercise.

## References

- [Microsoft Learn: Azure Virtual Network](https://learn.microsoft.com/en-us/azure/virtual-network/virtual-networks-overview)
- [Microsoft Learn: Network Security Groups](https://learn.microsoft.com/en-us/azure/virtual-network/network-security-groups-overview)
- [GitHub Docs: About READMEs](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/about-readmes)

---

*This is an independent educational lab and portfolio project. Contoso Design Group is a fictional scenario.*
