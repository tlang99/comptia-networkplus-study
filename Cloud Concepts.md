### Cloud Characteristics

* [[#^da848c|High availability]]: services experience little downtime, measured as a percentage. The gold standard is five 9s (99.999%)
* [[#^32ec56|Scalability]]: the ability to increase the number of things or people in a system in a linear way

| Type | How it scales |
| --- | --- |
| [[#^ae6379\|Vertical scaling]] | Increases the power of an existing piece of hardware |
| [[#^ece283\|Horizontal scaling]] | Adds additional resources to help handle the load |

* [[#^34253d|Rapid elasticity]]: quickly scaling up or down
* [[#^91bc25|Metered utilization]]: being charged on a pay-per-use basis
* [[#^f4506c|Measured service]]: paying for an amount upfront
* [[#^f352db|Shared resources]]: minimizes costs by putting multiple VMs on the same servers
* [[#^a386b8|File synchronization]]: stores data that then spreads to other places, based on how they're configured

### On-Premises vs. Hosted

| Solution | Who provides the hardware, software, and staff |
| --- | --- |
| [[#^86453f\|On-premises]] | You do: procure the hardware, software, and personnel to manage the data center |
| [[#^a75c47\|Hosted]] | A third-party service provider, for a cost, Ex. Amazon, Microsoft, or Google |

### Cloud Service Models

There are three main cloud service models. Going down the table, you manage more yourself:

| Model | Provider gives you | You provide |
| --- | --- | --- |
| [[#^c281af\|SaaS]] | The whole solution, everything needed to run it | Nothing, you just use it |
| [[#^cb1257\|PaaS]] | Hardware, OS, middleware, and runtime | The application |
| [[#^da50ba\|IaaS]] | Servers and infrastructure, provisioned when needed and elastic | OS, middleware, and applications |

Dion mentioned that just because an OS is installed, it is not automatically PaaS. It must include middleware and runtime as well to be PaaS.

### Cloud Deployment Models

There are six cloud deployment models:
* [[#^302577|Public cloud]]: systems and users interact with devices on public networks, Ex. Google Drive
* [[#^809770|Private cloud]]: systems and users only have access to devices inside the same private cloud, Ex. the US government's private cloud
* [[#^6556b9|Hybrid cloud]]: a mix of public and private clouds
* [[#^047cd2|Community cloud]]: infrastructure shared between several organizations
* [[#^c3066c|Multitenancy]]: customers share computing resources
* [[#^58c890|Single tenancy]]: a resource is assigned to a single organization. More expensive

### Network Function Virtualization

* [[#^96df1f|NFV]]: brings agility and flexibility to hardware-dependent networks. Relies on VNFs
* [[#^fcc7b0|NFVI]]: the hardware and virtual resources needed to deploy and manage VNFs
* [[#^5b5925|MANO]]: manages the lifecycle of the VNFs and orchestrates resources
* [[#^e9ba96|VNFs]]: software versions of network functions that used to be tied to hardware devices

### Glossary

High Availability: Services experience little downtime, measured in a percentage. The gold standard is 99.999%, or five 9s, which is about 5 minutes and 15 seconds of downtime a year. ^da848c

Scalability: The ability to increase the number of things or people in a system in a linear way. ^32ec56

Vertical Scaling: Increasing the power of an existing piece of hardware. ^ae6379

Horizontal Scaling: Adding additional resources to help handle the load. ^ece283

Rapid Elasticity: The ability to quickly scale up or down. ^34253d

Metered Utilization: Being charged for a service on a pay-per-use basis. ^91bc25

Measured Service: Paying for an amount upfront. ^f4506c

Shared Resources: The ability to minimize costs by putting multiple VMs on the same servers. ^f352db

File Synchronization: The ability to store data, which can then spread to other places based on how they're configured. ^a386b8

On-Premises: A solution hosted on site. You need to procure the hardware, software, and personnel to manage the data center. ^86453f

Hosted Solution: A third-party service provider provides the hardware, software, and personnel for you, for a cost, Ex. Amazon, Microsoft, or Google. ^a75c47

Software as a Service (SaaS): Provides the whole solution to a problem. Everything needed to run it is included. ^c281af

Platform as a Service (PaaS): You provide the application, but the hardware and operating system are provided for you. Includes middleware and runtime. ^cb1257

Infrastructure as a Service (IaaS): Provisions servers and infrastructure when needed, and is elastic. You take care of the operating systems, middleware, and applications. ^da50ba

Public Cloud: Systems and users interact with devices on public networks, such as the internet and other clouds. Google Drive is a public cloud service. ^302577

Private Cloud: Systems and users only have access to other devices inside the same private cloud or system. The US government has its own private cloud. Useful when security is more important than cost. ^809770

Hybrid Cloud: A mix of public and private clouds. ^6556b9

Community Cloud: A collaborative effort where infrastructure is shared between several different organizations. ^047cd2

Multitenancy: Allows customers to share computing resources in a public or private cloud. ^c3066c

Single Tenancy: Assigns a particular resource to a single organization. Tends to be more expensive. ^58c890

Network Function Virtualization (NFV): A concept reshaping the telecommunications industry by bringing agility and flexibility to hardware-dependent networks. Relies on software applications called virtual network functions (VNFs). ^96df1f

NFV Infrastructure (NFVI): The hardware and virtual resources needed to deploy and manage VNFs. ^fcc7b0

Management and Network Orchestration (MANO): Oversees the lifecycle management of the VNFs and orchestrates the resources. ^5b5925

Virtual Network Functions (VNFs): Software implementations of network functions that were traditionally bound to hardware devices. More flexible, with rapid deployments and no hardware installations. Cost-effective, but has security concerns and complexity issues. ^e9ba96

### Related Notes

* [[Cloud Connectivity and Security]]
* [[Disaster Recovery Metrics and Sites]]
* [[High Availability and Redundancy]]
* [[Network Automation and IaC]]
* [[SASE and SSE]]
* [[Software-Defined Networking]]
