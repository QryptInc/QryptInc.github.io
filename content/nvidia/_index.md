+++
menuTitle = "AI Appliance (NVIDIA BlueField-3)"
title = "AI Appliance with NVIDIA BlueField-3"
date = 2024-10-22T20:33:59-04:00
aliases = ["/sdk/nvidia/"]
weight = 3
disableToc = "true"
+++

The Qrypt AI Appliance secures IPsec tunnels on NVIDIA BlueField-3 DPUs with BLAST, Qrypt's quantum key exchange. BLAST is additive under RFC 9370, alongside ECDH and ML-KEM in IKEv2, so tunnel keys never depend on a single algorithm.

---

## How it works

When an IPsec tunnel comes up, IKEv2 runs several key exchanges in sequence under RFC 9370. strongSwan provides the classical ECDH and post-quantum ML-KEM exchanges, and the Qrypt plug-in adds BLAST. With BLAST, both ends derive the same key from Qrypt quantum entropy, so the key itself never crosses the link. The keys from every exchange are combined, and the BlueField-3 DPU carries out the IPsec encryption in hardware.

---

## At a glance

| Item | Detail |
| --- | --- |
| Platform | NVIDIA BlueField-3 DPU |
| Key exchange | ECDH, ML-KEM-1024 (FIPS 203) and BLAST, combined under RFC 9370 |
| IPsec | strongSwan with the Qrypt BLAST plug-in, IKEv2 |
| Data path | IPsec encryption offloaded to the DPU |

---

## Get started

Deployment guides are provided with the appliance. To learn more or arrange a demo, [contact Qrypt](https://www.qrypt.com/contact/).
