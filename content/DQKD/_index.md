+++
menuTitle = "DQKD"
title = "Digital Quantum Key Distribution (DQKD)"
date = 2021-12-14T11:01:08-04:00
weight = 4
disableToc = "true"
+++

Qrypt Digital Quantum Key Distribution (DQKD) delivers quantum-secure symmetric keys between sites over ordinary networks, through the standard ETSI GS QKD 014 API. To firewalls, encryptors and applications, it looks exactly like a hardware QKD system. It needs no dedicated fiber or trusted relay, has no distance limit, and the key itself never crosses the link.

---

## How it works

Each site runs a Key Management Entity (KME). Encryptors, VPN gateways and applications, known in ETSI 014 as Secure Application Entities (SAEs), request keys from the KME at their own site over mutual TLS.

1. An SAE at Site A calls `enc_keys` on its local KME and receives a key and a key ID right away.
2. The two KMEs share what Site B needs to rebuild the key, over mutual TLS with hybrid post-quantum key exchange. The key itself never crosses the link.
3. The SAE at Site A passes the key ID to its peer at Site B.
4. The SAE at Site B calls `dec_keys` with that key ID. Its KME derives the matching key with Qrypt's BLAST protocol and returns it.

Keys are short-lived and single-use, and each one is returned once to the SAE it belongs to. They draw on Qrypt quantum entropy from a NIST SP 800-90B ESV validated source (certificate E246).

![DQKD data flow](images/dqkddiagram.svg)

---

## Interface

| Item | Detail |
| --- | --- |
| Standard | ETSI GS QKD 014 |
| Endpoints | `status`, `enc_keys`, `dec_keys` |
| Authentication | Mutual TLS. Each SAE presents a certificate from the customer's own CA and is registered to its local KME |
| Key format | Base64 key material with a key ID, as defined by ETSI GS QKD 014 |

Any firewall, encryptor or application that already consumes keys from an ETSI 014 KME can use DQKD without changes on the client side.

---

## Deployment

DQKD is software. A KME runs as a virtual machine or container, on-prem or in the cloud, or on a Qrypt Quantum Entropy Appliance or AI Appliance. A deployment starts with two sites, one KME at each, connected over any TCP/IP path.

DQKD works alongside an existing hardware QKD network to extend its reach, or on its own to deliver quantum-secure keys without any QKD hardware.

---

## Get started

Qrypt provides deployment guides to customers. To learn more or arrange a demo, [contact Qrypt](https://www.qrypt.com/contact/).
