# Access Controls and User Roles

This page outlines recommended user roles, permissions, and administrative hardening for Zoho Mail and related accounts.

User Roles
----------

- Admin (e.g., `admin@yourdomain.com`): Super user with full domain and billing control.
- Regular User (e.g., `js@yourdomain.com`): Standard email/calendar account without admin privileges.

Admin Account Best Practices
----------------------------

- Create a dedicated admin account and assign Super Admin role in Zoho.
- Enable Two-Factor Authentication (2FA) and store backup codes securely in a password manager or an offline vault.
- Set an alternate recovery email and recovery phone number.
- Use the admin account only for administrative tasks; do daily work from a regular account.

Regular User Configuration
--------------------------

- Grant only necessary permissions: email and calendar.
- Restrict admin console access, billing, and DNS changes.
- Enable 2FA for regular users as well.

Testing and Validation
----------------------

- Log in as a regular user to confirm the absence of admin controls.
- Log in as the admin to confirm full access.
- Attempt restricted actions (like user creation) from the regular account to validate permissions.

Documentation & Handover
------------------------

- Maintain a secure access document with links to provider consoles and notes on roles.
- Record which users have 2FA enabled and the location of backup codes.
