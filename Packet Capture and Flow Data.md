### Packet Capture

Packet capture records all the data going to or from a given network device. A capture shows these columns:

| Column | What it shows |
| --- | --- |
| No. | The packet's number in the sequence |
| Time | Time elapsed since the capture started |
| Source | The source IP of the packet |
| Protocol | The protocol used in the packet, like TCP or UDP |
| Length | How large the packet is |
| Info | Details pulled from the packet's header |

### Network Flow Data

Network traffic can be recorded with full packet capture or with flow analysis.

* Full packet capture: captures the entire packet, header and payload, so it takes up a lot of space
* [[#^b2c3d1|Flow analysis]]: records metadata and stats about traffic through a flow collector instead of every packet. Excludes packet contents and highlights trends and patterns

| Tool | What it does |
| --- | --- |
| [[#^b2c3d2\|NetFlow]] | Cisco-developed. Reports flow info to a structured database |
| [[#^b2c3d3\|Zeek]] | Hybrid. Passively monitors like a sniffer, then logs full packet contents when it sees something of interest |
| [[#^b2c3d4\|MRTG]] | Graphs traffic through interfaces on routers and switches. Uses SNMP |

### Glossary

Flow Analysis: Records metadata and stats about network traffic using a flow collector, instead of capturing every single packet. ^b2c3d1

NetFlow: A Cisco-developed means of reporting network flow info to a structured database. Defines a traffic flow as packets that share the same characteristics, like protocol, IP version and type, source and destination IP addresses, source and destination ports, and IP service type. ^b2c3d2

Zeek: A hybrid tool that passively monitors networks like a sniffer. Like NetFlow, it tracks flows, but it also logs the full contents of a packet when it detects something of interest. Performs normalization of the data. ^b2c3d3

Multi Router Traffic Grapher (MRTG): Creates graphs showing network traffic flows through network interfaces on routers and switches. Uses SNMP. ^b2c3d4

### Related Notes

* [[Command-Line Network Tools]]
* [[Logging and SIEM]]
* [[Network Performance and Interface Statistics]]
* [[Network Troubleshooting Software Tools]]
* [[SNMP and Network Sensors]]
