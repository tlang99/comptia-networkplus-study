### Subnetting

[[#^630dfc|Subnetting]] divides a larger network into smaller ones. The formulas:
* Number of subnets: 2^s, where s is the number of bits borrowed from the host portion
* Assignable IP addresses: 2^h − 2, where h is the total number of host bits. The minus two is for the network ID (the first IP) and the broadcast ID (the last IP), since neither can be assigned to a host.
* Block size: 256 − the octet of the subnet mask that isn't 255 or 0. This is the [[#^1fb2cd|magic number]].

[[#^3edb4f|VLSM]] allows subnets of different sizes on the same network.

### Computer Mathematics

Computers work with IP addresses in [[#^6e99b5|base-2 (binary)]]. Ex. counting in binary: 0, 1, 10, 11, 100, 101.

### VLSM Chart

| CIDR | Subnets | IPs | Mask |
| --- | --- | --- | --- |
| /24 | 1 | 256 | .0 |
| /25 | 2 | 128 | .128 |
| /26 | 4 | 64 | .192 |
| /27 | 8 | 32 | .224 |
| /28 | 16 | 16 | .240 |
| /29 | 32 | 8 | .248 |
| /30 | 64 | 4 | .252 |

Subnets = how many subnets a /24 splits into. IPs = addresses in each subnet, which is also the block size. Usable IPs = IPs − 2 (network ID and broadcast).

Building it from memory on the whiteboard: start with /24 = 256.
* IPs: halve each row going down: 256, 128, 64, 32, 16, 8, 4
* Subnets: the same numbers going up, starting at 1: 1, 2, 4, 8, 16, 32, 64
* Mask: add the next IPs number to the previous mask: 128, +64 = 192, +32 = 224, +16 = 240, +8 = 248, +4 = 252
* Check: Subnets × IPs should always equal 256

### Magic Number Method

A shortcut for finding a host's network address, broadcast address, and usable range without binary. The magic number is the same as the block size.

1. Find the interesting octet: the octet of the subnet mask that isn't 255 or 0.
2. Find the magic number: 256 − the interesting octet.
3. Find the network address: count up by the magic number in that octet, and stop at the last multiple that isn't bigger than the host's number. Every octet after it is 0.
4. Find the broadcast address: the next multiple − 1. Every octet after it is 255.
5. Usable range = network + 1 through broadcast − 1. Usable hosts = magic number − 2 (when the interesting octet is the last one).

Ex. 10.0.5.200 /27
* Mask: 255.255.255.224, so the interesting octet is the 4th
* Magic number: 256 − 224 = 32
* Count by 32: 0, 32, 64, 96, 128, 160, 192, 224. 192 is the last one not bigger than 200
* Network: 10.0.5.192
* Broadcast: 224 − 1 = 10.0.5.223
* Usable range: 10.0.5.193 – 10.0.5.222, 30 hosts

It also works when the interesting octet isn't the last one. Ex. 172.16.37.10 /20
* Mask: 255.255.240.0, so the interesting octet is the 3rd
* Magic number: 256 − 240 = 16
* Count by 16 in the 3rd octet: 0, 16, 32, 48. 32 is the last one not bigger than 37
* Network: 172.16.32.0
* Broadcast: 48 − 1 = 47 in the 3rd octet, 255 after it = 172.16.47.255
* Usable range: 172.16.32.1 – 172.16.47.254

### Chunk Shortcut

Counting by the block size from 0 takes a while. Instead, split 0–255 into four chunks of 64 and start from the chunk your number is in:

| If the number is... | Chunk starts at |
| --- | --- |
| 0 – 63 | 0 |
| 64 – 127 | 64 |
| 128 – 191 | 128 |
| 192 – 255 | 192 |

Then split the chunk based on the CIDR:
* /26: the whole chunk is one subnet, no math
* /27: two subnets, at the chunk start and chunk start + 32
* /28: four subnets, at chunk start, +16, +32, +48

Ex. 192.168.1.77 /27
* 77 is in the 64 chunk
* 64 + 32 = 96, which is past 77, so the network is .64
* Broadcast: 96 − 1 = .95
* Usable range: .65 – .94

Ex. 10.10.10.147 /28
* 147 is in the 128 chunk
* 128 + 16 = 144, 144 + 16 = 160, which is past 147, so the network is .144
* Broadcast: 160 − 1 = .159
* Usable range: .145 – .158

### VLSM Planning

To split one block into subnets of different sizes:
1. Sort the needs largest to smallest. Always place the largest first, since a subnet must start on a multiple of its own block size.
2. For each one, pick the smallest CIDR whose usable hosts (IPs − 2) fit.
3. Place them in order, starting at .0. Each subnet starts at the previous broadcast + 1.

You can use a bigger subnet (smaller CIDR number) as long as it fits inside the block you were given. Ex. a /25 fits inside a /24, but a /23 doesn't.

Ex. 172.16.5.0 /24 needs Dev 12 hosts, Marketing 100 hosts, Support 25 hosts. Sorted: Marketing, Support, Dev.

| Subnet | CIDR | Network | Broadcast |
| --- | --- | --- | --- |
| Marketing (100) | /25 | .0 | .127 |
| Support (25) | /27 | .128 | .159 |
| Dev (12) | /28 | .160 | .175 |

A WAN link between two routers only needs 2 hosts, so it's a /30.

### Glossary

Subnetting: Taking a larger network and subdividing it into smaller portions. ^630dfc

Variable-Length Subnet Mask (VLSM): Allows subnets of various sizes to be used, and requires a protocol that supports it. ^3edb4f

Base-2 (Binary): The number system computers use for IP addresses, made of only 0s and 1s. ^6e99b5

Magic Number: 256 − the interesting octet of the subnet mask. The same as the block size. ^1fb2cd

### Related Notes

* [[IPv4 Addressing]]
* [[IPv6 Addressing]]
