### SASE

[[#^3a56a1|SASE]] consolidates numerous WAN and security functions into a single cloud-native service, using SDN to provide security and networking services from the cloud.

Cloud provider examples Dion gave:
* AWS: virtual private cloud (VPC)
* Azure: Azure Virtual WAN and Azure ExpressRoute
* Google: Google Cloud Interconnect and Google Cloud VPN

### SSE

[[#^e207c8|SSE]] is the security part of SASE: it protects access between users, devices, and the cloud. These all fall under SSE:
* [[#^82b79d|SWG]]: filters malware and unwanted software out of user web traffic
* [[#^17036d|CASB]]: sits between cloud consumers and providers, monitoring activity and enforcing security policies
* [[#^a837b1|ZTNA]]: no user or device is trusted by default, inside or outside the network

### Glossary

Secure Access Service Edge (SASE): Consolidates numerous WAN and security functions into a single cloud-native service. Uses SDN to provide security and networking services from the cloud. ^3a56a1

Security Service Edge (SSE): A subset of SASE that focuses on security services to protect access between users, devices, and the cloud. Includes SWG, CASB, and ZTNA. ^e207c8

Secure Web Gateway (SWG): Inspects and filters unwanted software and malware from user-initiated web and internet traffic. ^82b79d

Cloud Access Security Broker (CASB): A border device between cloud service consumers and providers that monitors activity and enforces their security policies. ^17036d

Zero Trust Network Access (ZTNA): Designed on the principle that trust is not the default for any user or device, inside or outside the organization's network. ^a837b1

### Related Notes

* [[Cloud Concepts]]
* [[Cloud Connectivity and Security]]
* [[Content Filtering and Proxies]]
* [[Software-Defined Networking]]
* [[VPNs]]
* [[WAN and Internet Connections]]
* [[Zero Trust Architecture]]
