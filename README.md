# Personal Brand Website & Email Setup

Documenation on setting up a budget-friendly personal brand website with Spaceship, GitHub Pages and Zoho Mail.

Overview
--------

This documentation collects a step-by-step checklist and reference for creating a personal brand website hosted on GitHub Pages and for configuring email using Zoho Mail. It covers domain purchase, local development, GitHub Pages setup, DNS records required for both site and email, email authentication (SPF/DKIM/DMARC), user access controls, and common troubleshooting steps.

Quick start
-----------

1. Create accounts: Spaceship (domain registrar), GitHub, Zoho Mail. Enable 2FA on GitHub and Zoho admin account.
2. Buy a domain on Spaceship. Allow up to 48 hours for propagation.
3. Create a local website project, commit to git, and push to a GitHub repository named after your domain or site.
4. Enable GitHub Pages on the repository and add your custom domain (Settings > Pages).
5. Add DNS records at your registrar for GitHub Pages (A/AAAA/CNAME) and for Zoho Mail (MX/TXT/CNAME). See `docs/dns-configuration.md`.
6. Verify and finish Zoho Mail setup: domain verification, create admin and user accounts, enable 2FA, and set MX/DKIM/SPF/DMARC as needed. See `docs/email-security.md` and `docs/access-controls.md`.

Files
-----

- `docs/dns-configuration.md` — DNS records and configuration steps for GitHub Pages and Zoho Mail.
- `docs/email-security.md` — SPF, DKIM, DMARC guidance and verification checklist.
- `docs/access-controls.md` — Recommended user roles, permissions, and admin hardening steps.
- `docs/troubleshooting.md` — Common issues and how to resolve them.
- `docs/checklist.md` — Full checklist (phased) with task checkboxes for reference.

Notes
-----

This documentation is derived from a setup checklist and is intended to be a living document — update DNS values and verification strings from the actual provider consoles (Spaceship, GitHub, Zoho) since some values are dynamic.

Work in progress
----------------

This repository contains the checklist and configuration guidance produced during initial setup but it has not been fully tested end-to-end. After you perform the initial DNS and provider configuration, verify the following before treating this as a final reference:

- DNS propagation for A/AAAA/CNAME and MX/TXT records (allow 24–48 hours).
- GitHub Pages and HTTPS are active for both apex and www variants.
- Zoho domain verification, MX delivery, DKIM signing, and SPF alignment.
- DMARC reports (if enabled) for any unexpected sources.

If you want, I can add a short verification script or a checklist-of-checks and help run the tests once you confirm the provider values are set.

