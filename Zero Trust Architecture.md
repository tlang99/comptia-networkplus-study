### Zero Trust Architecture

[[#^483ae2|Zero trust]] means trust nothing and verify everything. Every device, user, and transaction is verified, no matter where it comes from. It protects systems and data using encryption, secure protocols, data-level authentication, and host-based protections.

Zero trust uses two planes:

**[[#^e9e5e9|Control plane]]**: defines, manages, and enforces access policies. Its elements:
* [[#^05214d|Adaptive identity]]: real-time validation based on the user's behavior, device, and location
* [[#^ec421d|Threat scope reduction]]: limits users to work-related access
* [[#^032674|Policy-driven access control]]: access policies based on roles and responsibilities
* [[#^16c195|Secured zones]]: isolated environments for sensitive data

**[[#^f683e4|Data plane]]**: carries out what the control plane sets. Its elements:
* [[#^e754a0|Subject/system]]: the person or thing trying to get access
* [[#^a60df5|Policy engine]]: checks the request against the policies
* [[#^32ec4a|Policy administrator]]: establishes and manages the policies
* [[#^bd5177|Policy enforcement point]]: where the access decision is carried out

### Glossary

Zero Trust: Demands verification for every device, user, and transaction within the network, regardless of its origin. Assumes no user or entity is trusted by default. Used to secure the corporate network and data. ^483ae2

Control Plane: The framework and set of components used to define, manage, and enforce the policies for user and system access. ^e9e5e9

Adaptive Identity: Relies on real-time validation that takes into account the user's behavior, device, location, etc. ^05214d

Threat Scope Reduction: Limits users' access to only what they need for work-related tasks. ^ec421d

Policy-Driven Access Control: Developing, managing, and enforcing user access policies based on roles and responsibilities. ^032674

Secured Zones: Isolated environments within a network for sensitive data. ^16c195

Data Plane: Ensures the policies set by the control plane are properly executed. ^f683e4

Subject/System: The individual or entity attempting to gain access. ^e754a0

Policy Engine: Cross-references the access request with its predefined policies. ^a60df5

Policy Administrator: Establishes and manages the access policies. ^32ec4a

Policy Enforcement Point: Where access decisions are executed. ^bd5177

### Related Notes

* [[ACLs and Security Zones]]
* [[Authentication Methods]]
* [[Identity and Access Management]]
* [[SASE and SSE]]
