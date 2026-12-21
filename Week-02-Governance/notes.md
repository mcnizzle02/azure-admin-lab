## Objectives

- Create Resource Groups
- Apply Azure Tags
- Implement Resource Group-level RBAC
- Understand Scope and Inheritance

## Resource Groups

- RG-Contoso-Development
- RG-Contoso-Production
- RG-Contoso-Networking

## Naming Convention For Lab

- Resource Groups: RG-(Subscription)-(Environment)
- Virtual Machines: VM-(Evironment)-(OS)(Instance)
- Storage: st(subscription)(environment)(instance)
- Network: VNET-(SUBSCRIPTION)-(Instance)

## Key Concepts Learned

### Resource Groups

The logical container for Azure resources such as VMs, storage accounts, databases and virtual networks that let you manage, secure, monitor, deploy and delete them as a group.

### Tags

Metadata key-value pairs applied to Azure resources to categorize, organize and manage them.

### Governance

Azure governance is the structured framework of policies, processes and tools that organizations use to manage, control and ensure compliance.

### Scope

The boundary that defines which resources a permission, policy, or role assignment applies to.

### Inheritance

The mechanism where permissions, policies or governance rules assigned as a higher scope automatically apply to lower scopes, such as subscriptions, resource groups, or resources, without needing to reassign them individually. 
