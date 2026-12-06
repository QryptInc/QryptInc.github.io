+++
menuTitle = "Entropy as a Service (EaaS)"
title = "Entropy as a Service (EaaS)"
date = 2021-10-07T11:14:08-04:00
weight = 2
disableToc = "true"
+++

Qrypt Entropy as a Service (EaaS) delivers quantum randomness on demand, at scale, from Qrypt's cloud. The entropy comes from quantum sources at Oak Ridge and Los Alamos national laboratories and is NIST SP 800-90B ESV validated. A single HTTPS call returns entropy ready to seed keys, nonces, DRBGs, HSMs or a host entropy pool, with no appliance required.

### Get a free account

The free tier is the fastest way to start. [Create a free account](https://portal.qrypt.com/) in the Qrypt Portal to get an API key, with no credit card required.

### Related tools

1. [RNG Tools]({{< ref "/eaas/rngd" >}}) injects Qrypt quantum entropy into system devices such as `/dev/random`.
2. [Qseed]({{< ref "/eaas/pkcs11" >}}) injects Qrypt quantum entropy into PKCS#11 HSMs as seed random.

---

## Endpoint

| Item | Value |
| --- | --- |
| Method | `POST` |
| URL | `https://eaas-aws.qrypt.com/api/v1/entropy` |
| Auth header | `X-API-Key` |
| Content type | `application/json` |
| Transport | HTTPS, TLS 1.3 |

An API key carries the same weight as a password. Keep it in an environment variable or a secrets manager and keep it out of source control.

---

## Request body

```json
{
  "block_size": 32,
  "block_count": 5
}
```

| Field | Type | Range | Meaning |
| --- | --- | --- | --- |
| `block_size` | integer | 1 to 1024 | Bytes per block |
| `block_count` | integer | 1 to 512 | Number of blocks returned. Defaults to 1 |

The example above returns five 32 byte (256 bit) blocks, enough to seed five AES-256 keys. Setting `block_size` to 1024 makes `block_count` the number of KiB requested, up to 512 KiB per call.

### Common block sizes

| Use | `block_size` | Bits per block |
| --- | --- | --- |
| AES-128 seed | 16 | 128 |
| AES-256 seed or CSPRNG seeding | 32 | 256 |
| 512 bit seed | 64 | 512 |
| Bulk entropy | 1024 | 8192 |

---

## Response

A successful call returns `200` with a JSON body. Each element of the `entropy` array is one block, base64 encoded (RFC 4648).

```json
{
  "entropy": [
    "q8Zt3v...base64...",
    "Hk29Lw...base64..."
  ]
}
```

Each element decodes to `block_size` raw bytes.

---

## Examples

### curl

```bash
export QRYPT_API_KEY="<qrypt-api-key>"

curl --tlsv1.3 --location 'https://eaas-aws.qrypt.com/api/v1/entropy' \
  --header 'Content-Type: application/json' \
  --header "X-API-Key: ${QRYPT_API_KEY}" \
  --data '{"block_size": 32, "block_count": 5}'
```

### Polling loop (bash)

Fetches a batch every 30 seconds and prints a timestamp between calls.

```bash
#!/bin/bash
: "${QRYPT_API_KEY:?Set QRYPT_API_KEY first}"

while true; do
  curl -s --tlsv1.3 --location 'https://eaas-aws.qrypt.com/api/v1/entropy' \
    --header 'Content-Type: application/json' \
    --header "X-API-Key: ${QRYPT_API_KEY}" \
    --data '{"block_size": 1024, "block_count": 10}'
  echo ""
  echo "----- $(date) -----"
  sleep 30
done
```

### Python

```python
import base64
import os
import requests

URL = "https://eaas-aws.qrypt.com/api/v1/entropy"

resp = requests.post(
    URL,
    headers={
        "Content-Type": "application/json",
        "X-API-Key": os.environ["QRYPT_API_KEY"],
    },
    json={"block_size": 32, "block_count": 5},
    timeout=10,
)
resp.raise_for_status()

seeds = [base64.b64decode(b) for b in resp.json()["entropy"]]
print(f"Received {len(seeds)} seeds of {len(seeds[0])} bytes each")
```

---

## Status codes

| Code | Meaning | Action |
| --- | --- | --- |
| 200 | Entropy returned | Decode and use |
| 400 | Malformed body or out of range values | Check `block_size` and `block_count` |
| 403 | API key missing, invalid or revoked | Check the `X-API-Key` header and the key status |
| 429 | Rate limit reached | Back off and retry |
| 503 | Entropy supply temporarily unavailable | Retry after a short delay |
| 5xx | Server error | Retry with backoff, then contact Qrypt support |

---

## Limits

Requests are rate limited to 30 per 10 seconds per key. Each call returns at most 512 blocks.

---

## Best practice

**Fetch in batches.** One larger request is far more efficient than many small ones. A client that pulls a batch and draws keys from it locally makes far fewer calls than one that requests a single key per call. Set `block_count` to cover a working period, then refill.

**Back off on 429 and 503.** Exponential backoff with jitter works far better than tight retry loops.

**Keep keys out of code.** Read the key from the environment or a secrets manager, and rotate keys on a schedule.

**Hold entropy in memory only.** Raw entropy does not belong in logs or on disk.
