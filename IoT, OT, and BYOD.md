### Internet of Things

[[#^3e1e40|IoT]] is the global network of devices with sensors, software, and connectivity, like smart fridges, thermostats, and TVs. Types:
* [[#^39a275|Hub and control system]]: the central point of communication and automation control
* [[#^d2b31c|Smart devices]]: endpoints that connect back to the hub
* [[#^d26691|Wearables]]: devices you wear, like smart watches
* [[#^01b8cc|Sensors]]: measure things like temperature, sound, light, humidity, and heart rate

Securing IoT: track the devices, patch vulnerabilities, test and evaluate them, change default credentials, use encryption protocols, and segment them on their own VLAN or network.

### OT, ICS, and SCADA

[[#^5ecdba|OT]] is technology that interacts with the real world, separate from IT. In OT, availability matters most, and confidentiality isn't stressed as much as in IT.

| System | Scale |
| --- | --- |
| [[#^16ace8\|ICS]] | A single plant or system |
| [[#^411ffe\|DCS]] | Multiple ICSs in a single area |
| [[#^9c8ccf\|SCADA]] | Many ICS and DCS plants across a wide area network |

The parts:
* [[#^62105f|PLC]]: a digital computer that automates industrial equipment
* [[#^e67dba|HMI]]: the panel or software used to control a PLC
* [[#^e1be5f|Fieldbus]]: the protocol that links PLCs together

### Bring Your Own Device

[[#^30e017|BYOD]] introduces new potential threats with each user's device. Two ways to manage it:
* [[#^f034f6|Storage segmentation]]: separates personal and company data
* [[#^f2553e|MDM]]: centralized management of mobile devices. Works on company devices, but may not work for personal ones

### Glossary

Internet of Things (IoT): A global network of devices equipped with sensors, software, and network connectivity that report state and config data. Ex. smart fridges, smart thermostats, and smart TVs. Should be segmented onto their own VLAN or network in business settings, since they can be exploited. ^3e1e40

Hub and Control System: The central point of communication and automation control for many IoT devices. ^39a275

Smart Devices: IoT endpoints that connect back to a central hub or control system to provide automation or function. ^d2b31c

Wearables: IoT devices that can be worn, like smart watches. ^d26691

Sensors: Measure things like temperature, sound, light, humidity, and heart rate. ^01b8cc

Operational Technology (OT): Communications networks designed to implement an ICS. Technology that interacts with the real world rather than focusing on end users. Separate from IT. ^5ecdba

Industrial Control System (ICS): Provides the mechanisms for workflow and process automation by controlling machinery with embedded devices. Covers a single plant or system. ^16ace8

Distributed Control System (DCS): Multiple ICSs connected together in a single area. ^411ffe

Supervisory Control and Data Acquisition (SCADA): A type of ICS used to manage large-scale, multi-site devices and equipment across a geographic region from a host computer. ^9c8ccf

Programmable Logic Controller (PLC): A digital computer used in industrial settings to automate assembly lines, autonomous field operations, robotics, and more. Controlled by an HMI. ^62105f

Human-Machine Interface (HMI): The local panel or computer software used to control a PLC. ^e67dba

Fieldbus: A digital serial data communication protocol used in OT networks to link PLCs. ^e1be5f

Bring Your Own Device (BYOD): Employees using their own devices for work. Each device introduces new potential threats. ^30e017

Storage Segmentation: Creates a clear separation between personal and company data. ^f034f6

Mobile Device Management (MDM): A centralized solution for remotely administering and configuring mobile devices. Can be used on company-provided devices, but may not be possible on personal ones. ^f2553e

### Related Notes

* [[Device Hardening]]
* [[Security Fundamentals]]
* [[Wireless Security]]
