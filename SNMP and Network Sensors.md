### SNMP

Simple Network Management Protocol (SNMP) is an internet protocol for collecting, organizing, and modifying information about managed devices on IP networks.

| Component | Role |
| --- | --- |
| [[#^a1b2c1\|Managed device]] | Any device that can communicate with an SNMP manager or the MIB |
| [[#^a1b2c2\|SNMP manager]] | Any machine on the network running SNMP to collect and process information from devices |
| [[#^a1b2c3\|SNMP agent]] | Network devices that send information about themselves back to the manager |
| [[#^a1b2c4\|MIB]] | Describes the structure of a device's management data using a hierarchical namespace |

Ports: 161 (manager to agent requests) and 162 (traps sent from agent to manager).

### SNMP Message Types

The agent uses three message types:
* Set: manager to agent request to change the value of a variable or list of variables
* Get: request to retrieve the value of a variable or list of variables
* [[#^a1b2c5|Trap]]: sent asynchronously from the agent to the manager as a real-time notification of an event

Trap details:
* Granular trap: each trap message has a unique [[#^a1b2c6|object identifier (OID)]]
* Verbose trap: configured to carry all the information about a given alert as a payload
* Traps do not send redundant info over the network
* Data is stored in key-value config, known as a binding

### SNMP Versions

| Version | Security |
| --- | --- |
| SNMPv1 and SNMPv2 | Community string sent in plain text. Not secure |
| SNMPv3 | Message hashing, source validation, and encryption. Groups components into entities with different authorizations. Firmware must support it |

SNMPv3 originally used DES (56-bit), which has since been replaced by 3DES and now AES.

### Network Sensors

Sensors monitor the performance of network devices, like temperature, CPU, and memory.

* Temperature sensors: measure the air temp at the intake outlet and the exhaust outlet
	* Minor threshold: a rise in temp is detected, but it's not dangerous yet
	* Major threshold: temp reaches dangerous conditions. The device can start to load shed by turning off functions to reduce temperature
* CPU usage: normally minimal, around 5%-40%. High utilization can cause dropped packets and may mean the network is misconfigured or under attack
* Memory usage: baseline around 40%, busy 60%-70%, peak up to 80%. Exceeding this often may mean an upgrade is needed. Configure minor, major, and critical thresholds

### Glossary

Managed Device: Any device that can communicate with an SNMP manager or the management information base (MIB). ^a1b2c1

SNMP Manager: Any machine on the network that is running the SNMP protocol to collect and process information from the devices. ^a1b2c2

SNMP Agent: The network devices that send information about themselves over the network back to the SNMP manager. ^a1b2c3

Management Information Base (MIB): Describes the structure of the management data of a device subsystem using a hierarchical namespace. ^a1b2c4

Trap: An asynchronous notification sent from the agent to the manager to report an event in real time. ^a1b2c5

Object Identifier (OID): Identifies a variable that can be read or set via SNMP. ^a1b2c6

### Related Notes

* [[Logging and SIEM]]
* [[Network Performance and Interface Statistics]]
* [[Packet Capture and Flow Data]]
* [[Remote Access and Network Service Protocols]]
