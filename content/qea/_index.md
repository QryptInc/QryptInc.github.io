+++
menuTitle = "Quantum Entropy Appliance (QEA)"
title = "Quantum Entropy Appliance (QEA)"
aliases = ["/eaas/appliance/"]
date = 2024-09-23T19:11:17-04:00
weight = 1
disableToc = "true"
+++

The Quantum Entropy Appliance (QEA) puts Qrypt quantum entropy inside an organization's own data center. The rack-mount appliance is built around the Qrypt Atlas card, based on technology licensed from Oak Ridge National Laboratory, and runs without any outside network connection, including on air-gapped networks.

---

## How it works

Each Atlas card measures quantum noise from two sets of noise sources, takes the difference of their photodiode signals and passes the result through a universal-hash extractor. Output is health tested continuously while the appliance runs, and if a test fails, output is suspended until the source passes again. Entropy is validated in operation, not only at the factory.

---

## At a glance

| Item | Detail |
| --- | --- |
| Form factor | Rack-mount, 1U or 2U depending on configuration |
| Output | 1.575 Gbps of conditioned entropy, 3.5M+ AES-256 keys per second |
| Interfaces | REST API over HTTPS, UDP entropy streaming and HSM seeding over PKCS#11 (Qseed), plus a web management console |
| Validation | NIST SP 800-90B ESV validated (certificate E246) |
| Deployment | In the customer's own data center, with no external network access required |

Licensing and software updates are delivered as files, so the appliance never needs to reach the internet. License expiry is checked against the appliance clock, so the appliance should use a time source on the customer's network.

---

## Common uses

- Seeding HSMs
- Post-quantum key generation
- OT and SCADA environments
- Air-gapped networks and critical infrastructure

The REST API uses the same request and response format as [Entropy as a Service]({{< ref "/eaas" >}}). Only the URL and authentication change, with API keys issued from the appliance's own console, and the appliance requires `block_count` on every request.

---

## Get started

Deployment guides and API documentation are provided with the appliance. To learn more or arrange a demo, [contact Qrypt](https://www.qrypt.com/contact/).
