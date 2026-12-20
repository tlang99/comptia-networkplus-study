### Rogue Devices

A [[#^622298|rogue device]] is an unauthorized device or service on a network that lets unauthorized people connect to it. Examples:
* [[#^224cec|Network taps]]
* [[#^3f88c5|Rogue access points]]
* Servers: an adversary may set one up as a honeypot or perform ARP poisoning
* Wired and wireless clients: even authorized devices can be used in an unauthorized way
* Software: malware, or malicious DHCP or DNS servers
* Virtual machines, used to create rogue servers
* Smart appliances: most run Linux and rarely get updated, so they can contain exploits
* Thumb drives

[[#^d8d331|Rogue system detection]] finds and removes them:
* Inspect ports and switches, and conduct inventories and network mapping
* Wireless monitoring or sniffing to find unknown SSIDs
* Packet sniffing and traffic flows to find strange protocols
* NAC and intrusion detection
* Digital certificates

### Glossary

Rogue Device: An unauthorized device or service on a network that allows unauthorized individuals to connect to that network. Can include network taps, WAPs, servers, wired and wireless clients, software, virtual machines, smart appliances, and even thumb drives. ^622298

Network Tap: A physical device attached to cabling to record packets passing over the network segment. ^224cec

Rogue Access Point: Can mimic a legitimate one to fool users into connecting to it, where their traffic is then gathered. ^3f88c5

Rogue System Detection: The process of identifying and removing machines that are not supposed to be on the network. ^d8d331

### Related Notes

* [[DNS and On-Path Attacks]]
* [[DoS and Switch Attacks]]
* [[Network Troubleshooting Software Tools]]
* [[Physical Security and Deception]]
* [[Wireless Security]]
