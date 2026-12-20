### Public Key Infrastructure

[[#^887e6d|PKI]] is an entire system based on asymmetric encryption. It creates the public and private key pairs and manages the keys and certificates used for secure data transfer, authentication, and encrypted communications.
* [[#^291cc5|Public key cryptography]]: the encryption and decryption process
* [[#^2389fb|Certificate authority (CA)]]: the trusted third party that issues certificates
* [[#^779869|Registration authority (RA)]]: collects the user's identifying info and forwards the request to the CA
* [[#^77ecbd|CSR]]: the encoded request for a certificate
* [[#^85be60|CRL]]: the list of revoked certificates
* [[#^d4f162|Key escrow]]: keys stored securely with a third party
* [[#^4484bc|Key recovery agent]]: software that restores a lost or corrupted key

### Digital Certificates

A [[#^e8bf6b|digital certificate]] binds a public key to a user's identity. Each one is validated through a [[#^134210|root of trust]].

| Type | What it does |
| --- | --- |
| [[#^1ffa09\|Wildcard]] | Valid on all subdomains |
| [[#^b95b47\|SAN]] | Lists additional domains and IP addresses it covers |
| [[#^e2f3a6\|Single-sided]] | Only the server is validated |
| [[#^16bc7c\|Dual-sided]] | Both the server and the user are validated |
| [[#^fe7490\|Self-signed]] | Signed by its own owner, so less trusted |
| [[#^89f0fe\|Third-party]] | Signed by a trusted CA |

### Glossary

Public Key Infrastructure (PKI): An entire system of hardware, software, policies, procedures, and people based on asymmetric encryption. Creates the public and private key pairs used in encryption and decryption, and manages the digital keys and certificates that enable secure data transfer, authentication, and encrypted communications over a network. ^887e6d

Public Key Cryptography: The encryption and decryption process. ^291cc5

Certificate Authority (CA): A trusted third party that issues digital certificates and maintains the level of trust between all the certificate authorities around the world. ^2389fb

Registration Authority (RA): Requests identifying info from the user and forwards the certificate request up to the CA to create the digital certificate. ^779869

Certificate Signing Request (CSR): A block of encoded text containing info about the entity requesting the certificate. ^77ecbd

Certificate Revocation List (CRL): An online list of certificates the authority has revoked. ^85be60

Key Escrow: Cryptographic keys, Ex. a secure copy of a user's private key, are stored in a secure third-party location, called an escrow. ^d4f162

Key Recovery Agent: Specialized software that restores a lost or corrupted key. ^4484bc

Digital Certificate: A digitally signed electronic document that binds a public key to a user's identity. ^e8bf6b

Root of Trust: Each certificate is validated using the concept of a root of trust, or chain of trust. ^134210

Wildcard Certificate: Can be used on all subdomains and still display as valid. ^1ffa09

Subject Alternative Name (SAN): A certificate field that specifies what additional domains and IP addresses are supported. ^b95b47

Single-Sided Certificate: Only requires the server to be validated. ^e2f3a6

Dual-Sided Certificate: Requires both the server and the user to be validated. ^16bc7c

Self-Signed Certificate: A digital certificate signed by the same entity whose identity it certifies. Doesn't offer the same level of trust, since there's no trusted third party. ^fe7490

Third-Party Certificate: Issued and signed by a trusted CA. ^89f0fe

### Related Notes

* [[Authentication Methods]]
* [[Encryption and IPsec]]
* [[Security Fundamentals]]
