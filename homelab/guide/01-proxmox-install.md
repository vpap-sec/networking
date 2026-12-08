# 01- Installing Proxmox VE on the ThinkCentre M920q

Featuring: 
- Lenovo ThinkCentre M920q, 8GB RAM, 256GB M.2 SSD
- Proxmox VE version : 9.3-1 ISO Installer

## BIOS Settings - ThinkCentre
- Set OS Optimized Defaults to Disabled, then YES
- Press F9 then YES
- VT-d : enabled
- Intel Virtualization Technology : enabled
- After power loss: Power On
- Save and exit


## Download and iso flash
Download the Proxmox VE iso from the official site
Flash the ISO to an empty USB stick with RUFUS, choose **DD Image mode** if asked

## Installation
- Plug in the USB 
- Press ENTER when the logo appears
- Select USB -> UEFI: USB, Partition 2
- Pick the GUI option
- Target disk: 256 GB M.2, filesystem ext4
- Set time zone, keyboard, root password and email

## Network configuration during install
- Leave Management Interface as is
- Pick "pve.home.arpa" for the hostname
- IP Address : One outside the DHCP Range of your network (e.g. 192.168.1.200/24)
- Gateway: your Router's IP Address (e.g. 192.168.1.1)
- DNS Server: your Router's IP Address
- Press install

## Post install
- Remove USB and reboot
- Open https://192.168.x.x:8006 from another PC
- Log in as root, realm Linux PAM
