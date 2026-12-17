# Week 3 - Azure Networking

## Project
Contoso Design Group Azure Administrator Lab

## Objective
Design and implement a virtual network to support
Contoso's cloud infrastructure.

## Azure Resources

Subscription: Contoso Design Group

Resource Group: RG-Contoso-Networking

Virtual Network: VNET-CONTOSO-01

Region: East US

Address Space: 10.0.0.0/16

## Subnet Configuration

Created three subnets within VNET-CONTOSO-01.

| Subnet | CIDR | Purpose |
|---|---|---|
| SNET-Management | 10.0.1.0/24 | Administrative systems |
| SNET-Servers | 10.0.2.0/24 | Internal servers |
| SNET-Web | 10.0.3.0/24 | Web applications |

### Why Subnetting Matters

Subnetting allows administrators to organize IP address space into smaller logical networks.

It also provides boundaries where different network security and routi8ng policies can be 
applied.

### Network Security Groups

I created three seperate network security groups 
- NSG-Management
- NSG-Servers
- NSG-Web

Each of these NSG's are associated with a separate subnet in order to enforce distince policies for each subnet, ensuring compliance without affecting other parts of the network. 

## Business Justification

Contoso Design Group requires a private network
for its Azure infrastructure.

Subnets will be used to organize resources by
function and support future network security
policies.

## Skills Practiced

- Azure Virtual Network creation
- IP address planning
- CIDR notation
- Subnet configuration
- Azure resource organization
