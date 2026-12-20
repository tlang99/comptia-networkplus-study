### Network Performance Monitoring

End-to-end monitoring of the end user experience, done from end users' stations. Four metrics:

| Metric | Meaning |
| --- | --- |
| [[#^d4e5f1\|Latency]] | Time it takes for data to reach its destination, in milliseconds |
| [[#^d4e5f2\|Bandwidth]] | Max rate of data transfer across a network. The theoretical limit |
| [[#^d4e5f3\|Throughput]] | How much data is actually transferred from source to destination. The actual limit |
| [[#^d4e5f4\|Jitter]] | A time delay in sending data packets over a network connection |

Use QoS to prioritize real-time traffic like VoIP so jitter and latency don't hurt it.

### Interface Statistics

An interface is a physical or logical switch port on a router, switch, or firewall.

Dion said there's no need to memorize every counter and its definition. For the exam, know:
* Link state
* Speed and duplex status
* Send and receive traffic stats
* Protocol packet and byte counts
* CRC errors, giants, runts, and encapsulation errors
* You may get a question that shows a photo of a Cisco network info screen to troubleshoot

| Term | Meaning |
| --- | --- |
| Link state | Whether an interface has a cable connected and a valid protocol to communicate with |
| Runt | Ethernet frame smaller than 64 bytes |
| Giant | Ethernet frame larger than 1518 bytes |
| CRC | Packets received that failed the cyclic redundancy check |
| Frame | Packets with a CRC error and a non-integer number of octets received |

Other counters (lower priority):

| Counter | Meaning |
| --- | --- |
| Throttle | The interface failed to buffer incoming packets |
| Overrun | Times the interface couldn't receive traffic because of an insufficient hardware buffer |
| Ignored | Packets the interface ignored because hardware was low on internal buffers |
| Underrun | Times the sender operated faster than the router could handle, causing buffer issues or dropped packets |
| Babble | Frames transmitted that are larger than 1518 bytes. A giant is received, babble is sent |
| Late collision | Collisions that occur after the interface has started transmitting its frame |
| Deferred | Frames transmitted successfully after waiting because the media was busy |
| Output buffer failure | Times a packet was not output from the hold queue because of a shortage of shared memory |
| Output buffer swapped out | Packets stored in main memory when the queue is full |

### Glossary

Latency: A measure of the time it takes for data to reach its destination across a network, reported in milliseconds. High latency slows overall performance and is especially noticeable in streaming video or video conferencing. ^d4e5f1

Bandwidth: The max rate of data transfer across a given network. A theoretical limit. ^d4e5f2

Throughput: The actual measure of how much data is successfully transferred from the source to a destination. The actual limit. ^d4e5f3

Jitter: Occurs when there is a time delay in the sending of data packets over a network connection. Bad for real-time traffic like VoIP. ^d4e5f4

### Related Notes

* [[Logging and SIEM]]
* [[Network Device Commands and Discovery Protocols]]
* [[Packet Capture and Flow Data]]
* [[SNMP and Network Sensors]]
