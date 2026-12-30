# DNS Configuration for GitHub Pages and Zoho Mail

This page documents the DNS records you'll typically add at your registrar (Spaceship in the checklist) to point your domain to GitHub Pages and to enable Zoho Mail.

GitHub Pages (custom domain)
-----------------------------

Recommended records for an apex (root) domain:

- A 185.199.108.153
- A 185.199.109.153
- A 185.199.110.153
- A 185.199.111.153

Recommended AAAA records for IPv6 (optional):

- AAAA 2606:50c0:8000::153
- AAAA 2606:50c0:8001::153
- AAAA 2606:50c0:8002::153
- AAAA 2606:50c0:8003::153

For the `www` subdomain, use a CNAME pointing to your GitHub Pages URL:

- CNAME `www` -> `yourusername.github.io`

Also add your custom domain in the repository Settings > Pages so GitHub publishes the CNAME file.

Zoho Mail
---------

Required records to receive mail via Zoho. These are for accounts in Zoho's US region; the admin panel shows yours, for example `mx.zoho.eu` and `include:zohomail.eu` in the EU:

- MX (priority 10): mx.zoho.com
- MX (priority 20): mx2.zoho.com
- MX (priority 50): mx3.zoho.com

Verification & additional records:

- TXT: `v=spf1 include:zoho.com ~all` (SPF record allowing Zoho to send mail for your domain)
- TXT: Domain verification string from Zoho (copy exact value from the Zoho admin panel)
- CNAME: verification CNAME such as `zb<random>` -> `zmverify.zoho.com` (value provided by Zoho)

Notes
-----

- DNS propagation can take 24–48 hours globally.
- Use tools like whatsmydns.net or dig/nslookup to check propagation.
- Keep TTLs reasonably low while testing to speed up iterations.
