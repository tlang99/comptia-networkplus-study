### DoS and DDoS

* [[#^bf0afb|DoS]]: one machine continually floods a victim with requests for services
	* [[#^6352c9|TCP SYN flood]]: starts many TCP sessions but never completes them
	* [[#^4707d4|Smurf attack]]: pings a subnet broadcast with the victim's spoofed IP, so every host replies to the victim
* [[#^c313ce|DDoS]]: many computers attack a single server at the same time
	* [[#^195a94|Botnet]]: the collection of compromised computers used
	* [[#^7e6a3c|Zombie]]: any one of those compromised computers

### MAC Flooding

[[#^0daa7b|MAC flooding]] overflows a switch's MAC table until the switch starts flooding traffic out every port, like a hub. Attackers use it for:
* [[#^a3b516|Data snooping]]
* Disrupting services, causing a DoS
* Bypassing security measures

Prevent it with IDS, network monitoring tools, MAC address limits per switchport, and VLANs to segregate traffic.

### ARP Attacks

| Attack | What it does |
| --- | --- |
| [[#^d79ced\|ARP spoofing]] | Sends falsified ARP messages over a LAN. More targeted |
| [[#^d24e72\|ARP poisoning]] | Corrupts the ARP cache, altering traffic flow and enabling DoS attacks |

Defenses:
* [[#^43e466|Static ARP entries]]
* [[#^4ce1c2|Dynamic ARP inspection]]
* Network segmentation, which limits the impact of ARP attacks and simplifies management
* VPNs or encryption, so attackers can't read or modify data even if their attack works

### VLAN Hopping

| Method | How it works | Defense |
| --- | --- | --- |
| [[#^e34fa3\|Double tagging]] | Exploits the trunk port configuration to reach a different VLAN. One-way only | |
| [[#^e438e1\|Switch spoofing]] | Uses DTP to negotiate a trunk port with the switch | Disable dynamic switchport modes |
| [[#^a055c0\|MAC table overflow]] | Overloads the CAM table until the switch acts like a hub, so VLANs are no longer enforced | |

### Glossary

Denial of Service (DoS): Occurs when one machine is continually flooding a victim with requests for services. ^bf0afb

TCP SYN Flood: A type of DoS attack where the attacker initiates multiple TCP sessions but never completes them. ^6352c9

Smurf Attack (ICMP Flood): The attacker pings a subnet broadcast address with a spoofed source IP, making the victim server appear as the source, so all the replies flood the victim. Not as common, but viable on misconfigured networks. ^4707d4

Distributed Denial of Service (DDoS): The attacker uses many computers at the same time to request access to a single server. ^c313ce

Botnet: A collection of compromised computers used in a DDoS attack. ^195a94

Zombie: Any one of the individual compromised computers in a botnet. ^7e6a3c

MAC Flooding: Attempts to compromise a switch by overflowing its MAC table. Eventually, the switch starts flooding traffic out of every port. ^0daa7b

Data Snooping: An attacker captures sensitive data by forcing the switch to broadcast traffic, letting them eavesdrop in promiscuous mode. ^a3b516

ARP Spoofing: The attacker sends falsified ARP messages over a LAN. More targeted than ARP poisoning. ^d79ced

ARP Poisoning: Corrupts the ARP cache (ARP table) in the network. Can alter network traffic flow and start DoS attacks. ^d24e72

Static ARP Entries: ARP entries manually entered to prevent spoofing. ^43e466

Dynamic ARP Inspection (DAI): Switches inspect ARP packets, dropping suspicious mappings based on trusted MAC-IP pairs. ^4ce1c2

Double Tagging: The attacker tries to reach a different VLAN using vulnerabilities in the trunk port configuration. It's a one-way trip: responses from the destination can't return to the attacker. Used for blind attacks, where commands are sent to the victim but the attacker gets no responses, and for DoS or stress-test attacks. ^e34fa3

Switch Spoofing: The attacker uses the Dynamic Trunking Protocol (DTP) to negotiate a trunk port with the switch, which can be used for VLAN hopping. Prevent it by configuring switches with dynamic switchport modes disabled by default. ^e438e1

MAC Table Overflow Attack: Overloads the switch's CAM table until it acts like a hub, so VLANs are no longer enforced. ^a055c0

### Related Notes

* [[Device Hardening]]
* [[Rogue Devices]]
* [[Spanning Tree Protocol]]
* [[VLANs]]
