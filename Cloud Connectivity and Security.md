### Cloud Connectivity

| Option | How it works | Trade-off |
| --- | --- | --- |
| [[#^b1d62d\|VPN]] | Secure connection between an on-prem network, remote offices, client devices, and the provider's global network, usually IPsec | |
| [[#^b03d06\|Private direct connection]] | Extends an existing on-prem data center into the provider's network, connecting directly to the VPC. Used by large enterprises | Faster, better performance, but more expensive |

### Virtual Private Cloud

A [[#^8f7d78|VPC]] is an isolated virtual network environment inside the cloud, and part of [[#^83a39c|IaC]]. Its parts:
* [[#^a400d2|Subnet]]: a range within the VPC that can be allocated to instances
* [[#^3fcc83|Route table]]: rules that determine where traffic is routed
* [[#^ca82a7|Internet gateway]]: allows communication between the VPC and the internet
* [[#^f9a06e|NAT gateway]]: allows instances in a private subnet to access the internet

### Securing a VPC

| Control | Works at | Notes |
| --- | --- | --- |
| [[#^2a9504\|Network ACL]] | Subnet level | Similar to a firewall. Inbound rules control what's allowed into subnets, outbound rules govern what's allowed to leave. Stateless |
| [[#^39f479\|Security group]] | Instance level | Stateful firewall: return traffic for an allowed connection is allowed automatically |

ACLs and security groups should both be used for best security, not one or the other.

### Connecting VPCs

* [[#^ce8760|VPC peering]]: routes traffic privately between two VPCs
* [[#^e6487b|VPC endpoints]]: private connectivity to AWS-hosted services from within the VPC
* VPN connections can be created between a VPC and a remote network, or between two VPCs

VPCs are flexible, scalable, and secure, but they need to be secured before use and are a single point of failure: if connectivity to the VPC is lost, the whole network can go down.

### Glossary

Virtual Private Network (VPN): Establishes a secure connection between an on-prem network, remote offices, client devices, and the provider's global network. Usually IPsec. ^b1d62d

Private Direct Connection: Used by large enterprises. Extends a preexisting on-premises data center into the provider's network to connect directly to the virtual private cloud network. Faster, with better performance, but more expensive. ^b03d06

Virtual Private Cloud (VPC): Used to provision a virtual network environment isolated from the rest of the cloud network. Part of IaC. ^8f7d78

Infrastructure as Code (IaC): Provisioning architecture where the deployment of resources is performed by scripted automation and orchestration. ^83a39c

Subnet: A range within the VPC that can be allocated to instances. ^a400d2

Route Table: Contains rules that determine where traffic will be routed. ^3fcc83

Internet Gateway: Allows communication between your VPC and the internet. ^ca82a7

NAT Gateway: Allows instances in a private subnet to access the internet. ^f9a06e

Network Access Control List (NACL): Similar to a firewall, and acts at the subnet level in the VPC. Inbound rules control the traffic allowed into subnets, and outbound rules govern what's allowed to leave. Stateless, so return traffic needs its own rule. ^2a9504

Security Group: Functions at the instance level in the VPC. Acts like a stateful firewall, meaning return traffic for an allowed connection is allowed automatically without its own rule. ^39f479

VPC Peering: A networking connection between two VPCs that enables routing traffic between them privately. ^ce8760

VPC Endpoints: Allow private connectivity to services hosted in AWS from within the VPC, without using a gateway, VPN, or AWS Direct Connect. ^e6487b

### Related Notes

* [[Cloud Concepts]]
* [[SASE and SSE]]
* [[VPNs]]
* [[WAN and Internet Connections]]
