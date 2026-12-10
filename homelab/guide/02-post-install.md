# 02 - Post-install: repositories and updates

## Log in
1. From another PC, open https://192.168.1.200:8006
2. Accept the self-signed certificate warning
3. Log in as root, realm Linux PAM
4. Dismiss the "No valid subscription" popup (expected without a subscription)

## Fix the repositories
By default Proxmox uses the enterprise repos, which require a paid subscription.
Without one, `apt-get update` fails with exit code 100.

1. Node pve → Updates → Repositories
2. Select the pve enterprise repo → Disable
3. Select the ceph enterprise repo → Disable
4. Add → No-Subscription → Add

## Update
1. Node pve → Updates → Refresh (task should end with OK)
2. Upgrade → confirm with `y` in the shell window
3. Reboot from the node's Reboot button
4. The web UI shows "Connection error - server offline?" during reboot. Wait 1-2 minutes and refresh.

## Verification
- Updates → Refresh ends with OK
- Updates shows "No updates available"
- Summary shows the server running headless (no monitor/keyboard attached)
