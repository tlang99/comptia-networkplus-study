### Access Control Lists

An [[#^fecb4c|ACL]] is a list of permissions tied to a system or network resource, and can be applied to any packet-filtering device. How to read an entry is in [[Firewalls#Reading an ACL|Firewalls]].

Rules are processed top to bottom, from most specific to most general, and the top rule takes precedence.

| Statement | Meaning |
| --- | --- |
| Permit | Allows matching traffic |
| Deny | Blocks matching traffic |
| Remark | A comment or note in the ACL. Doesn't affect traffic |

* [[#^9efa0e|Implicit deny]]: anything not allowed by the rules is denied by default, usually written as deny ip any any
* [[#^f3a4db|Explicit deny]]: a rule that specifically blocks matching traffic
* [[#^b91366|Role-based access]]: defines the privileges and responsibilities of the admins who control firewalls and their ACLs

Things that should be blocked:
1. Inbound requests from internal or private, loopback, and multicast IP ranges
2. Incoming requests for protocols that should only be used locally, like SMB
3. IPv6 traffic, or allow it only on authorized ports and hosts

### Security Zones

Set up zones, then apply rules to them:

| Zone | What's in it | Trust |
| --- | --- | --- |
| [[#^776ebc\|Trusted (inside)]] | The intranet or LAN | Trusted |
| [[#^fef28b\|Untrusted (outside)]] | The internet or other networks | Untrusted |
| [[#^d9e962\|Screened subnet]] | Internet-facing hosts, like email and web servers | Semi-trusted |

Hosts in or near the screened subnet:
* [[#^8402d5|Internet-facing host]]: any host that accepts inbound connections from the internet
* [[#^c9758c|Bastion host]]: a host in the screened subnet that doesn't run any services used on the local network
* [[#^d303ff|Jumpbox]]: a hardened server admins connect through to reach hosts in the screened subnet

Any host in the screened subnet should be hardened as much as possible, since it's not fully trusted either.

### Glossary

Access Control List (ACL): A list of permissions associated with a given system or network resource. Can be applied to any packet-filtering device. ^fecb4c

Implicit Deny: Anything not allowed in the current rule list is denied by default, usually with deny ip any any. ^9efa0e

Explicit Deny: A rule that blocks matching traffic. ^f3a4db

Role-Based Access: Defines the privileges and responsibilities of the admin users who control firewalls and their ACLs. ^b91366

Trusted Zone (Inside Zone): The intranet or LAN. ^776ebc

Untrusted Zone (Outside Zone): The internet or other networks. ^fef28b

Screened Subnet: A segment isolated from the rest of the private network by one or more firewalls, which accepts connections from the internet over designated ports. Connects devices that need some restricted access from the untrusted zone. Semi-trusted. Email and web servers should be placed here. ^d9e962

Internet-Facing Host: Any host that accepts inbound connections from the internet. ^8402d5

Bastion Host: A host or server in the screened subnet that is not configured with any services that run on the local network. ^c9758c

Jumpbox: A hardened server that provides access to other hosts within the screened subnet. Should have only the minimum software required to do its job. Can be a physical computer or a VM. ^d303ff

### Related Notes

* [[Device Hardening]]
* [[Zero Trust Architecture]]
