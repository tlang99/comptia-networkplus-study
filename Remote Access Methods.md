### Remote Access Options

| Method | Port | Notes |
| --- | --- | --- |
| [[#^26c7f8\|Telnet]] | 23 | Old, text-based commands. Don't use it to connect to secure devices |
| [[#^745a51\|SSH]] | 22 | Encrypts everything. CLI based |
| [[#^4a85c9\|RDP]] | 3389 | Microsoft's GUI remote access. Not useful for routers and switches |
| [[#^8ee8d0\|RD Gateway]] | | Secures RDP with SSL/TLS |
| [[#^eeff3d\|VNC]] | 5900 | Designed for thin clients and VDI |

* [[#^a759ac|VDI]]: hosts desktops on a central server, also known as Desktop as a Service (DaaS)
* [[#^d76481|API]]: a set of protocols and routines for building and interacting with software

### In-Band vs. Out-of-Band Management

| Type | How you connect |
| --- | --- |
| [[#^19ddd2\|In-band]] | Telnet or SSH over the regular network |
| [[#^53358b\|Out-of-band]] | An alternate path or separate management network |

Out-of-band keeps users' machines from connecting to the management interfaces of devices.

### Glossary

Telnet: Sends text-based commands to remote devices. A very old protocol on port 23. Should not be used to connect to secure devices. ^26c7f8

Secure Shell (SSH): Encrypts everything sent and received between the client and server. Much more secure than Telnet. CLI based. ^745a51

Remote Desktop Protocol (RDP): A proprietary Microsoft protocol on port 3389 that provides a GUI to connect to another computer over a network. Not useful for things like routers and switches. ^4a85c9

Remote Desktop Gateway (RDG): Provides a secure connection to the server via RDP using SSL/TLS. ^8ee8d0

Virtual Network Computing (VNC): Operates on port 5900. Designed for thin client architectures and things like VDI. ^eeff3d

Virtual Desktop Infrastructure (VDI): Hosts a desktop environment on a centralized server. Also known as Desktop as a Service (DaaS). ^a759ac

Application Programming Interface (API): A set of protocols and routines for building and interacting with software applications. ^d76481

In-Band Management: Managing devices with Telnet or SSH over the network. ^19ddd2

Out-of-Band Management: Connecting to and configuring network devices using an alternate path or management network. Prevents users' machines from connecting to the management interfaces of devices. ^53358b

### Related Notes

* [[Remote Access and Network Service Protocols]]
* [[VPNs]]
