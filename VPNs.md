### VPNs

A [[#^26af65|VPN]] extends a private network across a public network.

| Type | What it connects |
| --- | --- |
| [[#^ff7906\|Site-to-site]] | Two offices. A much cheaper alternative to a leased line |
| [[#^615040\|Client-to-site]] | One remote user to the network |
| [[#^83c644\|Clientless]] | A user through a web browser, with no client software |

| Config | What goes through the VPN | Focus |
| --- | --- | --- |
| [[#^fdc36c\|Full tunnel]] | All traffic, back to headquarters | Security. Default for most companies |
| [[#^860a7a\|Split tunnel]] | Only traffic bound for HQ. Everything else goes to the regular internet | Performance |

### VPN Protocols

| Protocol | Notes |
| --- | --- |
| [[#^822a68\|SSL/TLS]] | Layers 5–7, over TCP. Most now use TLS |
| [[#^79edfb\|DTLS]] | TLS over UDP. Faster, less overhead |
| [[#^120b6f\|L2TP]] | Old. No encryption by default |
| [[#^e2e60e\|L2F]] | Tunnels PPP. No native security |
| [[#^2464ea\|PPTP]] | Supports dial-up. No native security except with Windows |
| [[#^f2b136\|IPsec]] | Authentication and encryption. Common in modern configs |

### Glossary

Virtual Private Network (VPN): Extends a private network across a public network, enabling sending and receiving data across shared or public networks. Can be site-to-site, client-to-site, or clientless. ^26af65

Site-to-Site VPN: Connects two offices together. A much cheaper alternative to a leased line. ^ff7906

Client-to-Site VPN: Connects a single remote user to the network. ^615040

Clientless VPN: Creates a tunnel using a web browser, without requiring a software or hardware client. Uses HTTPS or SSL. ^83c644

Full Tunnel VPN: Routes and encrypts all network requests through the VPN connection back to headquarters. Security oriented. Default for most companies. ^fdc36c

Split Tunnel VPN: Routes and encrypts only the traffic bound for headquarters over the VPN, and sends all other traffic to the regular internet. Performance oriented. ^860a7a

Secure Sockets Layer (SSL) / Transport Layer Security (TLS): Provide cryptography and reliability using the upper layers of the OSI model, specifically Layers 5, 6, and 7. Both use TCP to establish the connection. Most now use TLS. ^822a68

Datagram Transport Layer Security (DTLS): A UDP-based version of TLS that's a bit faster, since it has less overhead. ^79edfb

Layer 2 Tunneling Protocol (L2TP): Old, and lacks security features like encryption by default, so it needs to be combined with an extra encryption layer. ^120b6f

Layer 2 Forwarding (L2F): Provides tunneling for the Point-to-Point Protocol (PPP), but lacks native security and encryption features. ^e2e60e

Point-to-Point Tunneling Protocol (PPTP): Supports dial-up networks, but lacks native security features except when used with Microsoft Windows. ^2464ea

IP Security (IPsec): Provides authentication and encryption of packets to create a secure, encrypted path between two computers. Common in modern configs. More in [[Encryption and IPsec]]. ^f2b136

### Related Notes

* [[Authentication Methods]]
* [[Cloud Connectivity and Security]]
* [[Remote Access Methods]]
* [[SASE and SSE]]
* [[WAN and Internet Connections]]
