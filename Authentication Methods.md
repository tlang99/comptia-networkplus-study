### Authentication Methods

[[#^903ca8|Authentication]] determines whether someone or something is who they claim to be.

| Method | What it is | Port |
| --- | --- | --- |
| [[#^4a77f2\|Local]] | Username and password on a computer's local account | |
| [[#^51d1cf\|LDAP]] | Centralized directory info, over the network | 389, or 636 for LDAPS |
| [[#^b8f3ff\|Active Directory]] | Microsoft's version of LDAP | |
| [[#^926d57\|Kerberos]] | Authentication and authorization in a Windows domain. Mutual authentication | 88 |
| [[#^3e5cbb\|SSO]] | One login for everything | |
| [[#^f9e9f3\|SAML]] | XML format for exchanging authentication info | |
| [[#^a6ea97\|RADIUS]] | Centralized authentication for dial-up, VPN, and wireless. Works with 802.1X and EAP. Uses UDP | 1812, 1813 |
| [[#^5cc0e3\|TACACS+]] | Cisco's alternative to RADIUS. Supports all protocols | |
| [[#^efc1b0\|TOTP]] | A temporary code that's only valid for a short time | |

### Glossary

Authentication: The process of determining whether someone or something is who they claim to be. ^903ca8

Local Authentication: Using your username and password on a computer with a local account. ^4a77f2

Lightweight Directory Access Protocol (LDAP): A database used to centralize information about the clients and objects on the network. Similar to local authentication, but happens over the network. Uses port 389, or 636 for LDAP Secure. ^51d1cf

Active Directory (AD): Organizes and manages everything on the network, including clients, servers, devices, and users. Essentially Microsoft's version of LDAP. ^b8f3ff

Kerberos: An authentication protocol focused on authentication and authorization within a Windows domain environment. Provides two-way (mutual) authentication. Uses port 88 to receive service login credentials. If the domain controller goes down, the ticket granting service goes down. ^926d57

Single Sign-On (SSO): One strong password, or MFA, is used to log in everywhere. If the credentials are compromised, an attacker can access everything. ^3e5cbb

Security Assertion Markup Language (SAML): An XML-based data format used to exchange authentication info between a client and a service. Has three components: the service provider, the user agent, and the identity provider. ^f9e9f3

Remote Authentication Dial-In User Service (RADIUS): Provides centralized administration of dial-up, VPN, and wireless authentication, so it can be used with 802.1X and the Extensible Authentication Protocol (EAP). Uses UDP on ports 1812 and 1813, except for rare proprietary versions, which may use 1645 and 1646. ^a6ea97

Terminal Access Controller Access-Control System Plus (TACACS+): Developed by Cisco, and can act as the authenticator in an 802.1X network. Supports all protocols, unlike RADIUS. Requires all Cisco devices. ^5cc0e3

Time-Based One-Time Password (TOTP): Generates a temporary, dynamic token that's only valid for a short period of time. Used by Google Authenticator and Microsoft Authenticator. ^efc1b0

### Related Notes

* [[Identity and Access Management]]
* [[PKI and Certificates]]
* [[Security Fundamentals]]
* [[VPNs]]
* [[Wireless Security]]
* [[Zero Trust Architecture]]
