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

## SSH key access (from Windows)
1. In PowerShell, create a key with a passphrase:
   `ssh-keygen -t ed25519 -C "vasilis@laptop"`
2. Copy the public key to the server:
   `type $env:USERPROFILE\.ssh\id_ed25519.pub | ssh root@192.168.1.200 "cat >> /root/.ssh/authorized_keys"`
3. Test: `ssh root@192.168.1.200` asks for the key passphrase, not the root password
4. On the server, in /etc/ssh/sshd_config set:
   `PermitRootLogin prohibit-password`
5. `systemctl restart ssh`, keeping the current session open until tested

## Verification
- Users list shows TFA = Yes for root@pam and vasilis@pve
- Datacenter → Permissions shows: / | vasilis@pve | Administrator
- Users → vasilis → Permissions shows the full privilege list under /
- Login as vasilis@pve works and asks for a TOTP code
- `ssh root@192.168.1.200` logs in with the key
- `ssh -o PubkeyAuthentication=no root@192.168.1.200` is denied, even with the correct password
- On the server: `sshd -T | grep permitrootlogin` shows `without-password`

## Notes
- Some host-level tasks still need root@pam. Use root only for those.
- Users in the pam realm need a matching Linux account. See
  [writeup](../writeups/12-2026-pam-realm-user.md).
- 2FA protects only the web UI. Key-only root SSH closes the password route around it.
