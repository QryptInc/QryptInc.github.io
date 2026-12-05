+++
title = "Home"
date = 2021-10-07T14:05:15-04:00
weight = 5
disableToc = "true"
chapter = false
+++

# Qrypt Documentation

Qrypt documentation is written by developers for developers. The goal is to make it as easy as possible to use Qrypt to secure applications and infrastructure.

The documentation is hosted on GitHub Pages, and anyone is welcome to suggest changes or open an issue in the [GitHub repo](https://github.com/QryptInc/QryptInc.github.io).

## Products

### [Quantum Entropy Appliance (QEA)](qea/)

An on-prem server equipped with Qrypt quantum random number generator cards. It exposes a REST API that clients on the same network call to retrieve quantum entropy, with no external network access required.

### [Entropy as a Service (EaaS)](eaas/)

Quantum entropy from Qrypt's cloud over a single HTTPS call. The service draws on multiple quantum random number generators (QRNGs) developed with national and international research labs.

### [NVIDIA Quantum Secure Gateway](nvidia/)

A strongSwan IPsec plug-in that adds BLAST and post-quantum key exchanges to IKEv2 on NVIDIA BlueField-3 DPUs.

### [Digital Quantum Key Distribution (DQKD)](dqkd/)

Key distribution between sites over the public internet using the BLAST protocol and an ETSI GS QKD 014 API.

### [Key Generation](sdk/)

The BLAST SDK generates identical keys at multiple endpoints, so encryption keys are never distributed. It brings post-quantum security to applications and services without requiring expertise in post-quantum cryptography.
