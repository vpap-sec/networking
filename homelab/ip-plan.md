# IP plan

## Stage 1: current flat network (ISP router)

| Setting | Value |
|---|---|
| Subnet | 192.168.1.0/24 |
| Gateway / DNS | 192.168.1.1 (Speedport Plus 2) |
| DHCP pool | 192.168.1.2 - 192.168.1.199 |
| Static range | 192.168.1.200 - 192.168.1.254 |

### Static range allocation

| Range | Use |
|---|---|
| .200 | Proxmox host |
| .201 - .219 | Home IoT and buffer, do not use |
| .220 - .239 | Reserved for homelab |
| .240 - .254 | Unassigned |

### Static addresses

| IP | Hostname | Device | Role | Status |
|---|---|---|---|---|
| 192.168.1.1 | - | Speedport Plus 2 | Gateway, DHCP, DNS | Live |
| 192.168.1.200 | pve | ThinkCentre M920q | Proxmox VE host | Live |
| 192.168.1.201 | - | Espressif device | Home IoT, static on device | Not homelab, do not use |
| 192.168.1.202 | - | Espressif device | Home IoT, static on device | Not homelab, do not use |
| 192.168.1.220 | syslog | LXC 100 on pve | Syslog collector | Live |
| 192.168.1.221 | sw-core-01 | Cisco switch | Switch management | Planned, verified free |
| 192.168.1.222 | pi | Raspberry Pi 4 | DNS, console server | Planned, verified free |

Clients (desktop, laptop, phones, other IoT) use DHCP.

## Stage 2: VLAN design (after switch + OPNsense)

Rule: **the VLAN ID is the third octet**. VLAN 20 → 10.0.20.0/24.

| VLAN | Name | Subnet | Gateway | Purpose |
|---|---|---|---|---|
| 10 | MGMT | 10.0.10.0/24 | 10.0.10.1 | Proxmox UI, switch, console, syslog |
| 20 | SERVERS | 10.0.20.0/24 | 10.0.20.1 | Containers and VMs with services |
| 30 | LAB | 10.0.30.0/24 | 10.0.30.1 | Break/fix and test topologies |
| 40 | IOT | 10.0.40.0/24 | 10.0.40.1 | Pico 2W and smart devices, isolated |
| 50 | CLIENTS | 10.0.50.0/24 | 10.0.50.1 | Desktop, laptop, phones |
| 999 | UNUSED | - | - | Native VLAN on trunks, unused ports, no traffic |

### Address layout inside every VLAN subnet

| Range | Use |
|---|---|
| .1 | Gateway (OPNsense) |
| .2 - .49 | Network infrastructure (switches, APs) |
| .50 - .99 | Static servers and services |
| .100 - .199 | DHCP pool |
| .200 - .254 | Reserved |

## Verification method
1. Check the router's DHCP pool
2. `nmap -sn 192.168.1.0/24` from pve for a live snapshot
3. `arping -c 3 <ip>` on each planned address before assigning it

## Change log

| Date | Change |
|---|---|
| 08-12-2026 | pve set to 192.168.1.200 |
| 13-12-2026 | Scanned network: .201 and .202 in use by home IoT (static). Homelab block moved to .220 - .239. .220 - .222 verified free |
| 13-12-2026 | syslog LXC live on .220
