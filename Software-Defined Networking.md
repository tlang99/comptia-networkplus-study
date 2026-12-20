### Software-Defined Networking

[[#^e02d25|SDN]] uses software-based controllers or APIs to communicate with the hardware and direct traffic. Part of a larger concept called IaC. An SDN application is needed to define the policy decisions.

SDN splits the network into three planes:

| Plane | Job |
| --- | --- |
| [[#^ba88b0\|Control]] | Carries the signaling traffic to and from routers, and decides where traffic is sent |
| [[#^d011d9\|Data]] | Carries user data, the bulk of the traffic. Where ACLs are implemented |
| [[#^8fe956\|Management]] | Administers the routers and switches, and monitors traffic and network status |

There are three types of SDN:
* [[#^2adfca|Open SDN]]: relies on open-source technology
* [[#^a9d1cd|Hybrid SDN]]: uses both traditional networking and SDN protocols
* [[#^a83b43|SDN overlay]]: runs virtualized network layers on top of a physical network

SDN is flexible, fast, agile, automatable, and secure, but it can be a single point of failure and a target for attackers.

### SD-WAN

[[#^049ba5|SD-WAN]] is a virtualized way to manage and optimize WAN connections between remote sites, data centers, and cloud environments:
* Lets enterprises use any combination of transport services
* Uses a centralized control function to securely redirect traffic across the WAN

### VXLAN

[[#^95d377|VXLAN]] is a network overlay that encapsulates Ethernet frames in UDP packets, tunneling across Layer 3. Used to overcome VLAN limits.
* [[#^e58b52|VTEPs]]: encapsulate and decapsulate the Ethernet frames
* [[#^30bd02|VXLAN segment]]: a Layer 2 network overlaid onto a Layer 3 network, identified by a unique 24-bit ID

VXLAN is scalable, flexible, and improves utilization, but it can be complex, introduce latency, and be hard to configure.

### Glossary

Software-Defined Networking (SDN): An approach to networking that uses software-based controllers or APIs to communicate with the hardware infrastructure and direct traffic on a network. Part of a larger concept called infrastructure as code (IaC). Flexible, fast, agile, can be automated, and secure, but can be a single point of failure and a target for attackers. ^e02d25

Control Plane: Carries the signaling traffic to and from a router, and makes decisions about where traffic is sent. Not limited by the underlying technology, like Ethernet. ^ba88b0

Data Plane: Carries the user data on the network, the bulk of the traffic. Where ACLs are implemented. ^d011d9

Management Plane: Used to administer the routers and switches in the network, and monitors traffic conditions and the status of the network. ^8fe956

Open SDN: An open-source variant of SDN that relies on open-source technology. ^2adfca

Hybrid SDN: A network that uses both traditional networking and SDN protocols to operate. ^a9d1cd

SDN Overlay: Uses software to create layers of network abstraction that run multiple virtualized network layers on top of a physical network. ^a83b43

Software-Defined Wide Area Network (SD-WAN): A virtualized way to manage and optimize WAN connections, efficiently routing traffic between remote sites, data centers, and cloud environments. Lets enterprises use any combination of transport services, with a centralized control function securely redirecting traffic across the WAN. ^049ba5

Virtual Extensible LAN (VXLAN): A network virtualization technology that addresses the limits of traditional network infrastructure. Encapsulates Ethernet frames in UDP packets to tunnel across Layer 3, overcoming VLAN limits. Scalable, flexible, and improves utilization, but can be complex, add latency, and be hard to configure. ^95d377

VXLAN Tunnel Endpoints (VTEPs): Perform the encapsulation and decapsulation of Ethernet frames into VXLAN packets. ^e58b52

VXLAN Segment: A Layer 2 network overlaid onto a Layer 3 network, identified by a unique 24-bit VXLAN Network Identifier (VNI). ^30bd02

### Related Notes

* [[Cloud Concepts]]
* [[Network Automation and IaC]]
* [[SASE and SSE]]
