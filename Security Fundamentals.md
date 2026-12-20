### The CIA Triad

| Letter | Means | Example |
| --- | --- | --- |
| [[#^11654b\|Confidentiality]] | Data is kept safe and private | Encryption |
| [[#^0cdb73\|Integrity]] | Data wasn't modified in storage or transit | [[#^4e8c68\|Hashing]] |
| [[#^9533be\|Availability]] | Can I get to it when I want it? | Threatened by DoS/DDoS, ping of death, power outages, and equipment failure |

### Encryption

| Type | Keys | Notes |
| --- | --- | --- |
| [[#^c77e20\|Symmetric]] | Sender and recipient use the same exact key | Much faster than asymmetric. The biggest problem is key management, since distributing the key to large numbers of people is difficult |
| [[#^9b071d\|Asymmetric]] | A key pair: a public key and a private key | [[#^519033\|RSA]] is the most common implementation. [[#^712375\|PKI]] uses it to encrypt info and facilitate key exchange |

How asymmetric works: the sender encrypts the data with the recipient's public key, and it can only be decrypted with the recipient's private key, which only the recipient has. Your public key can be held by others, Ex. e-commerce servers.

### Threats, Vulnerabilities, and Exploits

* [[#^76dd62|Threat]]: a person or event that could negatively impact a valuable resource. Threats can be internal or external
* [[#^c41099|Vulnerability]]: a weakness that might allow a threat to be realized
* [[#^63856b|Exploit]]: code that takes advantage of a vulnerability

A risk is not realized until a threat acts on a vulnerability and exploits it. Keep systems up to date and use antivirus.

Types of vulnerabilities:

| Type | What it is | Example |
| --- | --- | --- |
| [[#^708ecf\|Environmental]] | Undesirable conditions in or around the building containing the hardware | Fire or flood |
| [[#^253cf5\|Physical]] | Undesirable conditions in the building where you operate your network | Unlocked doors or spilled water |
| [[#^297449\|Operational]] | How the network and its systems are run, based on the organization's policies and procedures | |
| [[#^64f4b0\|Technical]] | System-specific conditions that create security weaknesses | [[#^b756ca\|CVEs]] and [[#^d21712\|zero-days]] |

### Glossary

Confidentiality: Data should be kept safe and private, Ex. via encryption. ^11654b

Integrity: Ensures that data was not modified in storage or transit, verifying the original source. Hashing can be used for integrity. ^0cdb73

Hashing: Runs data through an algorithm that turns it into a fixed sequence of characters. If the hash sent matches the hash received, the data has integrity. ^4e8c68

Availability: Measures whether data is available when you want it. Can be compromised by ping of death, DoS and DDoS attacks, power outages, and equipment failure. ^9533be

Symmetric Encryption: The sender and recipient use the same exact key to encrypt and decrypt a message. Much faster than asymmetric. The biggest problem is key management, as distributing the key to large numbers of people is difficult. ^c77e20

Asymmetric Encryption: Uses a key pair of a public key and a private key. The sender encrypts data with the recipient's public key, and it can only be decrypted with the recipient's private key. ^9b071d

RSA: The most common implementation of asymmetric encryption. ^519033

Public Key Infrastructure (PKI): Encrypts info and facilitates key exchange using asymmetric encryption. ^712375

Threat: A person or event that has the potential to impact a valuable resource in a negative way. Internal threats come from inside the organization, intentionally or by accident. External threats include hackers, events, and natural disasters. ^76dd62

Vulnerability: A weakness in a given resource or environment that might allow a threat to be realized. ^c41099

Exploit: A piece of software code that takes advantage of a security flaw or vulnerability. ^63856b

Environmental Vulnerability: Undesirable conditions in or around the building containing the hardware, like a fire or flood. ^708ecf

Physical Vulnerability: Undesirable conditions in the building where you operate your network, like unlocked doors or spilled water. ^253cf5

Operational Vulnerability: Focuses on how the network and its systems are run, from the perspective of the organization's policies and procedures. ^297449

Technical Vulnerability: System-specific conditions that create security weaknesses. Comes in two types: CVEs and zero-days. ^64f4b0

Common Vulnerabilities and Exposures (CVE): A list of publicly disclosed security weaknesses. ^b756ca

Zero-Day: Any weakness in the system design, implementation, or software code that is unknown to anyone at the time. ^d21712

### Related Notes

* [[Authentication Methods]]
* [[Encryption and IPsec]]
* [[Identity and Access Management]]
* [[IoT, OT, and BYOD]]
* [[PKI and Certificates]]
* [[Physical Security and Deception]]
* [[Risk Management and Compliance]]
* [[Social Engineering and Malware]]
