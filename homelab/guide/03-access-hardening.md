# 03 - Access hardening: 2FA and admin user

## Goal
- Protect root with two-factor authentication
- Use a separate admin account day to day, keep root for emergencies

## 2FA on root
1. Log in as root@pam
2. Datacenter → Permissions → Two Factor → Add → TOTP
3. User: root@pam, Description: <device - app>
4. Scan the QR code with the authenticator app, enter the current code → Add
5. Add → Recovery Keys, store them offline or in a password manager

## Admin user
1. Datacenter → Permissions → Users → Add
   - User name: vasilis
   - Realm: Proxmox VE authentication server (pve)
   - Set a strong password (not recorded here)
2. Datacenter → Permissions → Add → User Permission
   - Path: /
   - User: vasilis@pve
   - Role: Administrator
   - Propagate: checked
3. Add 2FA (TOTP + recovery keys) for vasilis@pve, same steps as root

## Verification
- Users list shows TFA = Yes for root@pam and vasilis@pve
- Datacenter → Permissions shows: / | vasilis@pve | Administrator
- Users → vasilis → Permissions shows the full privilege list under /
- Login as vasilis@pve works and asks for a TOTP code

## Notes
- Some host-level tasks still need root@pam. Use root only for those.
- Users in the pam realm need a matching Linux account. See
  [writeup](../writeups/12-2026-pam-realm-user.md).
