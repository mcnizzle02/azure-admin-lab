# Week 1 - Identity Foundation

## Business Scenario

Contoso Design Group required a foundational identity structure before Azure resources could be deployed.

To support least-privilege administration, users were organized into department-based security groups rather than assigning permissions directly to individual users.

This approach simplifies management, improves scalability, and aligns with Azure RBAC best practices.


## Objectives

- Create test users
- Create security groups
- Learn Microsoft Entra administration
- Configure Azure RBAC

## Users Created

- LAB-itadmin01
- LAB-hruser01
- LAB-financeuser01

## Groups Created

- LAB-IT-Team
- LAB-HR-Team
- LAB-Finance-Team
- LAB-Azure-VM-Admins

## RBAC Configuration

LAB-IT-Team
- Contributor

LAB-HR-Team
- Reader

LAB-Finance-Team
- Reader

Scope:
- Subscription Level

## Why Groups Were Used

Permissions were assigned to groups rather than directly to users. this allow permissions to be managed centrally through group membership and supports organizational growth without requiring individual access assignments. 

## Key Concepts Learned

### Authentication

Verifies the identity of a user.

### Authorization

Determines what a user is allowed to do.

### Role-Based Access Control (RBAC)

Provides permissions to users and groups through role assignments.

### Least Privilege

Users should only receive the minimum permissions required to perform their jobs.

## Lessons Learned

Using groups instead of assigning permissions directly to users makes administration easier and more scalable. Azure RBAC permissions inherit through scope levels, making it possible to manage access efficiently.
