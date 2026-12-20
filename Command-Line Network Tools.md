### Command-Line Tools

| Tool | OS | Purpose |
| --- | --- | --- |
| [[#^a3c001\|ipconfig]] | Windows | Displays TCP/IP config values, refreshes DHCP and DNS settings |
| [[#^a3c002\|ifconfig]] | Linux, Unix, macOS | Shows interface status and info (deprecated, use ip) |
| [[#^a3c003\|ip]] | Linux | Replacement for ifconfig, assigns addresses and manages tunnels |
| [[#^a3c004\|ping]] | All | Checks connectivity between two devices |
| [[#^a3c005\|traceroute/tracert]] | All | Shows the path and each hop to a destination |
| [[#^a3c006\|nslookup]] | Windows | Queries DNS for names, IPs, and other records |
| [[#^a3c007\|dig]] | Unix, Linux, macOS | Queries DNS name servers |
| [[#^a3c008\|hostname]] | All | Displays the hostname of a system |
| [[#^a3c009\|arp]] | All | Displays and modifies the ARP cache |
| [[#^a3c00a\|netstat]] | Windows, Unix | Displays IP-based connections on a client |
| [[#^a3c00b\|tcpdump]] | Unix (install on Windows) | Displays packets sent or received on a network |
| [[#^a3c00c\|nmap]] | All | Discovers hosts and services on a network |

### Glossary

ipconfig: Displays all of the TCP/IP network configuration values and refreshes DHCP and DNS settings on Windows. ^a3c001

ifconfig: The Linux, Unix, and macOS equivalent of ipconfig. Shows the status of current interfaces and info about them. Deprecated, so use the ip command instead. ^a3c002

ip: Assigns an address to an interface and is the replacement for ifconfig. Can also manage tunnels and more. ^a3c003

ping: Checks the connectivity between two devices and is used for network troubleshooting. ^a3c004

traceroute/tracert: Displays the path between a device and its destination, showing each hop along the way. ^a3c005

nslookup: A Windows command used to query DNS and provide the mapping between domain names and IP addresses or other DNS records. ^a3c006

dig: Used to conduct queries against DNS name servers. Only for Unix, Linux, and macOS. ^a3c007

hostname: Displays the hostname portion of the full computer name for a given system. Works on Windows, Linux, Unix, and macOS. ^a3c008

arp: Displays and modifies entries in the ARP cache, a table mapping IP addresses to MAC addresses. Works on Windows, Unix, Linux, and macOS. Can also make static ARP entries. arp -d removes entries from the cache (arp -d * clears all of them). ^a3c009

netstat: Displays info for IP-based connections on a client. Can be used on Windows and Unix. ^a3c00a

tcpdump: Displays TCP/IP and other packets being transmitted or received over a network. On Unix by default but must be installed on Windows. Output includes a timestamp, IP version, source IP and port, destination IP and port, flags, sequence number, acknowledgment number, window size, length, and options. tcpdump -w creates a pcap file. ^a3c00b

nmap: Discovers hosts and services on a network by sending packets and analyzing what it receives. Good for documenting and mapping out a network or looking for security vulnerabilities. ^a3c00c

### Related Notes

* [[DNS and On-Path Attacks]]
* [[IPv4 Addressing]]
* [[Network Device Commands and Discovery Protocols]]
* [[Network Troubleshooting Hardware Tools]]
* [[Network Troubleshooting Methodology]]
* [[Network Troubleshooting Software Tools]]
* [[Packet Capture and Flow Data]]
* [[TCP, UDP, and ICMP]]
