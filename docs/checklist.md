# Personal Brand Website + Email Setup Checklist

## Phase 1: Account Creation & Domain Purchase

### 1. Create Core Accounts
- [ ] **Spaceship Account**
  - Go to spaceship.com
  - Sign up with secure email and strong password
  - Verify email address
  - Add payment method

- [ ] **GitHub Account**
  - Go to github.com
  - Sign up with professional username
  - Verify email address
  - Enable 2FA for security

- [ ] **Zoho Mail Account**
  - Go to zoho.com/mail
  - Sign up for free plan (up to 5 users, 5GB per user)
  - Verify email address

### 2. Domain Purchase
- [ ] **Buy Domain on Spaceship**
  - Search for desired domain name
  - Purchase domain (suggest .com for professional use)
  - Complete payment
  - Note: Domain propagation can take up to 48 hours

## Phase 2: Local Development Setup

### 3. Create Local Website Project
- [ ] **Setup Local Environment**
  - Create new folder for project: `mkdir my-website`
  - Navigate to folder: `cd my-website`
  - Initialize git repository: `git init`

- [ ] **Create Basic Website Template**
  - Create `index.html` with basic structure
  - Create `style.css` for styling
  - Create `README.md` with project description
  - Test locally by opening `index.html` in browser

- [ ] **Initial Git Commit**
  - Add files: `git add .`
  - Commit: `git commit -m "Initial website template"`

## Phase 3: GitHub Repository & Pages Setup

### 4. GitHub Repository Setup
- [ ] **Create GitHub Repository**
  - Go to github.com and click "New repository"
  - Name it `yourdomain.com` or `your-website`
  - Make it public (required for free GitHub Pages)
  - Do NOT initialize with README (you already have one)

- [ ] **Connect Local to GitHub**
  - Add remote: `git remote add origin https://github.com/yourusername/your-repo.git`
  - Push code: `git push -u origin main`

### 5. GitHub Pages Configuration
- [ ] **Enable GitHub Pages**
  - Go to repository Settings > Pages
  - Source: "Deploy from a branch"
  - Branch: `main` (or `master`)
  - Folder: `/ (root)`
  - Click Save

- [ ] **Enable HTTPS**
  - In Pages settings, check "Enforce HTTPS"
  - Note: This may take a few minutes to activate

- [ ] **Test GitHub Pages URL**
  - Visit `https://yourusername.github.io/your-repo`
  - Verify website loads correctly

## Phase 4: DNS Configuration

### 6. GitHub Pages Custom Domain Setup
- [ ] **Configure Custom Domain in GitHub**
  - Go to repository Settings > Pages
  - Add your custom domain (e.g., `yourdomain.com`)
  - This creates a CNAME file in your repo

### 7. DNS Records Configuration in Spaceship

#### GitHub Pages DNS Records
- [ ] **A Records for GitHub Pages**
  - Type: A
  - Name: @ (root domain)
  - Value: `185.199.108.153`
  
- [ ] **Additional A Records**
  - Add these additional A records:
  - `185.199.109.153`
  - `185.199.110.153`
  - `185.199.111.153`

- [ ] **AAAA Records for IPv6** (optional but recommended)
  - Type: AAAA, Name: @, Value: `2606:50c0:8000::153`
  - Type: AAAA, Name: @, Value: `2606:50c0:8001::153`
  - Type: AAAA, Name: @, Value: `2606:50c0:8002::153`
  - Type: AAAA, Name: @, Value: `2606:50c0:8003::153`

- [ ] **CNAME for www subdomain**
  - Type: CNAME
  - Name: www
  - Value: yourusername.github.io

#### Zoho Email DNS Records
- [ ] **MX Records for Zoho**
  - Type: MX, Name: @, Value: `mx.zoho.com`, Priority: 10
  - Type: MX, Name: @, Value: `mx2.zoho.com`, Priority: 20
  - Type: MX, Name: @, Value: `mx3.zoho.com`, Priority: 50

- [ ] **TXT Records for Zoho Verification**
  - Type: TXT, Name: @, Value: `v=spf1 include:zoho.com ~all`
  - Get domain verification TXT from Zoho admin panel and add it

- [ ] **CNAME Records for Zoho Services**
  - Type: CNAME, Name: `zb[random-string]`, Value: `zmverify.zoho.com` (get exact value from Zoho)

## Phase 5: Email Configuration

### 8. Zoho Email Setup
- [ ] **Domain Verification in Zoho**
  - Go to Zoho Mail admin panel
  - Add your domain
  - Choose verification method (TXT record recommended)
  - Add the provided TXT record to your DNS
  - Wait for verification (can take up to 48 hours)

### 8. Zoho Email Setup & User Management
- [ ] **Domain Verification in Zoho**
  - Go to Zoho Mail admin panel
  - Add your domain
  - Choose verification method (TXT record recommended)
  - Add the provided TXT record to your DNS
  - Wait for verification (can take up to 48 hours)

- [ ] **Create Admin Super User**
  - Create `admin@yourdomain.com` as the primary admin account
  - **Admin User Configuration:**
    - Go to Admin Console > User Management
    - Assign Super Admin role to admin user
    - **Enable 2FA for Admin:**
      - Go to Admin Console > Security > Two-Factor Authentication
      - Enforce 2FA for admin account
      - Save admin backup codes separately and securely
    - **Admin Recovery Setup:**
      - Set alternate email for admin account recovery
      - Add recovery phone number
      - Document admin credentials separately from regular users

- [ ] **Create Regular User Account**
  - Create `[initials]@yourdomain.com` (e.g., `js@yourdomain.com`)
  - **Regular User Configuration:**
    - Assign standard user permissions only
    - **Permissions to assign:**
      - Email access (send/receive)
      - Calendar access (if needed)
      - **Permissions to restrict:**
        - No admin panel access
        - No user management capabilities
        - No domain configuration changes
        - No billing/subscription changes
    - **Enable 2FA for Regular User:**
      - Enable 2FA requirement for this account
      - Document backup codes separately

- [ ] **Configure User Access Controls**
  - **Admin Account Capabilities:**
    - Full domain administration
    - User creation/deletion
    - DNS and MX record management
    - Billing and subscription management
    - Security policy configuration
  - **Regular User Restrictions:**
    - Email and calendar access only
    - Cannot modify domain settings
    - Cannot create/delete other users
    - Cannot access admin console

- [ ] **Test User Roles & Permissions**
  - Log in as regular user and verify restricted access
  - Log in as admin and verify full access
  - Test that regular user cannot access admin functions

## Phase 6: Security & Final Configuration

### 9. Security Enhancements
- [ ] **DMARC Record** (optional but recommended)
  - Type: TXT
  - Name: `_dmarc`
  - Value: `v=DMARC1; p=quarantine; rua=mailto:dmarc@yourdomain.com`

- [ ] **DKIM Setup in Zoho**
  - Go to Zoho Mail admin > Email Authentication
  - Generate DKIM key
  - Add the provided CNAME record to DNS

### 10. Final Verification & Testing
- [ ] **DNS Propagation Check**
  - Use tools like whatsmydns.net to verify all records are propagated
  - This can take 24-48 hours globally

- [ ] **Website Accessibility**
  - Test `https://yourdomain.com`
  - Test `https://www.yourdomain.com`
  - Both should redirect to your GitHub Pages site with HTTPS

- [ ] **Email Authentication Testing**
  - **DKIM Verification:**
    - Use tools like MXToolbox DKIM checker
    - Send test emails and check headers for DKIM signatures
    - Verify DKIM record is properly published in DNS
  
  - **SPF Testing:**
    - Use SPF record checker tools
    - Send emails from authorized servers (Zoho)
    - Test that unauthorized servers fail SPF checks
  
  - **DMARC Report Analysis:**
    - Review DMARC aggregate reports (if using p=none phase)
    - Check for any unexpected email sources
    - Verify alignment of DKIM and SPF results

- [ ] **SSL Certificate Verification**
  - Verify HTTPS certificate is valid and from GitHub
  - Check certificate covers both www and non-www versions

## Phase 7: Documentation & Handover

### 11. Client Documentation
- [ ] **Create Access Document**
  - List all account credentials (use password manager)
  - Document all DNS records and their purposes
  - Include Zoho admin panel access details

- [ ] **Setup Instructions Document**
  - Email client configuration (IMAP/SMTP settings)
  - How to update website content via GitHub
  - How to add new email accounts in Zoho

- [ ] **Maintenance Checklist**
  - Domain renewal dates
  - SSL certificate auto-renewal verification
  - Regular backup procedures for important emails

---

## Important Notes & Tips

**Timing Considerations:**
- DNS changes can take 24-48 hours to propagate globally
- GitHub Pages HTTPS can take a few minutes to hours to activate
- Zoho domain verification may take up to 48 hours

**Security Considerations:**
- Always use unique passwords and enable 2FA on all accounts
- Keep backup codes in a secure, offline location (encrypted document or password manager)
- Use the admin account only for administrative tasks; use regular user account for daily work
- Regular security audits ensure proper least privilege implementation
- Recovery options should use different contact methods than primary accounts

**User Role Summary:**
- `admin@yourdomain.com`: Super user with full domain control, billing access, user management
- `[initials]@yourdomain.com`: Standard user with email/calendar access only, no admin privileges

**Common Issues:**
- If HTTPS doesn't work immediately, wait and try again later
- If email doesn't work, double-check MX record priorities
- GitHub Pages custom domain may need to be re-added after DNS changes

**Cost Breakdown:**
- Domain: ~$10-15/year
- GitHub Pages: Free
- Zoho Mail: Free (up to 5 users, 5GB each)
- Total ongoing cost: Just domain renewal

**Next Steps After Setup:**
- **SEO Optimization:**
  - Submit sitemap to Google Search Console
  - Set up Google Search Console for domain verification
  - Monitor search rankings and click-through rates
  - Regularly update meta descriptions and titles based on performance
- **Analytics Monitoring:**
  - Set up Google Analytics goals and conversions
  - Monitor bounce rates and user engagement
  - Review traffic sources and popular content
- Set up contact forms
- Set up automated backups
- Consider upgrading to paid Zoho plan for more features