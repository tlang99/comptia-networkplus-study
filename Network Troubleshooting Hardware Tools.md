### Testing a Network

Networks can be tested using a [[#^d548bf|cable tester]].

An additional tool, the [[#^ee8800|fox and hound (toner probe)]], identifies which cable you're working with.

### Cable Preparation Tools

| Tool | Purpose |
| --- | --- |
| [[#^e1a001\|Snip/cutter]] | Cuts cable from a larger spool |
| [[#^e1a002\|Cable strippers]] | Strip the outer jacket to expose the twisted pairs |
| [[#^e1a003\|Crimper]] | Crimps the RJ-45 connector onto the cable |
| [[#^e1a004\|Punchdown tool]] | Terminates wires on 66 blocks or 110 blocks |

### Cable Testing Tools

| Tool | Purpose |
| --- | --- |
| [[#^d548bf\|Cable tester]] | Verifies continuity from one end to the other |
| [[#^e1a005\|Multi-tester]] | Tests many connector types (BNC, SATA, RJ-45, RJ-11, fiber) |
| [[#^e1a006\|Wire map tool]] | Diagnoses open pairs, shorted pairs, and shorts between pairs |
| [[#^e1a007\|Cable certifier]] | Determines cable category and data throughput |
| [[#^e1a008\|Multimeter]] | Checks voltage, amperage, or resistance on copper cable |
| [[#^e1a009\|Tone generator]] | Sends a tone down a wire so it can be traced at the other end |
| [[#^ee8800\|Fox and hound (toner probe)]] | Finds which cable is connected to a jack |
| [[#^e1a00a\|Loopback adapter]] | Tests a port by looping its signal back to itself |
| [[#^e1a00b\|TDR]] | Detects breaks and shows where they are |
| [[#^e1a00c\|Fiber light meter]] | Measures attenuation on fiber |

### Traffic and Signal Analysis

| Tool | Purpose |
| --- | --- |
| [[#^e1a00d\|TAP]] | Splits or copies packets from a cable for analysis |
| [[#^e1a00e\|Spectrum analyzer]] | Measures signal strength and frequency |

### Glossary

Snip/Cutter: Used to cut cable from a larger spool. ^e1a001

Cable Strippers: Strip off the end of the outer cable jacket, exposing the twisted pairs inside, so we can attach an RJ-45 connector. ^e1a002

Crimper: Crimps the RJ-45 connector onto the cable. ^e1a003

Punchdown Tool: Used to terminate wires on 66 blocks or 110 blocks. ^e1a004

Cable Tester: Verifies the continuity of the cable from one end to the other, confirming no breaks or wrong pinout order. ^d548bf

Multi-Tester: A cable tester that also supports BNC, SATA, RJ-45, RJ-11, fiber, and other connector types. ^e1a005

Wire Map Tool: Diagnoses issues like open pairs, shorted pairs, and shorts between pairs. ^e1a006

Cable Certifier: Determines the category of a cable and its data throughput. ^e1a007

Multimeter: Checks the voltage, amperage, or resistance of a copper cable. A good, continuous cable should read at or near 0 ohms. ^e1a008

Tone Generator: Generates a tone on one end of the connector so the wire connected on the other side can be detected. ^e1a009

Fox and Hound (Toner Probe): A tool with two parts. Plug one end into a network jack, then touch the probe to a cable. It alerts you if that cable is the same one plugged into the jack, which identifies which cable you're working with. ^ee8800

Loopback Adapter: Plugs into a port and loops the transmitted signal back to the receiver, so you can test the port or network interface itself. ^e1a00a

Time Domain Reflectometer (TDR): Detects breaks in a cable and identifies where the break is. An optical TDR does the same for fiber. ^e1a00b

Fiber Light Meter: Gets attenuation measurements on fiber optic cable. Can be LED-based for multimode or laser-based for single mode. ^e1a00c

TAP: Connects to a cable and splits or copies packets for use in analysis. ^e1a00d

Spectrum Analyzer: Measures signal strength and frequency. ^e1a00e

### Related Notes

* [[Command-Line Network Tools]]
* [[Copper Cabling]]
* [[Fiber Cabling]]
* [[Layer 1 (Physical Layer)]]
* [[Network Troubleshooting Methodology]]
* [[Network Troubleshooting Software Tools]]
