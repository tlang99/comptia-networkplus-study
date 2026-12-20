### Encryption and Data States

[[#^f97ef4|Encrypted]] data is scrambled and unreadable to anyone without the proper key. The [[#^7da8e0|data state]] is where the data is in the processing system:

| State | What it is | Protected by |
| --- | --- | --- |
| [[#^a4809c\|At rest]] | Stored in memory, a hard drive, or a storage device | Full disk, folder, file, or database encryption |
| [[#^0aac48\|In transit]] | Moving between computers over the network, or within the same computer | TLS/SSL for the web, IPsec or L2TP for remote access, WPA2 and AES for wireless |
| [[#^c937e6\|In use]] | Read into memory and being processed | |

### IPsec

[[#^60d463|IPsec]] creates a secure, encrypted path between two computers. It provides confidentiality, integrity, authentication, and anti-replay. Its steps:
1. Request to start key exchange
2. [[#^1b306f|IKE phase 1]]: main mode or aggressive mode
3. [[#^a8b6e8|IKE phase 2]]: sets up the IPsec tunnel using quick mode
4. Data transfer
5. Tunnel termination

[[#^522879|Diffie-Hellman]] lets two systems that don't know each other exchange keys and trust each other.

| Mode | How it works | Used for |
| --- | --- | --- |
| [[#^1185b7\|Transport]] | Keeps the packet's original IP header | Client-to-site VPNs |
| [[#^44c3d5\|Tunneling]] | Encapsulates the entire packet and puts a new header on top | Site-to-site VPNs. Jumbo frames must be allowed |

| Protocol | Provides |
| --- | --- |
| [[#^57f84d\|AH]] | Integrity, origin authentication, and anti-replay. No encryption |
| [[#^3902f4\|ESP]] | Everything AH does, plus confidentiality (encryption) |

### Glossary

Encryption: Data is scrambled and unreadable to anyone without the proper key. A form of risk mitigation. ^f97ef4

Data State: The location of the data within the processing system. ^7da8e0

Data at Rest: Data stored in memory, a hard drive, or a storage device. Protected with full disk, folder, file, or database encryption. ^a4809c

Data in Transit (Data in Motion): Any data moving from one computer to another over the network, or within the same computer. Protected with TLS or SSL on the web, IPsec or L2TP when accessing office files remotely, and WPA2 and AES on wireless. ^0aac48

Data in Use (Data in Processing): Any data that has been read into memory and is in the processor being worked on or manipulated. ^c937e6

Internet Protocol Security (IPsec): A secure network protocol suite that authenticates and encrypts data packets to create a secure, encrypted communication path between two computers. Provides confidentiality, integrity, authentication, and anti-replay. ^60d463

IKE Phase 1: Can use main mode, which conducts three two-way exchanges between the peers, from the initiator to the receiver, or aggressive mode, which uses fewer exchanges, resulting in fewer packets and a faster initial connection. ^1b306f

IKE Phase 2: Sets up the IPsec tunnel using quick mode, which only occurs after phase 1 has established the secure tunnel. ^a8b6e8

Diffie-Hellman Key Exchange: Allows two systems that don't know each other to exchange keys and trust each other. ^522879

Transport Mode: Uses the packet's original IP header. Used for client-to-site VPNs. ^1185b7

Tunneling Mode: Encapsulates the entire packet and puts another header on top of it. Best for site-to-site VPNs. Jumbo frames must be allowed. ^44c3d5

Authentication Header (AH): Provides connectionless data integrity and data origin authentication for IP datagrams, and protects against replay attacks. ^57f84d

Encapsulating Security Payload (ESP): Provides authentication, integrity, replay protection, and data confidentiality. ^3902f4

### Related Notes

* [[Layer 6 (Presentation Layer)]]
* [[PKI and Certificates]]
* [[Security Fundamentals]]
* [[VPNs]]
* [[Web, Email, and File Transfer Protocols]]
* [[Wireless Security]]
