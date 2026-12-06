+++
title = "Qseed"
weight = 40
+++

This page covers the [Qseed](https://github.com/QryptInc/qseed) application architecture that downloads quantum entropy from Qrypt's entropy service and injects it into a PKCS#11 compliant HSM (Hardware Security Modules) as seed random.

This integration requires an access token. To request one, {{< externalLink link="https://www.qrypt.com/contact/" text="contact Qrypt" >}}.

## Technology Value

Many HSMs rely on non-quantum entropy sources. The PKCS#11 C_SeedRandom function lets Qseed add Qrypt quantum entropy to any compliant HSM, so the keys it generates are seeded from quantum entropy.

## Overview

{{< figure src="images/inject-seedrandom.png" >}}

There are four components to the architecture diagram above.

1. **Qrypt Services**: Qrypt's entropy service that can provide quantum entropy via a REST API.
2. **Qseed Application**: Application that periodically retrieves entropy from Qrypt's entropy service and injects it into an HSM via a PKCS#11 Cryptoki interface (C_SeedRandom).
3. **Cryptoki Library**: A library that the HSM vendor provides that implements the PKCS#11 Cryptoki interface for their device.
4. **HSM**: Cryptographic hardware or software device.

## Installing Qseed Application

The Qseed application and steps to install it are in the [Qseed GitHub repo](https://github.com/QryptInc/qseed).

## Qseed FAQs

**How can entropy be injected into multiple HSM partitions?**

The Qseed application can only inject entropy into a single partition. To seed multiple partitions, start multiple instances of the Qseed application.

**What is the recommended amount of entropy to inject into the HSM?**

The Qseed application injects 48 bytes by default. This is recommended for Thales Network Luna 7 HSMs.

**Why is more entropy downloaded than injected?**

Qrypt's entropy service supports entropy download at the granularity of KiBs. Extra downloaded entropy is discarded by the Qseed application.

**How does Qseed authenticate with the HSM partition using the Security Officer (SO) PIN?**

The Qseed application only supports Crypto User PINs. Create a Crypto User PIN for the Qseed application.

## References

More information about the PKCS#11 Cryptoki interface can be found at [Oasis PKCS#11 Specification](https://docs.oasis-open.org/pkcs11/pkcs11-base/v2.40/os/pkcs11-base-v2.40-os.html).
