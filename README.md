# Personal Brand Website & Email Setup

Documentation on setting up a budget-friendly personal brand website with Spaceship, GitHub Pages and Zoho Mail.

> **No longer maintained.** This is a rough guide from September 2025. Providers change their screens and values, so check every step against their own documentation.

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

This documentation is derived from a setup checklist — take DNS values and verification strings from the actual provider consoles (Spaceship, GitHub, Zoho) since some values are dynamic.

Status
------

My own site and mail run on this kind of setup: GitHub Pages for the website and Zoho Mail for the domain. The steps themselves were written down in September 2025 and have not been repeated from start to finish on a new domain, so compare every value with what the provider shows you.

Two things that differ from the examples:

- Zoho's server names depend on the region of your account. Mine is in the EU and uses `mx.zoho.eu`, `mx2.zoho.eu`, `mx3.zoho.eu` and `include:zohomail.eu`.
- DNS can live somewhere else than the registrar. I moved mine from Spaceship to Cloudflare in December 2026.
