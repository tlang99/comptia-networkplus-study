### Firewalls

A [[#^519340|firewall]] uses a set of rules to allow or deny traffic to or from a network. It can be software or hardware based, and it also performs NAT or PAT.

| Type | How it decides |
| --- | --- |
| [[#^34d808\|Packet-filtering]] | Only looks at the packet header |
| [[#^6cd8c4\|Stateful]] | Tracks traffic as part of a session and knows where it originated. More effective than packet filtering |
| [[#^4bcf35\|NGFW]] | Deep packet inspection (DPI) plus packet filtering |
| [[#^110313\|UTM]] | Firewall, router, IDS/IPS, anti-malware, and more in one device |

For security, combine the ACLs and permit/deny statements of a packet-filtering firewall with stateful firewall capabilities.

### Reading an ACL

An [[#^45d3e6|ACL]] is a set of rules applied to a router or firewall that permits or denies certain traffic. Dion says you need to be able to read an ACL for the exam. Each entry goes in this order:
1. Permit or deny
2. Layer 4 protocol
3. Source IP
4. Destination IP
5. Destination port

More on ACL rules and security zones in [[ACLs and Security Zones]].

### Glossary

Firewall: Uses a set of rules to allow or deny traffic to or from a network. Can be software or hardware based. Also performs NAT or PAT. ^519340

Packet-Filtering Firewall: Permits or denies traffic based on the packet header. ^34d808

Stateful Firewall: Inspects traffic as part of a session and recognizes where the traffic originated. More effective than a packet-filtering firewall. ^6cd8c4

Next-Generation Firewall (NGFW): Conducts deep packet inspection (DPI) as well as packet filtering. ^4bcf35

Unified Threat Management (UTM) Device: Combines a firewall, router, IDS/IPS, anti-malware, and other features into a single device. ^110313

Access Control List (ACL): A set of rules applied to a router or firewall that permit or deny certain traffic. ^45d3e6

### Related Notes

* [[Address Translation]]
* [[Content Filtering and Proxies]]
* [[Device Hardening]]
