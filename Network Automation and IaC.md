### Infrastructure as Code (IaC)

[[#^e5f6a1|Infrastructure as Code (IaC)]] manages and provisions infrastructure through code instead of manual processes. It uses scripted automation and orchestration.

* Scripting lets you perform a series of actions in a particular order or sequence
* Scripts can be reused to set up systems quickly and without errors
* [[#^e5f6a2|Security templates and policies]] are config files applied to the devices being deployed in the environment

### Orchestration and Snowflake Systems

[[#^e5f6a3|Orchestration]] is the process of arranging or coordinating the installation and configuration of multiple systems.

A [[#^e5f6a4|snowflake system]] is any system that differs from the standard config template used with the organization's IaC. Snowflakes are one-offs and cause issues, so they should be eliminated.

### When to Orchestrate and Automate

Consider these before implementing:
* Complexity
* Cost
* Single points of failure
* Technical debt
* Ongoing supportability

Guidelines:
* Automate tasks that are easily repeatable and needed often
* Be careful of technical debt
* Always have a manual plan or some redundancy in case the automation fails
* Automation can cost a lot upfront but pays for itself later

### Benefits of Automation and Orchestration

* Increased efficiency and time savings
* Enforcing baselines
* Implementing standard infrastructure configs
* Scaling in a secure manner
* Increased employee retention
* Faster reaction times
* Acts as a workforce multiplier

### Playbooks and SOAR

* [[#^e5f6a5|Playbook]]: a checklist of actions to detect and respond to a specific type of incident
* [[#^e5f6a6|SOAR]]: facilitates incident response, threat hunting, and security configs

### Upgrades and Compliance

Automation is used to keep devices updated and compliant. Tools named in the course:
* Chef
* Puppet
* Cisco DNA Center

Benefits: efficient, accurate, reliable, saves time and money, and more secure.

### Integrations and APIs

Integrations and APIs are the fundamental elements of automation.

* [[#^e5f6a7|Integration]]: combines different subsystems or components into one so they can function together
* [[#^e5f6a8|API]]: a set of rules and protocols used for building and integrating application software
* APIs use REST or SOAP to communicate

| Style | Notes |
| --- | --- |
| [[#^e5f6a9\|REST]] | Architecture style using standard HTTP methods and status codes, uniform resource identifiers, and MIME types |
| [[#^e5f6b1\|SOAP]] | Defines a strict standard. More secure. Uses XML |

### Glossary

Infrastructure as Code (IaC): Managing and provisioning infrastructure via code rather than manual processes. Uses scripted automation and orchestration. ^e5f6a1

Security Templates and Policies: A series of config files that are applied to the different devices being deployed in the environment. ^e5f6a2

Orchestration: The process of arranging or coordinating the installation and configuration of multiple systems. ^e5f6a3

Snowflake System: Any system that is different from the standard config template used with the organization's IaC architecture. Snowflakes are one-offs that cause issues and should be eliminated. ^e5f6a4

Playbook: A checklist of actions to be performed to detect and respond to a specific type of incident. ^e5f6a5

Security Orchestration, Automation, and Response (SOAR): A system that facilitates incident response, threat hunting, and security configurations. ^e5f6a6

Integration: Combines different subsystems or components into one so they can function together. ^e5f6a7

Application Programming Interface (API): A set of rules and protocols used for building and integrating application software. ^e5f6a8

Representational State Transfer (REST): An architecture style that uses standard HTTP methods and status codes, uniform resource identifiers, and MIME types. ^e5f6a9

Simple Object Access Protocol (SOAP): Defines a strict standard, is more secure, and uses XML. ^e5f6b1

### Related Notes

* [[Cloud Concepts]]
* [[Lifecycle, Change, and Patch Management]]
* [[Logging and SIEM]]
* [[Software-Defined Networking]]
