# Troubleshooting

Common problems during setup and how to resolve them.

DNS propagation delays
----------------------

- Problem: New DNS records not visible or changes not taking effect.
- Fixes:
  - Wait 24–48 hours for global propagation.
  - Use tools like whatsmydns.net or `nslookup`/`dig` to check from multiple locations.
  - Lower TTL while testing and raise it after stable.

HTTPS not active on GitHub Pages
-------------------------------

- Problem: HTTPS not enforced or site shows insecure warnings.
- Fixes:
  - Ensure a CNAME/A records are correct and the custom domain is added in repository Settings > Pages.
  - Enable "Enforce HTTPS" in Pages settings (may take minutes to hours).

Email not delivered or sent
--------------------------

- Problem: Incoming mail not received at your domain email addresses.
- Fixes:
  - Double-check MX records and priorities match Zoho's instructions.
  - Verify SPF record exists and includes Zoho (`include:zoho.com`).
  - Ensure domain verification TXT/CNAME from Zoho was added and verified in the Zoho admin panel.

DKIM/SPF/DMARC failures
-----------------------

- Problem: Receivers mark messages as unauthenticated, or DMARC shows failures.
- Fixes:
  - Check DKIM selector and published key; paste exactly as provided by Zoho.
  - Verify SPF contains only valid senders and that there are no duplicate/conflicting SPF TXT records.
  - Start DMARC in `p=none` to gather reports, then move to `quarantine`/`reject` after confirming legitimate sources.

General Tips
------------

- Keep a single source of truth for DNS values (a document like this) and update it when providers change their endpoints.
- Use a password manager for credentials and store admin recovery data separately and securely.
