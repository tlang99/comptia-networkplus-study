### Basic Network Device Commands

A [[#^b4d008|network platform]] is any router, switch, or firewall. The term is vendor neutral.

| Command | Cisco | Juniper | Sidewinder |
| --- | --- | --- | --- |
| [[#^b4d001\|Show interface]] | show interface | show interfaces | cf interface |
| [[#^b4d002\|Show config]] | show config | show configuration | cf config |
| [[#^b4d003\|Show route]] | show route | show route | cf route status |

### More Network Device Commands

| Command | Purpose |
| --- | --- |
| [[#^b4d004\|show mac address-table]] | Shows which devices are connected on which ports |
| [[#^b4d005\|show arp]] | Shows the device's ARP table |
| [[#^b4d006\|show vlan]] | Shows VLAN mapping on the device |
| [[#^b4d007\|show power]] | Shows and configures power settings, used for PoE troubleshooting |

### Discovery Protocols

Discovery protocols are instrumental for maintaining an accurate and comprehensive inventory.

* [[#^b4d009|LLDP]]: open standard that lets devices advertise themselves and find other devices
* [[#^b4d00a|CDP]]: Cisco proprietary version of the same idea, only for Cisco devices, and it shows more info than LLDP

### Glossary

Network Platform: Any router, switch, or firewall. A vendor-neutral term. ^b4d008

Show Interface: Displays the stats for an interface on a device. You can specify the interface after it. Shows whether the interface is up or down, the IP address assigned, and more. Cisco: show interface, Juniper: show interfaces, Sidewinder: cf interface. ^b4d001

Show Config: Displays the current configuration of the device. Takes no options or arguments. Cisco: show config, Juniper: show configuration, Sidewinder: cf config. ^b4d002

Show Route: Displays the current state of the routing table of the device. Cisco: show route, Juniper: show route, Sidewinder: cf route status. ^b4d003

Show MAC Address-Table: Displays the MAC address table, showing which devices are connected on which ports. ^b4d004

Show ARP: Displays the ARP table, the address resolution table inside the device. ^b4d005

Show VLAN: Displays VLAN mapping on a particular device. ^b4d006

Show Power: Used to display and configure power settings, used for PoE troubleshooting. ^b4d007

Link Layer Discovery Protocol (LLDP): An open standard that allows devices to advertise themselves and find other devices. ^b4d009

Cisco Discovery Protocol (CDP): A proprietary protocol, the same idea as LLDP but tailored for Cisco devices only. Shows model numbers, IP addresses, MAC addresses, and more, so it shows more info than LLDP. ^b4d00a

### Related Notes

* [[Command-Line Network Tools]]
* [[Network Performance and Interface Statistics]]
* [[Network Troubleshooting Methodology]]
* [[Routing Fundamentals]]
* [[VLANs]]
