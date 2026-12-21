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

## Business Justification

Contoso Design Group requires a private network
for its Azure infrastructure.

Subnets will be used to organize resources by
function and support future network security
policies.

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

## Custom NSG Security Rule

Rule Name: Deny-Web-to-Management

NSG: NSG-Web

Direction: Outbound

Source: 10.0.3.0/24

Destination: 10.0.1.0/24

Protocol: Any

Action: Deny

Priority: 100

### Business Justification

Prevent web infrastruction from initiating network connections to management systems.

This helps reduce potential lateral movement if a web-facing system becomes compromised.

## Exercise 5: Inbound and Outbound Traffic

- Inbound traffic enters a resource or subnet.
- Outbound traffic leaves a resource or subnet.
- Azure NSGs evaluate inbound and outbound rules separately.
- NSGs are stateful, so allowed connections can receive return traffic.
- Default VNet rules permit internal traffic unless custom rules restrict it.
- SSH uses TCP port 22; RDP uses TCP port 3389.
- Administrative access should not be broadly exposed to the internet.

### Verification
Reviewed default inbound and outbound rules on NSG-Servers.

### Evidence
- 09-nsg-servers-inbound-defaults.png
- 10-nsg-servers-outbound-defaults.png

## Exercise 6 - Secure Administrative Access

### Objective
Review SSH and RDP exposure and design restricted administrative access for future Azure virtual machines.

### Protocols
- SSH: TCP 22, commonly used for Linux administration.
- RDP: TCP 3389, commonly used for Windows administration.

### Security Review
Reviewed NSG-Servers inbound rules and checked for broad SSH/RDP allow rules.

### Proposed Design
Allow SSH only from an approved administrative source. Add restrictions to prevent unauthorized subnet access. Avoid publicly exposing administrative ports.

### Cost Consideration
Evaluate supported free access methods before deploying a VM or paid connectivity services.

### Lesson Learned
Network segmentation requires explicit security policy. An allow rule alone does not restrict all other traffic allowed by existing NSG rules.

## SSH Source IP Restrictions

Objective:
Restrict remote administration to trusted sources.

Security Design:
- Avoid allowing SSH from the entire internet.
- Use a specific trusted public IP address
  when direct SSH access is required.
- Use /32 CIDR notation for a single IPv4 address.
- Restrict destination ports and addresses.
- Evaluate private administrative access options.

Key Lesson:
An NSG should permit only the traffic
required for a legitimate business purpose.

## Week 3 - Final Networking Review

### Infrastructure
- Configured VNET-CONTOSO-01 using 10.0.0.0/16.
- Created Management, Servers, and Web subnets.
- Associated dedicated NSGs with each subnet.

### Security
- Configured Deny-Web-to-Management outbound rule at priority 100.
- Reviewed default inbound and outbound NSG rules.
- Studied SSH, RDP, source-IP restrictions, and stateful traffic.

### Lessons Learned
- Subnets alone do not block cross-subnet communication.
- Lower NSG priority numbers are evaluated first.
- Administrative access should be limited to trusted sources.
- Network rules must be validated, documented, and reviewed.

### Next Steps
- Validate traffic with a deployed test VM.
- Finalize budget-safe remote administration method.
- Extend network segmentation where required.
