### Device Hardening

[[#^eec3a4|Device hardening]] makes a device secure by reducing its attack surface: any unnecessary apps, services, or ports are disabled or removed, and antivirus and security software are installed. UEFI, TPM, and HSM are being introduced at the hardware level to help with this.

Hardening techniques:
* Use a standardized baseline
* Use allow/deny lists
* Apply security and group policies
* Restrict CLI access and peripherals
* Check any interfaces that provide connectivity to the LAN or WAN
* Review the services installed and running on clients and servers
* Review the ports being used by applications and services
* Use disk encryption
* Review all accounts on the system
* Remove or block anything unused or unneeded

### End of Life and End of Support

| Term | Means |
| --- | --- |
| [[#^d7749f\|End of life (EOL)]] | The manufacturer no longer sells the product |
| [[#^2c61f9\|End of support (EOS)]] | The manufacturer no longer supports the product, so no more security patches |

Devices should be in life and in support. Consider this as part of hardening.

### Glossary

Device Hardening: Ensures a device has had any unnecessary apps, services, or ports disabled or removed, making it secure by reducing its attack surface. ^eec3a4

End of Life (EOL): The date when a manufacturer will no longer sell a given product. ^d7749f

End of Support (EOS): The last date a manufacturer will support a given product. After this, it no longer receives security patches. ^2c61f9

### Related Notes

* [[ACLs and Security Zones]]
* [[DoS and Switch Attacks]]
* [[Firewalls]]
* [[IoT, OT, and BYOD]]
* [[Lifecycle, Change, and Patch Management]]
* [[Remote Access and Network Service Protocols]]
