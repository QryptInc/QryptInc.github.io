+++
menuTitle = "DQKD"
title = "Digital Quantum Key Distribution (DQKD)"
date = 2021-12-14T11:01:08-04:00
weight = 4
disableToc = "true"
+++

Qrypt Digital Quantum Key Distribution (DQKD) delivers quantum-secure symmetric keys between sites over ordinary IP connections, through the standard ETSI GS QKD 014 API. It presents the same ETSI GS QKD 014 interface as a hardware QKD system and needs no dedicated fiber or trusted relay. For ETSI key delivery, each site derives the key locally, so the key itself never crosses the link.

---

## How it works

Each site runs a Key Management Entity (KME). Encryptors, VPN gateways and applications, known in ETSI 014 as Secure Application Entities (SAEs), request keys from the KME at their own site over mutual TLS.

1. An SAE at Site A calls `enc_keys` on its local KME.
2. The KME at Site A shares what Site B needs to rebuild the key with the KME at Site B, over mutual TLS with hybrid post-quantum key exchange. Once Site B has it, Site A's KME returns a key and a key ID.
3. The SAE at Site A passes the key ID to its peer at Site B.
4. The SAE at Site B calls `dec_keys` with that key ID. Its KME derives the matching key with Qrypt's BLAST protocol and returns it.

Each key is returned once and then deleted, and keys that are not collected expire after an hour by default. Entropy comes from Qrypt quantum entropy sources, including the Atlas QRNG in Qrypt appliances, which is NIST SP 800-90B ESV validated (certificate E246).

![DQKD data flow](images/dqkddiagram.svg)

---

## Interface

| Item | Detail |
| --- | --- |
| Standard | ETSI GS QKD 014 |
| Endpoints | `status`, `enc_keys`, `dec_keys` |
| Authentication | Mutual TLS. Each SAE presents a certificate from the customer's own CA that carries its SAE ID and the SAE role, and is registered to its local KME |
| Key format | Base64 key material with a key ID, as defined by ETSI GS QKD 014 |

Firewalls, encryptors and applications that consume keys from an ETSI GS QKD 014 KME can use DQKD once they hold an SAE certificate from the customer's CA with their SAE ID and role.

---

## Deployment

A deployment has a KME at each site, one of which also runs the control plane that manages the cluster, plus access to the BLAST servers that supply entropy. Sites need an HTTPS (TCP 443) route between their KMEs that does not depend on keys from DQKD itself. KMEs run on a Qrypt Quantum Entropy Appliance or AI Appliance, or as virtual machines, and are licensed per KME.

DQKD runs alongside an existing hardware QKD network, or on its own to deliver quantum-secure keys without any QKD hardware.

---

## Get started

Qrypt provides deployment guides to customers. To learn more or arrange a demo, [contact Qrypt](https://www.qrypt.com/contact/).
