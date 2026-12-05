+++
menuTitle = "FAQs"
title = "Frequently Asked Questions"
date = 2021-10-07T14:05:15-04:00
weight = 80
disableToc = "true"
+++

**How should an API key or access token be stored?**

An API key or access token is how an account is charged for entropy, so it should be treated as secret information, the same as a password. Keep it in an environment variable or a secrets manager and out of source control.

---

**What if an API key or access token is lost?**

For security, Qrypt does not display keys or tokens again after they are issued. Contact Qrypt support at support@qrypt.com for a replacement.

---

**What happens when an access token expires?**

Entropy requests made with an expired token return an error, and BLAST SDK calls throw a CannotDownload exception. A new token is needed for future requests and SDK calls.

---

**What happens when the monthly entropy quota is reached?**

Entropy requests return an error code of 403, and BLAST SDK calls throw a CannotDownload exception. Contact Qrypt support at support@qrypt.com.

---

**How can the monthly entropy quota be increased?**

Contact Qrypt support at support@qrypt.com.

---

**When does the entropy quota reset?**

The quota resets monthly, on the day of the month the account was opened.

---

**How is quantum entropy different from rand, urand, grand and other pseudorandom number generators?**

Pseudorandom number generators produce sequences from a deterministic algorithm and a seed. Certain quantum behaviors are completely random and unpredictable according to the laws of physics. Qrypt measures these behaviors with a homodyne laser interferometer to generate truly random data.

---

**How can a Qrypt account be deleted?**

Online account cancellation is not currently supported. Contact Qrypt support at support@qrypt.com to delete an account.
