# Proxmox first boot: failed package update

## What happened
After installing Proxmox VE 9.3 on the M920q, the first "Update package database"
task failed with: `command 'apt-get update' failed: exit code 100`.

Task log: TASK ERROR: command 'apt-get update' failed: exit code 100

## Cause
A fresh install points to the enterprise repositories, which need a subscription.
apt was denied access to them, so the whole update failed.

## Fix
I disabled the pve and ceph enterprise repos and added the No-Subscription repo.
The next refresh ended with OK, and I upgraded and rebooted.

## What I learned
- Exit code 100 from apt is a general failure. The task log shows the real reason.
- The No-Subscription repo is the normal choice for a homelab. It gets the same
  packages with less testing, so it's not meant for production.
- After the reboot I confirmed the server runs headless and is managed fully
  from the browser. The monitor stays available for recovery if I break networking.
