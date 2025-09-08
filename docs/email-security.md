# Email Security: SPF, DKIM, and DMARC

This document explains how to configure and verify email authentication for Zoho Mail to reduce spoofing and improve deliverability.

SPF (Sender Policy Framework)
--------------------------------

- Purpose: Lists which mail servers are allowed to send email on behalf of your domain.
- Typical record for Zoho: `v=spf1 include:zoho.com ~all`
- Add as a TXT record at the root (`@`).
- Verification: Use SPF checkers or send mail to external services and inspect Received-SPF results.

DKIM (DomainKeys Identified Mail)
---------------------------------

- Purpose: Cryptographic signature added to outgoing messages to prove authenticity.
- Steps:
  1. In Zoho Mail admin, go to Email Authentication > DKIM and generate a selector/key.
  2. Zoho provides a TXT/CNAME record to publish the public key; add it to DNS.
  3. Activate DKIM signing in the Zoho admin console.
- Verification: Send an email to a Gmail account and inspect the headers (look for "DKIM-Signature" and "dkim=pass").

DMARC (Domain-based Message Authentication, Reporting & Conformance)
---------------------------------------------------------------------

- Purpose: Tell receiving servers what to do when SPF/DKIM fail and request aggregate/failure reports.
- Example TXT record for `_dmarc`:

  `v=DMARC1; p=quarantine; rua=mailto:dmarc@yourdomain.com; ruf=mailto:dmarc@yourdomain.com; pct=100; fo=1`

- Start with `p=none` if you only want reports, then move to `quarantine` or `reject` after monitoring.
- DMARC reports are XML files sent to the addresses in `rua`/`ruf`—use a service or parser to analyze them.

Testing & Verification
----------------------

- Use MXToolbox, Gmail message headers, and online DMARC/SPF/DKIM checkers.
- Send test messages to several external providers (Gmail, Outlook) and inspect headers for SPF/DKIM/DMARC results.

Notes
-----

- Changes to DNS can take time; verify after propagation.
- Keep a record of the exact TXT/CNAME values provided by Zoho; they contain long keys and must match exactly.
