+++
menuTitle = "Quantum Entropy Appliance (QEA)"
title = "Quantum Entropy Appliance (QEA)"
aliases = ["/eaas/appliance/"]
date = 2024-09-23T19:11:17-04:00
weight = 1
disableToc = "true"
+++

The Quantum Entropy Appliance (QEA) puts Qrypt quantum entropy inside an organization's own data center. The 1U appliance is built around the Qrypt Atlas card, developed with Oak Ridge National Laboratory, and runs without any outside network connection, including on air-gapped networks.

---

## How it works

Four quantum entropy sources are combined with XOR and monitored continuously while the appliance runs. A source that fails its health checks is cut off until its output passes again, and repeated health test failures power the card down. Entropy is validated in operation, not only at the factory.

---

## At a glance

| Item | Detail |
| --- | --- |
| Form factor | 1U rack-mount appliance. An embedded QRNG module is available for OEM integration |
| Output | 1.575 Gbps of conditioned entropy, 3.5M+ AES-256 keys per second |
| Interfaces | REST, PKCS#11 and UDP streaming, plus a management console |
| Validation | NIST SP 800-90B ESV validated (certificate E246), FIPS 140-3 compliant chassis |
| Deployment | In the customer's own data center, with no external network access required |

---

## Common uses

- Seeding HSMs and kernel entropy pools
- Post-quantum key generation
- OT and SCADA environments
- Air-gapped networks and critical infrastructure

The REST interface uses the same request format as [Entropy as a Service]({{< ref "/eaas" >}}), so applications can move between cloud and on-prem entropy with minimal change.

---

## Get started

Deployment guides and API documentation are provided with the appliance. To learn more or arrange a demo, [contact Qrypt](https://www.qrypt.com/contact/).
