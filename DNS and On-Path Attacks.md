### DNS Attacks

| Attack | What it does | Defense |
| --- | --- | --- |
| [[#^55ec2c\|DNS cache poisoning]] | Corrupts the DNS resolver cache with false info to redirect traffic | DNSSEC, secure network configs, and firewalls |
| [[#^8db168\|DNS amplification]] | Overwhelms the target with DNS response traffic | Limit DNS response size or rate-limit DNS traffic |
| [[#^da9214\|DNS tunneling]] | Hides non-DNS traffic inside DNS to bypass firewall rules | Inspect DNS logs |
| [[#^7fd1f6\|Domain hijacking]] | Changes a domain's registration without the owner's permission | Secure account info and use registry lock |
| [[#^103a1a\|DNS zone transfer attack]] | Gets a copy of the entire DNS zone by pretending to be an authorized system | |

### On-Path Attacks

In an [[#^a9678a|on-path attack]], the attacker places their workstation between two hosts to capture, monitor, and relay communications. Types:
* [[#^7a6e18|Replay attack]]: valid data is captured and repeated
* [[#^136f73|Relay attack]]: the attacker becomes part of the conversation and can change values. Hard to do against good encryption like TLS
* [[#^08a0ba|SSL stripping]]: redirects HTTPS requests to HTTP
* [[#^b35b29|Downgrade attack]]: makes a client or server drop to a weaker security mode, Ex. SSL 2.0

These aren't limited to SSL and TLS: they can also target Wi-Fi and other protocols.

### Glossary

DNS Cache Poisoning (DNS Spoofing): Corrupts the DNS resolver cache with false info to redirect traffic. Avoid it with DNSSEC, secure network configs, and firewalls. ^55ec2c

DNS Amplification Attack: The attacker exploits the DNS resolution process to overwhelm the target with DNS response traffic. Mitigate it by limiting the size of DNS responses or rate-limiting DNS traffic. ^8db168

DNS Tunneling: Uses DNS to encapsulate non-DNS traffic to bypass firewall rules, since DNS can usually pass through without inspection. Inspect logs occasionally to confirm nothing nefarious is happening. ^da9214

Domain Hijacking (Domain Theft): Changing the registration of a domain name without the permission of the original registrant. Prevent it with regular updates, secure account info, and domain registry lock services. ^7fd1f6

DNS Zone Transfer Attack: The attacker tries to get a copy of the entire DNS zone by pretending to be an authorized system. ^103a1a

On-Path Attack: The attacker or pentester places their workstation between two hosts to capture, monitor, and relay communications. ^a9678a

Replay Attack: Valid data is captured and then repeated. ^7a6e18

Relay Attack: The attacker inserts themselves between two hosts and becomes part of the conversation, able to change values. Hard to do against good encryption like TLS. ^136f73

SSL Stripping: Redirects HTTPS requests to HTTP to trick the encryption method. ^08a0ba

Downgrade Attack: The attacker tries to make a client or server abandon its higher security mode in favor of a lower one, like SSL 2.0. ^b35b29

### Related Notes

* [[Command-Line Network Tools]]
* [[Rogue Devices]]
