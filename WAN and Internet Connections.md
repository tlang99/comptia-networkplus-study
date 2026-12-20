### Fiber Connections

Fiber internet is classified by how far the fiber runs before switching to copper:

| Type | Fiber runs to | Speed |
| --- | --- | --- |
| [[#^bbf8df\|FTTH]] | The house | Fast |
| [[#^d7a592\|FTTB]] | The building, Ex. the basement, then copper inside | Fast |
| [[#^4386b4\|FTTC]] | The curb | Slow |
| [[#^d4213e\|FTTN]] | The neighborhood, shared by everyone in it | Slow |

### DSL

[[#^52211d|DSL]] is internet over copper phone cable. There are three types:

| Type | Download vs. upload | Notes |
| --- | --- | --- |
| [[#^63e005\|ADSL]] | Different (asymmetric) | Most users download far more than they upload |
| [[#^92f9bf\|SDSL]] | Equal (symmetric) | Works like a T1 |
| [[#^565b3e\|VDSL]] | Download over 50 Mbps, upload over 10 Mbps | Must be within 4,000 ft of the [[#^80d54f\|DSLAM]] |

### Cable

[[#^ebdab1|HFC/DOCSIS]] supports today's high-speed cable internet, using a mix of coax and fiber. Used by cable modems, and always asymmetric: downloads are faster than uploads.

### Satellite

[[#^995f19|Satellite internet]] is available almost anywhere with a clear line of sight to the sky, Ex. HughesNet or Starlink:
* Needs a satellite dish
* Good for remote users, or mobile users on the go
* Slow, expensive, and high latency
* Starlink has much less latency, because its satellites are in low earth orbit instead of geosynchronous orbit, but each covers less range

### Cellular

The "G" in [[#^ff50d2|cellular]] refers to the generation of the technology:

| Generation | Frequency | Speed |
| --- | --- | --- |
| 1G | 30 kHz | 2 Kbps |
| 2G | 1800 MHz | 14.4 – 64 Kbps |
| 3G | 1.6 – 2 GHz | 144 Kbps – 2 Mbps |
| 4G | 2 – 8 GHz | 100 Mbps – 1 Gbps |
| 5G low band | 600 – 850 MHz | 20 – 250 Mbps |
| 5G mid band | 2.5 – 3.7 GHz | 100 – 900 Mbps |
| 5G high band | 25 – 39 GHz | Very fast, in the Gbps |

3G used three technologies:
* [[#^27f090|WCDMA]]: up to 2 Mbps
* [[#^854554|HSPA]]: up to 14.4 Mbps, sometimes called 3.5G
* [[#^3bcdd3|HSPA+]]: up to 50 Mbps, sometimes called 3.75G

Two cellular technologies to compare:
* [[#^903e05|GSM]]: more widely supported across the globe
* [[#^65ebad|CDMA]]: splits up the channel using code division

4G versions:
* [[#^364aee|LTE]]: the first 4G, up to 100 Mbps
* [[#^3d1545|LTE-A]]: 2 to 3 times faster than normal LTE

### Leased Lines and MPLS

* [[#^1f27ac|Leased line]]: fixed, symmetric bandwidth reserved for the subscriber
* [[#^122f29|Dedicated leased line]]: a private, continuous connection between two points
* [[#^96ff65|MPLS]]: a service provider technique that routes traffic using labels

### Microwave and WiMAX

* [[#^79cd11|Microwave]]: radio beams between two fixed locations. Expensive, complex installation, fixed location
* [[#^69481d|WiMAX]]: IEEE 802.16

### Glossary

Fiber to the Home (FTTH): Fiber runs straight to the house. Fast. ^bbf8df

Fiber to the Building (FTTB): Fiber runs to the building, Ex. the basement, and is then routed via copper. Fast. ^d7a592

Fiber to the Curb (FTTC): Fiber runs to the curb. Slow. ^4386b4

Fiber to the Neighborhood (FTTN): The neighborhood shares a fiber connection. Slow. ^d4213e

Digital Subscriber Line (DSL): Internet over copper phone cable. ^52211d

Asymmetric DSL (ADSL): DSL with different download and upload speeds, since most users download far more than they upload. ^63e005

Symmetric DSL (SDSL): DSL with equal upload and download speeds. Works like a T1. ^92f9bf

Very High Bit Rate DSL (VDSL): High-speed DSL, with downloads over 50 Mbps and uploads over 10 Mbps. Must be within 4,000 ft of the DSLAM. ^565b3e

DSL Access Multiplexer (DSLAM): The point of presence owned by the telephone company that DSL connects to. ^80d54f

Hybrid Fiber-Coax (HFC) / DOCSIS: The basis of today's high-speed cable internet access, using a mix of coax and fiber, like a highway. Used for cable modems, and always asymmetric, so downloads are faster than uploads. ^ebdab1

Satellite Internet: Internet access available almost anywhere with a clear line of sight to the sky, using a satellite dish. Good for remote or mobile users, but slow, expensive, and high latency. Starlink's low earth orbit satellites have much less latency, but less range each. ^995f19

Cellular: Internet access over cell networks. The G refers to the generation of the technology. ^ff50d2

WCDMA: A 3G technology used by the UMTS standard. Reaches speeds of up to 2 Mbps. ^27f090

HSPA: An improvement on WCDMA, reaching speeds up to 14.4 Mbps. Sometimes called 3.5G. ^854554

HSPA+: Reaches speeds of up to 50 Mbps. Sometimes called 3.75G. ^3bcdd3

GSM: A cellular technology that takes the voice during a call and converts it to digital data. More widely supported across the globe. ^903e05

CDMA: A cellular technology that uses code division to split up the channel. ^65ebad

4G LTE: The first 4G, reaching speeds up to 100 Mbps. ^364aee

LTE-A: LTE Advanced, 2 to 3 times faster than normal LTE. ^3d1545

Leased Line: A connection with fixed bandwidth and a symmetric data connection, reserved for the subscriber's use. ^1f27ac

Dedicated Leased Line: A continuous connection between two points over copper or fiber. Essentially a private line only for you, with a large range of bandwidth options. Reliable, secure, and expensive. Can be used to create a WAN, which benefits businesses with branches in different areas. ^122f29

Multiprotocol Label Switching (MPLS): A technique service providers use to improve the efficiency and performance of their networks. A label is assigned when a packet enters the network, core routers read the label to decide where to send it, and the label is removed at the egress router. Versatile and multiprotocol, great for QoS, reliable, and redundant. ^96ff65

Microwave: Uses a beam of radio waves to transmit info between two fixed locations. Includes UHF, SHF, and EHF. Common at college campuses. Fast, but limited, since it needs line of sight between antennas. Expensive, with a complex installation, and the location is fixed. ^79cd11

WiMAX: IEEE 802.16. ^69481d

### Related Notes

* [[Cloud Connectivity and Security]]
* [[Fiber Cabling]]
* [[SASE and SSE]]
* [[VPNs]]
