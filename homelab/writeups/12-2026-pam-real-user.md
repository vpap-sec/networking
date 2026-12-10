# Admin user: "user does not exist" error

## What happened
I created an admin user called `admin` in the Linux PAM realm. When I tried
to set its password, Proxmox returned:
`change password failed: user 'admin' does not exist (500)`

## Cause
The pam realm doesn't store users itself. It links to a Linux account on the
host, and there was no Linux user called `admin`.

## Fix
I removed the user and recreated it as `vasilis` in the Proxmox VE
authentication server (pve) realm, which stores users and passwords inside
Proxmox. I also avoided the name `admin`, since it's the first name attackers try.

## Second issue
After creating the user, Granted Permissions showed only an empty `/`.
I had created the user but not given it a role. Adding Administrator on `/`
with Propagate fixed it.

## What I learned
- pam realm = Linux accounts (needed for SSH/shell), pve realm = Proxmox-only accounts
- Creating a user and granting permissions are separate steps in Proxmox
- Granted Permissions is a quick way to check what a user can actually do
