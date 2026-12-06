+++
menuTitle = "FAQs"
title = "Frequently Asked Questions"
date = 2021-10-07T14:05:15-04:00
weight = 80
disableToc = "true"
+++

**How can an API key be created?**

Sign up for a free account in the [Qrypt Portal](https://portal.qrypt.com/). API keys are created and managed there, with no credit card required.

---

**How should an API key be stored?**

Treat an API key like a password. Keep it in an environment variable or a secrets manager, out of source code and logs, and rotate it on a schedule.

---

**What if an API key is lost or exposed?**

Delete or disable it on the API Keys page in the Qrypt Portal, then create a new one. Keys are shown only once, when they are created.

---

**What happens when the free tier quota is reached?**

Entropy requests return a 429 error until the quota resets. The Usage page in the Qrypt Portal shows current usage and limits.

---

**How can higher limits be arranged?**

Email sales@qrypt.com about plans with higher limits.

---

**How is quantum entropy different from rand, urand and other pseudorandom number generators?**

Pseudorandom number generators produce sequences from a deterministic algorithm and a seed, so the output is only as unpredictable as the seed. Qrypt quantum random number generators measure optical shot noise, a quantum effect that is unpredictable by the laws of physics, to produce truly random data.

---

**How can a Qrypt account be deleted?**

To delete an account, email support@qrypt.com.
